# Chapter 03 : 노드 찾기

노드를 추가, 삭제, 이동할 때 가장 먼저 하는 일이 노드 찾기 이다.

## Lesson 01 : 일반 노드 찾기

CSS 선택자로 찾기 때문에 CSS 문법을 어느정도 알아야 한다
* ID 이름으로 노드 찾기(유일한 값 문서에 하나만 있어야) : 예) `$('#idname');`
* 태그 이름으로 노드 찾기 : 예) `$('div');`
* class 이름으로 노드 찾기 : 예) `$('.classname');`
* 속성으로 노드 찾기 : 예) `$('[type=checkbox]');`

---

## Lesson 02 : 찾은 노드 다루기

찾은 노드란? `$(검색어)`의 결과값

### 찾은 노드의 갯수 구하기

`$('div').length;`

리턴값 : 숫자

### 찾은 노드 중 n번째 노드 접근하기

`$('div').eq(2);`

**숫자 n은 0부터 시작 (0, 1, 2, 3...n)**<br>
리턴값 : jQuery객체

### 자바스크립트 DOM 객체 접근하기

`$('.classname').get(0);` (메소드로 접근) 또는<br>
`$('.classname')[0]` (배열로 접근)

jQuery가 아닌 DOM으로 변환<br>
결과값 : DOM객체

### 순차적으로 찾은 노드 접근하기

``
$('div').each(function(index){
  console.log(index);
  console.log($(this));
});
``

찾은 'div'의 갯수 만큼 실행을 반복(예: 10개면 10번 반복), index는 n번째의 순서값 전달, this는 n번째 DOM객체

### 찾은 노드 중에 특정 노드만 찾기 (찾아서 걸러내기)

`$('div').filter('.classname');`

결과값 : jQuery객체

### 찾은 노드의 자식,손자 중 특정 노드 찾기 (자식 노드 중에서 찾기)

`$('div').find('li');`

(결과값 : jQuery객체)

### 인덱스 값 구하기

`$('div').eq(0).index();` : 결과는 당연히 0<br>
`var $img=$('img');$img.click(function(){console.log($img.index(this))});` : 페이지 내 클릭한 이미지 순서값을 구함

각 아이템에서 클릭 순서 구할 때 많이 사용

(결과값 : 숫자)

--- 

## Lesson 03 : 자식 노드 찾기

* 자식노드 : 바로 하위 노드(들)
* 자손노드 : 모든 하위 노드(들)

엄밀히 말하면 jQuery는 대부분 태그(HTML엘리먼트)만 찾아줌

### 모든 자식 노드 찾기

`$('div').children()`<br>
`$('ul').eq(0).children().each(function(){console.log($(this).html())})` : 첫 번째 리스트의 li를 출력

모든 자식의 태그(HTML엘리먼트) 노드만 구한다 (전체 자식 노드는 `contents()`)

### 특정 자식 노드 찾기

`$('div').children('p')`

`find('p')`는 모든 자손 노드 중에서, `children('p')`는 자식 노드에서 찾음

### 첫 번째 자식 노드 찾기

```
$('div').children().first(); // 메서드 2번
$('div`).children().eq(0); // 메서드 2번
$('div').children(':first'); // 메서드 1번
$('div').children(':eq(0)'); // 메서드 1번
```

세 번째 네 번째 방법처럼 메서드를 적게 호출하는 것이 효율적이다.<br>
$()를 변수에 넣고(`var elem = $('div').children();`) 메서드를 적게 쓰는게 좋다.

### 마지막 자식 노드 찾기

```
var $div = $('div');
$div.children().last(); // 주로 사용
$div.children(':last'); // 주로 사용
$div.children().eq($div.children().length-1);
$div.children(':eq('+($대상.children().length-1)+')');
$div.children().eq(-1);
$div.children(':eq(-1)');
```

### n번째 자식 노드 찾기

```
var $div = $('div');
$div.children().eq(index);
$div.children(':eq('+index+')');
```

## Lesson 04 : 부모 노드 찾기

`parent()` : 부모<br>
`parents('div')` : 조상(부모들)

## Lesson 05 : 자매/형제 노드

### 이전/다음 자매/형제 노드 찾기

```
var $div = $('div');
$div.prev() // 바로 앞의 노드
$div.prev().prev() // 앞, 앞의 노드
$div.prevAll('.menu01') // 앞의 노드 중 menu01 클래스 노드

$div.next() // 바로 다음 노드
$div.next().next() // 다음, 다음 노드
$div.nextAll() // 다음 노드 전부
```