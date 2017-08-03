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
$대상.show(duration[, easing] [, complete])
$대상.show([options])

$대상.hide();
$대상.hide([duration][,complete])
$대상.hide(duration[, easing] [, complete])
$대상.hide([options])
</code>
</pre>
* duration : 효과가 지속될 시간 값
* easing : 사용할 이징 함수 이름
* complete : 효과 완료됐을 때 호출할 콜백 함수
* option : 

<a href="">예제01</a>







