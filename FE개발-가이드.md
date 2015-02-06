# 기본
## 1. 개발에 앞서 알아두기
### 1.1 코딩 컨벤션
* 코딩 컨벤션이 필요한 이유 : 코딩 컨벤션은 소프트웨어 개발자들이 새로운 코드를 더 빠르고 완벽하게 이해할 수 있게 하며, 소프트웨어의 가독성을 향상시킨다.
* 코드 기반에 있는 모든 코드는 마치 한 사람이 작성한 것처럼 보여야 한다. 그러한 취지에 있어서 다음의 가이드 라인을 따르도록 한다.

#### (1) 기본 포맷
**공백**
> 소스 코드 내에서 공백을 표현할 때 절대로 space와 tab을 섞어 쓰면 안된다.
이를 위하여 코드 작성을 시작하기 전에 먼저 space와 tab중 하나를 선택하도록 한다. 

**문장 종료**
> 자바스크립트에서는 세미콜론 생략이 가능하지만, 이렇게 하면 코드를 명확하게 하지 못할 우려가 있으므로 반드시 세미콜론을 사용하여 문장을 끝낸다.

**줄바꿈**
> if ~ else / for while / try 문을 쓸 때에는 항상 빈 칸을 띄우고, 여러 줄로 나누어 쓴다. <br>

(bad) 줄바꿈하지 않아 가독성이 떨어지는 구문의 예

    if(condition) doSomething(); 
    while(condition) iterating++; 
    for(var i=0; i<100; i++) someFunction(); 

(good) 줄바꿈 적용으로 가독성이 향상된 구문의 예

    if (condition) {
       doSomething(); 
    }
    while (condition) {
       iterating++; 
    }
    for (var i=0; i<100; i++) {
       someFunction(); 
    }

**이름 규칙**
* 문자열 : dog
* 배열 : dogs 
* 함수와 변수 : functionNamesLikeThis, variableNamesLikeThis
* 생성자 함수 이름 : PascalCase
* 정규표현식 이름 : rDesc 
* 상수이름 : SYMBOLIC_CONSTANTS_LIKE_THIS 
* 이벤트 핸들러 : on 으로 시작할 것.  onMouseDown, onClick 
* private멤버 : 언더바( _ ) 로 시작할 것. _checkValues , _count

#### (2) 문장과 표현식
**중괄호 넣기**
> 중괄호는 복합문이 시작하는 줄에 입력한다.

    if(condition) {
      //코드..
    } else {
      //코드..
    }
    
**switch문**
> switch문은 보통 if ~ else 문이 여러 차례 반복되는 문장을 리팩토링하는 경우에 많이 사용되며
case문안에서는 코드를 들여쓰기하고 break; 로 명확하게 종료하도록 한다.
그리고 반드시 default: 문을 사용한다.

    switch (expression) {
       case 'a' : 
           //code
           break;
       case 'b' : 
           //code
           break;
       default: 
           //code
           break;
    }
    
**for문**
> array를 순회할 때 array의 length를 비교해야 한다면, 그 값은 반드시 캐싱하여 사용한다.

(bad) 

    for( var i =0; i<myArray.length; i++) { 
        // ...
    }

(good)
  
    var i=0, 
        len = myArray.length;
    for ( ; i < len; i++) {
        // ...
    }


**for..in 문**
> for-in 루프는 배열이 아닌 ‘객체’ 의 프로퍼티를 순회하는 statement이다. 배열에는 사용하지 않는다.
보통 배열 값을 순회할 때에는 순차적인 작업이 많으나, for-in문으로 순회할 때에는 순서를 보장하지 않기 때문이다.

    var object = {a: 'a', b: 'b'};
    for (var n in object) {
        var hasOwnProperty = Object.prototype.hasOwnProperty;
        if (hasOwnProperty.call(object, n)) {
           alert(n);
        }
    }

#### (3) 변수,함수,연산자

