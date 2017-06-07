# Chapter 04 : 노드 다루기

## Lesson 01 : 노드 생성 및 추가

### 노드 생성

무적의 $(), 생긴대로 만들어 준다. jQuery객체 구조로 만든다.

```
var $pindiv = $('<div><p>Paragraph</p></div>') // 태그대로 노드를 구조 생성
var $newtable = $('<table class="new">'); // 테이블 태그로 new 클래스를 가진 table 노드 생성
```

### 자식의 맨 앞에 추가, 앞에 추가

`prepend()`, `prependTo()` 는 순서의 차이일 뿐이다.

```
$('ul').prepend('<li>Added Item</li>');
$('<li class="first">First</li>').prependTo('ul:first');

var $list = $('<li>First Item</li>');
$('ul').prepend($list); // 객체로 추가할 수도 있다.
```

같은 자매/형제 앞에 추가하는 `insertBefore()`, `before()` 로 추가할 수도 있다.

```
var $list = $('<li>First Item</li>');
$list.insertBefore('ul:first li:first');

var $list = $('<li>First Item</li>');
$('ul:first li:first').before($list);
```

### 자식의 맨 뒤에 추가, 뒤에 추가

`append()`, `appendTo()` 는 순서의 차이일 뿐이다.

```
$('ul').append('<li>Added Item</li>');
$('<li class="last">Last</li>').appendTo('ul:first');

var $list = $('<li>Last Item</li>');
$('ul').append($list); // 객체로 추가할 수도 있다.
```

같은 자매/형제 뒤에 추가하는 `insertAfter()`, `after()` 로 추가할 수도 있다.

```
var $list = $('<li>First Item</li>');
$list.insertAfter('ul:first li:last');

var $list = $('<li>First Item</li>');
$('ul:first li:last').after($list);
```

---

## Lesson 02 : 노드 이동

`append()`, `appendTo()`, `prepend()`, `prependTo()`, `insertBefore()`, `before()`, `insertAfter()`, `after()` 에서 옮길 대상이 존재하고 목적지가 기존 노드면 이동합니다.

```
// .menu5 를 ul의 자식의 맨 앞으로 이동
$('.menu5').prepend('ul');
$('ul').prependTo('.menu5');

// .menu4 를 ul의 자식의 맨 뒤로 이동
$('.menu4').append('ul');
$('ul').appendTo('.menu5');

// .menu4를 .menu2의 앞으로 이동
$('.menu4').insertBefore('.menu2');
$('.menu2').before('.menu4');

// .menu3를 .menu6의 뒤로 이동
$('.menu3').insertAfter('.menu6');
$('.menu6').after('.menu3');
```

---

### Lesson 03 : 노드 삭제

#### 특정 노드 삭제

`$('ul li:even').remove()`

#### 자식 노드 전부 삭제

`$('ul').children().remove()`

---

### Lesson 04: 노드 읽고, 변경하기

#### 노드 읽기

```
$('div').html(); // 내부를 HTML코드까지 전부 읽기/가져오기
$('div').text(); // 내부의 Text만 읽기/가져오기
```

#### 노드 수정하기

```
$('div').html('<p>Edited</p>'); // 내부의 내용을 해당 HTML 태그 등으로 바꾼다. 내부 구조 무시.
$('div').text('Edited'); // 내부의 내용을 해당 Text로 바꾼다. 내부 구조 무시.

// html()로 자식노드 다 지워버리기, 루프를 돌지 않고 그냥 다 지워버림
$('div').html('');
```

---

#### 예제

jQuery API 문서 참조하는게 낫다.

* [DOM 내부 추가](https://api.jquery.com/category/manipulation/dom-insertion-inside/)
* [DOM 외부 추가](https://api.jquery.com/category/manipulation/dom-insertion-outside/)