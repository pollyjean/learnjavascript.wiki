## Lesson 01 요소의 위치 및 크기 관련 기능
### 01 요소의 위치 및 크기 관련 속성 소개
<pre>$대상.css("left");<br>$대상.css("width");</pre>
- html 요소의 위치와 크기를 구하기 위해서는 위와 같은 구문을 사용했음
- 이 값들은 모두 단위를 포함한 문자열 정보이기 때문에 현위치에서 50만큼 이동하거나 크기를 100만큼 키우기 위해서는 아래와 같이 형변환을 해야함
<pre>$대상.css("left",(parseInt($대상.css("left"))+50)+"px");<br>$대상.css("width",(parseInt($대상.css("width"))+100)+"px");
</pre>
- jQuery에서는 이를 좀더 쉽게 구하거나 설정할 수 있는 전용 프로퍼티와 메서드를 제공함
<pre><code>(적용전)
// 물고기 위치 값 구하기
var currentX = parseInt($fish.css("left"))+10;

(적용후)
// 물고기 위치 값 구하기
var currentX = $fish.position().left+10;</code></pre>

#### 핵심 01 부모 좌표 노드 구하기
- **부모 좌표 노드란?** 특정 노드의 기준 좌표가 되는 노드
1. 일반 프로그래밍에서의 부모 좌표 노드 : 노드를 감싸고 있는 노드가 부모 노드가 되며 부모의 위치가 움직이면 자식 요소도 같이 움직임
2. 자바스크립트 DOM에서 부모 좌표 노드 : position 속성값이 absolute 또는 relative로 설정된 조상 노드 중 가장 근접한 노드가 부모 좌표 노드가 됨 (p.319 참고)<br><br>
**Q. 예제 02 [#child의 좌표 기준이 되는 부모 좌표 노드의 id값을 출력해 주세요](https://jsfiddle.net/o1bhan14/)**

#### 핵심 02 지역(부모 노드 기준) 좌표 위치 다루기
- **지역 위치란?** 부모 좌표 노드의 left:0, top:0 위치를 시작점으로 하는 위치 값
1. 지역 위치 구하기 : position() 메서드를 이용하여 지역 위치 값 구함<br><br>
**Q. 예제 03 [실행 화면처럼 클릭한 물고기의 지역 위치 값을 #info에 출력해 주세요.](https://jsfiddle.net/9s2sboqu/)**<br><br>
2. 지역 위치 설정하기<br>
<pre><code>$대상.css("left 또는 top", 값)
$대상.css({left:값,top:값})</code></pre>
- css() 메서드를 이용하여 위치값 설정하며 숫자 또는 문자열 모두 가능하고 숫자값으로 하는 경우 px단위를 붙혀 사용함<br><br>
**Q. 예제 04 [정렬 버튼을 누르면 이미지를 정렬되게 만들어 주세요.](https://jsfiddle.net/15eh1961/1/)**<br><br>

#### 핵심 03 전역 좌표 위치 다루기
- **전역 좌표란?**  최상위 노드인 문서(document)의 left:0, top:0 위치를 시작점으로 하는 위치 값
1. 전역 위치 값 구하기
<pre><code>$대상.offset().left
$대상.offset().top
</code></pre>
**Q. 예제 05 [실행 화면처럼 클릭한 물고기의 지역 위치 값과 전역 위치 값을 #info 영역에 출력해 주세요.](https://jsfiddle.net/zqpy2sxb/)**<br><br>
2. 전역 위치 설정하기
<pre><code>$대상.offset({left:좌표값, top:좌표값})</code></pre>
**Q. 예제 06 [클릭한 위치로 물고기를 이동시켜 주세요. 단, 이동시 전역 좌표를 이용해 주세요.](https://jsfiddle.net/gomzhevt/2/)**<br>

#### 핵심 04 요소의 크기 다루기
1. 요소의 크기 구하기
<pre><code>// 1. 기본 크기 구하기
$대상.width()
$대상.height()
</code></pre>
<pre><code>// 2. 기본 크기 + padding 영역이 포함된 크기 구하기
$대상.innerWidth()
$대상.innerHeight()
</code></pre>
<pre><code>// 3. 기본 크기 + padding+border 영역이 포함된 크기 구하기
$대상.outerWidth()
$대상.outerHeight()
</code></pre>
<pre><code>// 4. 기본 크기 + padding+border+margin 영역이 포함된 크기 구하기
$대상.outerWidth(true)
$대상.outerHeight(true)
</code></pre>

**Q. 예제 07 [물고기($fish)의 기본크기, 기본 크기 + padding, 기본 크기 + padding+border, 기본 크기 + padding+border, 기본 크기 + padding+border+margin의 크기 그리고 지역 위치와 전역 위치를 출력해 주세요. ](https://jsfiddle.net/sf2fx433/)**<br>

**Q. 예제 08 [이동(#move) 버튼을 누르면 물고기(#fish)를 패널(#parent1)의 오른쪽에 정렬해 주세요. 단, 지역 좌표를 이용해 움직여 주세요.](https://jsfiddle.net/gd9s5frb/)**<br>

2. 요소 크기 변경하기
<pre><code>// 1. 기본 크기 변경하기
$대상.width(value)
$대상.height(value)
</code></pre>
<pre><code>// 2. 기본 크기 + padding 영역이 포함된 크기 변경하기
$대상.innerWidth(value)
$대상.innerHeight(value)
</code></pre>

**Q. 예제 09 ["width()를 활용한 크기 변경" 버튼을 누르면 child의 크기를 width()와 height()메서드를 이용해서 200x200 크기로 변경하고 "innerWidth()를 활용한 크기 변경" 버튼을 누르면 child의 크기를 innerWidth()와 innerHeight()메서드를 이용해서 200x200 크기로 변경](https://jsfiddle.net/3zpqsox6/)**<br>

#### 핵심 05 요소 스크롤 위치 다루기
1. 스크롤 위치 구하기
<pre><code>$대상.scrollLeft()
$대상.scrollTop()
</code></pre>

**Q. 예제 10 [확인 버튼(#btn)을 누르면 #container 의 스크롤 위치 값을 #info 출력해 주세요.](https://jsfiddle.net/fnum3tzb/)**<br>

2. 스크롤 위치 설정하기
<pre><code>$대상.scrollLeft(위치값)
$대상.scrollTop(위치값)
</code></pre>

**Q. 예제 11 [확인 버튼(#btn)을 누르면  현재 위치에서 왼쪽 마지막으로 서서히 스크롤 될 수 있게 0.1초에 5px만큼 이동해 주세요. 스크롤이 오른쪽 끝까지 되는 경우 타이머를 멈춰 주세요.](https://jsfiddle.net/zj0b5yf5/)**
<br>
***

## Lesson 02 문서의 위치 및 크기 관련 기능

#### 핵심 01 문서 크기 구하기
<pre><code>$(document).width()
$(document).height()
</code></pre>
- 문서의 크기와 너비를 구할 뿐 설정하는 기능은 없다.<br><br>
**Q. 예제 01 [문서의 크기를 #info 영역에 출력해 주세요.](https://jsfiddle.net/eLhdtyaL/)**


***

## Lesson 03 화면의 위치 및 크기 관련 기능
#### 핵심 01 전체 화면 크기 구하기
<pre><code>screen.width
screen.height</code></pre>

**Q. 예제 01 [현재 화면의 해상도를 #info에 출력해 주세요.](https://jsfiddle.net/4vucv2kw/)**

#### 핵심 02 유효한 전체 화면 크기 구하기
<pre><code>screen.availWidth
screen.availHeight</code></pre>

**Q. 예제 02 [현재 화면의 유효한 크기를 #info에 출력해 주세요.](https://jsfiddle.net/a3h14s2w/)**

***

## Lesson 04 윈도우의 위치 및 크기 관련 기능
#### 핵심 01 윈도우 크기 구하기
1. 기본 크기 구하기
<pre><code>window.innerWidth
window.innerHeight</code></pre>

2. 기본 크기 + 메뉴바 + 툴바 영역이 포함된 크기 구하기
<pre><code>window.width()
window.height()</code></pre>

3. 기본 크기 + 메뉴바 + 툴바 + 스크롤바 영역이 포함된 크기 구하기
<pre><code>window.outerWidth()
window.outerHeight()</code></pre>

- [브라우저 크기 참고](http://zzznara2.tistory.com/622)

**Q. 예제 01 [윈도우 크기를 구하는 세가지 방법을 활용해 윈도우 크기를 구한 값을 #info 영역에 출력해 주세요.](https://jsfiddle.net/e63nxhh1/)**

#### 핵심 02 윈도우 크기 설정하기
<pre><code>window.resizeTo(width,height)</code></pre>
- resizeTo() 메서드는 window.open() 메서드에 의해 만들어진 윈도우만 크기 변경 할 수 있음

**Q. 예제 02 [현재 윈도우 크기 변경 테스트](https://jsfiddle.net/myu40va7/1/)**

**Q. 예제 03 [크기변경(#resize) 버튼을 누르면 새롭게 만든 윈도우 크기가 랜덤되게 만들어 주세요.](https://jsfiddle.net/ofxss5kd/)**

#### 핵심 03 윈도우 리사이징 이벤트 처리
<pre><code>window.on("resize",function{e});</code></pre>
- resizeTo() 메서드는 window.open() 메서드에 의해 만들어진 윈도우만 크기 변경 할 수 있음

**Q. 예제 04 [윈도우 크기가 변경되는 경우 현재 윈도우 크기를 실행화면처럼 #info에 출력해 주세요.](https://jsfiddle.net/tgwwkmqu/)**

#### 핵심 04 윈도우 위치 다루기
1. 윈도우 위치 구하기
<pre><code>window.screenLeft
window.screenTop</code></pre>
- 화면에서 윈도우(브라우저) 위치 값을 구할 수 있음

2. 윈도우 위치 설정하기
<pre><code>window.moveTo(dx,dy)
window.moveBy(dx,dy)</code></pre>
- moveTo() : 화면에서 윈도우를 dx, dy 위치로 움직일 수 있음
- moveBy() : 현재 윈도우 위치에서 dx, dy만큼 윈도우를 움직일 수 있음<br>
<U>※ resizeTo() 메서드처럼 window.open() 메서드에 의해 만들어진 윈도우만 이동할 수 있음</U><br>

**Q. 예제 05 [이동(#move)버튼을 누르면 새롭게 만든 윈도우 위치를 화면 오른쪽에 정렬해 주세요.](https://jsfiddle.net/ufyojuxr/)**

#### 핵심 05 윈도우 스크롤 다루기
1. 스크롤 위치 구하기
<pre><code>window.pageXOffset
window.pageYOffset</code></pre>

2. 스크롤 위치 설정하기
<pre><code>window.scrollTo(x,y)
window.scrollBy(x,y)</code></pre>
- scrollTo() : 윈도우 영역에서 스크롤 위치를 x, y 위치로 움직임
- scrollBy() : 윈도우 영역의 현재 스크롤 위치에서 x, y만큼 스크롤을 움직임

3. 스크롤 이벤트 처리하기
<pre><code>$(window).on("scroll",function(){});</code></pre>
- 윈도우 영역에서 스크롤이 될때마다 scroll 이벤트 발생

**Q. 예제 06 [웹브라우저의 스크롤이 일어날 때 스크롤 위치 값을 #info에 출력해 주세요. 그리고 TOP 버튼을 누르면 화면 최상위로 이동하게 해주세요.](https://jsfiddle.net/2b64fLhj/)**

***

## Lesson 05 마우스의 위치 및 크기 관련 기능
#### 핵심 01 클릭한 전역 위치 구하기
1. 윈도우를 기준으로 하는 전역 위치
<pre><code>mouseEvent.clientX
mouseEvent.clientY</code></pre>

2. 문서를 기준으로 하는 전역 위치
<pre><code>mouseEvent.pageX
mouseEvent.pageY</code></pre>

**Q. 예제 01 [패널(#panel)에서 클릭한 전역 위치 값, 페이지 위치 값을 #info에 출력해 주세요.](https://jsfiddle.net/htdv9pms/)**

#### 핵심 02 클릭한 지역 위치 구하기
<pre><code>var offsetX = e.pageX - $(타깃).offset().left;
var offsetY = e.pageY - $(타깃).offset().top;</code></pre>
- **클릭한 지역 위치란?** 클릭한 대상을 기준으로 하는 마우스 커서 위치

**Q. 예제 02 [패널(#panel) 여역의 클릭한 위치로 물고기(#fish)를 이동시켜 주세요. 클릭한 위치정보를 #info에 출력해 주세요.](https://jsfiddle.net/sLc87f21/)**

***

## Lesson 06 미션
**미션 01 심플 배너 만들기<br>- 방법 01 [left 속성을 이용하는 풀이](https://jsfiddle.net/9w7sb6zd/1/)<br>- 방법 02 [margin-left 이용하는 풀이](https://jsfiddle.net/br6g61ao/))<br>- 방법 03 [scroll 속성을 이용하는 풀이](https://jsfiddle.net/1uy1ewo3/)**<br>
**미션 02 [스크롤 스파이 만들기](https://jsfiddle.net/txk4vp0p/)**<br>
**미션 03 [드래그 앤드 드롭 만들기](https://jsfiddle.net/ac7dc3tg/)**
