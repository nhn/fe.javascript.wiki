## Weekly Magazine
* [Javascript Weekly] [Issue 359 — November 3, 2017](http://javascriptweekly.com/issues/359)
* [FrontEnd Focus] [Issue 314 — November 1, 2017](http://frontendfocus.co/issues/314)
* [Node Weekly] [Issue 212 — November 2, 2017](http://nodeweekly.com/issues/212)

## Weekly Pick!
> 원글 : [Napa.js: a multi-threaded JavaScript runtime](https://www.linkedin.com/pulse/napajs-multi-threaded-javascript-runtime-daiyi-peng)

# Napa.js: 멀티스레드 자바스크립트 런타임
Napa.js는 [V8](https://github.com/v8/v8) 기반의 멀티스레드 자바스크립트 런타임이다. 원래는 Bing에서 반복적인 서비스를 끊김없이 고성능으로 개발하기 위해 디자인되었다. 그리고 프로젝트가 성장하게 되면서, 여러 개의 독립된 V8이 자바스크립트를 실행하고 서로 통신하는 것과 같이 CPU를 많이 필요로 하는 작업에서 [Node.js](https://nodejs.org/)를 보완하는데 유용하다는 것을 알게 되었다. Napa.js는 Node.js의 모듈로 사용할 수도 있지만, Node.js 없이도 호스트 프로세스 내에서 탑재될 수도 있다.

## 왜 Napa.js를 써야하나?
2007년 7월 17일, Jeff Atwood는 Time Berners-Lee의 [최소한의 힘 원리](https://blog.codinghorror.com/the-principle-of-least-power/)에 대한 결과로서 "자바스크립트로 작성될 수 있는 모든 프로그램은 결국 자바스크립트로 작성된다"라고 명시한 Atwood의 법칙을 제안했다.

이 법칙은 [Node.js](https://nodejs.org/en/)와 [NPM](https://www.npmjs.com/)의 방대한 모듈 생태계, 그리고 Angular.js, React, 그리고 [기타 등등](https://www.reddit.com/r/atwoodslaw/)에서 나타나고 있으며, 그 후 몇 년동안 더 많이 진행되고 있다. "자바스크립트로 할 수 있는 것"은 "자바스크립트가 결국 무엇을 할 것인가"로 연결된다.

우리는 마스크로소프트의 Bing에서 백엔드 서비스를 연구하면서, 그 중 많은 서비스가 성능 상의 이유로 C++로 구현되어 처리되고 있는 것을 알게 되었다. 그리고 Bing의 서버 스택은 알고리즘이 매주 추가되고 수정되고 제거되면서 빠르게 변경되어 갔다. 우리가 만일 성능과 빠른 대응을 동시에 수용할 수 있는 방법이 있다면, 엔지니어링 프로세스가 재정의될 수 있을 것이다. 그래서 우리는 몇 가지 동적 언어를 조사해 보았고, 자바스크립트는 빠른 [V8 엔진](https://github.com/v8/v8/wiki)과 NPM의 큰 모듈 생태계 때문에 눈에 띄었다.

우리는 요구 사항은 다음 4가지를 만족해야 했다: 1) 알고리즘을 빠르게 반복할 수 있는 메카니즘이 제공될 것; 2) 멀티코어의 이점을 살릴 수 있을 것; 3) 여러 작업 간에 특정구조의 메모리를 공유할 수 있을 것; 4) 세분화된 병렬 처리가 가능해야 하므로 스레드 간 통신 비용을 최소화할 것.

그 당시에 Node에는 CPU를 많이 사용하는 작업을 지원하기 위해 두 가지 방법이 있었다. [Computational code in C++ exposed as async JavaScript function](https://softwareengineering.stackexchange.com/questions/307944/node-js-c-addons-to-do-all-major-computations)과 [Node cluster](https://nodejs.org/api/cluster.html)이다. 전자는 첫 번째 요구사항을 만족시키지 못했고 후자는 세 번째 요구사항을 만족시킬 수가 없었다.

그래서 Napa.js를 시작하게 되었고, 우리는 Node로부터 배우며 영감을 받게 되었다. 우리는 자바스크립트에서 멀티스레드 프로그래밍 모델이 필수적이고, 개발자가 자바스크립트와 C++ 사이에서 유연하면서도 균형있게 대처할 수 있을 것으로 확신했다. 심지어 성능이 중요한 프로젝트에서도, 개발자들은 자바스크립트로 모든 것을 시작할 수가 있다. 그리고 로직을 반복하고, 수렴하는 것을 포함하여, 최종적으로는 로직을 점차적으로 C++로 변환할 수도 있을 것이다. [80/20의 법칙](https://en.wikipedia.org/wiki/Pareto_principle)이 여기에도 적용될 수 있다. 코드의 20% 미만이 성능의 80%에 영향을 미친다. (컨트롤 흐름과 같이)매우 자주 변경되는 부분은 자바스크립트로, 빈번히 사용되고 성능에 중요한 코드는 C++로, 이 조합으로 네이티브에 근접한 성능의 서비스를 만들 수 있다면 매우 좋을 것이다. 이 프로그래밍 모델은 사실상 오늘 날 C++로 작성된 모든 서비스에 적용될 수 있다.

## Napa.js는 어떻게 동작하는가

다음의 개념은 Napa.js의 동작을 이해하는데 꼭 필요하다.

### Zone
Napa.js에서 멀티 스레드와 관련된 모든 작업은 Zone이라는 개념을 중심으로 이루어진다. Zone은 정책을 결정하고 자바스크립트 코드를 실행시키는 기본 단위이다. 하나의 프로세스는 여러 개의 Zone을 가지며, 각 Zone은 여러 개의 자바스크립트 Worker로 구성된다.

![architecture](https://user-images.githubusercontent.com/26706716/32421153-ddfd8222-c2d8-11e7-8ce2-a119d93dfe25.png)

Zone 내에서 모든 Worker는 대칭적인데, 같은 코드를 로드하고 브로드캐스트를 제공하며 특정 Worker를 구분하지 않고 요청을 처리한다. 기본적으로 Zone에게 특정 Worker에서 코드가 실행되도록 요청할 수가 없다. 서로 다른 Zone 사이에서 Worker는 비대칭적인데, 다른 코드를 로드하거나, 혹은 같은 코드를 로드하지만 힙 크기나 보안 설정 등의 다른 정책을 가질 수도 있다.

아래와 같이 두 가지 타입의 Zone이 있다.

* **Napa Zone** - Zone은 Napa.js가 관리하는 자바스크립트 Worker(독립적인 V8로 구동되는)로 구성되어 있다.
* **Node zone** - 하나의 가상 Zone은 Node.js의 이벤트 루프에서 구동되고 Node.js의 모든 기능을 사용할 수 있다.

이런 복합적인 구성은 무거운 작업에서는 Napa Zone을 사용하고 IO가 중요한 작업에는 Node Zone을 사용할 수 있도록 해준다. Node Zone은 또한 Napa Zone에서는 지원되지 않는 부족한 Node API들을 사용할 수 있다.

다음 코드는 8개의 Worker로 Napa Zone을 만든다.

```js
var napa = require('napajs');
var zone = napa.zone.create('sample-zone', { workers: 8 });
```
그리고 Node Zone에 접근하는 코드이다.
```js
var zone = napa.zone.node;
```

Zone에서는 두 가지 동작이 실행된다.
1. **Broadcast** - 모든 Worker의 상태를 변경시키는 코드를 실행한다. 비동기 동작에서는 Promise를 리턴한다. Promise를 통해서는 동작이 성공인지 실패인지만 알 수 있다. Broadcast는 프로그램을 부트스트랩(일련의 동작을 수행하도록)시키거나 객체를 미리 캐시하거나 프로그램 설정을 변경할 때 쓴다.
2. **Execute** - 임의의 Worker가 Worekr의 상태를 바꾸지 않는 코드를 실행한다. 결과를 반환하기 위해 Promise를 리턴한다. Execute는 실제적인 작업을 하기 위해 만들어 진 것이다.

Zone의 동작들은 선착순으로 이루어지며, Broadcast는 Execute에 비해 높은 우선순위를 가진다.

다음 코드는 Broadcast와 Execute가 어떻게 협업되는지 보여주는 간단한 예이다.

```js
function foo() {
   console.log('hi');
}

// This setups function definition of foo in all workers in the zone.
zone.broadcast(foo.toString());

// This execute function foo on an arbitrary worker.
zone.execute(() => { global.foo() });
```
Zone에 대한 더 자세한 정보는 [여기](https://github.com/Microsoft/napajs/blob/master/docs/api/zone.md)에서 찾을 수 있다.


### 자바스크립트의 값 전달하기
V8은 여러 독립적인 런타임 사이에서 자바스크립트가 동작될 수 있도록 만들어지지는 않았다. 이 말은 모든 독립적인 런타임들이 각각의 힙 메모리를 관리한다는 뜻이다. 하나의 런타임에서 다른 런타임으로 값을 전달하려면 값이 마샬링/언마샬링 되어야 한다.

다음의 개념들이 이러한 패턴을 구현하는데 도입되었다.

### 전달 가능한 타입들
전달 가능한 타입들은 Worker들 간에 투명하게 공유되거나 전달될 수 있는 자바스크립트 타입들이다. Broadcast와 Execute에서 인자로 전달될 수 있는 값으로 사용된다. 또한 Set과 Get을 통해서 key/value 쌍으로 된 객체를 공유할 수 있다.

전달 가능한 타입들은,

* 자바스크립트 기본 타입들: null, boolean, number, string
* Transportable 인터페이스를 구현한 (타입스크립트 클래스의)객체
* 위에서 말한 타입들을 가지는 배열이나 일반적인 자바스크립트 객체
* 한 개의 undefined 자바스크립트 값

값 전달에 대해서 더 자세한 정보는 [여기](https://github.com/Microsoft/napajs/blob/master/docs/api/transport.md)에서 볼 수 있다.

### Cross-worker Storage
Store API는 인자를 통해서 전달되는 객체들에서, 자바스크립트 Worker 간에 전달 가능한 타입들을 공유하기 위한 필요성 때문에 도입되었다. `store.set`이 실행되는 동안, 마샬링된 값은 JSON으로 프로세스의 힙에 저장되어 모든 스레드에서 접근할 수 있고, `store.get`을 통해 사용자는 해당 값을 언마샬링할 수가 있다.

다음의 코드는 store를 사용해 객체를 공유하는 것을 보여준다.

```js
var napa = require('napajs');

var zone = napa.zone.create('zone1');
var store = napa.store.create('store1');

// Set 'key1' in node.
store.set('key1', { 
    a: 1, 
    b: "2", 
    c: napa.memory.crtAllocator      // transportable complex type.
});

// Get 'key1' in another thread.
zone.execute(() => {
    var store = global.napa.store.get('store1');
    console.log(store.get('key1'));
});
```
매우 편리한 방법이지만, 트랜잭션이나 요청 내에서 값을 전달하기 위해 store를 사용하는 것은 권장하지 않는다. 인자를 통해 객체를 전달하는 것 이상으로 오버헤드가 있기 때문이다(추가적인 잠김 현상 등이 있다). 또한 인자 전달은 레퍼런스 카운팅을 통해 자동으로 관리되지만, 사용 후에는 개발자가 직접 키를 삭제해 주어야만 한다. 

store에 대한 자세한 정보는 [여기](https://github.com/Microsoft/napajs/blob/master/docs/api/store.md)에서 찾을 수 있다.

### 현재는 단계는 어디인가
Napa.js는 [napajs](https://www.npmjs.com/package/napajs) 패키지로 NPM에 배포되었다. 소스 코드는 [Github](https://github.com/Microsoft/napajs)에 있다. 지금은 새로운 기능을 활발하게 개발하고 있고, 버그 수정과 자바스크립트의 생산성을 살리면서 네이티브 성능을 낼 수 있도록 Napa.js를 잘 사용할 수 있는 패턴을 연구하고 있다. 앞으로 몇 달 동안은, 스레드 간 통신 오버헤드를 최소화하고 장시간 대기시간이 중요한 프로그램 상에서 GC의 영향을 최소화시키는데 집중할 것이다.

계속 지켜봐 주길 바란다.