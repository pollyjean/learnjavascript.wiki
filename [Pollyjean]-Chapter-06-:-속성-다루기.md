# Chapter 06 : 속성 다루기

## Lesson 01 : 속성 소개

* 일반 속성 : `<a>`, `<link>`의 href, `<img>` 의 src 등 태그의 성격과 정보를 담는 기본 속성. 어떤 속성은 특정 태그에서만 사용할 수 있다. 
* 사용자 정의 속성 : 모든 태그에서 사용할 수 있는 사용자가 정의해서 쓸 수 있는 속성. 접두어로 `data-`를 붙이고 사용하고 싶은 속성 이름을 써주면 된다. 보이지 않는 데이터를 간단하게 다룰 때 아주 쓸만하다.

```
<li data-product='ABC-001'>Shoes</li>
<p data-format='description'>Text Description</p>
```

---

## Lesson 02 : jQuery에서 속성 다루기

### 속성값 구하기

속성값을 문자열로 가져온다.

```
$('a').attr('href');
$('div').data('product'); // div 태그에서 data-product 속성 값을 가져온다.
```

### 속성값 설정하기

```
$('img').attr('src', 'img02.jpg');
$('ul li').data('sw', 'on'); // <li data-sw='on'>
```
