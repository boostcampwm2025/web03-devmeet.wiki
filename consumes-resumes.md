# 7. CONSUMES / RESUMES ( 다수의 미디어 구독 및 수신 + 멈춤)

### (다수 미디어 구독 · 재개 · 멈춤 설계)

6번에서 살펴본 것처럼,

기본적인 `CONSUME`는 **하나의 producer를 구독**하는 방식이었습니다.

하지만 실제 화상회의(Zoom 등)를 보면,

- 동시에 여러 명의 카메라
- 여러 개의 마이크
- 화면 공유까지

이 모든 producer를 **하나씩 consume** 하는 방식은

구현도 복잡하고, 상태 관리도 어렵습니다.

그래서 본 프로젝트에서는

**여러 producer를 한 번에 처리하는 구조(`CONSUMES / RESUMES`)** 를 선택했습니다.

## 핵심 개념 정리

- **consumer는 producer 단위로 1:1**
- 이미 consumer가 있다면:
    - ❌ 다시 consume X
    - ✅ resume / pause 만 수행
- 따라서 **consumer 상태 관리가 필수**

## 1. 방 전체 상태 요청 (`room_members`)

클라이언트는 최초 진입 시,

**현재 방에 참여 중인 전체 인원과 각 producer 상태를 조회**해야 합니다.

이를 위해 아래 이벤트를 서버로 전송합니다.

### 응답 데이터 형식

```tsx
socket.emit("signaling:ws:room_members");

export type GetRoomMembersResult = {
  main: {
    main: ProviderInfo | ProviderToolInfo | null;
    sub: ProviderInfo | ProviderToolInfo | null;
  } | null;

  members: Array<{
    user_id: string;
    nickname: string;
    profile_path: string | null;
    is_guest: boolean;
    cam: MemberProviderInfo | null;
    mic: MemberProviderInfo | null;
  }>;
};

```

### 세부 타입 정의

### main

```tsx
type ProviderInfo = {
  user_id: string;
  nickname: string;
  provider_id: string;
  kind: "audio" | "video";
  type: "mic" | "cam" | "screen_video" | "screen_audio";
};

type ProviderToolInfo = {
  user_id: string;
  tool: "whiteboard" | "codeeditor";
};
```

- `main.main`
    - 현재 **메인 화면에 노출 중인 주 Producer**
- `main.sub`
    - 보조(Sub) 메인 Producer

각 값은 아래 중 하나가 될 수 있습니다.

- `ProviderInfo`
    - 화면 공유 등 **미디어 Producer**가 메인으로 설정된 경우
- `ProviderToolInfo`
    - whiteboard / codeeditor 등 **tool이 메인으로 설정된 경우**
- `null`
    - 해당 슬롯에 아무 것도 설정되지 않은 경우

> ⚠️
> 
> 
> 이 장에서는 **화면 공유(screen share)** 를 예시로 설명합니다.
> 
> `tool` 이 설정된 경우의 동작은 **다음 문서에서 다룰 예정**이므로,
> 
> 여기서는 사용하지 않으셔도 됩니다.
> 

### members

```tsx
type MemberProviderInfo = {
  provider_id: string;
  kind: "audio" | "video";
  type: "mic" | "cam";
  is_paused: boolean;
};

members: [
  {
    user_id: string;
    nickname: string;
    profile_path: string | null;
    is_guest: boolean;
    cam: MemberProviderInfo | null;
    mic: MemberProviderInfo | null;
  }
];
```

- 방에 참여 중인 **모든 사용자 목록**
- 각 사용자의 **카메라(cam) / 마이크(mic) 상태**를 포함

### `cam`, `mic`

- `null`
    - 해당 producer 자체가 존재하지 않는 상태
- 객체가 존재하는 경우
    - `is_paused: true`
        - producer는 존재하지만, 사용자가 일시적으로 꺼둔 상태
    - `is_paused: false`
        - 현재 정상적으로 송출 중인 상태

### 의미 및 사용 목적

- **`main`**
    - 현재 방에서 **메인 화면에 노출되는 대상**
    - 별도의 상태 관리가 필요함
    - 화면 공유 또는 tool 중 하나만 설정됨
- **`members`**
    - 방에 참여 중인 모든 유저의 mic / cam 상태
    - **UI 배치 및 초기 consumer 생성 기준 데이터**

## 2. 실시간 유저 추가 (`room:new_user`)

새로운 사용자가 방에 입장하면,

서버는 아래 이벤트를 통해 **실시간으로 입장 정보를 전달**합니다.

> ⚠️ 참고
> 
> 
> 6장에서 다루는 이벤트와의 차이점은,
> 
> **해당 유저는 아직 카메라나 마이크를 활성화하지 않은 상태**라는 점입니다.
> 
> 즉, producer를 생성한 것이 아니라 **순수하게 방에 새로 입장한 사용자**입니다.
> 

```tsx
socket.on("room:new_user", (memberInfo) => {
  // 기존 members 상태에 추가
});
```

```tsx
{
  user_id: string;
  nickname: string;
  profile_path: string | null;
  is_guest: boolean;
  cam: null;
  mic: null;
}
```

## 3. 화면 배치 기준 설계

프론트에서는 **현재 화면에 보여질 유저 리스트**를 기준으로

consume 여부를 결정합니다.

예시:

```tsx
const visibleList = [
  { user_id, cam, mic },
  { user_id, cam, mic },
  { user_id, cam: null, mic: null },
];
```

👉 **보이는 유저 = consume / resume 대상**

👉**보이지 않는 유저 = pause 대상**

