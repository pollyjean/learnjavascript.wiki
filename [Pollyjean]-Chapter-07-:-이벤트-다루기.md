# Chapter 07 : 이벤트 다루기

## Lesson 01 : 이벤트 소개

### 이벤트란?

어떤 상황(로딩, 클릭, 마우스 움직임, 창 크기 변경 등)이 있을때,<br>
이를 감지하고 특정한 행동(이벤트 리스너 : 이벤트 함수)을 하는 것

액션과 function을 묶는(bind) 것, 어떤 상황일 때 어떤 행동을 해라.

### 이벤트 종류
* 마우스 이벤트 : 마우스 클릭(누르고, 때기), 위치, 키보드와 조합된 상태에서 동작
* 키보드 이벤트 : 키보드를 눌렀을 때(누르고, 때기)
* 태그요소 고유 이벤트 : `img`에서 이미지 load, `input`에서 입력 변화(change) 감지
* 사용자 정의 이벤트 : 주로 개발환경에서 특정 작업이 끝날때 사용자에게 알려주는 용도로 사용

### 이벤트 단계
1. 캡처
2. 타깃
3. 버블링

상위 노드와 하위 노드가 각각 이벤트가 걸려있을 때 순서에 상관이 있다.<br>
jQuery는 타깃과 버블 단계를 지원함.

#### 1. 캡처 단계
브라우저가 Document부터 하위 노드(DOM 객체를 따라 흐름) 까지 이벤트가 있나 찾아 봄.<br>
jQuery는 이 단계를 지원하지 않는다. 거의 쓰지 않으니까.

```
$div.addEventListner("click", function(){...}, true); // 캡처 단계에서 이벤트 등록
```

이런 용도로 쓸 수 있다. 그러나 거의 쓰지 않는다.

```
$div.addEventListner("click", function(e){
  alert('이벤트는 여기서 멈춘다. 이것만 실행되고 자식 이벤트는 실행하지 않는다.');
  e.stopPropagation() // 이벤트의 탐색을 멈추는(stop) 메서드
}, true);
```

#### 2. 타깃 단계
이벤트가 발생한 노드에 머무는 단계

```
$('li').on('click', function(){...});
$div.addEventListner("click", function(){...}, false);
```

#### 3. 버블링 단계
캡처와 반대로 이벤트가 발생한 노드부터 Document 까지 이벤트가 있나 거슬러 올라감<br>
버블링은 이벤트 종류에 따라 있을 수도 있고 없을 수도 있다. 그런 이벤트가 있으면 버블링 도중에 이벤트 탐색을 멈춘다.

```
$('li').on('click', function(){...});
```

### Event 객체

```
$('.entry-title').on('click', function(e){console.log(e.eventPhase)}); // 현재 이벤트 단계 : 캡처는 1, 타깃은 2, 버블링은 3
$('.entry-title').on('click', function(e){console.log(e.type)}); // 이벤트 이름 : 'click'
$('.entry-title').on('click', function(e){console.log(e.target)}); // 실제 이벤트를 발생시킨 대상 : '.entry-title'
$('.entry-title').on('click', function(e){console.log(e.currentTarget)}); // 이벤트가 등록되어있는 대상
$('.entry-title').on('click', function(e){console.log(e.cancelable)}); // 이벤트 기본 동작 취소 가능 여부 : true
$('.entry-title').on('click', function(e){console.log(e.preventDefault() )}); // 이벤트 기본 동작 취소(예: a태그의 href 링크)
$('.entry-title').on('click', function(e){console.log(e.bubbles; )}); // 버블링(이벤트 탐색 거슬러 올라가기) 여부 : true
$('.entry-title').on('click', function(e){console.log(e.stopPropagation())}); // 이벤트 탐색 중지
```

target과 currentTarget은 같을 수도 있고 다를 수도 있다. (예: 부모에 이벤트가 걸려있는데 자식을 클릭하는 경우)<br>
e.currentTarget은 이벤트 내의 this와 같다.

---

## Lesson 02 : jQuery 이벤트

### 일반 이벤트 등록

jQuery 에서 여러게의 엘리먼트에 이벤트를 걸면 각각의 이벤트 리스너가 생성된다.

```
$('li').on('click', function(){...}); // .on()은  jQuery 1.7 이후 부터 가능, 요렇게 등록하면 모든 li에 각각 이벤트가 걸린다.
```

### 단축 이벤트 등록

많이 쓰는 이벤트를 간단하게

```
$('li').click(function(){...}); // $('li').on('click', function(){...}); 와 같다.
$('li').mouseenter(function(){...}); // $('li').on('mouseenter', function(){...}); 와 같다.
```

### 등록한 이벤트 제거

