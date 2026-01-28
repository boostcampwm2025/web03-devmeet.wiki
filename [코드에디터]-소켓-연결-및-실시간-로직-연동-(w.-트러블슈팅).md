## 구현 방식에 대한 선택

### 초기에 고려했던 y-socket.io

기존에 Yjs 기반으로 작성된 프론트엔드 코드를 크게 변경하지 않고자 했기 때문에 y-socket.io를 고려했었습니다. 

- Yjs의 핵심은 클라이언트 간의 데이터 동기화입니다.
- `y-socket.io`는 Yjs 공식 생태계에서 권장하는 라이브러리로, 개발자가 복잡한 바이너리 통신이나 동기화 프로토콜(Sync Step 1, 2)을 직접 설계하지 않아도 되게끔 추상화되어 있었습니다.

### 직접 구현하는 방향을 선택한 이유

라이브러리의 내부 구조와 환경적인 제약 때문에 직접 구현하는 게 더 효율적이라는 판단을 내렸습니다.

1. 네이티브 의존성 및 환경 호환성 문제 (Critical)
    - `leveldown`과 같은 네이티브 모듈 빌드 에러(No native build was found)가 발생했습니다.
    - 최신 Node.js v22 버전과 Apple Silicon(M1/M2) 환경에서, 오래된 네이티브 라이브러리에 의존하는 y-socket.io가 호환되지 않았습니다. 이를 해결하기 위해 라이브러리 내부 코드를 수정하거나 환경을 낮추는 것은 기술 부채를 쌓는 일이라고 판단했습니다.
2. 편리한 커스터마이징과 제어권 확보 위함
    - 라이브러리가 내부적으로 사용하는 이벤트 이름(ex. yjs-update, awareness-update)이나 데이터 처리를 직접적으로 통제하고 싶었습니다.
3. 성능 및 리소스 최적화
    - `y-socket.io` 서버 라이브러리는 문서의 전체 상태를 서버 메모리에 유지하는 무거운 로직을 포함합니다. 우리의 목적이 "중계(Relay)"와 "실시간 동기화"라면, 굳이 무거운 서버 라이브러리를 쓰지 않고 NestJS의 Gateway 기능을 활용하는 것이 서버 리소스를 훨씬 적게 사용한다고 생각했습니다.

## Backend: NestJS Gateway (codeeditor.gateway.ts)

기존 transform 코드에서 추가한 로직을 집중적으로 설명하겠습니다.

### **handleConnection (초기화 및 동기화)**

```jsx
  // 연결 완료 후
  async handleConnection(client: Socket) {
    const payload: ToolBackendPayload = client.data.payload;
    if (!payload) {
      client.disconnect(true);
      return;
    }

    const roomName = `room-${payload.room_id}`;
    client.join(roomName);
    
    client.data.roomName = roomName; // 룸캐싱해주기 (성능 최적화용)

    client.emit('init-user', {
      userId: payload.user_id,
    });

    // 방에 이미 사람이 있다면, 그중 한 명에게 최신 상태(Sync Step)를 요청
    client.to(roomName).emit('request-sync');

    ...

    client.emit(CODEEDITOR_CLIENT_EVENT_NAME.PERMISSION, { ok: true });
  }
```

- `client.join(roomName)`: 같은 `room_id`를 가진 사용자들을 하나의 가상 채널(Room)로 묶습니다.
- `client.emit('init-user')`: 인증된 사용자의 ID를 클라이언트에게 다시 알려주어 에디터 커서 정보로 사용하게 합니다. → 사용자 커서 이름표용 (초기에 한번)
- `client.to(roomName).emit('request-sync')`: 새로운 유저가 들어오면 기존 유저 중 한 명에게 "현재까지 작성된 전체 문서를 달라"고 요청하여 초기 상태를 맞춥니다.

### handleYjsUpdate

```jsx
  @SubscribeMessage('yjs-update')
  handleYjsUpdate(
    @ConnectedSocket() client: Socket,
    @MessageBody() update: Buffer, // Yjs 데이터는 바이너리
  ) {
    try {
      // 1. 데이터 검증 (데이터가 없으면 즉시 종료)
      if (!update || update.length === 0) return;

      // 2. 캐싱된 룸 이름 사용 (성능 최적화)
      const roomName = client.data.roomName;

      // 3. 브로드캐스트
      // volatile을 붙이면 전송 실패 시 재시도하지 않아 실시간 성능에 유리함
      client.to(roomName).volatile.emit('yjs-update', update);
    } catch (error) {
      this.logger.error(`Yjs Update Error: ${error.message}`);
    }
  }
```

사용자가 타이핑할 때 발생하는 차분(Delta) 데이터를 받아 같은 방의 다른 사람들에게 실시간으로 브로드캐스팅합니다. 데이터 형식은 효율을 위해 바이너리(Buffer)를 유지합니다.