**변수 선언**
> 변수는 var문을 이용하여 선언한다. 자바스크립트에서 var는 스크립트 어느 곳에나 올 수도 있고 , 여러 번 사용할 수 있지만 되도록이면 스코프의 시작 지점에 var를 한번만 사용하도록 한다.

(bad)

    var foo = '';
    var bar = '';
    var baz = '';

(good)

    var foo = 'bar',
        num = 1,
        obj = {}

> 배열과 객체는 리터럴 표기법을 사용하여 선언, 할당한다.

    var array = [],
        obj = {};

> 스코프 내에서 변수 선언할 때

(bad)

    function foo() {
       //코드..

        var bar = '',
            baz;
    }

(good)

    function foo() {
        var bar = '',
            baz;

        //코드..
    }

**전역 변수**
> 전역 변수의 사용을 최소화하며 암묵적 전역 변수는 절대로 사용하지 않는다.

(암묵적 전역 변수의 예_1)

    function sum(x, y) {
         result = x + y;    //var로 선언하지 않은 result가 암묵적 전역 변수가 됨.
         return result;
    }

(암묵적 전역 변수의 예_2)
 
    function foo() {
        var a = b = 0;   // var a = (b=0); 과 같아져서 b가 암묵적 전역 변수가 됨.
    }

**함수 선언**
> 함수를 사용하기 전에 먼저 선언할 것을 권장한다.

(bad)
    
    doSomething();
  
    function doSomething() {
        //...
    }

(good)
  
    function doSomething() {
        //...
    }

    doSomething();


#### (4) 자료형 및 조건 확인하기
**자료형 확인하기**
* 스트링 확인 : `    typeof variable === 'string'`
* 숫자 확인 : `    typeof variable === 'number'`
* Boolean : `    typeof variable === 'boolean'`
* 오브젝트 확인 : `typeof variable === 'object'`
* 배열 확인 : `    Array.isArray(arrayObject)`
* 노드 확인 : `    element.nodeType === 1`
* null 확인 : `    variable === null`
* 미할당(undefined) : `    typeof variable === 'undefined'`
* 프로퍼티 확인 : `    object.hasOwnProperty(prop) 또는 'prop' in object`

**조건 확인하기**
* 배열에 데이터가 있는지 확인 <br> 
    :-1: `    if (array.length > 0) { ... }` <br>
    :+1: `    if (array.length) { ... }`
* 빈 배열인지 확인 <br>
    :-1: `    if (array.length === 0) { ... }` <br>
    :+1: `   if (!array.length) { ... }`
* 문자열이 비어있지 않은지 확인 <br>
    :-1: `    if (string !== '') { ... }` <br>
    :+1: `    if (string) { ... }`
* 빈 문자열인지 확인 <br>
    :-1: `    if (string === '') { ... }` <br>
    :+1: `    if (!string) { ... }` <br>
* 변수가 true인지 확인 <br>
    :-1: `    if (variable === true) { ... }` <br>
    :+1: `    if (variable) { ... }`     
* 변수가 false인지 확인 <br>
    :-1: `    if (variable === false) { ... }` <br>
    :+1: `    if (!variable) { ... }` <br>


### 1.2 안티패턴
TBD

