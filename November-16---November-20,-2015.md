# Weekly Magazine
* [Javascript Weekly] [Issue 259 — November 20, 2015](http://javascriptweekly.com/issues/259)
* [HTML5 Weekly] [Issue 215 — November 18, 2015](http://html5weekly.com/issues/215)
* [Node Weekly] [Issue 113 — November 19, 2015](http://nodeweekly.com/issues/113)

<br>

# Weekly Pick!
### 클로저는 마법이 아니다.

> 원문<br>
http://renderedtext.com/blog/2015/11/18/closures-are-not-magic/?utm_source=javascriptweekly&utm_medium=email

<br>

몇 년 전, 내가 아직 고등학생일 때 어떤 친구가 클로저의 개념에 대해 알려줬었다.
나는 그 친구가 이야기하는 것의 일부 조차도 이해하지 못했지만 클로저에 대해 말하는 그 친구는 뭔가 멋있어 보였다. 나에게 이것은 일종의 마법처럼 느껴졌고 구글링도 도움이 되진 못 했다. 내가 찾을 수 있었던 것은 모두 과학논문들이었고 고등학생이 이해하기엔 너무 힘든 내용들이었다.

예전 프로그래밍과 씨름하던 고등학생 때를 생각하며 가끔 웃곤 한다. 이 아티클은 쉬운 단어들로 클로저에 대해 설명하려고 한다. 어릴 적 고등학생 때의 나에겐 도움이 될 것이다.

### 발생횟수 세기

우선 클로저를 이용해 쉽게 해결할 수 있는 작은 문제부터 시작하자.

특정 횟수를 세는 기능이 필요하다고 가정하자. 이 기능은 우리의 코드의 실행을 추적하거나 특정 이슈들을 디버그할 때 도움이 될 수 있다. 예를 들어 아래와 같이 사용할 수 있다.

``` javascript
increment();  // Number of events: 1
increment();  // Number of events: 2
increment();  // Number of events: 3
```

위의 예제에서 볼 수 있듯 `increment()`함수를 실행할때마다 화면에 "Number of events: X"라는 메세지를 출력하게 된다. 

간단하게 이런 함수를 작성해보면 아래와 같다.

``` javascript
var counter = 0;

function increment() {
  counter = counter + 1;

  console.log("Number of events: " + counter);
}
```

### 다중 카운터

위의 코드는 꽤 단순하다. 그런데 두번째 카운트가 필요할때는 문제가 발생하게된다.
물론 아래의 예제와 같이 카운터의 로직 자체를 분리해 중복 구현할 수 있다.(하지만 분명 개선될 여지가 있다.)

``` javascript
var counter1 = 0;

function incrementCounter1() {
  counter1 = counter1 + 1;

  console.log("Number of events: " + counter1);
}

var counter2 = 0;

function incrementCounter2() {
  counter2 = counter2 + 1;

  console.log("Number of events: " + counter2);
}

incrementCounter1();  // Number of events: 1
incrementCounter2();  // Number of events: 1
incrementCounter1();  // Number of events: 2
```

위의 코드는 불필요한 중복으로 고통받고 있다. 이 방법으로는 카운터를 더이상 늘리기도 힘들것이다.
그래서 우리는 다른 더 나은 방법을 생각해 봐야 한다.

### 우리의 첫번째 클로저를 소개한다.

우리가 위의 예제에서 새로운 카운터로 만들때 하고 싶은것은 코드의 중복없이 카운터를 추가 할수 있게 함수를 묶는 것이다. 아래 클로저를 이용한 예제가 있다.

``` javascript
function createCounter() {
  var counter = 0;

  function increment() {
    counter = counter + 1;

    console.log("Number of events: " + counter);
  }

  return increment;
}
```

어떻게 동작하는지 살펴보자, 우린 두개의 카운터를 만들고 두가지의 다른 상황에서 각자 독립적으로 카운트하도록 사용할것이다.

``` javascript
var counter1 = createCounter();
var counter2 = createCounter();

counter1(); // Number of events: 1
counter1(); // Number of events: 2

counter2(); // Number of events: 1

counter1(); // Number of events: 3
```

약간 복잡해 보일수 있는데 사실 매우 간단하다. 그냥 구현 로직을 작고 쉽게 소화할 수 있는 단위로 분리하기만 하면 된다. 어떻게 구현했는지 살펴보자

* 첫째로 `counter`라는 이름의 로컬 변수를 만든다.
* 두번째로 `increment`라는 로컬 함수를 만들고 그함수는 counter변수의 값을 증가시킨다. 아마 펑션을 값으로 다루는 함수형 랭귀지를 다뤄보지 않았다면 이런 코드는 좀 이상해 보일수 있다. 그러나 이것은 완벽하게 정상적이고 약간의 연습을 통해 금방 익숙해질 수 있다.

여기서 알아야할 점있다. `creatCounter()`의 구현은 우리의 기존 카운터의 구현과 거이 비슷해 보인다.
차이점은 구현이 함수 본체에 감싸져있고, 봉인되어졌다는 사실이다. 이런 구조를 바로 **클로저**라고 부른다.

이제 복잡한 부분이다.

* `createCounter()`의 마지막 단계에서 `increment`라는 로컬 함수를 리턴한다. 주의할점은 리턴되는것은 함수를 실행한 결과가 아니라 함수 자체를 리턴한다는 것이다.

다시 말하면 아래의 코드로 새로운 카운터를 만들게 되면 실질적으로는 새로운 함수를 만들게 되는 것이다.

``` javascript
// fancyNewCounter is a function in this scope

var fancyNewCounter = createCounter();
```

이것이 바로 클로저의 힘이다. `createCounter()`로 만들어지는 모든 함수들은 그들 자신이 만든 `counter` 변수의 값을 변경한다. 다시 말하면 리턴된 함수는 그함수가 만들어질때의 환경을 기억하고 있다는 것이다.

또하나 중요한점은 내부의 `counter` 변수는 각각 독립적이다. 예를들어 두개의 카운터가 만들어졌다면 각각의 카운터는 개별적인 counter변수를 클로저안에 가지고 있다는 것이다.

위 두가지 내용을 확인해보자.


각 카운터는 **1**부터 시작한다.

``` javascript
var counter1 = createCounter();
counter1(); // Number of events: 1
counter1(); // Number of events: 2

var counter2 = createCounter();
counter2(); // Number of events: 1
```

그리고 두번째 카운터는 첫번째 카운트의 값에 영향을 주지 않는다.

``` javascript
counter1(); // Number of events: 3
```

### 카운터에 이름을 짓자.

"Number of events: x"라는 메세지도 괜찮긴 한데 메세지가 어떤 상황을 카운팅하는건지 설명할수있으면 더 도움이 될것이다. 예를들어 카운터에 이름을 추가 할수있으면 멋질것이다. 아래와 같이 말이다.

``` javascript
var catCounter = createCounter("cats");
var dogCounter = createCounter("dogs");

catCounter(); // Number of cats: 1
catCounter(); // Number of cats: 2
dogCounter(); // Number of dogs: 1
```

이건 단순하게 우리의 클로저에 인자를 전달하는것으로 구현할 수 있다.

``` javascript
function createCounter(counterName) {
  var counter = 0;

  function increment() {
    counter = counter + 1;

    console.log("Number of " + counterName + ": " + counter);
  }

  return increment;
}
```

Nice! `createCounter()` 구현을 살펴보면 흥미로운 부분을 찾아볼 수 있는데 클로저는 로컬변수인 `counter`만 기억하는것이 아니고 함수에 넘겨진 인자들도 기억할 수 있다

### 퍼블릭 인터페이스 개선

퍼블릭 인터페이스라 함은 카운터를 이용하는 방법을 뜻한다. 만들어진 카운터가 실행될 때마다 자신의 값을 증가하는 함수인것은 직관적이지가 않다.

다음의 코드가 좀더 간단할 것이다.

``` javascript
var dogCounter = createCounter("dogs");

dogCounter.increment(); // Number of dogs: 1
```

이렇게 구현해 보자

``` javascript
function createCounter(counterName) {
  var counter = 0;

  function increment() {
    counter = counter + 1;

    console.log("Number of " + counterName + ": " + counter);
  };


  return { increment : increment };
}
```

상단의 코드에서는 볼수 있듯 클로저안의 모든 펑션을 담고 있는 객체를 리턴 하게 된다. 말하자면 우리의 클로저가 응답할 수 있는 메세지의 종류를 정의 하는것 이다.

### decrement 추가

이제 우리의 카운터에 감소 함수를 추가 해보자.

``` javascript
function createCounter(counterName) {
  var counter = 0;

  function increment() {
    counter = counter + 1;

    console.log("Number of " + counterName + ": " + counter);
  };

  function decrement() {
    counter = counter - 1;

    console.log("Number of " + counterName + ": " + counter);
  };

  return {
    increment : increment,
    decrement : decrement
  };
}

var dogsCounter = createCounter("dogs");

dogsCounter.increment(); // Number of dogs: 1
dogsCounter.increment(); // Number of dogs: 2
dogsCounter.decrement(); // Number of dogs: 1
```

### 카운터의 행동을 은닉

상단의 코드는 두개의 중복된 코드라인을 가지고있다. 바로 `console.log`를 사용하는 부분이다. 명시적으로 카운터의 값을 표시해준다는 함수를 만들면 좋을것이다. 이 함수를 `display`라고 이름짓자.

``` javascript
function createCounter(counterName) {
  var counter = 0;

  function display() {
    console.log("Number of " + counterName + ": " + counter);
  }

  function increment() {
    counter = counter + 1;

    display();
  };

  function decrement() {
    counter = counter - 1;

    display();
  };

  return {
    increment : increment,
    decrement : decrement
  };
}

var dogsCounter = createCounter("dogs");

dogsCounter.increment(); // Number of dogs: 1
dogsCounter.increment(); // Number of dogs: 2
dogsCounter.decrement(); // Number of dogs: 1
```

`display`함수는 `increment`와 `decrement`함수와 비슷하게 보이는데 실제로는 크게 다르다! 리턴되는 객체에 포함시키지 않았다. 그렇기때문에 아래와 같은 코드는 실패하게 된다.

``` javascript
var dogsCounter = createCounter("dogs");

dogsCounter.display(); // ERROR !!!
```

`display()`함수를 클로저 외부 세계로 부터 격리시킨것이다. 이 함수는 `createCounter()`내부에서만 사용할 수 있다.

### 추상 데이터 타입

지금까지 내용으로 알 수 있듯, 우리는 클로저를 이용해 쉽게 추상 데이터 타입을 만들 수 있다. 예를 들면 스택을 클로저를 이용해 구현 할 수 있다.

``` javascript
function createStack() {
  var elements = [];

  return {
    push: function(el) { elements.unshift(el); },
    pop: function() { return elements.shift(); }
  };
}

var stack = createStack();

stack.push(3);
stack.push(4);
stack.pop(); // 4
```

Note: 클로저는 자바스크립트에서 스택을 구현하기에 적합하지 않을것이다. 프로토타입을 이용하는것이 메모리적인 측면에서 더 효율적일 것이다.

### 클로저와 OOP

객체지향 프로그래밍을 한번이라도 해본적이 있는 사람이라면, 위의 코드들은 클래스, 객체, private/public 메소드 등을 떠울리게 할것이다.

클로저는 일종의 클래스와 비슷하게 데이터와 그것을 다룰 함수들을 연결 해준다. 일반적으로 클로저를 사용했던 부분들은 클로저를 이용해서도 구현할 수 있다.


### 끝으로

클로저는 프로그래밍 랭귀지의 훌륭한 요소이다. 자바스크립트에선 멤버의 은닉을 위해서 손쉽게 사용할 수 있고
클래스로 처리하기엔 좀 과하다 느끼는 간단한 구조에도 사용될수 있다.
