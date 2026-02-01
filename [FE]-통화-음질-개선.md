# 문제 상황

음성 통화 기능을 구현한 뒤 실제로 사용해 보니, 음질과 관련된 문제가 여러 가지 발견되었습니다.

- 키보드를 치는 소리, 주변 환경 소음이 그대로 상대방에게 전달됨
- 이어폰 없이 통화를 할 경우, 스피커에서 나온 소리가 다시 마이크로 들어가 **하울링**이 발생함

⇒ 이로 인해 통화를 하기에 불편함이 있었고, 실제 서비스로 사용하기에는 음성 품질 개선이 필요하다고 판단했습니다.

---

# 개선 시도 1 : 브라우저 기본 기능(Web Audio API) 활용

가장 먼저 별도의 라이브러리를 사용하지 않고, **브라우저에서 기본으로 제공하는 기능**을 활용해 문제를 해결해보고자 했습니다.

브라우저의 `getUserMedia()` 함수에는 음성 품질을 개선하기 위한 몇 가지 옵션이 제공됩니다.

### 사용한 옵션과 역할

- **autoGainControl**
    
    사용자의 목소리가 너무 작으면 자동으로 키워주고, 너무 크면 줄여주는 기능입니다.
    
    → 마이크와의 거리와 상관없이 일정한 음량을 유지할 수 있습니다.
    
- **echoCancellation**
    
    스피커에서 출력된 소리가 다시 마이크로 들어오는 경우, 이를 감지해 제거하는 기능입니다.
    
    → 하울링 현상을 방지할 수 있습니다.
    
- **noiseSuppression**
    
    사람의 목소리가 아닌 지속적인 잡음(선풍기, 에어컨 소리 등)을 줄여주는 기능입니다.
    

### 결과

- `autoGainControl`과 `echoCancellation`은 **눈에 띄는 효과**가 있었습니다.
    
    특히 하울링 문제가 크게 줄어들어, 이어폰 없이도 비교적 안정적인 통화가 가능해졌습니다.
    
- 하지만 `noiseSuppression`은
    - 키보드 소리
    - 주변에서 간헐적으로 발생하는 잡음
    
    과 같은 소음을 효과적으로 제거하지 못했습니다.
    

⇒ 즉, **기본 기능만으로는 잡음 제거에 한계가 있었고**, 보다 정교한 방법이 필요하다고 판단했습니다.

---

# 개선 시도 2 : 딥러닝 기반 잡음 제거(RNNoise) 도입

잡음 제거에 특화된 방법을 찾던 중 **RNNoise**라는 기술을 알게 되었습니다.

### RNNoise란?

RNNoise는 **딥러닝(RNN, 순환 신경망)** 을 활용해,

- 사람의 목소리
- 주변 잡음(키보드 소리, 선풍기 소리 등)

을 구분하고, **목소리만 남기도록 필터링**하는 기술입니다.

딥러닝 기술을 사용하지만,

- 연산량이 적고
- 속도가 빠르며
- 라즈베리 파이 같은 저사양 환경에서도 동작할 정도로 가볍게 설계되어 있습니다.

⇒ 이러한 특징 덕분에, **웹 기반 화상 통화 서비스에도 충분히 적용 가능하다고 판단**했습니다.

## 라이브러리 선택 과정

RNNoise를 직접 구현하기보다는, 기존에 잘 만들어진 라이브러리를 활용하고자 했습니다.

라이브러리 선택 기준은 다음과 같았습니다.

- npm 기준 다운로드 수 (신뢰도)
- 빠른 적용이 가능한 문서나 데모 코드 존재 여부
- TypeScript 환경에서 문제없이 사용 가능한지
- 무료

### 1. @jitsi/rnnoise-wasm

- 화상 통화 서비스로 유명한 **Jitsi**에서 제공하는 RNNoise 기반 WASM 모듈
- RNNoise 성능을 개선한 바이너리 파일을 제공

하지만

- 단순히 **WASM 파일만 제공**
- 직접 실행 로직(프로세서)을 구현해야 함
- 타입 정의가 없어 TypeScript 환경에서 사용하기 까다로움

⇒ 결과적으로 현재 프로젝트 적용하기 어렵다고 판단했습니다.

### 2. @sapphi/web-noise-suppressor (최종 선택)

- RNNoise 기반 잡음 제거 라이브러리
- WASM 모듈 + 실행을 위한 프로세서 코드 제공
- 데모 코드와 문서가 잘 정리되어 있음
- TypeScript 타입 정의 포함

⇒ 비교적 적은 비용으로 빠르게 적용할 수 있었고, 이번 프로젝트에 가장 적합한 라이브러리라고 판단하여 선택했습니다.

## 추가 개선 : Noise Gate 적용

추가로, 해당 라이브러리에서 제공하는 **Noise Gate 기능**도 함께 적용했습니다.

- 일정 음량 이하의 소리는 아예 송출하지 않도록 처리
- 사용자가 말하지 않을 때 발생하는 작은 잡음을 제거

⇒ 이를 통해 통화 중 불필요한 소음이 더 줄어들었습니다.

---

# 결론

** 동일한 마이크와 스피커 사운드로 녹음된 음성 파일입니다. 직접 말한 뒤 송출되는 소리를 녹음하는 과정에서 음성이 끊기는 현상이 발생하지만, 실제 서비스 내에서 발생하는 문제는 아니라 잡음의 정도로 평가해주시면 감사하겠습니다! **

### 개선 전

[fe음질1.mp3](https://github.com/user-attachments/files/24993016/fe.1.mp3)


### 브라우저 기본 기능 사용 시

[fe음질2.mp3](https://github.com/user-attachments/files/24993021/fe.2.mp3)


### RNNoise + NoiseGate 사용 시

[fe음질3.mp3](https://github.com/user-attachments/files/24993023/fe.3.mp3)


브라우저 기본 기능만 사용했을 때보다 RNNoise 기반 잡음 제거를 적용한 이후 **음성 통화 품질이 개선**된 것을 확인할 수 있었습니다. 음성과 전반적으로 함께 존재했던 미세한 잡음이 많이 제거되었으며, 키보드 테스트 시 키보드의 소리가 많이 줄어든 것으로 RNNoise 적용의 효과를 확인해볼 수 있었습니다.

구현된 코드는 [이 곳](https://github.com/boostcampwm2025/web03-devmeet/blob/main/frontend/src/utils/noiseFilter.ts)에서 확인해볼 수 있습니다.

---

# 참고자료

[[Mozilla - RNNoise](https://jmvalin.ca/demo/rnnoise/)](https://jmvalin.ca/demo/rnnoise/)

[[@jitsi/rnnoise-wasm Github](https://github.com/jitsi/rnnoise-wasm)](https://github.com/jitsi/rnnoise-wasm)

[[@sapphi/web-noise-suppressor Github](https://github.com/sapphi-red/web-noise-suppressor)](https://github.com/sapphi-red/web-noise-suppressor)


<br/>

작성자: [Tony](https://github.com/seorang42)