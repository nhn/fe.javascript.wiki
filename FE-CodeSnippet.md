# FE CodeSnippet
CodeSnippet은 타입 체크나 배열 처리와 같이 자주 사용되는 코드 조각들의 모음으로, <br>
다른 라이브러리와의 의존성 없이 순수 자바스크립트로만 작성된 코드이다.<br>
CodeSnippet은 코드의 성격에 따라 여러 개의 모듈로 분리되어 있어, <br>
CodeSnippet 전체를 사용할 수도 있고, 필요한 모듈만을 선택적으로 사용할 수도 있다.<br>
진행하는 프로젝트의 성격에 맞게 선택하여 사용할 수 있지만, FE Component를 사용하고 있다면 CodeSnippet 전체를 사용할 것을 권장한다.<br><br>

이 문서는 CodeSnippet 사용이 익숙치 않은 사용자들이 쉽게 따라할 수 있는 가이드 제공이 목적이기 때문에,<br>
CodeSnippet이 제공하는 모든 기능들을 설명하지는 않는다.<br>
CodeSnippet의 모든 기능과 API 등 자세한 내용은 아래 관련 문서를 참고하기 바란다.<br>
> 참고<br>
[FE CodeSnippet 다운로드 및 저장소 바로가기](https://github.nhnent.com/fe/share-code-snippet)<br>
[FE CodeSnippet API 문서 바로가기](https://github.nhnent.com/pages/fe/share-code-snippet/index.html)<br>

<br><br>
## 목차
* [CodeSnippet 다운받기](#codesnippet-%EB%8B%A4%EC%9A%B4%EB%B0%9B%EA%B8%B0)
* [클래스 정의하기](#%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%A0%95%EC%9D%98%ED%95%98%EA%B8%B0)
* [상속 구현하기](#%EC%83%81%EC%86%8D-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
* [브라우저 판별하기](#%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%ED%8C%90%EB%B3%84%ED%95%98%EA%B8%B0)
* [타입 체크하기](#%ED%83%80%EC%9E%85-%EC%B2%B4%ED%81%AC%ED%95%98%EA%B8%B0)
* [문자열 다루기](#%EB%AC%B8%EC%9E%90%EC%97%B4-%EB%8B%A4%EB%A3%A8%EA%B8%B0)
* [배열 다루기](#%EB%B0%B0%EC%97%B4-%EB%8B%A4%EB%A3%A8%EA%B8%B0)
* [객체 확장하기](#%EA%B0%9D%EC%B2%B4-%ED%99%95%EC%9E%A5%ED%95%98%EA%B8%B0)
* [사용자 이벤트 사용하기](#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
* [열거타입(Enum) 사용하기](#%EC%97%B4%EA%B1%B0%ED%83%80%EC%9E%85enum-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
* [해시맵(HashMap) 사용하기](#%ED%95%B4%EC%8B%9C%EB%A7%B5hashmap-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

***

<br><br>
## CodeSnippet 다운받기
앞에서 언급했듯이 CodeSnippet은 프로젝트의 성격에 따라 전체를 사용할 수도 있고, 필요한 모듈만을 선택적으로 사용할 수도 있다.<br>

<br>
### 전체 사용하기
CodeSnippet은 상속과 타입 체크, 배열 처리와 같은 유용한 기능을 다양하게 제공하고 있기 때문에 CodeSnippet 전체를 받아 사용하면 번거로운 작업들을 줄 일 수 있다.<br>
특히 **FE Component를 사용한 경우는 CodeSnippet 전체 사용을 권장한다.**<br>

###### 직접 다운받기
CodeSnippet Repository의 [Master Branch](https://github.nhnent.com/fe/share-code-snippet/tree/master)에서 code-snippet.js 또는 code-snippet.min.js를 직접 다운로드할 수 있다.

    Master Branch          https://github.nhnent.com/fe/share-code-snippet/tree/master
    
                           code-snippet.js : 압축되지 않은 버전이므로 개발 시 적합
                           code-snippet.min.js : 압축된 버전으로 서비스 배포 시 적합

###### Bower로 다운받기
bower install 명령을 통해 아래와 같이 필요한 버전을 다운받을 수 있다.

    최신 버전 다운로드         bower install "git+http://3c672057a1ac16c4e6f1baaba73e24d5270ef453:x-oauth-basic@github.nhnent.com/fe/component-simple-grid.git#master"

    특정 버전 다운로드         bower install "git+http://3c672057a1ac16c4e6f1baaba73e24d5270ef453:x-oauth-basic@github.nhnent.com/fe/share-code-snippet.git#1.0.0"

<br>
### 필요한 모듈만 사용하기
최신 브라우저 지원 및 크로스브라우징 이슈 처리 등 지속적인 관리를 위해 CodeSnippet 전체를 그대로 다운로드해 사용하는 것을 기본 정책으로 한다.<br>
하지만 프로젝트의 특성상 CodeSnippet 전체를 사용하는 것이 어렵다면 필요한 모듈을 파일 단위 또는 함수 단위로 사용할 수 있다.<br>
이 경우 필요한 코드만 선택적으로 다운로드할 수 있는 툴이 제공되지 않기 때문에 모듈간 의존성을 직접 확인하고 각각 다운로드해야 하는 불편함이 있다.<br>
또한 이렇게 사용된 코드는 정기 배포시 관리 범위에 포함되지 않으므로, 개발자가 직접 관리해야 하는 어려움이 따른다.<br>
특별한 경우를 제외하고는 **가급적 CodeSnippet 전체를 사용하기 바란다.**<br>

<br>
### 파일명
CodeSnippet은 기본적으로 code-snippet.js와 code-snippet.min.js 두가지 이름으로 배포된다.<br>
프로젝트의 성격에 따라 파일명을 재정의할 수 있지만, 혼란을 줄이기위해 가급적 **파일명은 변경하지 않고 그대로 사용하기를 권장한다.**<br>

    code-snippet.js : 압축되지 않은 버전이므로 개발 시 적합
    code-snippet.min.js : 압축된 버전으로 서비스 배포 시 적합

<br>
### 네임스페이스
CodeSnippet은 기본적으로 **ne.util**를 네임스페이스로 갖는다.<br>
하지만 **프로젝트의 성격에 따라 이를 재정의하여 사용할 수 있다.**<br>
```html
<!DOCTYPE html>
<html>
    <head>
        <title>HTML Page</title>
    </head>
    <body>
        ...
        <script type="text/javascript" scr="../js/lib/code-snippet.js"></script>
        <script type="text/javascript" scr="../js/app.js"></script>
    </body>
</html>
```
```javascript
/**
  * @fileoverview 서비스 Entry Point
  */
'use strict';
var ne = window.ne || {};
var common = ne.util;

ne.serviceName = ne.serviceName || {};
ne.serviceName.main = {
    /**
     * 초기화 함수
     * @param {object} options 초기화 옵션
     */
    init: function(options) {
        this.options = common.extend(this.options, options);
        ...
    },
    ...
};
...
```

<br><br>
## 클래스 정의하기
ne.util.defineClass를 이용하면 클래스 생성 및 상속을 구현할 수 있다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- defineClass 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../defineClass.js"></script>
<script type="text/javascript" scr="../...path.../inheritance.js"></script>
<script type="text/javascript" scr="../...path.../object.js"></script>
...
```
우선 다운받은 CodeSnippet을 \<script\> 태그를 이용하여 로드하고,
```javascript
// 클래스 정의하기
var Klass = ne.util.defineClass({
    // 인스턴스 생성시 자동으로 실행되는 함수
    init: function(options) {
        this.name = 'made by ' + options;
        ...
    },

    // 생성자의 클래스 멤버 정의
    static: {
        staticVariable: 0,
        staticMethod: function() {
            // can do something with this
            ..
        },
        ...
    },

    // 생성자의 프로토타입에 들어갈 멤버 정의
    method: function() {
        // can do something with this
        ...
    },

    ...
});
```
스크립트 코드에서 ne.util.defineClass()에 클래스로 생성할 객체를 넘겨 클래스를 생성할 수 있다.<br>
이때 init는 인스턴스가 생성될때 자동으로 실행되는 함수로 초기화시 수행될 코드를 정의하고, static은 생성자의 클래스 멤버로 들어갈 멤버들을 정의한다.<br>
그 외 메서드와 변수는 생성자의 프로토타입에 들어간다.
```javascript
// 인스턴스 생성하기
var klass = new Klass('klass');

// 인스턴스 메소드 호출하기
klass.method();
```
이렇게 생성된 클래스는 new 키워드로 인스턴스를 생성할 수 있다.<br>

<br><br>
## 상속 구현하기
상속은 클래스를 정의할때 이용했던 ne.util.defineClass에 추가 파라메터를 넘겨 구현할 수 있다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- defineClass 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../defineClass.js"></script>
<script type="text/javascript" scr="../...path.../inheritance.js"></script>
<script type="text/javascript" scr="../...path.../object.js"></script>
...
```
클래스를 정의할 때와 마찬가지로 필요한 CodeSnippet 파일을 HTML 문서에서 로드한다.
```javascript
// 부모 클래스 정의하기
var Parent = ne.util.defineClass({
    print: function() {
        console.log(this.name);
    }
});
```
우선 ne.util.defineClass()를 이용하여 상속을 위한 부모 클래스를 먼저 정의한다.<br>
부모 클래스를 정의하는 방법은 일반 클래스를 정의하는 방법과 동일하며, [클래스 정의하기](https://github.nhnent.com/fe/javascript/wiki/FE-CodeSnippet#%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%A0%95%EC%9D%98%ED%95%98%EA%B8%B0)에서 이미 다루었다.
```javascript
// 자식 클래스 정의
var Child = ne.util.defineClass(Parent, {
   init: function(name) {
       this.name = name;
   }
});
```
자식 클래스도 일반 클래스와 같은 방법으로 클래스를 정의하며, 넘기는 파라메터만 조금 다르다.<br>
첫 번째 파라메터는 상속받을 대상이 되는 부모 클래스를 두 번째 파라메터에는 클래스로 생성할 객체를 넘긴다.<br>
클래스를 정의할 때 init과 static 등 멤버를 정의하는 방법, 인스턴스 생성 방법 등 모든 것이 일반 클래스를 다루는 방법과 동일하다.
```javascript
// 자식 인스턴스 생성
var child = new Child('fe');

// 인스턴스 메소드 호출
child.print();        // 'fe'
```
Child 클래스는 Parent 클래스를 상속받았기 때문에 자신에게는 없는 부모의 print()를 사용할 수 있다.

<br><br>
## 브라우저 판별하기
CodeSnippet은 브라우저를 판별을 할 수 있는 ne.util.browser 객체를 제공한다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- browser 객체만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../browser.js"></script>
...
```
다른 예제와 마찬가지로 필요한 CodeSnippet 파일을 HTML 문서에서 로드한다.<br>
browser.js가 로드되면 따로 실행하지 않아도, ne.util.browser 객체의 속성으로 현재 브라우저의 정보가 자동으로 세팅되고 이 값들을 이용하여 브라우저 별로 필요한 처리를 할 수 있다.<br>
````javascript
var browser = ne.util.browser,
    sayBrowserName = function(name) {
	alert('You use ' + name + 'browser.');
    };

if (browser.msie) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Internet Explorer');
} else if (browser.chrome) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Chrome');
} else if (browser.firefox) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'FireFox');
} else if (browser.safari) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Safari');
} else if (browser.others) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Unknown');
}
````
브라우저 버전 별로 다른 처리가 필요한 경우라면 version 속성을 사용할 수 있다.<br>
````javascript
var browser = ne.util.browser;
if (browser.msie) {
   if(browser.version < 8) {
       alert('plz, upgrade your browser');
   } else {
       ...
   }
}
````
<br><br>
## 타입 체크하기
CodeSnippet은 데이터의 타입을 확인할 수 있는 메서드들을 제공한다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- type 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../collection.js"></script>
<script type="text/javascript" scr="../...path.../type.js"></script>
...
```
다른 예제와 마찬가지로 필요한 CodeSnippet 파일을 HTML 문서에서 로드한다.<br>
타입 체크 메소드의 이름은 모두 접두어 "is"와 "데이터 타입"으로 조합되어 있다.<br>
예를 들어 숫자형 데이터인지 판별하는 메소드는  "is"와 "Number"가 조합된 형태로 ne.util.isNumber(var) 형식으로 사용하면 된다.<br>
```javascript
var exam = 'fe';

ne.util.isString(exam);          // true
ne.util.isNumber(exam);          // false
ne.util.isExisty(exam);          // false
```
이 외에도 isArray, isObject, isFunction 등등 다양한 타입체크 메소드들을 제공한다.<br>
자세한 내용은 관련 [\[API 문서\]](https://github.nhnent.com/pages/fe/share-code-snippet/index.html)를 참고하기 바란다.<br>

<br><br>
## 문자열 다루기
CodeSnippet에서는 문자열을 태그로, 태그를 문자열로 전환하는 기능을 제공한다.
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- string 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../string.js"></script>
...
```
다른 예제와 마찬가지로 필요한 CodeSnippet 파일을 HTML 문서에서 로드한다.<br>
현재 string 모듈은 문자열에 태그가 포함되어 있을경우, 태그를 그대로 표시해 줄 수 있는 코드값으로 치환하고, 반대로의 치환도 가능하다.<br>

````javascript
var htmlEntityString = "&lt;div&gt;A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;&lt;/div&gt;";
var result = ne.util.decodeHTMLEntity(htmlEntityString); 
// "<div>FE devleopment Team <b>CodeSnippet</b></div>";

var htmlEntityString = "<div>FE devleopment Team <b>CodeSnippet</b></div>";
var result = ne.util.encodeHTMLEntity(htmlEntityString); 
// "&lt;div&gt;A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;&lt;/div&gt;"

````

<br><br>
## 배열 다루기
CodeSnippet에서는 배열 및 유사 배열을 다룰 수 있는 메서드들을 제공한다.
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- collection 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../type.js"></script>
<script type="text/javascript" scr="../...path.../object.js"></script>
<script type="text/javascript" scr="../...path.../collection.js"></script>
...
```
가장 많이 사용되는 메서드로 forEach를 이용하면 배열 및 객체를 순회할 수 있다.<br>
유사 배열의 경우, 순회하기 전에 배열로 변환이 필요하다.<br>
```javascript
// 일반 배열 순회
var sum = 0;
forEach([1,2,3], function(value){
    sum += value;
});

// 일반 객체 순회
var sum = 0,
    obj = {
        apple: 100,
        orange: 200,
        graph: 500,
        ....
    };
forEach(obj, function(value){
    sum += value;
});

// 유사 배열 순회
function sum(){
    //arguments(유사 배열)를 배열로 변환
    var factors = Array.prototype.slice.call(arguments);    
    forEach(factors, function(value, index){
        ......
    });
}
```

reduce를 이용하면 연산 결과를 누적할 수 있다.<br>
첫번째 인자는 명령을 수행할 배열, 두번째 인자는 이전 연산 결과와 다음 배열 요소를 파마리터로 갖는 함수를 넣어준다.<br>
````javascript
var nArr,
    i;
for(nArr = [], i = 0; i < 100; i++) {
	nArr.push(i);
}
ne.util.reduce(nArr, function(stored, value) {
	if(value && (value % 3 === 0)) {
    	return stored + value;
    } 
    return stored;          // 1683;
});
````

toArray를 이용하면 유사배열을 쉽게 배열로 변환할 수 있다.<br>
````javascript
var result,
    similarArray = {
        0: 'one',
        1: 'two',
        2: 'three',
        3: 'four'
    };
result = ne.util.toArray(similarArray);          // ['one', 'two', 'three', 'four'];
````

filter를 이용하면 조건에 맞는 요소로만 추출된 부분 집합을 얻을 수 있다.<br>
첫 번째 인자에 배열과 유사 배열을 모두 사용할 수 있으며, 두 번째 인자에 조건 비교를 수행할 함수를 넣는다.<br>
```javascript
var original = [100, 111, 23, 99, 101, 203, 1, 50];
ne.util.filter(original, function(value) {
    return value > 100;          // [111, 101, 203];
});
```

map을 이용하면 연산을 통해 변경된 값으로 구성된 집합을 얻을 수 있다.<br>
filter와 마찬가지로 첫 번째 인자에 배열과 유사 배열을 모두 사용할 수 있으며, 두 번째 인자에 조건 비교를 수행할 함수를 넣는다.<br>
````javascript
var placeCode = {
    '100': 'INTERENCE',
    '200': 'HELP DESK',
    '300': 'RESTAURANT',
    '400': 'LOCKER ROOM',
    '500': 'CAFE'
};
ne.util.map([100, 200, 300, 400, 500], function(value) {
    return placeCode[value];          // ["INTERENCE", "HELP DESK", "RESTAURANT", "LOCKER ROOM", "CAFE"];
});
````

<br><br>
## 객체 확장하기
CodeSnippet은 extend를 이용하여 객체를 확장하는 기능을 제공한다.<br>
extend는 FE CodeSnippet과 FE Component에서도 자주 사용되는 기본적인 기능이다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- object 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../type.js"></script>
<script type="text/javascript" scr="../...path.../object.js"></script>
...
```

extend로 객체를 확장할 때에는 첫 번째 인자에 확장할 대상을 그리고 두 번째 인자는 확장할 값들을 넣어주면 된다.<br>
````javascript
var def = {
    a: 10000,
    b: 20000,
    c: 30000
};
ne.util.extend(def, {
    d: 40000,
    e: 50000,
    f: 60000
});          // {a: 10000, b: 20000, c: 30000, d: 40000, e: 50000}
````

실제 코드 내에서는 CustomEvent mixin과, defineClass에서 static 속성들을 생성할 때 사용되는 것을 볼 수 있다.<br>
````javascript
// CustomEvent mixin
...
CustomEvents.mixin = function(func) {
        ne.util.extend(func.prototype, CustomEvents.prototype);
};
...

// defineClass static
...
if (props.hasOwnProperty('static')) {
	ne.util.extend(obj, props.static);
	delete props.static;
}
...
````


<br><br>
## 사용자 이벤트(CustomEvent) 사용하기
CodeSnippet를 이용하여 사용자 이벤트를 처리할 수 있는 두 가지 방법에 대해 설명한다.<br>
어느 방법을 사용하든 우선 필요한 CodeSnippet 파일을 HTML 문서에서 로드한다.<br>
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- customEvent 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../type.js"></script>
<script type="text/javascript" scr="../...path.../object.js"></script>
<script type="text/javascript" scr="../...path.../collection.js"></script>
<script type="text/javascript" scr="../...path.../customEvent.js"></script>
...
```

### 믹스인으로 처리하기
사용자 이벤트가 필요한 객체와 사용자 이벤트를 직접 믹스인하는 방법으로, 이렇게 믹스인된 객체는 인스턴스를 통해 필요한 이벤트를 발생시킬 수 있다.<br>
````javascript
var Model = ne.util.defineClass({
    init: function() {
        this.status = 'stop';
    },

    run: function() {
        this.status = 'run';
    },

    getStatus: function() {
       return this.status;
    }
});
ne.util.CustomEvents.mixin(Model);
```

````javascript
var m = new Model();         // 인스턴스 생성

m.on('run', m.run);          // 사용자 이벤트 attach
m.fire('run');               // 사용자 이벤트 발생 (이벤트 핸들러 실행)
m.getStatus();               // run
````

### 내부 요소로 처리하기
다른 방법은 사용자 이벤트 객체를 대상 객체의 내부 요소로 할당하여 이벤트를 처리하는 방법이다.<br>
init에서 이벤트 객체를 생성하여 내부 요소로 할당하면 해당 요소를 통해 event를 통해 이벤트를 발생시킬 수 있다.<br>
````javascript
var Model = ne.util.defineClass({
    init: function() {
        this.status = 'stop';
        this.event = new ne.util.CustomEvents();          // 이벤트 객체를 생성하여 내부 요소로 할당
    },

    run: function() {
        this.status = 'run';
    },

    getStatus: function() {
        return this.status;
    }
});
```

````javascript
var m = new Model();             // 인스턴스 생성

m.event.on('run', m.run, m);     // event(내부 요소)를 통해 사용자 이벤트 attach
m.event.fire('run');             // event(내부 요소)를 통해 사용자 이벤트 발생 (이벤트 핸들러 실행)
m.getStatus();                   // run
````




<여기부터 다시




각 경우에 맞게 사용할수 있다.<br>
또한 사용자 이벤트 발생 결과에 따라 다른 처리가 필요할때 invoke를 통해 이벤트를 발생시키고, 결과를 반환 받을수있다.<br>
동일하게 바로위의 이벤트를 내부요소로 갖는 Model을 생성하고 이벤트를 건다.
````javascript
var Model = ne.util.defineClass({
    init: function() {
        this.status = 'stop';
        this.event = new ne.util.CustomEvents();
    },
    ready: function() {
        return false;
    },
    run: function() {
        this.status = 'ready';
    },
    ...
});

var m = new Model();
m.event.on('ready', m.ready, m);
````

invoke를 통해 이벤트를 발생시킨다.<br>
반환되는 결과값이 참일경우 run을 실행시킨다.
````
if(m.event.invoke('ready')) {
    m.run();
}
````

<br><br>
## 열거타입(Enum) 사용하기
CodeSnippet은 열거타입과 관련한 모듈들을 제공한다.
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- enum 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../type.js"></script>
<script type="text/javascript" scr="../...path.../collection.js"></script>
<script type="text/javascript" scr="../...path.../enum.js"></script>
...
```

enum은 각기 다른 의미를 갖는 숫자의 나열을 가독성있게 표현할수 있다.<br>
아래는 에러타입들을 enum을 이용하여 사용하는 예제이다.<br>
Enum객체에 각 에러코드를 순차적으로 넣어 ERRORCODE를 생성한다.
````javascript
var ERRORCODE = new ne.util.Enum([
	'TYPE',
    'VALUE',
    'OPERATION',
    'MEMORY',
    'STATE'
]);

...
```

에러를 출력해주는 printError함수를 추가한다.<br>
타입이 다를 경우 타입 에러를 출력하는 함수를 생성한다.
````javascript
function printError(code) {
    switch(ERRORCODE.TYPE) {
        case 0: 
            alert('타입에러!');
            break;
        case 1:
            alert('유효한 값이 아닙니다.');
            break;
        case 2:
            alert('유효하지 않은 호출입니다.');
            break;
        case 3:
            alert('메모리가 부족합니다.');
            break;
        case 4:
            alert('상태에러!');
            break;
        default:
            alert('알수없는 에러.');
            break;
    }
}
function setObject(obj) {
	if(typeof obj !== 'object') {
    	// 타입 에러를 발새시킨다.
    	printError(ERRORCODE.TYPE);
    }
}
setObject('fe');
//
```

타입에러를 알리는 알림창이 노출된다.


<br><br>
## 해시맵(HashMap) 사용하기
CodeSnippet은 해시데이터를 설정하고 관리할 수 있는 해시맵을 제공한다.
```html
...
<!-- CodeSnippet 전체를 사용할 경우 -->
<script type="text/javascript" scr="../...path.../code-snippet.js"></script>

<!-- hashMap 모듈만 선택적으로 사용할 경우 -->
<script type="text/javascript" scr="../...path.../type.js"></script>
<script type="text/javascript" scr="../...path.../collection.js"></script>
<script type="text/javascript" scr="../...path.../hashMap.js"></script>
...
```
역시 선택적인 방법으로 해시맵을 불러온 후, 해시데이터를 생성한다.<br>
아래와 같이 해시맵에 들어갈 데이터를 준비한다.<br>

````javascript
var data = [{
	value: 'apple', 
	type: 'fruit'
}, {
	value: 'mercedes',
    type: 'car'
}, {
	value: 'truck',
    type: 'car'
}, {
	value: 'lemonade',
    type: 'beverage'
}, {
	value: 'coke',
    type: 'beverage'
}];
```

해시맵을 생성한다.
````javascript
var i = 0,
len = data.length,
cell,
type;

// 해시 생성
var food = new ne.util.HashMap();

for(; i < len; i++) {
	cell = data[i];
	type = food.get(cell.type);
    
    // 이미 존재하면 추가, 아니면 새로 생성한다.
	if(food.has(cell.type)) {
    	type.push(cell.value);
    } else {
    	food.set(cell.type, [cell.value]);
    }
    
}
```

위와 같이 생성하면 아래와 같은 해시맵을 얻을 수 있다.

```javascript
>> food
=> {length: 3, åfruit: ['apple'], åcar: ['mercedes', 'truck'], åbeverage: ['lemonade', 'coke'] }}
```

조건에 맞는 해시데이터를 삭제하기 위해선 해시맵의 each를 사용할 수 있다.<br>
해시의 each에 인자로 조건문에 따라 해당값을 삭제하는 함수를 넣어준다.

````javascript
food.each(function(value, key) {
	if(key === delType) {
    	food.remove(key);
    }
});
````

위의 해시의 each가 수행되면 아래와 같은 결과 값을 얻을 수 있다.
```javascript
>> food
=> {length: 2, åcar: ['mercedes', 'truck'], åbeverage: ['lemonade', 'coke'] }}
```

