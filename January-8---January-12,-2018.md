## Weekly Magazine
* [Javascript Weekly] [Issue 368 — January 12, 2018](http://javascriptweekly.com/issues/368)
* [FrontEnd Focus] [Issue 322 — January 10, 2018](https://frontendfoc.us/issues/322)
* [Node Weekly] [Issue 220 — January 11, 2018](https://nodeweekly.com/issues/220)

## Weekly Pick!
> 원글 : https://blog.sessionstack.com/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e

# JavaScript는 어떻게 동작하나: V8 엔진 속으로 + 최적화된 코드를 작성하기 위한 5가지 팁

우리는 몇 주전 자바스크립트와 자바스크립트의 동작에 대해 깊이 있게 알아보는 연재를 시작했다: 자바스크립트를 구성하고 있는 블록들과 이들의 실제 동작에 대해 알게 되면, 당신이 더 나은 코드와 웹 애프리케이션을 만들 것으로 생각했기 때문이다.

[이 시리즈의 첫 번째 글](https://blog.sessionstack.com/how-does-javascript-actually-work-part-1-b0bacc073cf)은 엔진, 실행환경, 호출 스택(call stack)에 대한 전반적인 지식을 제공하는 데 초점을 뒀다. 두 번째 글은 Google의 V8 자바스크립트 엔진의 내부 구성에 대해 파고들 것이다. 또한, 더 좋은 자바스크립트 코드를 작성하는 약간의 팁들(- [SessionStack](https://www.sessionstack.com/)의 개발팀이 제품을 만들 때 따르는 모범 사례들)도 제공할 것이다.

## 개요

**자바스크립트 엔진**은 자바스크립트 코드를 실행하는 프로그램 또는 인터프리터이다. 자바스크립트 엔진은 표준 인터프리터 또는 JIT(just-in-time) 컴파일러로 구현할 수 있다. JIT 컴파일러는 자바스크립트를 특정한 형식의 바이트 코드로 변환하는 것이다.

자바스크립트 엔진을 구현한 잘 알려진 프로젝트 목록은 다음과 같다.

* [V8](https://en.wikipedia.org/wiki/Chrome_V8) - 오픈소스, Google에 의해 개발되며, C++로 작성됨
* [Rhino](https://en.wikipedia.org/wiki/Rhino_%28JavaScript_engine%29) - Mozilla 재단에 의해 운영되는 오픈소스, 모두 Java로 개발됨
* [SpiderMonkey](https://en.wikipedia.org/wiki/SpiderMonkey) - 최초의 JavaScript 엔진, 예전에 Netscape Navigator에서 사용되었고, 현재는 Firefox의 엔진으로 사용되고 있음.
* [JavaScriptCore](https://en.wikipedia.org/wiki/WebKit#JavaScriptCore) - Nitro로 마케팅되는 오픈소스, Safari 용으로 Apple에 의해 개발됨
* [KJS](https://en.wikipedia.org/wiki/KJS_%28software%29) - KDE의 엔진, KDE 프로젝트의 Konqueror 웹 브라우저를 위해 Harri Potten이 개발
* [Chakra\(JScript9\)](https://en.wikipedia.org/wiki/Chakra_%28JScript_engine%29) - Internet Explorer
* [Chakra\(JavaScript\)](https://en.wikipedia.org/wiki/Chakra_%28JavaScript_engine%29) - Microsoft Edge
* [Nashorn](https://en.wikipedia.org/wiki/Nashorn_%28JavaScript_engine%29) - OpenJDK에 속하는 오픈소스, Oracle Java Languages and Tool Group에 의해 작성됨
* [JerryScript](https://en.wikipedia.org/wiki/JerryScript) - 사물 인터넷을 위한 경량화된 엔진

## V8은 왜 만들어졌을까?

Google에서 만든 V8 엔진은 C++로 작성된 오픈소스이다. V8은 Google Chrome의 엔진으로 사용된다. 다른 엔진들이 웹 브라우저용으로만 사용되는 것과 달리, V8은 Node.js의 실행환경이기도 하다.

![V8](https://cdn-images-1.medium.com/max/1600/1*AKKvE3QmN_ZQmEzSj16oXg.png)

V8은 원래 웹 브라우저에서 자바스크립트의 실행 성능을 향상하기 위해 만들어졌다. 속도를 향상하기 위해 V8은 인터프리터를 사용하지 않고, 자바스크립트 코드를 바로 기계어 코드로 변환한다. SpiderMonkey나 Rhino(Mozilla) 등의 많은 최신 자바스크립트 엔진은 **JIT (Just-In-Time) 컴파일러**를 구현하여 실행 시점에 자바스크립트 코드를 기계어 코드로 변환한다. V8도 이 방법을 사용한다. 다른 엔진과 주된 차이점은 V8은 기계어 변환 전 바이트 코드 또는 중간 코드를 생성하지 않는다는 것이다.

## 두 개의 컴파일러를 사용했던 V8

5.9 버전 이전(2017년 초에 릴리스)의 V8은 두 개의 컴파일러를 사용했다:

* full-codegen - 가볍고 매우 빠른 컴파일러, 간단하고 비교적 느린 기계어 코드를 생성
* Crankshaft - 더 복잡한 (Just-In-Time) 최적화 컴파일러, 고도로 최적화된 코드를 생성

V8 엔진은 또한, 내부적으로 여러 개의 스레드를 사용한다:

* 메인 스레드: 코드를 가져오고(fetch), 컴파일한 후 실행한다
* 컴파일을 위한 별도의 스레드: 코드가 최적화되는 동안, 메인 스레드는 계속 실행될 수 있다.
* 프로파일러 스레드: 실행시간이 긴 메서드를 런타임에게 알려주어 Crankshaft가 이 메서드를 최적화할 수 있게 한다.
* 몇 개의 스레드: Garbage Collector의 처리를 맡는다.

자바스크립트 코드가 최초로 실행될 때, V8은 **full-codegen**을 실행한다. 이 컴파일러는 파싱된 자바스크립트를 중간과정 없이 바로 기계어로 변환시킨다. 따라서 기계어 코드의 실행이 **매우 빨라진다**. V8은 컴파일 중 바이트 코드를 사용하지 않기 때문에 인터프리터가 필요 없어졌다.

코드가 몇 차례 실행되면, 프로파일러 스레드는 메서드 최적화에 필요한 데이터를 충분히 수집한 상태가 된다.

다음으로, **Crankshaft** 최적화가 또 다른 스레드에서 시작된다. 이 과정에서 자바스크립트의 추상 구문트리(abstract syntax tree)를 **Hydrogen**이라 불리는 고차원의 정적 단일할당(SSA: Static Single-Assignment)으로 변경하고 Hydrogen 그래프를 최적화한다. 대부분의 최적화는 이 단계에서 일어난다.

## Inlining

최적화의 첫 번째 과정은 가능한 많은 코드를 inlining하는 것이다. Inlining은 메서드가 호출되는 부분(함수가 호출되는 코드)을 호출된 함수 자체(body of the called function)로 대체하는 과정이다. 이 단순한 과정은 다음에 일어날 최적화 과정을 의미 있게 만든다.

![inling](https://cdn-images-1.medium.com/max/1600/0*RRgTDdRfLGEhuR7U.png)

## Hidden Class

자바스크립트는 프로토타입 기반의 언어이다: **클래스가 없으며,** 객체는 복제 과정을 통해 생성된다. 자바스크립트는 또한 동적인 프로그래밍 언어이다. 이는 프로퍼티들이 객체가 생성된 이후 쉽게 추가되거나 삭제될 수 있음을 의미한다.

대부분의 자바스크립트 인터프리터는 [hash function](https://en.wikipedia.org/wiki/Hash_function) 기반의 사전 구조(dictionary-like structures)를 사용하여, 프로퍼티의 값이 저장된 메모리 주소를 관리한다. 자바스크립트에서 프로퍼티의 값을 검색하는 것이 Java나 C#과 같은 비-동적 언어들에 비교해 많은 이유이다. Java에서 모든 객체의 프로퍼티들은 고정된 객체 레이아웃에 의해 결정된다. 이 값은 컴파일 전에 결정되며 실행 시점에 동적으로 추가되거나 변경될 수 없다(물론, C#은 [동적](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/dynamic) 타입을 갖고 있지만, 여기서 말하고자 하는 바는 아니다). 결과적으로, 프로퍼티 값들(또는 프로퍼티의 포인터들)은 고정된 오프셋 값을 갖는 연속된 버퍼로서 메모리에 저장된다. 오프셋의 길이는 프로퍼티의 타입에 따라 결정되기 때문에 자바스크립트에서 런타임에 프로퍼티의 타입을 변경하는 것은 불가능하다.

프로퍼티가 저장된 주소값을 찾기 위해 딕셔너리를 사용하는 것은 비효율적이므로, V8은 **히든 클래스(Hidden Class)**라는 방식을 사용한다. 히든 클래스는 런타임에 생성될 때를 제외하면 Java와 같은 언어들에서 사용되는 고정된 객체 레이아웃(클래스)과 비슷하게 동작한다. 이제 이것이 실제로 어떤 모습인지 살펴보자:

``` javascript
function Point(x, y) {
  this.x = x;
  this.y = y;
}

var p1 = new Point(1, 2);
```

"new Point(1, 2)"가 실행되면, V8은 "C0"라는 히든 클래스를 생성한다.

![initiate-hidden-class](https://cdn-images-1.medium.com/max/1600/1*pVnIrMZiB9iAz5sW28AixA.png)

아직 Point 객체에 프로퍼티가 할당되지 않았으므로, "C0"는 비어있다.

첫 번째 구문인 "this.x = x"가 실행되면("Point" 함수 안에 선언되어 있다), V8은 "C0"를 기반으로 하는 두 번째 히든 클래스 "C1"을 생성한다. "C1"은 프로퍼티 x를 찾을 수 있는 (객체 포인터를 기준으로 한) 메모리 주소를 저장한다. 이 경우, "x"는 [오프셋](https://en.wikipedia.org/wiki/Offset_%28computer_science%29) 0에 저장된다. 즉, point 객체를 연속적인 버퍼로 봤을 때, 첫번째 오프셋은 프로퍼티 x값이 된다. V8은 "클래스 전환(class transition)"으로 "C0"를 업데이트합니다. 프로퍼티 "x"가 point 객체에 추가되면, 히든 클래스가 "C0"에서 "C1"으로 전환되어야 한다. 아래의 point 객체에 대한 히든 클래스는 이제 "C1"이다.

![class-transition](https://cdn-images-1.medium.com/max/1600/1*QsVUE3snZD9abYXccg6Sgw.png)

> 객체에 새 프로퍼티가 추가될 때마다, 이전의 히든 클래스가 새 히든 클래스로의 전환 경로에 추가된다. 같은 순서로 생성된 객체들은 히든 클래스를 공유한다는 점에서 히든 클래스 전환은 중요하다. 히든 클래스를 공유하는 두 객체에 똑같은 프로퍼티가 추가되면, 두 객체의 새 히든 클래스는 같고, 수신하는 최적화 코드도 같다.

"this.y = y" 구문이 실행될 때, 이 과정이 반복됩니다(다시 한번 말하지만, Point 함수 내부에서 "this.x = x"가 실행된 후이다).

"C2"라 불리는 새 히든 클래스가 생성되고, 클래스 전환 구문이 "C1"에 추가됩니다. 이 구문에는 Point 객체(이미 프로퍼티 "x"를 갖고 있다)에 프로퍼티 "y"가 추가되면, 히든 클래스가 "C2"로 변경되어야 한다는 내용이 있다. 그 다음 Point 객체의 히든 클래스는 "C2"로 변경된다.

![class-transition-2](https://cdn-images-1.medium.com/max/1600/1*spJ8v7GWivxZZzTAzqVPtA.png)

히든 클래스 전환은 객체에 프로퍼티가 추가된 순서에 의존적이다. 아래 코드를 살펴보자:

``` javascript
function Point(x, y) {
    this.x = x;
    this.y = y;
}
var p1 = new Point(1, 2);
p1.a = 5;
p1.b = 6;

var p2 = new Point(3, 4);
p2.b = 7;
p2.a = 8;
```

이제, p1과 p2 모두에 대해 같은 히든 클래스와 전환이 사용된다고 생각할 수 있다. 그렇지만, 이는 사실이 아니다. "p1" 객체에서는 프로퍼티 "a"가 추가되고 프로퍼티 "b"가 추가되었다. "p2" 객체에는 프로퍼티 "b"가 추가되고 프로퍼티 "a"가 추가되었다. 그래서 "p1"과 "p2"는 다른 전환 경로를 갖게 되고, 이에 따라 다른 히든 클래스를 갖게 된다. <span style="color:#207de5">**이런 경우에는, 같은 순서로 동적 프로퍼티를 할당하는 것이 히든 클래스의 재사용을 위해 좋은 방법이다.**</span>

## Inline caching

V8은 동적 타입의 언어들을 최적화하는 데 사용되는 인라인 캐싱 기법을 차용한다. 인라인 캐싱은 같은 타입의 객체에서 같은 메서드를 반복적으로 호출하는 경향이 있다는 관찰에 의존한다. 인라인 캐싱에 관한 자세한 설명은 [여기](https://github.com/sq/JSIL/wiki/Optimizing-dynamic-JavaScript-with-inline-caches)에서 찾을 수 있다.

여기서는 인라인 캐싱에 대해 간단하게 다룰 것이다. (위에서처럼 깊이 있는 설명을 할 시간이 없다).

V8은 최근 호출된 메서드의 매개변수의 타입에 관한 캐시를 관리한다. 이 정보는 앞으로 호출된 매개변수의 타입을 가정하는 데 사용된다. 만약 V8이 매개변수의 타입에 관해 추론할 수 있다면, 객체의 프로퍼티에 접근하여 타입을 알아내는 과정을 건너뛸 수 있다. 대신에 객체의 히든 클래스에 대한 이전 조회(previous lookup)에 저장된 정보를 사용하면 된다.

히든 클래스와 인라인 캐싱은 어떤 관련이 있는 걸까? 어떤 객체에서 메서드가 호출되면, V8 엔진은 특정한 프로퍼티에 대한 오프셋을 알아내고자 해당 객체의 히든 클래스에 대해 조회합니다. 같은 히든 클래스애 대해 같은 메서드가 두 번 호출되면, V8은 히든 클래스 조회를 생략하고 객체 포인터 자체에 프로퍼티의 오프셋을 추가합니다. 나중에 똑같은 메서드를 호출하게 되면, V8은 히든 클래스가 변경되지 않았다고 _가정하고_, 이전 조회에서 저장된 오프셋 값을 이용해서 프로퍼티의 메모리 주소로 바로 접근합니다. 이 과정은 실행 속도를 엄청나게 향상합니다.

인라인 캐싱은 같은 타입을 가진 객체가 히든 클래스를 공유하는 것이 중요한 이유이기도 하다. 만약에 같은 타입을 가진 객체가 서로 다른 히든 클래스를 갖고 있다면(이전의 예제에서처럼), V8은 인라인 캐싱을 사용할 수 없다. 왜냐하면, 두 객체가 같은 타입임에도 불구하고, 히든 클래스가 두 객체의 프로퍼티를에 다른 오프셋을 할당할 것이기 때문이다.

![inline-caching-bad-case](https://cdn-images-1.medium.com/max/1600/1*iHfI6MQ-YKQvWvo51J-P0w.png)

> 결국 두 객체는 같다. 그러나 프로퍼티 "a", "b"가 다른 순서로 생성되었다.

## 기계어 코드로 컴파일

Hydrogen 그래프가 최적화되면, Crankshaft는 이를 Lithium이라 불리는 저차원의 표현으로 변경한다. 대부분의 Lithium 구현은 아키텍처별로 다르게 구현된다. 레지스터 할당이 이 시점에 이루어진다.

결국에, Lithium은 기계어로 컴파일됩니다. 그리고서 OSR(on-stack replacemenet)이라 불리는 과정이 발생합니다. 실행시간이 매우 긴 메서드를 컴파일하고 최적화하기 전에, 이 메서드가 수행될 수 있다. V8은 최적화된 버전으로 다시 실행시키기 위해, 메서드가 천천히 실행된 것을 잊지 않는다. 대신에, 실행 중간에 최적화된 버전으로 교체할 수 있도록, 모든 컨텍스트(스택, 레지스터)를 변환한다. 이 과정은 다른 최적화 엔진들에도 있으며, 매우 복잡한 과정이다. V8은 처음에 코드를 인라인으로 작성했다. V8이 이것을 할 수 있는 유일한 엔진은 아니다.

반대의 변환을 할 수 있는 최적화를 취소하는 보호장치가 있다. 엔진이 만들어낸 결과가 적절하지 않다고 판단되는 경우에 이전의 코드로 되돌린다.

## Garbage collection

V8은 가비지 콜렉션을 위해 전통적이고 일반적인 mark-and-sweep 방식을 사용하여 생성된 지 오래된 것들을 삭제한다. 이 마킹 과정은 자바스크립트의 실행을 멈추려고 한다. GC 비용을 조절하고, 더 안정적으로 실행하기 위해, V8은 점진적인 마킹 방법(incremental marking)을 사용한다: 힙 전체를 검사하지 않고, 힙의 일부를 검사한다. 이 안에서 동작하는 모든 가능한 객체를 마킹한다. 그리고 실행을 재개한다. 다음번의 GC 과정은 이전의 힙 검사가 멈춘 지점부터 시작한다. 이렇게 하면 실행 중에 아주 짧게 멈추게 된다. 이전에 언급했듯이, 스윕 과정은 독립적인 스레드에서 수행된다.

## Ignition과 TurboFan

2017년 초, V8 5.9버전의 릴리스와 함께, 새로운 실행 파이프라인이 소개되었다. 이 새로운 파이프라인은 **실제** 자바스크립트 어플리케이션 실행 시 매우 큰 성능 향상과 상당한 메모리 절약을 가져왔다.

새 실행 파이프라인은 V8의 새로운 최적화 컴파일러인 [TurboFan](https://github.com/v8/v8/wiki/TurboFan)과 V8의 인터프리터인 [Ignition 위에](https://github.com/v8/v8/wiki) 구축되었다.

이 주제에 관한 V8 팀의 블로그 포스트를 [여기](https://v8project.blogspot.kr/2017/05/launching-ignition-and-turbofan.html)에서 확인할 수 있다.

V8 5.9버전이 나온 이후로, V8 팀은 새로운 자바스크립트의 특징과 이의 최적화 기법을 따라가고자 노력하고 있다. 이에 따라 (2010년부터 사용되어 온)full-codegen과 Crankshaft은 더 이상 V8에서 사용되지 않게 되었다.

이는 V8이 앞으로 더 가볍고 유지 보수하기 좋은 아키텍처를 가지리라는 것을 의미한다.

![웹과 Node.js의 벤치마크 성능향상](https://cdn-images-1.medium.com/max/800/0*pohqKvj9psTPRlOv.png)

> 웹과 Node.js에서의 벤치마크 향상

이런 성능향상은 이제 막 시작되었다. 새 Ignition과 TurboFan 파이프라인은 최적화가 더 잘되도록 길을 닦고 있다. 자바스크립트의 성능을 향상하고, 몇 년 내 Chrome과 Node.js에서 V8의 점유율을 줄일 것이다.

마지막으로, 잘 최적화되는 자바스크립트 코드를 작성하는 팁과 트릭들을 소개한다. 위의 내용을 통해 알 수 있지만, 편의를 위해 요약본을 제공한다.

## 최적화가 잘되도록 자바스크립트 코드를 작성하는 방법

1. **자바스크립트 프로퍼티의 순서**: 항상 같은 순서로 객체의 프로퍼티를 초기화해라. 히든 클래스와 최적화된 코드가 공유될 것이다.
2. **동적인 프로퍼티**: 객체 초기화 이후에 프로퍼티를 추가하면, 히든 클래스가 변하고 이전의 히든 클래스에서 최적화된 메서드의 실행을 느리게한다. 모든 프로퍼티를 생성자에서 초기화해라.
3. **메서드**: 같은 메서드를 여러 번 실행하는 코드가 다른 메서드를 한 번만 실행하는 것보다 더 빠르다(인라인 캐싱 때문이다).
4. **배열**: 키 값이 증가하는 숫자가 아닌 Sparse Array의 사용을 최소화해라. Sparse Array는 엘리먼트를 내부에 저장하지 않고 **해시 테이블**로 관리한다. 여기에 저장된 엘리먼트에 접근하는 것은 비용이 많이 든다. 그리고, 큰 사이즈의 배열을 미리 할당하는 것을 피해라. 필요할 때, 배열의 크기를 증가시키는 편이 낫다. 마지막으로, 배열 안의 엘리먼트를 삭제하지마라. 이것은 Sparse Array를 만들게 된다.
5. **태깅된 값**: V8은 객체와 숫자를 32bit로 표현한다. SMI(SMall Integer)라 불리는 한 개의 비트로 나머지 31bit의 값이 객체인지 숫자인지 판단한다. 만약 숫자가 31bit보다 크면, V8은 숫자를 더블형으로 만들고, 이 숫자를 저장하기 위한 새 객체를 만든다. 가능하면 31bit의 부호있는 숫자를 사용하고, 비용이 많이드는 JS 객체로의 박싱 연산을 피하라.

SessionStack에서는 최적화된 자바스크립트 코드를 작성하기 위해 위 모범 사례를 준수하고자 한다. 웹 앱에 SessionStack을 추가하면, SessionStack은 모든 것을 기록하기 시작하기 때문이다: 모든 DOM 변환과 사용자 인터랙션, 자바스크립트 실행, 스택 추적, 실패한 네트워크 요청, 그리고 디버깅 메시지 등
SessionStack을 사용하면, 웹 앱의 문제를 비디오로 재생하고 사용자에게 발생한 모든 것을 볼 수 있다. 그리고 이 모든 것들은 웹 앱의 성능에 아무 영향도 끼치지 않는다.
[SessionStack을 무료로 시작](https://www.sessionstack.com/signup/)할 수 있는 무료 플랜이 있다.

![SessionStack 사용 화면](https://cdn-images-1.medium.com/max/800/1*kEQmoMuNBDfZKNSBh0tvRA.png)

## Resources

* [https://docs.google.com/document/u/1/d/1hOaE7vbwdLLXWj3C8hTnnkpE0qSa2P--dtDvwXXEeD0/pub](https://docs.google.com/document/u/1/d/1hOaE7vbwdLLXWj3C8hTnnkpE0qSa2P--dtDvwXXEeD0/pub)
* [https://github.com/thlorenz/v8-perf](https://github.com/thlorenz/v8-perf)
* [http://code.google.com/p/v8/wiki/UsingGit](http://code.google.com/p/v8/wiki/UsingGit)
* [http://mrale.ph/v8/resources.html](http://mrale.ph/v8/resources.html)
* [https://www.youtube.com/watch?v=UJPdhx5zTaw](https://www.youtube.com/watch?v=UJPdhx5zTaw)
* [https://www.youtube.com/watch?v=hWhMKalEicY](https://www.youtube.com/watch?v=hWhMKalEicY)