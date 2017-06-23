
<h1>Lesson 01 스타일 소개</h1>
<h2>스타일 종류</h2>
<ul><li>외부 스타일 : 헤더에 <code>&lt;link /&gt;</code></li>
<li>외부 스타일 : 헤더에 (<code><link /></code>)</li>
<li>내부 스타일 : 헤더에 <code><style></style></code></li>
<li>인라인 스타일 : 본문에 직접 <code><div style="border:1px solid red"></div></code></li>
</ul>

<h2>스타일 다루는 방법</h2>
<p>정적인 방법 : 작성한 스타일에 직접 변경 -> 문서 재실행</p>
<p>동적인 방법 : 자바스크립트와 jQuery를 이용해 스타일 변경 -> 문서 재실행 필요없음</p>

<h2>jQuery를 활용한 스타일 다루는 방법의 특징</h2>
<h3>특징 01 스타일 위치와 관계없이 스타일 속성 접근 가능</h3>
<
<p>인라인 스타일 접근 방법 : <code>content.style.color</code></p>
<p>인라인 스타일 아닌 속성을 접근 : null 리턴</p>
<p>내부, 외부 스타일 접근 방법 <code>window.getComputeStyle(content).border</code></p>

<h1>Lesson 02 핵심 내용</h1>
<h2>핵심 01 스타일 값 구하기</h2>
<h2>핵심 02 스타일 값 설정하기</h2>
<h2>핵심 03 클래스 추가</h2>
<h2>핵심 04 클래스 삭제</h2>

<h1>Lesson 03 미션</h1>
<h2>미션 01 물고기 움직이기</h2>
<h2>미션 01 랜덤하게 스타일 적용하기</h2>