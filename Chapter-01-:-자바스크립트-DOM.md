# Chapter 01 : 자바스크립트 DOM

## Lesson 01 : 자바스크립트, DOM, jQuery

### 자바스크립트의 4요소

* Core 문법 : 프로그래밍 언어의 기본 문법과 유사, 브라우저에 구애받지 않음 (if, for, function 등)
* Core 라이브러리 : 자바스크립트에서 DOM과 BOM을 제외한 고유한 함수들, 대부분 브라우저에 구애받지 않음(setInterval, Array, Date 등)
* <abbr title="Browser Object Model">BOM</abbr> : 브라우저 관련 객체들 (Window, Navigator, Location 등)
* <abbr title="Document Object Model">DOM</abbr> : **HTML과 관련된 노드 관련 기능들**, HTML 코드를 조작 하는 기능들

### jQuery란?
**"자바스크립트 DOM 작업을 쉽게 처리할 수 있게 도와주는 라이브러리"**

기본 문법 + DOM

---

## Lesson 02 : DOM 소개와 기능

DOM이란 웹 화면(document)에 보이는 요소(object)를 조작하는 기능

### DOM 객체의 예
* Document
* Element
* Node
* Attribute
* HTML Element
* HTML Document
* Text
* HTMLAnchorElement, HTMLParagraphElement, HTMLDivElement...

---

## Lesson 03 : DOM 구조

### W3C DOM vs. 브라우저 DOM
* [W3C DOM](https://www.w3.org/DOM/)은 공통의 약속을 적어 놓은 것, 실행 코드는 없음, <abbr title="Interface Definition Language">IDL</abbr>로 작성됨
* 브라우저 DOM은 각 브라우저마다 각자의 기술을 이용하여 DOM을 구현한 것

**W3C DOM에 맞춰서 DOM을 구현한 브라우저를 웹표준을 지원하는 브라우저라고 한다.**<br>
(예: "IE7은 W3C DOM과 다르게 구현되어 있어서 웹표준을 지원하는 브라우저가 아니다.")