- **`volatile.emit` 사용**
    
    ⇒ `Socket.io`에서 `volatile` 플래그를 쓰면, 클라이언트가 데이터를 받을 준비가 안 되었을 때 데이터를 큐에 쌓지 않고 즉시 버립니다. 실시간 에디팅에서는 이전 위치보다 "현재 위치"가 중요하므로 성능 향상에 큰 도움이 됩니다.
    

### handleAwarenessUpdate

커서 위치, 유저 상태 등 일시적인 정보(Awareness)를 중계합니다.

```jsx
  @SubscribeMessage('awareness-update')
  handleAwarenessUpdate(@ConnectedSocket() client: Socket, @MessageBody() update: Buffer) {
    try {
      if (!update) return;
      // Awareness 정보는 유실되어도 무방하므로 volatile 사용 권장
      client.to(client.data.roomName).volatile.emit('awareness-update', update);
    } catch (error) {
      this.logger.error(`Awareness Update Error: ${error.message}`);
    }
  }
```

---

## Frontend: Next.js + Monaco Editor (CodeEditor.tsx)

프론트엔드는 **Yjs 문서 객체와 Monaco 에디터를 바인딩**하고, 소켓을 통해 데이터를 송수신합니다.

### 주요 코드 설명

- **기초 객체 초기화 (handleMount):**
    - Y.Doc(): 공유 데이터의 원본이 되는 공유 문서 객체입니다.
    - Awareness: 커서 위치 등 "현재 누가 무엇을 하는가"에 대한 상태 관리 객체입니다.
- **Socket.io 연결 및 핸들러:**
    - ydoc.on('update'): 내 에디터의 수정사항을 바이너리로 변환해 서버로 쏩니다.
    - socket.on('yjs-update'): 서버에서 온 남의 수정사항을 내 ydoc에 병합(applyUpdate)합니다.
    - socket.on('init-user'): 서버가 공인한 내 유저 정보를 받아 커서 이름으로 등록합니다.
- **MonacoBinding:**
    - yText와 에디터의 model을 연결하여, 텍스트 입력과 Yjs 데이터 변경이 양방향으로 자동 동기화되게 합니다.
- **커서 렌더링 로직 (updateRemoteDecorations):**
    - 다른 유저의 lineNumber, column 정보를 바탕으로 Monaco의 DecorationsCollection을 생성하여 시각적인 커서와 닉네임 라벨을 그려줍니다.
- **최적화 (requestAnimationFrame):**
    - 커서 위치 전송 시 과도한 소켓 통신을 방지하기 위해 브라우저의 프레임 속도에 맞춰 전송 빈도를 조절합니다.
- **클린업 (cleanupRef):**
    - 컴포넌트가 사라질 때 소켓 연결을 끊고, 생성된 데코레이션과 스타일 태그를 제거하여 메모리 누수를 방지합니다.

### 실시간 동기화 흐름

1. **접속**: 클라이언트가 서버에 연결 시도 → 서버가 유저 정보 확인 후 `init-user` 전송.
2. **동기화 요청**: 서버가 방 안의 기존 유저들에게 `request-sync` 요청.
3. **초기 데이터 수신**: 기존 유저가 보낸 전체 문서(`fullUpdate`)를 서버를 통해 새 유저가 수신.
4. **편집 중계**: 사용자 A 타이핑 → `ydoc` 업데이트 → 서버 전송 → 서버가 사용자 B에게 전달 → 사용자 B의 에디터에 반영.

---

### 유저 정보 초기화

```jsx
socket.on('init-user', ({ userId }: { userId: string }) => {
  awareness.setLocalState({
    user: {
      name: userId,
      role: 'viewer',
      color: colorFromClientId(ydoc.clientID).cursor,
    },
    cursor: null,
  });
});
```

- **서버 인증 정보 반영**: 서버로부터 전달받은 신뢰할 수 있는 `userId`를 Yjs Awareness 상태에 등록합니다.
- **개인화 설정**: 이 정보가 등록되어야만 다른 사용자의 화면에서 내 커서 위에 내 이름표와 고유 색상이 나타납니다

### 로컬 변경사항 전송 (ydoc.on 'update')

```jsx
ydoc.on('update', (update: Uint8Array) => {
  socket.emit('yjs-update', update);
});
```

- **차분(Delta) 데이터 전송**: 내가 에디터에 타이핑을 하면 Yjs가 변경된 부분만 추출하여 `Uint8Array` 바이너리로 만듭니다. 이를 서버에 `yjs-update` 이벤트로 쏩니다.
- **최적화**: 전체 문서를 보내는 것이 아니라 변경된 **바이트 데이터**만 보내므로 트래픽이 매우 적습니다.

### 커서 상태 전송 (awareness.on 'update')

```jsx
awareness.on('update', () => {
  const update = awarenessProtocol.encodeAwarenessUpdate(awareness, [ydoc.clientID]);
  socket.emit('awareness-update', update);
});
```

