## 문제상황

아래 영상과 같이, 이미지 컴포넌트일 때만 스크롤이 최하단까지 내려가지 않았습니다. 

https://github.com/user-attachments/assets/0efa2fcf-5b28-4b19-bcc1-f1dd1ea430b3

 
텍스트, 비디오 컴포넌트는 전송 시 스크롤이 적절하게 내려갔지만, 이미지 전송 시에만 스크롤이 끝까지 내려가지 않는 문제가 발생해 비동기 리소스 로딩 관련 레이아웃 시점에 대한 문제가 있음을 의심했습니다.

<br/>


## 문제 원인 분석

문제 원인을 분석하기 위해 현재 스크롤 동작 구조를 다시 살펴보았습니다. 문제와 직접적으로 관련된 로직은 다음과 같습니다.

### ChatModal.tsx

```tsx
  // 메시지 수신 시 스크롤 처리
  useEffect(() => {
    if (!scrollRef.current || messages.length === 0) return;

    ...

    const lastMessage = messages[messages.length - 1];
    const isMyMessage = lastMessage.userId === userId;

    if (isMyMessage || isAtBottomRef.current) {
      scrollToBottom(isMyMessage); // 이때는 브라우저가 이미지를 로드중임
      setScrollBtn(false);
    } else {
      setScrollBtn(true);
    }

  }, [messages, userId]);
```

즉, 메시지가 추가되면 → messages가 변경되면서 → useEffect가 실행되고 → scrollToBottom()이 실행되는 구조입니다.

다시 정리하면, 텍스트 및 파일, 비디오 컴포넌트들의 렌더링 과정은 `DOM 렌더링 → 높이 확정 → scrollHeight 확정 → scrollToBottom 동작`의 흐름으로 이어지고 있었습니다.

### Next Image

현재 코드에서 이미지를 띄우기 위해 'next/image'의 Image 컴포넌트를 사용하고 있었고, 그렇다보니 이미지의 Layout Shift 문제를 고려하지 못했던 것이었습니다. 이미지는 텍스트나 고정된 크기를 가진 비디오 태그와 달리, **데이터가 완전히 로드되기 전까지는 높이를 알 수 없습니다.**

```tsx
<Image
  width={400}
  height={300}
  className="h-auto w-full object-contain"
  src={content.fileUrl as string}
  alt={content.filename}
/>
```

ChatListItem.tsx 내부에서 이미지를 띄우기 위해 위와 같이 UI를 그렸었습니다. 결국 생각해보면, 실제 동작은 아래와 같은 흐름으로 이어지는 걸 깨달았습니다.

1. 리액트가 DOM을 먼저 그리게 됩니다.
2. Next Image에서 실제 이미지 로딩은 비동기입니다.
3. 로딩이 완료되고 나서야 실제 높이가 변경됩니다.
4. 즉, scrollHeight가 나중에 늘어나게 되는 것!!

실제로 로그를 찍어보았습니다.

```tsx
// scrollToBottom() 안에
console.log([Scroll] 실행 시점 ScrollHeight: ${el.scrollHeight});
```

```tsx
// ChatListItem > Image 안에 onLoad
<Image
	...
	onLoad={() => {
		console.log('이미지 로드 완료! 이제 실제 높이를 압니다.');
  }}
/>            
```

이렇게 찍어서 테스트를 해보면 아래와 같이 이미지가 로드되기 전에 스크롤높이가 계산되는 걸 확인할 수 있었습니다.

<img width="519" height="78" alt="asdf" src="https://github.com/user-attachments/assets/b9c7ea21-b0b8-49ea-9e15-984aee32bf81" />

즉, 아래와 같은 흐름으로 동작하고 있었습니다.

```tsx
messages 변경
→ useEffect 실행
→ scrollToBottom 실행
→ 아직 이미지 높이 반영 전 scrollHeight 기준으로 스크롤
→ 이미지 로딩 완료
→ 높이 증가
→ 하지만 스크롤 재조정 없음
→ 결과: 끝까지 안 내려감
```

