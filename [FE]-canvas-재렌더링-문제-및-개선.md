## **마우스 움직임 시** canvas **재렌더링**

동시 편집을 위해 Yjs Awareness를 도입하여 다른 사용자의 마우스 위치를 실시간으로 시각화하는 기능을 구현하였다. 이후 사용자의 커서 이동과 같은 awareness 이벤트가 발생할 때마다 Canvas 컴포넌트 전체가 반복적으로 재렌더링되는 문제가 발생하였다.

<img width="501" height="417" alt="image" src="https://github.com/user-attachments/assets/9a1202f6-33fe-4442-83dd-077ff9189f94" />

각 유저의 커서 정보는 `users` 상태에 저장되어 있었는데, 이 상태는 다른 사용자의 커서 이동이나 선택 변경과 같이 매우 자주 변경된다. 그러나 Canvas 컴포넌트가 이 `users` 상태를 직접 구독하고 있었기 때문에, 원격 커서가 이동할 때마다 Canvas 전체가 재렌더링되는 구조가 형성되어 있었다.

이 구조로 인해 커서 이동 시 렌더링이 다음과 같은 흐름으로 이어졌다.

```bash
커서 이동
 → awareness 변경
 → users 상태 변경
 → Canvas 재렌더링
 → 모든 캔버스 아이템 재렌더링
```

Canvas는 모든 캔버스 아이템을 렌더링하는 컴포넌트이므로, 마우스 움직임과 같이 빈번하게 발생하는 이벤트에 의해 재렌더링될 경우 성능 저하가 발생할 수밖에 없었다.

또한 `useWhiteboardAwarenessStore()`를 통해 store의 함수(`updateUser`, `setMyUserId`)를 직접 구독하고 있었는데,

```tsx

const { updateUser, setMyUserId } = useWhiteboardAwarenessStore();
```

 Zustand에서는 상태 업데이트 시 store에 포함된 값들이 함께 변경되기 때문에, awareness 이벤트가 발생할 때마다 함수 구독으로 인한 불필요한 컴포넌트 재렌더링이 추가로 발생하고 있었다.

```tsx

// Zustand 내부
set((state) => ({
  users: newUsers,
  // 함수들도 새로 생성됨
  updateUser: (userId, data) => { /* ... */ },
  setMyUserId: (userId) => { /* ... */ },
}));
```

`updateUser` 로직에서는 실제 값이 변경되지 않았음에도 불구하고 매번 새로운 `Map`을 생성하여 상태를 갱신하고 있었다.

```tsx
updateUser: (userId, data) => {
  const newUsers = new Map(state.users);
  newUsers.set(userId, { ...user, ...data });
  return { users: newUsers };
}
```

동일한 데이터가 반복 전달되는 경우에도 매번 새로운 Map을 생성하여 상태가 변경된 것으로 인식되었고, 이로 인해 불필요한 렌더링이 발생하였다.

React Profiler 분석 결과, 커서 이동 시 RemoteCursors 컴포넌트뿐 아니라 Canvas 컴포넌트까지 함께 재렌더링되고 있었음을 확인하였다.

<img width="1119" height="382" alt="image" src="https://github.com/user-attachments/assets/102967d5-65b8-479a-a42f-1f7498697b36" />

먼저 개선을 위해 자주 변경되는 사용자 awareness 정보와 Canvas 렌더링 로직을 분리하였다.  Canvas는 다른 사용자의 커서 정보가 필요하지 않고. 커서는 별도의 UI 레이어에서 표시하면 되기 때문이다. 

Canvas는 실제 캔버스 렌더링에 필요한 최소한의 상태만 구독하도록 제한하고, 원격 커서와 같이 자주 변경되는 UI 요소는 별도의 `RemoteCursors` 컴포넌트로 분리하였다.

이를 통해 `users` 상태 변경이 Canvas 렌더링에 직접적인 영향을 주지 않도록 구조를 개선하였다.

```tsx
export default function RemoteCursors() {
  // 커서 렌더링에 필요한 상태만 구독
  const users = useWhiteboardAwarenessStore((state) => state.users);
  const myUserId = useWhiteboardAwarenessStore((state) => state.myUserId);
  const stageScale = useWhiteboardLocalStore((state) => state.stageScale);
  const stagePos = useWhiteboardLocalStore((state) => state.stagePos);

  return (
    <>
      {Array.from(users.values()).map((user) => {
        if (user.id === myUserId || !user.cursor) return null;

        const screenX = user.cursor.x * stageScale + stagePos.x;
        const screenY = user.cursor.y * stageScale + stagePos.y;

        return (
          <RemoteCursor
            key={user.id}
            x={screenX}
            y={screenY}
            color={user.color}
            name={user.name}
          />
        );
      })}
    </>
  );
}
```

Zustand store의 함수를 컴포넌트에서 직접 구독하는 방식 대신, `getState()`를 통해 필요한 시점에만 명시적으로 호출하도록 변경하였다.

전

```tsx
const { updateUser, setMyUserId } = useWhiteboardAwarenessStore();

socket.on('init-user', ({ userId }) => {
  setMyUserId(userId);
});

awareness.on('change', () => {
  states.forEach((state) => {
    updateUser(state.user.id, {
      /* ... */
    });
  });
});

```

