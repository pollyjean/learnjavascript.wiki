## Lesson 01 요소의 위치 및 크기 관련 기능
### 01 요소의 위치 및 크기 관련 속성 소개
<pre>$대상.css("left");<br>$대상.css("width");</pre>
<p>- html 요소의 위치와 크기를 구하기 위해서는 위와 같은 구문을 사용했음<br>- 이 값들은 모두 단위를 포함한 문자열 정보이기 때문에 현위치에서 50만큼 이동하거나 크기를 100만큼 키우기 위해서는 아래와 같이 형변환을 해야함</p>
<pre>$대상.css("left",(parseInt($대상.css("left"))+50)+"px");<br>$대상.css("width",(parseInt($대상.css("width"))+100)+"px");
</pre>
<p>- jQuery에서는 이를 좀더 쉽게 구하거나 설정할 수 있는 전용 프로퍼티와 메서드를 제공함</p>
<pre><code>(적용전)
// 물고기 위치 값 구하기
var currentX = parseInt($fish.css("left"))+10;

(적용후)
// 물고기 위치 값 구하기
var currentX = $fish.position().left+10;</code></pre>

#### 핵심 01 부모 좌표 노드 구하기
- 부모 좌표 노드란? 특정 노드의 기준 좌표가 되는 노드
1. 일반 프로그래밍에서의 부모 좌표 노드 : 노드를 감싸고 있는 노드가 부모 노드가 되며 부모의 위치가 움직이면 자식 요소도 같이 움직임
2. 자바스크립트 DOM에서 부모 좌표 노드 : position 속성값이 absolute 또는 relative로 설정된 조상 노드 중 가장 근접한 노드가 부모 좌표 노드가 됨 (p.319 참고)<br><br>
**Q. 예제 02 [#child의 좌표 기준이 되는 부모 좌표 노드의 id값을 출력해 주세요](https://jsfiddle.net/o1bhan14/)**

#### 핵심 02 지역(부모 노드 기준) 좌표 위치 다루기
<p>- 지역 위치란? 부모 좌표 노드의 left:0, top:0 위치를 시작점으로 하는 위치 값</p>
1. 지역 위치 구하기 : position() 메서드를 이용하여 지역 위치 값 구함<br><br>
**Q. 예제 03 [실행 화면처럼 클릭한 물고기의 지역 위치 값을 #info에 출력해 주세요.](https://jsfiddle.net/9s2sboqu/)**<br><br>
2. 지역 위치 설정하기<br>
<pre><code>$대상.css("left 또는 top", 값)
$대상.css({left:값,top:값})</code></pre>
<p>- css() 메서드를 이용하여 위치값 설정하며 숫자 또는 문자열 모두 가능하고 숫자값으로 하는 경우 px단위를 붙혀 사용함</p>
**Q. 예제 04 [정렬 버튼을 누르면 이미지를 정렬되게 만들어 주세요.](https://jsfiddle.net/15eh1961/)**<br><br>
***

## Lesson 05 미션
### 미션01 [마지막 위치에 메뉴 아이템 추가](https://jsfiddle.net/thkhhh3h/2/)
### 미션02 [선택 메뉴 아이템 처리](https://jsfiddle.net/b1jjgk52/)
### 미션03 [선택 메뉴 아이템 아래에 신규 메뉴 아이템 추가](https://jsfiddle.net/560dntwp/)
### 미션04 [선택한 메뉴 아이템 수정](https://jsfiddle.net/bvbxdwot/)
### 미션05 [선택한 메뉴 아이템 삭제](https://jsfiddle.net/92hbvutp/)
### 미션06 [선택한 메뉴 아이템 위치를 위로 이동](https://jsfiddle.net/Lxrs7m3a/)
### 미션07 [선택한 메뉴 아이템 위치를 아래로 이동](https://jsfiddle.net/4v3g526u/)