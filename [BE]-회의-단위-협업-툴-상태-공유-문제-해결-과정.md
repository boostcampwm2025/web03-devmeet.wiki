# [BE] Yjs 기반 문서 동기화 구조

## 개요

저희 서비스는 **화이트보드와 코드 에디터의 실시간 협업 기능**을 위해 **Yjs**를 사용하고 있습니다.

Yjs는 문서 변경 내용을 **바이트 형태의 update**로 관리하며, 사용자의 수정 사항은 update를 통해 서로 동기화됩니다.

다만 update가 계속 누적되면서,

업데이트를 처리하는 과정에서 **비용이 커지고 동기화가 원활하지 않은 상황**을 확인하게 되었습니다.

이를 개선하기 위해 화이트보드와 코드 에디터 모두에 대해

**비슷한 동기화 흐름을 적용하여 문제를 해결**하였고,

툴의 특성에 따라 일부 설정만 다르게 가져가는 방식으로 구조를 정리하였습니다.

## 흐름

전체적인 동작 흐름은 다음과 같습니다.

- 클라이언트는 현재 문서 상태에 대한 **마지막 index 값**을 가지고 있습니다.
- 업데이트 시, 클라이언트는
    
    **update 데이터와 마지막 index 값**을 함께 서버로 전달합니다.
    
- 서버는 클라이언트가 보낸 index와
    
    현재 서버가 가지고 있는 문서 상태를 비교합니다.
    
    - 값이 다른 경우에는 업데이트를 적용하지 않고, 클라이언트에 **동기화 요청**을 보냅니다.
    - 값이 같은 경우에는 업데이트를 적용하고, 그 결과를 클라이언트에 전달합니다.
- 클라이언트는 동기화를 완료한 뒤 다시 업데이트를 시도합니다.

이 과정을 통해 서버와 클라이언트 간 상태가 다른 경우를 먼저 정리한 뒤,

업데이트를 적용할 수 있도록 구성하였습니다.

<img width="10126" height="8213" alt="image" src="https://github.com/user-attachments/assets/55ea6487-0024-44b1-9435-dc13a7f6218e" />


## 1. redis 자료 구조

Yjs의 update는 **연속적으로 발생하는 특성**을 가지고 있기 때문에,

이를 저장하기 위해 **Redis Stream** 자료 구조를 사용하였습니다.

Redis Stream을 통해 update 데이터를 순서대로 저장하고,

실시간 동기화에 필요한 데이터를 관리하도록 하였습니다.

```tsx
await this.redis.xAdd(streamKey, '*', {
  [CACHE_CODEEDITOR_STREAM_KEY_NAME.UPDATE]: encodeB64(u),
  [CACHE_CODEEDITOR_STREAM_KEY_NAME.TX]: String(Date.now()),
  [CACHE_CODEEDITOR_STREAM_KEY_NAME.USER_ID]: user_id,
});

await this.redis.xAdd(streamKey, '*', {
  [CACHE_WHITEBOARD_STREAM_KEY_NAME.UPDATE]: encodeB64(merged),
  [CACHE_WHITEBOARD_STREAM_KEY_NAME.TX]: String(Date.now()),
  [CACHE_WHITEBOARD_STREAM_KEY_NAME.USER_ID]: user_id,
});
```

스냅샷 정책은 협업 도구의 특성에 따라 다르게 적용하였습니다.

- **화이트보드**
    - 1,000ms가 지나거나
    - update 크기가 2,000을 넘는 경우
- **코드 에디터**
    - update 크기가 300을 넘는 경우

각 조건을 만족하면 스냅샷을 생성하도록 하였습니다.

## 2. 메모리 자료 구조

동기화 성능을 고려하여 Redis 외에도

**메모리 기반 자료 구조를 함께 사용**하였습니다.

Map 자료 구조를 사용하였고,

Redis Stream과 유사하게 update 데이터를 **연속적으로 기록**하는 방식입니다.

도구별 최대 크기는 다음과 같이 설정하였습니다.

- 코드 에디터: 1,000
- 화이트보드: 20,000

각 room은 `room_id`를 기준으로 관리되며,

다음과 같은 형태의 자료 구조를 사용하였습니다.

