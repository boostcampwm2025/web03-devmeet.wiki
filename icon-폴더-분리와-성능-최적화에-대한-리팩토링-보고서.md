<aside>
💡

### 고민

- Barrel Export 패턴의 장점 → 유지보수성을 높일 수 있음 / 아이콘 관리의 이점
- 우려되는 지점 → 성능 이슈(트리 쉐이킹) : 원하지 않거나 사용하지 않는 아이콘들이 import 되거나 export 될 수 있다는 단점

- 위의 2가지 내용을 고민하면서 아이콘 폴더 분리를 고민함

- 결론 : barrel export를 사용하기로 함
    - 이유1 : 팀 내에서 barrel export 방식을 사용하기로 함 단, 아이콘이 많지 않다는 점에서 큰 성능 저하가 발생하지 않는 다는 선에 한해 도입하기로함 → 하지만 명확하게 아이콘이 몇개 이상이면 성능 저하가 발생하는지 측정하기는 어려우며 또한 whiteboard에서나 해당 프로젝트 내에서 사용하는 icon들이 많을 것이라고 판단함(whiteboard만 해도 굉장히 많은 아이콘들이 import 되어 있었으며 이정도 해도 제 판단으로는 많다고 판단하였고 그리고 이후 추가될 Icon들도 생각해보니 굉장히 많다고 생각했습니다.)
        - 기존 `/src/assets/icons/whiteboard`하단에만 들어가있던 Icon 파일들
            
   
    - 이유2 : 기존 `icons/whiteboard` 에 아이콘 수정이 굉장히 많이 일어나고 있었으며 유지보수 관리가 힘들다고 판단하였음 → 특정 icon들이 어디서 사용되는지 명확히 한눈에 파악하는 것은 어려웠으며 추후에 수정이 많이 일어날텐데(크기를 맞추거나 이름 변경 등) 이 때 힘들것이라고 판단함
    - 이유3 : 하단에서 설명할 nextjs의 번들링 과정
</aside>

# 개요

- 프로젝트 내 아이콘(`assets/icons/whiteboard`)의 개수가 증가함에 따라, 유지보수성을 높이기 위해 폴더 구조를 카테고리별로 분리하고 `Barrel Export` 패턴을 도입하였습니다.
- 이 과정에서 발생할 수 있는 트리쉐이킹(Tree Shaking) 문제와 CSS 누락 문제를 `package.json` 설정을 통해 최적화하였습니다.

# Barrel Export 패턴이란

- `index.ts` 를 사용하여 내부의 복잡한 파일 구조를 숨기고 외부에는 단일 진입점만 남기는 디자인 패턴

## 예시 barrel export 패턴 import 시

### 적용 전

- 하단의 코드를 살펴보면 ArrowIcon과 TextBoxIcon의 위치는 다름
    - `ArrowIcon` → `'@/assets/icons/whiteboard/arrow/arrowIcon'`
    - `TextBoxIcon` → `'@/assets/icons/whiteboard/text/textBoxIcon'`

```jsx
import ArrowIcon from '@/assets/icons/whiteboard/arrow/arrowIcon';
import TextBoxIcon from '@/assets/icons/whiteboard/text/textBoxIcon';
```

### 적용 후

- 각 폴더마다 export가 되어 있고 이를 최상단 `whiteboard/index.ts`에서 다시한번 export 하고 있는 상황

```jsx
import { ArrowIcon, TextBoxIcon } from '@/assets/icons/whiteboard';
```

## Barrel Export 패턴을 도입했을때 장점

### 캡슐화 :

- 외부 컴포넌트(`ToolbarContainer`)는 아이콘이 `arrow` 폴더에 있는지 `shape` 폴더에 있는지 알 필요 없음
- 나중에 아이콘 파일을 다른 폴더로 옮겨도, 최상위 `index.ts`만 수정하면 외부 코드는 수정할 필요 없음

### 가독성 향상 **:**

- import 구문이 한 줄로 정리되어 코드가 깔끔해짐
- IDE의 자동 완성 기능이 더 효율적으로 동작함

