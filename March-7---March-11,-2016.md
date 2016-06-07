## Weekly Magazine
* [Javascript Weekly] [Issue 274 — Mar 12, 2016](http://javascriptweekly.com/issues/274)
* [HTML5 Weekly] [Issue 230 — Mar 10, 2016](http://html5weekly.com/issues/230)
* [Node Weekly] [Issue 128 — Mar 11, 2016](http://nodeweekly.com/issues/128)

<br>

## Weekly Pick!
# 자바스크립트의 스코프와 클로저

### Overview
![javascript-overview](https://cloud.githubusercontent.com/assets/12269563/15454578/fb3be3e2-2077-11e6-9ec2-c6553a77c74c.png)

<br>
기본적으로 자바스크립트는 ECMAScript 언어 명세를 따르고있다. 이 명세 8장의 실행코드와 실행컨텍스트부분에서 스코프에 관한 동작 방식을 확인할 수 있으며, 또 중요한 개념인 1급 객체로서의 함수는 그 특징을 명세의 전반적인 부분에서 나타내고 있다.

그리고, __클로저(Closure)에 대한 정의는 없다.__

사실 클로저는 자바스크립트가 채용하고 있는 기술적 기반 혹은 컨셉으로 이를 통해 스코프적 특징과 일급 객체로서의 함수에 대한 명세를 구현하고 있다.

<br>
## 스코프

김춘수 시인의 "꽃"이라는 시를 보면, 어떤 하나의 몸짓은 이름을 통해 의미를 부여받고 꽃이 된다.

그리고 프로그래밍도 마찬가지로 변수나 함수에 이름을 부여하여 의미를 갖도록 한다.<br>
만약 이름이 없다면, `변수나 함수는 다만 그저 하나의 메모리 주소에 지나지 않는다.`

그래서 프로그램은 "이름:값"의 대응표를 만들어 사용하며,<br>
이 대응표의 이름을 통해 보다 쉽게 코드를 이해하고, 또 이름을 통해 값을 저장하고, 다시 가져와 수정한다.<br>

초기 프로그래밍 언어는 이 대응표를 프로그램 전체에서 하나로 관리했는데, 여기에는 이름 충돌의 문제가 있었다.<br>
그래서 충돌을 피하기 위해, 각 언어마다 "스코프"라는 규칙을 만들어 정의하였다.

그렇게 `스코프 규칙은 언어의 명세(Specification)`가 되었다.

자바스크립트도 마찬가지로 자신의 스코프 규칙이 있다.<br>
자바스크립트(ES6)는 `함수 레벨과 블록 레벨`의 `렉시컬 스코프`규칙을 따른다.

<br>
### 스코프 레벨
자바스크립트는 전통적으로 함수 레벨 스코프를 지원해왔고, 얼마전까지만 해도 블록 레벨 스코프는 지원하지 않았다.<br>
하지만 가장 최신 명세인 ES6(ECMAScript 6)부터 블록 레벨 스코프를 지원하기 시작했다.

#### 함수 레벨 스코프
자바스크립트에서 `var`키워드로 선언된 변수나, `함수 선언식`으로 만들어진 함수는<br>
`함수 레벨 스코프`를 갖는다. 즉 함수 내부 전체에서 유효한 식별자가 된다.

아래 코드는 아무런 문제없이 `blue`를 출력한다.

```js
function foo() {
    if (true) {
        var color = 'blue';
    }
    console.log(color); // blue
}
foo();
```

만약 `var color`가 블록 레벨 스코프였다면,<br>
`color`는 `if`문이 끝날때 파괴되고 `console.log`에서 잘못된 참조로 에러가 발생할 것이다.<br>
그렇지만 `color`는 함수 레벨의 스코프이기 때문에 `foo` 함수 내부 어디에서든 참조할 수 있고, 에러가 발생하지 않는다.

#### 블록 레벨 스코프
ES6의 `let`, `const`키워드는 블록 레벨 스코프 변수를 만들어 준다.

```js
function foo() {
    if(true) {
        let color = 'blue';
        console.log(color); // blue
    }
    console.log(color); // ReferenceError: color is not defined
}
foo();
```
`let color`를 `if`블록 내부에서 선언하였기 때문에,<br>
`if`블록 내부에서는 참조할 수 있으며, 그 밖의 영역에서 잘못된 참조로 에러가 발생하였다.

#### `var` vs `let`, `const`
ES6가 표준화되면서, 블록 레벨과 함수 레벨을 모두 지원하게 되었다.<br>
"You don't know JS" 시리즈의 저자인 Kyle Simpson은  `var`, `let`, `const`가 서로 다르기에 필요한 상황에 알맞게 사용할 줄 알아야 한다고 설명하고 있다.

그렇지만 요즈음 ES6 코드 대부분은 `var`를 사용하지 않는다.<br>
`var`는 `let`과 `const`로 모두 대체가 가능하고, `var`자체가 함수 레벨의 스코프를 가지기 때문에 블록 레벨 스코프보다 더 많은 혼란을 야기하기 때문이다.

<br>
### 렉시컬 스코프
렉시컬 스코프(Lexical scope)는 보통 동적 스코프(Dynamic scope)와 많이 비교한다.

위키피디아를 보면 동적 스코프와 렉시컬 스코프를 다음과 같이 정의하고 있다.

* 동적 스코프
    > The name resolution depends upon the program state when the name is encountered which is determined by the execution context or calling context.

* 렉시컬 스코프 (정적 스코프(Static scope) 또는 수사적 스코프(rhetorical scope))
    > The name resolution depends on the location in the source code and the lexical context, which is defined by where the named variable or function is defined.

동적 스코프는 프로그램의 런타임 도중의 실행 컨텍스트나 호출 컨텍스트에 의해 결정되고,<br>
렉시컬 스코프에서는 소스코드가 작성된 그 문맥에서 결정된다. 현대의 프로그래밍에서는 대부분의 언어가 렉시컬 스코프 규칙을 따르고 있다.

동적 스코프와 렉시컬 스코프는 자바스크립트와 Perl을 비교하여 확인할 수 있는데, 아래는 같은 코드를 자바스크립트와 Perl로 작성하였을 때 나오는 결과이다.
![lexical-scope-js](https://cloud.githubusercontent.com/assets/12269563/15454657/51c5a16a-207a-11e6-91d7-f44bc5945007.png)
<br>
자바스크립트는는 렉시컬 스코프 규칙을 통해 **global, global**을 출력하였으며,<br>
Perl은 동적 스코프 규칙을 통해 **local, global**을 출력하였다.(참고로 Perl에서 `local`대신 `my`키워드를 사용하면 변수의 유효범위를 제한하여, 자바스크립트와 같은 결과를 얻을 수 있다.)

렉시컬 스코프 규칙을 따르는 자바스크립트의 함수는,<br>
***호출 스택과 관계없이 각각의 (`this`를 제외한)대응표를 소스코드 기준으로 정의하고, 런타임에 그 대응표를 변경시키지 않는다.***<br> (사실 런타임에 렉시컬 스코프를 수정할 수 있는 방법들(`eval`, `with`)이 있지만, 권장하지 않는다.)

<br>
### 중첩 스코프(스코프 체인 또는 스코프 버블)
우리가 말하는 이 자바스크립트의 스코프는 ECMAScript 언어 명세에서 렉시컬 환경(`Lexical environment`)과 환경 레코드(`Environment Record`)라는 개념으로 정의되었다.
> 6.2.5 The Lexical Environment and Environment Record Specification Types<br>
The Lexical Environment and Environment Record types are used to explain the behaviour of name resolution in nested functions and blocks. These types and the operations upon them are defined in 8.1.

간단하게 그림으로 표현해보면 아래와 같은 형태로 볼 수 있다.
![execution-context](https://cloud.githubusercontent.com/assets/12269563/15632669/0827e896-25d5-11e6-8fa7-8faa0378af98.png)

앞에서 설명한 "이름:값의 대응표"가 환경 레코드와 같다고 볼 수 있고, 렉시컬 환경은 이 환경 레코드와 상위 렉시켤 환경(Outer lexical environment)에 대한 참조로 이루어진다.<br>

__현재-렉시컬 환경의 대응표(환경 레코드)에서 변수를 찾아보고, 없다면 바깥 렉시컬 환경을 참조하여 찾아보는 식으로 중첩 스코프가 가능해진다.__<br>

이 중첩 스코프 탐색은 해당하는 이름을 찾던가 아니면 바깥 렉시컬 환경 참조가 `null`이 될때 탐색을 멈춘다.

![scope-chain](https://cloud.githubusercontent.com/assets/12269563/15632676/43078732-25d5-11e6-80c7-d32a3965e242.png)

참고: `ECMA-262 Edition 3`를 보면 자바스크립트의 스코프적 특징은 `실행컨텍스트(Execution context)`의 `Scope chain`, `Activation Object`등의 개념을 사용하여 설명하였고, 이 설명들이 전반적으로 널리 알려졌지만, 이 다음 명세인 `ECMA262 Edition 5`부터는 `Lexical Environment`, `Environment Record`개념으로 스코프를 설명하고 있다.

<br>
## 호이스팅
전통적인 자바스크립트 스코프의 특징은 다음 두 가지라는 것을 알았다.
* 렉시컬 스코프
* 함수 레벨 스코프 (+ 블록 레벨 스코프-ES6)

그럼 아래와 같은 상황에선 어떤 값이 출력될까?

```js
function foo() {
    a = 2;
    var a;

    console.log(a);
}
foo();
```

`2`가 정상적(?)으로 출력된다.<br>
그럼 다음은 어떨지 생각해보자.

```js
function foo() {
    console.log(a);
    var a = 2;
}
foo();
```

이번에는 `undefined`가 출력된다.<br>
조금 어이없다고 느낄 수 있지만, 사실 알고보면 어이없는 일은 아니다.

자바스크립트 엔진은 코드를 인터프리팅 하기전에 그 코드를 먼저 컴파일한다.

`var a = 2;`를 하나의 구문으로 생각할 수도 있지만, 자바스크립트는 다음 두 개의 구문으로 분리하여 본다.

1. `var a;`
2. `a = 2;`

즉 변수 선언(생성) 단계와 초기화 단계를 나누고,<br>
선언 단계에서는 그 선언이 소스코드의 어디에 위치하든 해당 스코프의 컴파일단계에서 처리해버리는 것이다.<br>
(언어 스펙상으로 변수는 렉시컬 환경이 인스턴스화되고 초기화될때 생성된다고 한다.)

때문에 이런 선언단계가 스코프의 꼭대기로 호이스팅("끌어올림")되는 작업이라고 볼 수 있는것이다.

<br>
참고: 블록스코프인 `let`도 호이스팅이 된다. 그렇지만 초기화전에 참조할 경우 `undefined`를 반환하지 않고 ReferenceError를 발생시키는 특징이 있다.
> **Temporal dead zone and errors with let**
>
> In ECMAScript 2015, let will hoist the variable to the top of the block. However, referencing the variable in the block before the variable declaration results in a ReferenceError. The variable is in a "temporal dead zone" from the start of the block until the declaration is processed.

<br>
## 클로저(Closure)

자바스크립트에서 (언어 명세에 없는) 클로저에 대한 정의는 꽤 많은 사람들이 가장 궁금해하는 부분이다.

아래는 실제 v8엔진의 클로저 테스트코드, 사람들이 말하는 클로저의 의미들이다.

![closure-overview](https://cloud.githubusercontent.com/assets/12269563/15812823/4a48f024-2bf4-11e6-9e2d-9b7c5f5ebdc5.png)

종합해보면 함수가 무언가를 기억하고, 그것을 다시 사용한다는 것을 알 수 있지만, 여전히 모호하게 느껴진다.

이 모호함을 없애기 위해, 클로저의 탄생부터 알아봐야 할 것 같다.

클로저가 가장 처음 등장한 1964년, [Peter J. Landin](https://en.wikipedia.org/wiki/Peter_Landin)의 논문([The Mechanical Evaluation of Expressions](http://comjnl.oxfordjournals.org/content/6/4/308))을 보면 클로저를 다음과 같이 정의하고 있다.

![closure](https://cloud.githubusercontent.com/assets/12269563/15813143/68e63fac-2bf7-11e6-958c-6d26dd912a4d.png)

위 정의를 토대로, 클로저를 현대 프로그래밍에서 다음과 같이 해석하여 정의할 수 있을것 같다.
```
   클로저 =
     함수 + 함수를 둘러싼 환경(Lexical environment)
```
함수를 둘러싼 환경이라는것이 바로 앞에서 설명했던 렉시컬 스코프이다.<br>
즉, 함수를 만들고, 그 함수 내부의 코드가 탐색하는 스코프를 함수 생성 당시의 렉시컬 스코프로 고정하면 바로 클로저가 되는것이다.

이제 이 클로저가 자바스크립트에 어떻게 녹아들어갔는지 살펴보도록 하자.

<br>
### 자바스크립트의 클로저
**자바스크립트에서 클로저는 _함수가 생성되는 시점에 생성된다._**

즉, 함수가 생성될 때 그 함수의 환경(앞에서 설명한 렉시컬 환경)을 포섭(closure)하여 실행될 때 이용하는 것이다.

따라서 개념적으로 자바스크립트의 모든 함수는 클로저이지만,<br>
실제로 우리는 ___자바스크립트의 모든 함수를 전부 클로저라고 부르지는 않는다.___

다음 예시들을 통해서 클로저를 조금 더 정확히 파악할 수 있다.

```js
function foo() {
    var color = 'blue';
    function bar() {
        console.log(color);
    }
    bar();
}

foo();
```

`bar`함수는 `우리가 부르는` 클로저일까 아닐까?<br>
일단 `bar`는 `foo`안에 속하기 때문에 `foo`스코프를 외부 스코프(outer lexical environment) 참조로 저장한다.<br>
그리고 `bar`는 자신의 렉시컬 스코프 체인을 통해 `foo`의 `color`를 정확히 참조할 것이다.

그럼 클로저라 볼 수 있지 않을까?

_아니다. 우리가 부르는 클로저라고 하기에는 약간 거리가 있다._<br>
> `bar`는 `foo`안에서 정의되고 실행되었을 뿐, `foo`밖으로 나오지 않았기 때문에 클로저라고 부르지 않는다.

대신, 다음 코드는 우리가 실제로 부르는 클로저를 나타내고 있다.

```js
var color = 'red';

function foo() {
    var color = 'blue'; // 2
    function bar() {
        console.log(color); // 1
    }
    return bar;
}

var baz = foo(); // 3
baz(); // 4
```

1. `bar`는 `color`를 찾아 출력하는 함수로 정의되었다.
2. 그리고 `bar`는 outer environment 참조로 foo의 environment를 저장하였다.
3. `bar`를 `global`의 `baz`란 이름으로 데려왔다.
4. `global`에서 `baz(=bar)`를 호출했다.
5. `bar`는 자신의 스코프에서 `color`를 찾는다.
6. 없다. 자신의 outer environment 참조를 찾아간다.
7. outer environment인 foo의 스코프를 뒤진다. `color`를 찾았다. 값은 `blue`이다.
8. 때문에 당연히 `blue`가 출력된다.

이게 바로 클로저다.<br>
그냥 단순하게 보면, "이 당연하게 왜?"라고 생각할 수 있다.<br>

여기에서 중요한 부분은 2~4번, 그리고 7번이다.<br>
**`bar`는 자신이 생성된 렉시컬 스코프에서 벗어나 global에서 `baz`라는 이름으로 호출이 되었고, 스코프 탐색은 현재 실행 스택과 관련없는 `foo`를 거쳐갔다.**

`baz`가 `bar`로 정의될때는 이미 `bar`의  `outer lexical environment`를 `foo`로 결정된 이후이다. 때문에, `bar`의 생성과 직접적인 관련이 없는 `global`에서 아무리 호출하더라도 여전히 `foo`에서 `color`를 찾는 것이다.<br>
이런 `bar(또는 baz)`와 같은 함수를 우리는 클로저라고 부른다.

![closure](https://cloud.githubusercontent.com/assets/12269563/15634032/6cf112dc-25f5-11e6-874c-3107235c777c.png)

여기에서 다시한번 강조하지만 JS의 스코프는 렉시컬 스코프, 즉 이름의 범위는 소스코드가 작성된 그 문맥에서 바로 결정되는 것이다.

추가로, `foo`의 렉시컬환경 인스턴스는 `foo();`수행이 끝난 이후 GC가 회수해야 하는데 사실을 그렇지 않다.
앞에 설명했듯 `bar`는 여전히 바깥 렉시컬 환경인 `foo`의 렉시컬 환경을 계속 참조하고있고, 이 `bar`는 `baz`가 여전히 참조하고 있기 때문이다.(`baz(=bar) -> foo`)

![gc-closure](https://cloud.githubusercontent.com/assets/12269563/15634093/96894122-25f6-11e6-909e-66f5acb5dedb.png)

<br>
### 유명하고 또 유명한 반복문 클로저

```js
function count() {
    var i;
    for (i = 1; i < 10; i += 1) {
        setTimeout(function timer() {
            console.log(i);
        }, i*100);
    }
}
count();
```

이 코드는 1, 2, 3, ... 9를 0.1초마다 출력하는것이 목표였는데, 결과는??<br>
`10`이 9번 출력된다.<br>
왜일까?

`timer`는 클로저로 언제 어디서 어떻게 호출되던지 항상 상위 스코프인 `count`에게 `i`를 알려달라고 요청할 것이다.

그리고 `timer`는 0.1초후 호출된다.<br>
첫 0.1초가 지날동안 이미 `i`는 `10`이 되었다.

`timer`는 호출될때마다 항상 `count`에게 `i`를 요청하고 `count`는 이미 `10`이 되어버린 `i`만 알려주는 것이다.


<br>
그럼 의도대로 1~9까지 차례대로 출력하고 싶으면 어떻게 해야할까?

1. 새로운 스코프를 추가하여 반복시마다 그곳에 각각 따로 값을 저장하는 방식
2. ES6에서 추가된 블록 스코프를 이용하는 방식

이렇게 두 가지가 있을 것이다.<br>
다음 코드는 원래 의도대로 동작한다.

1.
```js
function count() {
    var i;
    for (i = 1; i < 10; i += 1) {
        (function(countingNumber) {
            setTimeout(function timer() {
                console.log(countingNumber);
            }, i * 100);
        })(i);
    }
}
count();
```

2.
```js
function count() {
    'use strict';
    for (let i = 1; i < 10; i += 1) {
        setTimeout(function timer() {
            console.log(i);
        }, i * 100);
    }
}
count();
```

## Reference
* 니시오 히로카즈, 『코딩을 지탱하는 기술』, 김완섭, 비제이퍼블릭(2013)
* 니콜라스 자카스, 『JavaScript for Web Developers』, 한선용, 인사이트(2013)
* 카일 심슨, 『You don't know JS - 스코프와 클로저』, 최병현, 한빛미디어(2015)
* ECMAScript 2015 Language Specification, http://www.ecma-international.org/ecma-262/6.0/
* Wikipedia, 『Scope』, https://en.wikipedia.org/wiki/Scope_(computer_science)
* 『Temporal dead zone and errors with let』 <br>
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let
* 『var, let, const』 <br>
https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75