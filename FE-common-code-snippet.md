## FE common code snippet
* Common code snippets 이란, **공통으로 사용하는 코드 조각**을 모아둔 것을 정의
* 아래와 같은 종류의 FE common code snippet이 존재하며 지속적인 추가 및 수정이 이루어 짐
* FE에서 배포하는 모든 컴포넌트 및 Application은 **가독성과 중복코드 방지**등을 위해 FE common code snippet을 사용함
* 기본적인 네임스페이스는 **ne.util**을 사용함
<br>

|파일명|설명|비고|
|----|-----------|------|
|inheritance.js|간단한 상속 코드 (Nicholas C. Zakas, YUI Library)| - 부모 생성자를 명시적으로 호출해야 한다.<br />- 자식 프로토타입 메서드를 구현하기 전에 상속받아야 한다. |
|browser.js|브라우저 종류, 버전을 검출하는 모듈| |
|customEvent.js| 커스텀이벤트 기능을 추가/제거 및 발생시킬수 있게 하는 커스텀이벤트. 믹스인 방법과 내부객체로 저장하여 사용할수 있다. | |
|type.js| 변수의 타입 체크 모듈 | |
|object.js| 객체 자체를 다루는 모듈 (extend, stamp ...) | |
|func.js| 함수 처리 모듈 (bind ...) | |
|collection.js| 콜렉션을 처리할 수 있는 유틸성 함수들의 모음이다. (forEach, map, reduce ...) | |
|enum.js| 임의의 값으로 중복되지 않는 값을 갖는 상수의 목록을 만든다. | -IE8이하를 제외한 모던브라우저에서는 한번 결정된 값은 추후 변경될 수 없다. |
|string.js| decodeHTMLEntity및, encodeHTMLEntity등의 문자열 조작 모듈을 제공한다. | |
|window.js| 윈도우 팝업등의 window객체와 관련된 모듈들을 제공한다. | -IE11에서 POST를 사용해 팝업에 값을 전달할 땐 꼭 postDataBridgeUrl을 설정해야 한다<br> - 다른 도메인을 팝업으로 띄울 경우 보안 문제로 팝업 컨트롤 기능을 사용할 수 없다. |
|defineClass.js| 클래스를 정의 및 상속할수 있는 모듈들을 제공한다. | |
|hashMap.js| 해시맵 기능을 제공한다. | |

## Code-Snippet 사용법
* repository: https://github.nhnent.com/FE/Share-CodeSnippet
* full version: https://github.nhnent.com/FE/Share-CodeSnippet/tree/dist
* Common code snippets은 빌드된 파일을 전체로 사용할수 있고
* master branch에서 필요한 코드만 복사하여 사용가능
* Common code snippets으로 사용하는 파일 명은 common.js를 권장
* 부분적으로 사용시엔 **의존성을 확인**하여 추출하여 사용
* FE개발팀 Component와 병행사용시, **FE Component의 core**버전과 full version 사용을 권장

## Code-Snippet 사용예제

#### 클래스를 정의하여 객체를 생성하는 예제

* ne.util.defineClass를 사용하여 Klass 클래스를 정의한다

````javascript
var Klass = ne.util.defineClass({
    init: function(name) {
    	this.name = name;
        Klass.count++;
    },
    print: function() {
    	console.log(this.name);
    },
    static: {
        count: 0,
        getCount: function() {
            return Parent.count;
        }
    }
});
````
* Klass를 통해 인스턴스를 생성한다.

````javascript

var klass = new Klass('klass');
klass.print();

// => 'klass'

````

#### 상속 구현 예제

* 부모 클래스를 정의한다.

````javascript
var Parent = ne.util.defineClass({
    print: function() {
        console.log(this.name);
    }
});
````

* 부모클래스 Parent를 상속받은 자식클래스를 정의한다.

````javascript
var Child = ne.util.defineClass(Parent, {
   init: function(name) {
       this.name = name;
   }
});

````

* 자식클래스를 Constructor로 가지는 child를 생성한다.


````javascript
var child = new Child('fe');
child.print(); // 부모클래스에서 상속받은 print를 사용
// => 'fe'
````

#### 브라우저 구분 예제

* 사용하는 브라우저를 알려주는 예제

````javascript
var sayBrowserName = function(name) {
	alert('You use ' + name + 'browser.');
};
if (ne.util.browser.msie) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Internet Explorer');
}
if (ne.util.browser.chrome) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Chrome');
}
if (ne.util.browser.firefox) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'FireFox');
}
if (ne.util.browser.safari) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Safari');
}
if (ne.util.browser.others) {
	sayBrowserName = ne.util.bind(sayBrowserName, null, 'Unknown');
}
````

#### 컬렉션타입(배열, 또는 유사배열) 예제

* 컬렉션타입(배열, 또는 유사배열)객체를 순회하며 값을 더한다.

````javascript

