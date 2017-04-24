## Weekly Magazine
* [Javascript Weekly] [Issue 331 — April 21, 2017](http://javascriptweekly.com/issues/331)
* [FrontEnd Focus] [Issue 286 — April 21, 2017](http://frontendfocus.co/issues/286)
* [Node Weekly] [Issue 184 — April 21, 2017](http://nodeweekly.com/issues/184)

## Weekly Pick!
> 원문 : https://medium.com/javascript-scene/familiarity-bias-is-holding-you-back-its-time-to-embrace-arrow-functions-3d37e1a9bb75

## 친숙함의 편애가 당신의 발목을 붙잡는다 : 이제는 화살표 함수를 받아들일때

!["Anchor"- Actor212 - (CC BY-NC-ND 2.0)](https://cdn-images-1.medium.com/max/800/1*Dwv24VW3sEuGBo4BqrsRQg.jpeg)
> "Anchor"- Actor212 - (CC BY-NC-ND 2.0)

필자는 생계를 위해 JavaScript를 가르친다. 최근에 저는 처음 몇 강의에서 화살표 curry 함수를 더 빨리 가르칠 수 있도록 내 커리큘럼을 돌아보았다. 화살표 함수가 매우 중요한 기술이었기 때문에 필자는 커리큘럼의 초기로 학생들은 생각보다 빨리 화살표 curry 함수를 습득했다.

그들이 그것을 이해하고 더 일찍 그것의 장점을 이용할 수 있다면, 일찌감치 가르쳐보는 게 어떨까?

> 참고 : 필자의 코스는 한 번도 코드를 작성한 적 없는 사람들을 위한 코스가 아니다. 학생 대부분은 적어도 몇 달을 자신의 코드를, 부트 캠프에서, 또는 전문적으로 코딩한 후에 참여한다. 그러나 필자는 경험이 적거나 거의 없는 주니어 개발자들이 이 주제를 선택하는 것을 자주 보았다.

필자는 한 무리의 학생들이 단 한 번의 한 시간짜리 수업으로 화살표 curry 함수 사용이 익숙해진 것을 보았다. (["Eric Elliott과 자바 스크립트 배우기"](https://ericelliottjs.com/product/lifetime-access-pass/) 회원이라면 55분짜리 [ES6 Curry & Composition](https://ericelliottjs.com/premium-content/es6-curry-composition/) 강의를 지금 시청할 수 있습니다).

학생들이 새롭게 얻은 curry의 힘을 얼마나 빨리 사용하는지 보면서 필자는 트위터에 화살표 curry 함수를 게시할 때마다 약간 놀랐다. 그리고 트위터 세상에서는 "읽을 수 없는" 코드라고 강력하게 반발했다.

먼저, 우리가 어떤 것에 관해 얘기를 할지 예를 들어보겠다. 필자가 처음으로 알아챈 반발은 이 함수에 대한 트위터 응답이었다.


```
const secret = msg => () => msg;
```

트위터상에서는 필자가 사람들을 혼란스럽게한다고 비난하는것에 필자는 충격을 받았다. 필자는 ES6에서 curry 함수를 표현하는 것이 얼마나 쉬운지를 보여주기 위해 이 함수를 작성했다. 이 함수는 필자가 생각할 수 있는 JavaScript 클로저의 가장 간단한 실제 적용 및 표현이다. (관련된 글 : ["클로저란 무엇인가?"](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36)).

이는 다음의 함수 표현식과 같다.

``` js
const secret = function (msg) { 
  return function () { 
    return msg; 
  }; 
};
```

`secret()`은 `msg`를 받아서 `msg`를 반환하는 새로운 함수를 반환하는 함수다. 클로저의 이점을 이용해서 `secret()`에 전달한 `msg`값을 고정하기 위해 사용한다.

사용 방법은 다음과 같다.

``` js
const mySecret = secret ( 'hi'); 
mySecret(); // 'hi'
```

이것은 "이중 화살표"가 사람들을 혼란스럽게 만든 것이다. 필자는 다음과 같이 생각했다.

> 만약 화살표 함수에 익숙해진다면, 인라인 화살표 함수는 JavaScript에서 가장 읽기 쉬운 curry 함수의 표현이다.

많은 사람이 더 긴 형태가 짧은 형태보다 읽기 쉽다고 주장했다. 그들도 부분적으로 옳지만, 대체로 잘못되었다. 긴 형태가 좀 더 상세하고 더 명확할지 모르지만, 읽기 쉽지는 않다. 최소한 화살표 함수에 익숙한 사람들에게는 말이다.

그 반대 의견으로 나는 트위터에서 좋지 않은 교육과정을 가진 내 학생들도 그것을 즐기고 있었다는 것을 보았다. 필자의 경험에 비추어 볼 때, 학생들은 물고기가 물을 마시듯이 화살표 함수를 사용한다. 그것들을 배우는 날 동안, 그들은 화살을 가졌었고. 그들은 많은 종류의 코딩 문제를 해결하기 위해 자연스럽게 화살을 쏘았다.

화살표 함수에 대해 몇 시간의 수업과 학습 세션 동안 학습을 위한 초기 투자를 하고 난 후, 필자는 그들이 배우고, 읽거나 이해하기 "힘든" 티를 내는 것을 보지 못했다.

그들은 전에 보지 못했던 화살표 curry 함수를 쉽게 읽을 수 있게 된 위데 무슨 일이 일어났는지 나에게 설명해 준다. 학생들은 자연스럽게 사용하며 나는 그들에게 도전을 제시한다.

다른 말로 하자면, 화살표 curry 함수에 익숙해지자마자 사용하는 데 문제가 없어졌다. 그들은 화살표 curry 함수를 지금 당신이 이 문장을 읽듯이 쉽게 읽는다. 그리고 그들의 이해는 더 간단한 코드와 적은 버그를 통해 알 수 있다.

### 레거시 함수 표현식이 "읽기 쉽다"고 생각하는 이유

**익숙함에 대한 편애**는 우리가 더 나은 선택을 알고 있음에도 불구하고 자기 파괴적인 결정을 내릴 수있게 하는 측정 가능한 [인간인지 편견](https://www.psychologytoday.com/blog/mind-my-money/200807/familiarity-bias-part-i-what-is-it) 이다. 우리는 위안과 습관에서 더 나은 패턴을 알고 있음에도 불구하고 동일한 오래된 패턴을 계속 사용한다.

["Undoing Project : 우리의 마음을 바꾼 우정"](https://www.amazon.com/Undoing-Project-Friendship-Changed-Minds-ebook/dp/B01GI6S7EK/ref=as_li_ss_tl?ie=UTF8&qid=1492606452&sr=8-1&keywords=the+undoing+project&linkCode=ll1&tag=eejs-20&linkId=4ebd1476f97023e8acb4bba37ea18b90) 에서 친숙함에 대한 편애 (그리고 우리가 속이는 다른 많은 방법)에 대해 더 많이 배울 수 있다. 이 책을 통해 다양한 인지적 함정에 빠지는 것을 피하기 위해 자신의 가정을 더 비판적으로 생각하고 테스트 할 것을 권장하기 때문에 모든 소프트웨어 개발자들이 읽어 보아야 한다. 그리고 그 인지적 함정이 어떻게 발견되었는지에 대한 이야기를 하는것또한 정말 좋다.

### 레거시 함수 표현식이 코드에서 버그를 유발할 수 있다

오늘 필자는 ES6의 화살표 curry 함수를 ES5로 재작성해서 transpiling 하지 않고도 오래된 브라우저에서 사용할 수 있는 오픈소스 모듈을 배포했다. ES5 버전은 필자를 놀라게했다.

ES6 버전은 간단하고 짧으며 우아하다. 그리고 단 4줄밖에 안된다.

필자는 이것이 트위터에 화살표 함수가 월등하다는 것을 증명할 수 있는 함수라고 생각했다. 그리고 사람들은 자신들의 나쁜 습관과 같은 레거시 함수를 포기해야한다고 생각했다.

그래서 필자는 다음과 같이 트윗했다 :

``` js
// curried with arrows
const composeMixins = (...mixins) => (
  instance = {},
  mix = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x)
) => mix(...mixins)(instance);
// vs ES5-style
var composeMixins = function () {
  var mixins = [].slice.call(arguments);
  return function (instance, mix) {
    if (!instance) instance = {};
    if (!mix) {
      mix = function () {
        var fns = [].slice.call(arguments);
        return function (x) {
          return fns.reduce(function (acc, fn) {
            return fn(acc);
          }, x);
        };
      };
    }
    return mix.apply(null, mixins)(instance);
  };
};
```

문제의 함수는 `pipe()`의 간단한 래퍼이다. [함수를 조합](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-function-composition-20dfb109a1a0)하는데에 일반적으로 사용되는 표준 함수형 프로그래밍 유틸리티 이다. `pipe()`함수는 lodash에 `lodash/flowRamda`와 같이 있다. Rambda에서는 `R.pipe()`이고, 심지어 여러 함수형 프로그래밍 언어에서 그들의 연산자로 가지고있다.

그것은 [함수형 프로그래밍](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0)에 익숙한 모든 사람에게 친숙할 것이다. 주요 의존성은 [Reduce](https://medium.com/javascript-scene/reduce-composing-software-fe22f0c39a1d)에 있다.

이 경우 이것은 함수의 믹스인들을 합성하는데 사용되지만, 이것은 (다른 전체 글에는)관련없는 세부 정보이다. 중요한 세부 사항은 다음과 같다.

이 함수는 여러 가지 함수 믹스인들을 사용하고 어셈블리 라인과 같이 파이프 라인에서 하나씩 차례대로 적용하는 함수를 반환합니다. 각 함수 믹스인은
`instance`를 입력으로 받아 들여 파이프 라인의 다음 함수로 전달하기 전에 일부 항목을 채운다.

`instance`를 생략하면 새 객체가 생성된다.

믹스를 다르게 구성하고 싶을 때도 있다. 예를 들어, 당신은 `compose()`대신 `pipe()`를 역순으로 사용하고 싶다든지 말이다.

만약 당신이 행동을 변경할 이유가 없다면 간단하게 기본 동작으로 둘 수도 있다. 그것이 바로 `pipe()`의 행동이다.

### 그냥 사실들 

다음은 이 예제에 대한 가독성 측면의 객관적인 사실이다.

- 나는 ES5와 ES6 함수 표현, 화살표 또는 다른 방법으로 여러 해 동안의 경험이 있다. 친밀함 편애는 이 데이터의 변수가 아니다.
- 나는 몇 초 안에 ES6 버전을 썼다. 그것은 버그를 한 개도 포함하고 있지 않다. (내가 알고 있는 것은 모든 유닛 테스트를 통과했다.)
- ES5 버전을 작성하는 데 몇 분이 걸렸다. 적어도 시간 적으로는 많이 걸린 것이다. 분 vs 초. 함수 들여쓰기에서 두 번이나 내 위치를 잃어버렸다. 나는 3개의 버그를 작성했고, 모두 디버그하고 수정해야 했다. 그 중 2가지는 `console.log()`로 무슨일이 일어나고 있는지 알아내야했다.
- ES6 버전은 4줄의 코드이다.
- ES5 버전은 21줄이다. (실제로 17개가 포함되어 있다)
- 지루한 번거로움에도 ES5 버전은 실제로 ES6 버전에서 사용할 수 있는 정보 충실도의 일부를 잃어버린다. 훨씬 더 길지만, 상호작용은 적다. 자세한 정보는 계속 읽어야만 알 수 있다.
- ES6 버전에는 함수 매개 변수에 대한 2 개의 스프레드가 포함되어 있다. ES5 버전은 스프레드를 생략하고 대신 암시적 arguments 객체를 사용하므로 함수 시그니처의 가독성이 떨어진다. (충실도 다운그레이드 1)
- ES6 버전은 `mix` 함수 시그니처의 기본값을 정의하므로 매개 변수의 값임을 명확히 알 수 있다. ES5 버전은 세부 정보를 가리고 대신 함수
 본체 깊숙이 숨긴다. (충실도 다운그레이드 2)
- ES6 버전에는 2단계의 들여쓰기만 있으므로 읽어야 하는 구조를 명확히하는데 도움이된다. ES5 버전은 들여쓰기가 6개이며 중첩 수준은 함수 구조의 가독성을 돕기보다는 모호하게 만든다. (충실도 다운그레이드 3)

ES5 버전에서는 `pipe()`함수 본체의 대부분을 차지하므로 인라인으로 정의하는 것이 약간 이상 하다. ES5 버전을 읽을 수있게 만들기 위해서는 실제로 별도의 함수로 분류 해야 한다.

``` js
var pipe = function () { 
  var fns = [] .slice.call (arguments);
  return function (x) { 
    return fns.reduce (function (acc, fn) { 
      return fn (acc); 
    }, x); 
  }; 
};

var composeMixins = function () { 
  var mixins = [] .slice.call (arguments);
  return function (instance, mix) { 
    if (! instance) instance = {}; 
    if (! mix) mix = pipe;
    return mix.apply (null, mixins) (instance); 
  }; 
};
```

이것은 분명하게 보이며 더 읽기 쉽고, 필자로서는 더 이해하기 쉽다.
위와 같은 가독성 "최적화"를 ES6 버전에 적용할 때 어떤 일이 발생하는지 보자:

``` js
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);
const composeMixins = (...mixins) => (
  instance = {},
  mix = pipe
) => mix(...mixins)(instance);
```

ES5 최적화와 마찬가지로 이 버전은 더 장황하다(이것은 이전에는 없었던 새로운 변수를 추가한다). ES5 버전과 달리 이 버전은 파이프 정의를 추상화한 후에 훨씬 **더 읽기 어려워졌다**. `mix`는 이미 함수 시그니처에 변수 이름이 명확하게 지정되어 있다. 

`mix`의 정의가 이미 그 줄에 포함되어있으므로 어디서 끝나는지, 그 뒤로 이어지는 함수가 무엇인지 혼란스러울 수 있습니다.

이제 우리는 1개의 변수 대신에 같은 것을 나타내는 2개의 변수를 가진다. 우리가 많이 얻었습니까? 그것은 분명히 아니다.

그렇다면 ES5 버전은 동일한 함수 추상화보다 왜 더 좋은가?

ES5 버전은 **분명히 더 복잡하기 때문이다**. 그 복잡성의 원인은 이 문제의 핵심이다. 필자는 복잡성의 원천이 구문 소음으로 이어지고, 그 구문 잡음이 되는 함수의 의미를 모호하게 만들고 도움이 되지 않는다고 생각한다.

이제 기어를 바꾸고 더 많은 변수를 제거해 보자. 두 예제 모두에 대해 ES6를 사용하고 화살표 함수와 레거시 함수 표현식을 비교해 보겠다.

``` js
var composeMixins = function (...mixins) {
  return function (
    instance = {},
    mix = function (...fns) {
      return function (x) {
        return fns.reduce(function (acc, fn) {
          return fn(acc);
        }, x);
      };
    }
  ) {
    return mix(...mixins)(instance);
  };
};
```
이것은 필자에게는 훨씬 더 읽기 쉽게 느껴진다. 우리가 바꾸어 놓은 것은 rest 구문과 기본 매개변수 구문을 활용한다는 것이다. 물론 이 버전을 읽기 쉽도록 하려면 rest 구문과 기본 구문에 **익숙해야** 하지만, 그렇지 않더라도 이 버전은 **덜 혼란스러울** 것이다.

이것들이 조금 도움이 되었지만, 이 버전도 필자에게는 여전히 ​​혼란스럽기 때문에 `pipe()`를 자체 함수로 추상화하면 분명 도움이 될 것이다.

``` js
const pipe = function (...fns) {
  return function (x) {
    return fns.reduce(function (acc, fn) {
      return fn(acc);
    }, x);
  };
};
// Legacy function expressions
const composeMixins = function (...mixins) {
  return function (
    instance = {},
    mix = pipe
  ) {
    return mix(...mixins)(instance);
  };
};
```
이것이 더 낫지 않은가? 이제 `mix` 할당이 한 줄만 차지하기 때문에 함수 구조가 훨씬 명확해졌다. 그러나 여전히 필자의 취향이 아닌 구문 잡음이 너무 많다. `composeMixins()`에서는 하나의 함수가 종료되고 다른 함수가 시작되는 부분, 필자에게는 그 부분이 분명하게 보이지 않는다.
함수 본문을 호출하기보다는 해당 `function` 키워드가 주변의 식별자와 시각적으로 섞여 있는 것처럼 보인다. 내 함수에 숨어있는 함수들이 있는 것이다! 매개 변수 시그니처가 종료되는 부분과 및 함수 본문은 어디부터인가? 내가 자세히 보면 나는 알아낼 수 있지만, 시각적으로 분명하지 않다.
`function` 키워드를 없애고, 주변의 식별자와 섞여 있는 `return`문 대신 커다란 **굵은 화살표**`=>`를 사용하여 시각적으로 반환하는 값을 가리키게 보이도록 하면 어떨까?

우리는 할 수 있다. 그리고 그 모습은 다음과 같다 :

``` js
const composeMixins = (...mixins) => (
  instance = {},
  mix = pipe
) => mix(...mixins)(instance);
```

이제 무슨 일이 일어나는지 분명해졌다. `composeMixins()`는 임의의 `mixins`를 취하여 두 개의 선택적 매개 변수 인 `instance`, `mix` 를 받는 함수를 반환하는 함수다. 이것은 `instance`를 `mixins`에 `pipe()`한 결과를 반환한다.

마지막으로... 만약 같은 최적화를 `pipe()`에 적용하면 마술처럼 단 한줄로 바뀐다.

``` js
const pipe = (... fns) => x => fns.reduce ((acc, fn) => fn (acc), x);
```

이 정의를 한 줄로 표현하면, 그것을 자신의 함수로 추상화하는 이점이 덜 명확해진다. 이 함수는 Lodash, Ramda 및 다른 라이브러리의 유틸리티로 존재한다. 실제로 다른 라이브러리를 가져오는 오버 헤드의 가치가 있을까?

이것을 한 개의 라인으로 끌어낼 가치가 있을까? 아마도 그것들은 실제로 두 개의 서로 다른 기능이며, 그것들을 분리하면 더 명확 해진다.

다른 한편으로는, 함수를 인라인으로 만들면 매개 변수 서명을 볼 때 타입 및 사용 기대치가 명확해진다. 다음은 함수를 인라인으로 만들 때 발생하는 상황이다.


```js
const composeMixins = (...mixins) => (
  instance = {},
  mix = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x)
) => mix(...mixins)(instance);
```

이제 우리는 원래의 함수로 되돌아가 보자. 그 과정에서 우리는 어떤 의미도 버리지 않았다. 실제로 매개변수와 기본값을 인라인으로 선언하여 함수가 사용되는 방식과 매개 변수의 값이 어떻게 보이는지에 대한 정보를 추가했다.

ES5 버전의 모든 추가된 코드는 그냥 잡음이었습니다. 구문 잡음. 필자는 화살표 curry 함수에 **친숙하지 않은** 사람들을 이해시키기 위한 목적을 제외하면, 어떠한 유용성도 제공하지 않았다.

일단 화살표 curry 함수에 대해 충분히 익숙해지면 원래 버전이 **더 읽기 쉬워진다**는 것은 분명하다. 왜냐하면, 구문 생략이 훨씬 적기 때문이다.

또한 **오류가 발생하기 쉽지 않다**. 왜냐하면 버그가 숨어있는 표면적이 훨씬 적기 때문입니다.

레거시 함수에서 화살표 함수로 업그레이드한다면, 레거시 함수에 숨어있는 많은 버그가 발견되고 제거될 것으로 생각한다.

또한 ES6에서 사용할 수 있는 간결한 구문을 더 많이 받아들이고 선호한다면 팀의 생산성이 크게 향상될 것으로 생각한다.

명시적으로 설명하면 이해하기가 더 쉬운 경우도 있지만, 일반적으로는 적은 양의 코드가 더 효과적이다.

만약 더 적은 코드가 같은 일을 하고, 어떤 의미를 희생하지 않고 더 많은 것을 전달할 수 있다면 **객관적으로 더 좋다**.

그 차이를 아는 열쇠는 의미이다. 더 많은 코드가 더 많은 의미를 추가하지 못하면 해당 코드는 없어져야 한다. 이 개념은 매우 기본이며, 자연어에서도 잘 알려진 스타일 지침이다.

같은 스타일 지침이 소스 코드에도 적용된다. 그것을 받아들이면 당신의 코드는 향상될 것이다.

하루의 끝, 어둠 속에서 곧 빛이 날 것이다. ES6 버전이 가독성이 낮다고 말하는 또 다른 트윗에 대한 응답으로 :

### 다음 단계
> (역: 자신의 강의 홍보인 것 같습니다.)
[“Learn JavaScript with Eric Elliott”](https://ericelliottjs.com/product/lifetime-access-pass/) 회원들은 [55분 ES6 Curry & Composition](https://ericelliottjs.com/premium-content/es6-curry-composition/) 강의를 볼 수 있습니다.
만약, 회원이라면 놓치지 마세요.

--- 

![Blake nweman](https://pbs.twimg.com/profile_images/805492508826419200/tabo2HEa_normal.jpg) 
### Blake Newman @blakenewman

[@oskar](https://twitter.com/oskar) [@_ericelliott](https://twitter.com/_ericelliott) Have to disagree here, there is much less code to analyse in ES6 version. The only requirement for understanding the output is knowing ES6.
10:24 PM - 19 Apr 2017

---

Eric Elliott 은 ["Programming JavaScript Applications" (O'Reilly)](http://pjabook.com/), ["Eric Elliott와 JavaScript를 배우십시오"](http://ericelliottjs.com/product/lifetime-access-pass/) 의 저자이다. 그는 **Adobe Systems, Zumba Fitness, 월스트리트 저널, ESPN, BBC** 를위한 소프트웨어 경험에 기여했고 **어셔, 프랭크 오션, 메탈리카** 등을 포함한 최고의 레코딩 아티스트 이다.

그는 San Francisco bay 에서 세상에서 가장 아름다운 여성과 함께 지낸다.

