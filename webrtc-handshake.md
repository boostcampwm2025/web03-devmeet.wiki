# 4. SDP + ICE + DTLS 방 입장 확정

### 1. WebRTC 협상 단계 (SDP → ICE → DTLS)

이 단계는 **시그널링(WebSocket)** 을 통해 SFU와의 WebRTC 연결을 준비하는 과정입니다.

JOIN_ROOM 이후, 프론트엔드는 반드시 아래 3개 이벤트를 순서대로 수행해야 합니다.

- `signaling:ws:negotiate_sdp`
- `signaling:ws:negotiate_ice` (send / recv 2회)
- `signaling:ws:dtls_handshake` (send / recv 각각 transport connect 시점에 수행)

> 이 3개 흐름은 mediasoup-client의 표준 패턴에 가깝기 때문에,
> 
> 
> **아래 코드를 거의 그대로 복사해서 사용**하는 것을 권장합니다.
> 

### 전체 코드 (Transport 초기화 함수)

- 아래 함수로 반환되는 값에 상태 관리를 해주시면 됩니다.

- `device`
- `sendTransport`
- `recvTransport`

```tsx
import * as mediasoupClient from "mediasoup-client";

// 아래 함수에 socket을 대입해서 나오는 device, sendTransport, recvTransport를 사용하시면 됩니다.
export async function initMediasoupTransports(socket) {
  // 1) NEGOTIATE_SDP: router rtpCapabilities 받기
  const sdpRes = await socket.emitWithAck("signaling:ws:negotiate_sdp");
  if (!sdpRes?.rtpCapabilities) {
    throw new Error("NEGOTIATE_SDP failed: missing rtpCapabilities");
  }

  // 2) Device 준비
  const device = new mediasoupClient.Device();
  await device.load({ routerRtpCapabilities: sdpRes.rtpCapabilities });

  // 3) NEGOTIATE_ICE (send)
  const sendRes = await socket.emitWithAck("signaling:ws:negotiate_ice", {
    type: "send",
  });
  if (!sendRes?.transportOptions) {
    throw new Error("NEGOTIATE_ICE(send) failed: missing transportOptions");
  }
  const sendTransport = device.createSendTransport(sendRes.transportOptions);

  // 4) NEGOTIATE_ICE (recv)
  const recvRes = await socket.emitWithAck("signaling:ws:negotiate_ice", {
    type: "recv",
  });
  if (!recvRes?.transportOptions) {
    throw new Error("NEGOTIATE_ICE(recv) failed: missing transportOptions");
  }
  const recvTransport = device.createRecvTransport(recvRes.transportOptions);

  // 5) DTLS_HANDSHAKE 연결 핸들러 공통 함수
  const bindDtlsHandshake = (transport, type) => {
    transport.on("connect", async ({ dtlsParameters }, callback, errback) => {
      try {
        await socket.emitWithAck("signaling:ws:dtls_handshake", {
          type,
          transport_id: transport.id,
          dtlsParameters,
        });
        callback();
      } catch (e) {
        errback(e);
      }
    });
  };

  bindDtlsHandshake(sendTransport, "send");
  bindDtlsHandshake(recvTransport, "recv");

  // (선택) 디버깅/모니터링용 상태 이벤트
  sendTransport.on("connectionstatechange", (state) => {
    // connecting | connected | failed | disconnected | closed
    // console.log("sendTransport state:", state);
  });
  recvTransport.on("connectionstatechange", (state) => {
    // console.log("recvTransport state:", state);
  });

  return { device, sendTransport, recvTransport };
}

```

## Transport 관리에 대한 주의사항

이 함수는 **단순한 유틸 함수가 아니라 WebRTC의 핵심 진입점**입니다.

- `sendTransport`
    - 내 오디오 / 비디오 / 화면을 **전송**하는 용도
- `recvTransport`
    - 다른 사용자의 미디어를 **수신**하는 용도

이 두 transport는 이후:

- `produce`
- `consume`
- `resume / pause`