// forEachArray
var sum = 0;
ne.util.forEachArray([1,2,3], function(value){
     sum += value;
});

// => sum == 6

var sum = 0;

// forEachOwnProperties
ne.util.forEachOwnProperties({a:1,b:2,c:3}, function(value){
     sum += value;
});

// => sum == 6

// forEach
ne.util.forEach([1,2,3], function(value){
     sum += value;
});

// => sum == 6
````

* 컬렉션타입 객체를 새로운 값으로 매핑한 객체를 생성한다.

````javascript
// map
ne.util.map([0,1,2,3], function(value) {
    return value + 1;
});

// => [1,2,3,4];
````

* 각 연산을 누적할수 있도록 컬렉션을 재귀적으로 순환하여 최종 결과값을 반환한다.

````javascript
// reduce
ne.util.reduce([0,1,2,3], function(stored, value) {
     return stored + value;
});

// => 6;
````

* 유사배열을, 배열로 전환한다.

````javascript
// toArray
var result = ne.util.toArray({
   0: 'one',
   1: 'two',
   2: 'three',
   3: 'four',
   length: 4
});

// => ['one', 'two', 'three', 'four'];

````

* 리턴값이 참인 결과 값들을 묶어 새로운 배열을 만들어 반환한다.

````javascript
// filter
ne.util.filter([0,1,2,3], function(value) {
    return (value % 2 === 0);
});

// => [0, 2];

ne.util.filter({a : 1, b: 2, c: 3}, function(value) {
    return (value % 2 !== 0);
});

// => {a: 1, c: 3};
````

* 배열에 값이 존재하는지 비교하여, 그 위치(인덱스)를 반환한다.

````javascript
// inArray
ne.util.inArray('one', ['one', 'two', 'three', 'four']);
// => return 0

ne.util.inArray('one', ['one', 'two', 'three', 'four'], 3);
// => return -1

````
**customEvent.js**

* 사용자이벤트를 대상 객체에 믹스인하여 사용한다. 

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

var m = new Model();
m.on('run', m.run);
m.fire('run');
m.getStatus();
// => run
````

* 사용자이벤트 객체를 Has a관계로 포함하여, 이벤트를 등록하여 발생시킨다.
````javascript
var Model = ne.util.defineClass({
    init: function() {
        this.status = 'stop';
        this.event = new ne.util.CustomEvents();
    },
    run: function() {
        this.status = 'run';
    },
    getStatus: function() {
        return this.status;
    }
});

var m = new Model();
m.event.on('run', m.run, m);
m.event.fire('run');
m.getStatus();
// => run
````

* invoke로 이벤트 결과를 받아 결과에 따른 처리가 가능한다.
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
    getStatus: function() {
        return this.status;
    }
});

var m = new Model();
m.event.on('ready', m.ready, m);

if(m.event.invoke('ready')) {
    m.run();
}

m.getStatus();
// => 'stop'
````

* on, off를 통해 이벤트를 등록하고 해지할수 있다.

````javascript

var Model = ne.util.defineClass({
    init: function() {
        this.count = 0;
    },
    incre: function() {
        this.count += 1;
    },
    print: function() {
        console.log(this.count);
    }
});
ne.util.CustomEvents.mixin(Model);

var m = new Model();
m.on('incre', m.incre);
m.fire('incre');
m.print();
// => 1

m.off();
m.fire('incre');
m.print();
// => 1
````
**type.js**

````javascript

* 자바스크립트 타입들을 

//# isExisty

var obj = {a: {b: {c: 1}}};
// a 가 존재하는지 확인한다(존재함, true반환)
ne.util.isExisty(a);
// => true

// a 에 속성 b 가 존재하는지 확인한다.(존재함, true반환)
ne.util.isExisty(a, 'b');
// => true

// a 의 속성 b에 c가 존재하는지 확인한다.(존재함, true반환)
ne.util.isExisty(a, 'b.c');
// => true

// a 의 속성 b에 d가 존재하는지 확인한다.(존재하지 않음, false반환)
ne.util.isExisty(a, 'b.d');
// => false

//#isUndefined
var a, b = 10;
ne.util.isUndefined(a);
// => true
ne.util.isUndefined(b);
// => false

//#isNull
var a, b = 10, c = null;
ne.util.isNull(a);
// => false
ne.util.isNull(b);
// => false
ne.util.isNull(c);
// => true

//#isTruthy
var a, b = 10, c = true;
ne.util.isTruthy(a);
// => false
ne.util.isTruthy(b);
// => true
ne.util.isTruthy(c);
// => true

//#isFalsy
var a, b = 10, c = true;
ne.util.isFalsy(a);
// => true
ne.util.isFalsy(b);
// => false
ne.util.isFalsy(c);
// => false

//#isArguments
(function() {
  o1 = arguments;
})();
ne.util.isArguments(o1);
// => true
ne.util.isArguments(o2);
// => false

