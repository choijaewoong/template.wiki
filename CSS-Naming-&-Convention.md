## Convention

#### external방식으로 사용할 경우 charset 표기
  * @charset "utf-8"

#### type="text/css" / type="text/javascript" 생략
  * HTML5 default value
  * `<link rel="stylesheet" href="https://www.google.com/css/maia.css">`
  * `<script src="https://www.google.com/js/gweb/analytics/autotrack.js">`

#### 띄어쓰기
 * class명과 bracket 간격 띄우기
 * 마지막 line에도 세미콜론 필수.
```css
.container { 
  margin: 50px auto;
  max-width: 800px;
  text-align: center;
}
```

#### 축약형 사용
  * margin : 0 20px 30px; 
  * color: #eee;
  * border: 1px solid #fff;
  * background: url(..) no-repear fixed center;
  * font는 예외

#### -1 ~ 1 사이 소수 앞 0 생략
  * `font-size: .8em;`

#### z-index
  * z-index 간격은 10단위로 적용
  * 팝업은 1000 부터 적용

#### link 영역 잡기
  * PC - 최소 18px * 18px
  * Mobile - 

#### CSS 속성 선언 순서
  * 1 - display
  * 2 - overflow
  * 3 - float
  * 4 - position
  * 5 - z-index
  * 6 - width & height
  * 7 - margin & padding
  * 8 - border
  * 9 - font
  * 10 - background
  * 11 - color, text-decoration, clear ... 
 
## Naming

#### 
#### 대표 Component

* layout
  * .container

* section
  * .section-header
  * .section-l 
  * .section-r
  * .section-footer

* wrap
  * 모든 component를 감싸는 태그가 필요할  경우 사용

* header
  * .header
  * .header-tit
  * .header-menu > .menu-item

* footer
  * .footer
  * .footer-info > .info-notice / .info-address / .info-policy


* input 
  * input-wrap
  * input-txt- / input-radio- / input-check- / 
* label 
  * label-


* tab
  * .tab-menu > tab-item

* navigation
  * .nav- > .nav-menu > .menu-item

* link
  * link

* button
  * btn



* dropdown
 * dropdown-menu > dropdown-item
 * dropdown-menu > dropdown-link

* title : tit-
* text : txt-


* image/thumbnail : img- / thumb-

* image-icon : icon-


* state : on / collapsed / 
* prev/next : prev / next

* popup : popup-

## 참고 
  * [google styleguide](https://google.github.io/styleguide/htmlcssguide.html)
  * [daum styleguide](http://darum.daum.net/convention/css/css_convention)