### 응집도 증가 (소프트웨어 공학 관점) **:**

- 관련된 아이콘끼리 폴더(`arrow`, `shape` 등)로 묶여 있어 파일 관리 용이함(사실 코드에 대한 응집도는 아니지만 프로젝트 유지보수의 장점에서 생각했을 때 생각난거)

## Barrel Export 패턴을 도입했을때의 우려사항(단점이 될 수도 있는 트레이드오프 상황)

- 기존에 말씀 드렸던 barrel export 패턴 도입 시 번들링 중 트리 쉐이킹 시에 불필요한 코드 로딩 문제가 생기는 것 아니냐? 가 제일 컸음

### 트리 쉐이킹 실패 가능성

- 상황 : `ArrowIcon` 하나만 import 하고자함
- 우려사항 : 번들러가 `index.ts` 를 해석하는 과정에서 사용하지 않는 수십 개의 다른 아이콘 까지 전부 번들링에 포함 시킬 가능성이 존재함(실제로 포함 시킨다고 함)
- 결과
    - 초기 로딩 속도 저하
    - 번들 사이즈(JS 파일 크기)가 불필요하게 증가되는 문제

## 해결 과정

- `Next.js` 의 번들링 과정을 살펴봄
- `package.json` 의 `sideEffect` 설정

### Next.js에서의 내장 최적화

- Next.js의 npm run bulid 시 기본적으로 강력한 tree shaking을 수행한다고 함
    - 강력한 tree shaking?
        - `index.ts` 하나의 파일 안에 섞여 있어도 그 안에서 사용된 것과 사용되지 않은 것들을 엄격하게 분리함
- Next.js 에서 이미 SWC가 내장되어 있음
    - SWC 컴파일러를 통해 배럴 파일의 import 경로를 효율적으로 분석하며 개발 서버 구동 속도 저하도 미미하게 됨
    - SWC 컴파일러
        - Next.js 12버전 이상부터는 SWC가 기본값인데 현재 16버전으로 확인함 → 즉 이미 내장되어 있음
    - SWC 간단 설명
        - Speedy Web Compiler - 직역하면 `빠른 웹 컴파일러`
            - 번역기 느낌 : 우리가 작성한 타입스크립트나 자바스크립트를 브라우저가 이해할 수 있도록하는 번역기 느낌인데 기존 번역기보다 속도가 빠른 새로운 번역기(기존 Babel 보다 빠르다고 함)

### `package.json`의 `sideEffect` 설정

```jsx
{
  "sideEffects": [
    "*.css",
    "*.scss",
    "**/*.css"
  ]
}
```

- 현재 이를 해결하기 위해 frontend/package.json에 sideEffect 관련한 내용을 추가함
- 동작원리
    - 번들러가 필요한것 외의 다른 것을 만나면 필요한 것을 제외한 나머지 export 구문은 최종 결과물에서 제거함
    - CSS 예외처리 한 이유 : false로 설정할 경우 글로벌 스타일(global.css)나 Tailwind CSS 파일까지 필요 없는 파일로 잘못 판단하여 삭제 할 수도 있다고 하여 이를 방지 하기 위해 CSS 파일들을 보존 시킴

## 기존에 우려 했던 상황과 차이난 점

### React에서의 Barrel Export

- 주로 Webpack과 Babel 조합을 사용함
    - Babel의 한계 : 정적분석(안쓰는 코드를 잘라내는 것은 상대적으로 약함)
    - Barrel File 위험 : 위에서 말했던 tree shaking 시 들어가는 문제들이 자주 발생함

### Next.js에서의 Barrel Export

- 튜닝된 Webpack과 SWC 조합 사용
    - SWC : 정적 분석을 효율적으로 꼼꼼히 수행
    - 기본 설정에서 최적의 Tree Shaking 과정을 거침

### 결론 : react에서 발생하는 Tree shaking 관련 문제는 next.js에서 “덜” 걱정해도 된다