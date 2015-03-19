# jQuery 
파편화된 브라우저 환경에서 크로스브라우징 이슈를 쉽게 처리할 수 있도록 관련 API를 제공하는 자바스크립트 라이브러리로,<br>
존 레식이 2006년에 공식적으로 소개하였으며, 오늘날 가장 인기있는 자바스크립트 라이브러리 중 하나이다.<br><br>


## 목차
* [jQuery 소개](https://github.nhnent.co
m/FE/FE-Main/wiki/jQuery#jQuery-%EC%86%8C%EA%B0%9C)
* [jQuery 특징](https://github.nhnent.com/FE/FE-Main/wiki/jQuery#jQuery-%ED%8A%B9%EC%A7%95)
* [설치하기](https://github.nhnent.com/FE/FE-Main/wiki/jQuery#%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)
* [버전 선택 및 버전별 특이점](https://github.nhnent.com/FE/FE-Main/wiki/jQuery#%EB%B2%84%EC%A0%84-%EC%84%A0%ED%83%9D-%EB%B0%8F-%EB%B2%84%EC%A0%84%EB%B3%84-%ED%8A%B9%EC%9D%B4%EC%A0%90)
* [사용 가이드](https://github.nhnent.com/FE/FE-Main/wiki/jQuery#%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)
 - [Selector](#jquery-selectors)
 - [엘리먼트 탐색](#jquery-traversing)
 - [엘리먼트 조작](#jquery-manipulate)
   - [어트리뷰트 조작](#%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%ED%8A%B8-%EC%A1%B0%EC%9E%91)
    - [스타일 조작](#%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%A1%B0%EC%9E%91)
    - [엘리먼트 생성 및 컨텐츠 조작](#%EC%97%98%EB%A6%AC%EB%A8%BC%ED%8A%B8-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EC%BB%A8%ED%85%90%EC%B8%A0-%EC%A1%B0%EC%9E%91)
 - [이벤트 메서드](#jquery-eventmethods)
   - [Browser Events](#browser-events)
    - [Document Loading](#document-loading)
    - [EventHandler Attachment](#eventhandler-attachment)
    - [Form Events](#form-events)
    - [Mouse Events](#mouse-events)
 - [Ajax](#jquery-ajax)
   - [Ajax 동작 원리](#jquery-ajax-1)
    - [데이터 요청 및 전송](#jquery-ajax-2)
    - [Ajax Event](#jquery-ajax-3)

***

<br>
<br>

## jQuery 소개
jQuery는 Selector를 통해 HTML 내의 element를 조회하고, 그 결과를 이용하여 원하는 동작을 수행하는데 중점을 둔다.<br>
뿐만아니라 라이브러리에서 제공하지 않는 기능은 Plug-in을 통해 확장하여 구현할 수 있으며,<br>
JavaScript 코드를 단순하게 유지하면서 크로스 브라우징 이슈를 보다 쉽게 처리할 수 있는 방법을 제공한다.<br>
> 참고<br>
공식사이트 [http://jquery.com](http://jquery.com)

<br><br>
## jQuery 특징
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
각 브라우저의 최신 버전을 포함하여 이전 버전도 지원한다.<br>
* 1.X 버전 : IE6 및 그 이후 버전을 지원
* 2.X 버전 : IE 6~8버전은 지원하지 않으며, IE9 또는 그 이후 버전을 지원

제공하는 서비스의 브라우저 지원 범위에 따라 jQuery 버전을 선택하여 사용해야 한다.
* PC 서비스의 경우 대부분 1.X 버전을 사용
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

<br>
### Selector
엘리먼트를 탐색하는 기능으로 jQuery의 핵심 기능 중 하나이다.<br>
jQuery는 브라우저에 상관없이 작동하는 css selector를 지원한다.<br>

    \*                               모든 요소 일치
    E1                               E1<태그명>인 모든 요소와 일치
    E1.class                         E1(태그명) 요소의 클래스가 class와 동일한 요소와 일치
    E1.#id                           E1(태그명) 요소의 id값이 id와 동일한 요소와 일치
    E1 E2                            E1 요소의 자식인 모든 E2(태그명) 요소와 일치
    E1 > E2                          E1 요소 바로 아래 자식인 E2 요소와 일치
    E1 + E2                          E1 요소의 바로 다음에 나오는 형제요소 E2와 일치
    E1 ~ E2                          E1 요소의 다음에 나오는 모든 형제 E2와 일치
    E1[attr]                         attr 어트리뷰트를 갖는 E1 요소와 일치
    E1[attr=val]                     attr 어트리뷰트의 값이 val을 갖는 E1 요소와 일치
    E1[attr ^= val]                  attr 어트리뷰트의 값이 val값으로 시작하는 E1 요소와 일치
    E1[attr $=val]                   attr 어트리뷰트의 값이 val값으로 끝나는 E1 요소와 일치
    E1[attr *= val]                  attr 어트리뷰트의 값이 val값을 포함하는 E1 요소와 일치

<br>
### 엘리먼트 탐색
일반적인 css selector만으로는 정교한 탐색이 되지 않아 좀 더 세밀한 제어가 요구된다.<br>
이를 위하여 jQuery는 DOM 트리를 탐색하여 필요한 엘리먼트를 걸러내고 선택하는 몇 가지 메서드를 제공한다.

    $("#divId")                      divId를 아이디로 갖는 엘리먼트 탐색
    $(".className")                  className이라는 클래스 이름을 갖는 엘리먼트 탐색
    $("div, p")                      div와 p 엘리먼트를 모두 선택
    $(".className > li")             className이라는 클래스명을 갖는 모든 엘리먼트 중 바로 아래의 child node가 li인 엘리먼트 선택   
    .children([selector])            확장 엘리먼트의 고유한 자식으로 구성된 확장 집합을 반환
    .siblings([selector])            엘리먼트의 형제 엘리먼트를 반환
    .closest([selector])             현재 엘리먼트를 포함하여 셀렉터에 해당하는 가장 가까운 부모 노드를 찾아 반환
    .parent([selector])              선택한 엘리먼트의 한 단계 위 부모 노드를 찾아 반환
    .find([selector])                child 엘리먼트 중에 셀렉터에 해당하는 엘리먼트를 찾아서 반환
    .next([selector])                엘리먼트의 다음에 오는 엘리먼트를 반환
    .prev([selector])                엘리먼트의 이전에 해당하는 엘리먼트를 반환
    .is([selector])                  확장집합에 전달된 셀렉터 표현식과 일치하는 엘리먼트가 있는지 확인

<br>
### 엘리먼트 조작
DOM에서 엘리먼트를 선택하거나 탐색하는 것 이외에도 엘리먼트를 읽거나 추가하는 등의 조작이 가능하다.

    html([content])                  선택한 엘리먼트 안의 내용을 반환하거나, 다른 내용으로 설정
    text([content])                  html태그에 포함되어 있는 텍스트를 변경하거나 반환
    val([value)                      선택한 엘리먼트의 value를 반환 
    append(), appendTo()             선택한 엘리먼트의 가장 뒤에 매개변수로 전달되는 content를 추가
                                     ※ append()와 appendTo()는 동일한 기능을 수행하지만, 추가될 내용과 타겟 위치가 다름
                                         A.append(B) : A에 B를 추가
                                         A.appendTo(A) : B에 A를 추가
    prepend(),prependTo()            선택한 엘리먼트의 가장 앞에 매개변수로 전달되는 content를 추가
                                     ※ prepend()와 prependTo()는 동일한 기능을 수행하지만, 추가될 내용과 타겟의 위치가 다름                          
                                         A.prepend(B) : A에 B를 추가
                                         A.prependTo(B) : B에 A를 추가
    after(content)                   선택한 엘리먼트의 뒤에 매개변수로 전달되는 content를 삽입
    insertAfter(target)              조건에 일치되는 엘리먼트를 타겟 뒤에 삽입
                                         $(a).insertAfter(b) : a를 b의 뒤에 삽입
    before(content)                  선택한 엘리먼트의 앞에 매개변수로 전달되는 content를 삽입
    insertBefore(target)             조건에 일치되는 엘리먼트를 타겟 앞에 삽입
                                         $(a).insertBefore(b) : a를 b의 앞에 삽입

<br>
### 속성 조작 
    attr(name)                       속성 값을 반환 (getter)
    attr(name, value)                속성 값을 설정 (setter)
    removeAttr(name)                 선택한 엘리먼트의 특정 속성을 제거
    removeData(name)                 data()함수를 이용해서 세팅했던 이전 데이터를 제거
    prop(name)                       지정한 선택자를 가진 첫번째 요소의 속성값을 반환 (getter)
    prop(name, value)                지정한 선택자를 가진 첫번째 요소의 속성값을 설정 (setter)
    removeProp(name)                 prop()함수를 이용해서 세팅했던 프로퍼티를 제거

<br>
###  스타일 조작
    addClass(className)              css class를 엘리먼트에 추가
    removeClass(className)           css class를 엘리먼트에서 제거
    toggleClass(className)           엘리먼트에 css class값의 추가/삭제를 토글 형식으로 처리
    hasClass(className)              매치되는 엘리먼트에 매개변수로 받은 클래스명이 있는지 확인
    css(propertyName [,value])       설정되어 있는 css값을 반환하거나 새로운 css속성을 설정  
    width([value])                   엘리먼트의 넓이값을 반환하거나 설정
    height([value])                  엘리먼트의 높이값을 반환하거나 설정
    offset([coordinates])            document안에서 엘리먼트의 절대적 x, y 좌표값을 가져오거나 특정 좌표로 이동                       
    scrollLeft([value])              조건에 일치하는 요소들 중 첫번째 요소의 스크롤바의 수평 위치(x좌표)를 반환
    scrollTop([value])               선택한 엘리먼트의 스크롤바의 수직 위치를 반환하거나 설정   
    hide()                           엘리먼트를 숨김 처리
    show()                           엘리먼트를 노출 처리
    toggle()                         선택한 엘리먼트의 숨김 여부를 토글형식으로 처리
                                     ※ jQuery 1.9버전 이상에서는 제거됨

<br>
### 이벤트 메서드
이벤트 핸들러를 쉽게 추가할 수 있도록 하며, 분류에 따라 여러가지 메소드를 제공한다.

#### Browser Events
     resize(handler)                 브라우저 창의 크기가 바뀔 때 handler를 실행
     scroll()                        이벤트 핸들러를 scroll 이벤트에 바인딩하거나 엘리먼트에 이벤트를 트리거

#### Document Loading
     ready(handler)                  window.onload()이벤트를 대신하여 사용할 수 있는 이벤트이며, 
                                     DOM엘리먼트가 자바스크립트에서 사용가능한 상태인지 확인하여 작동이 가능한 상태일때 
                                     동작하게 하는 메서드
                                     DOM로딩이 완료되었을 때 작동될 함수를 지정                         
     unload(handler)                 페이지를 벗어날 때 발생하는 unload 이벤트
                                     ※ jQuery 1.9부터 삭제되었다.
     load(handler)                   페이지 로딩이 완료되었을 때 발생하는 load 이벤트 
                                     ※ jQuery 1.9부터 삭제되었다.

#### EventHandler Attachment                   
     on()                            엘리먼트에 이벤트를 연결
     off()                           on()으로 등록된 이벤트를 제거
                                     jQuery 1.7.x버전 이상에서 사용가능하며 그 전 버전에서는 bind(), live(), delegate()를 사용
     bind(eventType [,eventData], handler(eventObject))
                                     엘리먼트에 이벤트 핸들러를 지정
                                     eventType(String) : 이벤트 타입 이름 
                                                         공백을 이용하여 여러개의 이벤트 지정 가능
                                     eventData(Object) : 핸들러에서 사용되도록 Event인스턴스에 data라는 속성으로 제공되는 데이터
                                     handler(Function) : 할당할 이벤트 핸들러
     unbind()                        엘리먼트에 할당된 이벤트 핸들러를 삭제
     one()                           bind()와 동일하지만, 이벤트가 한번만 실행된 후, unbind()가 실행됨
     proxy()                         함수내의 this키워드에 대한 참조 객체를 변경
     delegate()                      하나 혹은 그 이상의 엘리먼트에 이벤트 핸들러를 추가
                                     ※ jQuery 1.7버전부터 on()으로 대체됨
     undelegate()                    delegate()이벤트 핸들러를 제거

#### Form Events
     blur()                          Form 요소에서 focus가 아웃될 때 발생되는 이벤트
                                     blur 이벤트를 바인딩하거나 발생시킴
     change()                        엘리먼트의 값이 변경되었을 때 발생되는 이벤트
     focus()                         Form 요소에서 focus가 들어갈 때 발생되는 이벤트
                                     focus 이벤트를 바인딩하거나 발생시킴
                                     ※ form요소(input, select)와 링크(a href)같이 제한된 엘리먼트에 적용됨
     select()                        텍스트를 선택할 때 발생되는 이벤트
                                     select 이벤트를 바인딩하거나 발생시킴
                                     ※ 텍스트를 선택할 수 있는 text필드에서 발생함                             
     submit()                        유저가 form submit을 시도할 때 발생되는 이벤트
                                     submit 이벤트를 바인딩하거나 발생시킴 
                                     ※ form 요소에만 바인딩 가능
     focusin(), focusout()           input 요소에 focus가 들어갈 때와 나올 때 발생하는 이벤트
                                     .on('focusin', handler) / on('focusout', handler)의 숏컷 메소드

#### Mouse Events
     click()                         HTML 요소이 클릭될 때 발생되는 이벤트
                                     click 이벤트를 바인딩하거나 발생시킴 
     dblclick()                      HTML 요소가 더블클릭될 때 발생되는 이벤트
                                     dblclick 이벤트를 바인딩하거나 발생시킴 
     hover(handlerIn, handlerOut)    마우스 포인터가 엘리먼트에 올라오거나 벗어날 때 발생되는 이벤트
                                     mouseenter와 mouseleave 이벤트들을 한번에 바인딩
                                         handlerIn : 마우스 포인터가 엘리먼트에 들어올 때 실행되는 핸들러
                                         handlerOut : 마우스 포인터가 엘리먼트에서 벗어날 때 실행되는 핸들러
     mousedown()                     HTML 요소에 마우스가 눌려질 때 발생되는 이벤트
                                     mousedown 이벤트를 바인딩하거나 발생시킴 
     mouseup()                       HTML 요소에 마우스를 눌렀다 뗄 때 발생하는 이벤트
                                     mouseup 이벤트를 바인딩하거나 발생시킴 
     mousemove()                     HTML 요소에 마우스가 눌린 상태에서 움직일때 발생하는 이벤트
     mouseout()                      마우스 포인터가 HTML 요소를 벗어날때 발생하는 이벤트
     mouseover()                     마우스 포인터가 HTML 요소에 들어갈때 발생하는 이벤트

<br>
### Ajax
Ajax는 "Asynchronous JavaScript and XML"의 약자로, 웹에서 화면을 갱신하지 않고 비동기적으로 서버로부터 데이터를 가져오는 방법이다.<br>
jQuery에서는 Ajax를 쉽게 사용할 수 있도록 여러가지 메소드들을 제공하고 있다.

[Ajax 동작 원리]<br>

    (1) 이벤트가 발생되면 자바스크립트 함수가 호출된다. 
    (2) XMLHttpRequest 객체의 인스턴스가 생성된다. 
    (3) XMLHttpRequest객체는 현재 html페이지의 상태를 가진 xml메시지를 구성하여 서버로 보낸다. 
    (4) 서버 내에서 내부 처리한 후, 응답 메시지를 보내서 XMLHttpRequest객체가 수신한다. 
    (5,6) 웹서버에서 반환된 메시지를 파싱하여 DOM객체를 업데이트한다. 

![](https://webwox.files.wordpress.com/2011/08/ajaxsequencev2.gif)<br>
그림출처 - https://webwox.wordpress.com/2011/08/30/asynchronous-javascript-and-xml-ajax-as-revolution/<br>

<br>
#### XMLHttpRequest 객체
XMLHttpRequest(이하 XHR)객체는 ajax의 핵심 객체로, IE5에서 ActiveX컴포넌트 형식으로 가장 먼저 제공되었다.<br>
하지만 표준이 아니어서 각 브라우저마다 작동 방식이 달랐으나, 현재는 모던 브라우저에서 XMLHttpRequest객체를 지원한다.<br>
[XHR 객체 프로퍼티]<br>

    onreadystatechange                 요청에 대한 응답상태가 바뀌었을 때 이 어트리뷰트가 호출되며 콜백함수 구현
    readyState                         요청에 대한 응답 상태 코드  
                                           0 : uninitialized (request하기전) 
                                           1 : loading (server 연결 설정 단계)  
                                           2 : loaded (request 수신 단계) 
                                           3 : interactive (request 처리 단계) 
                                           4 : request 완료 후 response준비
    responseText                       스트링 형식의 response data
    responseXML                        XML형식의 response data
    status                             요청에 대한 HTTP응답 코드를 나타낸다. 
                                           200 : ok (요청 성공) 
                                           401 : Unauthorized (권한 없음) 
                                           404 : Not Found (페이지 없음) 
                                           500 : Internal Server Error (서버 내부 오류) 
    statusText                         요청에 대한 HTTP응답 텍스트

<br>
#### 데이터 요청 및 전송

    ajax()                           비동기 http 요청을 수행하는 메서드
    ajax(url [,settings])            url : 서버로 요청을 보낼 url
                                     settings : key/value로 구성된 ajax통신을 위한 옵션객체
                                         url : 요청 url
                                         data : 서버로 데이터를 전송할 때 사용할 값을 정의
                                         type : 데이터를 전송하는 방법을 지정하며 post, get을 사용 가능 [default : get]
                                         dataType : 서버에서 전송한 데이터를 어떤 형식의 데이터로 해석할 것인가를 지정 
                                                    xml, json, script, html이 값으로 지정 가능 
                                                    형식을 지정하지 않으면 jQuery가 자동으로 판단
                                         cache : false일 경우 브라우저 캐시의 사용을 강제적으로 막음 [default : true]
                                         timeout : ajax요청의 제한시간을 ms단위로 설정하는 옵션
                                                   지정한 제한 시간안에 요청이 완료되지 않으면 요청을 취소하거나 error 콜백 호출
                                         contentType : 서버로 데이터를 보낼때 사용되는 content-type 
                                                       [default : application/x-www-form-urlencoded]
                                         global : 전역 ajax이벤트 핸들러를 제어하는 옵션 
                                                  false일 경우 전역 ajax이벤트의 발생을 비활성화 [default : true]
                                         context : 
                                         success :  응답이 성공 상태 코드를 반환할 때 호출되는 함수
                                         error : 응답이 에러 상태 코드를 반환할 때 호출되는 함수
    get()                            서버에 데이터를 http get방식으로 전송한 후 서버측 응답을 받을 때 사용
    jQuery.get(url [,data][,success(data, textStatus, jqXHR)][,dataType]
                                     url : 요청 url
                                     data : 요청과 함께 서버에 보내는 데이터
                                     success(data, textStatus, jqXHR) : 요청이 성공일 때 실행되는 callback 함수
                                     dataType: 서버에서 내려온 데이터 형식 (xml, json , script, text, html)
    getJSON()                        get 방식으로 데이터를 가져오며, 서버에서 JSON 방식으로 인코딩해서 내려줘야 함
    getScript()                      get 방식으로 데이터를 가져오며, 가져온 데이터는 javascript파일로 취급하여 javascript로 실행
                                     서로 다른 도메인에서 가져온 javascript는 보안상 실행되지 않음
    load()                           외부 컨텐츠를 가져올 때 사용
    post()                           서버에 데이터를 http post방식으로 전송한 후 응답을 받을 때 사용
    jQuery.post(url [,data][,success(data, textStatus, jqXHR)][, dataType])
                                     url : 요청url
                                     data : 요청과 함께 서버에 보내는 데이터
                                     success(data, textStatus, jqXHR) : 요청이 성공일 때 실행되는 callback 함수
                                     complete : 서버 요청이 완료되면 호출되는 함수
                                                응답이 success 또는 error로 받아진 후에 complete가 호출됨
                                     dataType: 서버에서 내려온 data 형식 (xml, json, script, text, html)
                                     jsonp : jsonp콜백 매개변수명인 callback을 대체하는 쿼리 매개변수명
                                     jsonpCallback : jsonp요청의 콜백 함수명 (지정하지 않으면 jQuery에서 임의로 부여)
                                     username : http인증 요청 이벤트에 사용하는 사용자 이름
                                     password : http인증 요청 이벤트에 사용하는 암호
                                     async : 동기 방식으로 전송하려면 false, 비동기 방식으로 전송하려면 true [default : true]
                                     dataFilter : 응답 데이터를 필터링하기 위해 호출하는 callback 함수
                                     ifModified : 마지막 request이후 response가 변경됬을때만 request가 성공하도록 허용하는 값
                                     beforeSend : 요청이 전송되기 전에 호출되는 함수
                                     processData : false로 설정되면 전달된 데이터가 처리되어 URL인코딩되는 것을 막음

<br>
#### Ajax Event

    ajaxComplete()                   Ajax 요청이 완료되었을 때 호출할 핸들러를 지정
    ajaxError()                      Ajax 요청이 오류로 완료되었을 때 호출할 핸들러를 지정
    ajaxSend()                       Ajax 요청을 보내기 전에 호출할 핸들러를 지정
    ajaxStart()                      Ajax 요청을 시작할 때 호출할 핸들러를 지정
    ajaxStop()                       Ajax 요청이 종료될 때 호출할 핸들러를 지정
    ajaxSuccess()                    Ajax 요청이 성공한 경우에 호출할 핸들러를 지정