후

```tsx
socket.on('init-user', ({ userId }: { userId: string }) => {
  useWhiteboardAwarenessStore.getState().setMyUserId(userId);
});

awareness.on('change', () => {
  const states = awareness.getStates();

  states.forEach((state) => {
    if (!state.user) return;

    useWhiteboardAwarenessStore.getState().updateUser(state.user.id, {
      id: state.user.id,
      name: state.user.name,
      color: state.user.color,
      cursor: state.cursor || null,
      selectedId: state.selectedId || null,
    });
  });
});
```

또한 awareness 이벤트는 동일한 데이터가 반복적으로 전달되는 경우가 많았고, 기존 구현에서는 값이 실제로 변경되지 않았더라도 매번 새로운 `users` 상태를 생성하고 있었다. 이로 인해 의미 없는 상태 변경과 재렌더링이 발생하고 있었다.

이를 방지하기 위해 `updateUser` 내부에서 기존 값과의 변경 여부를 먼저 판단한 뒤, 실제 변경이 있는 경우에만 상태를 갱신하도록 로직을 수정하였다.

```tsx
// frontend/src/store/useWhiteboardAwarenessStore.ts
updateUser: (userId, data) =>
  set((state) => {
    const user = state.users.get(userId);

    // 기존 사용자 업데이트
    if (user) {
      const hasChanged =
        (data.name !== undefined && data.name !== user.name) ||
        (data.color !== undefined && data.color !== user.color) ||
        (data.selectedId !== undefined && data.selectedId !== user.selectedId) ||
        (data.cursor !== undefined &&
          (!user.cursor ||
            !data.cursor ||
            data.cursor.x !== user.cursor.x ||
            data.cursor.y !== user.cursor.y));

      // 변경이 없으면 상태 유지
      if (!hasChanged) return state;

      const users = new Map(state.users);
      users.set(userId, { ...user, ...data });
      return { users };
    }

    // 신규 사용자 추가
    const users = new Map(state.users);
    users.set(userId, {
      id: userId,
      name: data.name || 'Anonymous',
      color: data.color || '#000000',
      cursor: data.cursor || null,
      selectedId: data.selectedId || null,
    });

    return { users };
  }),

```

변경 후 React Profiler로 다시 확인해 본 결과, 커서 이동 시 `RemoteCursors` 컴포넌트만 재렌더링되었으며, Canvas 컴포넌트는 다시 재렌더링 되지 않았다.

<img width="1119" height="354" alt="image" src="https://github.com/user-attachments/assets/e7b48fa3-797e-4d24-a016-570654265364" />

## 줌/펜 시 canvas 재렌더링

줌/펜 기능에도 유사한 문제가 있었다. 화이트보드에서 마우스 휠을 이용해 줌(확대/축소)하거나 드래그로 팬(이동)할 때, 캔버스가 재렌더링되는 현상을 발견하였는데

https://github.com/user-attachments/assets/6b98839b-723e-407c-8468-92f8af6b31ec


먼저 문제의 원인은 Canvas 컴포넌트가 `stageScale`과 `stagePos` 상태를 직접 구독하고 있었다는 점이었다.

줌/팬 동작이 발생할 때마다 `stageScale`, `stagePos` 값은 자주 변경되는데, Canvas가 이 상태들을 구독하고 있었기 때문에 값이 변경될 때마다 Canvas 컴포넌트 전체가 재렌더링되었다. 그 결과 Canvas 하위에 렌더링된 모든 아이템까지 함께 재렌더링되는 구조가 형성되어 있었다.

```tsx
export default function Canvas() {
  const stageScale = useWhiteboardLocalStore((state) => state.stageScale);
  const stagePos = useWhiteboardLocalStore((state) => state.stagePos);

  return (
    <Stage>
      <Layer>
        {items.map((item) => (
          <RenderItem key={item.id} item={item} />
        ))}
      </Layer>
    </Stage>
  );
}
```

이와 같은 구조에서는 줌/팬과 같은 사용자 상호작용이 발생할 때마다 Canvas 전체 렌더 트리가 반복적으로 다시 실행될 수밖에 없었다.

이를 해결하기 위해 Canvas 렌더링과 Stage 변환 로직을 분리하였다.

Konva의 `Stage`는 내부적으로 위치와 스케일 상태를 관리할 수 있기 때문에, React의 상태 변경을 거치지 않고 Stage 인스턴스를 직접 조작하면 재렌더링 없이도 줌/팬을 구현할 수 있다. 

이에 따라 Canvas 컴포넌트는 더 이상 `stageScale`, `stagePos`를 구독하지 않도록 수정하고, 줌/팬 이벤트 발생 시 Konva Stage를 직접 조작하도록 구조를 변경하였다.

Store에는 최종 변환 상태만 저장하고, 해당 상태 변경이 Canvas 재렌더링으로 이어지지 않도록 변경함으로써 불필요한 렌더링을 제거하였다.

https://github.com/user-attachments/assets/bfe31153-c7d0-48a8-b41f-58276b58bbcf