## 4. 전체 흐름 요약

1. `room_members`로 전체 상태 동기화
2. 화면에 보여질 유저 리스트 계산
3. 없는 consumer만 `consumes`
4. 있는 consumer는 `resumes`
5. 화면에서 사라진 consumer는 `pauses`
6. 실시간 신규 producer는 **6번(CONSUME)** 로 처리

### 4-1 ~ 4-3 코드 (각 위치에 설명과 비교하면서 보시면 더 이해가 잘될것입니다.)

```tsx
// 상태관리 
type ConsumerEntry = {
  producer_id: string;
  consumer: any;               // mediasoupClient.Consumer
  element: HTMLMediaElement | null;
  meta: {
    user_id?: string;
    type?: string;
    status?: "user" | "main";
    kind?: "audio" | "video";
  };
};

// producer_id -> ConsumerEntry
const consumerMap = new Map<string, ConsumerEntry>();

// 4-1. 화면에 보이는 members에 정보를 입력
const visibleList = [
  { user_id, cam, mic },
  { user_id, cam, mic },
  { user_id, cam: null, mic: null },
];
function buildVisibleProducerIds(visibleMembers: MembersInfo[]): string[] {
  const ids: string[] = [];

  for (const m of visibleMembers) {
    if (m.cam?.provider_id) ids.push(m.cam.provider_id);
    if (m.mic?.provider_id) ids.push(m.mic.provider_id);
  }

  return ids; // 여기 나오는 ids들은 producer_id들 
}

// 이미 consumer가 있는지 확인(⚠️ **이미 consumer가 존재하는 producer_id는 제외해야 합니다.)ㄴㄴ** 
function pickMissingProducerIds(producerIds: string[]): string[] {
  return producerIds.filter((pid) => !consumerMap.has(pid)); // consumerMap은 consumer에 상태관리
}

// pickMissingProducerIds 생성된 producer_ids를 대입한다 여기서 주의할 점은 여기서 status는 user
async function consumesMissing(params: {
  producerIds: string[];
  status: "user" | "main";
}) {
  const missing = pickMissingProducerIds(params.producerIds);
  if (missing.length === 0) return [];

  const payload = {
    transport_id: recvTransport.id,
    producer_infos: missing.map((producer_id) => ({
      producer_id,
      rtpCapabilities: device.rtpCapabilities,
      status: params.status,
    })),
  };

  const ack = await socket.emitWithAck("signaling:ws:consumes", payload);

  // 서버가 { consumerInfos } 형태로 주거나 배열로 줄 수 있어서 방어
  const consumerInfos: ConsumerInfo[] = ack?.consumerInfos ?? ack ?? [];
  if (!Array.isArray(consumerInfos)) {
    throw new Error("CONSUMES failed: invalid consumerInfos");
  }

  // mediasoup consumer 생성 + 상태 저장
  const createdConsumerIds: string[] = [];

  for (const info of consumerInfos) {
    const producerId = info.producer_id;

    // 방어: 혹시 ack가 이상하게 중복이면 스킵
    if (consumerMap.has(producerId)) continue;

    const consumer = await recvTransport.consume({
      id: info.consumer_id,
      producerId: info.producer_id,
      kind: info.kind,
      rtpParameters: info.rtpParameters,
      appData: { producer_id: producerId, status: params.status },
    });

    // producerclose/transportclose 시 cleanup
    bindConsumerLifecycle(producerId, consumer);

    const element = attachConsumerToElement(consumer);
		
		// 상태관리에 들어간다. 
    consumerMap.set(producerId, {
      producer_id: producerId,
      consumer,
      element,
      meta: {
        status: params.status,
        kind: info.kind,
      },
    });

    createdConsumerIds.push(consumer.id);
  }

  return createdConsumerIds;
}

**// 4-2. 화면에 보이는거 resume -> 주의할점은 consume이 없는건 생성후 이걸 붙여야 한다.**

async function resumesByProducerIds(producerIds: string[]) {
  const consumerIds = producerIds
    .map((pid) => consumerMap.get(pid)?.consumer?.id)
    .filter(Boolean);

  if (consumerIds.length === 0) return;

  await socket.emitWithAck("signaling:ws:resumes", { consumer_ids: consumerIds });
}

// 4-3. PAUSES: “화면에서 사라진 것”만 pause
async function pausesByProducerIds(producerIds: string[]) {
  const consumerIds = producerIds
    .map((pid) => consumerMap.get(pid)?.consumer?.id)
    .filter(Boolean);

  if (consumerIds.length === 0) return;

  await socket.emitWithAck("signaling:ws:pauses", { consumer_ids: consumerIds });
}
```

### 4-1. CONSUMES 요청 Payload 구성

이 단계에서는 **현재 화면에 노출되는 유저 중**,

**실제로 producer가 존재하는 항목(cam / mic)** 만 추려

`CONSUMES` 요청 payload를 구성합니다.

> 핵심 원칙
> 
> - **보이는 유저만 consume 대상**
> - **producer가 없는 항목(null)은 제외**
> - **이미 consumer가 생성된 producer_id는 제외**

### Payload 구성 규칙

1. `visibleList` 중에서
2. `cam` 또는 `mic` 이 **null이 아닌 항목만 선별**
3. 해당 항목의 `provider_id`를 `producer_id`로 변환
4. **이미 consumer가 존재하는 producer_id는 제외 (확인하는 로직 추가 해야한다.)**
5. 최종 payload 생성

### CONSUMES 요청 Payload 형식

