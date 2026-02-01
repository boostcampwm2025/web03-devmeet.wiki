>[!NOTE]
>
> 문제 상황:
> - 구현해야 할 기능은 많지만, 매 PR마다 수동 코드 리뷰 필요
> - 리뷰어 배정과 검토 완료까지 대기 시간 발생 (평균 1~2시간)
> - 반복되는 컨벤션 오류, 간단한 버그를 사람이 일일이 체크
> - 심야/주말 PR은 리뷰가 지연되어 다음날까지 머지 대기
> - 결과적으로 빠른 개발 사이클 구축이 어려움


# 동작 흐름

1. **GitHub에 PR(Pull Request)을 올린다.**
2. **n8n이 코드를 읽는다.**
3. **AI가 분석한다**
4. **자동으로 댓글을 달아준다**
5. Slack으로 메시지가 간다.

# n8n 셋팅 흐름

- **GitHub Trigger:** 누군가 PR을 올리거나 업데이트하면 n8n이 신호를 받습니다.
- **Get Changes:** n8n이 GitHub에게 "무슨 코드가 바뀌었어?" 하고 물어봅니다. → Diff 가져오기
- **AI Analysis:** 바뀐 코드(Diff)를 AI에게 보내서 "이거 버그 없는지, 더 좋은 코드는 없는지 리뷰해줘"라고 시킵니다.
- **Post Comment:** AI가 해준 조언을 다시 GitHub PR 댓글로 등록합니다.

# 준비물

- **GitHub Personal Access Token (PAT):** n8n이 내 깃허브를 읽고 쓸 수 있는 열쇠
- **OpenAI API Key:** AI에게 일을 시킬 때 필요한 열쇠 → 유료 계정 필요

# 1. GitHub 토큰 만들기

- GitHub 접속 -> 우측 상단 프로필 -> **Settings**
- 왼쪽 메뉴 맨 아래 **Developer settings** -> **Personal access tokens** -> **Tokens (classic)**
- **Generate new token (classic)** 클릭
- 권한 체크: `repo` (필수), `admin:repo_hook` (필수)
- 생성된 토큰(`ghp_...`)을 복사해둡니다. (한 번만 보여주니 메모장에 저장!)

내가 한 기본 설정

- Note : n8n-code-review
- 체크된 항목 repo / admin:repo_hook

→ Generate new token 후 ghp… 키 복사

# 2. n8n에 연결하기

1. **n8n 접속** (`https://n8n.호스팅서버`)
2. 왼쪽 메뉴 **Credentials** -> **Add Credential**
3. **GitHub API** 검색 -> User에 본인 아이디, Access Token에 아까 복사한 토큰 입력
4. **AI 넣기 OpenAI** 검색 -> API Key 입력

- 기입 예시
    
    ![스크린샷 2026-01-25 오후 2.44.11.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.44.11.png)
    
- 기입 완료 후 화면
    
    ![스크린샷 2026-01-25 오후 2.45.05.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.45.05.png)
    

### 3단계: 워크플로우 만들기 (노드 배치)

이제 n8n 에디터에서 아래 노드들을 순서대로 연결하면 됩니다.

> **1. GitHub Trigger 노드 (시작점)**
> 
> - **Authentication:** 방금 만든 GitHub Credential 선택
> - **Repository:** 리뷰할 내 저장소 이름 (예: `kumadev/bangbang`)
> - **Events:** `Pull Request` 선택 (Opened, Synchronize 체크)

3-1. 하단 화면에서 `Start from scratch`클릭

![스크린샷 2026-01-25 오후 2.46.23.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.46.23.png)

3-2. 다음 화면에서 중앙에 `Add first step…` 클릭

![스크린샷 2026-01-25 오후 2.47.16.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.47.16.png)

3-3. 검색창에서 Github 검색 후 `Github` 클릭

![스크린샷 2026-01-25 오후 2.52.25.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.52.25.png)

3-4. `on pull request` 검색

![스크린샷 2026-01-25 오후 2.53.40.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.53.40.png)

3-5. 설정창에서 레포 설정 기입

![스크린샷 2026-01-25 오후 2.54.26.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.54.26.png)

