# Chapter 08 : 위치 크기 다루기

## Lesson 01 : 요소의 위치 및 크기 관련 기능

요소의 위치를 다루는 건 기본적으로 `CSS()`로 다루는데 각 스타일은 단위(px, %, em, rem 등)가 있어서 문자열로 처리한다.<br>
jQuery는 연산하기 쉽게 하기 위해 숫자값으로 구할 수 있는 메서드들을 제공한다

```
$('div').css('left') // 리턴값 : '30px' 이라는 문자열
$('div').position().left // 리턴값 : 30 이라는 숫자
```

---

## Lesson 02 : 요소의 위치 및 크기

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
