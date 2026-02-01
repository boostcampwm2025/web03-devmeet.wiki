# 8. 카메라, 마이크, 화면공유 ON/OFF 기능 추가

카메라/마이크/화면공유 ON/OFF는 흐름 자체는 단순합니다.

- **ON**: 기존 `signaling:ws:produce` 로직 그대로 사용
- **OFF**:
    - 카메라/마이크: `signaling:ws:produce_off`
    - 화면공유: `signaling:ws:screen_stop`

(01/20 기준) 기존 코드를 크게 건드릴 필요는 없지만, **`is_paused`가 true가 되는 순간의 UI 처리**를 넣어줘야 “마지막 프레임이 멈춰서 남는 문제”를 부드럽게 해결할 수 있습니다.

## 1. 카메라, 마이크 ON/OFF 기능

## ON

기존 5장을 참고하여 `signaling:ws:produce`를 그대로 사용하면 됩니다.

## OFF

카메라/마이크를 끌 때는 **시그널링 소켓**으로 아래 이벤트를 호출합니다.

- 카메라면: 카메라 producer의 `producer_id`, `kind="video"`
- 마이크면: 마이크 producer의 `producer_id`, `kind="audio"`

```tsx
socket.emit("signaling:ws:produce_off", {producer_id, kind})
```

### 2. 화면공유 ON/OFF 기능

## ON

기존 5장의 화면 공유 produce 로직 그대로 사용합니다.

## OFF

화면공유 중지는 `signaling:ws:screen_stop`을 호출합니다.

- **본인이 시작한 화면공유만 중지 가능**한 정책이므로,
    
    UX적으로도 `main/sub`의 `user_id`가 **본인이 아닐 때 버튼을 막는 방식**이 가장 깔끔합니다.
    

또한 screen_stop의 결과로 `{ main, sub }`가 내려오는데,

- `main: true` → 메인 화면 공유가 내려감
- `sub: true` → 서브 화면 공유가 내려감
- 둘 다 true일 수 있음

따라서 프론트의 `mainProducer` 상태를 `main/sub` 플래그에 맞게 비워주는 처리가 필요합니다.

그리고 화면공유가 종료되면, 다른 유저들에게도 아래 이벤트가 전달됩니다.

```tsx
socket.emit("signaling:ws:screen_stop", (ack: { main: boolean; sub: boolean }) => {
  // 내 화면에서 main/sub 상태 정리
});

socket.on("room:screen_stop", ({ main, sub }: { main: boolean; sub: boolean }) => {
  // 다른 유저도 main/sub 상태 정리
});

```

## 3. 7장(다수 구독 설계)과의 연계: `is_paused` 처리 완성

7장에서 `room_members` 응답을 보면 각 멤버의 cam/mic에 `is_paused`가 포함됩니다.

이 값은 **producer 자체는 존재하지만 현재는 OFF 상태**라는 의미입니다.

7장 로직을 잘 만들었다면(= `consumerMap` 기반 중복 consume 방지 + pause/resume 적용)

기본 동작은 크게 문제 없을 수 있지만, 실무에서 자주 생기는 문제가 하나 있습니다.

✅ **“중간에 꺼졌을 때 마지막 프레임이 화면에 멈춰서 남는 현상”**

이 현상을 부드럽게 해결하려면, `is_paused === true`가 되는 순간에 아래 정책 중 하나를 적용해야 합니다.

### 권장 정책 (추천): element 제거 + consumer 정리

- `is_paused=true`인 producer는
    - **pause 호출**만 하는게 아니라
    - **element를 제거**하고
    - 필요하면 consumer까지 close(정리)합니다.

이렇게 하면 “멈춘 마지막 프레임”이 화면에 남지 않습니다.

### 3-1. visible 계산 시 `is_paused` 반영하기

7장의 `buildVisibleProducerIds()`는 “보이는 유저의 provider_id”를 모았는데,

여기에 **`is_paused=true`면 제외**를 추가합니다.

