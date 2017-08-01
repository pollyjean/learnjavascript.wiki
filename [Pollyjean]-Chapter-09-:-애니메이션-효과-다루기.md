# Chapter 09 : 애니메이션 효과 다루기

## Lesson 01 : jQuery 애니메이션 효과

### 웹 라이브러리 애니메이션

* 코어 : Javascript Core(단순 타이머), CSS(미지원), CSS3, SVG
* 자바스크립트 라이브러리 : jQuery 라이브러리, TweenJS, GreenSock

### jQuery 애니메이션 효과

* 기본 효과 : 등장 효과(`show`, `hide`), 페이드 효과(`fadeIn`, `fadeOut`), 슬라이드 효과(`slideIn`, `slideOut`)
* 사용자 정의 효과 : `animation()` 메서드를 이용해서 만드는 효과, 기본효과도 이걸로 만들어짐

---

## Lesson 02 : 기본 애니메이션 효과 다루기

### 기본 효과 종류

* 사라지고 나타나기
* 이징 함수
* 페이드 인/아웃
* 슬라이드 업/다운
* `options` 활용

#### 사라지고 나타나는 효과

화면에서 사라지게 하거나 보이게 하지만 요소를 삭제하지는 않음

```
$('div').hide(); // 사라짐
$('div').hide(300); // 300밀리초 동안 사라짐 'slow', 'normal','fast 사용 가능
$('div').hide(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').hide(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 플러그인 있음
$('div').show(); // 나타남
$('div').show(300); // 300밀리초 동안 나타남 'slow', 'normal','fast 사용 가능
$('div').show(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').show(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 플러그인 있음
```