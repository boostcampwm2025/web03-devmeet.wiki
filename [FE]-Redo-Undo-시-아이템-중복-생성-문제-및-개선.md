Redo를 실행할 때 동일한 이미지 아이템이 중복 생성되는 문제가 발생하였다. 다른 요소에서는 문제가 일어나지 않았지만 이미지 아이템에 대해 Redo를 실행할때 발생하였고 작은 이미지(약 2KB)도 동일한 문제가 발생하였다. 

Redo 동작 자체는 `Y.UndoManager`에 의해 정상적으로 수행되고 있었다. 그러나 Redo 이후 Yjs 문서 변경에 반응하는 React 렌더링 과정에서 추가적인 로컬 업데이트가 발생하고 있었고, 이 로컬 업데이트가 다시 Yjs 문서를 수정하는 구조가 형성되어 있었다.

발견된 흐름은 아래와 같았다.

```bash
1. UndoManager.redo() 실행
2. Y.Array에 아이템 복원 (origin: undoManager)
3. Yjs observe 이벤트 발생
4. React 컴포넌트 리렌더링
5. 일부 로컬 로직에서 Yjs 업데이트 발생 (origin: local)
6. 동일 ID 아이템이 Y.Array에 다시 추가됨
```

하나의 Redo 동작이 undoManager와 local 두 개의 origin을 가진 Yjs 업데이트로 확장되며 동일한 아이템이 중복 삽입되는 구조였다.

UI 레벨에서 필터링하거나 렌더링을 제어하는 방식으로는 중복 문제가 해결되지 않아 실제 CRDT 데이터(Yjs `Y.Array`) 자체를 정리해야했는데  이를 위해서 Yjs 변경 감지 시점에서 중복 ID를 탐지하고, 중복된 항목을 Yjs 트랜잭션 내부에서 직접 삭제하도록 로직을 추가하였다.

Yjs observe 이벤트가 발생할 때마다 `Y.Array`를 순회하면서 이미 처리된 ID인지 여부를 확인하고, 중복으로 판단된 항목의 인덱스를 수집하며 이후 Yjs 트랜잭션 내부에서 해당 인덱스들을 삭제함으로써, CRDT 데이터 자체를 정리하도록 하였다. 

이 과정이 끝난 뒤에 중복이 제거된 아이템 목록을 React 상태로 반영하도록 구성하였다.

```tsx
const handleYjsChange = () => {
  const yMaps = yItems.toArray();

  const seenIds = new Set<string>();
  const indexesToDelete: number[] = [];
  const uniqueItems: WhiteboardItem[] = [];

  yMaps.forEach((yMap, index) => {
    const item = yMap.toJSON() as WhiteboardItem;

    if (seenIds.has(item.id)) {
      indexesToDelete.push(index);
    } else {
      seenIds.add(item.id);
      uniqueItems.push(item);
    }
  });

  if (indexesToDelete.length > 0) {
    ydoc.transact(() => {
      indexesToDelete.reverse().forEach((index) => {
        yItems.delete(index, 1);
      });
    }, 'cleanup');
  }

  setItems(uniqueItems);
};
```

또한 중복 제거 작업은 사용자 액션의 결과가 아니라, 데이터 일관성을 유지하기 위한 내부 정리 로직이라는 점에서 이 작업은 Undo/Redo 기록에 포함되어서는 안 되며, 여러 번 실행되더라도 항상 동일한 결과를 보장해야 했다.

이를 위해 중복 제거 트랜잭션에는 `cleanup`이라는 별도의 origin을 사용하였다. 이 origin을 사용함으로써 해당 변경은 `Y.UndoManager`의 기록 대상에서 제외되며, 동시에 서버를 통해 모든 클라이언트에 동일하게 전파될 수 있다. 

```tsx
ydoc.transact(() => {
  yItems.delete(index, 1);
}, 'cleanup');

```

결과적으로 Redo/Undo를 반복하더라도 Yjs Y.Array 내부에 중복 아이템이 생성되지 않으며, React 렌더링 단계에서도 key 중복 경고가 발생하지 않는다.