```tsx
const payload = {
  transport_id: recvTransport.id,
  producer_infos: [
    {
      producer_id: string,
      rtpCapabilities: device.rtpCapabilities,
      status: "user" | "main",
    },
  ],
};
```

⚠️ **이미 consumer가 존재하는 producer_id는 제외해야 합니다.**

(중복 consume 시 서버 에러 발생)

## **CONSUMES 응답**

```tsx
[
  {
    producer_id: string;
    consumer_id: string;
    kind: MediaKind;
    rtpParameters: RtpParameters;
  },
];

```

- 새로 생성된 consumer 정보만 반환됨
- 프론트에서는 이 consumer를 **상태에 저장**

### 4-2. RESUMES (재생 시작)

```tsx
socket.emit("signaling:ws:resumes", {
  consumer_ids: [
    consumer_id,
    consumer_id,
  ],
});
```

- 이미 존재하던 consumer → **resume**
- 새로 생성된 consumer → **consume 후 resume**

### **4-3. 화면 이동 / 리스트 변경 시 처리**

### 두 가지 루트가 존재

1. **consumer가 없는 producer**
    - consumes → resume
2. **consumer가 이미 있는 producer**
    - resume만 수행

### 이전에 보이던 유저 처리

```tsx
socket.emit("signaling:ws:pauses", {
  consumer_ids: [...],
});
```

### 4-4. 화면 리스트 변경 시 “한 방에” 적용하는 함수

아래코드에 함수에 visibleMembers를 input하면 아래에 함수가 위에 4번에 로직을 그대로 따릅니다.

```tsx
async function applyVisibleMembers(visibleMembers: MembersInfo[]) {
  // (1) 지금 화면에서 보여야 하는 producer들
  const nextVisibleProducerIds = buildVisibleProducerIds(visibleMembers);

  // (2) 지금까지 만들어둔(=consumerMap에 존재하는) producer들
  const existingProducerIds = Array.from(consumerMap.keys());

  // (3) 화면에서 사라진 것 = pause 대상
  const toPause = existingProducerIds.filter(
    (pid) => !nextVisibleProducerIds.includes(pid)
  );

  // (4) missing만 consumes (중복 consume 방지 핵심)
  await consumesMissing({
    producerIds: nextVisibleProducerIds,
    status: "user",
  });

  // (5) 보여야 하는 것은 전부 resume
  await resumesByProducerIds(nextVisibleProducerIds);

  // (6) 사라진 것은 pause
  await pausesByProducerIds(toPause);
}

```

## 5. 상태 관리 설계 및 전체 코드 작성 준비

4장에서 정리한 `CONSUMES / RESUMES / PAUSES` 흐름이 안정적으로 동작하려면,

프론트에서 **consumer 상태를 1곳에서만 관리** 해야 합니다.

이 프로젝트에서는 그 역할을 `consumerMap (producer_id → ConsumerEntry)`가 담당합니다.

### 5-1. consumerMap

### 상태 키 선택: `producer_id`

producer_id는 mediasoup에서 producer를 식별하는 가장 안정적인 키입니다.

따라서 프론트 상태는 아래처럼 구성합니다.

```tsx
type ConsumerEntry = {
  producer_id: string;
  consumer: mediasoupClient.Consumer;
  element: HTMLMediaElement | null;
  meta: {
    user_id?: string;
    type?: "mic" | "cam" | "screen_video" | "screen_audio";
    status?: "user" | "main";
    kind?: "audio" | "video";
  };
};

// producer_id -> ConsumerEntry
const consumerMap = new Map<string, ConsumerEntry>();

```

### 이 Map이 보장하는 것

- `consumerMap.has(producer_id) === true`
    - 이미 consumer가 존재함 → consumes 대상에서 제외
- `consumerMap.has(producer_id) === false`
    - 아직 consumer가 없음 → consumes로 생성 가능

즉, “중복 consume 방지”의 책임은 오직 이 Map이 집니다.

### 5-2. UI 기반 제어를 위한 입력 데이터 형태

프론트는 “현재 화면에 보여지는 유저 목록”을 기준으로 consume/resume/pause를 결정합니다.

이 입력은 아래 형태로 고정합니다.

```tsx
type VisibleMember = {
  user_id: string;
  cam: MemberProviderInfo | null;
  mic: MemberProviderInfo | null;
};

const visibleList: VisibleMember[] = [
  { user_id, cam, mic },
  { user_id, cam, mic },
  { user_id, cam: null, mic: null },
];

```

### 5-3. visibleList → producerIds 변환

```tsx
function buildVisibleProducerIds(visibleMembers: VisibleMember[]): string[] {
  const ids: string[] = [];

  for (const m of visibleMembers) {
    if (m.cam?.provider_id) ids.push(m.cam.provider_id);
    if (m.mic?.provider_id) ids.push(m.mic.provider_id);
  }

  return ids; // producer_id 목록
}

```

### 5-4. 없는 것만 consumes” 규칙의 구현

```tsx
function pickMissingProducerIds(producerIds: string[]): string[] {
  return producerIds.filter((pid) => !consumerMap.has(pid));
}

function buildConsumesPayload(missingProducerIds: string[], status: "user" | "main") {
  return {
    transport_id: recvTransport.id,
    producer_infos: missingProducerIds.map((producer_id) => ({
      producer_id,
      rtpCapabilities: device.rtpCapabilities,
      status,
    })),
  };
}
```

### 5-5. 화면 변경 적용 함수: `applyVisibleMembers`

