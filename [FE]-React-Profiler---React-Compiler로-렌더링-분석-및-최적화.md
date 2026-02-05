# 개요

컴포넌트의 불필요한 렌더링과 성능을 측정하기 위해 React Developer Tools의 Profiler 기능을 사용하여 각 단계별 렌더링 현황을 측정해보았습니다.

동시에 컴포넌트를 자동으로 메모이제이션 해주는 React Compiler를 도입하여 성능의 변화를 측정해보았습니다.

## React Profiler

어떤 컴포넌트가 언제 렌더링 되었고, 렌더링하는 데에 시간이 얼마나 걸렸으며, 왜 렌더링되었는지를 시각적으로 보여주는 React Developer Tools의 디버깅 도구

### 주요 기능

- Flamegraph : 컴포넌트의 계층 구조를 유지하며 각 컴포넌트의 렌더링 시간을 보여줌
- Ranked : 계층 구조를 무시하고 렌더링 시간이 오래 걸린 순서대로 컴포넌트를 나열

## React Compiler

개발자가 수동으로 하던 성능 최적화(`useMemo`, `useCallback`, `React.memo`)를 컴파일러가 빌드 타임에 알아서 해주는 기술

### 작동 원리

1. 코드 분석 : 빌드할 때 코드를 뜯어보고, 이 값은 `a`가 변하지 않으면 절대 변하지 않음을 파악
2. 자동 캐싱 : 변경되지 않는 값이나 함수는 자동으로 메모이제이션 진행
3. Fine-grained Update : 값이 변하면, 그 값을 사용하는 ‘그 부분만’ 업데이트 하도록 처리



---



# 메인 페이지

## 작동 흐름

1. 메인 페이지에서 ‘회의 생성하기’ 버튼 클릭
2. 사용자수 100명으로 설정
3. 회의 생성

## React Compiler 적용 전

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/a0553ec5-654f-4826-9768-d873722e2468" />

### 렌더링

https://github.com/user-attachments/assets/1b52c1cf-9944-4386-a5e9-a57ed6ba67af

## React Compiler 적용 후

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/5ba8bcb3-44fa-4fd0-b131-aef6ab5f8533" />

### 렌더링

https://github.com/user-attachments/assets/5735edee-7d33-4730-999a-c5a4a0b6fca7


## 분석 결과

많은 리렌더링이 이루어지는 페이지는 아니다보니 렌더링 면에서 큰 차이는 없었지만, `StartMeetingButton`, `Modal`, `ParticipateMeetingForm` 등 여러 컴포넌트가 메모이제이션 된 것을 확인해볼 수 있었습니다.

---

# 미팅 준비 페이지

## 작동 흐름

1. 미리보기 영상의 카메라 비활성화
2. 마이크 비활성화
3. 회의 참여

## React Compiler 적용 전

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/89b83f1b-cbf6-45c3-9227-b67821717357" />

### 렌더링

https://github.com/user-attachments/assets/615f4d6e-ef09-47b5-9d24-f3cc5d550388


## React Compiler 적용 후

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/68e0c922-0ab1-41d4-a4ae-82c37e39a11b" />

### 렌더링

https://github.com/user-attachments/assets/7ed2fb46-e623-4f19-baa6-80427c45e7dd



## 분석 결과

React Compiler 적용 전에는 미리보기 영상 컴포넌트(`MediaSettingSection`)를 조작하면 직접적으로 관련없는 `Header`나 `DeviceDropdown`의 svg도 전부 리렌더링 되었습니다.

반면 적용 후에는 `MediaSettingSection`이 리렌더링 될 때는 `MediaSettingSection`만, `Header`가 리렌더링 될 때는 `Header`만 리렌더링 되는 것을 확인해볼 수 있었습니다.

렌더링 시간도

- 적용 전에는 `최소 4.3ms ~ 최대 9.5ms(평균 6.38ms)`에서
- 적용 후 `최소 0.2ms ~ 최대 1.5ms(평균 0.67ms)`으로

⇒ 약 `89.5% (약 9.5배)` 단축되었습니다.

---

# 미팅 페이지 - 모달 표시

## 작동 흐름

1. 화상 회의 참여 후, 회의 정보 모달 표시 후 닫음
2. 참가자 목록 모달 표시 후 닫음
3. 채팅창 목록 표시
4. ‘안녕하세요’ 전송 후 닫음

## React Compiler 적용 전

### 컴포넌트


<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/6108d354-9032-4f95-9add-548dc5771e71" />


### 렌더링

https://github.com/user-attachments/assets/e6f03a78-8af0-4c55-843f-6baa9a4249f1



## React Compiler 적용 후

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/43b9e930-60c4-48df-a24a-acc832f3eafe" />

### 렌더링

https://github.com/user-attachments/assets/4f2c5291-46af-4a82-b603-3a49144118f7


## 분석 결과

React Compiler 적용 전에는 회의 화면에서 상호작용이 일어날 때마다 `MemberVideoBar`, `MainVideo`, `MeetingMenu` 컴포넌트 내부의 요소들이 매번 새롭게 렌더링 되었습니다.

