# 6. CONSUME / RESUME (실시간 미디어 구독 및 수신)

## CONSUME / RESUME (상대 미디어 수신)

다른 사용자가 PRODUCE(마이크 / 카메라 / 화면 공유)를 시작했을 때,

프론트엔드는 해당 producer를 **구독(consuming)** 하여 실제 미디어 트래픽을 수신해야 합니다.

이 수신 로직에는 **두 가지 방식**이 존재합니다.

### 두 가지 CONSUME 방식

- **`signaling:ws:consume` + `signaling:ws:resume`**
    - 단일 producer를 구독
    - 실시간 PRODUCE 이벤트에 즉시 반응하기에 적합
    - 구조가 단순하고 직관적
- **`signaling:ws:consumes` + `signaling:ws:resumes`**
    - 여러 producer를 한 번에 구독
    - 방 입장 직후, 기존 참여자들의 producer를 일괄 처리할 때 유리
    - producer 수가 많을수록 효율적

이 문서에서는 **실시간 처리에 적합한 단일 consume 방식**을 먼저 설명하고,

뒤에서 전체 방 인원 동기화와 함께 `consumes` 방식에 대해 설명합니다.

## 선행 조건

CONSUME를 수행하기 위해서는 아래 조건들이 반드시 충족되어야 합니다.

- `room:joined` 이벤트 수신 완료
- `recvTransport` 생성 완료
- `device` (`mediasoupClient.Device`) 초기화 완료

## 전체 흐름 요약

1. 다른 사용자가 PRODUCE를 수행
2. 서버가 `room:alert_produced` 이벤트를 브로드캐스트
3. 프론트엔드가 해당 producer 정보를 기반으로 CONSUME 요청
4. mediasoup-client Consumer 생성
5. RESUME 호출로 실제 RTP 패킷 수신 시작
6. `<audio>` 또는 `<video>` 엘리먼트에 연결하여 재생

## 1. 새로운 PRODUCE 알림 수신

어떤 사용자가 마이크 / 카메라 / 화면 공유를 시작하면

서버는 방 전체에 아래 이벤트를 전달합니다.

```tsx
socket.on("room:alert_produced", async (producerInfo) => {
  // producerInfo.producer_id 를 기반으로 CONSUME 진행
});

const producerInfo = {
  producer_id : string;
  user_id : string;
  status : "user" | "main";
  kind : "audio" | "video"; 
  type : "mic" | "cam" | "screen_video" | "screen_audio";
  nickname : string;
  is_paused : boolean; // producer_id는 있으나 잠시 끈 상태 
}
```

### 필드 설명

- **producer_id**
    - 서버에서 생성된 producer의 고유 식별자입니다.
    - 이후 CONSUME 과정에서 해당 값을 기준으로 consumer를 생성합니다.
- **user_id**
    - 해당 producer를 생성한 사용자의 ID입니다.
- **status**
    - `main`: 화면 공유 등 **main_producer**로 사용되는 producer
    - `user`: 일반 사용자가 생성한 개인 producer
- **nickname**
    - producer를 생성한 사용자의 닉네임입니다.
    - 기능 동작에는 직접적인 영향은 없으며, **UI/UX 표시 목적**으로 포함됩니다.
- **is_paused**
    - `true`: producer_id는 존재하지만 현재 일시 중단(paused)된 상태
    - `false`: 현재 정상적으로 송출 중인 상태
    - 본 섹션에서는 `is_paused`를 직접 사용하지 않으며,
        
        **on/off 처리 로직에서 자세히 다룰 예정**입니다.
        
        (이 단계에서는 크게 신경 쓰지 않으셔도 됩니다.)
        

## 2. CONSUME 요청 (consumer 생성 요청)

프론트엔드는 위 정보를 바탕으로

`signaling:ws:consume` 이벤트를 서버에 요청합니다.

```tsx
{
  transport_id: string;      // recvTransport.id
  producer_id: string;       // 구독 대상 producer id
  rtpCapabilities: object;   // device.rtpCapabilities
  status: "user" | "main";   // 원하는 구독 범주(정책)
}
```

주의 사항

- `transport_id`는 반드시 **recvTransport.id**
- `rtpCapabilities`는 반드시 **device.rtpCapabilities**

## 3. mediasoup-client Consumer 생성

서버로부터 받은 `consumerInfo`를 이용해

프론트엔드는 실제 mediasoup-client `Consumer`를 생성합니다.

