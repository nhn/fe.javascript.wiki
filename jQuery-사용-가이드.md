# jQuery 
파편화된 브라우저 환경에서 크로스브라우징 이슈를 쉽게 처리할 수 있도록 관련 API를 제공하는 자바스크립트 라이브러리로,<br>
존 레식이 2006년에 공식적으로 소개하였으며, 오늘날 가장 인기있는 자바스크립트 라이브러리 중 하나이다.<br><br>


## 목차
* [jQuery 소개](https://github.nhnent.com/fe/javascript/wiki/jQuery#jquery-%EC%86%8C%EA%B0%9C)
* [설치하기](https://github.nhnent.com/fe/javascript/wiki/jQuery#%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)
* [버전별 특이점](https://github.nhnent.com/fe/javascript/wiki/jQuery#%EB%B2%84%EC%A0%84%EB%B3%84-%ED%8A%B9%EC%9D%B4%EC%A0%90)
* [사용 가이드](https://github.nhnent.com/fe/javascript/wiki/jQuery#%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)

***

<br>
<br>
## jQuery 소개
jQuery는 Selector를 통해 HTML 내의 element를 조회하고, 그 결과를 이용하여 원하는 동작을 수행하는데 중점을 둔다.<br>
뿐만아니라 라이브러리에서 제공하지 않는 기능은 Plug-in을 통해 확장하여 구현할 수 있으며,<br>
JavaScript 코드를 단순하게 유지하면서 크로스 브라우징 이슈를 보다 쉽게 처리할 수 있는 방법을 제공한다.<br>
> 참고<br>
공식사이트 [http://jquery.com](http://jquery.com)

<br>
jQuery는 다음과 같은 특징을 갖는다.
* CSS Selector에 기반을 둔 DOM 조작<br>
HTML 문서 내의 DOM element에 빠르고 쉽게 접근 할 수 있는 방법을 제공
* Ajax 기능<br>
간단한 코드로 Ajax를 구현할 수 있는 방법을 제공
* 크로스 브라우저 지원<br>
파편화된 브라우저 환경의 다양한 이슈를 보다 쉽게 처리할 수 있는 통일된 방법을 제공
* Plug-in을 통한 확장성<br>
Plug-in 개발 및 공유를 통해 확장성과 재활용성을 제공
* 메서드 체이닝<br>
체인 형태의 메소드 호출을 통해 생산성과 가독성을 제공

<br><br>
## 설치하기
하나의 js 파일로 구성되어 다운로드 및 사용이 쉽다.<br>
필요한 버전의 jQuery를 [공식 사이트](http://jquery.com)에서 다운로드하여 사용하다.<br>
jQuery에서 제공하는 외부 URL을 이용하는 방법도 있으나, 지양해야 한다.<br>
> 참고<br>
[안티패터 - jQuery 같은 외부 소스는 다운로드해서 사용하라](https://github.nhnent.com/fe/javascript/wiki/%EC%95%88%ED%8B%B0-%ED%8C%A8%ED%84%B4#jquery-%EA%B0%99%EC%9D%80-%EC%99%B8%EB%B6%80-%EC%86%8C%EC%8A%A4%EB%8A%94-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C%ED%95%B4%EC%84%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%9D%BC)

<br><br>
## 버전별 특이점
크게 1.x 버전과 2.x 버전으로 나뉜다.<br>
두 버전 모두 파이어폭스, 구글 크롬, 사파리, 오페라 등의 다양한 브라우저를 지원하며<br>
각 브라우저의 최신 버전을 포함하여 이전 버전까지 안정적으로 지원한다.<br>
* 1.X 버전 : **IE6 및 그 이후 버전**을 지원
* 2.X 버전 : IE 6~8버전은 지원하지 않으며, **IE9 또는 그 이후 버전**을 지원

제공하는 서비스의 브라우저 지원 범위에 따라 jQuery 버전을 선택하여 사용해야 한다.
* PC 서비스의 경우 대부분 1.X 버전(주로 1.8.3 버전)을 사용 
* 모바일 서비스의 경우 대부분 2.X 버전을 사용

1.7.0 이하 버전은 너무 오래된 버전이라 최신 플러그인 및 모던 브라우저와 충돌이 있으므로 사용하지 않도록 한다. <br>
최신 버전은 이전 버전에 비해 성능이 향상되고 버그가 수정된 경우가 많기 때문에 가급적 최신 버전의 jQuery를 사용할 것을 권장한다.<br>

[jQuery 버전별 변경 사항]

|version|created method|deprecated property|
| ---- | ---- | ---- |
|1.10| |.context|
|1.9|finish()||
|1.8|addBack, jQuery.parseHTML()|error(), toggle(), size(), andSelf(), unload()|
|1.7|on(), off(), jQuery.isNumeric()|die(), live()|
|1.6|prop(), removeProp()||

<br><br>
## 사용 가이드
jQuery는 한 개의 스크립트 파일로 이루어져 있음과 동시에 단 한 개의 함수로 구성되어 있다.<br>
함수명은 jQuery이고, jQuery() 함수 한 개만 사용하면 jQuery의 모든 기능을 이용할 수 있다.<br>
**$**라는 식별자를 사용하여 jQuery의 모든 명령어가 실행된다.<br>
prototype과 같은 다른 자바스크립트 프레임워크를 이미 사용하고 있는 경우에는 $를 사용했을 때 오류가 발생할 수 있다.<br>
이런 경우 $가 아닌 원래 함수인 jQuery를 사용하면 된다. <br>
> 참고<br>
[jQuery API Documentation](http://api.jquery.com/)

이 문서에서는 jQuery API를 다루지는 않는다.<br>
대신 jQuery를 좀 더 효율적으로 사용할 수 있는 몇 가지 방법을 가이드 한다.<br>