```tsx
async function applyVisibleMembers(visibleMembers: VisibleMember[]) {
  const nextVisibleProducerIds = buildVisibleProducerIds(visibleMembers);
  const existingProducerIds = Array.from(consumerMap.keys());

  const toPause = existingProducerIds.filter(
    (pid) => !nextVisibleProducerIds.includes(pid)
  );

  await consumesMissing({ producerIds: nextVisibleProducerIds, status: "user" });
  await resumesByProducerIds(nextVisibleProducerIds);
  await pausesByProducerIds(toPause);
}
```

### 5-6. consumes로 생성된 consumer를 element에 붙이는 방법

### 기본 원칙

- **video consumer** → `<video>` 생성해서 `srcObject`에 `MediaStream([track])` 붙임
- **audio consumer** → `<audio>` 생성해서 `autoplay` 켠 뒤 `srcObject` 붙임

### “붙이는 함수”

```tsx
function attachConsumerToElement(
  consumer: any, // mediasoupClient.Consumer
  opts: {
    // video는 어디에 붙일지 컨테이너 필요 (예: grid div)
    videoContainer?: HTMLElement;
    // audio는 숨겨서 body에 붙이는 경우 많음
    audioContainer?: HTMLElement;
    // element id를 안정적으로 만들고 싶으면 producer_id 같이 받기
    producerId?: string;
  } = {}
): HTMLMediaElement {
  const { videoContainer, audioContainer, producerId } = opts;

  const kind: "audio" | "video" = consumer.kind;
  const track: MediaStreamTrack = consumer.track;

  // ✅ element 고유 id (producer 기준 추천)
  const elId = `ms-${kind}-${producerId ?? consumer.producerId ?? consumer.id}`;

  // ✅ 이미 있으면 재사용
  const existing = document.getElementById(elId) as HTMLMediaElement | null;
  const element =
    existing ??
    (kind === "video"
      ? document.createElement("video")
      : document.createElement("audio"));

  element.id = elId;
  element.autoplay = true;
  element.playsInline = true; // iOS/모바일 중요
  element.muted = false;

  // video UX
  if (kind === "video") {
    (element as HTMLVideoElement).controls = false;
  }

  // ✅ track -> MediaStream -> element.srcObject
  const stream = new MediaStream([track]);
  element.srcObject = stream;

  // ✅ DOM에 실제로 붙이기
  if (!existing) {
    if (kind === "video") {
      if (videoContainer) videoContainer.appendChild(element);
      else document.body.appendChild(element); // fallback
    } else {
      // audio는 화면에 안보이게 처리하는게 보통
      element.style.display = "none";
      if (audioContainer) audioContainer.appendChild(element);
      else document.body.appendChild(element);
    }
  }

  // ✅ play() 시도 (브라우저 정책 때문에 실패할 수 있음)
  element
    .play()
    .catch(() => {
      // autoplay 정책으로 막히면 "유저 제스처 후 재시도" 구조 필요
      // 여기서는 조용히 무시
    });

  return element;
}

```

이 함수는 “**consume이 끝난 순간 element를 만들고 바로 붙이는**” 용도로 쓰인다.

### 어디에 붙일지 (위에 구역이 될 예정이다.)

- video grid 영역: `videoContainerRef.current`
- audio는 숨김: `audioContainerRef.current`

- 예시

```tsx
const videoContainerRef = useRef<HTMLDivElement>(null);
const audioContainerRef = useRef<HTMLDivElement>(null);

const element = attachConsumerToElement(consumer, {
  producerId,
  videoContainer: videoContainerRef.current ?? undefined,
  audioContainer: audioContainerRef.current ?? undefined,
});
```

### consumer 종료 시 element 정리

consumer/producer가 닫히면 **track도 끊기고 element도 제거**해야 한다. (메모리 관리)

```tsx

function detachAndRemoveElement(element: HTMLMediaElement | null) {
  if (!element) return;

  try {
    element.pause();
  } catch {}

  // srcObject 정리
  const stream = element.srcObject as MediaStream | null;
  if (stream) {
    stream.getTracks().forEach((t) => t.stop());
  }
  element.srcObject = null;

  // DOM 제거
  if (element.parentElement) element.parentElement.removeChild(element);
}

// 기존의 bindConsumerLifecycle안에 이를 붙여넣어야 한다. 
function bindConsumerLifecycle(producerId: string, consumer: any) {
  consumer.on("transportclose", () => cleanup(producerId));
  consumer.on("producerclose", () => cleanup(producerId));
  consumer.on("trackended", () => cleanup(producerId)); // 경우에 따라 유용
}

function cleanup(producerId: string) {
  const entry = consumerMap.get(producerId);
  if (!entry) return;

  try {
    entry.consumer.close();
  } catch {}

  detachAndRemoveElement(entry.element);

  consumerMap.delete(producerId);
}

```

## 6. 6장의 실시간과 연동

`room_members`로 초기 동기화를 끝낸 뒤에도,

회의 중에는 사용자가 **카메라/마이크/화면공유를 켜거나 끄는 이벤트**가 계속 발생합니다.

이때 서버는 producer 생성 시점마다 `room:alert_produced`를 브로드캐스트하며,

프론트는 이 이벤트를 **members 상태에 반영한 뒤** 화면에 맞게 consume/resume/pause를 수행해야 합니다.

### 목표

- `members` 상태를 최신으로 유지 (cam/mic/main producer 정보 갱신)
- 현재 화면에 **보이는 유저**라면:
    - consumer가 없으면 **consume(또는 consumesMissing)** 후 resume
    - consumer가 이미 있으면 **resume만**