<br/>
여기서 Next Image의 특징을 정리하면 아래와 같습니다.

- lazy loading
- placeholder → 실제 이미지 교체
- intrinsic size 계산
- layout shift 발생

**결과적으로 이미지는 “메시지 추가 시점”과 “실제 높이 반영 시점”이 다르기 때문에 scrollToBottom이 너무 일찍 실행되어 발생한 문제였습니다.**

<br/>

## 시도한 방법들

### 시도1) 이미지 onLoad 이벤트 감지

이미지가 실제로 브라우저에 그려진 시점(`onLoad`)을 포착하여 다시 한번 스크롤을 내리는 방식입니다. `messages` 변경 시점뿐만 아니라, **이미지가 로드된 시점**에도 스크롤을 내리도록 함수를 전달합니다. 즉, `ChatListItem`에서 이미지가 로드되었을 때 부모에게 알리고 스크롤을 다시 호출하는 것입니다.

```tsx
<section ref={scrollRef} onScroll={handleScroll} className="...">
  ...
  {messages.map((chat) => (
    <ChatListItem 
      key={chat.id}
      {...chat}
      onImageLoad={() => {
         if (isAtBottomRef.current || chat.userId === userId) {
	          scrollToBottom(true);
         }
      }}
    />
  ))}
  ...
</section>
```

```tsx
// ChatListItem > Image 안에 onLoad
<Image
	...
	onLoad={onImageLoad}
	...
/>            
```

위와 같은 방식으로 개선해보니 스크롤이 끝까지 내려가지 않던 문제가 해결되었습니다. 그러나 아래 영상처럼, 스크롤이 두번 끊기게 되면서 사용자 입장에서 좋지 못한 UX를 경험하게 되었습니다.

https://github.com/user-attachments/assets/a4241196-8fd7-4229-a08d-5d5ff6c50d8b



위와 같은 문제가 발생한 원인은 다음과 같은 순서로 동작했기 때문임을 바로 알아챘습니다.

```tsx
1. 메시지 수신: 이미지가 없는 상태(높이 0)에서 스크롤을 끝까지 내리게 됩니다.
addMessage()
→ messages 변경
→ useEffect([messages]) 실행
→ scrollToBottom()

2. 이미지 로딩 완료: 이미지 높이가 갑자기 생겨나서 → Layout Shift가 발생합니다.
Image onLoad
→ scrollToBottom() 또 실행

3. onLoad 실행: 다시 스크롤을 내리는 동작을 시도합니다.
```

개선된 로직은 위와 같은 순서로 동작하기 때문에 스크롤이 두 번 움직이거나, 이미지가 아래를 가린 상태에서 다시 내려가기 때문에 뚝뚝 끊기는 느낌이 나게 된 것이었습니다.

### 시도2) 스크롤 UX 문제 개선

첫 번째 시도를 통해 다시 어떤 UX를 얻어야 할지 고민해보고 아래와 같이 정리하였습니다.

```tsx
텍스트/파일은 → 즉시 스크롤 가능해야 합니다.
이미지는 → 이미지 로딩이 완료 후 딱 1번만 스크롤되어야 합니다.
```

즉, 이미지 메시지일 때는 useEffect 스크롤을 시도하지 않도록 개선했습니다.

```tsx
// ChatModal.tsx
useEffect(() => {
  if (!scrollRef.current || messages.length === 0) return;

  ...
  
  const lastMessage = messages[messages.length - 1];
  const isMyMessage = lastMessage.userId === userId;

  const isImageMessage =
    lastMessage.content.type === 'file' &&
    lastMessage.content.category === 'image';

  // 이미지면 여기서 스크롤하지 않음
  if (isImageMessage) return;

  ...

}, [messages, userId]);

```

메시지 카테고리가 이미지일 경우 useEffect에서 로직을 거치지 않도록 수정하니 아래와 같이 끊기지 않는 UX로 잘 동작하게 되었습니다.

https://github.com/user-attachments/assets/2ad2539a-ab51-4ac8-b713-cf2d8144ad1d