```tsx
function buildVisibleProducerIds(visibleMembers: VisibleMember[]): string[] {
  const ids: string[] = [];

  for (const m of visibleMembers) {
    // ✅ is_paused=true면 이번 프레임에서는 '보이는 producer'로 취급하지 않는다
    if (m.cam?.provider_id && !m.cam.is_paused) ids.push(m.cam.provider_id);
    if (m.mic?.provider_id && !m.mic.is_paused) ids.push(m.mic.provider_id);
  }

  return ids;
}
```

이렇게 하면 `applyVisibleMembers()`에서

- is_paused=true producer는 **nextVisibleProducerIds에 포함되지 않음**
- 결과적으로 **toPause 대상**이 됩니다.

그런데 여기서 “pause만 하면 마지막 프레임이 남을 수 있으니”

**toPause 처리에서 element 제거까지** 같이 해주면 완성됩니다.

### 3-2. “pause 대상”은 element까지 정리하기

기존 `pausesByProducerIds()`는 서버에 pauses만 보냈는데,

여기서 **DOM element도 제거**합니다.

> 선택지:
> 
> - A안) pause + element 제거 (consumer는 유지)
> - B안) consumer close + element 제거 (완전 정리, 가장 깔끔)

여기서는 “멈춘 화면 제거” 목적이니까 **B안(완전 정리)** 추천.

```tsx
async function pausesByProducerIdsAndCleanup(producerIds: string[]) {
  // 1) 서버에 pause 요청(consumer가 있는 것만)
  const consumerIds = producerIds
    .map((pid) => consumerMap.get(pid)?.consumer?.id)
    .filter(Boolean);

  if (consumerIds.length > 0) {
    await socket.emitWithAck("signaling:ws:pauses", { consumer_ids: consumerIds });
  }

  // 2) ✅ 멈춘 프레임 제거: element + consumer 정리
  for (const pid of producerIds) {
    cleanup(pid); // consumer.close + element 제거 + map delete (너가 이미 만든 cleanup)
  }
}

async function applyVisibleMembers(visibleMembers: VisibleMember[]) {
  const nextVisibleProducerIds = buildVisibleProducerIds(visibleMembers);
  const existingProducerIds = Array.from(consumerMap.keys());

  const toPause = existingProducerIds.filter(
    (pid) => !nextVisibleProducerIds.includes(pid)
  );

  await consumesMissing({ producerIds: nextVisibleProducerIds, status: "user" });
  await resumesByProducerIds(nextVisibleProducerIds);

  // ✅ 기존 pauses 대신 "pause + cleanup"으로 교체
  await pausesByProducerIdsAndCleanup(toPause);
}

```

이렇게 하면

- 사용자가 mic/cam OFF → 서버가 `is_paused=true`로 상태 반영
- UI가 visible 상태 재적용 시:
    - 해당 producer는 visible 목록에서 빠지고
    - `toPause`로 잡히고
    - **element 제거까지 자동 수행**
- 결과: **멈춘 프레임이 남지 않음**

### 3-3. 실시간 `alert_produced`에서도 동일 정책 적용

실시간에서 producerInfo에 `is_paused`가 true로 올 수도 있습니다.

이 경우에도 같은 규칙을 적용하면 됩니다.

```tsx
socket.on("room:alert_produced", async (producerInfo: ProducerInfo) => {
  patchMemberByAlertProduced(producerInfo);

  // ✅ is_paused=true로 들어오면 즉시 cleanup
  if (producerInfo.is_paused) {
    cleanup(producerInfo.producer_id);
    return;
  }

  // 이하 로직은 동일: visible이면 applyVisibleMembers 재적용
  if (!isVisibleUser(producerInfo.user_id)) return;

  if (consumerMap.has(producerInfo.producer_id)) {
    await resumesByProducerIds([producerInfo.producer_id]);
    return;
  }

  if (isInflight(producerInfo.producer_id)) return;

  inflightConsume.add(producerInfo.producer_id);
  try {
    const visibleMembers = buildVisibleListFromState();
    await applyVisibleMembers(visibleMembers);
  } finally {
    inflightConsume.delete(producerInfo.producer_id);
  }
});

```