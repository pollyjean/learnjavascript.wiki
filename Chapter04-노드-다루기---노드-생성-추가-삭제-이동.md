# Chapter04 노드 다루기   노드 생성 추가 삭제 이동
## Lesson 01 노드 생성 및 추가
### 핵심01 노드 생성
<p>var $신규노드 = $("신규DOM");</p>
<code>예) var $<code>li</code> = $("<<code>li</code>>new menu"+count+"<<code>/li</code>>");</code>
<p>$()함수에 생성하고자 하는 태그 정보를 문자열로 만들어 넣어주면 노드 생성 완료</p>
<p>$()함수 내부에서는 매개변수로 받은 태그 노드 정보를 파싱해 태그와 1:1 대응하는 HTMLElement 객체를 생성하고 이렇게 만들어진 자바스크립트 DOM 객체를 좀 더 쉽게 사용할수 있는 jquery 객체를 만들어 변환함</p>
<pre>
<code>
$(document).ready(function() {
                var count = 0;
                $("#btnAdd").click(function() {
                     count++;
                    // 신규 노드 생성
                     var $<code>li</code> = $("<<code>li</code>>new menu" + count + <<code>/li</code>>");

                    // 테스트를 위한 신규 노드 출력
                    console.log($<code>li</code>.get(0));
                })
            });
$(document).ready(function() {
                var count = 0;
                $("#btnAdd").click(function() {
                    count++;
                    //신규 노드를 생성
                    var newLI = document.createElement("<code>li</code>");
                    // 신규 노드의 텍스트 노드 생성
                    var <code>li</code>Text = document.createTextNode("new menu" + count);
                    // 텍스트 노드를 신규 노드에 추가
                    newLI.appendChild(<code>li</code>Text);

                    // 테스트를 위한 신규 노드 출력
                    console.log(newLI);

                })
            });
</code>
</pre>