- **상태 인코딩**: 내 커서 위치가 바뀔 때마다 `awarenessProtocol`을 사용하여 바이너리로 압축합니다.
    - `awarenessProtocol`을 사용한 이유는 Yjs의 Awareness 상태(커서 위치, 유저 정보 등)를 네트워크를 통해 전송 가능한 바이너리 포맷으로 "인코딩(직렬화)"하기 위해서입니다.
- **부분 전송**: `[ydoc.clientID]`를 인자로 주어, 다른 사람의 정보는 제외하고 오직 **나의 상태 변화**만 효율적으로 추출하여 전송합니다.

<aside>

**[awareness 객체에 대하여]**

`awareness` 객체는 내부적으로 모든 접속자의 상태를 담고 있는 복잡한 JavaScript 객체입니다.

- **직렬화 필요**: 네트워크를 통해 데이터를 보낼 때는 이를 `Uint8Array`(바이너리) 형태로 바꿔야 합니다.
- **부분 업데이트**: `encodeAwarenessUpdate(awareness, [ydoc.clientID])` 함수의 두 번째 인자인 `[ydoc.clientID]`는 **"내 정보만"** 골라서 인코딩하겠다는 뜻입니다.
- **효과**: 다른 사람들의 정보까지 중복해서 보낼 필요 없이, 내 커서가 움직였을 때 **내 변화만 작게 압축**해서 보낼 수 있어 트래픽이 획기적으로 줄어듭니다.
- **유효 기간 관리**
    
    Awareness 정보는 실제 문서 데이터와 달리 일시적입니다.
    
    - 유저가 탭을 닫거나 연결이 끊기면 해당 커서는 사라져야 합니다.
    - `awarenessProtocol`은 내부적으로 타임스탬프와 클라이언트 ID를 관리하며, 일정 시간 업데이트가 없는 유저를 자동으로 목록에서 지워주는 로직을 포함하고 있습니다. 단순히 JSON으로 위치만 보내면 이런 사후 처리를 직접 다 구현해야 합니다.
</aside>

<aside>

Yjs는 데이터 충돌을 방지하기 위해 독자적인 CRDT(Conflict-free Replicated Data Type) 알고리즘을 씁니다.

- `awarenessProtocol.encodeAwarenessUpdate`: 이 함수는 데이터를 보낼 때 Yjs가 해석할 수 있는 특수한 바이너리 포맷으로 만듭니다.
- `awarenessProtocol.applyAwarenessUpdate`: 받는 쪽(상대방)에서 이 함수를 써야만, 깨진 바이너리가 아닌 정상적인 유저 상태로 복원됩니다.
</aside>

### 원격 데이터 수신 반영 (socket.on 'yjs-update' & 'awareness-update')

```jsx
socket.on('yjs-update', (update: ArrayBuffer) => {
  Y.applyUpdate(ydoc, new Uint8Array(update));
});

socket.on('awareness-update', (update: ArrayBuffer) => {
  awarenessProtocol.applyAwarenessUpdate(awareness, new Uint8Array(update), socket);
});
```

- **바이너리 복구**: 소켓(ArrayBuffer)으로 들어온 데이터를 Yjs가 이해할 수 있는 `Uint8Array`로 감싸서 넘겨줍니다.
- **자동 병합**: `applyUpdate` 함수는 원격에서 온 수정사항을 내 로컬 문서와 충돌 없이 병합합니다. 이후 `MonacoBinding`에 의해 에디터 화면이 자동으로 갱신됩니다.

### 초기 동기화 응답 (socket.on 'request-sync')

```jsx
socket.on('request-sync', () => {
  const fullUpdate = Y.encodeStateAsUpdate(ydoc);
  socket.emit('yjs-update', fullUpdate);
});
```

- **상태 제공자 역할**: 방에 새로 들어온 유저가 있을 때 서버의 요청을 받아, 내가 가진 현재 전체 문서 상태를 인코딩해서 보내줍니다.
- **무상태 서버 보완**: 서버가 문서를 저장하지 않더라도, 기존 접속자로부터 데이터를 받아옴으로써 **Peer-to-Peer 방식의 초기 데이터 동기화**가 완성됩니다.

### 커서 위치 갱신 최적화 (onDidChangeCursorPosition)

```jsx
editor.onDidChangeCursorPosition((e) => {
  if (cursorFrame) return;
  cursorFrame = requestAnimationFrame(() => {
    awareness.setLocalStateField('cursor', {
      lineNumber: e.position.lineNumber,
      column: e.position.column,
    });
    cursorFrame = null;
  });
});
```

- **Throttle 처리**: 사용자가 빠르게 움직일 때 발생하는 수많은 이벤트를 모두 보내지 않고, `requestAnimationFrame`을 통해 브라우저의 렌더링 프레임(보통 초당 60회)에 맞춰 전송 빈도를 조절하여 네트워크 부하를 줄입니다.