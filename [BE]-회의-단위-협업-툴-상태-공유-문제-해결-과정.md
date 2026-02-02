## 개요

저희 서비스는 **main_backend**와 **tool_backend**로 나뉘어 구성되어 있습니다.

- **main_backend**에서는
    
    방 관리, 시그널링 서버, SFU 서버와 같이
    
    회의 전반의 상태를 관리하는 역할을 담당합니다.
    
- **tool_backend**에서는
    
    화이트보드, 코드 에디터 등
    
    실제 협업 툴에 대한 처리를 담당합니다.
    

사용자가 협업 툴을 이용하기 위해서는

**tool_backend와 웹소켓 연결**을 맺어야 합니다.

다만 MSA 구조이다 보니,

해당 요청이 **유효한 유저인지**,

그리고 **실제로 방에 속한 유저인지에 대한 검증 과정**이 필요했습니다.

이 검증은 방과 유저 정보를 가장 잘 알고 있는 **main_backend**에서 처리하는 것이 적절하다고 판단하였습니다.

이에 따라 main_backend에서 **JWT를 발급**하고,

tool_backend에서는 **JWK를 이용해 이를 검증**하는 방식으로 접근하였습니다.

## 흐름

전체적인 흐름은 다음과 같습니다.

1. 클라이언트는 main_backend에 요청을 보내
    - 현재 유저가 방에 존재하는지
    - 해당 방에서 코드 에디터나 화면 공유와 같은 **main_producer**가 이미 실행 중인지
        
        를 확인합니다.
        
2. main_backend는 위 정보를 바탕으로 payload를 생성하고,
    
    **private key를 이용해 JWT를 서명**합니다.
    
3. 클라이언트는 이 JWT 토큰을 가지고
    
    tool_backend에 웹소켓 연결을 요청합니다.
    
    (HTTP 핸드셰이킹 단계에서 전달)
    
4. tool_backend는 JWK를 이용해 JWT를 검증하고,
    
    payload를 기준으로 연결을 허용합니다.
    
5. 만약 해당 요청이 **main_producer**라면,
    
    tool_backend는 Kafka를 통해
    
    `codeeditor.enter` 또는 `whiteboard.enter` 이벤트를 전달합니다.
    
6. Kafka를 통해 전달된 이벤트는 다시 main_backend로 전달되며,
    
    main_backend는 최초 요청인지 여부를 JWT 기준으로 확인합니다.
    
7. 검증이 완료되면,
    
    같은 방에 있는 다른 유저들에게도
    
    새로운 JWT 토큰을 전달하고
    
    해당 유저들이 tool_backend에 접속할 수 있도록 합니다
    
<img width="926" height="739" alt="image" src="https://github.com/user-attachments/assets/024ef140-fde4-43ef-ba0b-eeb57b8f66b4" />

## **유저 확인 및 main_producer 관리**

서비스 기획 단계에서,

하나의 방에는 **하나의 메인 화면(코드 에디터 또는 화이트보드)** 만

실행되도록 설계하였습니다.

이를 관리하기 위해 방의 실시간 상태는 **Redis**에서 관리하였습니다.

각 방에는 다음과 같은 key를 두었습니다.

- `main_producer`
- `sub_producer`

각 producer 정보는 `HSET`을 사용하여 저장하였으며,

중복 저장이 발생하지 않도록 처리하였습니다.

만약 방에 main_producer가 비어 있는 경우에만

새로운 main_producer를 등록하고,

방 정보와 유저 정보를 기반으로 payload를 생성한 뒤

JWK 기반으로 JWT를 발급하였습니다.

```tsx
.setSubject(payload.user_id)
.setJti(randomUUID())
.setIssuedAt(now)
.setExpirationTime(now + ttlSec)
.sign(privateKey);
```

## **웹소켓 연결을 위한 HTTP 핸드셰이킹**

클라이언트는 tool_backend에 웹소켓 연결을 요청하면서

