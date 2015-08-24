# Weekly Magazine
* [Javascript Weekly] [Issue 246 — August 21, 2015](http://javascriptweekly.com/issues/246)
* [HTML5 Weekly] [Issue 202 — August 19, 2015](http://html5weekly.com/issues/202)
* [Node Weekly] [Issue 100 - August 20, 2015](http://nodeweekly.com/issues/100)

<br>
# Weekly Pick!
### 내가 개발한 코드는 안전한가? - JS의 흔한 10가지 실수

> 원문<br>
http://www.toptal.com/javascript/10-most-common-javascript-mistakes

<br><br>

# 서론 #

오늘날 JavaScript (이하 JS)는 모던 웹 어플리케이션을 개발에 사용하는 주 언어중 하나로 자리잡았다. 특히 지난 몇년 간 JS는 SPA 개발, 그래픽, 애니메이션 심지어 서버 사이드 플랫폼에서도 사용할 수 있게 되었다. 이제는 모던 웹 어플리케이션을 구현을 위한 필수 주요 스킬이 된 것이다.

언뜻 보기에 JS는 간단해 보인다. 실제로도 웹 페이지의 간단한 어느 한 부분의 기능을 개발할때는 JS를 처음 접하는 개발자라도 직관적으로 쉽게 개발할 수 있지만 실제로 JS는 생각보다 미묘하고 복잡하다.

이 글에서는 JS를 개발할 때 일반적으로 많이 하는 실수 10가지에 대해서 다룬다. JS를 잘 다루는 개발자가 되기 위해서는 이 실수들의 원인과 해결책을 잘 알고 개발단계에서 주의하는 습관을 들이는 것이 중요하다.

## 1\. 잘못된 this 참조 #

JS의 사용 범위가 넓어지고, 규모가 커지면서 디자인 패턴의 도입으로 결과물의 복잡도가 증가했다. 그러면서 어떤 함수 또는 메서드의 “this가 무엇을 가르키는지”에 대한 혼동이 실수를 만들어내는 원인 중 하나가 되었다.

다음의 예제를 보자.

```js
Game.prototype.restart = function () {
  this.clearLocalStorage();
  this.timer = setTimeout(function() {
    this.clearBoard();    // “this” 가 뭐지?
  }, 0);
};
```

위의 코드를 실행하면 다음과 같은 결과를 볼 수 있다.

```js
Uncaught TypeError: undefined is not a function
```

이유는 생각보다 간단하다. setTimeout() 메서드는 첫 번째 인자에 전달된 함수의 컨텍스트(this)를 window로 지정하여 실행한다.

하지만 코드 상에 window 에는 clearBoard() 라는 메서드가 없으므로 오류가 발생하는 것이다. 그래서 일반적으로 this 컨텍스트 자체를 캐싱하여 해결하곤 한다.

```js
Game.prototype.restart = function () {
  this.clearLocalStorage();
  var self = this;   // self 변수에 this 자체를 캐싱해둔다!
  this.timer = setTimeout(function(){
    self.clearBoard();    // self를 그대로 사용하므로 문제 없음!
  }, 0);
};
```

다른 방법으로는 IE9 이상에서 지원하는 bind() 메서드를 사용하는 것이다. (이 메서드는 함수의 this를 지정할 수 있다)

```js
Game.prototype.restart = function () {
  this.clearLocalStorage();
  this.timer = setTimeout(this.reset.bind(this), 0);  // “this” 가 무엇인지 알려줌
};

Game.prototype.reset = function(){
    this.clearBoard();    // 지정된 this를 사용함!
};
```


## 2\. 블록 레벨 스코프가 없다 #

자바스크립트는 블록 레벨 스코프가 없다. 자바스크립트만의 특징이며 실수하기 쉬운 원인이다. 다음의 코드를 보자.

```js
for (var i = 0; i < 10; i++) {
  /* ... */
}
console.log(i);  // 출력이 어떻게 될까?
```

결과는 10이다. 다른 언어에서는 for구문이 블록 스코프가 되므로 문이 종료될 때 i변수를 제거하겠지만 JS는 앞서 말한대로 블록 스코프가 없다. 때문에 변수가 console.log 를 호출하는 레벨의 스코프에 남아있는 것이다.

지금 한국에서 일반적으로 적용되는 브라우저 지원범위인 IE7 ~ IE10 에서는 브라우저의 자바스크립트 모듈의 버전이 낮아 저 현상을 감안해야 한다. 하지만 IE11이상 모던 브라우저에서는 let이라는 키워드로 블록 스코프를 사용할 수 있다.

(역자 주. 브라우저 지원범위에 따른 트레이드 오프는 위의 내용 말고도 정말 많다.)

## 3\. 메모리 누수를 만드는 코드 #

메모리 누수는 개발자가 항상 주의하지 않으면 발생할 수 있는 실수이고 해결하기 매우 까다로운 이슈이다.

서비스의 성격이 페이지의 사용 상태를 오랫동안 유지해야 하는 경우 메모리 누수는 크리티컬하게 작용할 수 있으므로 꼭 신경써서 개발하는 것이 중요하다.

메모리 누수가 발생할 수 있는 상황은 많지만 그 중에 가장 많이 발생하는 상황 두 가지를 설명한다.

#### 상황1: 고립된 객체에 대한 참조

아래의 코드를 보자

```js
var theThing = null;
var replaceThing = function () {
  var priorThing = theThing;  // priorThing 에 theThing 을 캐싱함.
  var unused = function () {
    // ‘unused’  변수는 priorThing 을 참조하는 유일한 공간이다
    // 하지만 unused는 실행되지 않고 있다.
    if (priorThing) {
      console.log("hi");
    }
  };
  theThing = {
    longStr: new Array(1000000).join('*'),  // 1MB짜리 객체 생성
    someMethod: function () {
      console.log(someMessage);
    }
  };
};
setInterval(replaceThing, 1000);    // replaceThing 메서드를 1초마다 실행
```

위의 코드가 있는 페이지를 열었을 때 브라우저의 메모리 사용율이 급격히 증가하는 것을 볼 수 있다.
 
이유를 설명하면 다음과 같다.

theThing 객체는 1MB짜리 객체를 가지는 객체이다. 매 초마다 replaceThing을 호출할 때 이 객체를 priorThing 변수에 캐싱하고 있다. 코드상으로 봤을 때 priorThing을 참조하는곳은 유일하게 unused 변수 내 함수밖에 없다. 여기까지는 문제가 없다.

여기서 왜 문제가 되는지에 대해 알기 위해서는 JS를 좀 더 깊이 알아야 할 필요가 있다. JS에서는 “클로저” 를 구현하기 위한 일반적인 방법으로 각 함수들이 dictionary 스타일로 만들어진 “어휘적(사전적) 스코프”를 관리하도록 만들어져 있다.

매번 unused 함수가 만들어질때 마다 1MB 짜리 객체 priorThing 을 포함한 “어휘적 스코프”를 만들게 되고 이를 유지함에 따라 메모리의 사용량이 증가하는 것이다.

조금 더 쉽게 말하자면 unused 함수를 만들어낼 때 마다 상위 스코프의 priorThing 을 참조하므로 unused가 변수가 메모리에 존재하는 한 replaceThing 함수의 priorThing 변수를 유지하게 된다.

(역자 주. 모던 브라우저에서는 unused를 접근 불가능한 객체로 정확히 인식해 GC를 수행하기도 한다. 따라서 메모리 누수 이슈는 없지만 메모리 사용량이 많아지는 현상은 볼 수 있다)

#### 상황2: 순환참조

```js
function addClickHandler(element) {
    element.click = function onClick(e) {
        alert("Clicked the " + element.nodeName)
    }
}
```

onClick 함수는 자신 바깥의 element라는 파라미터 변수를 참조하고 있다. (element.nodeName 구문을 통해서) 이 때 순환참조가 만들어진다 element -> onClick -> element -> onClick …

만약에 웹 페이지에서 element 파라미터로 사용되었던 DOM엘리먼트가 제거되었더라도 이 순환 참조로 인해 element와 onClick 메서드가 GC되는 것을 방해한다. 메모리 누수가 발생한다.

(역자 주. IE 저 버전에서 특히 문제가 되는 내용이다)

#### 메모리 누수를 피하는 방법

자바스크립트의 메모리 관리(GC)의 주 방법은 reachability 를 판단하는 방법이다. 쉽게 말하면 최 상단의 스코프로부터 특정 객체가 참조될 수 없게된 경우 (중간에 있던 객체가 지워지거나 본인이 지워진 경우) GC의 대상이 된다는 것이다.

다음의 객체들이 root로부터 참조가 될 수 있는 (reachable)객체들이다.

- 현재 콜 스택으로부터 참조된 모든 객체
- 모든 전역 변수

정리하자면 직/간접적으로 (직접적으로는 변수의 직접적으로 사용하는 경우고 간접적인 경우는 클로저를 통한 접근이 되겠다) 접근 가능한 모든 변수들은 메모리에 남게 된다는 것이다.

브라우저에 탑재된 자바스크립트 Garbage Collector(이하 GC)들은 unreachable 한 객체들을 제거한다. 쉽게 말해 현 상황에서 root로부터 접근이 불가능한 객체들을 제거한다는 것이다.

근데 이 브라우저와 GC를 각 벤더별로 별도로 개발하고 있어 개발자를 혼란스럽게 하고 있다. 위에 설명한 예제들도 브라우저 또는 브라우저 버전별로 문제가 없는 경우도 있다.

어떤 GC는 위의 상황을 정확히 판단하여 GC를 수행하는 한편 이를 전혀 감지하지 못하는 GC도 있는 것이다. 또 아무리 GC가 발전한다고 해도 구 버전의 브라우저를 사용하는 클라이언트는 계속 이슈가 있을 수 밖에 없다.

## 4\. 동등 연산자의 혼동 #

JS는 자동으로 형 변환을 하기 때문에 편리하지만 반면에 이때문에 오작동이 일어날 소지가 있다.

```js
// 다음의 코드들은 전부 ’true’ 를 출력한다!
console.log(false == '0');
console.log(null == undefined);
console.log(" \t\r\n" == 0);
console.log('' == 0);

// 다음의 if 구문 내 코드들은 모두 실행된다!
if ({}) // ...
if ([]) // ...
```

위의 모호함을 피하기 위해 삼항 동등 연산자를 사용하는 것을 추천한다. 삼항 동등 연산자는 형 변환을 하지 않고 객체를 비교하므로 비교적 정확하게 판단할 수 있다는 장점이 있다.

한가지 특이한 결과를 보이는 객체는 바로 NaN이다. NaN은 Not a number의 약자로 특정 연산의 결과가 숫자형으로 표현될 수 없을 때 사용하는 객체이다. 이 NaN은 비교 시에 다음의 결과를 출력한다.

```js
console.log(NaN == NaN);    // false
console.log(NaN === NaN);   // false
console.log(isNaN(NaN));    // true
```

오직 window.isNaN() 메서드 만이 인자가 NaN객체인지 확인할 수 있는 안전한 방법이다.

## 5\. 잦은 DOM 조작 #

자바스크립트를 통해 DOM을 조작하는 코드는 쉽게 만들 수 있지만 그 비용은 높다는 점을 감안해야 한다.

일반적인 예로 여러 DOM 객체를 페이지 내에 추가하는 상황을 들 수 있다. DOM을 페이지에 추가하는 작업은 비용이 높다. DOM조작 코드를 최소화 하는 것이 가장 좋은 방법이지만 그렇게 하지 못할 경우 대안은 DocumentFragment 를 사용하는 방법이다.

```js
var div = document.getElementsByTagName("my_div”),
    fragment = document.createDocumentFragment(),
    e = 0,
    len = elems.length;

for (; e < len; e += 1) {
    // fragment 에 먼저 추가했다가
    fragment.appendChild(elems[e]);
}

// 페이지 내 엘리먼트에 한번에 렌더링한다.
div.appendChild(fragment.cloneNode(true));
```

## 6\. 반복문 내 잘못된 함수 사용 #

```js
var elements = document.getElementsByTagName('input');
var n = elements.length;    // 10 개의 엘리먼트가 있다고 가정한다
for (var i = 0; i < n; i++) {
    elements[i].onclick = function() {
        console.log("This is element #" + i);
    };
}
```

일반적으로 많이 하는 실수 중 하나이다. 이벤트가 할당된 어떤 엘리먼트를 클릭하더라도 “This is element #10”이라는 문구를 볼 수 있다. 같은 스코프내 변수를 공유하기 때문에 발생하는 문제다.

각 스코프 내에 새 변수를 만들어주는 것으로 해결한다.

```js
var elements = document.getElementsByTagName('input');
var n = elements.length;    // 10 개의 엘리먼트가 있다고 가정한다.
var makeHandler = function(num) {  // outer function
     return function() {   // inner function
         console.log("This is element #" + num);
     };
};
for (var i = 0; i < n; i++) {
    elements[i].onclick = makeHandler(i+1);
}
```

유명한 정적 코드 분석 도구 (jslint, eslint 등)를 사용하면 반복문 내에서 함수를 사용하는 것 자체를 경고해준다.

## 7\. 프로토타입 상속의 잘못된 사용 #

놀랍게도 많은 수의 JS개발자들도 모르는 내용이기도 하다. 다음의 예제를 보자

```js
var BaseObject = function(name) {
    if(typeof name !== "undefined") {
        this.name = name;
    } else {
        this.name = 'default'
    }
};
```

new연산자를 통해 객체를 생성할 때 name 인자를 제공하면 사용하고 아니면 ‘default’를 할당하는 예제이다.

```js
var firstObj = new BaseObject();
var secondObj = new BaseObject('unique');

console.log(firstObj.name);  // -> Results in 'default'
console.log(secondObj.name); // -> Results in 'unique'
```

여기서 다음의 코드를 실행하면 어떻게 될까

```js
delete secondObj.name;
```

다음의 결과를 볼 수 있다.

```js
console.log(secondObj.name); // -> Results in 'undefined'
```

name이 할당되지 않았다는 이야기이다. (메모리 자체에 없다는 이야기이다.)

위의 형태로 코드를 사용하고 싶을 경우JS의 “프로토타입 체인” 이라는 특성을 응용하면 가능하다.

```js
BaseObject = function (name) {
    if(typeof name !== "undefined") {
        this.name = name;
    }
};

BaseObject.prototype.name = 'default';
```

위의 코드의 결과로 BaseObject 의 프로토타입 객체는 ‘default’라는 값의 name 프로퍼티를 갖게 된다. 이 함수를 new키워드를 사용해 만들어진 “그” 객체는 자연스럽게 이 값에 접근할 수 있게 되는 것이다.

만약 만들어진 객체의 name에 값을 지정하면 “그” 객체에만 프로퍼티를 할당하게 된다 (프로토타입 객체는 건드리지 않는다) 이 상태에서 name을 읽을때는 “그” 객체에 존재하므로 프로토타입에 있는 값을 사용하지 않는 것이다.

그러므로 다음의 결과를 얻게 된다.

```js
var thirdObj = new BaseObject('unique');
console.log(thirdObj.name);  // -> Results in 'unique'

delete thirdObj.name;
console.log(thirdObj.name);  // -> Results in 'default'
```

## 8\. 인스턴스 메서드의 잘못된 참조 생성 #

간단한 객체를 만들고 인스턴스화 했다.

```js
var MyObject = function() {}

MyObject.prototype.whoAmI = function() {
    console.log(this === window ? "window" : "MyObj");
};

var obj = new MyObject();
var whoAmI = obj.whoAmI;
```

사용의 편의를 위해 전역의 whoAmI 라는 변수에 MyObject의 whoAmI 메서드를 캐싱했다.

그 다음 아래의 코드를 실행하면 다음의 결과를 볼 수 있다.

```js
obj.whoAmI();  // outputs "MyObj" (예상한대로)
whoAmI();      // outputs "window" (문제 발생!)
```

whoAmI 변수에 단순히 캐싱만 했는데 this의 참조가 바뀌어 버렸다. 이유는 다음과 같다.

루트 노드에 생성되는 객체들은 사실 window. 구문을 생략한 것이라고 봐도 된다. 따라서 var whoAmI 는 window.whoAmI 라고 봐도 되는 것이다. 때문에 별도의 처리를 하지 않은 this의 참조는 window가 된다. 이를 막기 위해서는 다음 처럼 처리한다.

```js
var MyObject = function() {}

MyObject.prototype.whoAmI = function() {
    console.log(this === window ? "window" : "MyObj");
};

var obj = new MyObject();
obj.w = obj.whoAmI;   // still in the obj namespace

obj.whoAmI();  // outputs "MyObj" (as expected)
obj.w();       // outputs "MyObj" (as expected)

Var whoAmI = obj.whoAmI.bind(obj);    // 강제로 this 컨텍스트 지정
WhoAmI()    //  “MyObj”
```

## 9\. setTimeout, setInterval 의 첫 번째 인자로 문자열 넘기기 #

문법적으로 문제가 되는 부분은 아니나 자바스크립트가 첫 번째 들어온 문자열을 파싱하여 실행가능하게 만드는 과정이 성능에 문제가 될 수 있다.

해법으로는 문자열로 넘기는 코드를 단순하게 만들거나 아예 함수 자체로 넘기는 것이다.

```js
setInterval("logTime()", 1000);
setTimeout("logMessage('" + msgValue + "')", 1000);
```

위의 코드처럼 사용해도 된다. 더 좋은 방법은 아래처럼 함수 자체를 넘기는 것이다.

```js
setInterval(logTime, 1000);   // passing the logTime function to setInterval

setTimeout(function() {       // passing an anonymous function to setTimeout
    logMessage(msgValue);     // (msgValue is still accessible in this scope)
  }, 1000);
```

## 10\. strict mode 의 오용 #

strict mode의 사용은 개발자가 자발적으로 자바스크립트 파서의 문법 허용 정도를 줄여 찾기 어려운 오류들을 사전에 방지할 수 있다는 장점이 있다.

그렇다고 strict mode를 무조건 적용해야 하는 것은 아니다. 상황에 따라서는 strict mode를 적용하지 않아야만 가능한 경우도 있기 때문이다. (역자 주. 그런 경우는 거의 없긴 하다)

strict mode를 적용했을 때의 주요 장점을 정리하면 다음과 같다.

- **디버깅하기 쉬워진다.** strict mode를 적용하지 않으면 예외가 발생했을 때 브라우저에서 경고를 발생시키기 않는다 (무시한다) strict mode 를 적용하면 예외 발생 시 페이지에 경고를 발생시키므로 디버깅 하기 훨씬 쉽게 된다.

- **실수로 전역에 변수선언하는것을 막아준다.** strict mode를 적용하지 않으면 var 키워드 없이 쓰는 변수를 자동으로 window 에 할당한다. (정말 디버깅하기 힘든 문제가 발생할 수 있다) strict mode에서는 바로 예외를 발생시킨다.

- **this키워드의 교정을 막는다.** strict mode를 적용하지 않으면 this 컨텍스트 가 null이나 undefined일 때 자동으로 window를 사용하도록 해준다. 이 문제는 나중에 발견하기가 정말 어렵다. strict mode에서는 오류를 발생시킨다.

- **프로퍼티의 중복 선언을 방지한다.** strict mode를 적용하면 한 객체에 같은 이름의 프로퍼티를 선언하려 할 때 오류를 발생시킨다. 함수 프로퍼티의 변수명이 중복되는 경우도 잡는다. 이 문제도 나중에 발견하기가 매우 힘들다.

- **eval() 을 안전하게 실행하게 한다.** strict mode일 때 eval내에서 만들어지는 변수나 함수들은 현재 컨텍스트를 건드리지 않는다.

- **delete의 잘못된 사용에 대해 오류를 발생시킨다.** strict mode를 적용하면 논리적으로 수정 불가능한 프로퍼티를 delete 구문으로 삭제하려고 할 때 오류를 발생시킨다.