모든 WebRTC 동작의 기반이 되므로,

**전역 상태 / context / store 등에서 반드시 상태 관리**를 해주셔야 합니다.

### 구현을 먼저 추천하는 이유

이 과정은 SDP / ICE / DTLS 개념이 섞여 있어 처음부터 전부 이해하려 하면 난해할 수 있습니다.

따라서 **일단 구현을 먼저 하고,** 이후에 하나씩 따라가며 이해하는 방식이 훨씬 부담이 적습니다. 

### 1) NEGOTIATE_SDP

### 목적

SFU Router가 가진 `rtpCapabilities` 를 받아서, 프론트의 `mediasoup-client.Device` 를 초기화합니다.

```tsx
const { ok, rtpCapabilities } = await socket.emitWithAck(
  "signaling:ws:negotiate_sdp"
);
```

- 프론트 처리 (Device load)

rtpCapabilities을 매개변수로 입력해주시면 됩니다.

```tsx
const device = new mediasoupClient.Device();
await device.load({ routerRtpCapabilities: rtpCapabilities });
```

### 2) NEGOTIATE_ICE (send / recv)

### 목적

SFU와 WebRTC 연결을 위한 **Transport 옵션(ICE/DTLS 후보 포함)** 을 받아

`sendTransport` 와 `recvTransport` 를 생성합니다.

> 프론트는 send / recv를 반드시 분리해서 관리해야 합니다.
> 

### send / recv 차이

WebRTC 연결에서는 역할이 다른 **두 개의 연결**이 필요합니다.

- `send`
    - 내 미디어를 SFU로 보내는 연결
- `recv`
    - SFU로부터 미디어를 받는 연결

프론트엔드는 이 두 transport를 **상황에 맞게 명확히 구분**하여 사용해야 합니다.

### send transport 생성

```tsx
const { transportOptions } = await socket.emitWithAck(
  "signaling:ws:negotiate_ice",
  { type: "send" }
);
const sendTransport = device.createSendTransport(transportOptions);
```

### recv transport 생성

```tsx
const { transportOptions } = await socket.emitWithAck(
  "signaling:ws:negotiate_ice",
  { type: "recv" }
);

const recvTransport = device.createRecvTransport(transportOptions);
```

### 3) DTLS_HANDSHAKE

### 목적

Transport가 DTLS 연결을 시작할 때, `dtlsParameters` 를 서버로 전달해

SFU 쪽 transport를 `connect()` 시키는 단계입니다.

📌 중요한 점

- 이 요청은 프론트가 “직접 호출하는 버튼 액션”이 아니라,
- `transport.on("connect")` 이벤트가 발생했을 때 자동으로 수행되어야 합니다.

### sendTransport DTLS

```tsx
sendTransport.on("connect", async ({ dtlsParameters }, callback, errback) => {
  try {
    await socket.emitWithAck("signaling:ws:dtls_handshake", {
      type: "send",
      transport_id: sendTransport.id,
      dtlsParameters,
    });
    callback();
  } catch (e) {
    errback(e);
  }
});
```

### recvTransport DTLS

```tsx
recvTransport.on("connect", async ({ dtlsParameters }, callback, errback) => {
  try {
    await socket.emitWithAck("signaling:ws:dtls_handshake", {
      type: "recv",
      transport_id: recvTransport.id,
      dtlsParameters,
    });
    callback();
  } catch (e) {
    errback(e);
  }
});
```

## 여기까지 완료되면?

- 이제 프론트는 SFU와의 WebRTC 연결 기반이 준비된 상태입니다.
- 이후부터는 WebSocket이 아니라 **Transport / Producer / Consumer 객체**를 중심으로 미디어 송수신이 진행됩니다.
- 전체방에 제가 입장했다는 알림이 가게 됩니다.
- webrtc 트래픽을 보내고 싶다면 이 transport를 이용해서 보내면 됨으로 이 transport에 대한 상태관리가 필요합니다.