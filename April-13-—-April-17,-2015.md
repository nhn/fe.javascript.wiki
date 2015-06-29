# Weekly Magazine
* [Javascript Weekly] [Issue 228 — April 17, 2015](http://javascriptweekly.com/issues/228)
* [HTML5 Weekly] [Issue 184 — April 15, 2015](http://html5weekly.com/issues/184)
* [Node Weekly] [Issue 82 - April 16, 2015](http://nodeweekly.com/issues/82)

<br><br>
# Weekly Pick!
### ES6/Harmony의 arrow function 소개

    ES6 arrow functions, syntax and lexical scoping

> 원문<br>
http://toddmotto.com/es6-arrow-functions-syntaxes-and-lexical-scoping/?utm_source=javascriptweekly&utm_medium=email

### 요약 내용

ES6/Harmony의 arrow function 소개.
(`function` 키워드 없이 `=>` 를 사용하는 함수 정의 문법)
 
arrow function  에 대해서 실제로 어떤 일을 하는지 본격적으로 알아보기 전에, 무엇이 arrow function 이 아닌지부터 알아보자. arrow  function 은 function 키워드를  대체하는게 전혀 아니다. 무슨 뜻이냐면, function 키워드를 전부 찾아서 replace 시키면 제대로 동작하지 않는다는 얘기다.
 
만약  Javascript Scope 가 동작하는 것에 대하여 충분히 알고 있고, lexical scope , this 키워드, call(), apply(), bind() 와 같은 Prototype method 에 대해  잘 이해하고 있다면 계속 읽어도 좋다.
 
MDN 에서 arrow function이 어떻게 구성되는지 살펴보자.

```javascript 
// example 1
([param] [, param]) => {
  statements
}
 
// example 2
param => expression
```

원래의 Javascript (ES5) 에서는 같은 코드가 이렇게 될 것이다.

```javascript
// example 1
function ([param] [, param]) {
  statements
}
 
// example 2
function (param) {
  return expression
}
```

example1 에서 다른점은 `function` 키워드가 제거되고 매개변수 뒤에 `=>` 가 붙는 것이다. example2 에서는 function 이 한줄로 줄어들었다. 이건 한줄짜리 표현식을 return 하는 function 에 사용하기 좋다. (_리턴값이 반드시 존재하고 한줄로 표현가능할 때 사용_)
 
### 힌트: arrow 는 익명함수

Arrow function 은 항상 익명함수이다. ES6 에서 이렇게 할 수 없다는 말이다.

```javascript
// ES5
function doSomething() {
  //...
}
```
 
이렇게 하는 대신, 변수에 arrow 익명함수를 할당할 수 있다.

```javascript
// ES6
var doSomething = () => {
  //...
}
```
 
좀더 살펴보자.
 
### 문법: 한줄 표현식 (single line expressions)
 
위에서 잠깐 살펴본 한줄표현식에 대해 좀더 멋진 활용예를 살펴보자.
Array.prototype.map 을 사용하여 Array를 반복하는 구식 ES5 예제를 보자.

```javascript
var numbers = [1,2,3,4,5];
var timesTwo = numbers.map(function (number) {
  return number * 2;
});
console.log(timesTwo); // [2, 4, 6, 8, 10]
```
 
arrow function 을 사용해서 한줄로 줄일 수 있다. 많은 타이핑을 절약해주고, 개인적으로 실제로 가독성도 높여준다고 생각한다.(이 코드가 하나의 명확한 역할을 한다는 걸 더 잘 보여줌)

```javascript
var numbers = [1,2,3,4,5];
var timesTwo = numbers.map((number) => number * 2);
console.log(timesTwo); // [2, 4, 6, 8, 10]
```
 
### 문법: 단일 매개변수 함수
 
arrow function 은 매개변수가 단 하나일때 괄호를 생략할 수도 있다. 위의 예제중 마지막 코드를 살펴보자.
 
```javascript
numbers.map((number) => number * 2);
```
 
(number)의 괄호를 제거하면 이렇게 된다.

```javascript
numbers.map(number => number * 2);
```
 
이 문법은 처음 보면 멋지고 더 명확해 보이지만, 다들 알다시피 어플리케이션은 커지고 코드는 늘어나니깐, 두통(문법을 까먹거나, 매개변수가 두개 이상일때 괄호를 넣어야 한다는 것을 모르는 개발자들로 인한)을 방지하기 위해서 웬만하면 매개변수가 하나일때도 괄호를 사용하는 습관을 들이길 권한다. 

```javascript
// we still rock with ES6 
numbers.map((number) => number * 2);
```

### Functionality: lexical scoping "this"
 
이제 arrow function 의 이점과 execution context 상에서의 구현을 살펴보자.
 
일반적으로 ES5 에서는 함수의 다른 scope 에서 this 값을 가져와서 execution context 를 변경하기 위해서 Function.prototype.bind 같은 함수를 사용한다. 주로 다른 scope 안에 있는 콜백에서 쓰일 것이다.
 
Angular 에서 나는 Controller 가 `this`를 이용해 자신을 참조하게 하기 위해 `controllerAs` 문법을 이용한다(예제 확인). 여기서 function 안에 있는 `this` 값은 변할 수 있기 때문에  `that = this` 이나 `.bind` 를 사용한다.

```javascript
function FooCtrl (FooService) {
  this.foo = 'Hello';
  FooService
  .doSomething(function (response) {
    this.foo = response;
  });
}
```

`this.foo = response;`는 다른 context 에서 실행되므로 는 제대로 동작하지 않을 것이다. this 를 변경하려면 다음처럼 `.bind(this)` 를  사용한다.

```javascript
function FooCtrl (FooService) {
  this.foo = 'Hello';
  FooService
  .doSomething(function (response) {
    this.foo = response;
  }.bind(this));
}
```
 
당신은 어쩌면 최상위 this 에 대한 참조를 유지하는 것에 익숙할지도 모른다. 특히 여러 context가 중첩된 상황에서는 수많은 bind(this) 와 그에따른 시간낭비를 안하는 게 낫다(bind는 엄청 느리다). 그럴땐  that = this 를 사용한다.

```javascript
function FooCtrl (FooService) {
  var that = this;
  that.foo = 'Hello';
  FooService
  .doSomething(function (response) {
    that.foo = response;
  });
}
```
 
arrow function 을 쓰면 좀더 나은 방법이 있는데, 필요하다면 scope 를 상속받을 수 있게 해준다. 첫번째 예제를 다음과 같이 바꾸면 this 값이 제대로 동작할 것이다. (_아래 예제와 원문의 댓글을 보니 arrow function 은 무조건 scope를 상속하는 듯_)

```javascript
function FooCtrl (FooService) {
  this.foo = 'Hello';
  FooService
  .doSomething((response) => { // woo, pretty
    this.foo = response;
  });
}
```


그다음 멋진 한줄 표현식으로 좀더 리팩토링을 하면, git에 푸시하고 퇴근할 수 있다.

```javascript
function FooCtrl (FooService) {
  this.foo = 'Hello';
  FooService
  .doSomething((response) => this.foo = response);
}
```
 