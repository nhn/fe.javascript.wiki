## Weekly Magazine

* [Javascript Weekly] [Issue 319 — January 26, 2017](http://javascriptweekly.com/issues/319)
* [FrontEnd Focus] [Issue 274 — January 25, 2017](http://frontendfocus.co/issues/274)
* [Node Weekly] [Issue 172 — January 26, 2017](http://nodeweekly.com/issues/172)

## Weekly Pick!
> 원글: http://www.2ality.com/2017/01/shared-array-buffer.html

ECMAScript의 proposal 상태였던 Lars T. Hansen의 "Shared memory and atomics"스펙이 이번주에 stage 4 가 되었고 ECMAScript 2017에 포함됐다. 이 스펙엔 새로운 생성자 함수 SharedArrayBuffer과 헬퍼 함수들을 가진 네임스페이스 객체 Atomics 가 추가되었는데 이 글에서 상세히 다룬다.

## 병렬성 vs. 동시성

시작하기 전에 "병렬성" 과 "동시성"에 대해 명확히 구분해 보자. 각 용어에 대한 정의는 많지만; 나는 주로 아래의 내용을 사용한다.

- 병렬성 (parallel vs. serial): 여러 작업을 동시에 실행한다
- 동시성 (concurrent vs. sequential): 여러 작업들을 일정 시간 내에 쪼개서 실행한다 (작업간의 순서는 없다)

두 용어는 밀접한 관계를 가지고 있지만, 다르다.

- 동시성 없는 병렬성: 단일 명령, 여러 데이터 처리(SIMD). 여러 계산이 동시에 일어나지만, 주어진 시간에는 단일 작업만 수행한다.
- 병렬성 없는 동시성: 단일 코어 CPU의 시분할 시스템에서 수행하는 멀티태스킹.

짧게나마 구분해보려 했지만 그래도 정확하게 구분하기는 어렵다. 용어를 바꿔써도 큰 문제가 없는 이유이기도 하다.

## 병렬 처리 모델

두 가지 병렬 처리 모델이 있다.

- 데이터 병렬처리: 같은 코드가 여러 시간에 걸쳐 병렬 실행됨. 인스턴스들이 같은 데이터셋의 다른 위치에서 동작함. 예를 들어: MapReduce는 데이터 병렬 처리 프로그래밍 모델임.
- 작업 병렬처리: 다른 코드 조각들이 병렬로 실행됨. 예를 들어: 웹 워커 와 프로세스 생성을 위한 유닉스 모델.

## 이전 JS병렬 처리

- JavaScript가 단일 스레드에서 실행되기 시작했다. 일부 작업은 비동기로 수행되었다: 브라우저는 보통 그 작업들을 별도의 스레드에서 실행한 후에 단일 스레드에게 결과를 전달했다, 콜백을 통해서 말이다.

- 웹 워커로 작업 병렬처리를 할 수 있게 되었다: 웹 워커는 비교적 무거운 편에 속하는 프로세스다. 각 워커는 별도의 전역 환경을 가지고 있었다. 기본적으로 데이터 공유는 없었지만 웹 워커끼리 또는 웹 워커와 메인 스레드간의 데이터 통신 기능이 생겼다.

  - 처음에는 문자열만 주고받을 수 있었다.
  - 그 후, [Structured cloning 알고리즘](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)이 소개되었다. 복사된 데이터를 주고받을 수 있게 되었다. 거의 모든 데이터에 Structured cloning을 사용할 수 있었다(JSON data, Typed Arrays, regular expressions, `Blob` objects, `ImageData` objects, 등.). 순환참조 문제도 깔끔하게 해결해 주었다. 하지만 Error 객체, Function객체, DOM객체는 복사할 수 없었다.
  - 웹 워커 간[Transferable](https://developer.mozilla.org/ko/docs/Web/API/Transferable) 데이터 이동: 송신측과 수신측이 데이터 접근 권한을 주고받음.

- WebGL을 통한 GPU연산: [편법이지만 아래처럼 잘 동작한다.](http://blog.stevensanderson.com/2014/06/11/write-massively-parallel-gpu-code-for-the-browser-with-webgl-ndc-2014/)

  - 입력: 데이터를 이미지로 변환함 (픽셀단위)
  - OpenGL의 픽셀 셰이더가 GPU연산을 함. 입력된 이미지가 변경됨.
  - 출력: 계산을 통해 변경된 이미지를 원래 데이터로 변환함.

- SIMD (low-level data parallelism): [ECMAScipt의 proposal 스펙 SIMD.js](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/SIMD)을 통해 여러 숫자를 동시에 연산할 수 있었다.

- PJS (코드네임 River Trail): 최종적으로는 무산된 프로젝트이다. JavaScript에 고 수준의 데이터 병렬 처리 API를 도입하고자 했던 프로젝트다. (map-reduce 등의 순수 함수) 그렇지만 일반 개발자나 엔진 개발자의 관심을 끌지 못했다. 폴리필 처리를 할 수 없어 구현되지 않으면 API를 사용해볼 수 없었다. 2015-01-05에 Lars T. Hansen은 Firefox에 실험적 기능으로 있던 이 기능을 [제거했다고 발표](https://bugzilla.mozilla.org/show_bug.cgi?id=1117724)했다.

## 다음: SharedArrayBuffer

그럼 다음은 무엇일까? low-level 병렬 처리의 관점에서의 다음 방향은 꽤 명확하다: 가능한 SIMD와 GPU 연산을 지원하는 것이다. 하지만 high-level 병렬 처리에서는 조금 애매하다. PJS의 실패 이후엔 더 그렇다.

JavaScript에 가장 적합한 high-level 병렬 기능을 추가하기 위해 어떻게 접근해야 할까? 웹의 확장 원칙을 따르는 "shared memory and atomic" (a.k.a. "SharedArrayBuffers")는 low-level 도구들을 제공해 조금 더 높은 수준의 구조를 구현할 수 있게 한다.

## Shared Array Buffers

Shared Array Buffers 는 살짝 고 수준의 동시성 추상화를 위한 저 수준의 도구 모음이다. 이를 통해 메인 스레드와 여러 웹 워커간에 `SharedArrayBuffer`객체 바이트들을 공유할 수 있다. 이는 두 가지 장점이 있다.

- 웹 워커 간 데이터를 빠르게 공유할 수 있다.
- 웹 워커 간 데이터 처리를 간단하고 빠르게 처리할 수 있다 (`postMessage()`와 대조된다)

## Shared Array Buffer 생성과 전송

```javascript
// main.js

const worker = new Worker('worker.js');

// 공유될 객체
const sharedBuffer = new SharedArrayBuffer( // (A)
  10 * Int32Array.BYTES_PER_ELEMENT);  // 10 elements

// 워커와 sharedBuffer를 공유함
worker.postMessage({sharedBuffer});  // clone

// Local only
const sharedArray = new Int32Array(sharedBuffer);  // (B)
```

Shared Array Buffer는 일반적인 ArrayBuffer를 만들듯이 만들 수 있다. (A)에서 생성자 호출과 함께 버퍼의 크기를 바이트로 지정해 주었다. 워커와 어떤 것을 공유하던간에 로컬에서 사용하려면 TypedArray로 감싸주면 된다 (B)

> 경고: 웹 워커에 Shared Array Buffer를 공유하려면 복제해야 한다. 하지만 특정 JavaScript엔진에서는 아직 예전 버전의 API를 사용하고 있어 아래처럼 별도로 전송해주어야 한다.

```javascript
worker.postMessage({sharedBuffer}, [sharedBuffer]);  // transfer it
```

최종 버전의 API에서는 Shared Array Buffer를 공유함과 동시에 접근 권한을 잃는다.

## Shared Array Buffer 받기

웹 워커에서는 아래처럼 구현하면 된다.

```javascript
// worker.js
self.addEventListener('message', function(event) {
  const {sharedBuffer} = event.data;
  const sharedArray = new Int32Array(sharedBuffer);  // (A)
});
```

메인 스레드에서 보낸 Shared Array Buffer를 꺼내 Typed Array로 감쌌다. (A) 이렇게 해서 로컬에서 사용할 수 있다.

## Shared Array Buffer 접근하기

만약 일반 메모리 사용하듯이 Shared Array Buffer를 사용하려고 하면, 두 가지 문제에 직면한다.

### 문제1: 완전히 처리되지 않은 결과를 읽을 수 있다.

다음의 코드를 보자. main.js 와 worker.js는 이전 예제처럼 설정되었다고 가정한다.

```javascript
// 공유하기 전에 값을 초기화함
sharedArray[0] = 1;

// main.js
sharedArray[0] = 2;

// worker.js
while (sharedArray[0] === 1);  // (A)
console.log(sharedArray[0]);  // (B)
```

공유 상태를 전달하기까지는 시간이 소요되기 때문에 (A), (B)둘다 1이나 2가 아닐수도 있다.

### 문제2: 쓰기 순서 조정 문제

앞서 언급한 결과 값 문제를 무시하더라도. 데이터를 읽는 쪽이 (아래 예제의 `worker.js`) 쓰는 쪽의 (`main.js`) 처리 순서와 상관이 없이 동작한다는 문제에 직면한다.

```javascript
// 공유하기 전에 값을 초기화함
sharedArray[0] = 1;

// main.js
sharedArray[0] = 2;
sharedArray[0] = 3;

// worker.js
let v;
while ((v = sharedArray[0]) === 1);
console.log(v);  // 2나 3이 된다.
```

`worker.js`는 `main.js`가 2를 쓴 다음 3을 쓸때까지 기다리지 않는다. 이는 같은 스레드 내에서 컴파일러가(심지어 CPU도) 중간에 읽기가 없으면 쓰기의 순서를 임의로 조정하기 때문이다.

어떻게 이 두 가지 문제를 해결할 수 있을까?

## 해법: `Atomics`

Shared Array Buffers로 직접 연산을 할 수 없고 네임스페이스 객체 `Atomics`의 함수들을 사용해야 한다. 예를 들어 이전의 두 코드를 아래와 같이 사용한다.

```javascript
// 공유하기 전에 값을 초기화함
Atomics.store(sharedArray, 0, 1);

// main.js
Atomics.store(sharedArray, 0, 2);

// worker.js
while (Atomics.load(sharedArray, 0) === 1);  // (A)
console.log(Atomics.load(sharedArray, 0));  // (B)
```

`Atomics`는 두 가지를 보장한다.

- 연산을 데이터베이스 트랜잭션처럼 수행한다: 모든 쓰기는 한 단계로 수행된다; 중간 상태를 볼 수 없다.
- 추가적으로 쓰기의 순서 역시 고정된다. 어떠한 경우에도 재조정되지 않는다.

## Shared Array Buffers 와 JavaScript의 run-to-completion 의미

JavaScript는 run-to-completion으로 동작한다: 모든 함수는 종료될때까지 다른 스레드에 의해 방해받지 않는다. 함수는 트랜잭션이 되며 자신의 알고리즘이 수행되는 중에 처리되는 값을 볼 수 없다.

하지만 Shared Array Buffers는 run-to-completion(RTC) 규칙에 어긋난다: 함수가 동작중일 때에도 다른 스레드에 의해 값이 바뀔 수 있다. 하지만 Shared Array Buffers를 직접 사용하지 않으면 안전하다.

이는 `async`함수가 RTC 규칙을 어긋나는 것과 살짝 비슷한 이치다. 거긴 `await`이라는 키워드를 통해 연산을 블로킹하고 있다.

## Shared Array Buffer와 asm.js 와 웹 어셈블리

Shared Array Buffers 는 emscripten에서 pthreads를 asm.js 로 컴파일하는 데 사용 가능하다. 다음은 [emscripten의 문서 일부의 인용](https://kripken.github.io/emscripten-site/docs/porting/pthreads.html)이다.

> [Shared Array Buffers allow] Emscripten applications to share the main memory heap between web workers. This along with primitives for low level atomics and futex support enables Emscripten to implement support for the Pthreads (POSIX threads) API.

요는, 멀티스레드 C나 C++ 코드를 asm.js로 컴파일 할 수 있다는 이야기다.

웹 어셈블리에 멀티 스레딩을 어떻게 도입하는 것이 좋을지 [논의가 진행중](https://github.com/WebAssembly/design/issues/104)이다. 웹 워커는 비교적 무거워서 웹 어셈블리에선 경량 스레드를 도입할 여지가 있다. 여기서 [웹 어셈블리의 로드맵](http://webassembly.org/docs/future-features/)을 볼 수 있다.

## 숫자 외의 데이터 공유하기

지금 당장은 숫자 배열 (32bit long)만 공유할 수 있다. 따라서 그 외의 값을 공유하려면 변환해야 한다. 아래 도구들이 유용할 것이다.

- [`TextEncoder`와 `TextDecoder`](https://encoding.spec.whatwg.org/#api): 문자열을 `Uint8Array` 인스턴스로 변경할 수 있는 오래된 방법이다.

- [stringview.js](https://github.com/madmurphy/stringview.js): 문자열을 문자 배열로 다루기 위한 라이브러리이다. Array Buffer를 사용한다.

- [FlatJS](https://github.com/lars-t-hansen/flatjs): JavaScript의 복잡한 데이터 구조(객체, 클래스, 배열)를 평면 데이터(ArrayBuffer, SharedArrayBuffer)로 변환해주는 라이브러리이다. JavaScript+FlatJS가 일반 JavaScript로 컴파일된다. 일부 자바스크립트 변종 (TypeScript 등.)도 지원한다.

- [TurboScript](https://dump.01alchemist.com/2016/12/31/future-webhpc-parallel-programming-with-javascript-the-new-era-about-to-begin/) 는 빠른 병렬 프로그래밍을 위한 자바스크립트 변종이다. asm.js와 WebAssembly로 컴파일된다.

결국, 위의 라이브러리들은 데이터 공유를 위한 추가적인 '조금 더 고수준'의 메커니즘을 제공한다.

## Shared Array Buffers를 사용한 코드는 얼마나 빠를까?

Lars T. Hansen은 만델브로트 알고리즘을 1개의 웹 워커를 이용한 직렬 구현 버전과 웹 워커 4인스턴스를 이용한 병렬 버전으로 구현해 비교했다. ("[A Taste of JavaScript's New Parallel Primitives](https://hacks.mozilla.org/2016/05/a-taste-of-javascripts-new-parallel-primitives/)"란 문서로 여러분들도 볼 수 있다.) 전자는 초당 6.9 프레임으로 동작했고 후자는 초당 25.4프레임으로 동작했다. 웹 워커가 늘어날수록 프레임 수는 증가할 것이다.

Hansen은 성능의 증가는 인상적이지만 병렬로 갈 수록 코드가 복잡해졌다고 언급했다.

## 예제

> 역자 주: 예제에서는 SharedArrayBuffer를 담당한 Lars T. Hansen이 만든 유틸성 코드 (공유 잠금)를 설명합니다. API 자체가 후위증감연산을 하기 때문에 전체적으로 코드가 복잡합니다.
>
>하여 사용예제만 보시고 '자바스크립트에서도 SharedArrayBuffer를 응용해 코드가 일시 정지하는 형태로 공유 잠금을 흉내낼 수 있다' 정도로 이해하시고 코드 상세설명은 넘어가셔도 무방합니다.

조금 더 포괄적인 내용을 담은 예제는 Github의 [shared-array-buffer-demo](https://github.com/rauschma/shared-array-buffer-demo)에서 볼 수 있고. [데모를 직접 실행](https://rauschma.github.io/shared-array-buffer-demo/)해 볼 수도 있다.

## 공유 잠금 사용하기

메인 스레드에서는 공유 메모리를 설정해 값을 쓰고 잠궈 웹 워커에게 전달한다(A). 사용자가 버튼을 클릭하면 잠금을 해제한다(B).

```javascript
// main.js

// 공유 메모리 설정
const sharedBuffer = new SharedArrayBuffer(
    1 * Int32Array.BYTES_PER_ELEMENT);
const sharedArray = new Int32Array(sharedBuffer);

// 공유 잠금 설정
Lock.initialize(sharedArray, 0);
const lock = new Lock(sharedArray, 0);
lock.lock(); // sharedBuffer 에 쓰기

worker.postMessage({sharedBuffer}); // (A)

document.getElementById('unlock').addEventListener(
    'click', event => {
      event.preventDefault();
      lock.unlock(); // (B)
    });
```

웹 워커에서는 메인 스레드에서 넘어온 Shared Array Buffer로 로컬 버전의 잠금을 생성한다. 라인 (B)에서 해당 공유 데이터의 잠금이 해제될때까지 기다린다. (A), (C)에서 브라우저의 페이지에 보일 메시지를 메인 스레드에게 보낸다. `self.postMessage()`를 마치 `console.log()`처럼 사용하고 있다.

```javascript
// worker.js

self.addEventListener('message', function (event) {
    const {sharedBuffer} = event.data;
    const lock = new Lock(new Int32Array(sharedBuffer), 0);

    self.postMessage('Waiting for lock...'); // (A)
    lock.lock(); // (B) blocks!
    self.postMessage('Unlocked'); // (C)
});
```

(B)에서 잠금이 해제될때까지 기다리는 것이 주목할만한 부분이다. 이 부분은 정말 블로킹이 되는 부분이고 JavaScript 에선 아직까지 없었던 기능이다. (`async` 함수의 `await`과 비슷하다)

## 공유 잠금 구현하기

이 장에서 우린 Lars T. Hansen의 ES6 `SharedArrayBuffer` 공유 잠금 기능 구현을 볼 것이다. 기능 구현을 위해 `Atomics`의 아래 함수를 사용해야 한다.

- Atomics.compareExchange(ta: TypedArray<T>, index, expectedValue, replacementValue): T
  만약 `ta[index]` 가 `expectedValue`일 경우 그 값을 `replacementValue`로 바꾸고 ta[index]의 이전(또는 바뀌지 않은) 값을 반환한다.

구현은 몇개의 상수와 생성자로 시작한다.

```javascript
const UNLOCKED = 0;
const LOCKED_NO_WAITERS = 1;
const LOCKED_POSSIBLE_WAITERS = 2;

// Number of shared Int32 locations needed by the lock.
const NUMINTS = 1;
    
class Lock {

    /**
     * @param iab an Int32Array wrapping a SharedArrayBuffer
     * @param ibase an index inside iab, leaving enough room for NUMINTS
     */
    constructor(iab, ibase) {
        // OMITTED: check parameters
        this.iab = iab;
        this.ibase = ibase;
    }
```

생성자는 파라미터들을 인스턴스 프로퍼티로 저장한다.

`lock()` 구현은 은 다음과 같다.

```javascript
/**
 * Acquire the lock, or block until we can. Locking is not recursive:
 * you must not hold the lock when calling this.
 */
lock() {
    const iab = this.iab;
    const stateIdx = this.ibase;
    var c;
    if ((c = Atomics.compareExchange(iab, stateIdx, // (A)
    UNLOCKED, LOCKED_NO_WAITERS)) !== UNLOCKED) {
        do {
            if (c === LOCKED_POSSIBLE_WAITERS // (B)
            || Atomics.compareExchange(iab, stateIdx,
            LOCKED_NO_WAITERS, LOCKED_POSSIBLE_WAITERS) !== UNLOCKED) {
                Atomics.wait(iab, stateIdx, // (C)
                    LOCKED_POSSIBLE_WAITERS, Number.POSITIVE_INFINITY);
            }
        } while ((c = Atomics.compareExchange(iab, stateIdx,
        UNLOCKED, LOCKED_POSSIBLE_WAITERS)) !== UNLOCKED);
    }
}
```

(A)에서 lock 값이 `UNLOCKED` 가 아니면 `LOCKED_NO_WAITERS` 로 바꾸고 있다. 잠겨있을 때에만 else 로 실행이 된다 (이 경우 `compareExchange()`는 어떠한 변경도 하지 않는다)

do-while 루프의 안쪽 (B)에선 waiter와 함께 잠겼거나 잠기지 않은 경우를 확인한다.  코드 흐름 상 기다려야 하기 때문에 `compareExchange()`는 현재 값이 LOCKED_NO_WAITER일 때 값을 LOCKED_POSSIBLE_WAITERS로 바꾼다.

(C)에서 값이 LOCKED_POSSIBLE_WAITERS이면 기다린다. 두 번째 파라미터로 인해 타임아웃 없이 값을 기다린다.

깨어난 뒤에도 잠겨있는 동안은 계속 루프를 수행한다. `compareExchange()`는 값이 UNLOCKED일 때 값을 LOCKED_POSSIBLE_WAITERS로 바꾼다. LOCKED_NO_WAITERS가 아닌 LOCKED_POSSIBLE_WAITERS로 바꾸는데 `unlock()`수행 후에 원래 값으로 돌려야 하기 때문이다. 일시적으로 UNLOCKED로 설정하고 깨운다.

`unlock()`구현은 아래와 같다.

```javascript
  /**
   * Unlock a lock that is held.  Anyone can unlock a lock that
   * is held; nobody can unlock a lock that is not held.
   */
  unlock() {
    const iab = this.iab;
    const stateIdx = this.ibase;
    var v0 = Atomics.sub(iab, stateIdx, 1); // (A)

    // Wake up a waiter if there are any
    if (v0 !== LOCKED_NO_WAITERS) { // (B)
      Atomics.store(iab, stateIdx, UNLOCKED);
      Atomics.wake(iab, stateIdx, 1);
    }
  }
```

(A)에서 ta[index]에 `-= 1` 연산을 하기 전 값을 읽는다. 그 후 잠금 값을 1씩 내리는데 LOCKED_NO_WAITERS는 UNLOCKED가 되고 LOCKED_POSSIBLE_WAITERS는 LOCKED가 된다.

만약에 (B)에서 이전 값이 LOCKED_NO_WAITERS면 현재 잠금 해제 상태이기 때문에 if문 안의 코드가 실행되지 않는다.

반대로 값이 LOCKED_POSSIBLE_WAITERS거나 UNLOCKED일 때. 전자의 경우 잠금은 해제되었지만 다른 waiter를 깨워야 하는 경우이므로 if안 코드를 실행한다. 후자의 경우 값이 -1이 될 것이므로 원래 값으로 돌리고 `wake()`는 아무 동작도 하지 않는다.

## 예제의 결론

`SharedArrayBuffer`를 통해 잠금에 대한 러프한 아이디어를 보았다. 멀티스레드 코드는 어떤 것들이 항상 변하기에 작성하기 어렵다. 추가: `lock.js`는 Linux kernel의 futex 구현을 참고했다 그리고 그 논문의 제목은 [Futexes is tricky](https://www.akkadia.org/drepper/futex.pdf) (pdf) 이다.

Shared Array Buffers에 대해 조금 더 깊게 알아보고 싶으면 [syncronic.js](https://github.com/lars-t-hansen/parlib-simple/blob/master/src/synchronic.js)와 [기반 문서](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4195.pdf)(pdf)를 참고하기 바란다.

## Shared memory and atomics API

### `SharedArrayBuffer`

#### Constructor:

  - `new SharedArrayBuffer(length)`<br />
    `length`바이트의 버퍼를 생성한다.

#### Static property:

  - `get SharedArrayBuffer[Symbol.species]`<br />
    기본적으로 `this`를 반환한다. slice()의 반환을 제어하기 위해 사용한다.

#### Instance properties:

  - `get SharedArrayBuffer.prototype.byteLength()`<br />
    버퍼의 길이를 바이트로 반환한다.

  - `SharedArrayBuffer.prototype.slice(start, end)`<br />
    `start` 부터 `end`까지의 값이 채워진 `this.constructor[Symbol.species]`의 새 인스턴스를 반환한다.

### `Atomics`

`Atomics` 함수들의 피연산자는 항상 SharedArrayBuffer로 감싸진 `Int8Array`, `Uint8Array`, `Int16Array`, `Uint16Array`, `Int32Array` 또는 `Uint32Array`이어야 한다.

모든 함수는 원자성을 보장한 연산을 한다. 연산 순서는 고정되며 컴파일러나 CPU에 의해 조정되지 않는다.

#### 값 불러오기와 저장

  - `Atomics.load(ta: TypedArray<T>, index): T`<br />
    값을 읽고 반환한다.

  - `Atomics.store(ta: TypedArray<T>, index, value: T): T`<br />
    값을 쓰고 반환한다.

  - `Atomics.exchange(ta: TypedArray<T>, index, value: T): T`<br />
    `ta[index]`에 값 `value`를 쓰고 변경 전의 값을 반환한다.

  - `Atomics.compareExchange(ta: TypedArray<T>, index, expectedValue, replacementValue): T`<br />
    만약 `ta[index]` 가 `expectedValue`일 경우 그 값을 `replacementValue`로 바꾸고 ta[index]의 이전(또는 바뀌지 않은) 값을 반환한다.

#### Typed Array요소의 단순 변경

각 함수들은 주어진 TypedArray의 index요소 값을 변경한다. 그리고 변경 전의 값을 반환한다.

  - `Atomics.add(ta: TypedArray<T>, inex, value): T`<br />
    `ta[index] += value` 를 수행한다. 변경 전 값을 반환한다.

  - `Atomics.sub(ta: TypedArray<T>, inex, value): T`<br />
    `ta[index] -= value` 를 수행한다. 변경 전 값을 반환한다.

  - `Atomics.and(ta: TypedArray<T>, inex, value): T`<br />
    `ta[index] &= value` 를 수행한다. 변경 전 값을 반환한다.

  - `Atomics.or(ta: TypedArray<T>, inex, value): T`<br />
    `ta[index] |= value` 를 수행한다. 변경 전 값을 반환한다.

  - `Atomics.xor(ta: TypedArray<T>, inex, value): T`<br />
    `ta[index] ^= value` 를 수행한다. 변경 전 값을 반환한다.

#### Waiting과 Waking

Wating과 waking은 첫 번째 인자 ta를 `Int32Array`의 인스턴스로만 받을 수 있다.

  - `Atomics.wait(ta: Int32Array, index, value, timeout=Number.POSITIVE_INFINITY): ('not-equal' | 'ok' | 'timed-out')`<br />
    `ta[index]`의 값이 `value`가 아닐 경우 `'not-equal'`을 반환한다. 아니라면 `Atomics.wake()`실행 전이나 타임아웃이 끝날 때까지 슬립 상태가 된다. 전자의 경우 'ok'를 반환하고. 후자의 경우 'timed-out' 문자를 반환한다. `timeout`은 밀리세컨드이다. `ta[index]가 value가 될때까지 기다린다`하고 기억하자.

  - `Atomics.wake(ta: Int32Array, index, count)`<br />
    `ta[index]`를 기다리는 워커를 `count`수 만큼 깨운다.

#### 기타

  - `Atomics.isLockFree(size)`<br />
    자바스크립트 엔진이 `size` 바이트 만큼을 잠금 없이 수정할 수 있는지 여부를 반환하는 함수로 주로 코드 최적화에 사용된다. 반환되는 값을 토대로 빌트인 연산함수 (compareExchange() 등)을 사용할지 아니면 임의의 잠금 코드를 사용할 지 분기처리할 수 있다. 현재 알려진 모든 하드웨어는 4 값을 지원하기 때문에 `Atomics.isLockFree(4)`는 항상 `true`를 반환한다.


## FAQ

### 어떤 브라우저에서 Shared Array Buffer를 사용할 수 있나요?

현재 내가 알고있는 브라우저는

  - Firefox (50.1.0+): about:config 페이지에서 javascript.options.shared_memory를 true로 한 후 사용 가능
  - Safari Technology Preview (Release 21+): 기본적으로 사용가능.
  - Chrome Canary (58.0+): 기능을 활성화하는 두 가지 방법 존재. Via chrome://flags/ (“Experimental enabled SharedArrayBuffer support in JavaScript”) --js-flags=--harmony-sharedarraybuffer --enable-blink-feature=SharedArrayBuffer

## 읽을 거리

Shared Array Buffers와 지원 기술에 대한 정보

  - [“Shared memory – a brief tutorial”](https://github.com/tc39/ecmascript_sharedmem/blob/master/TUTORIAL.md) by Lars T. Hansen

  - [“A Taste of JavaScript’s New Parallel Primitives”](https://hacks.mozilla.org/2016/05/a-taste-of-javascripts-new-parallel-primitives/) by Lars T. Hansen [a good intro to Shared Array Buffers]

  - [“SharedArrayBuffer and Atomics Stage 2.95 to Stage 3”](http://tc39.github.io/ecmascript_sharedmem/presentation-nov-2016.pdf) (PDF), slides by Shu-yu Guo and Lars T. Hansen (2016-11-30) [slides accompanying the ES proposal]

  - [“The Basics of Web Workers”](https://www.html5rocks.com/en/tutorials/workers/basics/) by Eric Bidelman [an introduction to web workers]

병렬처리와 관련된 다른 기술 블로그들

  - [“The Path to Parallel JavaScript”](https://blog.mozilla.org/javascript/2015/02/26/the-path-to-parallel-javascript/)by Dave Herman [a general overview of where JavaScript is heading after the abandonment of PJS]
  - [“Write massively-parallel GPU code for the browser with WebGL”](http://blog.stevensanderson.com/2014/06/11/write-massively-parallel-gpu-code-for-the-browser-with-webgl-ndc-2014/) by Steve Sanderson [fascinating talk that explains how to get WebGL to do computations for you on the GPU]

병렬 처리의 배경지식

  - [“Concurrency is not parallelism”](https://blog.golang.org/concurrency-is-not-parallelism) by Rob Pike [Pike uses the terms “concurrency” and “parallelism” slightly differently than I do in this blog post, providing an interesting complementary view]