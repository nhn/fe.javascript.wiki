## Weekly Magazine
* [Javascript Weekly] [Issue 274 — Mar 12, 2016](http://javascriptweekly.com/issues/274)
* [HTML5 Weekly] [Issue 230 — Mar 10, 2016](http://html5weekly.com/issues/230)
* [Node Weekly] [Issue 128 — Mar 11, 2016](http://nodeweekly.com/issues/128)

<br>

## Weekly Pick!
# 자바스크립트의 스코프와 클로저

일반적으로 프로그래밍에서는 변수나 함수의 이름에 의미를 부여하여, 프로그램을 보다 쉽게 이해할 수 있도록 한다.<br>
또한 이름을 통해 값을 저장하고, 다시 가져와 쓰고 수정한다.

그럼 변수와 함수의 이름은 어디에 저장할까? 어떻게 찾아쓸까?<br>
이름과 값의 대응표를 만들어 저장하고 나중에 다시 찾아 쓸 수 있게하는 잘 정의된 규칙이 필요할 것이다. 이런 규칙을 '스코프'라고 부른다.<br>

그리고 자바스크립트는 이런 스코프 규칙을 이용해 '클로저'라 부르는 함수를 만든다.<br>
이 클로저는 개발자가 코드를 작성하면서 의도적으로 사용하기도 하고, 의도 없이 사용되기도 하면서 굉장히 자주 마주하게 된다.

<br>
## 스코프
스코프는 이름과 값의 대응표를 다루는 잘 정의된 규칙이다.<br>
궁극적으로는 동일한 이름들의 충돌을 피하기 위해 사용하는 것이고, 이를 위해 대응표의 유효 범위를 만들고 제한한다.<br>
**자바스크립트는 기본적으로 함수 레벨의 렉시컬 스코프를 가진 언어이다.**

<br>
## 동적 스코프 vs 렉시컬 스코프(정적 스코프)
위키피디아를 보면 동적 스코프(Dynamic scope)와 렉시컬 스코프(Lexical scope)를 다음과 같이 정의하고 있다.

* 동적스코프
    > The name resolution depends upon the program state when the name is encountered which is determined by the execution context or calling context.

* 렉시컬스코프 (정적스코프(Static scope) 또는 수사적스코프(rhetorical scope))
    > The name resolution depends on the location in the source code and the lexical context, which is defined by where the named variable or function is defined.

```
Reference: https://en.wikipedia.org/wiki/Scope_(computer_science)
```

동적 스코프에서 이름의 범위는 런타임 도중의 실행 컨텍스트나 호출 컨텍스트에 의해 결정되고,<br>
렉시컬 스코프에서는 소스코드가 작성된 그 문맥에서 결정 된다.<br>

조금 더 쉽게 설명하면,<br>
동적 스코프에서 함수를 호출하면 그 함수에 맞는 새로운 대응표를 만들고, 끝날 때 제거한다.<br>
렉시컬 스코프에서는 함수의 호출과 관계없이 각각 대응표가 이미 따로 존재하고 보통은 런타임에 변하지 않는다.<br>
(자바스크립트는 런타임에 렉시컬 스코프를 수정할 수 있는 방법들(`eval`, `with`)이 있지만, 권장하지 않는다.)

동적 스코프와 렉시컬 스코프는 자바스크립트와 Perl의 비교로 조금 더 명확하게 알 수 있다.

Perl (동적스코프)
```perl
$x = "global";

sub foo {
    local $x = "local";
    $bar();
}

sub bar {
    print "$x\n";
}

$foo(); # local
$bar(); # global
```

Javascript (렉시컬 스코프)
```js
var x = 'global';

function foo() {
    var x = 'local';
    bar();
}

function bar() {
    console.log(x);
}

foo(); // global
bar(); // global
```

**자바스크립트는 단순하고 익숙한 렉시컬 스코프를 갖는다.**

*참고로 자바스크립트에서 `this`키워드의 레퍼런스 바인딩 메커니즘은 동적스코프와 비슷하다.*

<br>
## 블록 스코프 vs 함수 스코프
자바스크립트는 전통적으로 함수 레벨 스코프를 지원해왔고, 얼마전까지도 블록 레벨 스코프 변수는 지원하지 않았다.<br>
하지만 가장 최신 명세인 ES6(ECMAScript 6)부터 블록레벨 스코프 변수를 지원하기 시작했다.

아래 예시들로 자바스크립트의 함수 레벨 스코프와 블록 레벨 스코프를 표현하였다.

### 함수 스코프
아래 코드에서 자바스크립트는 문제없이 `blue`를 출력한다.

```js
function foo() {
    if (true) {
        var color = 'blue';
    }
    console.log(color); // blue
}
foo();
```

만약 블록레벨 스코프 언어였다면 `color`변수는 `if`문이 끝날때 파괴되고, `console.log`에서 잘못된 참조로 에러가 발생한다.<br>
그렇지만 자바스크립트는 함수레벨의 스코프이기 때문에 `color`변수는 `foo` 함수 내부 어디에서든 참조할 수 있다.

### 블록 스코프
그럼 블록 스코프는 어떻게 사용할 수 있을까?<br>
ES6의 `let`키워드는 변수를 블록 스코프로 사용한다.

```js
function foo() {
'use strict';
    if(true) {
        let color = 'blue';
        console.log(color); // blue
    }
    console.log(color); // ReferenceError: color is not defined
}
foo();
```
예상대로 `color`는 `if`블록에서 살아있고, `if`블록을 빠져나오는 순간 파괴됐다.

### `var` vs `let`
이제 자바스크립트에서 블록이든 함수든 결코 유일한 스코프 레벨(단위)이 아니다.<br>
`var`든 `let`이든 결국 같이 공존하는 기능이고 또 서로 다르기에 필요한 상황에 알맞게 사용할 줄 알아야 한다.

<br>
## 중첩 스코프(스코프 체인 또는 스코프 버블)
실제 자바스크립트의 스코프는 언어 명세에서 렉시컬 환경(`Lexical environment`)과 환경 레코드(`Environment Record`)라는 개념으로 표현하고 있다.
> 6.2.5 The Lexical Environment and Environment Record Specification Types<br>
The Lexical Environment and Environment Record types are used to explain the behaviour of name resolution in nested functions and blocks. These types and the operations upon them are defined in 8.1.
>
> http://www.ecma-international.org/ecma-262/6.0/index.html#sec-lexical-environment-and-environment-record-specification-types

앞에서 설명한 대응표가 환경 레코드와 같다고 볼 수 있고, 렉시컬 환경은 이 환경 레코드와 상위 렉시켤 환경(Outer lexical environment)에 대한 참조로 이루어진다.<br>
현재-렉시컬 환경의 대응표(환경 레코드)에서 변수를 찾아보고, 없다면 상위 렉시컬 환경으로 올라가서 찾아보는 식으로 중첩 스코프가 가능해진다.<br>

이 중첩 스코프 탐색은 해당하는 이름을 찾던가 아니면 상위 렉시컬 환경 참조가 `null`이 될때 탐색을 멈춘다.

```js
var globalColor = 'red';

function foo() {
    var fooColor = 'blue';

    function bar() {
        var barColor = 'bar';
    }
}
```
![lexical](https://cloud.githubusercontent.com/assets/12269563/13733153/7c48ef98-e9d2-11e5-9e3c-8e801721b9ec.png)

참고: `ECMA-262 Edition 3`를 보면 자바스크립트의 스코프적 특징은 `실행컨텍스트(Execution context)`의 `Scope chain`, `Activation Object`등의 개념을 사용하여 설명하였고, 이 설명들이 전반적으로 널리 알려졌지만, 이 다음 명세인 `ECMA262 Edition 5`부터는 `Lexical Environment`, `Environment Record`개념으로 스코프를 설명하고 있다.

<br>
## 호이스팅
기본적으로 전통적인 자바스크립트 스코프의 특징은 다음 두 가지라는 것을 알았다.
* 렉시컬 스코프
* 함수 레벨 스코프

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
>
> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let

<br>
## 클로저(Closure)

클로저는 다른 함수의 스코프에 있는 변수에 접근 가능한 함수이다. 조금 더 자세히 설명하자면,<br>
함수가 속한 렉시컬 스코프를 기억하여 함수가 그 렉시컬 스코프 밖에서 실행될 때에도 그 전에 기억하고 있던 렉시컬 스코프에 접근하는 함수이다.

> 함수레벨의 렉시컬스코프에 대한 특징을 잘 이해하고 있다면,<br>
> 클로저는 그냥 우리가 숨을 쉬는것처럼 당연한 현상으로 느껴질 것이다.

라고 "카일 심슨"이라는 아저씨가 책에서 말했지만 사실 자바스크립트 초보입장에서는 절대 절대 그렇지 않다.

개인적인 생각으로 아마 어렵게 느껴지는 부분은 클로저가 생기는 현상보다는, 단순히 "클로저"라는 단어에 대한 의미를 정확히 구분하고 있지 못해서가 아닐까 한다.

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

`bar`함수는 클로저일까 아닐까?<br>
일단 `bar`는 `foo`안에 속하기 때문에 `foo`스코프에서 닫힌다.<br>
렉시컬 스코프의 특징으로 `bar`가 `foo`스코프 외부에서 수행되더라도 `foo`의 `color`를 정확히 참조할 것이다.<br>
그럼 클로저라 볼 수 있지 않을까?<br>
**사실 자바스크립트에서 활용하는 클로저라 하기에는 약간 거리가 있다. 단순하게 코드만 보면 `bar`는 앞에서 설명한 스코프체인을 통해 `color`를 참조한것일 뿐 그 이상, 그 이하도 아니다.**

대신 다음 코드는 클로저를 명확하게 표현한다.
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

1. `bar`는 `color`를 찾아 출력한다.
2. `color`는 `bar`에서 정의되지 않았으니 그냥 바깥 스코프인 `foo`에게 `color`좀 달라고 요청해야겠다고 결정한다.
3. `bar`를 `global`의 `baz`란 이름으로 데려온다.
4. `global`에서 `baz(=bar)`를 호출했다.
5. `bar`는 2번에서 결정한것처럼 `foo`한테 `color`좀 달라고 한다. `foo`는 자신의 `color`인 `'blue'`를 보내준다.
6. 때문에 당연히 `blue`가 출력된다.

이게 바로 클로저다.<br>
1~6번만 보면, "이 당연하게 왜?"라고 생각할 수 있다.<br>
여기에서 중요한 부분은 3번과 4번이다. **`bar`는 원래 코드의 렉시컬 스코프에서 완전히 벗어나 호출됐다.**<br>
하지만 이미 `outer lexical environment`는 2번에서 `foo`로 결정됐기 때문에, 다른 스코프인 `global`에서 아무리 호출하더라도 여전히 `foo`에게 `color`를 달라고 요청한다.<br>
이런 `bar`와 같은 함수를 클로저라고 부른다.<br>
(그럼 만약 `foo`에도 `color`가 없다면 어떻게 될까? 클로저일까 아닐까?)

다시한번 강조하지만 JS의 스코프는 렉시컬 스코프, 즉 이름의 범위는 소스코드가 작성된 그 문맥에서 이미 결정되는 것이다.

추가로 `foo`의 렉시컬환경 인스턴스는 `foo();`수행이 끝난 이후 GC가 회수해야 하는데 사실을 그렇지 않다.
앞에 설명했듯 `bar`는 여전히 바깥 렉시컬 환경인 `foo`의 렉시컬 환경을 계속 참조하고있고, 이 `bar`는 `baz`가 여전히 참조하고 있기 때문이다.(`baz(=bar) -> foo`)

### 유명하고 또 유명한 반복문 클로저

```js
function count() {
    var i;
    for (var i = 1; i < 10; i += 1) {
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

그럼 의도대로 1~9까지 차례대로 출력하고 싶으면 어떻게 해야할까?

1. 새로운 스코프를 추가하여 반복시마다 그곳에 각각 따로 값을 저장하는 방식
2. ES6에서 추가된 블록 스코프를 이용하는 방식

이렇게 두 가지가 있을 것이다.<br>
다음 코드는 원래 의도대로 동작한다.

1.
```js
function count() {
    var i;
    for (var i = 1; i < 10; i += 1) {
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
