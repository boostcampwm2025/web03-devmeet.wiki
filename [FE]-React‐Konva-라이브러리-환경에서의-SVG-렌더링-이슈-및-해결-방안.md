<h1>개요</h1>
<ul>
<li>React 기반의 웹 애플리케이션에서 SVG 아이콘을 사용할 때, 일반적인 DOM 환경(<code>react-dom</code>)과 Canvas 환경(<code>react-konva</code>)은 렌더링 방식에 차이가 존재</li>
<li>React-Konva 내에서 일반적인 SVG 컴포넌트 사용이 불가능한 원인 분석 및 적용 가능한 해결책 제시</li>
</ul>
<h1>문제 원인 분석: 왜 <code>&lt;svg&gt;</code> 태그가 안 되는가?</h1>
<h2>1. 렌더링 컨텍스트의 차이 (DOM vs Canvas)</h2>
<ul>
<li><strong>React-DOM</strong>
<ul>
<li>브라우저의 <strong>DOM 트리</strong>를 구성함</li>
<li><code>&lt;div&gt;</code>, <code>&lt;span&gt;</code>, <code>&lt;svg&gt;</code> 등 실제 HTML 태그를 생성하여 화면에 표시</li>
</ul>
</li>
<li><strong>React-Konva</strong>
<ul>
<li>HTML5 <strong>Canvas API</strong>를 추상화한 라이브러리</li>
<li>Canvas는 단 하나의 HTML 태그(<code>&lt;canvas&gt;</code>)이며 그 내부는 픽셀(Pixel) 데이터로만 존재</li>
</ul>
</li>
</ul>
<h2>2. 호환 불가</h2>
<ul>
<li>
<p>React-Konva의 <code>&lt;Stage&gt;</code>와 <code>&lt;Layer&gt;</code> 내부는 DOM 트리가 아님</p>
<p>→ 브라우저가 해석해야 하는 HTML 태그(<code>&lt;svg&gt;</code>, <code>&lt;path&gt;</code>, <code>&lt;g&gt;</code>)를 Canvas 내부에 직접 삽입이 불가함</p>
</li>
<li>
<p>React-Konva는 오직 Konva가 정의한 도형 컴포넌트(<code>&lt;Rect&gt;</code>, <code>&lt;Circle&gt;</code>, <code>&lt;Path&gt;</code>, <code>&lt;Image&gt;</code> 등)만을 이해하고 이를 Canvas 그리기 명령(<code>ctx.moveTo, ctx.fill</code> 등)으로 변환함.</p>
</li>
</ul>
<h3>결론</h3>
<ul>
<li>&lt;svg&gt; 태그를 반환한다면, React-Konva는 이를 캔버스 위에 그릴 방법을 알지 못해 무시하거나 에러를 발생시킴.</li>
</ul>

<br><br>

