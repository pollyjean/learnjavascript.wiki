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