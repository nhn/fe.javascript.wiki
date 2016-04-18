## Weekly Magazine
* [Javascript Weekly] [Issue 279 — April 14, 2016](http://javascriptweekly.com/issues/279)
* [HTML5 Weekly] [Issue 231 — April 13, 2016](http://html5weekly.com/issues/231)
* [Node Weekly] [Issue 133 — April 14, 2016](http://nodeweekly.com/issues/129)

<br>

## Weekly Pick!
## 자바스크립트 순수함수

> 원문<br>
https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976

순수함수는 재사용, 함수형 프로그래밍, 병렬수행의 신뢰성 등을 위해 사용한다.

우리가 순수함수를 가지고 씨름하기 전에, 함수에 대해 좀 더 자세히 살펴보는 것이 좋겠다.
함수형 프로그래밍을 더 쉽게 이해할 수 있도록 하는 함수에 대한 또 다른 시각이 있을 것이다.

### 함수?
함수는 `arguments`라고 부르는 몇가지 입력을 받아 처리하고, `return value`라 부르는 출력을 제공한다.

함수는 다음과 같은 목적들을 갖는다.

* **Mapping**: 주어진 입력에 따른 출력을 제공한다. 함수는 입력과 출력을 맵핑한다.

* **Procedures**: 함수는 일련의 단계를 수행하기 위해 호출될 수 있다. 그 일련의 것들이 프로시저(절차, procedure)이고, 이런 프로그래밍 스타일이 절차적 프로그래밍이다.

* **I/O**: 몇몇 함수들은 시스템의 다른 부분들(스크린, 저장소, 시스템 로그, 네트워크 등)과 통신한다.

### Mapping
순수함수의 거의 대부분이 바로 맵핑이다. 함수는 인자로 넘어온 입력을 출력에 맵핑한다. 즉, 입력에 따른 출력이 정해져있다.

`Math.max()`는 인자로 넘어온 숫자들 중 가장 큰 숫자를 반환한다.

```js
Math.max(2, 8, 5); // 8
```

위의 예제에서 2, 8, 5를 인자(`arguments`)로 함수에 전달하였다.

`Math.max()`는 인자로 어떤 숫자를 받던지 가장 큰 숫자만 반환한다. 이 경우 가장 큰 숫자는 8로써, 8을 반환하였다.
함수는 수학과 계산에서 정말 중요하다. 우리가 데이터를 편리하게 다룰 수 있도록 도와준다. 좋은 프로그래머는 함수를 표현하는 이름을 짓고, 우리는 그 이름만 봐도 그것이 무슨 일을 하는지 바로 알 수 있다.
수학에도 함수가 있고, 자바스크립트의 함수와 유사하게 동작한다.

    f(x) = 2x;

f라 부르는 함수를 만들었고, 입력으로 x를 받으며, 그 입력에 2를 곱하여 반환한다.
이 함수를 사용하려면 간단하게 x만 제공하면 된다.

    f(2)

수학에서, 위의것은 아래의 표현과 정확히 똑같다.

    4

`4`대신 어디에서든 `f(2)`를 대신하여 쓸 수 있다.
이제 자바스크립트의 함수로 바꿔보자.

```js
const double = x => x * 2;
```

`console.log`를 이용해 함수의 출력을 확인할 수 있다.
```js
console.log( double(5) ); // 10
```

수학에서 `4`대신 `f(2)`로 바꿀 수 있던것 처럼, 자바스크립트에서도 `10`대신 `double(5)`로 전부 바꿔 쓸 수 있다.
따라서 `console.log( double(5) );`는 `console.log(10);`과 같다.

`double()`이 순수함수기 때문에 위처럼 바꿔 쓸 수 있는 것이다. 만약 `double()`이 값을 디스크에 저장하거나, 콘솔에 출력하는 등의 사이드 이펙트를 가지고 있다면, 단순하게 `10`을 `double(5)`로 전부 바꿔 쓸 수는 없다.

### 순수 함수
순수함수는 다음과 같은 특징이 있다.
* 같은 입력에 항상 같은 출력을 반환한다.
* 사이드 이펙트가 없다.
* 외부 상태와 무관하다.

이런 순수 함수를 사용하는 것을 추천하지만, 만약 실제로 순수 함수를 사용하여 프로그램을 구현해야 한다면, 이 외에 다른 옵션들을 같이 사용해야 한다. 순수 함수는 주어진 입력에 기반을 둔 출력을 반환하기에 재사용이 가장 쉽다. 아마 컴퓨터 공학에서 가장 중요한 디자인 원칙은 KISS(Keep It Simple, Stupid)일 것이다. 순수 함수는 가장 stupid simple 할 수 있는 방법이다.

순수 함수는 함수형 프로그래밍의 기반으로 많은 유익한 특징들을 가지고 있다. 외부 상태에 완벽하게 독립적이기 때문에, 외부 상태와의 의존성 문제로 발생하는 버그가 없다. 이런 독립적인 환경으로 병렬 수행을 위한 훌륭한 대안이 되고, 많은 자원과 정확함이 있어야 하는 분산 시스템의 연산 작업들의 기본이 된다.
순수 함수는 리팩토링이 쉽고, 프로그램을 더욱 유연하게 만들어 줄 것이며, 미래의 변화에 쉽게 대응할 수 있도록 한다.

### 상태 공유의 문제
몇 년 전 나([Eric Elliott](https://medium.com/@_ericelliott))는 사용자가 음악가를 검색하면 해당 음악가의 플레이리스트를 웹 플레이어로 로드하는 어플리케이션을 개발하였는데, 사용자가 쿼리를 입력하면 구글을 통해 검색하여 그 결과를 바로 보여주었다. 그런데 이 AJAX를 통한 자동완성 기능이 갑자기 오동작하는 경우가 있었다.

자동완성 API가 쿼리 결과를 반환하는 것보다 더 빠르게 사용자가 타이핑 하는 경우 버그가 생긴 것이다. 이 버그는 새로운 결과가 이전 결과에 가려져 버리는 [race condition](https://en.wikipedia.org/wiki/Race_condition)(경쟁 상태)이 발생하는 것이었다.

왜 이런 일이 발생했을까? 각 AJAX의 success handler가 직접 사용자에게 검색 결과를 보여줄 수 있는 권한을 가지고 있었기 때문이다. 즉, 사용자의 입력과 관계없이 가장 느린 AJAX 요청이 마지막 검색 결과로 보여지는 것이다.

이 문제를 해결하기 위해, suggestion manager--쿼리 상태를 관리하는 SSOT([a single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth))를 만들었다. 이 매니저는 현재 AJAX요청을 수행하는 동안 사용자가 새로 타이핑을 하면 현재 진행중인 AJAX요청을 취소하고 새로운 요청을 다시 만들어 수행한다. 이렇게 해서 오직 하나의 응답만 기다리도록 하고, 그 하나의 응답만이 UI를 업데이트 한다.

비동기 연산이나 동시 실행의 일련의 작업은 위와 유사한 race condition을 발생시킨다. 컨트롤할 수 없는 작업들(네트워크, 디바이스 지연, 사용자 입력, 이벤트 등..)의 연속적인 수행에 출력이 의존하고 있다면 race condition이 발생한다. 실제로 상태를 공유하고 그 상태가 비 결정적 요소들의 순서에 의존하고 있다면, 출력을 예측할 수 없고, 적절한 테스트가 불가능하고 완벽히 이해할 수도 없다. 스칼라의 창시자인 Martin Odersky는 다음과 같이 표현하였다.

> non-determinism = parallel processing + mutable state

아마 JS가 싱글 스레드 기반이기에, 병렬 수행에 대해 관심 갖지 않아도 되기에, 프로그램 결정론(Program determinism)을 쉽게 받아들일 수도 있지만, AJAX 이야기에서 언급했던 것처럼 싱글 스레드의 JS 엔진도 결국 동시수행을 고려해야 한다. 자바스크립트에도 동시성에 관련한 많은 작업들이 있다. API의 I/O, 이벤트 리스너, 웹 워커, iframe, timeout과 같은 이벤트 루프들은 프로그램의 비결정적 특성(불확정, 예측 불가)을 나타낸다. 이런것들을 조합하고 공유하다보면 버그가 발생하기 쉽다.

순수 함수는 저런 버그들을 피할 수 있도록 도와준다.

### 같은 입력에는 같은 출력
`double()`함수에서 `10`을 모두 `double(5)`로 대체할 수 있었고, context를 고려하지 않는다면 언제든지 얼마든지 호출할 수 있다. 그러나 모든 함수가 이와 같지는 않다. 몇몇 함수는 입력 이외의것에 의존하여 출력을 만들 것이다. 아래 예시를 보자.

```js
Math.random(); // => 0.4011148700956255
Math.random(); // => 0.8533405303023756
Math.random(); // => 0.3550692005082965
```

비록 우리는 아무런 입력 인자를 넘기지 않았지만, 각 호출마다 다른 출력을 반환하였다. 이것은 `Math.random`이 순수하지 않다는 것을 말한다.

`Math.random()`은 항상, 매 호출마다, 새로운 0과 1사이의 임의의 숫자를 반환한다. 때문에 `0.4011148700956255`를 단순히 `Math.random()`으로 바꿔 쓸 수 없다.

때때로 우리는 컴퓨터에게 현재 시각을 묻는다. 우리는 time 함수가 내부적으로 어떻게 동작하는지는 관심없다. 이제 아래 코드를 보자.

```js
const time = () => new Date().toLocaleTimeString();
time(); // => "5:15:45 PM"
```

만약 당신이 `time()`함수 호출부분을 단순한 현재 시각으로 바꿔버린다면 어떤일이 발생할까?
-> 프로그램은 항상 같은 시각을 사용할 것이다. 다시 말해 프로그램은 바껴버린 시각에 정확히 수행될 때, 하루에 딱 그 한 순간만 올바른 동작을 할 것이다.

즉 `time()`은 `double()`과 다르다.

**함수가 순수하려면, 주어진 입력에 항상 같은 출력만을 반환해야 한다.** 아마 수학시간에 이 원칙을 배웠던 기억이 날 것이다. 같은 입력은 항상 같은 출력에 맵핑된다. 그러나, 많은 입력도 같은 출력에 맵핑될 수 있다. 예를들어, 아래의 함수도 순수하다.

```js
const highpass = (cutoff, value) => value >= cutoff;
```

같은 입력은 항상 같은 출력에 맵핑된다.

```js
highpass(5, 5); // => true
highpass(5, 5); // => true
highpass(5, 5); // => true
```

다른 많은 입력도 같은 출력에 맵핑될 것이다.
```js
highpass(5, 123); // true
highpass(5, 6);   // true
highpass(5, 18);  // true

highpass(5, 1);   // false
highpass(5, 3);   // false
highpass(5, 4);   // false
```

### 순수 함수는 사이드 이펙트가 없다.
순수 함수는 사이드 이팩트를 만들어내지 않는다. 이것은 어떤 외부 상태도 바꿀 수 없다는 것이다.

### 불변성(Immutability)
자바스크립트는 원시 타입을 제외한 모든 인자를 참조값으로 넘긴다. 이는 함수가 인자로 넘어온 오브젝트의 프로퍼티를 변경하면 그 함수 외부의 상태를 변경할 수 있다는 것이다. 순수 함수는 외부 상태를 변경하지 말아야 한다.
비 순수 함수인 `addToCart()` 예시로 변경(Mutating)에 대해 생각해보자.

```js
// impure addToCart mutates existing cart
const addToCart = (cart, item, quantity) => {
  cart.items.push({
    item,
    quantity
  });
  return cart;
};


test('addToCart()', assert => {
  const msg = 'addToCart() should add a new item to the cart.';
  const originalCart = {
    items: []
  };
  const cart = addToCart(
    originalCart,
    {
      name: "Digital SLR Camera",
      price: '1495'
    },
    1
  );

  const expected = 1; // num items in cart
  const actual = cart.items.length;

  assert.equal(actual, expected, msg);

  assert.deepEqual(originalCart, cart, 'mutates original cart.');
  assert.end();
});
```

이 함수는 카트를 넘겨받고, 아이템과 수량을 그 카트에 추가한다. 또한 똑같은 그 카트를 다시 반환한다.
문제는 공유된 상태를 변경시켰다는 것이다. 어떤 다른 함수는 그 카트가 변경되기 전의 상태에 의존하고 있을 수도 있으며, `addToCart()`는 공유되고 있는 카트의 상태를 변경하고 있다. 때문에 만약, 함수 호출 순서에 변경이 있다면, 프로그램 로직에는 어떤 영향이 있을지 고려해야 한다. 코드 리팩토링으로 버그가 튀어나오고, 주문을 망가트릴 수도 있다.

새로운 `addToCart()` 버전을 보자.

```js
// Pure addToCart() returns a new cart
// It does not mutate the original.
const addToCart = (cart, item, quantity) => {
  const newCart = lodash.cloneDeep(cart);

  newCart.items.push({
    item,
    quantity
  });
  return newCart;

};


test('addToCart()', assert => {
  const msg = 'addToCart() should add a new item to the cart.';
  const originalCart = {
    items: []
  };

  // deep-freeze on npm
  // throws an error if original is mutated
  deepFreeze(originalCart);

  const cart = addToCart(
    originalCart,
    {
      name: "Digital SLR Camera",
      price: '1495'
    },
    1
  );


  const expected = 1; // num items in cart
  const actual = cart.items.length;

  assert.equal(actual, expected, msg);

  assert.notDeepEqual(originalCart, cart,
    'should not mutate original cart.');
  assert.end();
});
```

위의 예시에서 배열이 중첩된 오브젝트를 가지고 있기때문에, deep clone을 하였다. 이것은 일반적인 방식보다 복잡한 상태를 다루지만 대부분의 경우 더 작은 상태로 분리할 수 있다. 예를 들어, Redux는 전체 앱의 상태를 각 reducer의 내부에서 다루도록 하지 않고, reducer들을 조합하도록 하도록 한다. 결과적으로 전체 앱 상태에 대해 작은 업데이트가 있을때마다 매번 deep clone할 필요가 없어진다. 대신 작은 업데이트에 대하여 array의 구조를 변경시키지 않는 정도의 메서드들을 사용하거나, `Object.assign()`을 사용할 수 있다.

이제 이 [codepen](http://codepen.io/ericelliott/pen/MyojLq?editors=0010)을 fork하여 비 순수 함수들을 순수 함수들로 바꿔보자. 테스트 케이스는 변경 없이 항상 통과해야 한다.