<h1>주요 해결 방안 및 기술 분석</h1>
<h2>1. <code>&lt;Path&gt;</code> 컴포넌트 사용 (Vector 방식)</h2>
<ul>
<li>SVG 내부의 경로 데이터(<code>d</code> 속성)만 추출하여 Konva의 <code>&lt;Path&gt;</code> 컴포넌트에 주입</li>
<li><strong>구현 방식:</strong> SVG 파일의 <code>&lt;path d=&quot;...&quot;&gt;</code> 문자열을 복사하여 사용</li>
<li><strong>장점</strong>
<ul>
<li><strong>완벽한 벡터 렌더링:</strong> 확대/축소 시 깨짐이 없음</li>
<li><strong>동적 스타일링:</strong> Props를 통해 색상(<code>fill</code>), 테두리(<code>stroke</code>)를 실시간으로 변경 가능 (예: 호버 시 색상 변경)</li>
<li><strong>성능:</strong> 메모리 점유율이 낮음</li>
</ul>
</li>
<li><strong>단점</strong>
<ul>
<li><strong>복잡도:</strong> SVG(그라디언트, 다중 경로, 마스크 등)를 옮기기 번거로움</li>
<li><strong>유지보수:</strong> 아이콘 변경 시 코드를 직접 수정해야 함</li>
</ul>
</li>
</ul>
<h2>2. <code>use-image</code> 사용 (Raster / Bitmap 방식)</h2>
<ul>
<li>SVG 파일을 외부 이미지 리소스(URL)로 간주하고 로딩하여 <code>&lt;Image&gt;</code> 컴포넌트로 그리는 방식</li>
<li><strong>구현 방식:</strong> <code>use-image</code> 훅으로 SVG 파일을 로드하여 <code>image</code> prop에 전달</li>
<li><strong>장점:</strong>
<ul>
<li><strong>구현 용이성:</strong> 파일 경로만 있으면 되므로 간편함</li>
<li><strong>복잡한 이미지 표현:</strong> 복잡한 로고도 원본 그대로 표현됨</li>
</ul>
</li>
<li><strong>단점:</strong>
<ul>
<li><strong>스타일 제어 불가:</strong> 이미 만들어진 이미지이므로 코드 레벨에서 색상을 바꿀 수 없음 (CSS fill 적용 불가 → 위에서 말한 사용자 액션에 따른 색상 변경 불가)</li>
<li><strong>네트워크 요청:</strong> 별도의 HTTP 요청이 발생</li>
</ul>
</li>
</ul>
<h1>그 외의 대안</h1>
<ul>
<li>특수한 상황에서 고려할 수 있는 방법</li>
</ul>
<h2>1. HTML Overlay (<code>react-konva-utils/Html</code>)</h2>
<ul>
<li>
<p>캔버스 위에 HTML <code>div</code>를 절대 좌표(Absolute Position)로 띄워서 겹쳐 보여주는 방식</p>
<p>→ <code>비디오,youtube</code>에 사용된다면 좌표를 계속 계산해야함</p>
</li>
<li>
<p><strong>원리:</strong> Canvas 안에 그리는 것이 아니라, Canvas <strong>위에</strong> 떠 있는 DOM 요소를 생성</p>
</li>
<li>
<p><strong>장점</strong></p>
<ul>
<li>기존 React SVG 컴포넌트(<code>&lt;YoutubeIcon /&gt;</code>)를 그대로 재사용 가능</li>
<li>CSS 효과 사용 가능.</li>
</ul>
</li>
<li>
<p><strong>단점:</strong></p>
<ul>
<li><strong>성능 저하:</strong> DOM 요소가 많아지면 캔버스의 장점(고성능)이 사라짐</li>
<li><strong>동기화 문제:</strong> 줌(Zoom)이나 패닝(Panning) 시 캔버스 좌표와 DOM 좌표를 완벽하게 동기화하기 까다로움</li>
<li><strong>이벤트 버블링:</strong> 캔버스의 클릭 이벤트와 DOM의 클릭 이벤트가 꼬일 수 있음</li>
</ul>
</li>
</ul>
<h2>2. SVG String to Image (동적 변환)</h2>
<p>SVG 코드를 문자열로 가지고 있다가, 브라우저 메모리 상에서 이미지로 변환(<code>Base64</code> 등)하여 그리는 방식.</p>
<ul>
<li><strong>원리:</strong> <code>new Image()</code> -&gt; <code>src = 'data:image/svg+xml;base64,...'</code></li>
<li><strong>장점</strong>
<ul>
<li>외부 파일 없이 코드 내에서 아이콘 관리 가능</li>
<li><code>use-image</code>와 유사하지만 네트워크 요청 없음.</li>
</ul>
</li>
<li><strong>단점</strong>
<ul>
<li>여전히 색상 변경 등 동적 스타일링은 어려움</li>
</ul>
</li>
</ul>
<h1>비교</h1>

비교 항목 | Path (Vector) | use-image (Bitmap) | HTML Overlay
-- | -- | -- | --
선명도 | 최상 (벡터) | 상 (벡터 기반 이미지) | 최상 (DOM)
색상 변경 | 가능 | 불가능 | 가능
구현 난이도 | 중 (데이터 추출 필요) | 하 (파일 로드) | 상 (좌표 동기화 필요)
성능 | 우수 | 우수 | 좋지 않음 (다량 사용 시)

# 참고 자료
- [Konva를 사용하여 캔버스에 SVG 이미지를 그리는 방법](https://konvajs.org/docs/sandbox/SVG_On_Canvas.html)
- [HTML5 canvas Path](https://konvajs.org/docs/shapes/Path.html)
- [HTML5 canvas Image](https://konvajs.org/docs/shapes/Image.html)

작성자 : Kuma