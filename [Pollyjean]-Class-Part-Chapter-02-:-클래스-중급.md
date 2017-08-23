# Class Part Chapter 02 : 클래스 중급

## Lesson 01 : this의 정체

### this란?

메서드를 호출한 객체가 저장되어있는 속성

```
function MyClass() {
  this.prop1 = "value1"; // this는 MyClass의 this
}

MyClass.prototype.method1 = function() {
  console.log(this.prop1); // this는 MyClass의 this
}

var my1 = new MyClass();
my1.method1();
```

#### this가 만들어지는 경우

각 경우에서 this가 *어떤 값*인지 알고 있어야 한다. 

* 일반 함수에서 this
* 중첩 함수에서 this
* 이벤트에서 this
* 메서드에서 this
* 메서드 내부의 중첩 함수에서 this


### 일반 함수에서 this

전역 객체인 window 가 저장

```
var data = 10; // 전역 변수가 선언 window.data 되고 초기값 10이 저장됨

function outer() {
  this.data = 20; // this 는 window를 가르킴, window.data에 20이 저장됨
  data = 30; // 함수 내부에 선언된 적이 없으므로 window.data에 30이 저장됨
  
  console.log('data = ' + data); // 내부에 없으므로 window.data
  console.log('this.data = ' + this.data); // this.data == window.data
  console.log('window.data = ' + window.data); // window.data
}

outer();
```

### 중첩 함수에서 this

역시 전역 객체인 window가 저장

```
var data = 10; // 전역 변수가 선언 window.data 되고 초기값 10이 저장됨

function outer() {
  function inner() {
    this.data = 20; // this 는 window를 가르킴, window.data에 20이 저장됨
    data = 30; // 함수 내부에 선언된 적이 없으므로 window.data에 30이 저장됨
  
    console.log('data = ' + data); // 내부에 없으므로 window.data
    console.log('this.data = ' + this.data); // this.data == window.data
    console.log('window.data = ' + window.data); // window.data
  }
  inner();
}

outer();
```

### 이벤트 리스너의 this

이벤트 리스너(함수)에서 this 는 객체 자신이 저장

```
var data = 10;  // 전역 변수가 선언 window.data 되고 초기값 10이 저장됨
$(document).ready(function(){
  $('#btn').click(function(){
    this.data = 20; // 이벤트를 발생시킨 객체가 this, 클릭 객체의 프로퍼티 data에 20이 저장
    data = 30; // 전역변수에 window.data 30이 저장됨

    console.log('data = ' + data); // window.data = 30
    console.log('this.data = ' + this.data); // 클릭 객체의 프로퍼티 data 값이므로 20
    console.log('window.data = ' + window.data); // window.data = 30
  });
});
```

### 메서드에서 this

클래스 메서드의 this는 객체 자신이 저장

```
var data = 10;  // 전역 변수가 선언 window.data 되고 초기값 10이 저장됨
function MyClass(){
  this.data = 0; // 객체의 프로퍼티로 this는 자기 자신이 됨
}

MyClass.prototype.method1 = function() {
 this.data = 20; // 객체 프로퍼티 값이 20이 됨
 data = 30 // 내부에는 없으므로 외부의 전역 변수 window.data 에 30 저장

 console.log('data = ' + data); // 내부에 없으므로 window.data
 console.log('this.data = ' + this.data); // 객체의 this 프로퍼티 data 값 20
 console.log('window.data = ' + window.data); // window.data
}

var my1 = new MyClass;
my1.method1();
```

### 메서드 내부의 중첩 함수에서의 this

메서드 내부의 중첩함수에서는 window 객체가 저장

```
var data = 10;  // 전역 변수가 선언 window.data 되고 초기값 10이 저장됨
function MyClass(){
  this.data = 0; // 객체의 프로퍼티로 this는 자기 자신이 됨
}

MyClass.prototype.method1 = function() {
 function inner() {
   this.data = 20; // 클래스 내부의 함수는 window.data 에 20 저장
   data = 30 // 내부에는 없으므로 외부의 전역 변수 window.data 에 30 저장

   console.log('data = ' + data); // 내부에 없으므로 window.data
   console.log('this.data = ' + this.data); // this가 window를 저장하므로 window.data
   console.log('window.data = ' + window.data); // window.data
 }
 inner();
}

var my1 = new MyClass;
my1.method1();
```

### this 정리 

* 일반 함수에서 this : window 객체
* 중첩 함수에서 this : window 객체
* 이벤트에서 this : 이벤트 발생 객체
* 메서드에서 this : 메서드를 호출한 객체
* 메서드 내부의 중첩 함수에서 this : window 객체

