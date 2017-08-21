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
my1.method();
```

#### this가 만들어지는 경우

각 경우에서 this가 *어떤 값*인지 알고 있어야 한다. 

* 일반 함수에서 this
* 중첩 함수에서 this
* 이벤트에서 this
* 메서드에서 this
* 메서드 내부의 중첩 함수에서 this


### 일반 함수에서 this