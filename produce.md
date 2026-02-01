# 5. PRODUCE (마이크 / 카메라 / 화면 공유)

## 목적

`PRODUCE`는 클라이언트가 자신의 미디어 트랙(마이크 / 카메라 / 화면 공유)을

SFU로 **업로드(produce)** 하기 위한 이벤트입니다.

PRODUCE가 성공하면,

서버는 **방 전체에 “새로운 producer가 생성되었다”** 는 사실을 알립니다.

이는 Zoom이나 Google Meet에서

누군가 마이크를 켜거나, 카메라를 켜거나, 화면 공유를 시작했을 때

다른 참가자들에게 알림이 가는 것과 동일한 개념입니다.

## 선행 조건

PRODUCE는 사용자가 실제로 **미디어 송출을 시작할 때** 사용되는 요청입니다.

따라서 아래 조건이 반드시 선행되어야 합니다.

- `room:joined` 이벤트 수신 완료
- `sendTransport` 가 정상적으로 생성되고
    
    **DTLS 핸드셰이크가 가능한 상태**
    

> 즉, initMediasoupTransports() (4번 참조) 까지 정상적으로 완료된 이후에만
> 
> 
> PRODUCE를 호출해야 합니다.
> 

## 구현 개요

PRODUCE는 **socket에 직접 이벤트를 보내는 방식이 아닙니다.**

프론트엔드는 미리 생성해 둔 `sendTransport` 를 통해

**“이 트랙을 송출하겠다”** 는 의사를 표현하고,

그 과정에서 mediasoup-client가 내부적으로 필요한 정보를 수집합니다.

이때 실제로 서버에 보내지는 이벤트는

`sendTransport.produce()` 내부에서 발생하는

`transport.on("produce")` 콜백을 통해 이루어집니다.

## 구현 방법

### Payload

```tsx
  transport_id: string; // sendTransport.id
  kind: "audio" | "video";
  type: "mic" | "cam" | "screen_video" | "screen_audio";
  rtpParameters: any; 
```

### 필드 설명

- `transport_id`
    - 반드시 **sendTransport.id**
    - recvTransport를 사용해서 produce 하면 안 됩니다.
- `kind`
    - 미디어 종류 (`audio` | `video`)
- `type`
    - 같은 kind라도 용도를 명확히 구분하기 위한 값
    - `"mic" | "cam" | "screen_video" | "screen_audio"`
- `rtpParameters`
    - mediasoup-client가 트랙을 분석해서 생성한 RTP 정보

## PRODUCE 성공 시 서버 응답

PRODUCE 요청이 성공하면 서버는 다음 정보를 반환합니다.

```tsx
  producer_id : string;
  user_id : string; // producer를 한 user_id가 보내집니다. 
  status : "user" | "main";
  kind : "audio" | "video"; // 개인에 produce이면 user이고 만약 전체적인 producing이면 main
  type : "mic" | "cam" | "screen_video" | "screen_audio";
```

이 정보는 두 가지 방식으로 사용됩니다.

1. **요청한 클라이언트**
    - 자신의 producer 상태를 관리하기 위해 사용
2. **다른 클라이언트**
    - `room:alert_produced` 이벤트를 통해 전달됨

## 방 전체 브로드캐스트

PRODUCE가 성공하면,

방에 있는 모든 사용자에게 아래 이벤트가 전송됩니다.

```tsx
socket.on("room:alert_produced", (producerInfo) => {
  // 다른 유저가 새로운 producer를 만들었음
  // 이 producer_id를 기반으로 CONSUME를 수행해야 함
});
```

## 프론트용 코드

아래 코드는 **그대로 사용하셔도 됩니다.**

입력 값으로는 `socket`, `sendTransport` 를 전달하시면 되고,

반환되는 함수들을 UI 버튼에 연결하여 사용하시면 됩니다.

### 반환되는 함수 설명

1. `produceMic()`
    
    → 마이크(audio) 송출을 시작하는 함수
    
2. `produceCam()`
    
    → 카메라(video) 송출을 시작하는 함수
    
3. `produceScreenVideo()`
    
    → 화면 공유(video)를 시작하는 함수
    
4. `produceScreenAudio()`
    
    → 화면 공유 시 시스템 오디오(audio)를 함께 송출하는 함수
    

