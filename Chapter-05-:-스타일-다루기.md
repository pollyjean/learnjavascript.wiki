<h1>Chapter 05 : 스타일 다루기</h1>
<h2>Lesson 01 스타일 소개</h2>
<h3>스타일 종류</h3>
<ul><li>외부 스타일 : 헤더에 <code>&lt;link /&gt;</code></li>
<li>내부 스타일 : 헤더에 <code>&lt;style&gt; ~&lt;/style&gt;</code></li>
<li>인라인 스타일 : 본문에 직접 <code>&lt;div style="border:1px solid red"&gt;&lt;/div&gt;</code></li>
</ul>

<h3>스타일 다루는 방법</h3>
<ul>
<li>정적인 방법 : 작성한 스타일에 직접 변경 -> 문서 재실행</li>
<li>동적인 방법 : 자바스크립트와 jQuery를 이용해 스타일 변경 -> 문서 재실행 필요없음</li>
</ul>

<h3>jQuery를 활용한 스타일 다루는 방법의 특징</h3>
<ul><li>특징 01. 스타일 위치(정적인 방법, 동적인 방법)와 관계없이 스타일 속성 접근 가능(P 189~190쪽 소스 참고)</li>
<li>특징 02. 스타일 속성 이름을 그대로 사용 가능<br><pre><code>js: content.style.fontSize="12px" 
jQuery: $content.css("fontSize", "12px"), $content.css("font-size", "12px");</code></pre></li>
<li>특징 03. 여러 스타일 속성값을 쉽게 변경 가능<br><pre><code>js: content.style.fontSize="12px";content.style.border="4px solid #f00; 
jQuery: $content.css({fontSize:"12px", border:"4px solid #f00"});</code></pre></li>
<li>특징 04. 단위 생략 가능<br><pre><code>js: content.style.fontSize="12px" 
jQuery: $content.css("fontSize", "12px"), $content.css("fontSize", 14);</code></pre></li>
</ul>

<h2>Lesson 02 핵심 내용</h2>
<h3>핵심 01 스타일 값 구하기</h3>
<p>$대상.css("스타일 속성이름");<br>
$대상.css(["스타일 속성이름", "스타일 속성이름" ...]);</p>
<pre><code>console.log("font-size=" + $("ul.menu li").css("font-size");</code></pre>
<p>결과: font-size=12px</p>
<pre>
<code>var info = $("ul.menu li").css(["width","height"]);
console.log("width=" + info.width, "height=" + info.height);</code>
</pre>
<p>결과: width=300px, height=145px</p>
<h3>핵심 02 스타일 값 설정하기</h3>
<p>
$대상.css("속성이름", "값")<br>
$대상.css({속성이름:값,속성이름:값})
</p>
<code>$item.css("font-size" , fontSize+1);</code>

<h3>핵심 03 클래스 추가</h3>
<p>$대상.addClass("클래스 이름1 [클래스 이름2 ...]")</p>

<h3>핵심 04 클래스 삭제</h3>
<p>$대상.removeClass() //모든 클래스 삭제<br>
$대상.removeClass("클래스이름1 [클래스이름2...]")</p>

<h2>Lesson 03 미션</h2>
<h3><a href="https://jsfiddle.net/64uzh3pe/2/" target="_blank">미션 01 물고기 움직이기</a></h3>
<h3><a href="https://jsfiddle.net/rj42ybpb/" target="_blank">미션 02 랜덤하게 스타일 적용하기</a></h3>