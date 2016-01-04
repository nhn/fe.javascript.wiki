# Weekly Magazine
* [Javascript Weekly] [Issue 264 — January 1, 2016](http://javascriptweekly.com/issues/264)
* [HTML5 Weekly] [Issue 220 — December 30, 2015](http://html5weekly.com/issues/220)
* [Node Weekly] [Issue 118 — December 31, 2015](http://nodeweekly.com/issues/118)

<br>

# Weekly Pick!
### 자바스크립트 프로토타입 체인, 스코프체인 그리고 성능

> 원문<br>
http://www.toptal.com/javascript/javascript-prototypes-scopes-and-performance-what-you-need-to-know

자바스크립트는 처음엔 배우기 참 쉬운 언어 처럼 보인다. 아마도 유연한 문법때문에 일수 있고 혹은 자바와 같이 많이 알려진 다른 언어와의 유사성때문 일수도 있고 혹은 자바나 루비와 같은 다른 언어에 비해 적은 데이터 타입을 가지고 있어서 일수도 있다.

하지만 실제로 자바스크립트는 그렇게 심플하지도 않으며 대부분의 개발자들이 초기에 깨닫는 내용보다 더 미묘하다 심지어 많은 경력을 가진 개발자들도 자바스크립트의 몇몇 특징적인 기능은 혼란스러워 하고 잘못 이해하고 있기도 하다. 이런 특징에는 데이터(프로퍼티와 변수)를 조회 하는 방법과 조심해야할 퍼포먼스문제가 있다.

자바스크립트에서는  데이터의 조회를 프로토타입 상속과 스코프 체인을 통해서 이뤄지는데 개발자로서 이 두가지의 메커니즘을 명확히 이해할 필요가 있다고 이로인해 코드의 구조와 퍼포먼스를 향상 시킬 수 있다.

## 프로토타입 체인을 통한 프로퍼티 조회
자바스크립트와 같은 프로토타입 기반의 언어가 프로퍼티에 접근할때는 동적으로 관련있는 각각의 다른 레이어의 프로토타입 객체를 조회 하게된다.

자바스크립트에서의 함수는 객체인데 함수가 `new`키워드와 함께 실행되면 새로운 객체를 생성하게 된다.

예를 들면:

``` js
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}

var p1 = new Person('John', 'Doe');
var p2 = new Person('Robert', 'Doe');
```

위 예제에서 `p1`과 `p2`는 서로 다른 객체다.  각각은 `Person` 함수를 컨스트럭트로 사용해 만들어졌고 `Person` 독립된 함수의 인스턴스이다.

``` js
console.log(p1 instanceof Person); // prints 'true'
console.log(p2 instanceof Person); // prints 'true'
console.log(p1 === p2);            // prints 'false'
```

자바스크립트의 함수는 객체이기때문에 프로퍼티를 가질 수 있다. 그중에서 특별히 제일 중요한 프로퍼티가 `prototype`이란 프로퍼티이다.

`prototype`은 자체가 객체이다. 그리고 부모의 프로토타입을 상속받고 그 부모 역시 부모의 프로토타입을 상속받는다.  이런것들을 프로토타입 체인이라 부른다. `Object.prototype`은 항상 프로토타입 체인의 제일 끝에 있어(프로타입 상속 트리의 제일 꼭대기) 모든 객체들은 `toString()`, `hasProperty()`, `isPrototypeOf()` 메소드등을 사용할 수 있다.

![프로토타입체인](http://assets.toptal.io/uploads/blog/image/392/toptal-blog-image-1399822383211.png)

함수의 프로토타입은 자신 고유의 메소드나 프로퍼티를 정의함으로 확장 되게 된다.

`new`키워드와 함수로 객체를 만들때  객체는 만들때 사용된 함수의 프로토타입 객체의 모든 멤버들을 상속 받는다. 하지만 이 인스턴스 객체는 프로토타입을 직접적으로 엑세스하는게 아니고 멤버들만 엑세스 하게된다.

예를 들면:

``` js
// Extending the Person prototype from our earlier example to
// also include a 'getFullName' method:
Person.prototype.getFullName = function() {
  return this.firstName + ' ' + this.lastName;
}

// Referencing the p1 object from our earlier example
console.log(p1.getFullName());            // prints 'John Doe'
// but p1 can’t directly access the 'prototype' object...
console.log(p1.prototype);                // prints 'undefined'
console.log(p1.prototype.getFullName());  // generates an error
```

여기서 중요지만 약간 미묘한 포인트가 있다. `p1`이 getFullName메소드가 Person의 `prototype`에 정의 되기 전에 생성이 되었다 하더라도 `p1`은 getFullName메소드에 접근할 수 있는데 이는 `p1`의 프로토타입이 `Person`의 `prototype` 이기 때문에 가능하다.(역: 즉  동적으로 프로토타입의 내용을 변경했을때 그 변경점이 모든 이미 생성된 객체들에게 영향을 미친다.)

(참고: 브라우저들은 객체 내부에 `__proto__`라는  프로퍼티를 두고 해당 객체의 프로퍼티의 참조를 저장해두고있다. 하지만 직접적으로 액세스 하는것은 피해야한다)

`p1`이 직접적으로 `prototype`에 접근 할 수 없기때문에 `p1`안에서의 `getFullName` 메소드를 재정의 할때는 아래와 같이 하게된다.

``` js
//p1.prototype으로 정의 하지 않았다. p1은 prototype이란 프로퍼티가 없다.

p1.getFullName = function(){
  return 'I am anonymous';
}
```

이제 `p1`은 자신만의 `getFullName` 메소드를 갖게 된다. 하지만 `p2` 인스턴스(초반 예제에서 생성된)는 아무 영향을 받지 않아 어떤 변경된 메소드 없다. 그래서 `p1.getFullName`을 실행하게되면  `p1`자신의 `getFullName`메소드를 실행하고 `p2.getFullName`을 실행하게 되면  프로토타입 체인을 따라 올라가 `Person` 프로토타입 객체의 `getFullName` 메소드를 실행 하게된다.

``` js
console.log(p1.getFullName()); // prints 'I am anonymous'
console.log(p2.getFullName()); // prints 'Robert Doe'
```

![프로토타입체인](http://assets.toptal.io/uploads/blog/image/385/toptal-blog-image-1398995950007.png)

여기서 중요한건 객체의 프로토타입의 동적인 변화가 가능하다는 점을 조심해야 한다는것이다.

예를 들면:

``` js
function Parent() {
  this.someVar = 'someValue';
};

// extend Parent’s prototype to define a 'sayHello' method
Parent.prototype.sayHello = function(){
    console.log('Hello');
};

function Child(){
  // this makes sure that the parent's constructor is called and that
  // any state is initialized correctly. 
  Parent.call(this);
};

// extend Child's prototype to define an 'otherVar' property...
Child.prototype.otherVar = 'otherValue';

// ... but then set the Child's prototype to the Parent prototype
// (whose prototype doesn’t have any 'otherVar' property defined,
//  so the Child prototype no longer has ‘otherVar’ defined!)
Child.prototype = Object.create(Parent.prototype);

var child = new Child();
child.sayHello();            // prints 'Hello'
console.log(child.someVar);  // prints 'someValue'
console.log(child.otherVar); // prints 'undefined' 
```

프로토타입 상속을 사용하려면 프로토타입의 프로퍼티를 정의 하기전에 부모단의 프로토타입을 미리 상속 해둬야합니다.

![프로토타입상속](http://assets.toptal.io/uploads/blog/image/386/toptal-blog-image-1398996926565.png)

#### 프로토타입 체인에 의한 프로퍼티 조희 요약

* 만약 객체가 해당 이름의 프로퍼티를 가지고 있으면 해당 값을 리턴(`hasOwnProperty`메소드를 이용해 객체가 특정 프로퍼티를 가지고있는지 체크 할 수 있다)
* 만약 객체가 해당 이름의 프로퍼티를 가지고 있지 않다면 객체의 프로토타입을 확인한다.
* 만약 객체의 프로토타입에도 없다면 그 프로토타입의 부모 프로토타입을 확인한다.
* 만약 `Object.protytpe`까지 올라가고 찾던 프로퍼티가 없다면 해당 프로퍼티의 값은 `undefined`로 리턴된다.

개발자가 어떻게 프로토타입 상속이 이루어지는지를 이해하는것은 매우 중요하다. 왜냐하면 이것은 자바스크립트의 퍼포먼스에 영향을 주기 때문이다.

구글의 자바스크립트 엔진인 V8의 [도큐먼트](https://developers.google.com/v8/design#prop_access) 에서도 언급했듯 대부분의 자바스크립트 엔진은 객체의 프로퍼티를 저장할때 딕셔너리와 비슷한 데이터 구조를 이용한다.
각각의 프로퍼티를 찾기위해서는 그 데이터 구조 전체를 동적으로 조회 해야 한다. 이런 방식은 프로퍼티를 접근함에 있어서 다른 언어에 비해 보통 느리다.

## 스코프 체인의 변수 조회

자바스크립트의 또다른 조회 메커니즘은 스코프를 통해 이뤄진다.

이게 어떻게 동작하는지 제대로 이해하기 위해서는 [실행 컨텍스트](http://davidshariff.com/blog/what-is-the-execution-context-in-javascript/) 에 대한 이해가 필요하다.

자바스크립트에는 두 종류의 실행 컨텍스트가 있다.

* 자바스크립트 구동환경이 시작되자 마자 만들어지는 글로벌 컨텍스트
* 함수가 실행될때 만들어지는 로컬 컨텍스트

실행 컨텍스트는 스택형태로 관리되고 그 스택의 맨 밑에는 항상 글로벌 컨텍스트가 있다. 함수가 실행되게 되면 새로운 실행 컨텍스트가 만들어지고 스택위에 추가 된다. 그리고 함수의 실행이 끝나게되면 해당 컨텍스트는 스택에서 제거된다.

``` js
// global context
var message = 'Hello World';

var sayHello = function(n){
  // local context 1 created and pushed onto context stack
  var i = 0;
  var innerSayHello = function() {
    // local context 2 created and pushed onto context stack
    console.log((i + 1) + ':  ' + message);
    // local context 2 popped off of context stack
  }
  for (i = 0; i < n; i++) {
    innerSayHello();
  }
  // local context 1 popped off of context stack
};

sayHello(3);
// Prints:
// 1:  Hello World
// 2:  Hello World
// 3:  Hello World
```

이 각각의 실행 컨텍스트는 특별한 객체로 간주되는데 이를 스코프 체인이라 부르고 변수를 조회하는데 사용된다. 스코프 체인은 본질적으로 현재 접근 가능한 스코프들의 스택인데 방금 만들어진 컨텍스트 부터 글로벌컨텍스트까지를 말한다. (좀더 정확히 말하자면 이 스택의 맨꼭대기의 객체는 Activation Object라고 부르는데 이것은  함수가 실행되는데 필요한 로컬 변수(이름이 지어진 변수, this, arguments)들에 대한 참조를 가지고 있다

예를들어:

![스코프체인](http://assets.toptal.io/uploads/blog/image/387/toptal-blog-image-1398997067365.png)

위의 다이어 그램을 통해 어떻게 this가 window객체를 디폴트로 참조하게 되는지 그리고 글로벌 컨텍스트가 어떤 객체들을 가지고 있는지에 몇가지 샘플을 확인 할 수 있다.

스코프체인을 통해 변수를 조회할때 방금 만들어진 컨텍스트가 제일 처음 체크되고 맞는게 없으면 그 다음 컨텍스트 또 없으면 그 다음 컨텍스트에서 최종적으로 못찾게 되면 `ReferenceError` 에러가 발생된다.

또  기억해야할 중요한점은 `try-catch`문의 블럭이나 `with`문의 블럭에서도 새로운 스코프가 생성된다는 것이다.

``` js
function Person(firstName, lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
};

function persist(person) {
  with (person) {
    // The 'person' object was pushed onto the scope chain when we
    // entered this "with" block, so we can simply reference
    // 'firstName' and 'lastName', rather than person.firstName and
    // person.lastName
    if (!firstName) {
      throw new Error('FirstName is mandatory');
    }
    if (!lastName) {
      throw new Error('LastName is mandatory');
    }
  }
  try {
    person.save();
  } catch(error) {
    // A new scope containing the 'error' object is accessible here
    console.log('Impossible to store ' + person + ', Reason: ' + error);
  }
}

var p1 = new Person('John', 'Doe');
persist(p1);
```

스코프 체인을 통한 변수의 조회를 제대로 이해하려면 자바스크립트가 블럭 레벨 스코프를 지원하지 않는다는 점을 기억하고 있어야 한다.

``` js
for (var i = 0; i < 10; i++) {
  /* ... */
}
// 'i' is still in scope!
console.log(i);  // prints '10'
```

대부분의 언어에서는 위의 코드에서 에러가 발생한다 왜냐하면 변수의 수명이 블럭안에서 만으로 한정되기 때문이다. 자바스크립트에서는 그렇지 않다. `i`가 스코프체인의 최상위에 있는 activation object에 추가되면 activation object 스코프에서 제거 될때 까지 유지 되기 때문이다. 이것은 대응되는 실행 컨텍스트가 스택에서 제거될때까지 발생하는데 이런  행위를 변수 호이스팅이라고 한다.

참고로 자바스크립트에서도 블럭 래밸 스코프를 이용할 방법이 생겼는데 바로 `let`키워드를 이용하는것이다 `let` 키워드는 Javascript1.7에서 이미 지원했었는데 ECMAScript 6부터는 정식으로 지원 한다.

## 자바스크립트 퍼포먼스 문제

프로토타입 체인과 스코프 체인을 통한 변수나 프로퍼티의 조회는 자바스립트의 중요한 기능이지만 정확히 이해하기 쉽지 않은 부분이기도 하다.

아래의 예제에서 보여주는 작업은 스코프 체인이나 프로토타입체인을 이용해 반복적으로 프로퍼티나 변수에 접근한다.  조회작업이 루프나 아니면 무거운 작업을 통해서 이루어지게 되면 분명 자바스크립트의 퍼포먼스에 영향을 주게 된다. 이는 자바스크립트가 동시에 여러개의 작업을 진행 할수 없는 싱글스레드방식으로 작업을 수행하기 때문이다.

``` js
var start = new Date().getTime();
function Parent() { this.delta = 10; };

function ChildA(){};
ChildA.prototype = new Parent();
function ChildB(){}
ChildB.prototype = new ChildA();
function ChildC(){}
ChildC.prototype = new ChildB();
function ChildD(){};
ChildD.prototype = new ChildC();
function ChildE(){};
ChildE.prototype = new ChildD();

function nestedFn() {
  var child = new ChildE();
  var counter = 0;
  for(var i = 0; i < 1000; i++) {
    for(var j = 0; j < 1000; j++) {
      for(var k = 0; k < 1000; k++) {
        counter += child.delta;
      }
    }
  }
  console.log('Final result: ' + counter);
}

nestedFn();
var end = new Date().getTime();
var diff = end - start;
console.log('Total time: ' + diff + ' milliseconds');
```

이 예제에서는 긴 상속 트리구조와 중첩된 루프를 볼 수 있다. 루프의 맨 안쪽에는 카운터 변수가 `delta` 값만큼 증가되는데 `delta`는 상속 구조의 거이 끝부분에 위치해 있다.
이 말은 매번 `child.delta`에 접근 할때 마다 속 구조이 아래에서 부터위에 까지 모두 조회 한다는 것이다. 이런 작업은 퍼포먼스에 큰 영향을 줄 수 밖에 없다.

이것을 이해한다면 쉽게 퍼포먼스를 향상 시킬 수가 있는다. 바로
`nestedFn` 함수 내부에서 `child.delta`의 값을 `delta`변수에 캐시 해서 사용 하는것이다.

``` js
function nestedFn() {
  var child = new ChildE();
  var counter = 0;
  var delta = child.delta;  // cache child.delta value in current scope
  for(var i = 0; i < 1000; i++) {
    for(var j = 0; j < 1000; j++) {
      for(var k = 0; k < 1000; k++) {
        counter += delta;  // no inheritance tree traversal needed!
      }
    }
  }
  console.log('Final result: ' + counter);
}

nestedFn();
var end = new Date().getTime();
var diff = end - start;
console.log('Total time: ' + diff + ' milliseconds');
```

물론 이런 특정한 기술은 `child.delta`의 값이 루프가 돌고있는 동안에 변경되지 않는다는 가정하에서만 가능하다. 그게 아니라면 로컬 카피는 계속 현재의 값을 업데이트 해야 한다.

OK, 이제 두가지 버전의 `nestedFn`을 실행해보고 정확히 어떤 퍼포먼스차이가 있는지 확인해보자.

첫번째 예제를 node.js REPL에서 실행해봤다.

```
diego@alkadia:~$ node test.js 
Final result: 10000000000
Total time: 8270 milliseconds
```

실행하는데 8초가 소요되었다. 꽤 긴 시간이다.

이제 최적화된 버전을 실행해 보자.

```
diego@alkadia:~$ node test2.js 
Final result: 10000000000
Total time: 1143 milliseconds
```

1초밖에 안걸렸다. 훨씬 빨라졌다.

지역 변수를 활용해 비용이 큰 조회를 피하는 방법은 프로토타입 체인을 통한 조회뿐 아니라 스코프 체인을 통한 조회에도 효과가 있다.

더욱이, 이렇게 값을 "캐싱"하는 방법은  일반적인 자바스크립트 라이브러리를 이용할때도 유용하다. jQuery를 예제로 이용해보자  jQuery는 셀럭터를 이용해 dom객체를 찾는다.
이런류의 셀렉터를 이용하는 방법은 사람으로 하여금 매번 조회할때 마다의 비용을 잊게
만드는데 셀렉터로 조회한 결과를 지역변수에 저장해서 사용하는것은 퍼포먼스에 극단적인 이득을 얻을 수 있다.

``` js
// this does the DOM search for $('.container') "n" times
for (var i = 0; i < n; i++) {
    $('.container').append(“Line “+i+”<br />”);
}

// this accomplishes the same thing...
// but only does the DOM search for $('.container') once,
// although it does still modify the DOM "n" times
var $container = $('.container');
for (var i = 0; i < n; i++) {
    $container.append("Line "+i+"<br />");
}

// or even better yet...
// this version only does the DOM search for $('.container') once
// AND only modifies the DOM once
var $html = '';
for (var i = 0; i < n; i++) {
    $html += 'Line ' + i + '<br />';
}
$('.container').append($html);
```

많은 양의 엘리먼트들이 존재하는 웹페이지의 경우 첫번째 코드보다 두번째 코드가 훨씬 좋은 퍼포먼스로 동작 하게 된다.

## 정리
자바스크립트에서 데이터를 조회하는 방법은 다른 언어와 꽤 다르고 매우 미묘한 부분이 있다.  언어를 마스터하기 위해서는 이에 대한 명확한 이해가 필요하다.
이런 이해들이 자바스크립트에서의 실수를 제거할 수 있게 해주고 퍼포먼스를 향상시킬탄탄한 코드를 만들 수 있게 해줄것이다.

