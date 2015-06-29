# Weekly Magazine
* [Javascript Weekly] [Issue 235 — June 5, 2015](http://javascriptweekly.com/issues/235)
* [HTML5 Weekly] [Issue 191 — June 3, 2015](http://html5weekly.com/issues/191)
* [Node Weekly] [Issue 89 - June 4, 2015](http://nodeweekly.com/issues/89)

<br><br>
# Weekly Pick!
### 오늘 당장 ES6 모듈을 선택하라!

    Choose ES6 modules Today!

> 원문<br>
http://developer.telerik.com/featured/choose-es6-modules-today/


<br><br>
## 

나는 시대에 뒤떨어진 비-표준 모듈 솔루션을 사용하는걸 그만둔다.
나는 오랜 시간동안 ES6 모듈을 기다려왔고, 가능한 한 많은 ES6를 사용하길 원한다... 오늘!
나는 그저 이것을 단 하나의 특정한 패키징 레지스트리(역: npm, github등과 같은 곳을 말함)를 선택해야 하거나 강요당하지도 않은 채 할 수 있길 바란다.
그럼, 바로 본론으로 들어가겠다.

나는 새로운 프론트-엔드 개발 프로젝트(i.e. SPA 혹은 Native 브라우저 앱)를 시작할 때, 당신이 아래의 행동들을 멈춰야 된다고 믿는다.
- [Require.js](http://requirejs.org)나 [Browserify](http://browserify.org/)를 사용해서 모듈을 로드하고 의존성을 관리하는 것
- 하나의 특정한 비-ES6 형식(i.e. [CommonJS](http://wiki.commonjs.org/wiki/CommonJS) 하나만)과 연결된
하나의 특정한 패키지 저장소(i.e. [npm](https://www.npmjs.com) 하나만)을 사용하는 것

멈추고 다음을 시작하라.

- ES6 패키지 관리 문법(즉 [ES6 modules](http://www.2ality.com/2014/09/es6-modules-final.html))과 모듈
로더(i.e. System.import)를 사용해서 모듈을 Importing, Exporting, Loading 하는 것
- [jspm.io](http://jspm.io)를 사용해서 어떤 레지스트리(i.e. npm, Bower, Github)에 있는 어떤 타입의 써드파티 모듈(i.e. ES6, AMD, CommonJS, UMD, 전역)이든
ES6 모듈 문법과 `System` 로더([SystemJS](https://github.com/systemjs/systemjs) & [es6-module-loader](https://github.com/ModuleLoader/es6-module-loader) 에서 제공되는 폴리필)를 이용해 불러오는 것.

AMD나 CommonJS(그리고 그 친구들), 그리고 그 각각의 패키지 관리자들과 강하게 커플링되지 않으면서도 표준을 준수하고
미래 친화적인 어플리케이션을 빌드하는 건 꽤나 말이 되니깐, 당신은 이렇게 하길 원할 것이다.
왜냐고? jspm.io와 SystemJS는 ES6 모듈 표준을 지지하고, 과거의 특정 비표준 모듈 포멧이나 특정 패키지 저장소 하나만 사용하는 것에 대해 관대하기 때문이다.


### 오늘 ECMAScript 6 모듈을 사용하라

jspm.io를 사용하면 기존의 모듈들을 새로 작성하길 기다리거나 특정한 모듈 포맷 혹은 패키지 관리자만을 사용하도록 제한할 필요도 없이
공식적인 Javascript 모듈 관리 시스템을(그리고 그 문법을) 오늘 - 모두 사용할 수 있다.
다시 말하면 패키지가 어디서 왔는지, 어떤 포맷으로 제공되는지 신경쓸 필요가 없다는 말이다.

이상적인 상황은(그래, 우리가 도달한 곳은) ES6 모듈만을 사용하고, jspm.io와 같은 도구가 엔드포인트에 있는 다양한 비-ES6 모듈들에 관련해서
모든 지저분한 세부 내용들을 정리해주는 것이다. jspm(그리고 [traceur](https://github.com/google/traceur-compiler)나
[Babel](http://babeljs.io/) 과 같은 ES6 트랜스파일러)을 사용하면, 단지 모듈 뿐만이
아니라 ES6가 제공하는 거의 모든 것을 사용할 있다는 건 말할 것도 없고. ES6 코드를 당신의 ES6 모듈에서 작성한다는 건 멋진 것 같다,
[그렇지](https://github.com/getify/You-Dont-Know-JS/blob/master/es6%20&%20beyond/ch1.md)!

이 글의 나머지 부분에서는 jspm.io를 당신의 아키텍쳐에서 사용하는 예제를 보여줘서 당신의 개발코드(ES5로 컴파일된 제품)가 ES6 모듈 문법을 사용해서
잠재적으로 어디서 가져온 (e.g. npm, Bower, Github) 어떤 타입의 모듈이든 (e.g. ES6, AMD, CommonJS, UMD, 전역 modules)
로드할 수 있도록 하겠다.


### Node.js, Browser-sync, jspm 설치하기

우선 첫째로, 로컬 Node.js 개발 환경과 몇가지 Node.js 패키지들을 설치해야 한다. 이를 위해서, 다음의 다섯 단계를 따라하면 된다.
(Note: 아래의 상세내용의 각 단계들을 보여주는 비디오와 [Github](https://github.com/codylindley/jspm-startup)에서
실행가능한 코드를 제공해 놓았다. 비디오를 보고, 각 단계를 읽고, 코드를 순서대로 실행해 보라)

[![sshot](http://img.youtube.com/vi/Ko-N7UycTTs/0.jpg)](http://www.youtube.com/watch?v=Ko-N7UycTTs)

- Step 1. Node.js를 설치한다. 그냥 (https://nodejs.org/) 로 가서 인스톨러를 받으면 된다.
- Step 2. dropdown 이라는 이름의 로컬 폴더를 만들고 `npm init` 을 실행해서 해당 폴더에 package.json 파일을 만든다. npm 문서에
설명되어 있듯이, `npm init` 은 당신에게 몇가지 질문을 한 다음 package.json 파일을 만들어 준다.
- Step 3. `npm install browser-sync --save-dev`. 우리는 서버와, 브라우저 리로드 버튼을 클릭하느라 생길 손목 통증을 완화시켜줄 무언가가 필요하다.
- Step 4. src 디렉토리에 index.html를 만들고, 스크립트로 저장되어 npm CLI에 의해 실행되는 browser-sync 명령을 작성한다.
Grunt나 Gulp로 할 수도 있지만, 단순하게 해보자. 결국, 최근에 실행되는 대부분의 작업은 누군가가 툴의 정확한 터미널 명령어를 기억하거나 타이핑하기에
너무 게을러서 만들어진 것이다.
- Step 5. `npm install jspm/jspm-cli -g` 그리고 'install jspm --save-dev'. 이는 jspm을 전역과 로컬에서 사용하기 위해
필요한 모든 jspm 패키지를 설치할 것이다.(전역으로 설치한 후에 특정 프로젝트의 버전을 고정하기 위하여 로컬에 추가로 설치하는 것을 권장한다.)

### 각 스택에 대한 이해

당신이 따라오고 있다면, 이 시점에서 jspm 개발을 위한 모든것이 설치되었다. 하지만 당신은 아마 당신이 방금 설치한 것들에 대해 정확하게 알지 못할 수도 있다.
좀더 자세하게 하나하나 살펴보겠다.

#### Node.js

Node.js는 자바스크립트 어플리케이션을 실행하는 JS 플랫폼이다. 당신은 browser-sync와 jspm 이라는 두개의 NPM 패키지/어플리케이션을 설치했는데,
이들이 로컬에서 실행되어 개발을 도와줄 것이다.

#### npm

npm 은 Node.js의 패키지 관리자이고, 인스톨러를 사용해서 Node.js를 설치하면 기본으로 설치된다. npm은 Node.js 어플리케이션을 개발할 때
가장 유용하다. 하지만, 많은 사람들이 npm을 웹/브라우저 플랫폼에서의 패키지 관리자로 사용하려고 시도하고, 원하고 있다.

#### package.json

이 파일은 `npm init`을 실행하고 몇가지 질문에 답한 다음에 만들어진다. 이 JSON 파일은 Node.js 프로젝트를 위한
[metadata](http://browsenpm.org/package.json)를 갖고 있고, 프로젝트의 의존성과 관계된 상세 내용을 다룬다.
많은 npm CLI 명령어들(e.g. npm install)이 package.json 파일에 정의된 값들을 사용한다.
`npm run serveit`가 package.json 파일에 있는 값을 사용하는 NPM 명령어의 한 예이다.

#### jspm

jspm이 다른 모든 패키지 관리자들(npm을 포함하여)의 최상위에서 인스톨러를 해석하는 모듈 로더(i.e. SystemJS)를 제공해준다는 것만 제외하면,
Bower와 유사한 웹/브라우저 패키지 관리자라고 생각하면 된다. **jspm의 목표는 당신이 어떤 레지스트리에 있는 어떤 타입의 모듈이든 불러올 수 있게 해주는 것이다.** jspm을 사용함으로써, 당신은 특정 패키지를 편애하지 않는 패키지 관리자를 지지하고 있는 것이다.
jspm은 단순히 당신에게 거의 대부분의 엔드포인트에 있는 어떤 패키지든 설치하고, 동시에 모두가 ES6 모듈을 사용하여 저장소와
모듈의 차이점에 대해 신경쓰지 않도록 해 주는 방법을 제공해 준다.

기본적으로, jspm은 npm과 Github의 패키지/모듈에 대한 공식 지원을 제공한다. 또한 jspm은 jspm CLI가 npm이나 GitHub에서
패키지를 설치할때 사용하는 shortcut 이름(e.g. `jspm install jquery`는 `jspm install github:components/jquery`로 맵핑된다)을 갖고 있는
자신만의 작은 레지스트리(간단한 GitHub Repo)를 제공한다. 물론 어떤 엔드포인트든 설치할 수 있고, npm과 GitHub은 그냥 기본설정일 뿐이다.

덧붙여서, jspm을 사용하면 패키지를 설치하는 동안 패키지로부터 오버라이딩할 상세 메타 데이터를 내장된 SystemJS에게 넘겨주는 것이 가능하다.
이것은 사실상 jspm의 가장 강력한 부분이며, CLI에서나 패키지 자신의 소스의 일부로서 설치할 때 package.json의 설정 값을 오버라이딩하게 해주는
jspm의 능력에 대해 깊게 생각해 보기를 권한다.

jspm의 가치는 패키지 관리자의 역할에서 멈추지 않는다. jspm을 설치하면 SystemJS를 갖게되며, 이는 Tracuer나 Babel의 영향을 받아
ES6 모듈 로더 폴리필을 기반으로 한 만능 동적 모듈 로더이자 의존성 관리자이다.

jspm CLI를 사용해 패키지를 설치할 때, 대체로 다음의 절차들을(혹은 몇가지만) 수행하게 된다.

- 1. npm와 같은 레지스트리, 혹은 GitHub과 같은 엔드포인트에서 패키지/모듈을 설치하기
- 2. SystemJS에서 모듈을 로드하고 그 모듈들을 제품으로 번들링 위해 사용되는 config.js 파일을 설정하기
- 3. ES6를 ES5로 컴파일하기
- 4. package.json을 jspm과 SystemJS에서 사용되는 메타데이터로 업데이트하기

#### browser-sync

이 Node.js 어플리케이션은 당신의 앱을 위한 웹 서버를 제공하며, 당신의 로컬 개발 파일이 변경되었을때 브라우저를 리로드해준다.


### 개발을 위한 jspm 설정

부디, 스택을 설명하는 나의 요약들이 jspm과 그 역할에 대해 한줄기 빛을 비추었길 바란다. 다음으로 개발을 위한 jspm을 어떻게 설정하는지를 보여주겠다.

[![sshot](http://img.youtube.com/vi/cthwAuF78rU/0.jpg)](http://www.youtube.com/watch?v=cthwAuF78rU)

- Step 1. `jspm init`을 실행하여 config.js 파일을 생성한다. 당신에게 몇가지 질문을 할 것이다.

![질문 이미지](http://developer.telerik.com/wp-content/uploads/2015/05/jspm_init.jpg)

위의 질문과 답변들을 토대로 config.js 파일이 공용 폴더에 추가될 것이다. (i.e. src)

- Step 2. `jspm install test css json` SystemJS 플러그인들을 설치한다. 이 세 개의 플러그인들은 당신이 ES6 import 기능을 사용해서
CSS, JSON, 일반 텍스트 문자열을 모둘의 스코프 안으로 가져올 수 있게 해준다. 물론, CSS 플러그인은 실제로 CSS를 JS 안으로 가져오지 않는다.
대신, 아마도 당신이 생각하는것 처럼, 예를 들어 적절한 `<link href="">`로 HTML을 업데이트 함으로써 CSS를 HTML페이지에 추가하는 식의 낡은 방식을
사용한다.

- Step 3. .jshintrc와 startup.js를 생성한다. 나는 .jshintrc 파일을 추가해서(i.e. `{"esnext": true}`) JSHint가 나에게 ES6 문법에 대해
소리치는걸 멈추게 할 것이다. startup.js 파일은 우리의 어플리케이션을 처음 구동하기 위해 실행하는 첫번째 모듈이 될 것이다.
```json
{
    "esnext": true
}
```

- Step 4. `<script>`요소를 사용해서 system.js, config.js를 index.html파일에 추가하고,
`System.import`를 사용해서 `start.js` 파일을 추가한다.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title></title>
    <script src="/jspm_packages/system.js"></script>
    <script src="/config.js"></script>
    <script>
        System.import('./startup'); //note no .js on this file
    </script>
</head>
<body></body>
</html>
```

### JSPM을 사용해서 ES6 모듈 작성하기

- Step 1. `jspm install kendo-ui bootstrap`.
이는 jspm 레지스트리를 읽어서 저장되어 있는 경로로부터 [kendo-ui](https://github.com/jspm/registry/blob/master/registry.json#L204)와
[bootstrap](https://github.com/jspm/registry/blob/master/registry.json#L111)을 설치할 것이다.
이는 또한 GibHub에 우선해서 [kendo-ui](https://github.com/jspm/registry/blob/master/package-overrides/github/kendo-labs/bower-kendo-ui%402015.1.511.json)
와 [bootstrap](https://github.com/jspm/registry/blob/master/package-overrides/github/twbs/bootstrap%403.3.4.json)를 사용하는
이 패키지들도 설치할 것이란 걸 주목하라.

- Step 2. Bootstrap CSS를 `import`하고 dropdown 모듈을 startup.js로 `System.import` 한다. (내가 모든 곳에 ES6를 사용하고 있는걸 보라)

```javascript
import 'bootstrap/css/bootstrap.css!';

System.import('dropdown/dropdown').then(
    dropdown => console.log(dropdown.dropdown.value()
));
```

- Step 3. dropdown 폴더를 생성하고 Kendo UI 템플릿을 갖고 있는 dropdownTemplate.html와 dropdown 위젯을 위한 데이터를 갖고 있는
dropdownData.json 파일을 추가한다.

#### Template:
```
ContactName: #:data.ContactName#, CustomerID: #:data.CustomerID#

```

#### Data:
```json
{
    "CustomerID": "ALFKI",
    "ContactName": "Maria Anders",
    "CompanyName": "Alfreds Futterkiste"
}, {
    "CustomerID": "ANATR",
    "ContactName": "Ana Trujillo",
    "CompanyName": "Ana Trujillo Emparedados y helados"
}...]
```

그리고, ES6 문법과 SystemJS 플러그인을 이용해서 dropdown.js 가 import됐을 때 Kendo UI dropdown 위젯을 생성하는 dropdown.js 모듈을 작성한다.

![dropdown image](http://developer.telerik.com/wp-content/uploads/2015/05/kendo_widget.jpg)


```javascript
// JS
import kendo from 'kendo-ui';
// template
import dropdownTemplate from './dropdownTemplate.html!text';
// data
import dropdownData from './dropdownData.json!';
// css
import 'kendo-ui/styles/kendo.common-bootstrap.min.css!';
import 'kendo-ui/styles/kendo.bootstrap.min.css!';

const view = $('<div class="panel panel-default" style="margin:50px"> <div class="panel-heading">Select:</div> <div class="panel-body"><select></select></div></div>').appendTo('body');

const dropdown = new kendo.ui.DropDownList(view.find('select'),{
    template: kendo.template(dropdownTemplate),
    dataTextField: 'ContactName',
    dataValueField: 'CustomerID',
    dataSource: dropdownData
});

export {dropdown};
```

정말 대박 멋지지 않나? ES6 모듈은 오늘날 ES5만 지원하는 브라우저들을 빼먹지 않는다.

### 번들링(Bundling)

하지만 잠깐, 더 원하나? 번들이라고 말하는 걸 들은 것 같은데? 문제없다. 그것도 해보자.

[![sshot](http://img.youtube.com/vi/UEHclr8nFwA/0.jpg)](http://www.youtube.com/watch?v=UEHclr8nFwA)

jspm을 이용하면 번들링은 단지 모든 모듈을 하나의 build.js 파일로 합쳐주는 것 뿐 아니라, 모든 CSS imports 들을 HTML 페이지로
인라인 시켜준다.  `jspm bundle module1 + module2 --inject` 명령은 config.js 파일을 번들 설정으로 업데이트할 것이다.
`--inject`를 사용했을 때 번들을 풀기 위해서는 빌드 파일을 un-inject(i.e. config.js에서 번들 설정을 삭제한다)해서 개발모드로 돌아가야 한다.
이는 `jspm unbundle`을 실행하면 된다.

### 결론

나는 내가 오늘날 대부분의 Javascript 웹 어플리케이션 프로젝트의 시작점이 되어야 한다고 생각하는 것에 대해 기반을 닦았다.
실제로 쓰이려면 아직도 많은 상세 내용들이 정의되고 설정되어야겠지만, 기본 토대는 이 글에서 논의되었다 - 주로 어떻게 ES6 모듈을
비표준 모듈 솔루션과 하나의 저장소나 패키지를 사용하는 것에 구애받지 않으면서 사용할 수 있는가에 대해서.

이 글의 내용이 마음에 든다면, [GibHub](https://github.com/codylindley/jspm-startup)으로 가서 코드를 받아
학습용으로 사용하거나 다음 프로젝트에서 ES6 모듈을 사용하기 위한 boilerplate로 사용하라.
최소한, [어떤 식으로 하든간에](http://www.zsoltnagy.eu/using-es6-modules-with-webpack) 진보하는 ES6 모듈을
사용할 수 있도록 하라. (e.g. [Angular 2](https://angular.io/docs/js/latest/quickstart.html)는 SystemJS를 사용하고,
[Aurelia](http://aurelia.io/get-started.html)는 jspm.io를 사용한다).

그러니, ES6 모듈을 위해 오늘 [jspm.io](http://jspm.io)를 사용하기 시작하자.
그리고, 멋진 UI를 위해 오픈소스인 [Kendo UI Core](http://www.telerik.com/kendo-ui/open-source-core)를 사용해 보라.
