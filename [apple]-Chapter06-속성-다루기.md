# Chapter06 속성 다루기

## Lesson 01 속성 소개
* 일반속성 : 일반태그, id, class, href, src 등
* 사용자 정의 속성 : data-value 등

## Lesson 02 핵심 내용
### 핵심01 속성값 구하기
* 일반 속성 : `$(".header img").attr("src")`
* 사용자 정의 속성 : `$(".header img").data("name")`

### 핵심02 속성값 설정하기
* 일반 속성 : `$(".header img").attr("src", "ch1.png")`
* 사용자 정의 속성 : `$(".target").data("sw", "ture")`

## Lesson 03 미션
### 미션01 <a href="">간단한 이미지 애니메이션 뷰어 만들기</a>