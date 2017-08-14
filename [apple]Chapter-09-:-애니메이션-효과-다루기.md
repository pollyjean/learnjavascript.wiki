# Chapter 09 : 애니메이션 효과 다루기
## Lesson01 jQuery 애니메이션 효과 소개
### jQuery 애니메이션 종류
* 기본효과 : show, hide, fadeIn, fadeOut, slideIn, slideOut
* 사용자 정의효과 : animate() 메서드를 이용해 만든 애니메이션

## Lesson02 기본 애니메이션 효과 다루기
### 나타나고 사라지는 효과
<pre>
<code>
$대상.show();
$대상.show([duration][,complete])
$대상.show([duration][,easing][,complete])
$대상.show(options)

$대상.hide();
$대상.hide([duration][,complete])
$대상.hide([duration][,easing][,complete])
$대상.hide(options)
</code>
</pre>
* duration : 효과가 지속될 시간 값
* easing : 사용할 이징 함수 이름
* complete : 효과 완료됐을 때 호출할 콜백 함수
* option : duration, easing, complete 매개변수를 하나의 객체로 묶어 간결하게 매개변수를 전달할 수 있습니다. 

<a href="https://jsfiddle.net/7y0tp4w7/" target="_blank">예제01</a> show(), hide() 메서드를 이용해 나타나고 사라지는 효과 만들어주세요. 단 애니메이션 시간은 6초로 하고 애니메이션이 끝나면 각각 'show완료'와 'hide완료'메시지를 출력해 주세요
***********************
### 이징 함수 소개와 활용법
#### 이징 함수란? 
예를 들면 처음에는 느리게 움직이다가 시간이 지날수록 서서히 빠르게 움직이게 한다거나 용수철과 같이 튀어오르는 움직임도 easing 에 포함
#### jQuery 에는 기본적으로 swing 과 linear 라는 두 개의 easing 함수가 내장되어있음.
<a href="https://jqueryui.com/easing/" target="_blank">https://jqueryui.com/easing/</a>

#### 다양한 효과를 제공하는 'jQuery Easing' 플러그인
<a href="http://gsgd.co.uk/sandbox/jquery/easing/" target="_blank">http://gsgd.co.uk/sandbox/jquery/easing/</a>

#### 심도있는 easing 설명
<a href="http://easings.net/ko#" target="_blank">http://easings.net/ko#</a>
***********************

### 페이드 인/아웃 효과
<pre>
<code>
$대상.fadeIn();
$대상.fadeIn([duration][,complete])
$대상.fadeIn([duration][,easing][,complete])
$대상.fadeIn(options)

$대상.fadeOut();
$대상.fadeOut([duration][,complete])
$대상.fadeOut([duration][,easing][,complete])
$대상.fadeOut(options)
</code>
</pre>

<a href="https://jsfiddle.net/xhv8tdsj/">예제 03</a> fadeIn()메서드와 fadeOut()메서드를 이용해 나타나고 사라지는 효과를 만들어주세요. 단 애니메이션 시간은 6초로 하고 나타날때는 "easeInQuint" 이징 효과를, 사라질 때는 "easeOutQuint" 이징 효과를 적용해 주세요. 또한 애니메이션이 끝난 후 각각 "fadeIn 완료"와 "fadeOut 완료" 메시지를 출력해 주세요.  -- 효과 플러그인은 인크루드 안함..

### 슬라이드 업/다운 효과
<pre>
<code>
$대상.slideUp();
$대상.slideUp([duration][,complete])
$대상.slideUp([duration][,easing][,complete])
$대상.slideUp(options)

$대상.slideDown();
$대상.slideDown([duration][,complete])
$대상.slideDown([duration][,easing][,complete])
$대상.slideDown(options)
</code>
</pre>

<a href="https://jsfiddle.net/6abndj3s/" target="_blank">예제05</a> hide 버튼 클릭시 hide()메서드를 이용해 티깃을 사라지게 만들어주세요. 단, 애니메이션 시간은 6초로 하고. 또한 진행률과
 남은 시간 그리고 진행률에 따른 투명 값을 다음 실행화면처럼 #info에 출력해 주세요.

## Lesson03 사용자 정의 애니메이션 효과

### 사용자 정의 애니메이션 효과 만들기
<pre>
<code>
$대상.animate(properties, options)
$대상.animate(properties[,duration][,easing][,complete])

$img.animate({
        opacity:0
    }, 6000, "easeInQuint",
    function(){
        alert("애니메이션 완료");
    }
});
</code>
</pre>

<a href="https://jsfiddle.net/vzpnz9ye/" target="_blank">예제01</a> animate()를 활용해 페이드 인/아웃 효과만들기<br>
<a href="https://jsfiddle.net/9akyv2aq/" target="_blank">예제02</a> animate()를 활용해 사용자 정의 효과 만들기
<small>버튼을 누르면 타깃을 화면에서 보이지 않게 만들어주세요. 단 애니메이션 시간은 6초, 사라지는 최종 위치는 left와 top이 500, 200입니다. 이징함수는 easeOutQuint를 사용해주세요. 애니메이션이 완료되면  "애니메이션 종료" 메시지를 출력해 주세요.
</small>

### 애니메이션 효과 멈추기
<pre><code>$대상.stop()</code></pre>
<a href="https://jsfiddle.net/3kq7dpqb/" target="_blank">예제03</a> stop버튼을 누르면 동작중인 애니메이션 효과가 멈추도록 만들어주세요.<br>

***********************
<a href="https://jsfiddle.net/z28cypas/1/">미션01</a> 애니메이션을 적용해 물고기 움직이기<br>
<a href="https://jsfiddle.net/khornp6v/">미션02</a> 부드럽게 움직이는 심플배너 만들기<br>
<a href="https://jsfiddle.net/z28cypas/">미션03</a> 애니메이션을 적용해 물고기 움직이기



















