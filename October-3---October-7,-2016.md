## Weekly Magazine
* [Javascript Weekly] [Issue 304 — October 6, 2016](http://javascriptweekly.com/issues/304)
* [FrontEnd Focus] [Issue 260 — October 6, 2016](http://html5weekly.com/issues/260)
* [Node Weekly] [Issue 158 — October 6, 2016](http://nodeweekly.com/issues/158)

## Weekly Pick!

FE-Weekly-Pick에서는 최근에 팀내에서 진행했던 스터디 내용을 정리하는 의미에서, 4회에 걸쳐 자바스크립트 (프론트엔드) 프레임워크를 소개하는 시리즈를 연재할 예정입니다. 아래와 같은 목차로 진행되니 많은 관심 부탁드립니다.

1. Cycle.js
2. **Angular 2**
3. Vue.js
4. React

# Angular2

## 소개

Angular는 확장된 HTML 문법을 기반으로 하는 웹 애플리케이션 프레임워크로 개발되었다. 데이터 바인딩, 템플릿 문법 등과 같은 편리한 기능을 제공하여 웹 애플리케이션의 유지 보수, 개발 속도를 크게 향상했으며, 수많은 개발자에게 큰 인기를 얻고 있다. 또 그들의 커뮤니티 또한 많이 발달해 있어, 발전이 기대되는 프레임워크(혹은 플랫폼)로 손꼽힌다.

### Framework to Platform
이제 더는 "AngularJS"가 아니다. "Angular"다.

![angular2-is-not-angularjs](https://cloud.githubusercontent.com/assets/12269563/19260279/7f1afc6a-8fc3-11e6-8c41-c33d95f4df0f.png)<br>
(https://AngularJS.org)

"AngularJS 1"은 웹앱 개발 생산성에 중점을 두었지만, "Angular 2"부터는 생산성은 물론, 여러 플랫폼에 맞춤형 개발을 할 수 있도록 개발의 범위를 확장하는 것에도 중점을 두고 있다.
![develop-across-all-platforms](https://cloud.githubusercontent.com/assets/12269563/19260285/7f3c6c9c-8fc3-11e6-884e-185c0715234b.png)<br>
(https://angular.io)

실제로 [ng-conf](https://www.ng-conf.org/)의 비디오 자료들을 통해 Angular2의 웹 개발, 테스트, 모바일-프로그레시브 웹 앱, 서버 렌더링, 네이티브 앱, 머티리얼 디자인, 써드파티 프로그램 등 플랫폼으로써 Angular2를 간접적으로나마 경험해 볼 수 있다.

### TypeScript
![javascript-in-typescript](https://cloud.githubusercontent.com/assets/12269563/19260286/7f528cfc-8fc3-11e6-8116-1251a1b1df5e.png)
<br>
([TypeScript: Angular 2's Secret Weapon](https://docs.google.com/presentation/d/1ctVafwlb8tZFYe0q_RZoLse9hU8mZzW9HhZoUBuHhAE/edit?usp=sharing))

Angular2는 기존의 JavaScript가 아닌 TypeScript를 주 언어로 권장하고 있다. 처음 접해보는 TypeScript에 대해 부담감을 느낄 수 있지만, JavaScript를 잘 이해하고 있다면 TypeScript에 대한 학습은 어렵지 않을 것이다.

TypeScript는 JavaScript의 확장 언어로 모든 JavaScript문법을 포용한다. 때문에 `js`에서 `ts`로 확장자만 변경해도 문제없이 동작한다. TypeScript의 확장된 언어적 기능으로 사용자는 편리한 코드 툴링 기능을 사용 할 수 있고, 개발 생산성도 크게 향상될 것이다. TypeScript [공식 홈페이지](https://www.typescriptlang.org/)에서 더 자세한 기능과 설명을 확인할 수 있다.

<br>
## 개발 환경

개발 프레임워크를 도입할 때 개발 환경을 갖추는 것부터 하나의 큰 장벽처럼 느껴진다. 빌드 툴, 빌드 설정, 정적분석기(Linter), 트랜스파일러(Transpiler), 테스트 환경, 배포, 디버깅 등 갖춰야 할 환경이 너무 많다. 실제로 Angular2(이하 Angular)프로젝트를 시작할 때 가장 큰 허들이 무엇인가에 대한 설문조사에 '개발 환경 세팅'이 26%로 1위를 차지했다.

![largest-barrier](https://cloud.githubusercontent.com/assets/12269563/19260287/7f56937e-8fc3-11e6-9c8d-cb4279a555d1.png)
<br>
(https://twitter.com/Brocco/status/713374344823640064)

손수 개발환경을 준비하고 단순한 "app works!"문구라도 브라우저에 나타내 보려면 다음과 같은 과정을 진행해야 한다.

1. NPM 패키지 설정과 디펜던시 - package.json 작성
2. 타입스크립트
    1. tsconfig.json 작성
    2. typgins.json 작성
    3. tslint.json 작성
3. 모듈러/번들러 설정 (SystemJS 또는 Wepback, ...)
4. 패키지 설치
5. 폴더 구조 생성, 루트 모듈, 루트 컴포넌트, main(entry) 스크립트 작성
6. index.html 작성
7. npm start
8. \+ 테스트 환경 설정 (Karma, Jasmine, Protractor, ...)

그런데 위와 같은 반복되는 설정과 패키지 설치를 3~4번의 command만으로 쉽게 처리할 수 있다면 편하지 않을까?
바로 [Angular CLI](https://cli.angular.io/)가 그 역할을 해주는 도구다.

![angular-cli](https://cloud.githubusercontent.com/assets/12269563/19260278/7ef91a14-8fc3-11e6-869b-908248e758a1.png)<br>
(https://cli.angular.io/)

Angular-CLI는 [Yeoman](http://yeoman.io/)과 유사한 프로그램으로, 초기 개발 환경 스캐폴딩 기능을 제공하며, 이 외에도 컴포넌트 추가/제거, 테스트, 빌드, 추가 라이브러리 등록 등 거의 모든 기반을 함께 제공한다. 이런 기능으로 우리는 쉽고 빠르게 애플리케이션을 개발할 수 있다. 1~2분이면 기본적인 개발 환경을 모두 구성하고 실제로 "app works!"를 브라우저에 나타내는 마법을 부릴 수 있다.

<br>
## 브라우저 지원범위

IE9 이상의 넓은 브라우저 지원 범위를 가지고 있다.

| Chrome | Firefox | Edge | IE | Safari | iOS | Android | IE mobile |
| ------ | ------- | ---- | --- | ------ | --- | ------- | --------- |
| latest | latest | 14 | 11 | 10 | 10 | Marshmallow (6.0) | 11 |
|  |  | 13 | 10 | 9 | 9 | Lollipop (5.0, 5.1) |  |
|  |  |  | 9 | 8 | 8 | KitKat (4.4)|  |
|  |  |  |  | 7 | 7 | Jellybean (4.1, 4.2, 4.3) |  |

(https://angular.io/docs/ts/latest/guide/browser-support.html)

<br>
## 아키텍처

Angular 어플리케이션은 기본적으로 템플릿과 프로퍼티(데이터)/이벤트 바인딩으로 동작한다. 이런 템플릿과 바인딩, 어플리케이션 로직을 합쳐 작은 단위의 뷰로써 컴포넌트([Component](https://angular.io/docs/ts/latest/guide/architecture.html#!#components))라 부른다.

또 Angular는 [NgModules](https://angular.io/docs/ts/latest/guide/architecture.html#!#modules)라 부르는 모듈 시스템을 가지고 있다. 모든 Angular 어플리케이션은 최소 1개 이상의 모듈을 가지고 있으며, 관례상 루트 모듈은 'AppModule'이라 부른며, 이 루트 모듈로 Bootstrapping을 수행하여 어플리케이션을 런칭한다. 이런 모듈 시스템으로 어플리케이션을 기능, 도메인 등에 따라 조직화 하고 각각에 필요한 Angular의 컴포넌트, 서비스, 지시자(Directives) 등을 통합하여 관리한다. 때문에 중복 코드를 피하거나 모듈의 [Lazy loading](https://angular.io/docs/ts/latest/guide/ngmodule.html#!#lazy-load)등의 이점을 살릴 수 있있다.

모듈 시스템과 같이 이 글에서 자세히 설명하지 못한 내용들은 [Guide문서](https://angular.io/docs/ts/latest/guide/)를 통해 폭넓게 파악할 수 있으니 Angular 개발을 시작한다면 꼭 읽어보길 추천한다.

### 컴포넌트(Component)

![architecture-overview](https://cloud.githubusercontent.com/assets/12269563/19260280/7f2e399c-8fc3-11e6-801e-bfa3f6c57a9e.png)
<br>
(https://angular.io/docs/ts/latest/guide/architecture.html)

Angular에서 가장 중요한 부분이 바로 컴포넌트 이다. 컴포넌트는 화면을 구성하기 위한 하나의 단위다. 기본적으로 Template + Metadata + (Component)Class 조합으로 구성하고 어플리케이션 로직을 정의한다. Template은 기존에 우리가 알고 있는 HTML이다. 여기에 Angular만의 [Template Syntax](https://angular.io/docs/ts/latest/guide/template-syntax.html)를 추가하여 데이터나 이벤트를 바인딩한다. 그리고 Metadata 통해 단순한 Class를 Template 함께 연결시키며 Angular에게 컴포넌트로 등록한다. Angular는 이 데이터를 가지고 컴파일도 하고 실제 객체도 만들면서 렌더링을 한다. 그리고 이런 컴포넌트들은 각각 자신의 [Lifecycle](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html)을 가지고 있어서 Hook을 통해 더 정교하고 세밀한 동작을 정의할 수 있다.

```js
// app.component.ts

import { Component } from '@angular/core';

@Component({ // Metadata
  selector: 'app-root',
  templateUrl: './app.component.html', // Template
  styleUrls: ['./app.component.css']
})

export class AppComponent { // Class
    title = 'app works!';
}
```

앞서 잠깐 언급하였듯 컴포넌트는 전체 화면의 작은 단위인데, 이 단위는 개발자가 쪼개고 싶은 만큼 쪼갤 수 있다. 그리고 이렇게 쪼개진 컴포넌트들로 트리를 구성하여 전체적으로 하나의 모듈 또는 페이지를 만들어 내는 것이다.

![component-tree](https://cloud.githubusercontent.com/assets/12269563/19260282/7f35afb0-8fc3-11e6-8559-1dc41caaee43.png)
<br>
(https://angular.io/docs/ts/latest/guide/architecture.html)

트리로 구성된 컴포넌트들은 `@Input`과 `@Output`을 통해 서로 통신할 수 있다. [Angular-University](https://angular-university.io/)에서 제공하는 [코드 샘플](https://github.com/angular-university/courses/tree/master/01-getting-started-with-angular2/src/components-inputs-and-outputs)에 `@Input`과 `@Output`으로 컴포넌트가 통신하는 방식이 잘 나타나 있다.

### 데이터 바인딩(Data Binding)
Angular의 데이터 바인딩은 컴포넌트와 DOM간의 데이터 통신방식을 의미하지만 코드상으로는 컴포넌트의 Class와 Template 간의 데이터 통신으로 생각해도 된다.

![databinding](https://cloud.githubusercontent.com/assets/12269563/19260283/7f3602e4-8fc3-11e6-9449-ce10d18789ef.png)<br>
(https://angular.io/docs/ts/latest/guide/architecture.html)

다음 3가지 바인딩 방식을 나타내는 예시를 보자.

```html
<li>{{hero.name}}</li>
<hero-detail [hero]="selectedHero"></hero-detail>
<li (click)="selectHero(hero)"></li>
```

* `{{}}` 문법은 [Interpolation](https://angular.io/docs/ts/latest/guide/displaying-data.html#interpolation)으로 단순히 Class가 가지고 있는 property를 display하는데 사용한다.
* `[]`는 [Property Binding](https://angular.io/docs/ts/latest/guide/template-syntax.html#property-binding)으로 해당 컴포넌트나 DOM의 프로퍼티에 값을 지정한다.
* `()`은 [Event Binding](https://angular.io/docs/ts/latest/guide/user-input.html#click)으로 해당 컴포넌트나 DOM에서 이벤트가 발생했을때 수행되는 핸들러를 지정한다.

그리고 여기에는 자주 놓치기 쉬운 부분이 있는데, 바로 바인딩 문법이 문자열로 작성되었어도 Angular는 이를 코드로 인식하여 Evaluation 한다는 것이다.

```js
[hero]="selectedhero"

(js) heroDetail.hero = "selectedHero"; (x, 문자열 그대로 동작하지 않는다.)
(js) heroDetail.hero = this.selectedHero; (o, 문자열을 Evaluation하여 동작한다.)
```

다음은 마지막 [__Two-way data binding__](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#two-way-binding-with-ngmodel)방식 이다.

```html
<input [(ngModel)]="hero.name">
```

Two-way data binding은 프로퍼티와 이벤트를 동시에 바인딩 하는 방식으로 `ngModel` directive와 `[()]`문법을 사용한다. 이 경우 `hero.name`이 바뀔때 `input.value`가 바뀌고 `input.value`가 바뀔 때 `hero.name`도 바뀐다. 때문에 각각 따로 이벤트와 프로퍼티를 바인딩할 필요 없이 하나의 Syntax로 간편하게 처리할 수 있다.

위 4가지 바인딩 방식과 동작은 Angular의 [Tutorial Live (Master/Detail)Example](https://angular.io/resources/live-examples/toh-2/ts/plnkr.html)에서 직접 확인할 수 있다.

이 외에도 더욱 자세한 설명이나, 바인딩시 HTML attribute와 DOM Property의 차이, Interpolation과 Property binding의 선택 등과 같은 내용은 Angular의 [Template Binding Syntax 페이지](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#binding-syntax-an-overview)에서 확인할 수 있다.

### 지시자(Directives)

Angular는 Angular가 DOM을 다루는 모든 방식을 지시자로 표현한다. 즉 컴포넌트도 지시자의 한 종류 이다. 다만 컴포넌트 자체적으로도 매우 중요한 개념이기에 지시자와 분리하여 생각한다. 넓은 의미의 지시자가 컴포넌트를 포함하며 실질적으로 우리가 말하는 좁은 의미의 지시자는 컴포넌트를 제외한 속성 지시자(Attribute Directives)와 구조적 지시자(Structural Directives)를 의미한다.

#### 속성 지시자(Attribute Directives)

속성 지시자는 DOM의 외형이나 동작을 변경한다. 이상적인 속성 지시자는 컴포넌트와 관계가 없으며 또한 상세 구현에 묶이지 않은 형태로 동작하며 대표적으로 Angular의 `ngStyle`, `ngClass` 지시자 등이 속성 지시자에 속한다. 그리고 기본적으로 Property Binding과 동일한 방식으로 동작한다. 사실 바인딩 자체가 지시자에 속한다고 생각해도 된다.

```html
<p [style.background]="'lime'">I am green with envy!</p>
```

```html
<!-- 참고: style과 ngStyle을 같이 사용한 경우는 함께 적용된다. -->
<p [style.color]="'white'" [ngStyle]="{background: myColor}">Background Color: {{myColor}}</p>
```

#### 구조적 지시자(Structural Directives)

구조적 지시자는 컴포넌트나 DOM을 추가/삭제하여 어떻게 화면에 나타내는지를 표현한다. 즉 실제 DOM트리 자체에 직접적으로 연관이 있다고 볼 수 있다. 대표적으로 Angular의 `*ngFor`, `*ngIf` 지시자 등이 구조적 지시자에 속한다.

```html
<li *ngFor="let hero of heroes"></li>
<hero-detail *ngIf="selectedHero"></hero-detail>
```

`*ngFor`의 경우 컴포넌트의 `heros` 리스트에 있는 `hero` 개수 만큼 `<li>` DOM을 복제한다.
`*ngIf`는 선택된 `hero`가 있는 경우에만 `HeroDetailComponent`를 렌더링한다.

### 서비스(Service)

![service-dependency-injection](https://cloud.githubusercontent.com/assets/12269563/19260288/7f59bf22-8fc3-11e6-91f5-8bf21abc07eb.png)<br>
(https://angular.io/docs/ts/latest/guide/architecture.html)

서비스는 어떤 값, 함수, 애플리케이션에 필요한 기능 등 넓은 범위에 사용한다. 사실 거의 모든것들이 서비스가 될 수 있다. 로거 클래스라던가, HTTP 모듈을 통해 API를 호출하는 클래스, 어떤 복잡한 계산 로직을 가지고 있는 클래스 등 매우 다양하여 특별히 정의할만한 어떤 특징은 없다.

때문에 서비스는 Angular가 특별하게 정의하고 제공하는 그런 기본 요소가 아니다. 하지만 그렇다고 해서 우리가 Service 없이 Angular가 제공하는 기능만으로 어플리케이션의 모든 로직을 작성하고 구현하기는 어렵다. 서버로부터 데이터를 받아오거나 검증하거나 콘솔에 출력하는 일은 컴포넌트의 책임이 아니기 때문이다. 컴포넌트는 사용자와의 상호작용, View와 어플리케이션 로직의 전달자 역할만 하기에, 좋은 컴포넌트는 데이터 바인딩을 위한 속성/메서드로만 표현한다. 그래서 컴포넌트와 관련 없는 작업들을 Service라는 이름으로 처리하며, Service 없이는 좋은 컴포넌트를 구현할 수 없는 것이다.

그리고 이런 서비스는 Angular의 [DI(Dependency Injection)](https://angular.io/docs/ts/latest/guide/dependency-injection.html)을 통해 컴포넌트와 상호작용 한다.

<br>
## 테스트

Angular의 로직들을 테스트하기 위해서는 여러가지 방식이 있는데, Angular를 기준으로 테스트하는 방식을 따져보면 모듈, 컴포넌트, 서비스, 파이프, 지시자, 비동기, 이벤트, 라우터, end-to-end 테스트 등 각각이 필요로 하는 테스트 방식이 매우 많다. 다행히 각 테스트들의 원리나 기법들을 [Angular의 테스트 가이드](https://angular.io/docs/ts/latest/guide/testing.html)에서 잘 설명하고 있기에, 테스트를 작성할때 꼭 참고하도록 하자.

### 테스트 환경

JS의 테스트는 여러 프레임워크와 라이브러리의 조합으로 수행할 수 있지만, Angular는 보통 [Karma](https://karma-runner.github.io/1.0/index.html)-[Jasmine](http://jasmine.github.io/) 조합으로 테스트를 수행한다. 본래 Karma는 Angular테스트를 쉽게하기 위해 만들어졌으며, 확장성과 사용성이 좋아 대부분의 다른 JS 테스트에도 널리 쓰인다.

그런데 아무리 테스트 도구들을 사용하기 쉽게 만들었어도 실제로 그 환경을 맞추기 위해서는 많은 노력과 노하우가 필요하다. 다행히 [Angular 문서](https://angular.io/docs/ts/latest/guide/testing.html)에 테스트 환경을 구축하는 방법부터 잘 설명이 되어있지만 여전히 복잡하고 많다. 그래서 이런 테스트 환경을 직접 구성하면서 쩔쩔매기보단 Angular-CLI를 통해 테스트 환경을 구축하길 추천한다.

### 컴포넌트 테스트

Angular에서 굳이 꼭 가장 중요한 테스트를 꼽자면 아마 컴포넌트 테스트일 것이다. 컴포넌트 자체가 Angular에서 매우 중요한 개념인 만큼 컴포넌트 테스트도 매우 중요하다. 컴포넌트를 테스트할 수 있는 3가지 방식인 고립(Isolated) 테스트, Shallow 테스트, 통합(Integration) 테스트를 알아보자.

#### 고립 테스트

고립 테스트는 복잡한 로직이거나 렌더링과 관계없이 로직을 테스트할 때 수행한다.

Form이 있는 컴포넌트를 테스트하는 경우를 생각해보자. 컴포넌트를 굳이 렌더링 하지 않아도 Form의 `onSubmit`등의 핸들러를 직접 호출하여, 값에 대한 유효성이나, 발행하는 Action을 검증할 수 있다. 즉 '사용자에 의해 입력이 되었고', '어떤 이벤트가 발생하여 상태값이 변경 되었다' 같은 가정 하에 해당 메소드나 동작을 테스트 하는 것에만 집중 하며, 일반적인 함수나 메서드에 대한 단위 테스트와 유사하다.

#### Shallow 테스트

때때로 메서드나 함수가 DOM에 의존성이 있어서 실제 렌더링 없이 테스트를 수행하기에 어려운 경우가 있다. 그렇다고해서 전체 어플리케이션을 렌더링 하기에는 테스트에 대한 비용이 너무 커지기 때문에 보통은 해당 컴포넌트만 렌더링하는 Shallow 테스트를 수행한다. Shallow 테스트는 각 케이스에 해당되는 컴포넌트의 템플릿만을 렌더링하며, 자식 컴포넌트들의 템플릿은 렌더링 하지 않는다. 때문에 여전히 테스트를 하나의 컴포넌트로 고립시킬 수 있다.

`NO_ERRORS_SCHEMA` 라는 스키마를 컴파일러에게 전달하면, 컴파일러는 인식되지 않은 엘리먼트와 속성들을 무시한다. 때문에 더이상 불필요한 컴포넌트나 지시자를 선언할 필요가 없어진다.

```js
import { NO_ERRORS_SCHEMA }          from '@angular/core';
import { AppComponent }              from './app.component';
import { RouterLinkStubDirective } from '../testing';

//...

  beforeEach( async(() => {
    TestBed.configureTestingModule({
      declarations: [ AppComponent, RouterLinkStubDirective ],
      schemas:      [ NO_ERRORS_SCHEMA ]
    })

    .compileComponents()
    .then(() => {
      fixture = TestBed.createComponent(AppComponent);
      comp    = fixture.componentInstance;
    });
  }));

  it('....', () => {....});
```

단 Shallow 테스트를 할 때는 컴파일러가 에러를 알려주지 않기때문에, 개발자가 애초에 잘못 작성한 오타나 잘못 사용하고 있는 컴포넌트, 지시자에 대한 문제 역시 알려주지 않는다는 점을 주의해야 한다.

#### 통합 테스트

마지막으로 통합 테스트는 모듈을 기준으로 테스트한다. Shallow 테스트는 테스트에 필요로 하는 객체들을 제외한 나머지 의존성을 전부 흉내내지만, 통합 테스트는 실제 의존성을 그대로 사용한다. 때문에 아무리 Shallow 테스트를 열심히 그리고 꼼꼼하게 작성하였을지라도 결국 실제로 필요로 하는 모든 컴포넌트, 서비스 등의 구현체가 유기적으로 동작하는 경우와는 다를 것이다. Shallow 테스트는 대상 컴포넌트가 설계한대로 동작하는지 확인하는데 중점을 둔다면, 통합 테스트는 데이터의 정확성을 검증한다.

보통은 `TestBed.configureTestingModule`에서 테스트하고자 하는 모듈을 `imports`를 통해 구성하고 테스트를 수행한다.

### End-To-End 테스트

Angular의 e2e 테스트는 보통 [Protractor](http://www.protractortest.org/)를 이용한다. Protractor는 Angular를 위한 end-to-end(이하 e2e) 테스트 프레임워크이자 NodeJS 프로그램이다. [Selenium](http://docs.seleniumhq.org/)의  [WebDriverIO(WebDriverJS)](http://webdriver.io/)를 이용하여 e2e 테스트를 지원한다.

![protractor](https://cloud.githubusercontent.com/assets/12269563/19260289/7f5d8c60-8fc3-11e6-98b0-e2c614319c5a.png)<br>
(http://www.protractortest.org/#/infrastructure)

어플리케이션을 브라우저, 모바일에 구동시켜며 실제 사용자와 동일한 입력과 액션을 시뮬레이션하여 전체 어플리케이션을 행위 중심으로 테스트할 수 있다. 또한 Jasmine과 Mocha를 지원하기 때문에 일관된 스타일의 테스트 코드를 작성할 수 있다.

<br>
## 성능

[ng-conf 2016의 Keynote](https://www.youtube.com/watch?v=gdlpE9vPQFs&list=PLOETEcp3DkCq788xapkP_OU-78jhTf68j&index=6)에 따르면 Angular2는 전작에 비해 최초 혹은 러닝타임 렌더링 성능이 약 5배 더 빨라졌다고 한다. 컴파일러부터 LazyLoading, 서버사이드 렌더링, 웹 워커, 웹 컴포넌트 등 수 많은 기술의 적극적인 도입과 최적화의 결과라고 볼 수 있다.

그 중에서도 전작의 Dirty checking이 아닌 다른 방식의 Change detection이 성능 향상의 가장 큰 영향을 준게 아닐까 싶다.

### Change detection

Change detection은 어플리케이션의 뷰(화면)에 있는 DOM 혹은 내부 데이터 모델의 변화가 생길 때 감지하는 것을 말한다.

![change-detection](https://cloud.githubusercontent.com/assets/12269563/19260281/7f340b6a-8fc3-11e6-98c6-ae5416c25e29.png)<br>
(http://blog.thoughtram.io/angular/2016/02/22/angular-2-change-detection-explained.html)

예를들면, 삭제버튼을 눌러서 항목을 삭제하거나, 추가버튼으로 항목을 늘리는 경우 DOM의 변경이 일어나게된다. 반대로 내부 코드에 의해 제한시간이 지나 게시물이 삭제된 경우, 프레임워크의 데이터 모델 변경이 발생한다. 이런 경우는 둘다 뷰의 변경이 발생하며 이를 rerendering 이라고 부른다. 그렇다면 rerendering에서 다시 그려야 할 대상이 무엇인지 어떻게 알 수 있을까? DOM 트리에 접근하는 비용은 항상 크기때문에, 어디가 업데이트 되어야 하는지 알아야 하고, 가능한한 DOM 트리 접근 횟수를 줄여야 한다.

여러 프레임워크마다 각각 다른 방법으로 이 문제를 해결했지만 Angular는 몇가지 이벤트에 집중한다.

#### 뷰의 업데이트 시기

Angular는 뷰의 업데이트가 필요한지 어떻게 알수 있을까?

``` js
@Component({
  template: `
    <h1> </h1>
    <button (click)="changeName()">Change name</button>
  `
})
class MyApp {

  firstname:string = 'Pascal';
  lastname:string = 'Precht';

  changeName() {
    this.firstname = 'Brad';
    this.lastname = 'Green';
  }
}
```

버튼이 클릭되면 컴포넌트의 상태값을 변경하는 핸들러가 실행되고, 컴포넌트의 상태값이 바뀌는 순간이 뷰를 업데이트 해야 하는 순간이다.

다른 경우도 있다.

``` js
@Component()
class ContactsApp implements OnInit{

  contacts:Contact[] = [];

  constructor(private http: Http) {}

  ngOnInit() {
    this.http.get('/contacts')
      .map(res => res.json())
      .subscribe(contacts => this.contacts = contacts);
  }
}
```

컴포넌트가 초기화 될때, HTTP 요청을 보내게 되는데, 요청에 대한 응답이 올때마다 리스트는 업데이트 된다. 이 시점에 애플리케이션의 상태가 바뀌어 뷰를 업데이트 해야한다.

결론적으로 애플리케이션 상태 변경은 다음과 같이 비동기적인 동작에 의해 발생한다.

* DOM 이벤트
* XHR
* Timer

때문에 역으로 보면 어떤 비동기처리가 수행되었다면, 애플리케이션의 상태는 변경될 가능성이 높다라는 것이다. 이 비동기의 시점이 바로 Angular에게 뷰를 업데이트 해야 한다고 알려야 할 시점이다. 하지만 위의 코드에서 우리는 뷰를 업데이트 시키는 코드를 실행한 적이 없다. 그렇다면 Angular에게 뷰를 업데이트 하라고 알려주는 일은 누가 할까? 정답은 '[Zone](https://github.com/angular/zone.js)이 알려준다' 이다.

Zone은 Angular와 무관하게 JS 자체의 비동기적 API들을 [몽키패치](https://en.wikipedia.org/wiki/Monkey_patch)하여 Hooking하는 라이브러리이며, Angular는 이 Zone을 외부 의존성으로 적극 활용하고있는 형태이다. Angular는 `NgZone`이라고 불리는 고유의 zone을 가지고 있으며, Angular의 코드 어딘가에는 `ApplicationRef`라고 불리는 것이 있는데, 이는 `NgZones`와 `onTurnDone` 이벤트의 변경을 감지하고 있다. 두 이벤트중 하나가 발생되면 `tick()`을 실행하는데 이 함수가 바로 Change detection 에서는 빼놓을 수 없는 요소이다.

그럼 실제 모든 Angular 컴포넌트들의 유기적으로 변화를 감지해아 하는데 이것은 어떻게 처리할까? 단순하다. Angular의 각 컴포넌트에는 고유의 Change detector가 있다. 이 부분이 변경 발생시 각 컴포넌트에 독립적으로 변화를 감지할 수 있게 한다. 그리고 컴포넌트 트리 어딘가에서 변화가 발생하면 - 즉 비동기 동작이 수행되면 Zone은 자신에게 주어진 핸들러를 처리하고 Angular에 알리는 것이다. 이게 바로 Angular가 전체 트리에서 각 컴포넌트들의 변화를 유기적으로 감지하는 방식이다. 데이터는 항상 Top-Down 형태로 흐르며, 컴포넌트 사이에서도 컴포넌트에서 최하위 컴포넌트로 전달된다. 이런 단방향 데이터 흐름이 순환 구조보다 더 예측하기 쉽다.

![change-detection-2](https://cloud.githubusercontent.com/assets/12269563/19260284/7f3a8ca6-8fc3-11e6-937a-958f5d05adab.gif)<br>
(http://pascalprecht.github.io/slides/angular-2-change-detection-explained/#/59)

### 최적화?
Angular의 컴포넌트 트리 자체가 단순한 구조이면서, 코드 자체도 VM 친화적인 코드를 만들어내기 때문에, 모든 컴포넌트의 매 이벤트마다 확인한다 해도 빠르게 처리 할 수 있다. 예를 들면 이벤트가 발생한 경우 몇 ms사이에 수십만개의 컴포넌트를 확인할 수도 있다.

위에서 각 컴포넌트마다 Change detector가 있다고 했지만 그렇다고 해서 어떤 정형화된 Change detector를 각 컴포넌트에서 개별적으로 다룬다는 것은 아니다.
Angular는 각 컴포넌트의 구조에 맞게 런타임에 change detector의 클래스를 정의하고 생성 생성하기 때문에 컴포넌트에 알맞는 detector를 생성하면서도 VM친화적인 최적화된 코드를 생산한다.

그래서 우리는 성능에 대해 깊게 생각하지 않아도 된다. Angular가 알아서 해준다.

### Immutable object & Observable
어떤 비동기 이벤트던 일단 발생한다면 애플리케이션의 상태가 변할수 있다.
그래서 그때마다 Component의 변경 여부를 전부 다 확인해야 한다는 사실은 우리를 여전히 불편하게 만든다.

만약 상태가 변경된 부분만 Change detection을 수행한다면 어떨까?
결론부터 말하자면 그렇게 할수있고, 이미 그렇게 하고있다.
Immutable과 Observable을 통해 변경되었는지 아닌지를 알 수 있고, 이런 구조나 타입을 사용해서 Angular를 더 빠르게 만들 수 있다.

#### Immutable object
Immutable object는 내부 속성값이 변경되는 것이 아닌, 온전히 새로운 객체를 만들어 내용을 다시 채우는 방법으로 값을 변경한다.
그래서 수정을 가해도 이전의 메모리 주소와는 전혀 다른 주소를 가리키는 object로 변한다.
이말인 즉, Angular의 상태가 변경되었다는 말은 상태 object가 새로운 메모리 주소를 가리킨다는 것을 뜻한다.

Angular는 change detection 과정에서 변경이 되지 않은 하위 tree 전체를 건너뛴다.
이렇게 수행 횟수를 전체에서 일부로 줄여 성능 향상에 도움이 된다.

#### Observable
Observable이란 변경이 일어날 수 있다는 것만을 보장한다.
하지만 Immutable과는 다르게 변경이 일어났을때 새로운 참조를 가리키진 않는다.
그대신 이에 반응하기 위해 Observable object를 `구독`하고 있는 이벤트들을 발생시켜 후속 처리가 이루어 질 수 있게 한다.

이런 요소들을 통해 메모리 영역에서 Change detection을 수행 한다.

### Web components
개발자가 직접 HTML Element를 만드는 기술을 말한다. 자세한 내용은 [공식 홈페이지](http://webcomponents.org/)를 통해 확인 할 수 있다.

Angular2는 내부적으로 Web components를 차용하여 native Element를 이용하기 때문에 기존 JavaScript 컴포넌트 보다 훨씬 빨라졌다.

<br>
## 정리
Angular는 많은 부분이 바뀌었다.

AngularJS에서는 할 수 없던 Server side rendering도 가능해지고, 성능향상, 주요 언어 교체 등 단점이라고 여겨지던 모습들이 많이 사라진 모습으로 새로 돌아왔다. 오히려 비교 대상으로 여겨지는 React와는 다르게 Template 코드를 별도 파일로 분리해서 관리 할 수 있어 비 개발자와의 협업에서 장점이 된다.<br>
또한, Angular2는 front-end 프레임워크이기 때문에 React보다 비교적 자유도가 낮지만 숙련되지 않은 개발자들에게 전체적인 설계 부담을 줄여준다.
하지만 단점으로 여겨지는 Angular2 자체 코드의 크기가 크다는 문제가 남았는데, [실제 사용하는 코드만 뽑아서 bundleing](https://angular.io/docs/ts/latest/cookbook/aot-compiler.html#!#compile) 하면 해소할 수 있다.

### Reference
* 공식 홈페이지 - Angular.io
* ng-conf 2016 - https://www.youtube.com/playlist?list=PLOETEcp3DkCq788xapkP_OU-78jhTf68j
* ANGULAR 2 CHANGE DETECTION EXPLAINED - http://blog.thoughtram.io/angular/2016/02/22/angular-2-change-detection-explained.html
* Three Ways to Test Angular 2 Components - https://vsavkin.com/three-ways-to-test-angular-2-components-dcea8e90bd8d#.h75hdex2u
