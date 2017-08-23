# Class Part Chapter 03 : jQuery 플러그인 제작

## Lesson 01: jQuery 확장 소개

### jQuery 확장이란?

jQuery 플러그인들로 jQuery의 기능을 쉽게 확장할 수 있다.

```
// 자바스크립트 방식
var tab1 = new TabMenu("#tabMenu1");
tab1.setSelectMenuItemAt(1);

// jQuery 플러그인 방식
$("#tabMenu1").selectTabItemAt(1);
```