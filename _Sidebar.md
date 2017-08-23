# 참고

## 깃허브 글쓰기 : 마크다운
* **[마크다운 작성법](https://gist.github.com/ihoneymon/652be052a0727ad59601)**
* [문법 테이블](http://blog.kalkin7.com/2014/02/05/wordpress-markdown-quick-reference-for-koreans/)
* [Johh Gruber's Markdown Page 번역](https://nolboo.kim/blog/2013/09/07/john-gruber-markdown/)
* [깃허브 마크다운 : GFM 번역](https://nolboo.kim/blog/2014/03/25/github-flavored-markdown/)

## 콘솔에서 jQuery 쓰기

```
// 콘솔에서 jQuery 불러오기
var jq = document.createElement('script');
jq.src = "//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js";
document.getElementsByTagName('head')[0].appendChild(jq);
// 로딩 잠깐 기다렸다가 입력
jQuery.noConflict();
// 그 다음 부터 사용 할 수 있음
```