- 화면에 **보이지 않는 유저**라면:
    - consumer가 있더라도 **pause 유지(또는 pause 처리)**

### 6-1. members 상태 저장 구조 (권장)

실시간 이벤트를 적용하려면, 유저별 상태를 빠르게 찾고 수정할 수 있어야 합니다.

```tsx
type MemberState = {
  user_id: string;
  nickname: string;
  profile_path: string | null;
  is_guest: boolean;
  cam: MemberProviderInfo | null;
  mic: MemberProviderInfo | null;
};

// user_id -> MemberState
const membersByUserId = new Map<string, MemberState>();

// 화면에 보여지는 유저 목록(라우팅/UI가 계산)
let visibleUserIds: string[] = [];

```

### 6-2. alert_produced → members 상태 업데이트

`room:alert_produced`가 오면 먼저 “해당 유저의 cam/mic 상태”를 갱신합니다.

```tsx
function patchMemberByAlertProduced(producerInfo: {
  producer_id: string;
  user_id: string;
  kind: "audio" | "video";
  type: "mic" | "cam" | "screen_video" | "screen_audio";
  nickname: string;
  status: "user" | "main";
  is_paused: boolean;
}) {
  // 1) 유저 상태 찾기 (없으면 생성: race 대비)
  const prev =
    membersByUserId.get(producerInfo.user_id) ??
    ({
      user_id: producerInfo.user_id,
      nickname: producerInfo.nickname,
      profile_path: null,
      is_guest: false,
      cam: null,
      mic: null,
    } satisfies MemberState);

  // 2) cam/mic만 여기서 다룬다 (screen_* 는 main 영역에서 따로 관리하는게 보통)
  if (producerInfo.type === "cam") {
    prev.cam = {
      provider_id: producerInfo.producer_id,
      kind: producerInfo.kind,
      type: "cam",
      is_paused: producerInfo.is_paused,
    };
  }

  if (producerInfo.type === "mic") {
    prev.mic = {
      provider_id: producerInfo.producer_id,
      kind: producerInfo.kind,
      type: "mic",
      is_paused: producerInfo.is_paused,
    };
  }

  // nickname 갱신(선택)
  prev.nickname = producerInfo.nickname;

  membersByUserId.set(producerInfo.user_id, prev);
}

```

### 6-3. “현재 화면에 보이는가?” 판단 후 consume/resume/pause 적용

members를 갱신했으면, 그 다음은 UI 정책입니다.

- 해당 유저가 **현재 화면에 보이면** → 받아야 함
- 보이지 않으면 → pause(또는 아무것도 하지 않되, 나중에 applyVisibleMembers에서 정리)

```tsx
function isVisibleUser(userId: string) {
  return visibleUserIds.includes(userId);
}

function buildVisibleListFromState(): VisibleMember[] {
  return visibleUserIds
    .map((uid) => membersByUserId.get(uid))
    .filter(Boolean)
    .map((m) => ({
      user_id: m!.user_id,
      cam: m!.cam,
      mic: m!.mic,
    }));
}

```

### 6-4. 실시간 이벤트 핸들러 최종 형태

중요 포인트는 3개:

1. **members 상태 먼저 patch**
2. visible이면 **applyVisibleMembers로 일괄 정합**
3. `alert_produced`가 중복으로 여러 번 올 수 있으니 **inflightConsume**로 방어

```tsx
const inflightConsume = new Set<string>();

function isInflight(producerId: string) {
  return inflightConsume.has(producerId);
}

socket.on("room:alert_produced", async (producerInfo) => {
  // (1) 상태 업데이트 (cam/mic 등)
  patchMemberByAlertProduced(producerInfo);

  // (2) 현재 화면에 없는 유저면 여기서는 굳이 consume 안 함
  if (!isVisibleUser(producerInfo.user_id)) return;

  // (3) 이 producer_id에 대해 이미 consumer 있으면 resume만
  if (consumerMap.has(producerInfo.producer_id)) {
    await resumesByProducerIds([producerInfo.producer_id]);
    return;
  }

  // (4) consume 중복 방지
  if (isInflight(producerInfo.producer_id)) return;

  inflightConsume.add(producerInfo.producer_id);
  try {
    // ✅ 가장 안전한 방식: “현재 visible 전체”를 다시 적용
    // (실시간 1명만 consume하려다 UI 정책이랑 엇갈리는 경우를 방지)
    const visibleMembers = buildVisibleListFromState();
    await applyVisibleMembers(visibleMembers);
  } finally {
    inflightConsume.delete(producerInfo.producer_id);
  }
});

```

## 7. 전체 코드