```tsx
const { consumerInfo } = await socket.emitWithAck("signaling:ws:consume", {
  transport_id: recvTransport.id,
  producer_id: producerInfo.producer_id,
  rtpCapabilities: device.rtpCapabilities,
  status: producerInfo.status, // 보통 서버가 준 status 그대로 사용
});

const consumer = await recvTransport.consume({
  id: consumerInfo.consumer_id,          // 서버가 만든 consumer id
  producerId: consumerInfo.producer_id,  // 대상 producer id
  kind: consumerInfo.kind,               // "audio" | "video"
  rtpParameters: consumerInfo.rtpParameters
});
```

## 4. RESUME (실제 패킷 수신 시작)

consumer는 생성 직후에는 **pause 상태**로 존재합니다.

이는 프론트엔드가 준비되기 전에

불필요한 RTP 패킷을 받지 않기 위한 구조입니다.

프론트엔드가 준비되었을 때 아래 이벤트를 호출해야

실제 미디어 수신이 시작됩니다.

```tsx
await socket.emitWithAck("signaling:ws:resume", {
  consumer_id: consumer.id,
});
```

## 5. MediaStream으로 변환하여 재생

`consumer.track`은 브라우저의 `MediaStreamTrack` 입니다.

이를 `MediaStream`으로 감싸 `<audio>` 또는 `<video>` 엘리먼트에 연결합니다.

### 오디오 재생 (mic, screen_audio)

```tsx
function attachAudio(consumer) {
  const stream = new MediaStream([consumer.track]);
  const audioEl = document.createElement("audio");
  audioEl.srcObject = stream;
  audioEl.autoplay = true;
  audioEl.playsInline = true;
  document.body.appendChild(audioEl);
  return audioEl;
}

```

### 비디오 재생 (cam, screen_video)

```tsx
function attachVideo(consumer) {
  const stream = new MediaStream([consumer.track]);
  const videoEl = document.createElement("video");
  videoEl.srcObject = stream;
  videoEl.autoplay = true;
  videoEl.playsInline = true;
  document.body.appendChild(videoEl);
  return videoEl;
}
```

## 6. 프론트엔드 헬퍼 코드 (단일 CONSUME)

아래 함수는 **producer 1개를 수신하는 전체 과정을 캡슐화**한 헬퍼입니다.

```tsx
export function createConsumeHelpers({ socket, device, recvTransport }) {
  /**
   * producer 1개 구독
   * - consume 요청
   * - recvTransport.consume()
   * - resume 요청
   * - audio/video element에 연결까지 수행
   */
  const consumeOne = async ({ producerInfo }) => {
    // 1) 서버에 consume 요청
    const { consumerInfo } = await socket.emitWithAck("signaling:ws:consume", {
      transport_id: recvTransport.id,
      producer_id: producerInfo.producer_id,
      rtpCapabilities: device.rtpCapabilities,
      status: producerInfo.status, // "user" | "main"
    });

    if (!consumerInfo) throw new Error("CONSUME failed: missing consumerInfo");

    // 2) mediasoup-client consumer 생성
    const consumer = await recvTransport.consume({
      id: consumerInfo.consumer_id,
      producerId: consumerInfo.producer_id,
      kind: consumerInfo.kind,
      rtpParameters: consumerInfo.rtpParameters,
      appData: {
        user_id: consumerInfo.user_id,
        type: consumerInfo.type,
        status: consumerInfo.status,
      },
    });

    // 3) 서버에 resume 요청 (패킷 수신 시작)
    await socket.emitWithAck("signaling:ws:resume", {
      consumer_id: consumer.id,
    });

    // 4) 엘리먼트 연결
    const stream = new MediaStream([consumer.track]);

    let el = null;
    if (consumer.kind === "audio") {
      const audio = document.createElement("audio");
      audio.srcObject = stream;
      audio.autoplay = true;
      audio.playsInline = true;
      el = audio;
    } else {
      const video = document.createElement("video");
      video.srcObject = stream;
      video.autoplay = true;
      video.playsInline = true;
      el = video;
    }

    return { consumer, element: el };
  };

  return { consumeOne };
}

```

### 실제 사용방법

- 아래 consumer, el은 모두 상태관리가 필요합니다.

```tsx
const { consumeOne } = createConsumeHelpers({
  socket,
  device,
  recvTransport,
});

socket.on("room:alert_produced", async (producerInfo) => {
  await consumeOne({ producerInfo }); // 요청이 들어왔다.
});
```