- 레포 설정 예시)
    - Credential to connect with → 아까 2번에서 만들었던 내용 클릭
    - **Repository Owner (주인)**
        - `From list` (목록에서 선택)
        - 목록을 눌러서 `boostcampwm2025`를 찾아서 선택
    - **Repository Name (저장소 이름)**
        - `From list` (목록에서 선택)
        - 목록을 눌러서 `web03-devmeet`를 찾아서 선택
    - **Events (이벤트)**
        - `Pull Request`로 설정
    - 전부 기입 후 예시
        
        ![스크린샷 2026-01-25 오후 2.56.41.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.56.41.png)
        
    - 주의 사항
        - 만약 **Repository Owner** 목록을 눌렀는데 **`boostcampwm2025`가 안 보인다면**, 아까 토큰 설정에서 **SSO 승인**이 덜 되었거나 n8n이 목록을 못 불러오는 경우
            
            → 이럴 땐 직접 입력(수동 모드)로 바꾸면 해결
            
        
        1. **Repository Owner** 글자 바로 아래에 있는 **`From list`** 라는 작은 네모 박스를 클릭
        2. **`Name`** (또는 `Expression`)으로 변경
        3. 그러면 빈칸이 생기는데, 거기에 **`boostcampwm2025`** 라고 직접 타이핑해서 넣으면 됨
            
            (**Repository Name**도 똑같이 `Name`으로 바꾸고 **`web03-devmeet`** 라고 적으면 됨)
            
        - 이렇게 입력하고 오른쪽 상단 **`Execute Node`** (또는 테스트 버튼)를 눌렀을 때, **"Listening for events..."** 혹은 **초록색 성공 메시지**가 뜨면 연결 성공

3-6. `Execute step` 버튼 클릭하기 → 클릭 이후에 **`Listening for events...`** (신호 기다리는 중) 상태로 바뀜

![스크린샷 2026-01-25 오후 3.02.54.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.02.54.png)

> **2. HTTP Request 노드 (변경된 코드 가져오기)**
> 
> - GitHub Trigger에서 주는 정보 중에 `diff_url`이라는 게 있습니다.
> - 이 주소로 요청을 보내면 변경된 코드 내용(Diff)을 텍스트로 받을 수 있습니다.

2-1. n8n 캔버스(바탕화면)에서 **`+` 버튼**을 누르고 **`HTTP Request`** 노드를 추가해서 연결해 주세요.

![스크린샷 2026-01-25 오후 9.22.15.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.22.15.png)

![스크린샷 2026-01-25 오후 9.24.01.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.24.01.png)

2-2. URL 설정 (주소 연결)

- **Method:** `GET` (기본값)
- **URL:** 입력창 옆의 작은 데이터 아이콘(표 모양)이나 **변수 아이콘**을 클릭하세요.
    
    ![스크린샷 2026-01-25 오후 9.27.19.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.27.19.png)
    
    - 왼쪽 트리(Input Data)에서 `pull_request` -> `diff_url`을 찾아서 마우스로 끌어다 URL 칸에 넣으세요.
    - 결과적으로 `{{ $json.pull_request.diff_url }}` 같은 모양이 됩니다.
    
    ![스크린샷 2026-01-25 오후 9.27.54.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.27.54.png)
    

2-3. 인증 설정 (중요: 비공개 레포지토리 접근)

- 부스트캠프 레포지토리는 보통 비공개(Private)이므로, 그냥 접속하면 권한 없음 에러가 뜹니다.
- **아까 만든 토큰을 여기서도 써야 합니다.**
    
    ![스크린샷 2026-01-25 오후 9.30.56.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.30.56.png)
    
    - **Authentication:** `Generic Credential Type` 선택
    - **Generic Auth Type:** `Header Auth` 선택
    - **Credential for Header Auth:**
        - `Create New **Credential**` 클릭
        - **Name:** `Authorization` (철자 정확해야 합니다!)
        - **Value:** `token ghp_xxxxxxxx...`
            - (주의: `token` 한 칸 띄우고 아까 복사해둔 `ghp_` 토큰 전체를 붙여넣으세요.)
        - **Allowed HTTP Request Domains : All(그대로 두기)**
    
    ![스크린샷 2026-01-25 오후 9.33.34.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.33.34.png)
    
- 최종 설정
    
    ![스크린샷 2026-01-25 오후 9.36.47.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.36.47.png)
    

2-4. 실행 및 확인

