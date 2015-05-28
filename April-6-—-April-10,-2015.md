# Weekly Magazine
* [Javascript Weekly] [Issue 227 — April 10, 2015](http://javascriptweekly.com/issues/227)
* [HTML5 Weekly] [Issue 183 — April 8, 2015](http://html5weekly.com/issues/183)
* [Node Weekly] [Issue 81 - April 9, 2015](http://nodeweekly.com/issues/81)
<br><br>

# Weekly Pick!
### "요즘 핫!하다는 AngularJS2는 어떻게 렌더링 될까?"

    Angular 2 Rendering Architecture


> 원문<br>
[https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic?viewopt=127](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic?viewopt=127)

<br>
### 목표
AngularJS2의 런타임을 어플리케이션 레이어와 렌더 레이어로 나눈다. 어플리케이션 레이어는 어플리케이션 코드 내 API와 실행 코드들을 가지고, 렌더링 레이어는 UI업데이트를 수행하기 위한 일반적인 프로토콜을 제공한다.
런타임을 두 가지 레이어로 분리하면 여러가지 다른 환경 또는 플랫폼에서도 같은 추상화 인터페이스를 제공할 수 있는 장점이 있다.

AngularJS2에서는 아래의 환경들을 지원하도록 한다.

* 브라우저 내에서 동작하는 웹 어플리케이션 (AngularJS1에서 제공되었던 유일한 환경)
* 브라우저의 메인 프로세스와 Web Worker(백그라운드 프로세스)에서 동작하는 웹 어플리케이션
* 서버 사이드 환경에서 동작 (테스트의 목적으로만 제공)
* AngularJS2를 사용하는 Native App (현재 Telerik사의 NativeScript, 오픈소스 런타임 Fletch에서 동작)
* 브라우저가 아닌 환경에서의 UI테스트

또 어플리케이션 로직과 그래픽 부분을 명확히 분리하여, 개발자로 하여금 클라이언트의 디바이스 성능에 따른 최적화를 할 수 있는 기능을 제공한다. 예를 들어, 클라이언트가 배터리를 사용하는 경우 애니메이션 효과를 사용하지 않게 할 수 있다.

### 백그라운드

과거 몇십년간 웹 어플리케이션들은 싱글 스레드로 동작하는 브라우저 내부에서 제한된 서비스를 할 수 밖에 없었다. 모바일 디바이스의 출시로 애플리케이션 개발자들은 자신의 애플리케이션의 성능을 개선할 수 있는 기회와 새로운 시장으로 도전할 기회가 생겼다.

AngularJS2가 이런 변화에 부응할 수 있도록 되길 원한다. AngularJS2는 다음의 개선을 하려고 한다.

**Web Workers:**

Web Worker에서 웹 어플리케이션의 코드를 동작하게 하여 UI의 블록을 방지한다. 이 방법은 많은 양의 데이터 처리를 할 때 클라이언트의 CPU자원을 고르게 사용할 수 있도록 할 것이다.

**Mobile native UIs:**

AngularJS2로 개발된 모바일 Native UI앱들은 훌륭한 성능과 사용자 경험을 제공할 것이다. React Native, NativeScript, Dart Fletch 등의 프레임웍들이 이미 JS와 Dart로 가능성을 보이고 있다.

### 디자인

다음의 그림은 AngularJS2의 렌더링 아키텍쳐를 설명한다

![pasted-image](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0467/e72a943c-e9a2-11e4-9542-205b09b62b4a.png)

위 디자인의 주요 특징은 Application이 직접적으로 렌더링 코드에 접근할 수 없다는 점이다 (반대의 경우도 마찬가지). 서로간의 통신은 오직 Renderer를 통해서만 가능하다. 이로 인해 다음의 특징을 가진다.

* 어플리케이션 부분과 렌더링 코드는 분리된 별도의 파일로 만들어진다 (개발자가 만드는 코드도 마찬가지)
* 어플리케이션 코드가 분리되었으므로 이를 WebWorker 또는 서버 프로세스에서 돌릴 수 있다.

### 렌더링 지시자의 구현

* 커스텀 프로퍼티와 커스텀 이벤트를 지원한다
* DOM 엘리먼트 자체가 자신의 변경점을 업데이트 할 수 있도록 한다
* RenderView가 제거되면 DOM을 초기 상태로 되돌릴 수 있다 -> RenderView가 재사용 가능하게 된다

개발자 관점에서는 어플리케이션의 요소들이 크게 어플리케이션 레이어와 렌더 레이어 두 가지로 나뉜다. 하나의 요소는 둘 중 하나에만 존재한다. 아래의 그림이 실제 구조도이다.

![pasted-image-2](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0468/ed0969c8-e9a2-11e4-8345-49eb731323c6.png)


### 동작 원리

가능하면 각 추상 레이어들은 최소한의 구현만을 유지하여 브라우저의 메인 프로세스를 느리게 하지 않도록 하고, 필요한 경우 개발자가 원하는 기능을 쉽게 추가할 수 있도록 한다.

### API

API는 세 부분으로 나뉜다.

**core:** 애플리케이션 레이어 내에서 작동하는 클래스들과 루틴들이 있다. 이 클래스들은 HTML DOM과 같은 플렛폼 API와는 의존성이 없다.

**render_api:** 렌더 레이어와 통신하기 위한 프로토콜을 제공한다. 이 API도 마찬가지로 플렛폼 API와 의존성이 없다.

**render:** 웹 브라우저의 렌더 레이어를 구현한다. render_api와 연동이 가능한 각 플렛폼 별 렌더 레이어가 제공된다.

### DOM의 이벤트 캐칭법

DOM은 이벤트가 발생된 시점에만 접근이 가능하다. 개발자의 애플리케이션 로직이 DOM이벤트의 어떤 프로퍼티에 관심이 있는지 알아낼 수 있어야 한다. 이는 이벤트 표현식의 변형된 방법으로 제공한다.

예) 사용자가 텍스트박스의 값을 변경했을 때 값을 읽는 방법
```html
<input (change)="updateState($target.value)">
```

컴파일러는 사전에 미리 위와 같은 표현식을 파싱해 가지고 있다. 이때문에 개발자의 애플리케이션 로직이 어떤 프로퍼티에 관심이 있는지 알 수 있고 보내줄 수 있다.

_preventDefault는 어떻게?
* preventDefault는 항상 동작한다
* WebWorker가 preventDefault를 실행할 필요가 있는지 여부를 결정할 수도 있다
* preventDefault를 하지 않아야 하는 경우 수동으로 이벤트를 재실행한다.


### 사용자 인터렉션 애니메이션

UI가 동작을 수행하기 위한 렌더링 인터페이스가 하나만 제공되므로 딜레이가 발생할 수 있다.

애플리케이션 부분은 애니메이션이 끝나기를 기다리지 않는다. 하지만 렌더 레이어는 각 뷰를 풀 형태로 제어하기 때문에 문제는 없다.



## 결정이 필요한 사항: 렌더링

예제: VDOM 구현을 위한 렌더링 코드
```
Template:
<div [vdom]="vtable | vdomDiff">
<myvideo [video]=”src” (play)=”paybackStarted($event)”>

@Component
class MyTableComponent {
  constructor() {
    this.vtable = {
      el: 'table',
      children: [{
        el: 'tr',
        children: [{
          el: 'td',
          text: 'hello world!'
        }]
      }]
    };
  }
}

class VDomRenderDirective {
  constructor(element:HTMLElement) { … }
  setVDomProperty(vdomDiff) { … }
}
```

<br><br>
# JavaScript Weekly

    JavaScript Weekly                                     Issue 227 — April 10, 2015

> 원문<br>
http://javascriptweekly.com/issues/227


[The Original jQuery Source Code, Annotated by John Resig](http://javascriptweekly.us1.list-manage1.com/track/click?u=0618f6a79d6bb9675f313ceb2&id=d61136b361&e=4ff1cf29cb)
jQuery의 원본 소스에 프로젝트 리딩을 했던 John Resig 본인이 직접 주석을 달아 공개했음.

[The Mind-Boggling Universe of JS Module Strategies](http://javascriptweekly.us1.list-manage.com/track/click?u=0618f6a79d6bb9675f313ceb2&id=570ac09c94&e=4ff1cf29cb)
JavaScript에서 모듈화 전략에 대한 내용을 다룸. 특히 CommonJS, AMD방식과 차후에 사용될 ES6에서의 방법도 같이 다룸.


[Bridge.NET: Write C#, Run JavaScript](http://javascriptweekly.us1.list-manage1.com/track/click?u=0618f6a79d6bb9675f313ceb2&id=7222b030d2&e=4ff1cf29cb)
C#으로 작성된 코드를 JavaScript로 변환해주는 프레임웍의 공식 사이트.

[Deploying ECMAScript 6](http://javascriptweekly.us1.list-manage.com/track/click?u=0618f6a79d6bb9675f313ceb2&id=0036cf578a&e=4ff1cf29cb)
ECMA6로 개발된 소스를 배포하는 과정을 보여준다 (트랜스파일러, REPLs, 모듈 시스템에 관련된 내용이 언급됨)

[xto6: Transpiles Your ES5 Code into Readable ES6](http://javascriptweekly.us1.list-manage.com/track/click?u=0618f6a79d6bb9675f313ceb2&id=76d5ba897a&e=4ff1cf29cb)
지난번 소개했던 Babel의 정확히 반대의 동작을 하는 트랜스파일러 xto6에 대한 소개