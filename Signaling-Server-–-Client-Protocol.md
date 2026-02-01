이 문서는 WebRTC 기반 회의 시스템에서  
Signaling 서버와 클라이언트 간의 연결 및 미디어 제어 규약을 정의합니다.

---

## Overview

- Signaling 서버는 WebSocket 기반으로 동작합니다.
- 클라이언트는 회의 입장부터 미디어 송수신까지
  단계적으로 상태를 전이합니다.

---

## Flow Index

1. [프론트엔드 필수 설치 모듈](./frontend-required-modules)
2. [웹소켓 연결 규약](./websocket-protocol)
3. [방 가입](./join-room)
4. [SDP + ICE + DTLS 방 입장 확정](./webrtc-handshake)
5. [PRODUCE (마이크 / 카메라 / 화면 공유)](./produce)
6. [CONSUME / RESUME](./consume-resume)
7. [CONSUMES / RESUMES](./consumes-resumes)
8. [카메라 · 마이크 · 화면공유 ON / OFF](./media-toggle)