```
$('li').on('click', eventListner);

$('li').off('click', eventListner); // li에서 click 이벤트에 등록된 eventListner 라는 이벤트리스너만 제거
$('li').off('click'); // li에서 click 이벤트 제거
$('li').off(); // li에서 이벤트 제거
```

### 이벤트 딱 한 번만 실행

한 번 실행하고 이벤트 제거

```
$('li').one('click', function(){...});
```

### 기본행동 취소

보통은

1. 클릭하면
2. 이벤트리스너를 실행하고
3. 기본행동을 한다

그런데

```
$('a').on('click', function(e){e.preventDefault()}; // 이러면 a 링크를 클릭해도 아무런 반응이 없다.
```

이렇게 하면

1. 클릭하면
2. 이벤트리스너를 실행하고
3. 끝낸다

(정석은 아니지만) 대신에 이렇게 해도 된다.

```
$('a').on('click', function(e){return false}; 
<a href='#' onclick='return false;'>link</a> /* 인라인으로 이렇게 많이 쓴다 */
```

### 이벤트 탐색 멈추기

이벤트가 여러가지 겹쳐있을때 그 이벤트만 하고 멈출때 많이 쓴다.<br>
jQuery는 캡처단계를 안하니까 타깃, 버블링(위로 올라가는) 해당 이벤트할 때 멈추고 그 상위 노드의 이벤트를 안하는 효과

```
$('li').on('click', function(e){e.stopPropagation()};
```

### 버블링 활용한 이벤트 등록 : 하나의 이벤트리스너로 여러 이벤트 처리

`.on()`에서 타겟 노드를 정하는 변수를 이벤트리스너 앞에 추가하면 다음과 같은 효과를 얻을 수 있다.

jQuery에서 e.target을 이용해 해당 하위 특정 노드에서만 이벤트가 실행되도록 만들 수 있다.<br>
메뉴 같이 이벤트를 많이 쓰는 곳에서 이벤트 리스너를 하나만 등록할 수 있다.

```
$('ul').on('click', 'li', function(){...}); // li를 클릭했을 때 이벤트 실행이 되지만 실제 이벤트는 ul에만 걸려 있음
```

예제에서
1. li가 click 되면
2. 버블링해서 위로 타고 올라가
3. ul의 이벤트가 실행

### 버블링 활용한 이벤트 등록 : 생성되는 노드에도 자동으로 이벤트 동록 (라이브 이벤트)

보통은 이벤트를 한번 등록해버리면 끝이고 새로 노드가 생기면 일일이 등록을 해야 하지만 이 방법을 이용하면 이미 상위 노드에 이벤트가 있어서 자동으로 이벤트 등록이 된다.

보통은

```
$('li').on('click', function(){...}); // li에 직접 이벤트가 등록되어 있으므로
$('ul').append('<li>last menu</li>'); // 이 li에는 이벤트가 없다.
```

버블링을 활용한 라이브 이벤트 방식을 사용하면

```
$('ul').on('click', 'li', function(){...}); // li를 클릭했을 때 이벤트 실행이 되지만 실제 이벤트는 ul에만 걸려 있음
$('ul').append('<li>last menu</li>'); // 그래서 여기에도 자동으로 이벤트가 등록됨
```

### 이벤트 발생시키기

실제 동작을 안하고 동작한 것 처럼 이벤트를 실행<br>
내부를 잘 모르는 jQuery 라이브러리를 쓸 때 click 이벤트 등을 발생시킬때 활용할 수 있다.

```
$('li:first').trigger('click'); // 첫번째 li를 클릭한 것처럼
```

### 사용자 정의 이벤트

라이브러리 만들때 많이 쓴다. (예: 슬라이드의 next, prev 이벤트)


```
var event = jQuery.Event("CustomEvent");
event.prev = function(){...};
event.next = function(){...};

$('li').on('CustomEvent', function(e) {
  e.prev;
});

$('div').on('click', function(e) {
  $('li').trigger('CustomEvent); // div를 click하면 li에 등록된 CustomEvent를 실행
});
```

### mouseover vs. mouseenter

mouseover/mouseout 은 내부에 노드가 있으면 그 노드에 갈때마다 이벤트가 발생하고<br>
mouseenter/mouseleave는 내부에 노드가 있어도 해당 노드에 들어올때만 이벤트를 발생한다.

그래서 보통은 mouseenter/mouseleave를 사용한다. [API 문서 참조](http://api.jquery.com/mouseenter/)

---

## 예제

[예제 소스](https://github.com/pollyjean/learnjavascript/blob/master/c7l3works.html)<br>
[예제 파일 받기](https://github.com/pollyjean/learnjavascript/raw/master/c7l3works.zip)