---

## Lesson 02 : 일반적인 함수호출() vs. new 함수호출()

### 일반적인 함수호출()

함수랑 클래스가 모양은 같으므로 그냥 함수처럼 부르면 함수처럼 작동한다.

```
var userName = "세탁기";

function User(name) {
  this.userName = name;
}

User("냉장고"); // 함수랑 별다를바 없으니 this는 window 객체가 저장 됨, 즉 window 객체가 바뀐다.
console.log("userName = " + userName); // userName은 "냉장고" 가 됨
```

### new 함수호출()

new로 새로운 인스턴스를 만들어내면 인스턴스 객체로 작동한다

```
var userName = "세탁기";

function User(name) {
  this.userName = name; 
}

var user = new User("냉장고"); // new 로 인스턴스를 생성했으므로 클래스 객체, this는 인스턴스 내부 프로퍼티가 됨
console.log("userName = " + userName); // userName은 바뀌지 않고 "세탁기" 가 됨
```

---

## Lesson 03 : 함수 단위 코딩 vs. 클래스 단위 코딩

### 함수 단위 코딩

#### [예제 : 함수단위 코딩 방식으로 만들어진 탭메뉴](https://jsfiddle.net/z55784pm/)

* this도 new도 사용하지 않고 일반적인 함수로 만들어짐
* 단점 1: 함수를 호출할때마다 내부에 선언된 함수들은 중복해서 만들어진다. (메모리 낭비)
* 단점 2: 이 방식은 외부에서 내부 속성, 함수에 접근할 수 없다.

#### [예제 : 내부에 접근할 수 있도록 개선](https://jsfiddle.net/z55784pm/2/)

### 클래스 단위 코딩 (프로토타입 방식)

#### [예제 : 클래스 단위 코딩으로 만들어진 탭메뉴](https://jsfiddle.net/z55784pm/3/)

* 공통으로 사용하는 메서드(함수)는 한번만 선언해서 공유해서 사용하므로 메모리 낭비를 막을 수 있다.
* 내부 프로퍼티(속성), 메서드(함수)에 쉽게 접근할 수 있다.

---

## Lesson 04 : 인스턴스 프로퍼티와 메서드 vs. 클래스 프로퍼티와 메서드

### 인스턴스 프로퍼티와 메서드

인스턴스로 생성(new로 생성) 해서 만든 프로퍼티와 메서드, 일반적으로 사용, 객체의 상태정보 등을 담을 때 사용

```
var instance1 = new Classname("Value1");
instance1.method1("Value2");
```

### 클래스 프로퍼티와 메서드

클래스에서 바로 사용하는 프로퍼티와 메서드

```
// 만드는 방법
function Classname() { //...
}
Classname.version = "1.0";
Classname.getInfo = function(){
  var info = {
    name : "냉장고",
    year : 2016
  }
  return info;
}

// 사용
Classname.version;
Classname.getInfo();
Classname.getInfo().name;
```

#### 용도

도구로 사용하는 유틸리티 기능, 내부 데이터에 영향을 주지 않는 독립적인 기능을 담을 때<br>
[jQuery 유틸리티](http://api.jquery.com/category/utilities/)가 대표적

예) [jQuery.each](http://api.jquery.com/jQuery.each/)

```
// 자바스크립트 코어 라이브러리의 Math
Math.floor(Math.random()*10); // 1~10 랜덤
Math.max(10,20); // 두 숫자 중 큰 값

// jQuery 라이브러리 유틸리티
var data = "   1234 "
var result = jQuery.trim(data);
console.log(result);
```

---

## Lesson 05 : 패키지

### 패키지 Package 란?

연관있는 클래스를 묶을때 사용

* 함수 : 특정 알고리즘, 구문
* 클래스 : 연관있는 변수와 함수 묶음
* 패키지 : 연관있는 클래스 묶음
* 여러개의 패키지를 묶어 하나의 라이브러리로 사용할 수 있다.

### 자바스크립트에는 package라는 문법이 없다.

class라는 문법이 없는 것 처럼.

### 자바스크립트에서 패키지

패키지스럽게 흉내 낼 수 있다.

#### 문법

```
var packageName = {};
```

```
var packageName = new Object();

packageName.className = function(){
};
```

#### 예제

```
// utils 그룹
var com = {}
com.utils = {}
com.utils.String = function()
com.utils.Format = function()
...

// 인스턴스 생성
var myStr = new com.utils.String();

// ui 그룹
var com = {}
com.ui = {}
com.ui.Tab = function()
com.ui.Slider = function()
...

// 인스턴스 생성
var mySlider = new com.ui.Slider();

```