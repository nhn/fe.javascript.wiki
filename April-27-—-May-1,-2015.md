# Weekly Magazine
* [Javascript Weekly] [Issue 230 — May 1, 2015](http://javascriptweekly.com/issues/230)
* [HTML5 Weekly] [Issue 186 — April 29, 2015](http://html5weekly.com/issues/186)
* [Node Weekly] [Issue 84 - April 30, 2015](http://nodeweekly.com/issues/84)

<br><br>
# Weekly Pick!
### "당신은 배열을 어떻게 순회하는가?"

    ES6 In Depth : Iterators and the for-of loop

> 원문<br>
https://hacks.mozilla.org/2015/04/es6-in-depth-iterators-and-the-for-of-loop/?utm_source=javascriptweekly&utm_medium=email


<br><br>
당신은 배열을 어떻게 순회하는가? <br>
20년전 자바스크립트가 소개되었을 때 당신은 이렇게 했을 것이다.

```javascript
for (var index = 0; index < myArray.length; index++) {
  console.log(myArray[index]);
}
```

ES5 이후로 당신은 내장된 forEach 메소드를 사용할 수 있다.

```javascript
myArray.forEach(function (value) {
  console.log(value);
});
```

이게 좀더 짧은데, 여기에는 작은 결점이 있다.<br>
당신은 break 선언문을 통해 루프를 빠져나오거나
return 선언문을 통해 둘러싼 함수로부터 return할 수가 없다.
만약 딱 for 루프같은 문법으로 배열의 요소들을 루프시킬 수 있으면 참 멋질텐데.

for-in 루프는 어떤가?

```javascript
for (var index in myArray) {    // don't actually do this
  console.log(myArray[index]);
}
```

이건 몇가지 이유로 나쁜 생각이다.

- 이 코드에서 index에 할당된 값은 문자열 "0", "1", "2" 등이며, 실제 숫자가 아니다. 아마 문자열 연산을
  원하는게 아닐테니 ("2" + 1 = "21"), 불편하긴 할 것이다.
- 루프문 내부는 배열 요소들 뿐만이 아니라, 누군가가 추가했을지도 모르는 다른 프라퍼티까지 실행할 것이다. 예를 들어 당신의
배열이 `myArray.name` 이라는 프로퍼티를 가지면, 이 루프는 index == 'name'인 채로 한번더 실행할 것이다. 심지어
배열의 prototype chain에 있는 프로퍼티들도 마찬가지다.
- 가장 놀라운 점은, 어떤 경우에는 이 코드가 배열의 요소들을 임의의 순서로 루프시킬 수도 있다는 것이다.

간단히 말해, `for-in`은 문자열 키를 가진 일반 Object 객체들을 위해 만들어졌다. Array에 사용하기엔 썩 좋지 않다.


### 강력한 for-of 루프

저번주에 내가 ES6는 당신이 이미 작성한 자바스크립트 코드를 망가뜨리지 않을거라고 약속했던 것을 기억해보라. 글쎄, 수백만 개의
웹사이트들은 `for-in` 에 의존하고 있다 - 심지어 배열일 경우에도. 그래서 배열을 사용할 때 `for-in`을 좀더 쓸모있도록
고치려는 논점은 없었다. ES6가 문제를 개선하기 위한 유일한 방법은 새로운 루프 문법을 추가하는 것이었다.

그래서 이게 나왔다.

```javascript
for (var value of myArray) {
  console.log(value);
}
```

음. 그다지 인상적인것 같지는 않다. 그런가? 글쎄, `for-of`가 멋진 기교를 몰래 준비해뒀는지 아닌지 살펴보겠다.
일단은, 다음사항만 기억해두자.

- 지금까지는 배열의 요소를 루프시키는 가장 간결하고 직접적인 문법이다.
- 모든 `for-in`의 함정들을 피해간다.
- `forEach()`와 다르게, `break`, `continue`, `return`과 함께 동작한다.

`for-in` 루프는 객체의 프로퍼티들을 루프시킨다.  
`for-of` 루프는 데이터 (배열내의 value들 같은)를 루프시킨다.

하지만 이게 다가 아니다.

### 다른 컬렉션들도 for-of 를 지원한다

`for-of`는 단지 배열을 위한게 아니다. DOM의 `NodeList`같은 대부분의 유사배열 객체들에도 동작한다.
또한 문자열에도 동작하는데, 문자열을 유니코드 문자의 배열로 취급한다.

```javascript
for (var chr of "😺😲") {
  alert(chr);
}
```

또한, `Map`과 `Set` 객체에도 동작한다.

아, 죄송. `Map`과 `Set`에 대해 들어본 적이 없나? 음, 이것들은 ES6에서 새로 나왔다. 이것들에 대해서는 언젠가
전체 포스트로 다루겠다. 만약 다른 언어에서 `map`이나 `set`을 사용해본 적이 있다면, 별로 놀라울 건 없을 것이다.

예를 들어 `Set` 객체는 중복을 제거하는데에 좋다.

```javascript
// make a set from an array of words
var uniqueWords = new Set(words);
```

`Set`을 갖게 되면, 아마 내용들을 루프시키고 싶을 것이다. 쉽다.

```javascript
for (var word of uniqueWords) {
  console.log(word);
}
```

`Map`은 약간 다르다. 내부의 데이터들은 키-밸류 쌍으로 이루어져 있어서, `destructuring`을 사용해
키와 밸류를 두개의 분리된 변수로 쪼개고 싶을 것이다.

```javascript
for (var [key, value] of phoneBookMap) {
  console.log(key + "'s phone number is: " + value);
}
```

`Destructuring` 은 ES6의 또다른 새로운 기능이며, 다음에 블로그 글로 쓰기 좋은 주제이다. 꼭 쓸거다.

이제 감이 좀 왔을거다. 자바스크립트는 이미 몇가지 콜렉션 클래스들을 갖고 있고, 몇가지 더 생길 예정이다.
`for-of`는 이 모든 것들을 다 처리할 수 있는 루프 선언문이 되도록 디자인되었다.

`for-of`는 일반 객체에는 동작하지 않는다. 하지만 만약 객체의 프로퍼티들을 반복하고 싶다면, `for-in`을
쓰거나(그게 원래 용도다), 내장된 `Object.key()`를 사용할 수 있다.

```javascript
// dump an object's own enumerable properties to the console
for (var key of Object.keys(someObject)) {
  console.log(key + ": " + someObject[key]);
}
```

### Under the hood

`좋은 예술가는 모방하고, 위대한 예술가는 훔친다 - 파블로 피카소`

ES6의 진행중인 테마는 언어에 새롭게 추가되는 기능이 출처 없이 생겨나지 않는다는 것이다.
대부분은 다른 언어들에서 시도되고 증명된 것들이다.

예를 들어 `for-of` 루프는 C++, Java, C#, Python의 유사한 루프 선언문들과 닮았다. 이들처럼, `for-of` 루프는
언어와 표준 라이브러리에서 제공하는 몇가지의 데이터 형들에서 동작한다. 하지만 이는 또한 언어에서의 확장 포인트이다.

위의 다른 언어들에 있는 `for/foreach` 선언문들 처럼, `for-of`는 전적으로 메소드 호출의 관점에서 동작한다. `Array`,
`Map`, `Set`과 위에서 말했던 객체들의 공통점은, 이들이 iterator 메소드를 갖고 있다는 것이다.

그리고 iterator 메소드를 가질 수 있는 또다른 종류의 객체가 있다 : 당신이 원하는 모든 객체

당신이 `myObject.toString()` 메소드를 어떤 객체에든 추가하면 자바스크립트가 그 객체를 어떻게 문자열로 변환해야 하는지
알게 되는것 처럼, 당신이 `myObject[symbol.iterator]()` 메소드를 어떤 객체에든 추가하면, 자바스크립트는 그 객체를
어떻게 루프시킬지 알게 될 것이다.

예를들어 당신이 jQuery를 사용하고 있고, 비록 `each()`를 너무 좋아한긴 하지만 `for-of`에 jQuery객체를 사용하고
싶다고 가정하자. 여기 방법이 있다.

```javascript
// Since jQuery objects are array-like,
// give them the same iterator method Arrays have
jQuery.prototype[Symbol.iterator] = Array.prototype[Symbol.iterator];
```

그래, 당신이 무슨 생각하는지 알고 있다. 저 `[Symbol.iterator]` 문법이 이상해 보인다. 무슨 일이 일어나는걸까?
메소드 이름과 관계가 있다. 표준 위원회는 이 메소드를 그저 `iterator()` 부를 수도 있었다. 하지만 그렇게 되면,
당신의 원래 코드에 `.iterator()`를 가진 객체가 이미 존재할 때 꽤 큰 혼란이 생길 수 있다. 그래서 이 표준은 메소드명으로
문자열 대신 `Symbol`을 사용한다.

Symbol은 ES6의 새로운 기능이며, (예상했겠지만) 다음기회에 블로그 글에서 얘기할 예정이다. 일단 지금 당신이 알아야할 모든건
이 표준이 `Symbol.iterator`와 같은 새로운 심볼을 정의할 수 있으며, 기존코드와 충돌나지 않게 보장된다는 것이다.
단점은 문법이 좀 이상하다는 건데, 이건 새로운 만능 기능과 예전코드와의 호환성까지 얻는것에 비하면 적은 비용이다.

`[Symbol.iterator]()` 메소드를 갖는 객체는 `iterable`이라고 불린다. 다음 몇 주 내로 `iterable` 객체라는 개념이
 `for-of` 뿐만 아니라 `Map`, `Set`의 생성자, destructuring 대입문, 새로운 spread 연산자 등 언어 전체에
 걸쳐 사용된다는 점을 살펴보겠다.

### Iterator 객체

지금, 당신이 iterator 객체를 절대 처음부터 직접 만들지 않아도 될 기회가 있다. 왜인지는 다음주에 살펴볼거다.
하지만 마무리를 위해 iterator 객체가 어떻게 생겼는지 살펴보자. (만약 이부분을 그냥 넘긴다면,
중요한 기술적 세부내용을 놓치게 될 것이다.)

`for-of` 루프는 `[Symbol.iterator]()` 메소드를 콜렉션에서 호출하면서 시작한다. 이는 새로운 iterator 객체를 반환한다.
iterator 객체는 `.next()` 메소드를 갖는 어떤 객체든 될 수 있다. `for-of`는 루프시키는 동안 이 메소드를 반복해서
매번 호출한다. 예를 들자면, 여기 내가 생각할 수 있는 가장 간단한 iterator 객체가 있다.

```javascript
var zeroesForeverIterator = {
  [Symbol.iterator]: function () {
    return this;
  },
  next: function () {
    return {done: false, value: 0};
  }
};
```

이 `.next()` 메소드가 매번 실행될 때마다 같은 결과값을 반환하는데, 이 값은 `for-of`루프에게
(a) 아직 반복이 끝나지 않았다, (b) 다음 값은 0이다. 라고 알려준다. 이는 `for (value of zeroesForeverIterator) { }`
가 무한 루프가 될 거라는 의미이다. 물론, 일반적인 iterator는 이렇게 하찮지 않다.

이 iterator 디자인은 `.done`과 `.value` 프로퍼티를 갖는데, 다른 언어에서 iterator가 동작하는 방식과 표면적으로는
다르다. 자바에서 iterator는 독립된 `.hasNext()`와 `.next()` 메소드를 갖는다. 파이썬에서는 더이상 값이 없을 경우
`StopIteraion`을 throw하는 `.next()` 메소드를 갖는다. 하지만 이 세가지 디자인 모두 근본적으로는 같은 정보를 반환한다.

iterator 객체는 또한 추가적으로 `.return()`과 `.throw(exc)` 메소드를 구현할 수 있다. `for-of`루프는 예외상황이나
`break`, `return` 선언문을 통해 루프가 도중에 빠져나와야 할 경우 `.return()`를 호출한다. 만약 초기화나 사용하던
리소스에 대한 해제가 필요한 경우 iterator는 `.return()` 구현할 수 있다. `.throw(exc)`는 좀더 특별한 상황이다
(`for-of`가 절대 호출하지 않는다). 하지만 다음주에 좀더 알아보기로 하자.

이제 세부사항을 다 알았으니, 간단한 `for-of`문을 내부 메소드 호출의 관점에서 재작성할 수 있다.

먼저 `for-of` 루프이다.

```javascript
for (VAR of ITERABLE) {
  STATEMENTS
}
```

이건 몇가지 임시 변수와 내부의 메소드를 사용한 대충은 동일한 코드이다.

```javascript
var $iterator = ITERABLE[Symbol.iterator]();
var $result = $iterator.next();
while (!result.done) {
  VAR = result.value;
  STATEMENTS
  $result = $iterator.next();
}
```

이 코드는 `.return()`문이 어떻게 사용되는지는 보여주지 않는다. 여기에 추가할 순 있겠지만, 내생각에 그러면 오히려 어떻게
돌아가는지 이해하기 어렵게 만들 것 같다. `for-of`는 사용하기 쉽다. 하지만 그 이면에는 좀더 많은 것들이 있다.

### 언제 사용할 수 있을까

`for-of`루프는 최신 Firefox와 Chrome에서 지원된다. 마이크로소프트의 Spartan 브라우저에서도 동작한다(지금 탑재된 IE 말고).
웹에서 이 새로운 문법을 사용하고 싶은데, IE와 Safari를 지원해야 한다면 Babel이나 구글의 Tracuer와 같은 컴파일러를 사용해서
ES6 코드를 웹-친화적인 ES5로 변환할 수 있다.

서버에서는, 컴파일러를 사용할 필요가 없다. 오늘 당장 io.js와 Node 에서 `for-of` 루프를 사용할 수 있다.

### {done: true}

휴우!
음, 오늘은 여기까지, 하지만 아직 `for-of`에 대해 다 끝난 건 아니다.

ES6에는 `for-of`와 함께 아름답게 동작하는 새로운 종류의 객체가 하나 더 있다. 다음주의 주제이기 때문에 언급하진 않았다.
내생각에 이 새로운 기능은 ES6의 가장 마법같은 기능이다. 만약 파이썬이나 C#같은 언어를 사용해본적이 없다면 아마
처음엔 믿기 어려울 것이다. 하지만 그건 iterator를 만드는 가장 쉬운 방법이며, 리팩토링할 때 유용하며, 서버에서든 브라우저에서든
비동기 코드를 작성하는 방식을 바꿀지도 모른다. 그러니 다음주에 ES6 generator를 파고드는걸 함께하길 바란다.
