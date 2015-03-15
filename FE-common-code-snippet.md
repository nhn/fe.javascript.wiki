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
* 전체 CodeSnippet 사용시
	* repository: https://github.nhnent.com/FE/Share-CodeSnippet
	* [[master branch]](https://github.nhnent.com/FE/Share-CodeSnippet)에서 code-snippet.js 또는 code-snippet.min.js을 다운로드 받아 사용
	* bower를 통한 내려받기 가능(bower install "git+http://3c672057a1ac16c4e6f1baaba73e24d5270ef453:x-oauth-basic@github.nhnent.com/fe/share-code-snippet.git#1.0.0")
	* 혼란을 줄이기위해 파일명(code-snippet.js 또는 code-snippet.min.js)은 그대로 사용하기를 권장
* 부분적으로 사용시
	* 각 모듈에 명시된 **의존성을 확인**하여 필요 모듈을 함께 복사해서 사용
    * 가급적이면 유지보수 등의 관리를 위하여 빌드된 버전 사용을 권장
* 기본적인 네임스페이스는 ne.util을 사용 (네임스페이스는 서비스의 성격에 따라 재정의하여 사용할 수 있습니다.)
* 정확한 사용법은 아래 사용예제를 참고

## Code-Snippet 사용예제

#### 클래스 정의 및 객체생성 예제

* ne.util.defineClass를 사용하여 Klass 클래스를 정의한다.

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

* 사용하는 브라우저를 체크한다.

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

* 키값을 가진 배열을, 해당 값을 맵핑시켜 반환한다.

````javascript
// map
var placeCode = {
	'100': 'INTERENCE',
    '200': 'HELP DESK',
    '300': 'RESTAURANT',
    '400': 'LOCKER ROOM',
    '500': 'CAFE'
};
ne.util.map([100, 200, 300, 400, 500], function(value) {
    return placeCode[value];
});

// => ["INTERENCE", "HELP DESK", "RESTAURANT", "LOCKER ROOM", "CAFE"];
````

* 3의 배수를 더하여 반환한다.

````javascript
// reduce
var nArr,
i;
for(nArr = [], i = 0; i < 100; i++) {
	nArr.push(i);
}
ne.util.reduce(nArr, function(stored, value) {
	if(value && (value % 3 === 0)) {
    	return stored + value;
    } 
    return stored;
});

// => 1683;
````

* 유사배열을 배열로 전환한다.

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

* 100이 넘는 숫자만 묶어서 반환한다.

````javascript
// filter
var nArry = [100, 111, 23, 99, 101, 203, 1, 50];
ne.util.filter(arr, function(value) {
	return value > 100;
});

// => [111, 101, 203];
````

* 배열에 값이 존재하는지 비교하여, 그 값을 제거한다.

````javascript
// inArray
var nArr = [100, 200, 300, 400, 500],
pluckNum = 300;
if(ne.util.inArray(pluckNum, nArr) !== 1) {
	nArr = ne.util.filter(nArr, function(value) {
		return value !== pluckNum;
    });
};

// => [100, 200, 400, 500];

````

#### 사용자이벤트 적용 예제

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

* 사용자이벤트 객체를 내부 요소로 할당하여, 이벤트를 등록하여 발생시킨다.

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

* 이벤트 발생 결과에 따라 사용자 이벤트 발생시킨다.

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

* 사용자 이벤트를 등록/해제한다.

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

* 단발(한번 실행 후, 제거됨) 이벤트를 등록하고 실행한다.

````javascript
// once를 사용하여 등록하면, 한번 실행후 자동 해제된다.
m.once('jump', function() {
	this.count += 10;
});

// jump를 실행하면, 발생한다.
m.fire('jump');
m.print();
// => 11;

// jump를 실행해도, 발생하지 않는다.
m.fire('jump');
m.print();
// => 11



````

#### 타입체크 예제

모든 타입체크는 접두어가 is로 시작되며, 타입명을 붙여 실행한다.

* 좌석이 존재여부를 체크하여 가격 반환한다.

````javascript

var seats = {
	a: [1, 2, 3],
    b: [1, 2, 3]
};

var price = {
	a: 210000,
    b: 130000
}

function getTicket(type) {
	if(ne.util.isExisty(seats, type)) {
    	return price[type];
	} else {
    	return 'No available Seat';
    }
}

getTicket('a');
// => 210000
getTicket('r');
// => 'No available Seat'

````

#### 객체를 확장하는 예제

* extend를 사용하여 def 객체를 확장한다.
* extend는 snippets내부에서도 자주 등장한다.

````javascript
//# extend

var def = {
	a: 10000,
    b: 20000,
    c: 30000
};
ne.util.extend(def, {
	d: 40000,
    e: 50000,
    f: 60000
});
// => {a: 10000, b: 20000, c: 30000, d: 40000, e: 50000}
````

* 커스텀 이벤트 믹스인에 사용한다.

````javascript
CustomEvents.mixin = function(func) {
        ne.util.extend(func.prototype, CustomEvents.prototype);
};
````

* defineClass에서 static 속성들 생성한다.


````javascript
....중략

if (props.hasOwnProperty('static')) {
	ne.util.extend(obj, props.static);
	delete props.static;
}

....중략

````

#### 열거타입(enum) 사용

* 에러타입을 열거타입으로 생성하여 사용한다.

````javascript
var ERRORCODE = new Enum([
	'TYPE',
    'VALUE',
    'OPERATION',
    'MEMORY',
    'STATE'
]);

......중략


function setObject(obj) {
	if(typeof obj !== 'object') {
    	// 타입 에러를 발새시킨다.
    	printError(ERRORCODE.TYPE);
    }
}



````

#### 해시맵(hashMap) 사용예제 

* 해시데이터 생성 예제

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
}],
i = 0,
len,
cell,
type;

// 해시 생성
var food = new ne.util.HashMap();

for(len = data.length; i < len; i++) {

	cell = data[i];
	type = food.get(cell.type);
    
    // 이미 존재하는 해시 값이면 추가, 아니면 새로 해시값을 추가한다.
	if(food.has(cell.type)) {
    	type.push(cell.value);
    } else {
    	food.set(cell.type, [cell.value]);
    }
    
}

// food
// HashMap {length: 3, åfruit: ['apple'], åcar: ['mercedes', 'truck'], åbeverage: ['lemonade', 'coke'] }}


````

* 해시데이터를 순환하여 조건에 맞는 데이터를 삭제하는 예제

````javascript

var delType = 'fruit';
// 순환하여 삭제
food.each(function(value, key) {
	if(key === delType) {
    	food.remove(key);
    }
});

// food
// HashMap {length: 2, åcar: ['mercedes', 'truck'], åbeverage: ['lemonade', 'coke'] }}


````

#### 문자열 처리 예제

* 문자열 -> 태그로 전환 예제

````javascript
var htmlEntityString = "&lt;div&gt;A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;&lt;/div&gt;";
var result = ne.util.decodeHTMLEntity(htmlEntityString); 
// => "<div>FE devleopment Team <b>CodeSnippet</b></div>";
````

* 태그 -> 문자열로 변환 예제

````javascript
var htmlEntityString = "<div>FE devleopment Team <b>CodeSnippet</b></div>";
var result = ne.util.encodeHTMLEntity(htmlEntityString); 
// => "&lt;div&gt;A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;&lt;/div&gt;"
````
