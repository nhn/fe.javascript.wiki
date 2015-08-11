# Weekly Magazine
* [Javascript Weekly] [Issue 244 — August 07, 2015](http://javascriptweekly.com/issues/244)
* [HTML5 Weekly] [Issue 200 — August 05, 2015](http://html5weekly.com/issues/200)
* [Node Weekly] [Issue 98 - August 06, 2015](http://nodeweekly.com/issues/98)

<br>
# Weekly Pick!
### ECMAScript 6를 시작하기

Getting started with ECMAScript 6

> 원문<br>
http://www.2ality.com/2015/08/getting-started-es6.html?utm_source=javascriptweekly&utm_medium=email

<br>
## ECMAScript 6를 시작하기

이 글은 당신이 ECMAScript 6(ES6)를 시작하는 것을 돕기 위해 작성되었다.
* 어떻게 ES6를 상호 작용하게 테스트하는지 설명한다.
* 차용하기 쉬운 ES6의 기능들을 리스트업하고, 더불어 이 기능들을 ES5로 어떻게 적용하는지 소개한다.

### 1. ECMAScript 6를  시험해 보자

여기 ES6를 사용해 볼수 있는 3가지 간단한 방법이 있다.

* 웹 브라우저 : 온라인 Babel REPL(The online Babel REPL)과 ES6를 ES5로 컴파일하는 양방향 플레이그라운드를 사용하자. 뭔가 따로 더 설치할 필요는 없다.
* Command line : ES6를 알고 (그리고 내부적으로 ES6로 컴파일되는) 실행가능 노드버전인   Babel-node를 사용하자. via npm 으로 설치가능하다.
* 여러 자바스크립트 엔진 : [kangax의 ES6호환성 테이블](https://kangax.github.io/compat-table/es6/)을 확인하여, 어떤 ES6 기능들이 어디서 지원되는지를 확인하라.
<br>

1 과 2의 더 자세한 내역은 다음에서 설명하겠다.


#### 1.1. The Babel REPL 은 크게 네가지 섹션을 가진다.
* 좌측상단 부분은 ES6 소스코드를 포함한다.
* 좌측하단 부분은 발견된 ES6 코드 구문오류들을 표시한다.
* 우측상단 부분은 ES6로 컴파일 된 ES5코드를 포함한다.
* 우측하단 부분은 console.log를 통하여 만들어진 결과 값을 표시한다.

![A Babel REPL](http://2.bp.blogspot.com/-arnJqxF8IZQ/VcNywAHyGaI/AAAAAAAABJk/3rdnotZvvSE/s400/babel-repl.png)

#### 1.2. babel-node

Babel-node 은 npm 을 통해서 설치할 수 있다.

```code
$ npm install --global babel
```

노드를 실행 하는것과 같은 방법으로 Babel-node를 사용할 수 있다.<br>
다음과 같이 노드처럼 대화형 REPL이 시작될것이다.

```code
$ babel-node
```

일단 REPL에 들어가면, ES6코드들을 수행할수 있다.

```javascript
> let att = [1, 2, 3];
> arr.map(x => x * x)
[1, 4, 9]
```

Babel-node는 현재 [여러줄 입력을 지원하지 않고](https://github.com/babel/babel/issues/1741)있다.<br>

Babel 웹사이트는 [Babel CLI 툴들에 대해 더 많은 정보](http://babeljs.io/docs/usage/cli/)를 가지고 있다.<br>

이 포스트의 다음 섹션들은 간단히 이식이 되는 ES6의 기능들을 설명한다.<br>


### 2. var 에서 let/const 로

ES6는 변수선언을 두가지 방법으로 할 수 있다.

* let 은 (대충) var 의 블록범위 버전이라고 할수 있다.
* const는 let과 비슷하다, 하지만 상수를 생성하는 점이 다르다. const로 선언된 값들은 불변이다.
<br>
일반적으로 각 var를 let이나 const로 변경할 수 있다. 하지만 맹목적으로 해서는 안된다. 영역의 차이가 코드의 동작을 바꿔버릴수 있기 때문이다. 예를 들어, 다음 ES5코드를 보자.

```javascript
    var x = 3;
    function func(randomize) {
        if (randomize) {
            var x = Math.random(); // (A) scope: whole function
            return x;
        }
        return x; // accesses the x from line A
    }
    func(false); // undefined
```

저 func()의 undefined반환은 놀라울 것이다. 그 이유를 알기위해서 다음과 같이 더 밀접하게 동작을 반영하는 코드를 작성할수 있다.

```javascript
    var x = 3;
    function func(randomize) {
        var x;
        if (randomize) {
            x = Math.random();
            return x;
        }
        return x;
    }
    func(false); // undefined
```

만약 초기버전에서 var를 let으로 변경한다면, 다음과 같은 다른 동작을 보게 될것이다.

```javascript
    let x = 3;
    function func(randomize) {
        if (randomize) {
            let x = Math.random();
            return x;
        }
        return x;
    }
    func(false); // 3
``` 

이렇게, 맹목적으로 var를 let, const로 변경하는것은 리스크가 따른다. 충고하자면,

* let/const는 오직 새로짜는 코드에서만 사용
* 오래된 코드를 버리거나, 매우 조심스럽게 래픽토링하라

더 자세한 정보 : 챕터 Exploring ES6의 [변수와 스코핑](http://exploringjs.com/es6/ch_variables.html)

### 3. 즉시실행함수 IIFE(Immediately-invoked_function_expression)를 블록으로

ES5에서, 지역변수를 사용하고 싶을때 즉시실행함수를 사용해야 했을 것이다.

```javascript
   (function () {  // open IIFE
        var tmp = ···;
        ···
    }());  // close IIFE
    
    console.log(tmp); // ReferenceError
```

ES6에서는, 간단하게 블록을 사용하여 let 선언을 사용할 수 있다.

```javascript
    {  // open block
        let tmp = ···;
        ···
    }  // close block
    
    console.log(tmp); // ReferenceError
```

더 자세한 정보 : 섹션 Exploring ES6 의 [Avoid IIFES in ES6](http://exploringjs.com/es6/ch_callables.html#sec_iifes-in-es6)

### 4. 문자결합에서 리터럴 템플릿으로

ES6와, 자바스크립트는 마침내 문자열 삽입과 여러줄 문자열을 위한 리터럴을 갖게 되었다.

#### 4.1 문자열 삽입

ES5에서, 결과값과 문자 조각들을 결합하여 식의 결과값을 문자열에 더한다. 

```javascript
    function printCoord(x, y) {
        console.log('('+x+', '+y+')');
    }
```

ES6에서는 템플릿 리터럴들을 통해 문자를 삽입한다.

```javascript
    function printCoord(x, y) {
        console.log(`(${x}, ${y})`);
    }
```

#### 4.2. 여러줄 문자열

템플릿 리터럴들은 여러줄의 문자열을 표현하는것을 돕는다.

예를 들어, ES5로 다음을 표현해야 된다고 치자.

```javascript
    var HTML5_SKELETON =
        '<!doctype html>\n' +
        '<html>\n' +
        '<head>\n' +
        '    <meta charset="UTF-8">\n' +
        '    <title></title>\n' +
        '</head>\n' +
        '<body>\n' +
        '</body>\n' +
        '</html>\n';
```

백슬래쉬를 통해 줄바꿈에서 빠져나온다면, 조금 더 보기 좋을것이다.(하지만 여전히  명시적으로 줄바꿈 표시를 더해야한다)

```javascript
    var HTML5_SKELETON = '\
        <!doctype html>\n\
        <html>\n\
        <head>\n\
            <meta charset="UTF-8">\n\
            <title></title>\n\
        </head>\n\
        <body>\n\
        </body>\n\
        </html>';
```

ES6 템플릿 리터럴들은 여러줄에 걸쳐 표현할 수 있다.

```javascript
    const HTML5_SKELETON = `
        <!doctype html>
        <html>
        <head>
            <meta charset="UTF-8">
            <title></title>
        </head>
        <body>
        </body>
        </html>`;
```

(이 예제는 공백이 얼마나 포함되었는지에 따라 다르게 볼수있다, 하지만 이 경우엔 상관없다)

더 자세한 정보 : Exploring ES6의 챕터 [Template literals and tagged templates](http://exploringjs.com/es6/ch_template-literals.html)

### 5. 함수 표현식에서 arrow 함수들로

현재 ES5코드에서, 함수를 사용할땐 this를 매우 주의해서 사용해야한다. 다음 예제에서 나는 UiComponent의 this가 line B에서 접근할수 있도록 돕는 헬퍼 변수 _this(line A)를 생성한다. 

```javascript
    function UiComponent {
        var _this = this; // (A)
        var button = document.getElementById('myButton');
        button.addEventListener('click', function () {
            console.log('CLICK');
            _this.handleClick(); // (B)
        });
    }
    UiComponent.prototype.handleClick = function () {
        ···
    };
```

ES6에선 this를 복사할 필요 없는(line A, lexical this) arrow 함수를 사용할 수 있다.

```javascript
    class UiComponent {
        constructor() {
            let button = document.getElementById('myButton');
            button.addEventListener('click', () => {
                console.log('CLICK');
                this.handleClick(); // (A)
            });
        }
        handleClick() {
            ···
        }
    }
```

Arrow 함수들은 특히 식의 결과를 돌려주는 짧은 콜백함수로 유용하다.

ES5에선 이러한 콜백들이 상대적으로 장황하다.

```javascript
    var arr = [1, 2, 3];
    var squares = arr.map(function (x) { return x * x });
```

ES6에선 arrow 함수들이 훨씬 간결하다.

```javascript
    let arr = [1, 2, 3];
    let squares = arr.map(x => x * x);
```

파라미터들을 정의할때, 파라미터가 하나인 경우 갈호까지도 생략할수가 있다.
``` (x) => x * x ``` 나 ``` x => x * x ``` 모두 사용 가능하다.

더 자세한 정보 : Exploring ES6의 챕터 [Arrow functions](http://exploringjs.com/es6/ch_arrow-functions.html)


### 6. 다중 반환값(multiple return values) 처리

어떤 함수들이나 메서드들은 배열이나 객체를 통해 다중값을 반환한다. ES5에서는 이 값들에 접근하려면 언제나 중개변수를 만들어야 했다. ES6에서는 구조해체(destructuring)를 통해서 중개변수 사용을 피할수 있다.

#### 6.1. 배열들을 통한 다중 반환값

exec() 는 유사배열 객체를 통해 캡쳐된 그룹들을 반환한다. ES5에서는 내부값들만 필요한 경우에도, 중개변수가 필요하다(다음 예제에서의 matchObj).  

```javascript
    var matchObj =
        /^(\d\d\d\d)-(\d\d)-(\d\d)$/
        .exec('2999-12-31');
    var year = matchObj[1];
    var month = matchObj[2];
    var day = matchObj[3];
```

ES6에서, 구조해체는 코드를 간결하게 한다.

```javascript
    let [, year, month, day] =
        /^(\d\d\d\d)-(\d\d)-(\d\d)$/
        .exec('2999-12-31');
```

배열의 첫번째 인자에는 빈슬롯은 0번째 요소를 스킵한다.

#### 6.2. 객체를 통한 다중 반환값

Object.getOwnPropertyDescriptor() 메서드는 속성 기술자(descriptors)를 반환한다. 이 속성 기술자는 그 속성들에 다중 반환값들을 가진 오브젝트이다.

ES5에서는 객체의 속성만 필요한 경우에도 여전히 중개변수(다음 예제에서의 propDest) 가 필요한다. 

```javascript
    var obj = { foo: 123 };
    
    var propDesc = Object.getOwnPropertyDescriptor(obj, 'foo');
    var writable = propDesc.writable;
    var configurable = propDesc.configurable;
    
    console.log(writable, configurable); // true true
```

ES6 에서는, 다음과 같이 구조해체를 이용 할수있다.

```javascript
    let obj = { foo: 123 };
    
    let {writable, configurable} =
        Object.getOwnPropertyDescriptor(obj, 'foo');
    
    console.log(writable, configurable); // true true
```

```code {writable, configurable}``` 은 다음을 축약시킨것과 같다.

```javascript
    { writable: writable, configurable: configurable }
```

더 자세한 정보 : Exploring ES6의 챕터 [Destructuring](http://exploringjs.com/es6/ch_destructuring.html)

### 7. for 에서 forEach()로, for-of로

ES5에 앞서서, 배열을 도는 반복을 다음과 같이 했었다.

```javascript
    var arr = ['a', 'b', 'c'];
    for (var i=0; i<arr.length; i++) {
        var elem = arr[i];
        console.log(elem);
    }
```

ES5에선 배열의 forEach메서드를 이용할수 있게 되었다.

```javascript
    arr.forEach(function (elem) {
        console.log(elem);
    });
```

for 반복문은 얼마든지 중간에 빠져나갈수 있다는 이점이 있고, forEach는 간결하다는 이점이 있다.

ES6에서는 for-of 루프가 두가지 이점을 모두 가지고 있다.

```javascript
    let arr = ['a', 'b', 'c'];
    for (let elem of arr) {
        console.log(elem);
    }
```

만약 각 배열 엘리먼트의 인덱스와 값을 모두 원한다면, 새로운 배열의 메서드인 entiries()와 구조해체(destructuring)을 통해 for-of 로 적용할수 있다.

```javascript
    for (let [index, elem] of arr.entries()) {
        console.log(index+'. '+elem);
    }
```


더 자세한 정보 : Exploring ES6의 챕터 [The for-of loop](http://exploringjs.com/es6/ch_iteration.html#sec_for-of-loop)

### 8. 파라미터의 기본 값 처리

ES5에서는 파라미터를 위한 기본값을 다음처럼 명시해왔다. 

```javascript
    function foo(x, y) {
        x = x || 0;
        y = y || 0;
        ···
    }
```

ES6는 좀더 좋은 문법을 가진다.

```javascript
    function foo(x=0, y=0) {
        ···
    }
```

추가적인 이득은, 이전 ES5 코드에서는 어떤 거짓(falsy)값이든 기본값이 적용되는 반면, ES6에서는 오직 undefined일 경우에만 적용된다는 것이다.


더 자세한 정보 : Exploring ES6의 섹션 [Parameter default values](http://exploringjs.com/es6/ch_parameter-handling.html#sec_parameter-default-values)

### 9. 네임드 파라미터(named parameters) 처리

자바스크립트에서의 네이밍된 파라미터 일반적인 처리 방법은 객체 리터럴을 통한다.(the so-colled options object pattern)

```javascript
    selectEntries({ start: 0, end: -1 });
```

이런 접근의 두가지 장점은 코드의 가독성이 좋아지고, 임의의 파라미터를 생략하기 쉬워진다는 것이다.

ES5에서는 다음과 같이 selectEntries() 를 구현할수 있다.

```javascript
    function selectEntries(options) {
        var start = options.start || 0;
        var end = options.end || -1;
        var step = options.step || 1;
        ···
    }
```

ES6 에서는 파라미터 정의문에서 구조해체를 사용할수 있고, 코드는 더 간결해 진다.

```javascript
    function selectEntries({ start=0, end=-1, step=1 }) {
        ···
    }
``` 

#### 9.1. 파라미터를 옵셔널하게 만들기

ES5에서는 파라미터 options를 옵셔널하게 만들기 위해서, 다음 코드의 line (A)와 같은 코드를 더하는 경우가 많았다.

```javascript
    function selectEntries(options) {
        options = options || {}; // (A)
        var start = options.start || 0;
        var end = options.end || -1;
        var step = options.step || 1;
        ···
    }
```

ES6에서는 파라미터의 기본값으로 {}를 명시할 수 있다.

```
    function selectEntries({ start=0, end=-1, step=1 } = {}) {
        ···
    }
```

더 자세한 정보 : Exploring ES6의 섹션 [Simulating named parameters](http://exploringjs.com/es6/ch_parameter-handling.html#sec_named-parameters)

### 10. arguments에서 rest 파라미터로

ES5에서는 임의의 갯수의 arguments들을 받는 함수를 원할때, 반드시 특수 변수인 arguments를 사용해야했다.

```javascript
    function logAllArguments() {
        for (var i=0; i < arguments.length; i++) {
            console.log(arguments[i]);
        }
    }
```

ES6에서는, ... 연산자를 통한 rest 파라미터(다음 예제에서의 args)를 선언할수 있다.

```javascript
    function logAllArguments(...args) {
        for (let arg of args) {
            console.log(arg);
        }
    }
```

Rest 파라미터들은 코드의 가독성을 높힌다. 그 파라미터의 정의를 통해 임의의 갯수의 파라미터를 갖는 함수를 구분할수 있다.

더 자세한 정보 : Exploring ES6의 섹션 [Rest parametesr](http://exploringjs.com/es6/ch_parameter-handling.html#sec_rest-parameters)

### 11. apply()에서 spread 연산자(...)로

ES5에서는 apply()를 통해서 배열을 파라미터들로 변경했다. ES6는 spread 연산자를 사용할 수 있다.

#### 11.1. Math.max()

ES5 - apply()

```javascript
    > Math.max.apply(null, [-1, 5, 11, 3])
    11
```

ES6 - spread 연산자(...)

```javascript
    > Math.max(...[-1, 5, 11, 3])
    11
```

#### 11.2. Array.prototype.push()

ES5 - apply()

```javascript
    var arr1 = ['a', 'b'];
    var arr2 = ['c', 'd'];
    
    arr1.push.apply(arr1, arr2);
        // arr1 is now ['a', 'b', 'c', 'd']
```

ES6 - spread 연산자(...)

```javascript
    let arr1 = ['a', 'b'];
    let arr2 = ['c', 'd'];
    
    arr1.push(...arr2);
        // arr1 is now ['a', 'b', 'c', 'd']
```

더 자세한 정보 : Exploring ES6의 섹션 [The spread operator(...)](http://exploringjs.com/es6/ch_parameter-handling.html#sec_spread-operator)

### 12. concat에서 spread 연산자로

spread 연산자는 피연산자의 컨텐츠를 배열 요소들로 변환한다. 그말은 이 연산자가 배열 메서드인 concat을 대체하게 될것이란 뜻이다.

ES5 - concat()

```javascript
    var arr1 = ['a', 'b'];
    var arr2 = ['c'];
    var arr3 = ['d', 'e'];
    
    console.log(arr1.concat(arr2, arr3));
        // [ 'a', 'b', 'c', 'd', 'e' ]
```

ES6 - spread 연산자(...)

```javascript
    let arr1 = ['a', 'b'];
    let arr2 = ['c'];
    let arr3 = ['d', 'e'];
    
    console.log([...arr1, ...arr2, ...arr3]);
        // [ 'a', 'b', 'c', 'd', 'e' ]
```

더 자세한 정보 : Exploring ES6의 섹션 [The spread operator(...)](http://exploringjs.com/es6/ch_parameter-handling.html#sec_spread-operator)

### 13. 생성자(constructor) 에서 클래스로

ES6 클래스는 생성자 함수를 사용하는 것보다 훨씬 편리한 문법이다.

#### 13.1. 기본 클래스

ES5에서는 생성자 함수를 직접 사용하여 구현했다.

```javascript
    function Person(name) {
        this.name = name;
    }
    Person.prototype.describe = function () {
        return 'Person called '+this.name;
    };
```

ES6에서는, 클래스가 생성자 함수보다 좀더 편리한 문법을 제공한다.

```javascript
    class Person {
        constructor(name) {
            this.name = name;
        }
        describe() {
            return 'Person called '+this.name;
        }
    }
```

#### 13.2. 파생클래스(Derived classes)

ES5에서는 서브클래스는 특히 부모 생성자와 속성들을 참조하는 부분이 복잡했다. 다음은 Person의 자식 생성자 Employee를 만드는 표준적인 방법이다.

```javascript
    function Employee(name, title) {
        Person.call(this, name); // super(name)
        this.title = title;
    }
    Employee.prototype = Object.create(Person.prototype);
    Employee.prototype.constructor = Employee;
    Employee.prototype.describe = function () {
        return Person.prototype.describe.call(this) // super.describe()
               + ' (' + this.title + ')';
    };
```

ES6는 extends 절을 통해 내장된 서브클래싱을 지원한다.

```javascript
    function Employee(name, title) {
        Person.call(this, name); // super(name)
        this.title = title;
    }
    Employee.prototype = Object.create(Person.prototype);
    Employee.prototype.constructor = Employee;
    Employee.prototype.describe = function () {
        return Person.prototype.describe.call(this) // super.describe()
               + ' (' + this.title + ')';
    };
```

더 자세한 정보 : Exploring ES6의 챕터 [Classes](http://exploringjs.com/es6/ch_classes.html)

### 14. 사용자 에러 생성자에서 에러클래스(Error)의 서브 클래스들로

ES5에서는 내장된 기본생성자 Error를 확장하는것이 불가능하다. (말하는 자바스크립트의[Subclassing Built-ins](http://speakingjs.com/es5/ch28.html) 에서 설명한다.) 다음 코드는 스택 추적(stack trace)과 같은 기능을 포함한 MyError 생성자를 보여준다.

```javascript
    function MyError() {
        // Use Error as a function
        var superInstance = Error.apply(null, arguments);
        copyOwnPropertiesFrom(this, superInstance);
    }
    MyError.prototype = Object.create(Error.prototype);
    MyError.prototype.constructor = MyError;
```

ES6에서는 모든 내장 함수가 ES5코드로는 시뮬레이션으로만 할 수 있는 서브클래스화를 할수 있다. 

```javascript
    class MyError extends Error {
    }
```

더 자세한 정보 : Exploring ES6의 섹션 [Subclassing built-in constructors](http://exploringjs.com/es6/ch_classes.html#subclassing-builtin-constructors)

### 15. 함수 표현식에서 객체리터럴 의 메소드 정의로

자바스크립트에서, 메소드들은 함수값 속성들이다.

ES5 객체 리터럴들에서는, 메서드들이 속성처럼 생성된다. 그 속성은 함수 표현식을 통해 제공된다.

```javascript
    var obj = {
        foo: function () {
            ···
        },
        bar: function () {
            this.foo();
        }, // trailing comma is legal in ES5
    }
```

ES6는 메소드를 생성을 위해 특별한 문법의 '메소드 정의들(method definitions)'을 갖는다.

```javascript
    let obj = {
        foo() {
            ···
        },
        bar() {
            this.foo();
        },
    }
```

더 자세한 정보 : Exploring ES6의 섹션 [Method definitions](http://exploringjs.com/es6/ch_oop-besides-classes.html#object-literal-method-definitions)

### 16. 객체들은 맵들로

언어 구조 객체(object)의 사용은 문자열을 임의의 값으로 변환한 맵(데이터 구조)을 대신하는 임시 방편이었다.
그렇게 사용하는 가장 안전한 방법은 프로토타입이 null인 객체를 만드는 것이다. 그럼 여전히 '__proto__'가 없는지 확인해야 한하는데, 이는 '__proto__' 속성이 여러 자바스크립트 엔진에서 특별한 기능을 하기 때문이다.

다음 ES5 코드는 dict라는 맵 객체를 사용하는 countWords 함수를 포함한다.

```javascript
    var dict = Object.create(null);
    function countWords(word) {
        var escapedWord = escapeKey(word);
        if (escapedWord in dict) {
            dict[escapedWord]++;
        } else {
            dict[escapedWord] = 1;
        }
    }
    function escapeKey(key) {
        if (key.indexOf('__proto__') === 0) {
            return key+'%';
        } else {
            return key;
        }
    }
```

ES6에서는 내장 자료구조인 맵(Map)을 사용할수 있다 그리고 키들을 제거할 필요가 없다. 단점으론 맵 내부의 값을 증감하는게 조금 덜 편리하다는 점.

```javascript
    let map = new Map();
    function countWords(word) {
        let count = map.get(word) || 0;
        map.set(word, count + 1);
    }
```

더 자세한 정보
* 말하는 자바스크립트의 섹션 [The dict Pattern: Object Without Prototypes Are Better Maps](http://speakingjs.com/es5/ch17.html#dict_pattern)
* Exploring ES6의 챕터 [Maps and Sets](http://exploringjs.com/es6/ch_maps-sets.html)

### 17. CommonJS 모듈들에서 ES6 모듈들로

ES5에서도, AMD 문법이나 CommonJS 문법을 기반으로 하는 모듈 시스템은 대부분 [the revealing module pattern](http://christianheilmann.com/2007/08/22/again-with-the-module-pattern-reveal-something-to-the-world/)과 같이 손으로 쓴 솔루션으로 대체 되었다.

ES6는 모듈들을 위한 내장 지원이 있다. 문제는 어떤 브라우저도 아직 완벽하게 기본적으로 지원하지 않는다는 것.
하지만 browserify, webpack 혹은 jspm같은 툴들이 ES6 문법으로 모듈을 생성하고 미래지향적인 코드를 만들수 있게 해준다. 

#### 17.1. 다중 exports

CommonJS에서는, 다음과 같이 여러개의 엔티티들을 밖으로 연결(export) 할수 있다.

```javascript
    //------ lib.js ------
    var sqrt = Math.sqrt;
    function square(x) {
        return x * x;
    }
    function diag(x, y) {
        return sqrt(square(x) + square(y));
    }
    module.exports = {
        sqrt: sqrt,
        square: square,
        diag: diag,
    };
    
    //------ main1.js ------
    var square = require('lib').square;
    var diag = require('lib').diag;
    
    console.log(square(11)); // 121
    console.log(diag(4, 3)); // 5
```

그 대신에 그 모든 모듈을 하나의 객체로 불러와서 square와 diag에 그 객체를 통해 접근할 수 있다.

```javascript
    //------ main2.js ------
    var lib = require('lib');
    console.log(lib.square(11)); // 121
    console.log(lib.diag(4, 3)); // 5
```

ES6에서는 다중 exports는 _named exports_ 라고 불리며 다음과 같이 처리된다.

```javascript
    //------ lib.js ------
    export const sqrt = Math.sqrt;
    export function square(x) {
        return x * x;
    }
    export function diag(x, y) {
        return sqrt(square(x) + square(y));
    }
    
    //------ main1.js ------
    import { square, diag } from 'lib';
    console.log(square(11)); // 121
    console.log(diag(4, 3)); // 5
```

객체로 모듈을 가져오기 위한 문법은 다음과 같다.

```javascript
    //------ main2.js ------
    import * as lib from 'lib'; // (A)
    console.log(lib.square(11)); // 121
    console.log(lib.diag(4, 3)); // 5
```

#### 17.2. 단일 exports

Node.js는 CommonJS를 확장하고 module.exports를 통하여 모듈들로부터 단일값을 export 하게 한다.

```javascript
    //------ myFunc.js ------
    module.exports = function () { ··· };
    
    //------ main1.js ------
    var myFunc = require('myFunc');
    myFunc();
```

ES6에서는, export default를 통하여 같은 일을 할 수 있다.

```javascript
    //------ myFunc.js ------
    export default function () { ··· } // no semicolon!
    
    //------ main1.js ------
    import myFunc from 'myFunc';
    myFunc();
```

### 18. 다음은 무엇을 할까?

이제 당신은 ES6의 간을 본 당신은, 다음에 무엇을 해야 할까?
두가지를 제안한다.

* [Exploring ES6](http://exploringjs.com/es6/) 에서는, 각 ES6의 메이저 기능들은 개요로 시작되는 고유의 챕터를 가지고 있다. 각 챕터를 탐색하는 것은 ES6의 더 완전한 그림을 얻는 좋은 방법이다.
* [Deploying ECMAScript 6](http://exploringjs.com/es6/ch_deploying-es6.html) 챕터는 최근 자바스크립트 환경에서의 ES6의 배포를 위해 알아야 할 옵션들을 설명한다.