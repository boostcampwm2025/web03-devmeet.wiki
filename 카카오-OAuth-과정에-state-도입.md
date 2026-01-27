<h2>기본 흐름</h2>
<h3>1. URL 및 <code>state</code> 생성</h3>
<p>프론트엔드가 로그인 버튼을 눌러 로그인 URL을 요청하면, 백엔드는 <strong>무작위 문자열</strong>인 <code>state</code>를 생성하여 **세션(또는 Redis/DB)**에 저장하고, 이를 포함한 <strong>카카오 로그인 URL</strong>을 반환합니다.</p>
<h3>2. 로그인 진행</h3>
<p>사용자가 카카오 로그인 페이지에서 인증 및 정보 동의를 진행합니다.</p>
<h3>3. 코드 및 <code>state</code> 전달</h3>
<p>카카오가 백엔드 리다이렉트 URI로 <code>code</code>와 함께 아까 보냈던 <code>state</code>를 전달합니다.</p>
<h3>4. <code>state</code> 검증</h3>
<p>백엔드는 전달받은 <code>state</code>가 기존에 저장해둔 <code>state</code>와 일치하는지 확인합니다. 일치하지 않으면 요청을 차단합니다.</p>
<h3>5. 카카오 인증 서버에 토큰 교환</h3>
<p>검증이 완료되면 <code>code</code>를 사용해 카카오 인증 서버로부터 <code>access_token</code>을 받습니다.</p>
<h3>6. 사용자 정보 획득</h3>
<p>받은 토큰으로 카카오 API 서버에서 프로필 정보를 가져옵니다.</p>
<h3>7. 회원 처리</h3>
<p>카카오 API 서버에서 가져온 사용자 정보의 고유 ID로 DB 조회 후, 기존 회원이 아니면 회원가입을 처리합니다.</p>
<h3>8. 서비스 JWT 발급</h3>
<p>서비스 전용 <code>access_token</code>과 <code>refresh_token</code>을 생성합니다.</p>
<h3>9. 응답 및 쿠키 설정</h3>
<p><code>Set-Cookie</code>를 통해 <code>refresh_token</code>을 설정하고, 프론트엔드의 특정 경로(<code>/auth#access_token=...</code>)로 리다이렉트합니다.</p>
<h3>10. 클라이언트 저장</h3>
<p><code>/auth</code> 페이지에서 URL의 Access Token을 세션 스토리지에 저장합니다.</p>
<h3>11. 이동</h3>
<p>최종적으로 <code>/landing</code> 페이지로 이동합니다.</p>
<hr>
<h2>시퀀스 다이어그램</h2>
<img src="https://velog.velcdn.com/images/seorang42/post/acd23636-1446-47d3-92c3-db62970837ab/image.png"></img>

<hr>
<h2>state를 사용하는 이유</h2>
<p>카카오 로그인 시의 CSRF 공격을 방지하기 위해 state를 사용했습니다.</p>
<h3>CSRF 공격 시나리오</h3>
<ol>
<li>공격자가 직접 카카오 로그인 후, <code>code가 포함된 리다이렉트 URL</code>을 탈취합니다.</li>
<li>탈취된 URL로 다른 사용자(피해자)가 접근하게 유도합니다.</li>
<li>피해자가 해당 URL로 이동하면 서버가 OAuth 요청으로 인식하고 로그인을 진행합니다.</li>
<li>결과적으로 피해자의 컴퓨터에서 공격자의 계정으로 로그인이 완료되어 피해자의 브라우저 세션에 공격자가 접근할 수 있게 됩니다.</li>
</ol>
<h3>state의 역할</h3>
<p>로그인 시도 시 저장되는 <code>state</code>와 실제 로그인 로직 처리 시 전달받은 <code>state</code>가 동일한지 파악하여, 실제로 내가 만든 로그인 요청이 맞는지 확인할 수 있게 합니다.</p>
<p>이를 통해 다른 공격자가 생성한 악의적인 리다이렉트 URL로 접근했을 때, state가 일치하지 않아 실제 로그인 로직 처리가 진행되지 않고 결과적으로 CSRF 공격을 방지할 수 있습니다.</p>
<hr>
<h2>프론트엔드 리다이렉트 URL에 fragment(#)를 사용하는 이유</h2>
<p>Fragment로 access_token을 전달하는 방식이 쿼리 스트링을 통해 전달하는 방식보다 보안 측면에서 우수하여 Fragment를 사용하였습니다.</p>
<h3>장점</h3>
<ul>
<li>
<p>서버 전송 여부</p>
<ul>
<li>Query String (<code>?access_token=...</code>):
<ul>
<li>브라우저가 서버에 페이지를 요청할 때 이 값을 서버로 전달합니다.</li>
<li>따라서 서버의 액세스 로그(Access Log)에 토큰이 평문으로 남게 됩니다.</li>
</ul>
</li>
<li>Fragment (<code>#access_token=...</code>):
<ul>
<li>브라우저의 클라이언트 측(Javascript)에서만 인지할 수 있는 값입니다.</li>
<li>브라우저는 <code>#</code> 뒤에 오는 내용을 서버로 보내지 않습니다. 즉, 서버 로그에 토큰이 기록되지 않습니다.</li>
</ul>
</li>
</ul>
<p>⇒ 중간자 노출 방지: 토큰이 포함된 URL이 프록시 서버, 로드 밸런서, 혹은 브라우저의 <code>Referer</code> 헤더를 통해 외부로 유출되는 것을 원천 차단합니다.</p>
</li>
<li>
<p>SPA(Single Page Application) 친화적: React나 Vue 같은 환경에서는 서버를 거치지 않고 브라우저 단에서 URL을 감지해 데이터를 처리하는 것이 훨씬 효율적입니다.</p>
</li>
<li>
<p>일회성 휘발: <code>/auth</code> 페이지에서 <code>window.location.hash</code>를 통해 값을 읽고 세션 스토리지에 저장한 뒤, 바로 <code>/landing</code>으로 이동하면 브라우저 주소창에서도 토큰이 즉시 사라지게 되어 사용자에게도 안전합니다.</p>
</li>
</ul>
<h3>보안 측면에서의 차이 정리</h3>

구분 | Query String (?) | Fragment (#)
-- | -- | --
서버 로그 기록 | 기록됨 (보안 취약점) | 기록 안 됨 (안전)
브라우저 히스토리 | 기록됨 | 기록됨 (단, 서버 요청은 없음)
Referer 헤더 | 외부 링크 클릭 시 토큰 노출 위험 | 대부분의 브라우저에서 제외됨 (안전)
캐싱 | 프록시나 서버 캐시에 노출될 수 있음 | 노출되지 않음


<!-- notionvc: 3a34a65e-e390-4176-85c0-b042752544f9 -->