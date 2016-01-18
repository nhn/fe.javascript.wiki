# Weekly Magazine
* [Javascript Weekly] [Issue 266 — January 15, 2016](http://javascriptweekly.com/issues/266)
* [HTML5 Weekly] [Issue 222 — January 13, 2016](http://html5weekly.com/issues/222)
* [Node Weekly] [Issue 120 — January 15, 2016](http://nodeweekly.com/issues/120)

<br>

# Weekly Pick!
### ParallelJS를 이용한 JavaScript 병렬 프로그래밍

> 원문<br>
http://www.sitepoint.com/parallel-javascript-with-paralleljs/?utm_source=javascriptweekly&utm_medium=email

새로운 가능성을 열어 줄 HTML5의 추가 스펙 중 [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)의 Worker 인터페이스가 있다. 이전엔 JavaScript로 무거운 연산을 하는 동안 UI스레드를 멈추지 않게 하기 위해 여러 꼼수를 적용해야만 했다. Worker 인터페이스는 긴 런타임 기능과 비용이 큰 계산을 할 수 있는 함수를 만들수 있게 해 줄 뿐만 아니라 동시에 여러 연산을 수행할 수 있는 기능도 제공한다.

이 글에서 멀티 스레딩의 중요성과 사용법 그리고 ParallelJS 라이브러리를 이용해 쉽게 구현하는 방법에 대해 다루려 한다.

## 왜 멀티 스레드를 사용해야 하는가?

역사적으로, 스레드를 만드는 기능은 프로세스 내에서 작업을 나누는 세련된 방법을 제공했다. OS는 주어진 시간을 각 스레드에게 나눌 책임을 가지고, 우선순위가 높은 스레드는 낮은 스레드보다 더 많은 일을 하거나 하는 방식으로 말이다.

지난 몇 년간, 모던 CPU의 컴퓨팅 기능을 사용함에 있어 동시 멀티스레딩 (SMT)이 필수가 되었다. 이유는 간단하다: 면적 당 트랜지스터에 관한 무어의 법칙이 아직 유효하다. 

하지만 MHz 스케일링은 몇 가지 이유로 인해 발전이 멈춘 상태다. 그래서 트랜지스터들을 다른 방법으로 사용해야만 했다. 결국 설계학적 발전 (예를 들면 SIMD)과 멀티 코어가 최적의 선택이라는 결론에 도달하게 되었다.

![1452679685moore](https://cloud.githubusercontent.com/assets/12269564/12381007/7104a54e-bdc4-11e5-958e-c038046b866d.png)

SMT를 쓰기 위해서는 병렬적으로 실행되어 단일 결과를 반환하는 코드를 작성해야 한다. 이 때 순차적인 코드 중 하나를 병렬화는 작업은 대부분 어렵거나 비효율적이기 때문에 실제로 작업을 하기 전에 암달의 법칙 알고리즘을 먼저 고려해 본다.

![1452679655amdahl](https://cloud.githubusercontent.com/assets/12269564/12381009/738cf14a-bdc4-11e5-96ef-db423bb3dae6.png)

S는 얼만큼의 성능 향상을 할 수 있는지를 나타내며, N은 병렬 작업의 수 (예를 들면 프로세서, 코어 또는 스레드)이고 P는 개선을 할 부분이 전체에서 어느정도인지를 나타내는 %이다. 미래에는 병렬 알고리즘에 의존하는 더 많은 코어 아키텍쳐가 사용될 수 있다. 예를 들어 Xeon Phi 와 같은 플랫폼에서 말이다.

마지막으로 우리는 동시 응용 프로그램과 병렬 실행의 컨셉을 구분해야 할 필요가 있다. 병렬 실행은 말그대로 계산을 병렬으로 실행하는 것이고 이와 대조적으로 동시성은 독립적인 실행 프로세스의 조합을 말하는 것이다.

## JavaScript 에서의 멀티 스레딩

JavaScript에서 동시성 프로그래밍을 하는 법에 대해서는 우리가 이미 알고 있다. 바로 콜백을 이용하는 것인데, 이를 이용해 병렬 프로그램을 할 수 있다!

JavaScript 코드는 Event Loop 방법으로 싱글 스레드에 의해 실행된다. 이로 인해 외부 또는 내부의 리소스에 대해 비동기 요청을 할 수 있는 좋은 추상적 방법을 제공하고 있다. 또한 이 전에 정의되었던 콜백은 항상 호출되었다는 것을 보장한다. 여기엔 크로스 스레딩 예외, 레이스 컨디션, 기타 스레드 간 문제가 없다. 이런 특성으로 인해 SMT를 JavaScript에 적용할 수 없는 것으로 보인다.

Worker인터페이스의 도입으로 이런 문제에 대해 세련된 해결책이 발견됐다. 메인 응용 프로그램의 관점에서 웹 워커의 코드는 동시적으로 실행되는 작업으로 취급된다. 서로간의 통신은 호스트 내의 웹 페이지간 통신 기능을 제공하는 Message API를 사용한다.

예를 들어 다음의 코드는 메시지를 보낸 주체에게 응답 메시지를 보내는 코드이다.

```js
window.addEventListener('message', function (event) {
    event.source.postMessage('Howdy Cowboy!', event.origin);
}, false);
```

이론적으로 웹 워커는 또 다른 웹 워커를 만들 수 있다. 하지만 실제로는 브라우저가 이를 막고 있다. 때문에 웹 워커간의 통신은 오직 메인 어플리케이션을 통해서만 가능하다. Message API를 통한 통신은 마치 비동기 통신과 같이 동시적으로 수행된다. 처음에는 이 부분이 이상하다고 느낄 수 있지만 이는 몇 가지 장점이 있다. 가장 중요한 장점은 바로 레이스 컨디션을 신경쓰지 않아도 되는 것이다.

소수를 구하는 코드 예제를 보자. 이 코드는 시작과 끝을 나타내는 두 파라미터를 받아 소수를 구한다. 다음의 내용이 prime.js 라는 파일의 내용이다.

```js
onmessage = function (event) {
    var arguments = JSON.parse(event.data);
    run(arguments.start, arguments.end);
};
function run (start, end) {
    var n = start;
        
    while (n < end) {
        var k = Math.sqrt(n);
        var found = false;
        
        for (var i = 2; !found && i <= k; ++i) {
            found = n % i === 0;
        }
            
        if (!found) {
            postMessage(n.toString());
        }
            
        n++;
    }
}

```

이제 메인 어플리케이션에서 Worker를 동작시키기만 하면 된다.

```js
if (typeof Worker !== 'undefined') {
    var w = new Worker('prime.js');
    w.onmessage = function(event) {
        console.log(event);
    };
    var args = { start : 100, end : 10000 };
    w.postMessage(JSON.stringify(args));
}
```

뭔가 해야 할 게 많다. 특히 다른 파일을 사용해야한다는 점이 짜증난다. 코드가 분리된다는 점에 있어서는 좋아 보이지만 조그마한 작업마저도 별도의 파일이 되어야 한다는 점은 불필요해 보인다. 다행히도 다른 방법이 있다. 다음 코드를 보자.

```js
var fs = (function () { 
     
}).toString(); 
var blob = new Blob(
   [fs.substr(13, fs.length - 14)],
   { type: 'text/javascript' }
);
var url = window.URL.createObjectURL(blob);
var worker = new Worker(url);
```

물론,  매직넘버 13과 14, 브라우저 제약, Blob과 createObjectURL 말고 더 나은 솔루션을 찾고 싶을수도 있다. 매직넘버 13, 14는 함수를 문자열로 만든 뒤 body만 남기고 앞뒤를 자르는 것이다.

라이브러리의 도움을 받을 수 있다.

## ParallelJS

이제 [ParallelJS](http://adambom.github.io/parallel.js/) 가 등장할 차례가 되었다. ParallelJS는 웹 워커를 쉽게 다룰 수 있는 깔끔한 API를 제공한다. 또 많은 헬퍼와 유용한 추상화 기능을 제공한다. 몇가지 데이터를 제공하는 것으로 시작한다.

```js
var p = new Parallel([1, 2, 3, 4, 5]);
console.log(p.data);
```

data 필드는 제공된 array를 yielding 한다. 아직 '병렬' 처리는 이뤄지지 않았지만 인스턴스 p가 몇 가지 메서드를 가지고 있다. 예를 들어 spawn 은 새 웹 워커를 생성하고 Promise 를 반환한다.

```js
p.spawn(function (data) {
    return data.map(function (number) {
        return number * number;
    });
}).then(function (data) {
    console.log(data);
});
```

위 코드의 문제는 진정한 '동시성' 실행이 아니라는 점이다. 오직 단일 백그라운드 워커를 만들고 데이터를 받았을 뿐이다. 모든 배열 요소를 처리한 결과를 받은 것이다.

더 나은 방법은 바로 map 메서드를 사용하는 것이다.

```js
p.map(function (number) {
    return number * number;
}).then(function (data) {
    console.log(data);
});
```

앞선 예제는 조금 간단하다. 실제 예제에서는 많은 연산과 함수들이 사용된다. require 를 사용하면 여러 함수들을 도입할 수 있다.

```js
function factorial (n) { 
    return n < 2 ? 1 : n * factorial(n - 1);
}
 
p.require(factorial)

p.map(function (n) { 
    return Math.pow(10, n) / factorial(n); 
}).reduce(function (data) { 
    return data[0] + data[1]; 
}).then(function (data) {
    console.log(data);
});
```

reduce 함수는 파편화된 결과를 단일 결과로 집합해 주는 헬퍼 메서드이다. 여러 부분적 연산 결과를 모으거나, 여러 연산 결과로 한 동작을 할 수 있는  편리한 추상 기능을 제공한다.

## 결론

ParallelJS 는 웹 워커를 사용할 때 겪는 여러 불편한 점 들을 세련된 방법으로 해결할 수 있도록 해 준다. 추가적으로 유용한 추상 기능과 헬퍼 메서드를 제공한다. 앞으로 더 개선될 것이다.

JavaScript 에서 [SMT](https://hacks.mozilla.org/2014/10/introducing-simd-js/)를 다룰 수 있는 능력과 함께 벡터화 기능을 사용할 수 있다. SIMD.js 프로젝트가 현재 진행 중이다. 또 빠른 미래에 GPU연산을 이용할 수도 있을 것이다. CUDA의 NodeJS Wrapper 도 존재하지만 아직 raw JavaScript를 돌릴 수는 없는 것으로 안다.

그때까지 ParallelJS를 이용한 연산이 멀티 코어의 성능을 활용하는 좋은 방법이 될 것이다. 한번 실무에 적용해 보는 건 어떤가?