### 1.3 자바스크립트 라이브러리 jQuery
#### (1) jQuery 소개
*  jQuery는 브라우저 호환성이 있는 자바스크립트 라이브러리이며, 클라이언트 사이드 스크립트 언어를 단순화할 수 있도록 설계되었다. 가장 인기 있는 자바스크립트 라이브러리 중 하나이다.
* 공식사이트 : [http://jquery.com](http://jquery.com)

#### (2) jQuery 특징
> jQuery는 다음과 같은 기능을 갖고 있다. (todo)

* CSS셀렉터에 기반한 DOM조작 

* AJAX기능과 JSON파싱

* 크로스 브라우저 지원

* 플러그인을 통한 확장성

* 메소드 체이닝


#### (3) 설치하기
* jQuery는 하나의 js파일로 구성되어 있고 모든 웹 애플리케이션에서 사용할 수 있고, 다운로드하여 설치하는 것이 쉽다. 최신 버전의 jQuery를 [공식 사이트](http://jquery.com)에서 다운로드하여 jQuery프로그램을 작성할 디렉토리에 복사하여 사용한다
* jQuery나 google의 CDN주소를 이용하는 방법도 있으나 이는 지양해야 한다.

(bad)

 `    <script src='http://code.jquery.com/jquery-1.11.1.min.js'></script>`

(good)

 `    <script src='text/javascript' src='path/to/jQuery.js'></script>`

#### (4) jQuery 버전 선택 및 버전별 특이점
* jQuery버전에는 1.X버전과 2.X 버전이 있는데, 모두 최신 안정화 버전 및 그 이후 버전의 파이어폭스, 구글 크롬, 사파리, 오페라 브라우저를 지원한다.
 - 1.X 버전 : IE6 및 그 이후 버전을 지원. <br>
 - 2.X 버전 : IE 6~8버전은 지원하지 않으며 IE9 또는 그 이후 버전을 지원.
* 만들고자 하는 서비스의 IE 적용 기준에 따라서 jQuery버전을 선택하여 사용한다. 
* PC 서비스의 경우 대부분 1.X 버전을 사용하며, 모바일 서비스의 경우 2.X버전을 사용한다.
* 1.7.0 이하 버전은 너무 오래된 버전이라 최신 플러그인 및 모던 브라우저와 충돌이 있으므로 사용하지 않도록 한다. 가능하면 항상 최신 버전의 jQuery를 사용한다. 최신 버전은 이전 버전에 비해 성능이 향상되고 버그가 수정된 경우가 많다.

* jQuery버전별 특이점 
[oscarotero.com/jquery](http://oscarotero.com/jquery/) 에서 각 버전별로 지원하는 Selector, Events, Attributes들을 조회해볼 수 있다.


#### (5) jQuery 사용 가이드
* jQuery는 한 개의 스크립트 파일로 이루어져 있음과 동시에 단 한 개의 함수로 구성되어 있다.
함수명은 jQuery이고,  jQuery()함수 한 개만 사용하면 jQuery의 모든 기능을 이용할 수 있다.
**$**라는 식별자를 사용하여 jQuery의 모든 명령어가 실행된다.

**(참고)**
    
    기존의 웹페이지에서 prototype과 같은 다른 자바스크립트 프레임워크를 사용하고 있는 경우에는 식별자 $를 사용했을 때 
    오류가 발생할 수 있다. 같은 식별자를 쓰는 프레임워크끼리 충돌 현상이 나타나는 것이므로, 이 때에는 $가 아닌 원래 함수인
    jQuery를 사용해야 한다. 
  

(계속 작성중입니다..)


## 2. 개발 시작하기
### 2.1 개발하기
* 개발툴 설치
* 디버깅 환경을 제공하는 플러그인 설치.
* 디버깅 도구의 종류와 사용법

### 2.2 디버깅
* 디버깅 도구의 종류, 사용법

### 2.3 테스트
* 테스트 프레임워크 소개
* karma-jasmine 사용법 안내

### 2.4 압축과 난독화
* 압축과 난독화의 필요성
* 방법 소개


# 심화
## 1. 코드 품질 검증 도구
### JSHint, JSLint의 사용법 안내

## 2. 자바스크립트 모듈화와 디펜던시 관리
### AMD, CommonJS 소개

## 3. Code-snippet을 이용한 개발
* Code-Snippet이란?
* Code-Snippet사용법
* Code-Snippet사용예제

## 4. FE 컴포넌트 적용해보기
* 컴포넌트란?
* FE 컴포넌트 소개
 ** 달력(+데이트피커)
 ** 트리
 ** 페이지네이션
 ** 롤링
 ** 마우스제스처
 ** 자동완성
 ** 심플그리드
 ** 무한스크롤
* 컴포넌트 특성
* 컴포넌트 적용팁
  ** 의존 라이브러리 설치
  ** 사용자이벤트 적용