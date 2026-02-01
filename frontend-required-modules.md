# 1. 프론트엔드 필수 설치 모듈

## 1. 필수 설치 모듈

시그널링 서버와 협약을 맺기 위해 프론트엔드는 아래 두 개의 모듈을 **필수로 설치**해야 합니다.

```bash
pnpm add socket.io-client

pnpm add mediasoup-client

```


## 2. socket.io-client

`socket.io-client`는 프론트엔드에서 **시그널링 서버와 WebSocket 통신**을 하기 위해 사용하는 모듈입니다.

```bash
import { io } from "socket.io-client";
```

- 시그널링 서버는 **Socket.IO 기반 WebSocket**을 사용합니다.
- HTTP API가 아닌 **이벤트 기반 통신**을 수행합니다.


## 3. mediasoup-client

`mediasoup-client`는 프론트엔드가 **SFU(MediaSoup) 서버와 WebRTC 협약**을 맺기 위해 사용하는 핵심 모듈입니다.

```bash
import * as mediasoupClient from "mediasoup-client";
```

- SDP / ICE / DTLS 협상
- Producer / Consumer 생성
- RTP Capability 처리

위 과정들은 **모두 프론트엔드에서 mediasoup-client를 통해 직접 수행**됩니다.


## 4. **⚠️ 주의 사항 (pnpm 사용 시)**

`mediasoup`는 **C++ 기반 네이티브 바이너리**를 포함하는 라이브러리입니다.

즉, **단순 컴파일 타임뿐 아니라 런타임에서도 네이티브 빌드 결과물**을 사용합니다.

이로 인해 **pnpm 환경에서는 보안 정책상 빌드가 차단되는 경우**가 발생할 수 있습니다.

### 해결 방법

`pnpm`이 `mediasoup`의 네이티브 빌드를 허용하도록

아래 설정을 **package.json에 추가**해야 합니다. 

```bash
  "pnpm": {
    "onlyBuiltDependencies": [
      "mediasoup",
    ]
  }
```

※ 실제 설정 예시는 `main_backend/package.json`을 참고합니다.


## 5. 정리

- `socket.io-client` → **시그널링 서버 통신용**
- `mediasoup-client` → **SFU(WebRTC) 협약용**
- `pnpm` 사용 시 `mediasoup` 네이티브 빌드 허용 필수

위 항목들이 모두 준비되면,

**프론트엔드는 시그널링 서버와의 협약을 진행할 준비가 완료된 상태**입니다.