HTTP 핸드셰이킹 단계에서 **JWT 토큰을 함께 전달**합니다.

tool_backend는 다음 과정을 거칩니다.

- JWK를 이용해 JWT를 검증
- payload 정보를 기반으로 방 정보 저장
- clientType이 `main`인 경우 Kafka에 enter 이벤트 전달
- 검증이 완료되면 웹소켓 연결 허용

```tsx
if (payload.clientType === 'main') {
  this.kafkaService.emit(EVENT_STREAM_NAME.WHITEBOARD_ENTER, { ... });
}
```

## Kafka → main_backend 전달

Kafka는 전달받은 데이터를 main_backend로 다시 전달합니다.

main_backend는 Redis에 저장된 ticket과 전달된 JWT를 비교합니다.

- ticket이 일치하면 요청을 허용
- 일치하지 않으면 요청을 거절

허용된 경우에는

같은 방에 있는 유저들에게 새로운 JWT 토큰을 전달합니다.

한 번 사용된 ticket은 Redis에서 제거하여

**중복 요청을 방지**하였습니다.

이 검증 과정은 Redis Lua Script를 이용해

**검증과 삭제를 한 번에 처리**하도록 구현하였습니다.

```tsx
const LUA_VERIFY_AND_DELETE_TOOL_TICKET = `
-- KEYS[1] = namespaceInfo (hash key)
-- ARGV[1] = field_main_producer
-- ARGV[2] = field_tool_ticket
-- ARGV[3] = expected_user_id
-- ARGV[4] = expected_tool
-- ARGV[5] = presented_ticket

local key = KEYS[1]
local fProducer = ARGV[1]
local fTicket = ARGV[2]
local userId = ARGV[3]
local tool = ARGV[4]
local ticket = ARGV[5]

local producerJson = redis.call("HGET", key, fProducer)
if not producerJson then
  return {0, "NO_PRODUCER"}
end

local storedTicket = redis.call("HGET", key, fTicket)
if not storedTicket then
  return {0, "NO_TICKET"}
end

if storedTicket ~= ticket then
  return {0, "TICKET_MISMATCH"}
end

local ok, producer = pcall(cjson.decode, producerJson)
if not ok or not producer then
  return {0, "PRODUCER_JSON_INVALID"}
end

if producer["user_id"] ~= userId then
  return {0, "USER_MISMATCH"}
end

if producer["tool"] ~= tool then
  return {0, "TOOL_MISMATCH"}
end

redis.call("HDEL", key, fTicket)

return {1, "OK"}
`;
@Injectable()
export class CheckToolTicketFromRedis extends SelectDataFromCache<RedisClientType<any, any>> {
  constructor(@Inject(REDIS_SERVER) cache: RedisClientType<any, any>) {
    super(cache);
  }

  // namespace는 room_id, keyname은 user_id:tool:ticket 이렇게 온다.
  async select({ namespace, keyName }: { namespace: string; keyName: string }): Promise<boolean> {
    const room_id: string = namespace;
    const [user_id, tool, ticket] = keyName.split(':');

    if (!user_id || !tool || !ticket) throw new NotAllowToolPayload();

    const roomInfoNamespace: string = `${CACHE_ROOM_NAMESPACE_NAME.CACHE_ROOM}:${room_id}:${CACHE_ROOM_SUB_NAMESPACE_NAME.INFO}`;

    const res = (await this.cache.eval(LUA_VERIFY_AND_DELETE_TOOL_TICKET, {
      keys: [roomInfoNamespace],
      arguments: [
        CACHE_ROOM_INFO_KEY_NAME.MAIN_PRODUCER,
        CACHE_ROOM_INFO_KEY_NAME.TOOL_TICKET,
        user_id.trim(),
        tool.trim(),
        ticket.trim(),
      ],
    })) as [number, string];

    const ok = res[0] === 1;
    if (ok) return true;

    const reason = res[1];
    switch (reason) {
      case 'NO_TICKET':
      case 'TICKET_MISMATCH':
        throw new NotAllowToolTicket();

      case 'NO_PRODUCER':
      case 'USER_MISMATCH':
      case 'TOOL_MISMATCH':
        throw new NotAllowToolPayload();

      default:
        throw new NotAllowToolTicket();
    }
  }
}
```

