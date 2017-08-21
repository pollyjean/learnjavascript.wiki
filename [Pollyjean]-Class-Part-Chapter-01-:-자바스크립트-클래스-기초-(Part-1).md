# Class Part Chapter 01 : 자바스크립트 클래스 기초

## Lesson 01 : 클래스 소개

### 클래스를 이해하기 위해 알아야 하는 내용

* 함수 Function
* 지역변수 Local Variable, 전역변수 Global Variable
* 매개변수가 있는 함수 `function(a,b)` [(참고 : 기본 매개변수)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/Default_parameters)
* 리턴값(`return`)이 있는 함수  [(참고 : 함수의 예약어 return 이란?)](http://webisfree.com/blog/?titlequery=javascript-%ED%95%A8%EC%88%98%EC%9D%98-%EC%98%88%EC%95%BD%EC%96%B4-return%EC%9D%B4%EB%9E%80--)
* 콜백 함수 Callback Function [(참고 : 자바스크립트의 콜백함수 이해하기!)](http://yubylab.tistory.com/entry/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%9D%98-%EC%BD%9C%EB%B0%B1%ED%95%A8%EC%88%98-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
* 클로저 Closure [(참고 : JavaScript 클로저)](https://hyunseob.github.io/2016/08/30/javascript-closure/)

### 클래스란?

#### 객체란?

기능만을 나타내는 함수와 달리, 기능과 형태 속성 등을 가진 물체, 개념을 정의한 것

```
예제)
얼음 트레이 객체 - 액체 등을 담는 기능, 쏟아내는 기능을 한다. 
정수기 객체 - 물을 받아서 불순물을 걸러내서 공급하는 기능을 한다.
냉장고 객체 - 일정 크기 이하의 물건을 넣을 수 있다. 차갑게 하거나 얼릴 수 있다.

정수기 객체에서 물을 얼음 트레이 객체에 담는다.
냉장고 객체에 넣으면 얼음 트레이 객체에 있는 물이 언다.
```

#### 함수 vs. 클래스

* 함수 : 특정 기능(Function)을 하는 변수와 구문 덩어리 (기능 단위 그룹화, 코드 재사용)
* 클래스 : 연관있는 변수와 함수를 그룹화 한 것 (객체 단위 그룹화, 코드 재사용)

#### 자바스크립트에서 클래스

자바스크립트에는 기본적으로 제공하는 클래스란 개념이 없지만 스크립트를 클래스처럼 사용하는 방법들이 있다.

##### 리터럴 방식

```
var instance = {
  prop1 : value1,
  prop2 : value2,

  method1 : function() { ... },
  method2 : function() { ... }
}
```

##### 함수 방식

```
function classnames() {
  this.prop1 = value1,
  this.prop2 = value2,

  this.method1 = function() { ... },
  this.method2 = function() { ... }
}
```

##### 프로토타입 방식

```
function classnames() {
  this.prop1 = value1;
  this.prop2 = value2;
}

classnames.prototype.method1 = function() { ... }
classnames.prototype.method2 = function() { ... }
```

---

## Lesson 02 : 클래스 관련 기본 개념과 용어 정리

### 인스턴스 instance란?

new 명령어로 생성<br>
붕어빵틀(클래스)과 붕어빵(인스턴스)의 비유, 붕어빵틀은 하나지만 붕어빵은 한개에서 여러개 일 수 있다.

```
// 인스턴스 생성
var instance1 = new classnames();
var instance2 = new classnames();
```

### 객체 Object란?

클래스에서 만들어내는 것 - 인스턴스<br>
객체는 클래스에서 만들어낸 인스턴스를 부르는 말

### 프로퍼티 Properties란?

클래스 내부에 만드는 변수, 결과 값들

### 메서드(멤버함수) Method란?

클래스 내부에 만드는 함수

---

## Lesson 03 : 객체 리터럴 방식으로 클래스 만들기

### [(리터럴 ?)](http://egloos.zum.com/namelessja/v/2692466)

값이 변하는 '변수'가 아닌 값이 고정된 '상수'도 아닌 프로그래밍 언어상에서 값 그 자체, 초깃값 
자바스크립트에서는 중괄호(`{ name : 'abc' }`)를 사용해서 표현한다. (JSON 형식에 영감을 줌)

### 객체 리터럴 방식 사용법

변수(`var`)에 중괄호{} 를 써서 만들어낸다.

```
// 클래스 정의 및 인스턴스 생성
var user = {
  name : '냉장고', // 프로퍼티 정의 방법, 세미콜론(;)이 아닌 콤마(,)로 구분하는 것 유의
  year : 2016,
  showInfo : function() {
    console.log("name = " + this.name + ", year = " + this.year);
  } // 메서드 정의 방법, 프로퍼티 정의 방법과 동일, 맨 끝에는 콤마(,) 가 없다.
}

// 접근하기
user.showInfo(); 
```

리터럴 방식은 인스턴스(객체)가 만들어지면서 자동으로 호출되는 함수 **생성자**가 존재하지 않는다.

리터럴 방식은 클래스를 정의하면서 동시에 인스턴스가 만들어진다. (1클래스 1인스턴스 방식)

내부 접근은 점(.)으로 한다. 이것은 함수 방식이나 프로토타입 방식도 동일하다.

```
// 객체에 접근하기 결과(콘솔 출력)
user.name // 냉장고
user.year // 2016
user.showInfo() // name = 냉장고, year = 2016
```

jQuery에서 기능을 사용할 때도 접근연산자 점(.)을 쓴다.

```
// $()인 함수에 매개변수 'div'를 넣어서 인스턴스(객체)를 만들어 호출, css 메서드에 접근해서 기능을 호출
$('div').css('font-size', '20px'); 
```

객체 내부에서 자신의 프로퍼티와 메서드에 접근할때는 this 와 점(.)을 사용한다.

```
var instance = {
  prop1 : value1,
  prop2 : value2,

  method1 : function(){
    console.log(this.prop1);
    this.method2();
  },
  method2 : function(){
    console.log('hello');
  }
}
```

### 예제

[객체 리터럴 방식 탭메뉴](https://jsfiddle.net/2mo42g8p/6/)<br>
[탭메뉴 두개로](https://jsfiddle.net/2mo42g8p/7/)

### 객체 리터럴 방식의 특징

정의와 동시에 인스턴스(객체)가 자동으로 만들어지기 때문에 인스턴스를 따로 안만들어도 되지만 대신 인스턴스를 하나밖에 만들지 못한다.

데이터 재사용 보다는 여러개의 데이터를 묶어서 보관하거나 함수에 매개변수로 전달할때 주로 사용한다.

```
// 함수로 값 전달하는 함수
function showInfo(name, year, local, price) {
  console.log('이름 = '+name+', 연도 = '+year+', 지역 = '+local+', 가격 = '+price);
}

showInfo('냉장고', 2016, '서울', 1000000);
```

```
// 객체 리터럴 - 변수의 위치에 상관없이 값을 설정 할 수 있다
var userInfo = {
  name : '냉장고',
  year : 2016,
  local : '서울',
  price : 1000000
}

// 함수 호출 - 다른 객체 리터럴을 만들어 이렇게 호출하면 된다.
showInfo(userInfo)

// 함수에서 데이터 사용
function showInfo(userInfo) {
  console.log('이름 = '+userInfo.name+', 연도 = '+userInfo.year+', 지역 = '+userInfo.local+', 가격 = '+userInfo.price);
}
```

### jQuery 객체 리터럴

```
// 콘솔에서 jQuery 불러오기
var jq = document.createElement('script');
jq.src = "//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js";
document.getElementsByTagName('head')[0].appendChild(jq);
// ... give time for script to load, then type.
jQuery.noConflict();

// 구글 로고 옮기기
var $logo = jQuery('.logocont');
$logo.css('position', 'relation'); // jQuery를 세번이나 실행해야 한다.
$logo.css('left', 50);
$logo.css('top', 40);
```

```
// 구글 로고 옮기기 객체 리터럴 버전
var $logo = jQuery('.logocont');
$logo.css({
  "position": "relative",
  "left": 50,
  "top": 40
}); // jQuery 한번만 실행하면 된다.
```

---

## Lesson 04 : 함수 방식으로 클래스 만들기

### 사용법

프로퍼티와 메서드는 자기자신을 나타내는 this(`this.`)에 정의 해야 한다.<br>
보통의 함수와 클래스가 있는 함수는 둘다 function을 써서 구분이 힘들다.<br>
그래서 일반적으로 함수는 첫글자를 소문자, 클래스는 첫글자를 대문자로 구분해서 사용한다.

**생성자**는 인스턴스를 불러오면서 자동으로 호출하는 함수를 말한다. 아래 예제에서는 new로 생성할때 `User()`를 불러온다.

```
// 클래스 정의
function User() {
  this.name = "냉장고"; // this로 프로퍼티 생성
  this.year = "2016";

  this.showInfo = function(){ // this로 메서드 생성
    console.log("name = " + this.name + ", year = " + this.year); // 내부에서 프로퍼티 메소드 접근시 this 사용
  } 
}

// 인스턴스 생성
var user = new User();

// 메서드 접근(호출);
user.showInfo();

// 프로퍼티 접근
user.year;

```

### 예제

[클래스 함수 방식 탭메뉴](https://jsfiddle.net/66x5qgk7/5/)<br>
[탭메뉴 두개로](https://jsfiddle.net/66x5qgk7/6/)<br>
[클래스 매개변수를 써서 좀 더 간단하게](https://jsfiddle.net/66x5qgk7/9/)

### 특징

#### 장점 : 코드 재사용 가능

생성자와 매개변수만 바꾸면 여러개의 독립된 인스턴스를 생성할 수 있다.

```
var tabMenu1 = new TabMenu("#tabMenu1");
var tabMenu2 = new TabMenu("#tabMenu2");
```

#### 단점 : 인스턴스를 만들때마다 메서드가 중복되서 생성됨

인스턴스를 생성할때마다 메서드도 독립적으로 생성되어 각각 메모리를 차지함<br>
그래서 실무에서 많이 사용하지 않음

```
var tabMenu1 = new TabMenu("#tabMenu1");
var tabMenu2 = new TabMenu("#tabMenu2");
...

//같은 내용의 메서드가 메모리에 중복되서 생성 됨
tabMenu1.init(); 
tabMenu1.initEvent(); 
tabMenu1.setSelectItem();
...

tabMenu2.init();
tabMenu1.initEvent(); 
tabMenu1.setSelectItem();
...
```

---

## Lesson 05 : 프로토타입 방식으로 클래스 만들기

프로토타입은 프로퍼티는 this를 통해서, 메서드는 prototype이라는 프로퍼티에 정의하는 구조로 되어있다.<br>
함수방식과 마찬가지로 클래스 이름이 생성자이고 내부에서 자신의 프로퍼티, 메소드에 접근하는 방법이 this 인 것도 동일하다.<br>
생성자로 인스턴스를 만들기전에 메서드를 prototype에 공유해서 미리 만들어 놓는다.<br>
jQuery도 프로토타입 방식으로 만들어짐.

```
function User(){
  //프로퍼티 정의
  this.name = "냉장고";
  this.year = 2016;
}

// 메서드 정의 - 생성자 밖에서 prototype이라는 프로퍼티에 만든다.
User.prototype.showInfo = function(){
  console.log('name = '+this.name+', year = '+this.year);
}

// 인스턴스 생성
var user1 = new User();

// 메서드 호출
user.showInfo();
```

### 예제

[프로토타입 방식 탭메뉴](https://jsfiddle.net/2asjw3mk/3/)<br>
[탭매뉴 두개로](https://jsfiddle.net/2asjw3mk/4/)<br>
[초기화를 생성자 내부 호출](https://jsfiddle.net/2asjw3mk/6/)

### 특징

#### 코드 재사용 가능

함수 기반 클래스와 동일하게 여러개의 인스턴스를 생성하여 코드를 재사용 할 수 있다

```
var tabMenu1 = new TabMenu('#tabMenu1');
var tabMenu2 = new TabMenu('#tabMenu2');
```

#### 메서드 공유 가능

함수 기반 클래스와 달리 프로토타입 방식은 메서드를 prototype에서 미리 선언하여 공유한다.<br>
인스턴스를 많이 선언해도 하나의 메서드를 공유해서 쓰기 때문에 메모리를 절약할 수 있다.<br>
그래서 jQuery 등 스크립트 라이브러리에서 많이 사용한다.

```
var tabMenu1 = new TabMenu("#tabMenu1");
var tabMenu2 = new TabMenu("#tabMenu2");

// 메서드를 공유함
TabMenu.prototype.init() = function(){...}; 
TabMenu.prototype.initEvent() = function(){...}; 
TabMenu.prototype.setSelectItem() = function(){...};

```

#### 상속 구현 가능

---

## 미션

### 미션 01 : 구구단

[1단계](https://jsfiddle.net/yaz9x4yw/)<br>
[2단계](https://jsfiddle.net/yaz9x4yw/1/)

### 미션 02 : 계산기
[계산기](https://jsfiddle.net/xxkesdb5/)

### 미션 03 : 갤러리 만들기
[갤러리 1단계](https://jsfiddle.net/dpg0yu37/)<br>
[갤러리 2단계](https://jsfiddle.net/dpg0yu37/1/)

### 미션 04 : 탭매뉴 기능 추가하기
[원본 소스](https://jsfiddle.net/52534bmj/)<br>
[탭메뉴 기능 추가](https://jsfiddle.net/52534bmj/1)<br>
[기능 추가 2](https://jsfiddle.net/52534bmj/3/)