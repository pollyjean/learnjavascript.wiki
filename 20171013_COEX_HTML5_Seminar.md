# 웹과 고속화 기술의 융합, 그리고 킬러앱

2017-10-13
COEX 그랜드볼룸 101, 102호
[HTML5융합기술포럼](http://www.html5forum.or.kr/index.jsp)

—

## Session 01 : [Vulkan API](https://www.khronos.org/vulkan/)

- Open Standard Cross Platform 3D Graphics & Computing API
- Next OpenGL -\> Vulkan
- vs. OpenGLES
- Mobile / Mac / PC / Web
- for Game Engine 
- AR, VR Support
- 웹기술과 접근성은 떨어진다

—

## Session 02 : WebCL, WebVKc, 연산 고속화

### 웹브라우저 병렬 연산

- Javascript 병렬 연산 불능 그래서...
- SIMD.js
- WebCL : OpenCL 지원장치 이용
- 웹 어셈블리
- 보안이 문제

### [WebCL](https://www.khronos.org/webcl/)

- OpenCL to Web
- 웹에서 병렬연산
- 여러회사에서 구현하고 있음
- 브라우저의 기술과 연관되어 있음
- 실사용에 지원하는게 아직 없다
- 보안문제 있을 수 있다
- 오래되었고 발전이더디다

### WebVKc

- WebCL이 정체되는 동안 다른 방법을 모색
- WebCL 기반 Vulkan
- [WebVKc Sample](https://highweb-project.github.io/WebVKc-sample/Deform/)

—

## Session 03 : WebGL 대규모 시스템 시각화 기술

### [대규모 시스템  시각화 LAVISS - 네이버 [SlideShare] ](https://www.slideshare.net/deview/211-67605828)

- WebGL로 대규모 시스템을 시각화 (3D 노드, 트리구조)
- 웹브라우저에서 구현가능
- LAVISS : jQuery, [Three.js](https://threejs.org) 사용
- 웹에서 적용 : WebGL, CSS3D

#### Three.js

- 웹기반 3D 그래픽 가속 기능
- threeAnimate() 사용 (setInterval 대신)

—

## Session 04 : WebRTC-MCU

### 웹 화상통신

- WebRTC 기반 웹화상통화 [구루미](https://www.gooroomee.com) (크롬 기반)
- WebRTC : HTML5 하위 표준, 브라우저 간 통신 API
- MCU : 다자 통화 기술, 서버에서 대부분 처리, 분산 서버 처리 기술

—

## Session 05 : UNITY, xR

- UNITY : Graphic Engine
- xR(extended Reality)  : VR, AR, MR….etc
- ex : [Google Tilt Brush](https://youtu.be/TckqNdrdbgk)
- ex : [Baobab VR](http://www.baobabstudios.com)
- ex : [IKEA VR](http://www.ikea.com/ms/en_US/this-is-ikea/ikea-highlights/Virtual-reality/index.html)

—

## Session 06 : KHRONOS Standards Update

> Khronos royalty-free, open standards for 3D graphics, Virtual and Augmented Reality, Parallel Computing, Neural Networks, and Vision Processing.

- [KHRONOS Group](https://www.khronos.org) : OpenGL, Vulkan, WebGL, SPIR etc.
- Mobile AR 의 성능 문제

### Vulkan

> Vulkan is a new generation graphics and compute API that provides high-efficiency, cross-platform access to modern GPUs used in a wide variety of devices from PCs and consoles to mobile phones and embedded platforms.

- The Future of Graphics
- CrossPlatform 3D API
- Vulkan-Unity, Vulkan-Cryengine
- vs. DirectX12, Metal
	 
### SPIR

> The first open standard intermediate language for parallel compute and graphics

- Mid-Level Programing Language
- LLVM

### [Vulkan Portability](https://www.khronos.org/blog/khronos-announces-the-vulkan-portability-initiative)

- Vulkan to Another 3D Graphic API

###  [OpenXR](https://www.khronos.org/openxr)

- Cross-Platform, Portable, Virtual Reality

### [WebGL](https://www.khronos.org/webgl/)

- [WebGL Samples](http://webglsamples.org)

### [glTF](https://www.khronos.org/assets/uploads/apis/glTF-20-Launch_Jun17.pdf)

- 3D Graphics File Format

—

## Session 07 : AMP Components

발표자 : [techhtml](http://techhtml.github.io)

### [AMP](https://www.ampproject.org/ko/) 는…

- 비동기 자바스크립트만 허용 (유저 JS차단)
- 확장메커니즘이 렌더링을 차단하지않도록 한다 (iframe으로 감싸서)

### AMP HTML

 - 유저 JS대신 Custom Elements  제공
- Built-in library 사용

### custom elements

- AMP Plug-in
- ex : [amp-imgur](https://www.ampproject.org/docs/reference/components/amp-imgur)	

—

## Session 08 : PWA Progressive Web Apps

- 2005년 Ajax :  ex-지도 서비스
- 2013년 Mobile Device가 PC Device를 앞서다
-  Native App \> Mobile Web App
- 주로 쓰는 앱만 쓴다 (3개 이하)
- 거의 새로운 앱을 설치하지 않는다
- 웹은 범용적이고 앱은 기능/성능 위주

### Progressive Web App

- ‘범용적인 웹앱의 기능/성능을 앱 수준으로 향상’하는 방법들
- 사용자가 불편하지 않게
- Progressive Web Apps are Progressive

#### Web UX 향상 : 신뢰성

- 오프라인 웹 앱(Coverage, Lie-Fi 상태에서도)
- 오프라인에서도 멈추지 않고 사용할 수 있게
- 연속성 : 스플래시 스크린

#### Web UX 향상 : 고성능

- 시간 = 돈
- 3초 룰

#### Web UX 향상 : Engaging

- 서비스 접근성 : Home Screen Icon
- 몰입 : Full Screen Service
- 알림 : Web Push, Notification

#### Service Workers

- 신뢰성 높은 어플리케이션 구현
- Offline Cache 기능 :  프록시를 자바스크립트를 통해 클라이언트 상에서 지원
- Push Service 기능

#### HTTPS 사용

- 식별성
- 개별성
- 무결성

#### 적용 사례

- [https://www.konga.com](https://www.konga.com) : PWA 전면 적용
- [https://m.airberlin.com](https://m.airberlin.com) : PWA 전용사이트
- [https://weather.com](https://weather.com) : 기능(웹푸시) 추가

—

## Session 09 : HTML5, JS 기반 웹고속화 기술

Javascript 기반 V8 Engine
Mozilla Quantum Engine

### 웹고속화 분석

- 각 브라우저 개발자 모드 활용
- Debugger, Timeline, Network 등 분석

### 초기로딩 최적화

- HTTP 요청을 줄이기 (트래픽 최소화, Header 만료기한, Header Cache 기능)
- HTTP 사이즈를 줄이기 (소스 압축)
- 웹서버 접속시간을 줄이기 (서버 재연결 최소화)

### 노드생성 최적화

- 화면생성 방식 최적화
- 렌더링 엔진 최적화  : 화면 그려주는(paint)거 최적화, 한번에 계산하고 한번에 보여주자
- reflow, repaint 최소화하기
- node, depth를 줄이자
- 일일이 스크립트로 스타일을 정의하지 말고 css로 한번에

### 스크립트 최적화

- DOM 접근최소화
- 불필요한 변수 선언 최소하
- delay loading
- 객체/배열  리터럴 사용

### 메모리 누수

- 사용할수록 느려진다?
- 특정화면에서 느려진다?
- Null 값 처리 등
- Memory - Profiles - Snapshot 활용

—

## Session 10 : 웹고속화 개발자 생태계 구축

- 양극화 문제
- 파편화 문제
- 성능 개선(실행속도)
- 기능지원(API)
- 개발도구

### 기술 배경

- 모바일 멀티코어 CPU/GPU
- KHRONOS - Vulkan API (vs. DX12, Metal)
- WebAssembly(binary format for the web)
- WebGPU(GPU 구동 표준 JS API)

### 활용분야

- 3D 게임
- 빅데이터 시각화
- AR/VR
- WebRTC, 얼굴인식
- 웹기반 딥러닝