## 개선점에 대한 생각

글을 다시 정리하면서,

당시에는 충분히 고려하지 못했던 부분도 발견할 수 있었습니다.

초기 요청을 보낸 유저가

**조작된 ticket을 전달할 경우**,

tool_backend에 접근할 가능성이 있다는 점입니다.

다시 설계한다면,

이러한 상황에서 단순히 요청을 거절하는 것이 아니라

**웹소켓 연결 자체를 종료하는 방향**으로

Saga 패턴을 활용한 보완 전략을 고려할 것 같습니다.

## **툴 종료 흐름**

툴 종료 시에는

main_backend를 기준으로 상태를 정리한 후

tool_backend에 종료를 전달하는 방식으로 설계하였습니다.

흐름은 다음과 같습니다.

1. main_producer가 툴 종료 요청을 보냅니다.
2. main_backend는
    - 해당 유저가 방에 있는지
    - 해당 툴이 main_producer인지
        
        를 확인합니다.
        
3. 검증이 완료되면 main_producer 정보를 삭제합니다.
4. Kafka를 통해 `tool.left` 이벤트를 전달합니다.
5. tool_backend는 같은 방에 있는 유저들의 웹소켓 연결을 해제합니다.

```tsx
@SubscribeMessage(WEBSOCKET_SIGNALING_EVENT_NAME.DISCONNECT_TOOL)
async disconnectToolGateway(
  @ConnectedSocket() client: Socket,
  @MessageBody() validate: DisConnectToolTypeValidate,
) {
  try {
    await this.signalingService.disconnectTool(client, validate.tool);

    return { ok: true };
  } catch (err) {
    this.logger.error(err);
    throw new WsException({ message: err.message ?? '에러 발생', status: err.status ?? 500 });
  }
}

async execute(dto: DisConnectToolDto): Promise<void> {
  // 1. 이 유저가 방에 있는지 해당 tool이 실제로 main_producer에 있는지 ( 선택 - 주인만 닫게 할 수 있다. )
  const checked: boolean = await this.checkUserPaylodFromCache.select({
    namespace: dto.room_id,
    keyName: `${dto.user_id}:${dto.tool}`,
  });
  if (!checked) throw new NotAllowRoomMemberOne();

  // 2. main_producer를 삭제한다.
  const deleted: boolean = await this.deleteMainContentsToCache.deleteNamespace(dto.room_id);
  if (!deleted) throw new NotAllowRoomDataUpdate();

  // 3. 이벤트를 전송한다.
  this.stream.emit(this.toolLeftTopicName, dto);
}
```

## 툴 종료 개선점

코드 에디터의 경우 큰 문제는 없었으나,

화이트보드에서는 Kafka 이벤트 전달이 지연되거나

정상적으로 전달되지 않는 상황이 발생하였습니다.

이로 인해 종료까지의 딜레이가 커지는 문제가 있었습니다.

이를 보완하기 위해 화이트보드의 경우에는

기존 Kafka 기반 흐름은 유지하되,

추가로 **tool_backend에 직접 종료 요청을 전달**하도록 수정하였습니다.

이를 통해 Kafka 전달 여부와 관계없이

같은 방에 속한 모든 유저의 웹소켓 연결이

의도한 시점에 종료되도록 보완하였습니다.

```tsx
@SubscribeMessage(WHITEBOARD_EVENT_NAME.DISCONNECT_WHITEBOARD)
disconnectWhiteboard(@ConnectedSocket() client: Socket) {
  try {
    this.whiteboardSocket.disconnectWhiteboardRoom(client.data.payload.room_id);
  } catch (err) {
    this.logger.error(`Whiteboard Disconnect Error : ${err}`);
  }
}
```