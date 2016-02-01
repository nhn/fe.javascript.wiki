# Weekly Magazine
* [Javascript Weekly] [Issue 268 — Jan 29, 2016](http://javascriptweekly.com/issues/268)
* [HTML5 Weekly] [Issue 224 — Jan 27, 2016](http://html5weekly.com/issues/224)
* [Node Weekly] [Issue 122 — Jan 28, 2016](http://nodeweekly.com/issues/124)

<br>

# Weekly Pick!
### 프로토타입형 객체지향의 심장: Concatenative Inheritance

> 원문<br>
https://medium.com/javascript-scene/the-heart-soul-of-prototypal-oo-concatenative-inheritance-a3b64cb27819

<br><br>

## The Heart & Soul of Prototypal OO: Concatenative Inheritance

_jQuery_, _Underscore_, _Lodash_, _ES6-Object_ 유틸리티들의 공통점은?

1. 자바스크립트에서 제일 많이 사용되는 라이브러리이다.
2. 모두 `concatenative inheritance`(___역: 편의상 `수평적 상속`이라 명명___)를 제공하기 위한 유틸리티를 포함하고 있다.

나(Eric Elliott)는 최근 ["Master the JavaScript Interview: What's the Difference Between Class and Prototypal Inheritance?"](https://medium.com/javascript-scene/master-the-javascript-interview-what-s-the-difference-between-class-prototypal-inheritance-e4cd0a7562e9)라는 글을 작성하였다. 이후 수평적 상속에 관한 더 자세한 내용을 묻는 질문들을 많이 받았는데, 이 수평적 상속은 자바스크립트에서 프로토타입형 객체지향의 심장이고, 많이 사용하고 있으며, 이에 대한 깊은 이해는 매우 중요하기 때문인듯 하다.

여러분이 들어보지 못했을 이 수평적 상속은 가장 흔히 사용되는 상속 기법이다. 우선 예상 질문들에 대한 답변을 먼저 하겠다.

1. 존재하는것 맞다. ([Yes, it's a thing.](https://en.wikipedia.org/wiki/Prototype-based_programming#Concatenation))
2. 듣지도 보지도 못한 기법이 아니다. 계속 이 글을 읽으면서 나온 예시들을 보면 아마 당신은 십중팔구 1000번 넘게 사용했지만 "수평적 상속"이라 부르는 것은 몰랐을 것이다.

> #### _"Concatenative inheritance is the heart and soul of prototypal OO."_

<br>

### 수평적 상속이란 무엇인가?

__수평적 상속__은 하나 혹은 다수 객체의 프로퍼티들을 새로운 객체에 합병시키는 방식이다. 믿던 안 믿던, 자바스크립트의 상속에서 가장 흔히 사용한다.

<br>

### Defaults/Overrides (>= ES5)

자바스크립트 코드에서 defaults/overrides 패턴의 ES5 버전이 자주 사용된다.
(참고로, "mixins"은 아래 사용 예시에서는 혼란스러울 수 있는 이름이다.)

```javascript
var assign = require('lodash/object/assign');

var defaults2 = {
    bar: 'no',
    baz: 'works!'
};

function foo2(options) {
    var settings = assign({}, defaults2, options),
        bar = settings.bar,
        baz = settings.baz;

    return (bar + ', ' + baz);
}

console.log(foo2({
    bar: 'yay'
})); // logs: 'yay, works!'
```

아마 수많은 jQuery 플러그인들에서 2006~2010년 동안 인기를 얻었던 `$.extend()`의 형태로 defaults/overrides 패턴을 볼 수 있을 것이다. 물론, defaults/overrides 패턴은 jQuery 밖에서도 널리 사용되고 있다. ES6는 매개변수의 기본값 설정 기능을 가지고 있는데, 이 기능은 오늘날 defaults/overrides 패턴을 빠르게 대체하고 있다.

> 참고: jQuery는 여전히 자바스크립트에서 굉장히 넓은 영역에 걸쳐 사용되고 있다. 또한, DOM 구현의 호환성이 좋아지고, React와 같은 DOM을 대체하는 기술의 성장에도 불구하고 여전히 그 인기가 상승하고 있다.

<br>

### 객체 합성

수평적 상속은 자바스크립트에서 가장 간단하게 객체 합성을 할 수 있는 방법이다. (대부분의 사람들은 이를 "mixins"라 부른다.)

```javascript
// 합성 예시

// http://codepen.io/ericelliott/pen/XXzadQ?editors=001
// https://gist.github.com/ericelliott/fed0fd7a0d3388b06402

const distortion = { distortion: 1 };
const volume = { volume: 1 };
const cabinet = { cabinet: 'maple' };
const lowCut = { lowCut: 1 };
const inputLevel = { inputLevel: 1 };

const GuitarAmp = (options) => {
  return Object.assign({}, distortion, volume, cabinet, options);
};

const BassAmp = (options) => {
  return Object.assign({}, lowCut, volume, cabinet, options);
};

const ChannelStrip = (options) => {
  return Object.assign({}, inputLevel, lowCut, volume, options);
};


test('GuitarAmp', assert => {
  const msg = 'should have distortion, volume, and cabinet';
  const level = 2;
  const cabinet = 'vintage';

  const actual = GuitarAmp({
    distortion: level,
    volume: level,
    cabinet
  });
  const expected = {
    distortion: level,
    volume: level,
    cabinet
  };

  assert.deepEqual(actual, expected, msg);
  assert.end();
});

test('BassAmp', assert => {
  const msg = 'should have volume, lowCut, and cabinet';
  const level = 2;
  const cabinet = 'vintage';

  const actual = BassAmp({
    lowCut: level,
    volume: level,
    cabinet
  });
  const expected = {
    lowCut: level,
    volume: level,
    cabinet
  };

  assert.deepEqual(actual, expected, msg);
  assert.end();
});

test('ChannelStrip', assert => {
  const msg = 'should have inputLevel, lowCut, and volume';
  const level = 2;

  const actual = ChannelStrip({
    inputLevel: level,
    lowCut: level,
    volume: level
  });
  const expected = {
    inputLevel: level,
    lowCut: level,
    volume: level
  };

  assert.deepEqual(actual, expected, msg);
  assert.end();
});
```

이 합성 패턴은 2010년 Underscore와 함께 인기를 얻기 시작하는데, `Backbone.Events`를 mixin하는 방식으로 널리 적용되었다.

```javascript
var obj = {};

_.extend(object, Backbone.Events);

obj.on('alert', function(msg) {
    alert('Triggered' + msg);
});

obj.trigger('alert', 'an event');
```

<br>

### 기본적인 프로토타입형 상속의 두 종류

["What's the Difference Between Class and Prototypal Inheritance?"](https://medium.com/javascript-scene/master-the-javascript-interview-what-s-the-difference-between-class-prototypal-inheritance-e4cd0a7562e9)에서 프로토타입형 상속을 다음과 같이 정의하였다.

> __프로토타입형 상속__: 프로토타입은 실제로 동작하는 객체 인스턴스이다. 객체들은 다른 객체들로부터 직접적으로 상속받는다.
>
> ( 역: Eric Elliott은 프로토타입형 상속을 클래스의 상속과 비교하며 위와 같이 정의 하였음.
>
> 다음은 Eric Elliott이 정의한 클래스 상속 :
> _Class Inheritance: A class is like a blueprint — a description of the object to be created. Classes inherit from classes and create subclass relationships: hierarchical class taxonomies._ )

이 정의는 자바스크립트에서 서로 다른 두 종류의 메커니즘을 통해 완성시킬 수 있는데, 다시한번 저 위의 아티클을 참고해보자.

> ___프로토타입 위임___: 자바스크립트에서, 객체는 아마 하나의 프로토타입 연결을 가지고 있을 것이다. 만약 객체에서 어떤 프로퍼티를 찾을 수 없다면,  그 객체가 물고있는 프로토타입으로 옮겨가 검색할 것이다. 또한 그 프로토타입도 자신만의 프로토타입을 또 물고 있을것이며, 결국 이 연결은 뿌리라 할 수 있는 `Object.prototype`을 만날때까지 계속 되어 체인을 이룬다. 당신은 `Constructor.prototype`을 통해 이 프로토타입을 연결하고 `new`를 통해 인스턴스화 한다. 또한 이 프로토타입 연결을 위해 `Object.create()`를 사용할 수 있다.
>
> ___수평적 상속___: 한 객체에 다른 객체의 프로퍼티들을 복사한다. 자바스크립트에서 소스가 되는 프로토타입들은 보통 `mixins`로 언급되었다. ES6에에서 `Object.assign()`으로 이 기능을 제공하기전부터 _Underscore/Loadsh_의 `_.extend()`, _jQuery_의 `$.extend()` 등등으로 제공되고 있었다. 위에서 보았던 객체 합성 예시가 이 수평적 상속을 사용한다.

<br>

### 수평적 상속의 역사

_복사_, _위임_ 메커니즘들은 둘 다 ["Treaty of Orlando"](http://web.media.mit.edu/~lieber/Publications/Treaty-of-Orlando-Chapter.pdf)에서 종종 언급되어 알려졌다. 이 문서는 객체 지향의 코드 재사용에 관한 두 가지 접근법을 설명하고 있다.

> ___이입___ _(원문: Empathy)_: 한 객체가 명시적인 재정의 없이 또 다른 객체의 행동을 공유할 수 있는 능력.
>
> ___템플릿___: 템플릿을 기반으로 새로운 객체를 생성하는 능력. "cookie-cutter"처럼 적어도 어느정도는 새롭게 생성되는 객체들의 특징을 보장한다.
>
> [템플릿에 대해 덧붙이자면:] 템플릿은 두 객체들이 공통된 형식을 공유하도록 한다. 이 공통된 형식들은 아마 클래스안에 있거나, 혹은 그 객체들이 직접 가지고 있을 것이다.

여기에 약간의 변형이 필요하다.
기본적으로 여기에서 설명하는 상속의 기본적인 메커니즘 다음과 같다.

1. "동작의 공유" 능력, 또는 __프로토타입 위임__
2. 미리 정의한 행동을 기반으로 새로운 인스턴스를 생성하는 능력, 이 능력은 동작을 참조하는게 아니라, 복사하여 생성함으로 안전한 인스턴스가 되도록 한다.

__클래스 기반 환경에서__, ["Design Patterns: Elements of Reusable Object Oriented Software"](http://www.amazon.com/gp/product/0201633612?ie=UTF8&camp=213733&creative=393185&creativeASIN=0201633612&linkCode=shr&tag=eejs-20&linkId=WMUILDJNIUXY4NSH)에 나온 위임 패턴, 그리고 클래스(템플릿)를 통해 상속을 구현할 수있다.

__자바스크립트에서__, 이입(empathy)은 프로토타입 위임에 기본적으로 포함되어 있다. 우리는 간단하게 이미 존재하는 객체를 복사할 수 있으므로 굳이 `클래스`로 객체들과 인스턴스를 얻을 필요는 없다. ___다시 말해, 이미 존재하는 객체를 템플릿으로 사용할 수 있다는 것이다.___

그래서 자바스크립트에서는:
- __이입(Empathy)__은 프로토타입 위임과 함께 완성된다.
- __템플릿__은 이미 존재하는 객체들을 복사하여 완성되며, 때때로 __examplar prototypes__라 부른다.

또한 이미 존재하는 객체를 동적으로 확장할 수 있는데, 이 방식이 수평적 상속의 길로 이끈다.

Treaty of Orlando의 "minimal templates" 섹션에서 우리가 알고있는 동적 객체 확장을 설명하고 있다.

> "…a minimal template is a cookie cutter in the same sense, but once created, cookie-cut objects can define other attributes as well. An extended instance — one generated by a minimal template, then added to — does not, a priori, have a template for its type. It’s descendants cannot be strict instances, since there is a no template for their type."

이 섹션에서는 수평적 상속의 기반이 되는 동적 객체 확장을 나타내고 있는데, 이미 존재하는 인스턴스들에 프로퍼티들을 추가함으로써 객체들을 만들 수 있다는 것이다.

Iain Craig의 "The interpretation of Object Oriented Languages" 책에서, 프로토타입 기반의 Kevo 언어에서 수평적 상속은 조합과 위임에 사용된다고 말하고 있으며, 이 Kevo 언어는 "수평적 상속"을 처음으로 나타낸 언어로 인정받고 있다.

> "Every Kevo object can be considered a complete set of all the properties associated with its parent objects. This means that Kevo objects are entirely self-contained and no parent relation is required to express inter-object derivation relationships."
"Kevo objects […] can be created anew by the specification of slots and methods. Alternatively, they can be created by cloning and modification."

Kevo의 쓸만한 예시를 찾는것은 어렵다. Kevo에서 수평적 상속의 사용은 객체지향 디자인 학계에 광범위하게 알려져있는데, 창시자인 Dr. Antero Taivalsaari가 공개한 프로토타입형 객체지향의 연구 및 학술 자료 때문이다. 그는 또한 ["자바스크립트에서의 수평적 상속"](http://lively.cs.tut.fi/publications/TR6-JavaScriptConcatenation-Taivalsaari.pdf)에 관한 글을 작성하였다. 추가로 Dr. Taivalsaari는 Java ME의 디자인으로 가장 잘 알려져 있다.

<br>

### The Self connection

자바스크립트의 프로토타입형 상속 방식은 Self시스템의 영향을 받아 만들어 졌다. 자바스크립처럼 Self는 다음을 지원한다.

- 위임
- 여러 조상의 합성
- 동적 객체 확장

>"The design of inheritance and encapsulation in Self, an object-oriented language based on prototypes, results from understanding that inheritance allows parents to be shared parts of their children."

<br>

> __Eric Elliott__: _@BrendanEich_ What was your motivation for dynamic object extension? Major influences? Did you envision using it to build composite objects?
>
> __BrendanEich__: _@_ericelliott_ sure - I had read Ungar et al. Self papers.

[자바스크립트에 영향을 준 Self 문서들](https://www.cs.ucsb.edu/~urs/oocsb/self/papers/papers.html)은 온라인에서 찾을 수 있다. 꽤 흥미로울 것이다. (참고로, Self의 "slots"는 자바스크립트의 "properties"와 유사하다.)

<br>

### 수평적 상속: 들어보지는 못한 가장 흔히 사용되는 상속.

자바스크립트에서, 그리고 수많은 그 코드에서 동적 객체 확장은 일반적이기 때문에, 자바스크립트의 상속에 가장 흔히 사용된다. 그렇지만 널리 알려지지는 않았는데, 사람들이 이것을 "상속"이라 생각하지 않기 때문이다.

사람들은 "상속"과 "클래스 상속"을 거의 같게 발전시켜와서, 이 수평적 상속이 훨씬 더 일반적으로 쓰이고 있어도 이것을 다른 방식의 상속이라 인정하지 않는다.

수평적 상속은 매우 흔하고 단순하며, 사람들이 실감하지도 못한 채로 매일 사용하고 있다.

가장 빈번하게 사용되는 라이브러리들에서 가장 사용이 많은 유틸리티들을 찾아보자 :
`jQuery.extend()`, `underscore.extend()`, `lodash.assign()`, ES6의 `Object.assign()`이 증거가 될 것이다.

<br>

### 상속에 대해 열린 마음을 가져라.

만약 당신이 언어를 멋대로 매우 좁은 시각으로 이해한다면, 넓은 영역에 걸쳐있는 여러 문제들을 쉽게 풀어낼 수 있는 더욱 간단한 해결법들을 스스로 보지 않는 것과 같다.