반면 적용 후에는 위 컴포넌트의 내부 요소들이 일부 메모이제이션 되어, 매번 리렌더링 되지 않고 회색으로 표시되는 것을 확인해볼 수 있었습니다.

`MeetingPage` 컴포넌트의 렌더링 시간은

- 적용 전에는 `최소 4.6ms ~ 최대 10.9ms(평균 7.59ms)`에서
- 적용 후 `최소 2.8ms ~ 최대 8.9ms(평균 5.3ms)`으로

약 `30.2% (약 1.43배)` 단축되었습니다.

미팅 준비 페이지에 비해 큰 변화가 나타나지 않은 이유는 회의 내의 상태값(참가자, 음소거 여부 등)이 변경될 때, `MemberVideoBar`와 `MainVideo`, `MeetingMenu` 컴포넌트 모두가 실제로 변경을 반영해야 했기 때문이라고 생각합니다.

회의는 실시간으로 변하는 정보가 여러 컴포넌트에 동시에 반영되는 경우가 많아, 불필요한 렌더링보다 필요한 렌더링이 더 많아 변화의 폭이 크지 않았습니다.

다만 `MeetingMenu` 컴포넌트에서 간헐적으로 `13ms~15ms`의 긴 렌더링 시간이 확인되어 내부 동작 검토가 필요한 상태입니다. 다른 컴포넌트 대비 렌더링 비용이 높게 측정된 원인을 파악하고, 최적화 가능성을 검토하여 안정적인 프레임 레이트를 확보하고자 합니다.

---

# 미팅 페이지 - 화이트보드

## 작동 흐름

1. 화이트보드를 켬
2. 펜 툴을 설정하여 선 2개를 그림
3. 화이트보드를 끔

## React Compiler 적용 전

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/c0d68e1d-06cd-4fec-a277-cb6bedfd479c" />

### 렌더링

https://github.com/user-attachments/assets/7f5ef29f-0428-45a2-b135-dbac6f022653


## React Compiler 적용 후

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/4dde1c86-5b72-4919-9fae-a80350191ecd" />

### 렌더링

https://github.com/user-attachments/assets/80495d8a-1e0a-45a2-a899-8dea83aa594a


## 분석 결과

화이트보드 기능의 경우, React Compiler 적용 전에도 메모이제이션이 효과적으로 적용되어, 드로잉 중 `Canvas` 외부 컴포넌트의 불필요한 렌더링이 일어나지 않았습니다.

그러나 `Canvas` 컴포넌트 내부적으로는 선 2개를 그리는 단순 작업에 약 200~250회의 과도한 리렌더링이 발생하고 있습니다. 다수의 사용자가 동시에 요소를 조작해야 하는 실시간 협업 화이트보드의 특성상, 이러한 요소 조작 시의 렌더링 빈도는 성능 병목으로 이어질 수 있어 최적화가 필수적이라 판단했습니다.

---

# 미팅 페이지 - 코드 에디터

## 작동 흐름

1. 코드 에디터를 켬
2. 코드 에디터에 `console.log(”hi”);` 입력
3. '나가기’ 버튼을 통해 회의 참여 종료

## React Compiler 적용 전

### 컴포넌트

<img width="1335" height="659" alt="Image" src="https://github.com/user-attachments/assets/832a6472-9832-4f5d-a8aa-6735fe79cb0a" />

### 렌더링

https://github.com/user-attachments/assets/d045c61b-6d7d-497a-a7c4-7d43db349921


## React Compiler 적용 후

### 컴포넌트

<img width="1335" height="659" alt="asdfeeeee" src="https://github.com/user-attachments/assets/aba92fa8-3833-4812-9d5f-c5ce6a556141" />

### 렌더링

https://github.com/user-attachments/assets/414e9026-8f29-4403-88c4-8371061ff81f

## 분석 결과

코드 에디터도 화이트보드와 마찬가지로 React Compiler 적용 전과 적용 후의 큰 렌더링 경향 차이가 나타나지 않았습니다.

또한 화이트보드와 다르게 코드가 입력될 때마다 내부적으로 렌더링이 일어나지도 않아, 과도한 리렌더링으로 인한 성능 저하 우려는 없는 것으로 확인되었습니다.

---

# 최종 결론

React Compiler 도입 후, 기본적으로 많은 컴포넌트가 메모이제이션 되어 기존보다 더 나은 성능을 보였습니다. 또한 이러한 최적화가 개발자가 직접 `useMemo` 등으로 설정하지 않고 자동으로 이루어진다는 점이 생산성 면에서도 큰 장점이었습니다.

컴포넌트의 불필요한 렌더링이 많이 일어나는 페이지에서는 특히 효율적이었으며, 그렇지 않은 페이지에서도 전반적인 성능 하한선을 높여주었습니다.

동시에 화이트보드의 과도한 리렌더링과 `MeetingMenu` 컴포넌트의 긴 렌더링 시간은 React Compiler만으로는 해결하기 어려운 문제였습니다. 이처럼 Profiler를 통해 알게 된 추가적인 병목 지점을 지속적으로 파악해 구조적인 개선을 진행할 예정입니다.