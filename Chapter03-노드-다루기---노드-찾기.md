<h1>Chapter03 노드 다루기 - 노드 찾기</h1>

<h2>Lesson 01 일반 노드 찾기</h2>
<h3>1) 아이디 이름으로 노드 찾기</h3>
<p>$("#아이디 이름")<code>$("#name")</code></p>
<h3>2) 태그 이름으로 노드 찾기</h3>
<p>$("태그이름") <code>$("p"), $("div"), $("div ul li")</code></p>
<h3>3) 클래스 이름으로 노드 찾기</h3>
<p>$(".클래스 이름")<code>$(".name")</code></p>
<h3>4) 속성으로 노드 찾기</h3>
<p>$("[속성이름=값]")</p>
<ul>
	<li>$("E[A]") : 속성 A를 포함한 모든 E노드 찾기</li>
	<li>$("E[A=V]") : 속성 A의 값이 V인 모든 E노드 찾기</li>
	<li>$("E[A^=V]") : 속성 A의 값이 V로 시작하는 모든 E노드 찾기</li>
	<li>$("E[A$=V]") : 속성 A의 값이 V로 끝나는 모든 E노드 찾기</li>
	<li>$("E[A*=V]") : 속성 A의 값이 V를 포함하고 있는 모든 E노드 찾기<code>$("[class*=test]")</code></li>
</ul>

<h2>Lesson 02 찾은 노드 다루기</h2>
<h3>찾은 노드의 개수 구하기</h3>
<p>$대상.length - 주의 메소드 아님! 프로퍼티임 <code>$("div").length</code></p>
<h3>찾은 노드 중 n번째 노드 접근하기</h3>
<p>$대상.eq(index)<br>제이쿼리 객체 리턴</p>
<h3>자바스크립트 DOM 객체 접근하기</h3>
<p>$대상.get(index)<br>DOM 객체 리턴 - </p>
<h3>순차적으로 찾은 노드 접근하기</h3>
<pre>
<code>
$대상.each(function(index){
	var $target=$(this);
	또는
	var $target=$대상.eq(index);
})
</code>
</pre>
<p>중요!- each()에서 this는  DOM객체<br>
$(this)는 DOM객체를 포장하고있는 새로운 jQuery객체<br>
$(this)의미 잘 알기, p98표 집어보고 넘어가기! </p>
<h3>찾은 노드 중에서 특정 노드만 찾기</h3>
<p>$대상.filter("선택자")<br>
※ 오직 현재 찾은 노드이며 현재 찾은 노드의 자식 또는 자손 그리고 부모 노드는 모두 관련이 없음.</p>
<h3>찾은 노드의 자손(자식포함) 노드 중 특정 노드만 찾기</h3>
<p>$대상.find("선택자")</p>
<code>
<strong>filter() 메서드와 find()메서드의 차이점</strong><br>
filter() 메서드는 현재 노드 중에서 특정 노드를 걸러내고 싶을 때 사용. 검색 대상에서 자식 및 자손노드 제외.
find() 메서드는 현재 노드와 자손 노드 중에서 특정 노드를 찾고 싶을 때 사용. 검색 대상에서 현재 노드는 제외.
</code>
<h3>인덱스 값 구하기</h3>
<p>$대상.index()<br>
$목록.index($대상)<br>
$목록.index(대상DOM)
</p>
<p>주의 - 106쪽 예제 소스 09_02참조</p>

<h2>Lesson 03 자식 노드 다루기</h2>
<h3>모든 자식노드</h3>
<p>$대상.children() - 자손노드는 구하지않음.</p>
<h3>특정 자식 노드만 찾기</h3>
<p>$대상.children("선택자")</p>
<h3>첫 번째 자식 노드 찾기</h3>
<p>
$대상.children().first()<br>
$대상.children().eq(0)<br>
$대상.children(":first")<br>
$대상.children(":eq(0)")
</p>
<h3>마지막 자식 노드 찾기</h3>
<p>
$대상.children().last()<br>
$대상.children().eq(-1)<br>
$대상.children(":last")<br>
$대상.children(":eq(-1)")<br>
$대상.children().eq($대상.children().length-1)<br>
$대상.children("eq("+$대상.children().length-1)+")");
</p>
<h3>n번째 자식 노드 찾기</h3>
<p>$대상.children().eq(index)<br>
$대상.children(":eq("+index+")")</p>

<h2>Lesson 04 부모 노드 다루기</h2>
<h3>부모노드 찾기</h3>
<p>$대상.parent()</p>
<h3>조상노드 찾기</h3>
<p>$대상.parents(), $대상.parents("선택자");</p>

<h2>Lesson 05 형제 노드 다루기</h2>
<h3>이전 형제 노드 찾기</h3>
<p>$대상.prev(), $대상.prevAll(), $대상.prevAll(["선택자"])</p>???여기서 []이건 왜 썼지?
<h3>다음 형제 노드 찾기</h3>
<p>$대상.next(), $대상.nextAll(), ...</p>

<h2>Lesson 06 미션</h2>
<h3>탭메뉴 아이템 갯수 출력하기</h3>
<h3>클릭한 탭메뉴 인덱스 값 출력하기</h3>
<h3>1초에 한 번씩 탭메뉴 아이템에 select 클래스 적용하기</h3>
<p>알아서 한번 풀어보세요~~</p>
