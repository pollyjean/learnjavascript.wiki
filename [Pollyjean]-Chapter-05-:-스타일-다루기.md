# Chapter 05 : 스타일 다루기

## Lesson 01 : 스타일 소개

### 스타일의 종류 (CSS)
* 외부 스타일 : 헤더에 링크(`<link />`)로 들어가서 외부파일로 연결하는
* 내부 스타일 : 헤더에 스타일(`<style> ... </style>`)로 들어가 있는
* 인라인 스타일 : 본문 태그에 직접(`<div style="color:red">text</div>`) 들어가 있는

### 스타일을 다루는 방법
* 정적인 방법 : 작성한 스타일을 직접 변경, 변경후 재실행 해야 함.
* 동적인 방법 : 문서를 실행한 상태에서 자바스크립트로 스타일을 다룸, 재실행할 필요 없음.

### jQuery 스타일 다루는 방법의 특징 (자바스크립트와 비교하여)
* 스타일의 종류(인라인, 인라인이 아님)를 신경쓰지 않고 `css()` 하나로 수정 할 수 있다.
* 속성 이름 `font-size`, `fontSize` 다 된다.
* 여러 스타일을 한번에 손쉽게 바꿀 수 있다.
* 값을 'px' 같은 단위를 생략하고 숫자값으로 받아도 알아서 적용된다.

---

## Lesson 02 : jQuery에서 스타일 다루기

### 스타일 값 구하기

결과값은 문자열로 나온다.

```
$('div').css('font-size'); // 폰트 크기 스타일

var divStyle = $('div').css(['width', 'height']); // 폭과 높이 구하기, 배열로 가져올 수 있다. jQuery 1.9 부터
divStyle.width;
divStyle.height;
```

### 스타일 값 설정하기

```
$('div').css('fontSize', 20);
$('ul li').css({
  'font-size' : '1.5em',
  'font-weight' : 'bold'
}); // 한번에 여러 가지 스타일 수정 가능
```

### 클래스 추가

여러개의 스타일을 일일히 바꿔주는 거 보다 (스타일 등을 미리 지정한)클래스를 추가`addClass`하거나 빼주는`removeClass` 게 편할 수도 있다.

```
$('div').addClass('added');
$('ul li').addClass('list border last'); // 여러개 class 추가도 가능
```

### 클래스 삭제

```
$('div').removeClass('added');
$('ul li').removeClass('border last'); // 여러개 class 삭제도 가능
$('ul li').removeClass(); // class 다 삭제하기
```