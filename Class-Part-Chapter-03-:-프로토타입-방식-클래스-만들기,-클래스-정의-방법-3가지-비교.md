# Lesson 05 프로토타입 방식으로 클래스 만들기
## 01. 사용법

**[클래스 설계 단계]**<br>
&nbsp;&nbsp;1_문법<br>
&nbsp;&nbsp;2_생성자 정의 방법<br>
&nbsp;&nbsp;3_프로퍼티 정의 방법<br>
&nbsp;&nbsp;4_메서드 정의 방법<br>

**[객체 사용 단계]**<br>
&nbsp;&nbsp;5_인스턴스 생성 방법<br>
&nbsp;&nbsp;6_객체 외부에서 프로퍼티와 메서드 접근 방법<br>
&nbsp;&nbsp;7_객체 내부에서 프로퍼티와 메서드 접근 방법


### 1_문법
- 함수 방식처럼 this를 이용해서 정의하며 메서드는 prototype이라는 프로퍼티에 정의하는 구조
- 가장 많이 사용하는 클래스 정의 방식

<pre>
 <code>function 클래스이름() {
   this.프로퍼티1 = 초기값;
   this.프로퍼티2 = 초기값;
   ...
 }

 클래스이름.prototype.메서드=function(){
   ....
 }</code>
</pre>
[예제01 프로토타입 방식을 활용한 간단한 클래스 만들기](https://jsfiddle.net/m5t7v9ov/)

### 2_생성자 정의 방법
- 프로토타입 방식에서 생성자는 함수 방식과 마찬가지로 클래스이름 자체가 생성자이며 인스턴스를 생성할때 자동으로 호출됨
- 생성자는 주로 프로퍼티 생성 및 객체 정보나 상태를 초기화하는 메서드를 호출하는 역할
<pre>
 <code>function 클래스이름() {
  초기화 작업
 }</code>
</pre>

### 3_프로퍼티 정의 방법
- 프로토타입 방식에서 프로퍼티는 함수 방식과 동일하게 this에 만들어 줌
<pre>
 <code>function 클래스이름() {
  this.프로퍼티1 = 초기값;
  this.프로퍼티2 = 초기값;
 }</code>
</pre>

### 4_메서드 정의 방법
- 프로토타입 방식에서 메서드는 prototype이라는 곳에 만들어 줌
- 함수방식과 비교했을때 함수방식은 생성자 내부에서 this 속성에 메서드를 생성하며 프로토타입 방식은 생성자 밖에서 prototype 속성에 메서드를 생성함
<pre>
 <code>function 클래스이름() {
  this.프로퍼티1 = 초기값;
  this.프로퍼티2 = 초기값;
 }

 클래스이름.prototype.메서드1=function(){};
 클래스이름.prototype.메서드2=function(){};</code>
</pre>

### 5_인스턴스 생성 방법
- 함수 방식과 마찬가지로 클래스 이름 함수를 호출할때 앞에 new 키워드를 추가해 호출함
<pre>
 <code>function 클래스이름() {
  this.프로퍼티 = 초기값;
 }

 클래스이름.prototype.메서드=function(){};

 var 인스턴스 = new 클래스 이름();</code>
</pre>

### 6_객체 외부에서 프로퍼티와 메서드 접근 방법
- 인스턴스 생성 후 접근 연산자를 이용함
<pre>
 <code>function 클래스이름() {
  this.프로퍼티1 = 초기값;
  this.프로퍼티2 = 초기값;
 }

 클래스이름.prototype.메서드1=function(){};
 클래스이름.prototype.메서드2=function(){};

 var 인스턴스 = new 클래스 이름();
 인스턴스.프로퍼티1;
 인스턴스.메서드1()</code>
</pre>

### 7_객체 내부에서 프로퍼티와 메서드 접근 방법
- 현재 객체 자신을 나타내는 this라는 키워드와 접근 연산자 점(.)을 사용함
<pre>
 <code>function 클래스이름() {
  this.프로퍼티1 = 초기값;
  this.프로퍼티2 = 초기값;
 }

 클래스이름.prototype.메서드1=function(){
  alert(this.프로퍼티1);
  this.메서드2();
 };

 클래스이름.prototype.메서드2=function(){};
 var 인스턴스 = new 클래스 이름();</code>
</pre>

[예제02 함수 단위 코딩을 프로토타입 클래스로 변경하기](https://jsfiddle.net/z8crm4tn/1/)<br>
[예제03 프로토타입 클래스로 두 개의 탭메뉴 만들기](https://jsfiddle.net/b601f0kj/)

## 03. 특징
### 1_코드 재사용 가능
하나의 탭메뉴 클래스로 여러개의 탭메뉴를 만들 수 있다.
### 2_메서드 공유 기능
모든 인스턴스가 prototype에 만든 메서드를 공유해서 사용한다.
### 3_상속 기능
자바스크립트에서는 prototype을 이용해 상속을 구현한다.