```tsx
/**
 * ✅ Multi-consume + Resume/Pause + Realtime alert_produced + DOM attach
 * - room_members로 전체 상태 동기화
 * - visibleUserIds(=UI에서 결정) 기반으로 consumes/resumes/pauses 적용
 * - room:new_user / room:alert_produced 실시간 반영
 * - consume 완료 즉시 <video>/<audio> element에 연결
 *
 * ⚠️ 전제:
 * - socket.emitWithAck 사용 가능 (socket.io-client v4 + ack wrapper)
 * - mediasoup-client Device/Transport 초기화는 외부에서 완료되어 있고,
 *   room:joined, recvTransport, device 준비 후 initRoomSync() 호출한다고 가정
 */

import * as mediasoupClient from "mediasoup-client";

// ---------------------------
// Types
// ---------------------------
type MemberProviderInfo = {
  provider_id: string;
  kind: "audio" | "video";
  type: "mic" | "cam";
  is_paused: boolean;
};

type MemberState = {
  user_id: string;
  nickname: string;
  profile_path: string | null;
  is_guest: boolean;
  cam: MemberProviderInfo | null;
  mic: MemberProviderInfo | null;
};

type VisibleMember = {
  user_id: string;
  cam: MemberProviderInfo | null;
  mic: MemberProviderInfo | null;
};

type ProducerInfo = {
  producer_id: string;
  user_id: string;
  status: "user" | "main";
  kind: "audio" | "video";
  type: "mic" | "cam" | "screen_video" | "screen_audio";
  nickname: string;
  is_paused: boolean;
};

type ConsumerInfo = {
  producer_id: string;
  consumer_id: string;
  kind: "audio" | "video";
  rtpParameters: any;
  // 서버가 더 내려주면 확장 가능
};

// consumer 상태관리
type ConsumerEntry = {
  producer_id: string;
  consumer: mediasoupClient.types.Consumer;
  element: HTMLMediaElement | null;
  meta: {
    user_id?: string;
    type?: string;
    status?: "user" | "main";
    kind?: "audio" | "video";
  };
};

// room_members 응답(너 문서 구조 유지)
type GetRoomMembersResult = {
  main: {
    main: any | null;
    sub: any | null;
  } | null;
  members: MemberState[];
};

// socket 타입은 프로젝트에 맞게
type SocketLike = {
  on: (ev: string, cb: (...args: any[]) => void) => void;
  off?: (ev: string, cb?: (...args: any[]) => void) => void;
  emit: (ev: string, ...args: any[]) => void;
  emitWithAck: (ev: string, payload?: any) => Promise<any>;
};

// ---------------------------
// Factory
// ---------------------------
export function createMediaReceiverController(params: {
  socket: SocketLike;
  device: mediasoupClient.Device;
  recvTransport: mediasoupClient.types.Transport;

  // ✅ 어디에 붙일지
  videoContainer: HTMLElement; // video grid
  audioContainer?: HTMLElement; // hidden audio mount (optional)

  // ✅ UI에서 "현재 화면에 보이는 유저"를 계속 업데이트 해줄 수 있게
  // (예: 페이지네이션/스크롤/그리드 변경)
  getVisibleUserIds: () => string[];
}) {
  const { socket, device, recvTransport, videoContainer, audioContainer, getVisibleUserIds } =
    params;

  // ---------------------------
  // State
  // ---------------------------
  const membersByUserId = new Map<string, MemberState>();
  const consumerMap = new Map<string, ConsumerEntry>(); // producer_id -> entry
  const inflightConsume = new Set<string>(); // producer_id -> inflight

  // ---------------------------
  // DOM attach/detach
  // ---------------------------
  function attachConsumerToElement(
    consumer: mediasoupClient.types.Consumer,
    opts: {
      producerId?: string;
      videoContainer?: HTMLElement;
      audioContainer?: HTMLElement;
    } = {}
  ): HTMLMediaElement {
    const { producerId, videoContainer, audioContainer } = opts;

    const kind: "audio" | "video" = consumer.kind;
    const track = consumer.track;

    const elId = `ms-${kind}-${producerId ?? consumer.producerId ?? consumer.id}`;

    const existing = document.getElementById(elId) as HTMLMediaElement | null;
    const element =
      existing ??
      (kind === "video"
        ? document.createElement("video")
        : document.createElement("audio"));

    element.id = elId;
    element.autoplay = true;
    element.playsInline = true;

    if (kind === "video") {
      (element as HTMLVideoElement).controls = false;
      // 원하면 여기서 className/스타일 지정
    } else {
      // audio는 화면에 보이지 않게
      element.style.display = "none";
    }

    element.srcObject = new MediaStream([track]);

    if (!existing) {
      if (kind === "video") {
        (videoContainer ?? document.body).appendChild(element);
      } else {
        (audioContainer ?? document.body).appendChild(element);
      }
    }

    element.play().catch(() => {
      // autoplay 정책으로 막힐 수 있음(특히 audio)
      // 필요하면 "유저 클릭 후 재시도" 로직을 별도로 둬라.
    });

    return element;
  }

  function detachAndRemoveElement(element: HTMLMediaElement | null) {
    if (!element) return;

    try {
      element.pause();
    } catch {}

    const stream = element.srcObject as MediaStream | null;
    if (stream) stream.getTracks().forEach((t) => t.stop());
    element.srcObject = null;

    if (element.parentElement) element.parentElement.removeChild(element);
  }

  function cleanup(producerId: string) {
    const entry = consumerMap.get(producerId);
    if (!entry) return;

    try {
      entry.consumer.close();
    } catch {}

    detachAndRemoveElement(entry.element);
    consumerMap.delete(producerId);
  }

  function bindConsumerLifecycle(producerId: string, consumer: mediasoupClient.types.Consumer) {
    consumer.on("transportclose", () => cleanup(producerId));
    consumer.on("producerclose", () => cleanup(producerId));
    consumer.on("trackended", () => cleanup(producerId));
  }

  // ---------------------------
  // Visible helpers
  // ---------------------------
  function buildVisibleListFromState(): VisibleMember[] {
    const visibleUserIds = getVisibleUserIds();

    return visibleUserIds
      .map((uid) => membersByUserId.get(uid))
      .filter(Boolean)
      .map((m) => ({
        user_id: m!.user_id,
        cam: m!.cam,
        mic: m!.mic,
      }));
  }

  function buildVisibleProducerIds(visibleMembers: VisibleMember[]): string[] {
    const ids: string[] = [];
    for (const m of visibleMembers) {
      if (m.cam?.provider_id) ids.push(m.cam.provider_id);
      if (m.mic?.provider_id) ids.push(m.mic.provider_id);
    }
    return ids;
  }

  function pickMissingProducerIds(producerIds: string[]) {
    return producerIds.filter((pid) => !consumerMap.has(pid));
  }

  // ---------------------------
  // consumes/resumes/pauses
  // ---------------------------
  async function consumesMissing(params: { producerIds: string[]; status: "user" | "main" }) {
    const missing = pickMissingProducerIds(params.producerIds);
    if (missing.length === 0) return [];

    const payload = {
      transport_id: recvTransport.id,
      producer_infos: missing.map((producer_id) => ({
        producer_id,
        rtpCapabilities: device.rtpCapabilities,
        status: params.status,
      })),
    };

    const ack = await socket.emitWithAck("signaling:ws:consumes", payload);

    const consumerInfos: ConsumerInfo[] = ack?.consumerInfos ?? ack ?? [];
    if (!Array.isArray(consumerInfos)) {
      throw new Error("CONSUMES failed: invalid consumerInfos");
    }

    const createdConsumerIds: string[] = [];

    for (const info of consumerInfos) {
      const producerId = info.producer_id;

      // 방어: 혹시 중복이면 스킵
      if (consumerMap.has(producerId)) continue;

      const consumer = await recvTransport.consume({
        id: info.consumer_id,
        producerId: info.producer_id,
        kind: info.kind,
        rtpParameters: info.rtpParameters,
        appData: { producer_id: producerId, status: params.status },
      });

      bindConsumerLifecycle(producerId, consumer);

      const element = attachConsumerToElement(consumer, {
        producerId,
        videoContainer,
        audioContainer,
      });

      consumerMap.set(producerId, {
        producer_id: producerId,
        consumer,
        element,
        meta: {
          status: params.status,
          kind: info.kind,
        },
      });

      createdConsumerIds.push(consumer.id);
    }

    return createdConsumerIds;
  }

  async function resumesByProducerIds(producerIds: string[]) {
    const consumerIds = producerIds
      .map((pid) => consumerMap.get(pid)?.consumer?.id)
      .filter(Boolean);

    if (consumerIds.length === 0) return;

    await socket.emitWithAck("signaling:ws:resumes", { consumer_ids: consumerIds });
  }

  async function pausesByProducerIds(producerIds: string[]) {
    const consumerIds = producerIds
      .map((pid) => consumerMap.get(pid)?.consumer?.id)
      .filter(Boolean);

    if (consumerIds.length === 0) return;

    await socket.emitWithAck("signaling:ws:pauses", { consumer_ids: consumerIds });
  }

  // ---------------------------
  // applyVisibleMembers (핵심)
  // ---------------------------
  async function applyVisibleMembers(visibleMembers: VisibleMember[]) {
    const nextVisibleProducerIds = buildVisibleProducerIds(visibleMembers);
    const existingProducerIds = Array.from(consumerMap.keys());

    // 화면에서 사라진 것 = pause 대상
    const toPause = existingProducerIds.filter(
      (pid) => !nextVisibleProducerIds.includes(pid)
    );

    // missing만 consumes
    await consumesMissing({ producerIds: nextVisibleProducerIds, status: "user" });

    // 보여야 하는 건 전부 resume
    await resumesByProducerIds(nextVisibleProducerIds);

    // 사라진 건 pause
    await pausesByProducerIds(toPause);
  }

  // ---------------------------
  // room_members 초기 동기화
  // ---------------------------
  async function syncRoomMembersAndApplyVisible() {
    const res = (await socket.emitWithAck("signaling:ws:room_members")) as GetRoomMembersResult;

    // members 상태 갱신
    for (const m of res.members ?? []) {
      membersByUserId.set(m.user_id, m);
    }

    // 초기 visible 적용
    const visibleMembers = buildVisibleListFromState();
    await applyVisibleMembers(visibleMembers);
  }

  // ---------------------------
  // realtime: room:new_user
  // ---------------------------
  function onNewUser(memberInfo: MemberState) {
    // cam/mic은 null 상태로 들어옴
    membersByUserId.set(memberInfo.user_id, memberInfo);

    // 새 유저가 화면에 “보이는 상태”가 되는건 UI 로직(visibleUserIds)에 따라 다름
    // 여기서는 굳이 applyVisibleMembers 강제하지 않아도 되지만,
    // "새 유저가 들어오면 바로 그리드 재계산"이라면 호출해도 OK.
  }

  // ---------------------------
  // realtime: room:alert_produced (핵심)
  // ---------------------------
  function patchMemberByAlertProduced(producerInfo: ProducerInfo) {
    const prev =
      membersByUserId.get(producerInfo.user_id) ??
      ({
        user_id: producerInfo.user_id,
        nickname: producerInfo.nickname,
        profile_path: null,
        is_guest: false,
        cam: null,
        mic: null,
      } satisfies MemberState);

    // cam/mic만 여기서 처리 (screen_*는 main 슬롯 관리에서 별도 처리 권장)
    if (producerInfo.type === "cam") {
      prev.cam = {
        provider_id: producerInfo.producer_id,
        kind: producerInfo.kind,
        type: "cam",
        is_paused: producerInfo.is_paused,
      };
    } else if (producerInfo.type === "mic") {
      prev.mic = {
        provider_id: producerInfo.producer_id,
        kind: producerInfo.kind,
        type: "mic",
        is_paused: producerInfo.is_paused,
      };
    }

    prev.nickname = producerInfo.nickname;
    membersByUserId.set(producerInfo.user_id, prev);
  }

  async function onAlertProduced(producerInfo: ProducerInfo) {
    patchMemberByAlertProduced(producerInfo);

    const visibleUserIds = getVisibleUserIds();
    const isVisible = visibleUserIds.includes(producerInfo.user_id);

    // 화면에 안 보이면 여기서는 굳이 consume하지 않음 (나중에 보이면 applyVisibleMembers에서 처리)
    if (!isVisible) return;

    // 이미 consumer가 있으면 resume만
    if (consumerMap.has(producerInfo.producer_id)) {
      await resumesByProducerIds([producerInfo.producer_id]);
      return;
    }

    // 중복 consume 방지
    if (inflightConsume.has(producerInfo.producer_id)) return;

    inflightConsume.add(producerInfo.producer_id);
    try {
      // ✅ 가장 안정적: 현재 visible 전체를 다시 적용
      const visibleMembers = buildVisibleListFromState();
      await applyVisibleMembers(visibleMembers);
    } finally {
      inflightConsume.delete(producerInfo.producer_id);
    }
  }

  // ---------------------------
  // Public API
  // ---------------------------
  function bindRealtimeHandlers() {
    socket.on("room:new_user", onNewUser);
    socket.on("room:alert_produced", (producerInfo: ProducerInfo) => {
      // fire-and-forget 방지: async 처리
      onAlertProduced(producerInfo).catch(console.error);
    });
  }

  async function initRoomSync() {
    // 1) room_members로 초기 동기화 + 현재 visible 기준 apply
    await syncRoomMembersAndApplyVisible();

    // 2) 실시간 핸들러 바인딩
    bindRealtimeHandlers();
  }

  /**
   * ✅ UI가 바뀔 때(그리드 변경/페이지네이션/스크롤) 호출
   * - visibleUserIds가 바뀐 이후에 실행해줘야 함
   */
  async function refreshVisible() {
    const visibleMembers = buildVisibleListFromState();
    await applyVisibleMembers(visibleMembers);
  }

  /**
   * (선택) 종료 시 정리
   */
  function destroy() {
    // 모든 consumer cleanup
    for (const pid of Array.from(consumerMap.keys())) cleanup(pid);

    // 이벤트 off 필요하면 프로젝트 소켓 래퍼에 맞게 처리
    // socket.off?.("room:new_user", onNewUser);
    // socket.off?.("room:alert_produced", onAlertProduced);
  }

  return {
    initRoomSync,
    refreshVisible,
    destroy,

    // 디버깅용 노출(원하면 제거)
    _membersByUserId: membersByUserId,
    _consumerMap: consumerMap,
  };
}

```