```tsx
/**
 * sendTransport에 produce 핸들러를 바인딩하고,
 * track을 produce하는 헬퍼 함수들을 반환합니다.
 */
export function createProducerHelpers({ socket, sendTransport }) {
  // 1) transport produce 이벤트 처리
  sendTransport.on(
    "produce",
    async ({ kind, rtpParameters, appData }, callback, errback) => {
      try {
        const type = appData?.type; // "mic" | "cam" | "screen_video" | "screen_audio"

        const res = await socket.emitWithAck("signaling:ws:produce", {
          transport_id: sendTransport.id,
          kind,
          type,
          rtpParameters,
        });

        const id =
          res?.producerInfo?.producer_id ??
          res?.producerInfo?.id;

        if (!id) {
          throw new Error("PRODUCE failed: missing producer id");
        }
				
				// mediasoup 자체 함수
        callback({ id });
      } catch (e) {
        errback(e);
      }
    }
  );

  // 2) 실제 track produce 함수들
  const produceMic = (track) =>
    sendTransport.produce({
      track,
      appData: { type: "mic" },
    });

  const produceCam = (track) =>
    sendTransport.produce({
      track,
      appData: { type: "cam" },
    });

  const produceScreenVideo = (track) =>
    sendTransport.produce({
      track,
      appData: { type: "screen_video" },
    });

  const produceScreenAudio = (track) =>
    sendTransport.produce({
      track,
      appData: { type: "screen_audio" },
    });

  return {
    produceMic,
    produceCam,
    produceScreenVideo,
    produceScreenAudio,
  };
}

```

## track 설명

`track`은 브라우저의 WebRTC 표준 객체인

**`MediaStreamTrack`** 입니다.

브라우저의 `navigator.mediaDevices` API를 통해 얻을 수 있습니다.

- 마이크 / 카메라 track 얻기

```tsx
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true,
});

// 각각 아까 produceMic, produceCam에 입력하면 된다. 배열은 숫자로 내가 다른 device를 쓰고
// 싶다면 변경하면 된다. (구현에 따라서 번호만 바꾸면 그만)
const audioTrack = stream.getAudioTracks()[0];
const videoTrack = stream.getVideoTracks()[0];
```

- 화면 공유 track 얻기.

```tsx
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: true, // 브라우저에 따라 지원 여부 다름
});

// 각각 마찬가지로 대입하면 됩니다. 
const screenVideoTrack = stream.getVideoTracks()[0];
const screenAudioTrack = stream.getAudioTracks()[0];
```

## 화면 공유 안정 처리

화면 공유의 경우,

**서버 정책상 이미 다른 사용자가 화면 공유 중이면 PRODUCE가 거절될 수 있습니다.**

하지만 이때도 브라우저는 **이미 화면 캡처를 시작한 상태**이기 때문에,

별도의 처리를 하지 않으면 사용자는

“화면 공유가 켜진 것처럼 보이지만 아무도 못 보는 상태”를 겪게 됩니다.

이를 방지하기 위해,

**PRODUCE 실패 시  track을 stop() 해야 합니다.**

```tsx
async function startScreenShare({ produceScreenVideo, produceScreenAudio }) {
  // 1) 화면 캡처 먼저 얻음
  const stream = await navigator.mediaDevices.getDisplayMedia({
    video: true,
    audio: true,
  });

  const videoTrack = stream.getVideoTracks()[0];
  const audioTrack = stream.getAudioTracks()[0] ?? null;

  let videoProducer = null;
  let audioProducer = null;

  try {
    // 2) produce 시도 (여기서 서버가 막으면 예외 발생)
    videoProducer = await produceScreenVideo(videoTrack);

    // (선택) 오디오도 함께 보낼 경우
    if (audioTrack) {
      audioProducer = await produceScreenAudio(audioTrack);
    }

    // 3) 사용자가 공유 종료하면 producer/track 정리
    videoTrack.onended = () => {
      try { videoProducer?.close(); } catch {}
      try { audioProducer?.close(); } catch {}
      try { videoTrack.stop(); } catch {}
      try { audioTrack?.stop(); } catch {}
    };

    return { stream, videoProducer, audioProducer };
  } catch (e) {
    // ✅ 여기서가 핵심: 실패하면 캡처 자체를 종료해야 함
    try { videoProducer?.close(); } catch {}
    try { audioProducer?.close(); } catch {}

    try { videoTrack?.stop(); } catch {}
    try { audioTrack?.stop(); } catch {}

    // stream에 남은 트랙도 전부 stop
    try {
      stream.getTracks().forEach((t) => t.stop());
    } catch {}

    throw e; // UI에서 메시지 띄우게 다시 throw
  }
}

```

## 상태 관리

아래는 유저의 producers를 실제로 관리하는 방법을 추천드리는 바입니다.

```tsx
const producers = {
  mic: null,
  cam: null,
  screenVideo: null,
  screenAudio: null,
};

producers.mic = await produceMic(track);
```