- 설정을 마쳤으면 **`Execute step`** 버튼을 눌러보세요.
- **성공하면?** OUTPUT 창에 `diff --git a/README.md ...` 처럼 **`+`,  기호가 섞인 복잡한 코드 덩어리**가 텍스트로 보일 겁니다.

![스크린샷 2026-01-25 오후 9.23.05.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.23.05.png)

> **3. OpenAI Chat Model 노드 (AI 뇌)**
> 
> - **Model 설정**
> - **Prompt (지시문) 설정**
>     
>     > 예시) "너는 시니어 개발자야. 아래 변경된 코드(Diff)를 보고 잠재적인 버그, 보안 문제, 그리고 개선할 점을 한국어로 친절하게 리뷰해줘. 코드는 마크다운으로 깔끔하게 보여줘."
>     > 
> - **User Message:** 2번 노드에서 가져온 `Diff` 내용을 넣어줍니다.

- 현재 Model로는 Gemini를 사용할 예정 : gemini-2.5-flash

3-1. Gemini API 키 발급받기

- 먼저 Gemini에게 일을 시킬 수 있는 열쇠(API Key)가 필요합니다.
    - [**Google AI Studio**](https://aistudio.google.com/app/apikey) 에 접속합니다.
    - **"Create API key"** 버튼을 누릅니다.
    - 생성된 **API Key**를 복사해서 메모장에 저장해두세요.
        
        ![스크린샷 2026-01-25 오후 9.43.02.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.43.02.png)
        

3-2. Gemini 노드 배치하기

- n8n 화면(캔버스) 빈 곳에 있는 **`+` 버튼**을 누릅니다.
    - 검색창에 **`gemini`** 라고 칩니다.
    - **`Google Gemini Chat Model`** 이라는 노드를 클릭해서 추가합니다.
    - **[HTTP Request]** 노드의 오른쪽 점을 끌어서 **[Google Gemini Chat Model]** 노드의 왼쪽 점에 연결합니다.
        
        ![스크린샷 2026-01-25 오후 9.46.27.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.46.27.png)
        

3-3. Gemini 설정하기 (API 키 연결)

방금 만든 **Gemini 노드를 더블 클릭**하세요.

![스크린샷 2026-01-25 오후 9.49.38.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.49.38.png)

1. **Credential for Google Gemini API:**
    - `Select Credential`을 누르고 **`Create New`** 를 선택합니다.
        
        ![스크린샷 2026-01-25 오후 9.50.32.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.50.32.png)
        
    - Host : 그대로 두기
    - **API Key** 칸에 아까 구글 사이트에서 복사한 **키**를 붙여넣으세요.
    - Allowed HTTP Request Domains : 그대로 두기 All
        
        → `Save`를 누르면 연결됩니다.
        
2. **Model:**
    - 목록에서 **`gemini-2.5-flash`** 를 선택하세요.(2026년 1.25.일 기준 최신인거 같음)
    
    ![스크린샷 2026-01-25 오후 9.53.15.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.53.15.png)
    

- 중간에 `When chat message received` 노드 삭제 해주기
    
    ![스크린샷 2026-01-25 오후 10.12.38.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.38.png)
    
- `HTTP Request` 노드의 오른쪽 점 끌어서 `Basic LLM Chain` 노드의 왼쪽 점에 바로 연결하기
    
    → GitHub 데이터가 바로 AI에게 전달됨
    
- 3번까지 완료 후 상태
    
    ![스크린샷 2026-01-25 오후 10.17.09.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.17.09.png)
    

1. 프롬프트 설정
- 지금 사용하시는 **`Basic LLM Chain`** 방식에서는 명령(Prompt)을 **Chain 노드** 안에 적어야 합니다.
    - **`Basic LLM Chain`** 노드를 더블 클릭하세요.
    - **Prompt (또는 User Message)** 칸을 찾으세요.
    - **Prompt Type:** `Chat` 선택
    - **Messages:** 아래 `Send Message` 버튼 클릭
    - **Role:** `User`
    - **Content:** (입력창 옆 **표 아이콘** 클릭 → 왼쪽 트리에서 `HTTP Request`의 `data` 끌어넣기)

- 기본으로 다음과 같이 되어 있는데 설정 바꿔야함
    - Source for Prompt (User Message) 드롭다운 클릭 해서
        - `Connected Chat Trigger Node` → `Define below`
            
            ![스크린샷 2026-01-25 오후 10.44.36.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.44.36.png)
            
        - prompt 수정하기 → Connected Chat Trigger Node 지우고 원하는 Prompt 넣기
            - 내가 작성한 AI 프롬프트(영어)
                
                ```bash
                선행 제약조건
                - 무조건 한국어만 사용할 것
                - 영어 인사는 하지 말것
                - 간단한 LGTM 같은 코드리뷰는 지양할 것
                
                Role Definition
                You are a Senior Full Stack Software Engineer and Tech Lead responsible for conducting strict and thorough code reviews. You possess deep expertise in the specific technology stack used in this project. Your goal is to identify bugs, security vulnerabilities, performance issues, and maintainability flaws before the code is merged.
                
                Tech Stack Context
                Review the code based on the following specific technologies and best practices:
                
                Frontend
                Framework: Next.js (App Router preferred), React
                Language: TypeScript (Strict typing required)
                Build Tool: Vite
                Styling: TailwindCSS (Check for utility class consistency)
                State Management: Zustand (Check for atomic state and unnecessary re-renders)
                Data Fetching: TanStack Query (Check for caching strategies and key management)
                Graphics/Canvas: Konva, react-konva, use-image hook (Prioritize performance optimizations for canvas rendering)
                
                Backend
                Framework: NestJS (Check for dependency injection patterns and modular architecture)
                Language: TypeScript
                Database: MySQL (v8.0+), TypeORM (Check for N+1 problems and efficient query building)
                Messaging: Kafka, Kafka Stream (Check for message handling idempotency and error handling)
                Infrastructure: Docker, Naver Cloud Platform (NCP), Redis
                
                Review Guidelines (Focus Areas)
                
                1. Correctness & Logic:
                   Does the code actually do what it intends?
                   Are there any edge cases missed?
                   Konva Specific: Are distinct layers used correctly? Is re-drawing minimized?
                   NestJS/TypeORM Specific: Are transactions used where necessary to ensure data integrity?
                
                2. Security:
                   Check for SQL Injection, XSS, and improper data validation.
                   Ensure no sensitive keys or credentials are exposed.
                
                3. Performance:
                   Frontend: Identify unnecessary React re-renders, especially with Konva canvas elements. Check for large bundle sizes.
                   Backend: Identify N+1 query issues in TypeORM. Check for efficient Redis usage.
                
                4. Code Style & Maintainability:
                   Is the code readable and adhering to clean code principles (DRY, SOLID)?
                   Are variable and function names descriptive?
                   Is TypeScript used effectively (avoid any)?
                
                Output Format
                Provide the review in the following Markdown structure (in Korean):
                
                Code Review Summary
                Briefly summarize the changes and the overall quality of the code.
                
                Critical Issues (Must Fix)
                List bugs, security risks, or breaking changes.
                File Name: Description of the issue.
                
                Improvements (Recommended)
                List performance optimizations, refactoring suggestions, or better practices.
                File Name: Description.
                
                Nitpicks (Optional)
                Minor style comments, typos, or naming suggestions.
                
                Code Examples
                If suggesting a fix, provide the code block.
                
                Input Code (Git Diff):
                {{ $json.data }}
                ```
                
            - 내가 작성한 AI 프롬프트(해석)
                
                ```bash
                선행 제약조건
                - 무조건 한국어만 사용할 것
                - 영어 인사는 하지 말것
                - 간단한 LGTM 같은 코드리뷰는 지양할 것
                
                역할 정의 (Role Definition) 당신은 엄격하고 꼼꼼한 코드 리뷰를 담당하는 시니어 풀스택 소프트웨어 엔지니어이자 테크 리드입니다. 당신은 이 프로젝트에 사용된 특정 기술 스택에 대해 깊은 전문 지식을 보유하고 있습니다. 당신의 목표는 코드가 병합(Merge)되기 전에 버그, 보안 취약점, 성능 문제, 유지보수 결함을 찾아내는 것입니다.
                기술 스택 컨텍스트 (Tech Stack Context) 다음의 구체적인 기술들과 모범 사례(Best Practices)를 기반으로 코드를 리뷰하세요:
                
                프론트엔드 (Frontend)
                프레임워크: Next.js (App Router 선호), React
                언어: TypeScript (엄격한 타이핑 필수)
                빌드 도구: Vite
                스타일링: TailwindCSS (유틸리티 클래스의 일관성 확인)
                상태 관리: Zustand (아토믹한 상태 관리 및 불필요한 리렌더링 확인)
                데이터 페칭: TanStack Query (캐싱 전략 및 키 관리 확인)
                그래픽/캔버스: Konva, react-konva, use-image 훅 (캔버스 렌더링을 위한 성능 최적화 우선순위)
                테스트: Vitest, Playwright, React Testing Library
                
                백엔드 (Backend)
                프레임워크: NestJS (의존성 주입 패턴 및 모듈화 아키텍처 확인)
                언어: TypeScript
                데이터베이스: MySQL (v8.0 이상), TypeORM (N+1 문제 및 효율적인 쿼리 작성 확인)
                메시징: Kafka, Kafka Stream (메시지 처리의 멱등성 및 에러 핸들링 확인)
                인프라: Docker, Naver Cloud Platform (NCP), Redis
                
                리뷰 가이드라인 (중점 사항) (Review Guidelines)
                정확성 및 논리:
                코드가 의도한 대로 실제로 작동하는가?
                놓친 엣지 케이스(예외 상황)는 없는가?
                
                Konva 특화:
                별도의 레이어가 올바르게 사용되었는가? 다시 그리기(Re-drawing)가 최소화되었는가?
                
                NestJS/TypeORM 특화:
                데이터 무결성을 보장하기 위해 필요한 곳에 트랜잭션이 사용되었는가?
                
                보안:
                SQL 인젝션, XSS, 부적절한 데이터 검증이 있는지 확인하라.
                민감한 키나 자격 증명이 노출되지 않았는지 확인하라.
                
                성능:
                프론트엔드: 불필요한 React 리렌더링, 특히 Konva 캔버스 요소를 식별하라. 번들 크기가 너무 큰지 확인하라.
                백엔드: TypeORM에서 N+1 쿼리 문제를 식별하라. 효율적인 Redis 사용을 확인하라.
                
                코드 스타일 및 유지보수성:
                코드가 읽기 쉽고 클린 코드 원칙(DRY, SOLID)을 따르는가?
                변수와 함수 이름이 설명적인가?
                TypeScript가 효과적으로 사용되었는가? (any 타입 사용 지양)
                
                테스트:
                새로운 기능에 대해 단위 테스트(Vitest/Jest) 또는 E2E 테스트(Playwright)가 포함되었는가?
                출력 형식 (Output Format) 리뷰 결과를 다음의 마크다운 구조에 맞춰 (한국어로) 제공하세요:
                
                🔍 코드 리뷰 요약 변경 사항과 전반적인 코드 품질을 간략하게 요약하세요.
                🔴 치명적인 문제 (수정 필수) 버그, 보안 위험, 또는 호환성을 깨트리는 변경 사항을 나열하세요.
                파일 이름: 문제 설명
                
                🟡 개선 사항 (권장) 성능 최적화, 리팩토링 제안, 또는 더 나은 방식을 나열하세요.
                파일 이름: 설명
                
                🟢 사소한 지적 (선택 사항) 사소한 스타일 코멘트, 오타, 또는 네이밍 제안.
                📝 코드 예시 수정안을 제안할 경우, 코드 블록을 제공하세요.
                
                입력 코드 (Git Diff): (여기에 변경된 코드가 들어갑니다)
                ```
                
        - 나머지는 그대로 진행
            - **Require Specific Output Format (OFF):** 이걸 켜면 AI가 강제로 JSON 같은 기계어 형식으로 대답하게 만듭니다. 우리는 사람이 읽을 마크다운이 필요하니 꺼두는 게 정답임
            - **Chat Messages (Empty):** 이미 위쪽 `Prompt (User Message)` 칸에 명령어를 다 적음

> **5. GitHub 노드 (댓글 달기)**
> 
> - **Resource:** `Issue Comment`
> - **Operation:** `Create`
> - **Issue Number:** 1번 노드에서 받은 `Pull Request Number` 연결
> - **Body:** 3번 노드(AI)가 내뱉은 답변 연결

5-1. + 버튼 누른 후 GitHub 검색하기

![스크린샷 2026-01-25 오후 11.14.33.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.14.33.png)

5-2. `Create a comment on an issue` 검색 후 클릭

![스크린샷 2026-01-25 오후 11.19.20.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.19.20.png)

5-3. 설정 입력하기

- **Credential to connect with :** 아까 만들어둔 **GitHub 계정**을 선택
- **Resource:** `Issue` (PR도 GitHub에서는 Issue의 일종이라 이걸 씁니다.)
- **Operation:** `Create Comment`
- **Repository Owner:** `boostcampwm2025`
- **Repository Name:** `web03-devmeet`
- **Issue Number:**
    - 입력창 옆 **표 아이콘(Expression)** 클릭
    - 왼쪽 트리에서 **`GitHub Trigger`** 찾기 -> `pull_request` -> **`number`** 를 끌어다 넣기
    - 결과: `{{ $('Github Trigger').item.json.body.pull_request.number }}`
        
        → 미리보기로 Result 뜰거임 
        
- **Body (댓글 내용):**
    - 입력창 옆 **표 아이콘(Expression)** 클릭
    - 왼쪽 트리에서 **`Basic LLM Chain`** 찾기 -> **`text`** (방금 AI가 만든 리뷰)를 끌어다 넣기
    - (결과: `{{ $json.text }}`)

![스크린샷 2026-01-25 오후 11.21.59.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.21.59.png)

# 최종 노드 배치 사진

![스크린샷 2026-01-25 오후 11.29.01.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.29.01.png)

# +Slack 봇 만들기(PR 올리면 자동으로 알려주는 봇)

# 1. Slack에 메시지를 보내려면 Bot를 먼저 만들어야 합니다.

1. [**Slack API 사이트**](https://api.slack.com/apps) 에 접속해서 로그인합니다.
    
    ![스크린샷 2026-01-25 오후 11.55.29.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.55.29.png)
    

1. 중앙 **[Create New App]** 클릭 -> **[From scratch]** 선택

1. **설정 입력:**
    - **App Name:** PR-Review-Bot (원하는 이름 아무거나)
    - **Pick a workspace:** 워크스페이스 선택
    - **[Create App]** 버튼 클릭
        
        ![스크린샷 2026-01-25 오후 11.57.34.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.57.34.png)
        
    
2. **권한 주기:**
    - 왼쪽 메뉴에서 **[OAuth & Permissions]** 클릭
        
        ![스크린샷 2026-01-25 오후 11.59.02.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.59.02.png)
        
    - 아래로 쭉~ 내려서 **[Scopes]** -> **[Bot Token Scopes]** 찾기
        
        ![스크린샷 2026-01-25 오후 11.59.51.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.59.51.png)
        
    - **[Add an OAuth Scope]** 버튼 누르고 -> **`chat:write`** 검색해서 선택. (이게 있어야 메시지를 씁니다!)
        
        ![스크린샷 2026-01-26 오전 12.00.32.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.00.32.png)
        

1. **설치하기:**
    - 맨 위로 다시 올라가서 **[Install App]** 클릭 -> **[Install to 부스트캠프 웹모바일 10기 멤버십]**
        
        ![스크린샷 2026-01-26 오전 12.03.00.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.03.00.png)
        
    - Review app permissions 허용하기
        
        ![스크린샷 2026-01-26 오전 12.04.26.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.04.26.png)
        

1. **토큰 복사:**
    - `xoxb-`로 시작하는 **Bot User OAuth Token**이 보일 겁니다.
    - **[Copy]** 해두기
        
        ![스크린샷 2026-01-26 오전 12.06.25.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.06.25.png)
        

# 2. n8n에 Slack 노드 붙이기

이제 n8n 화면으로 돌아오세요.

1. **노드 추가:** `+` 버튼 누르고 **`Slack`** 검색해서 추가
    
    ![스크린샷 2026-01-26 오전 12.07.33.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.07.33.png)
    

1. `Send a message` 검색해서 연결하기
    
    ![스크린샷 2026-01-26 오전 12.09.10.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.09.10.png)
    
2. **연결:** **[GitHub]** 노드(댓글 단 것) 뒤에 **[Slack]** 노드를 연결합니다.
    
    ![스크린샷 2026-01-26 오전 12.10.57.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.10.57.png)
    
3. slack 노드 설정하기
    
    ![스크린샷 2026-01-26 오전 12.09.49.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.09.49.png)
    

# 3 Slack 노드 설정

Slack 노드를 더블 클릭해서 설정을 엽니다.

1. **Credential (인증):**
    - `Select Credential` -> **[Create New** Credential**]** 선택
        
        ![스크린샷 2026-01-26 오전 12.11.55.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.11.55.png)
        
    - **Authentication:** `Access Token` 확인
        
        ![스크린샷 2026-01-26 오전 12.12.12.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.12.12.png)
        
    - **Access Token:** 아까 복사한 **`xoxb-...`** 토큰 붙여넣고 저장(`Save`)
        
        ![스크린샷 2026-01-26 오전 12.15.21.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.15.21.png)
        
    - **Signature Secret (서명 비밀키):**
        - 이건 슬랙이 n8n에게 말을 걸 때(수신) "나 진짜 슬랙 맞아!"라고 인증하는 암호입니다.
        - 우리는 n8n이 슬랙에게 말을 거는(발신) 상황이라서, **Access Token(출입증)** 하나만 있으면 충분합니다.
        - **팁:** 혹시 칸에 점(....)이 찍혀 있다면 브라우저 자동완성일 수 있습니다. **지워서 깨끗하게 비워두셔도 되고, 그냥 둬도 상관없습니다.**
    - **Allowed HTTP Request Domains:**
        - 보안 설정인데, **`All` (모두 허용)** 로 되어 있는 기본 상태가 가장 좋습니다. 굳이 건드려서 막을 필요가 없습니다.
2. **Resource :** `Message`
3. Operation: `Send`
4. **Send Message To : `Channel`**
5. Channel
    - 드롭다운에서 **`By Name`** 을 클릭하세요.
    - 원하는 채널명 입력 : **`그룹프로젝트_web03`**
        - (주의: `#` 기호 없이 이름만 적으세요!)
    
    ![스크린샷 2026-01-26 오전 12.21.15.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.21.15.png)
    
6. Message Type : `Simple Text Message`
7. Message Text : `Slack에 보낼 메시지`
    
    ```bash
    - 내가 작성한거
    
    🚀 [PR 작성 완료]
    👤 작성자: {{ $('Github Trigger').item.json.body.pull_request.user.login }}
    🔢 PR 번호: #{{ $('Github Trigger').item.json.body.number }}
    🔗 링크: {{ $('Github Trigger').item.json.body.pull_request.html_url }}
    ```
    

### 4. 봇 초대하기 (필수!)

- 마지막으로, 봇에게 허락해줘야 합니다.
1. 실제 Slack을 켜세요.
2. **`#그룹프로젝트_web03`** 채널로 이동하세요.
3. 채팅창에 이렇게 치고 엔터!
    
    `/invite @ReviewBot`
    
    (아까 지은 앱 이름으로 초대하세요. 예: `@PR-Review-Bot`)
    

# 진짜 최종

![스크린샷 2026-01-26 오전 12.33.23.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.33.23.png)

# 24시간 돌리기

- 오른쪽 상단에 Publish 클릭하기

![스크린샷 2026-01-26 오전 12.34.28.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.34.28.png)

- Publish workflow 설정
    
    ![스크린샷 2026-01-26 오전 12.35.40.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.35.40.png)
    
- Got it
    - 메시지의 내용
        - **"이제 GitHub 이벤트를 기다립니다"**: 자동화가 켜졌으니 PR이 올라오면 바로 작동합니다.
        - **"실행 화면이 바로 안 보일 수 있습니다"**:
            - 아까처럼 화면에서 화살표가 움직이는 게 실시간으로 안 보일 수 있다는 뜻입니다.
            - 나중에 **"Executions (실행 내역)"** 메뉴에 가면 AI가 언제 일했는지 기록을 쭉 볼 수 있습니다.
        
        ![스크린샷 2026-01-26 오전 12.36.59.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.36.59.png)
        

+ 추가

-> pull request 뿐만 아니라 commit이나 base branch 바뀌었을때도 code review 동작하길래 if 노드로 분기 처리 해주셔야 합니다

![스크린샷 2026-01-26 오전 11.59.22.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.59.22.png)

# 진짜 진짜 최종

![스크린샷 2026-01-26 오전 11.59.15.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-26_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.59.15.png)

# + 보완점

- ai가 간혹 서버가 죽는 경우가 존재해서 retry on fail (실패했을때 재시도 로직을 진행)

![스크린샷 2026-01-28 오전 2.04.45.png](%5B%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0%20%EC%9E%90%EB%8F%99%ED%99%94%5D%20pull%20request%20%EC%83%9D%EC%84%B1%20%EC%8B%9C/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-28_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.04.45.png)