### 사용예시

```tsx
import React, { useEffect, useMemo, useRef, useState } from "react";
import { io } from "socket.io-client";
import * as mediasoupClient from "mediasoup-client";
import { createMediaReceiverController } from "./mediaReceiverController";

export default function Room() {
  const videoRef = useRef<HTMLDivElement>(null);
  const audioRef = useRef<HTMLDivElement>(null);

  // ✅ 예시: UI에서 “현재 보이는 유저”를 계산했다고 가정
  const [visibleUserIds, setVisibleUserIds] = useState<string[]>([]);

  const socket = useMemo(() => {
    const s = io("http://localhost:8080/signal", {
      path: "/api/ws/",
      transports: ["websocket"],
    });

    // 프로젝트에 맞게 emitWithAck 구현 필요(예: Promise 래핑)
    (s as any).emitWithAck = (ev: string, payload?: any) =>
      new Promise((resolve, reject) => {
        s.emit(ev, payload, (ack: any) => resolve(ack));
        setTimeout(() => reject(new Error("ACK_TIMEOUT")), 8000);
      });

    return s as any;
  }, []);

  useEffect(() => {
    if (!videoRef.current) return;

    let controller: any;

    (async () => {
      // -----------------------
      // (1) mediasoup 준비 (가정)
      // - room:joined 받고
      // - device.load(routerRtpCapabilities)
      // - recvTransport 생성
      // -----------------------
      const device = new mediasoupClient.Device();
      // await device.load({ routerRtpCapabilities });
      // const recvTransport = device.createRecvTransport(...)

      // ⚠️ 여기 샘플은 recvTransport/device가 준비되었다고 가정해야 동작
      const recvTransport: any = (window as any).__recvTransport;
      (device as any).rtpCapabilities = (window as any).__rtpCapabilities;

      controller = createMediaReceiverController({
        socket,
        device,
        recvTransport,
        videoContainer: videoRef.current!,
        audioContainer: audioRef.current ?? undefined,
        getVisibleUserIds: () => visibleUserIds,
      });

      await controller.initRoomSync();
    })().catch(console.error);

    return () => controller?.destroy?.();
  }, [socket, visibleUserIds]);

  // ✅ visibleUserIds 변경 후 refreshVisible 호출 (예: 페이지 이동/그리드 변경)
  useEffect(() => {
    // controller가 외부 스코프라면 ref로 들고있고 여기서 controller.refreshVisible() 호출
  }, [visibleUserIds]);

  return (
    <div>
      <div ref={videoRef} style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 8 }} />
      <div ref={audioRef} />
      <button onClick={() => setVisibleUserIds(["user1", "user2", "user3"])}>
        visible 변경 예시
      </button>
    </div>
  );
}

```