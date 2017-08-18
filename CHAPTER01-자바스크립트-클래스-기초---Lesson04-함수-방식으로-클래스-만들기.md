# Lesson04 함수 방식으로 클래스 만들기
## 01_사용법
### 1_문법
<pre>
<code>
function 클래스이름(){
    this.프로퍼티1=초깃값;
    this.프로퍼티2-초기값;
    . . .
    this.메서드=function(){
    }
}
</code>
</pre>

<p>하나의 함수 내부에 프로퍼티와 메서드를 정의하는 구조. 프로퍼티와 메서드는 반드시 자기 자신을 나타내는 this에 정의해야함.</p>

<pre>
<code>
// 클래스 정의
function User(){    // 일반적으로 함수명은 소문자로 시작하지만 클래스 명은 대문자로 시작 - 암묵적 규칙
    this.name = "미선";
    this.age = 10;
    this.showInfo = function(){
        document.write("name = " + this.name + ", age = " + this.age);
    }
}
// 인스턴스 생성
var user = new User();
// 메서드 호출
user.showInfo();
</code>
</pre>

### 2_생성자 정의 방법
클래스 이름 자체가 생성자이며 인스턴스가 생성될 때 자동 호출됨
<pre>
<code>
function 클래스 이름(){
    this.프로퍼디 = 초깃값;
    this.메서드 = function(){}
}

var 인스턴스 = new 클래스 이름()
</code>
</pre>

### 3_프로퍼티 정의 방법
프로퍼티는 this에 만들어줌.
<pre>
<code>
function 클래스 이름(){
    this.프로퍼티1 = 초깃값;
    this.프로퍼티2 = 초깃값;
}
</code>
</pre>

### 4_메서드 정의 방법
메서드 역시 this에 만들어줌.
<pre>
<code>
function 클래스 이름(){
    this.프로퍼티1 = 초깃값;
    this.프로퍼티2 = 초깃값;
    
    this.메서드1 = function(){
    }
    this.메서드2 = function(){
    }
}
</code>
</pre>

### 05_인스턴스 생성 방법
인스턴스 생성 방법은 '클래스 이름' 함수를 호출할 때 앞에 new 키워드를 추가해 호출해주면 된다.<br>
new를 붙이지 않으면 인스턴스 생성이 아닌 함수 호출이 되어 정상적으로 동작하지 않는다.
<pre>
<code>
function 클래스 이름(){
    this.프로퍼티1 = 초깃값;
    this.프로퍼티2 = 초깃값;
    
    this.메서드1 = function(){
    }
    this.메서드2 = function(){
    }
}

var 인스턴스 = new 클래스 이름();
</code>
</pre>

### 6_객체 외부에서 프로퍼티와 메서드 접근 방법
객체 외부에서 객체 내부에 있는 프로퍼티와 메서드에 접근하려면 접근연산자(.) 이용
<pre>
<code>
function 클래스 이름(){
    this.프로퍼티1 = 초깃값;
    this.프로퍼티2 = 초깃값;
    
    this.메서드1 = function(){
    }
    this.메서드2 = function(){
    }
}

var 인스턴스1 = new 클래스 이름();
인스턴스.프로퍼티1;
인스턴스.메서드1();
</code>
</pre>

### 7_객체 내부에서 프로퍼티와 메서드 접근 방법
현재 객체 자신을 나타내는 this 라는 키워드와 접근 연산자인 점(.)을 사용
<pre>
<code>
function 클래스 이름(){
    this.프로퍼티1 = 초깃값;
    this.프로퍼티2 = 초깃값;
    
    this.메서드1 = function(){
        alert(this.프로퍼티1);
        this.메서드2();
    }
    this.메서드2 = function(){
    }
}
var 인스턴스1 = new 클래스 이름();
</code>
</pre>

<a href="">예제02</a> 함수 단위 코딩으로 만들어진 탭메뉴를 함수 방식 클래스로 만들어 주세요. - code 에 book3_ch1_lesson04_ex02_탭메뉴를 함수 방식 클래스.zip 참고<br>
<a href="https://jsfiddle.net/jg54otjq/">미션02</a> 계산기를 클래스로 만들기 - code 에 book3_ch1_mission_02_계산기를_클래스로만들기_v1.zip 참고<br>
<a href="">미션03</a> 심플 갤러리를 클래스로 만들기



