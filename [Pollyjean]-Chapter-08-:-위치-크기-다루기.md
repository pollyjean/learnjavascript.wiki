# Chapter 08 : 위치 크기 다루기

## Lesson 01 : 요소의 위치 및 크기 관련 기능

요소의 위치를 다루는 건 기본적으로 `CSS()`로 다루는데 각 스타일은 단위(px, %, em, rem 등)가 있어서 문자열로 처리한다.<br>
jQuery는 연산하기 쉽게 하기 위해 숫자값으로 구할 수 있는 메서드들을 제공한다

```
$('div').css('left') // 리턴값 : '30px' 이라는 문자열
$('div').position().left // 리턴값 : 30 이라는 숫자
```

### 부모 좌표 노드 구하기

부모 노드 중 `position:absolute`나 `position:relative` CSS속성을 가진 가장 가까운 노드를 찾는다.

```
$('div').offsetParent();
```

### 지역 좌표 구하기

부모 노드 좌표 `offsetParent()`를 기준으로 `left:0`, `top:0` 위치를 시작점으로 하는 위치값

```
$('div').position().left;
$('div').position().top;
```

### 지역 위치 설정하기

`css()`를 사용한다. 위치 값은 문자열, 숫자(단위는 px) 모두 가능하다.

```
$('div').css('top', 20);
$('div').css({top: 20, left: '10px'});
```

### document 기준 위치(문서 기준 전역 좌표) 구하기

화면 기준이 아닌 전체 HTML 문서 기준 좌표

```
$('div').offset().left; // 전체 문서에서 div 왼쪽 끝 위치
$('div').offset().top; // 전체 문서에서 div 위쪽 끝 위치
```

### document 기준 위치(문서 기준 전역 좌표) 설정하기

이런 방법으로 오브젝트를 움직일 수 있으나,<br>
보통은 부모노드를 기준으로 좌표를 변경하는 방식으로 한다.

```
$('div').offset({left:100,top:200});
```

### 요소의 크기 알아보기

크기에 관련된 영역들은

* Element Size
* Padding
* border
* margin

```
// Element Size
$('div').width();
$('div').height();

// Element Size + Padding
$('div').innerWidth();
$('div').innerHeight();

// Element Size + Padding + Border
$('div').outerWidth();
$('div').outerHeight();

// Element Size + Padding + Border + Margin
$('div').outerWidth(true);
$('div').outerHeight(true);
```

### 요소의 크기 조정

```
// Element Size
$('div').width(200);
$('div').height(300);

// Element Size + Padding
$('div').innerWidth(200);
$('div').innerHeight(300);
```

### 요소의 스크롤 위치 알아보기

부모보다 자식이 더 큰 상태에서 `overflow:hidden` 또는 `overflow:scroll` 등의 큰 요소를 가리는 상태가 되면 스크롤 위치를 다룰 수 있습니다.

```
$('div').scrollLeft(); // 보이는 영역 왼쪽 끝에서 자식의 안보이는 영역 왼쪽 끝 까지의 거리(x축)
$('div').scrollTop(); // 보이는 영역 윗쪽 끝에서 자식의 안보이는 영역 윗쪽 끝 까지의 거리(y축)
```

### 요소의 스크롤 위치 설정하기

```
$('div').scrollLeft('5px'); // 보이는 영역 왼쪽 끝에서 자식의 안보이는 영역 왼쪽 끝 방향으로 5px 이동
$('div').scrollTop('10px'); // 보이는 영역 윗쪽 끝에서 자식의 안보이는 영역 윗쪽 끝 방향으로 10px 이동
```

---

## Lesson 02 : 문서의 위치 및 크기 관련 기능

* document : html 문서 전체 - 안보이는 부분도 포함
* screen : 모니터 화면 크기
* window : 화면에 보이는 영역만

### 문서의 크기

```
$(document).width();
$(document).height();
```

---

## Lesson 03 : 화면의 위치 및 크기 관련 기능

javascript에서 기본 제공하는 기능

```
screen.width // 모니터 전체 폭
screen.height // 모니터 전체 높이
screen.availWidth // 모니터 작업 영역 전체 폭 (작업표시줄 제외)
screen.availHeight // 모니터 작업 영역 전체 높이 (작업표시줄 제외)
```

---

## Lesson 04 : 윈도우의 위치 및 크기 관련 기능

### 기본 크기 구하기

보이는 화면 영역의 크기 구하기

```
window.innerWidth; // 보이는 화면 영역 내부 폭 
window.innerHeight; // 보이는 화면 영역 내부 높이
$(window).width(); // 메뉴바 툴바 포함한 보이는 영역 폭
$(window).height(); // 메뉴바 툴바 포함한 보이는 영역 높이
window.outerWidth; // 메뉴바 툴바 스크롤바 포함한 보이는 영역 폭 
window.outerHeight; // 메뉴바 툴바 스크롤바 포함한 보이는 영역 높이
```

### 윈도우 크기 설정하기

`window.open()` 으로 만든 윈도우(팝업)의 크기만 변경 할 수 있다.

```
window.resizeTo(200,300) // 팝업의 크기를 가로 200px, 세로 300px 변경한다.
```

### 윈도우 크기가 변했을 때 이벤트

화면 크기가 변경되었을때 window 에서 발생하는 이벤트 처리<br>
모바일에서 가로 세로 화면 회전 시 유용

```
$(window).on('resize', function() {
  ...
});
```

### 윈도우 위치 다루기

```
window.screenLeft // 화면 왼쪽 끝에서의 창의 위치
window.screenTop // 화면 위쪽 긑에서의 창의 위치
```

`window.open()` 한 것만 위치를 설정 할 수 있다

```
window.moveTo(100,200) // 화면에서 100(왼쪽부터), 200(윗쪽부터) 위치로 창 이동
window.moveBy(10,20) // 화면에서 10(왼쪽부터), 20(윗쪽부터) 만큼 창 이동
```

### 윈도우 스크롤 다루기

document 영역의 스크롤 위치 구하기

```
window.pageXOffeset // 문서의 가로축 위치
window.pageYOffeset // 문서의 세로축 위치
```

스크롤 위치 움직이기

```
window.scrollTo(100,200) // 화면에서 100(왼쪽부터), 200(윗쪽부터) 위치로 스크롤
window.scrollBy(10,20) // 화면에서 10(왼쪽부터), 20(윗쪽부터) 만큼 스크롤
```

스크롤 발생시 이벤트

```
$(window).on('scroll', function() {
  ...
});
```

---

## Lesson 05 : 마우스의 위치 및 크기 관련 기능

### 화면에서 위치 구하기

```
$('img').click(function(e){
console.log(e.clientX) // window 기준 마우스 X좌표
console.log(e.clientY) // window 기준 마우스 Y좌표
console.log(e.pageX) // document 기준 마우스 X좌표
console.log(e.pageY) // document 기준 마우스 Y좌표
});
```

### 클릭한 대상을 기준으로 하는 위치 구하기

```
$('img').click(function(e){
console.log(e.pageX - $(this).offset().left) // document 기준 마우스 X좌표
console.log(e.pageY - $(this).offset().top) // document 기준 마우스 Y좌표
});
```