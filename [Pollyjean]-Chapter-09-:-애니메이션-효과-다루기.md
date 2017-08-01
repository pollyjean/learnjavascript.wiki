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

화면에서 투명(`opacity`)하게 그리고 크기를 조절(`width`, `height`)하여 사라지게 하거나 보이게 하지만 요소를 삭제하지는 않음

```
$('div').hide(); // 사라짐
$('div').hide(300); // 300밀리초 동안 사라짐 'slow', 'normal','fast 사용 가능
$('div').hide(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').hide(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 플러그인 있음
$('div').show(); // 나타남
$('div').show(300); // 300밀리초 동안 나타남 'slow', 'normal','fast 사용 가능
$('div').show(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').show(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 함수 플러그인 있음
```

#### 페이드 인/아웃

화면에서 크기를 바꾸지 않고 투명(`opacity`)하게 사라지게 하거나 나타나게 함 

```
$('div').fadeIn(); // 나타남
$('div').fadeIn(300); // 300밀리초 동안 나타남 'slow', 'normal','fast 사용 가능
$('div').fadeIn(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').fadeIn(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 플러그인 있음
$('div').fadeOut(); // 사라짐
$('div').fadeOut(300); // 300밀리초 동안 사라짐 'slow', 'normal','fast 사용 가능
$('div').fadeOut(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').fadeOut(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 함수 플러그인 있음
```

#### 슬라이드 업/다운

아래로 펼쳐지며 나타나게(`slideDown`) 하거나 위로 말리며 사라지는(`slideUp`) 효과

```
$('div').slideDown(); // 나타남
$('div').slideDown(300); // 300밀리초 동안 나타남 'slow', 'normal','fast 사용 가능
$('div').slideDown(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').slideDown(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 플러그인 있음
$('div').slideUp(); // 사라짐
$('div').slideUp(300); // 300밀리초 동안 사라짐 'slow', 'normal','fast 사용 가능
$('div').slideUp(300, function(){...}); // 300밀리초 후, 효과가 완료되면 function() 실행
$('div').slideUp(300, 'swing'); // 움직임의 속도를 조절하는 easing 함수 조절, easing 함수 플러그인 있음
```

#### 리터럴 객체를 이용한 애니메이션 메서드 옵션

순서에 상관없이 '옵션 : 값' 형식으로 각 기능을 사용 할 수 있다

```
$target.show({
  easing: "swing",
  duration: 2000,
  start: function(){...},
  complete: function(){...}
});
```

---

## Lesson 03 : 사용자 정의 애니메이션

### 애니메이션 만들기

리터럴 객체로 스타일 속성을 주고 애니메이션 효과를 설정한다.

```
$img.animate({
  opacity:0.2,
  left: 200,
  top: 300 
}, 2000, "swing", function() {...});
```

### 애니메이션 멈추기

중복되는 애니메이션 처리나 부드럽게 이어지는 애니메이션을 위해서도 `stop()`을 사용한다.

```
$img.stop();
```