//#isArray
var o1 = new Array(3), o2 = [], o3 = 'arr';
ne.util.isArray(o1);
// => true
ne.util.isArray(o2);
// => true
ne.util.isArray(o3);
// => false

// #isObject
var o1 = new Object(),
     o2 = {},
     o3 = 'object';
ne.util.isObject(o1);
// => true
ne.util.isObject(o2);
// => true
ne.util.isObject(o3);
// => false

//#isFunction
var o1 = function() {},
     o2 = {},
     o3 = 1004;
ne.util.isFunction(o1);
// => true
ne.util.isFunction(o2);
// => false
ne.util.isFunction(o3);
// => false

//#isNumber
var o1 = 1004,
     o2 = [],
     o3 = 'number';
ne.util.isNumber(o1);
// => true
ne.util.isNumber(o2);
// => false
ne.util.isNumber(o3);
// => false

//#isString
var o1 = 'string', 
     o2 = {},
     o3 = 1004;
ne.util.isString(o1);
// => true
ne.util.isString(o2);
// => false
ne.util.isString(o3);
// => false

//#isBoolean
var o1 = true,
     o2 = false,
     o3 = 0;
ne.util.isBoolean(o1);
// => true
ne.util.isBoolean(o2);
// => true
ne.util.isBoolean(o3);
// => false

//#isHTMLNode
var o1 = document.createElement('div'),
     o2 = document.crerateTextNode('Heal the world'),
     o3 = {};
ne.util.isHTMLNode(o1);
// => true
ne.util.isHTMLNode(o2);
// => true
ne.util.isHTMLNode(o3);
// => false

//#isHTMLTag
var o1 = document.createElement('div'),
     o2 = document.crerateTextNode('Heal the world'),
     o3 = {};
ne.util.isHTMLTag(o1);
// => true
ne.util.isHTMLTag(o2);
// => false
ne.util.isHTMLTag(o3);
// => false

//#isEmpty
var o1 = {},
     o2 = [],
     o3 = { a: 1 };
ne.util.isEmpty(o1);
// => true
ne.util.isEmpty(o2);
// => true
ne.util.isEmpty(o3);
// => false

//#isNotEmpty
var o1 = {},
     o2 = [],
     o3 = { a: 1 };
ne.util.isNotEmpty(o1);
// => false
ne.util.isNotEmpty(o2);
// => false
ne.util.isNotEmpty(o3);
// => true
````

**func.js**

````javascript
var a = {
     word: 'hello'
};
var b = function() {
     return this.word;
};
var curried = ne.util.bind(b, a);
// => 'hello'
````

**objcet.js**

````javascript
//# extend

var target = {
     firstName: 'MinHyeong',
     lastName: 'Kang'
};
var source = {
     lastName: 'Kim',
     middleName: '-',
     myprop: {
          test: 'good',
          testFunc: function(x) {
               return x + 2;
          }
     }
};
ne.util.extend(target, source);
console.log(target.lastName);
// => 'Kim'

//#stamp
var myFn = function() {};

var myObj = {};

ne.util.stamp(myFn);
// => 1
ne.util.stamp(myObj);
// => 2

//#hasStamp
var myFn = function() {};
ne.util.stamp(myFn);
ne.util.hasStamp(myFn);
// => true

//#keys
ne.util.keys({'key1': 1, 'key2': 2});
// => ['key1', 'key2'];

//#compareJSON 
var objA = {url: "http://119.205.249.132/ac", st: 1, r_lt: 1, r_enc: "UTF-8", q_enc: "UTF-8"},
     objB = {url: "http://120.120.266.1/", st: 11, r_lt: 2, r_enc: "UTF-8", q_enc: "UTF-8"};
     objC = {a: 100, b: [1,2,3], dt: {age: 12}},
     objD = {a: 100, b: [1,2,3], dt: {age: 12}};
ne.util.compareJSON(objA, objB);
// => false
ne.util.compareJSON(objC, objD);
// => true
````

**enum.js**

````javascript

var inst = new Enum();
inst.set('CONST1', 'CONST2');
inst.set('CONST3', 'CONST4');
inst.CONST === inst.CONST2;
// => false
inst.CONST3 === inst.CONST4);
// => false
````

**hashMap.js**

````javascript

var hash = new ne.util.HashMap();
hash.set('key1', 'value1');
hash.set({
     'key2', 'value2',
     'key3', 'value3'
});
hash.remove('key3');
// => 'value3'
hash.length
// => 2
````

**string.js**

````javascript
var htmlEntityString = "A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;";
var result = decodeHTMLEntity(htmlEntityString); 
// => "A 'quote' is <b>bold</b>";

var htmlEntityString = "<script> alert('test');</script><a href='test'>";
var result = encodeHTMLEntity(htmlEntityString); 
// => "&lt;script&gt; alert(&#39;test&#39;);&lt;/script&gt;&lt;a href=&#39;test&#39;&gt;"
````