```tsx
export type UpdateEntry = {
  seq: number; // 단조증가
  update: Uint8Array;
};

export type YjsWhiteboardRoomEntry = {
  doc: Y.Doc;
  seq: number;
  ringSize: number;
  ring: Array<UpdateEntry | undefined>;
  baseSeq: number;
};

export type YjsRoomEntry = {
  doc: Y.Doc;
  seq: number;

  // 고정 배열로 사용할 예정이다.
  ring: Array<UpdateEntry | undefined>;
  ringSize: number;
};
```

이를 통해 자주 발생하는 동기화 요청에 대해

Redis 접근을 줄이고, 빠르게 처리할 수 있도록 구성하였습니다.

## 3. 초기 데이터 요청

초기 데이터 요청 시에는

먼저 **메모리에 데이터가 있는지 확인**하고,

존재하지 않는 경우에만 Redis에서 데이터를 가져오도록 하였습니다.

웹소켓 연결이 준비되면 클라이언트가 `yjs-ready` 이벤트를 전송하고,

서버는 이에 응답하여 초기 데이터를 전달합니다.

```tsx
if (!syncState.current.readySent) {
  syncState.current.readySent = true;
  socket.emit('yjs-ready');
}
  
@SubscribeMessage('yjs-ready')
async onReady(@ConnectedSocket() client: Socket) {
  if (client.data.__yjsReadySent) return;
  client.data.__yjsReadySent = true;

  const payload: ToolBackendPayload = client.data.payload;
  const full = await this.codeeditorService.ensureDocFromRedis(payload.room_id);

  client.emit('yjs-init', {
    update: Buffer.from(full.update),
    seq: full.seq,
    origin: 'INIT',
  });
}
```

## 4. 데이터 업데이트

클라이언트는 update 요청 시

**마지막 index 값과 update 데이터**를 함께 서버에 전달합니다.

- 서버의 index와 클라이언트의 index가 같으면 업데이트를 적용하고,
    
    같은 소켓 채널을 사용하는 다른 사용자에게 전달합니다.
    
- index가 다른 경우에는 업데이트를 적용하지 않고,
    
    클라이언트에 동기화를 요청합니다.
    
- 클라이언트는 동기화 완료 후 다시 update를 시도합니다.

프론트엔드에서는 ack 상태를 관리하여

중복 전송을 방지하도록 처리하였습니다.

```tsx
socket.on('yjs-update', onYjsRemoteUpdate);

const onYdocUpdate = (update: Uint8Array, origin: unknown) => {
  if (origin === remoteOrigin) return;
  if (syncState.current.suppressSend) return;

  syncState.current.dirty = true;

  // ack 기다리는 중이면 쌓지 않고 표시만
  if (syncState.current.awaitingAck) return;

  syncState.current.awaitingAck = true;
  syncState.current.dirty = false;

  const payload: YjsUpdateClientPayload = {
    last_seq: syncState.current.lastSeq,
    update,
  };
  socket.emit('yjs-update', payload);
};
```

## 5. 스냅샷

업데이트를 적용한 이후에는

Redis Stream과 메모리 상태를 함께 확인하고,

설정된 조건에 따라 스냅샷을 생성합니다.

- 코드 에디터: index 300 초과 시
- 화이트보드: index 2,000 초과 또는 1,000ms 경과 시

Redis에서는 `XTRIM`을 사용하여

Stream 크기를 다음과 같이 유지하였습니다.

- 코드 에디터: 1,000
- 화이트보드: 20,000

```tsx
    await this.redis.xAdd(streamKey, '*', {
      [CACHE_CODEEDITOR_STREAM_KEY_NAME.UPDATE]: encodeB64(u),
      [CACHE_CODEEDITOR_STREAM_KEY_NAME.TX]: String(Date.now()),
      [CACHE_CODEEDITOR_STREAM_KEY_NAME.USER_ID]: user_id,
    });
    
    tx.hSet(snapKey, {
      [CACHE_CODEEDITOR_SNAPSHOT_KEY_NAME.SNAP]: snapB64,
      [CACHE_CODEEDITOR_SNAPSHOT_KEY_NAME.IDX]: idx,
      [CACHE_CODEEDITOR_SNAPSHOT_KEY_NAME.TX]: ts,
    });
    
    tx.xTrim(streamKey, 'MAXLEN', STREAM_MAXLEN, { strategyModifier: '~' });
```