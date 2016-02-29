# Weekly Magazine
* [Javascript Weekly] [Issue 272 — Feb 26, 2016](http://javascriptweekly.com/issues/272)
* [HTML5 Weekly] [Issue 228 — Feb 24, 2016](http://html5weekly.com/issues/228)
* [Node Weekly] [Issue 126 — Feb 25, 2016](http://nodeweekly.com/issues/126)

<br>

# Weekly Pick!
### 올해엔 순수 자바스크립트를 써보는 건 어떨까요?

> 원문<br> https://medium.com/vanilla-javascript/choosing-vanilla-javascript-in-2016-6f38a8302ee5#.kzk7qlktu

<br><br>

> (역자 주) '바닐라 자바스크립트' 란 프레임웍이나 라이브러리 없이 순수하게 자바스크립트만을 사용하는 것을 말한다.



Update 1: 이 글은 브라우저 기반의 프론트엔드 개발자를 대상으로 작성했다. 때문에 이 글에서 언급하는 '바닐라' 자바스크립트는 DOM을 다루는 브라우저의 API 등과 같은 기본 코드들을 포함하고 있다. ('바닐라' 가 의미하는 바가 nodejs 쪽과 조금 다른듯 하다.)

Update 2: 라이브러리를 사용하는 것이 잘못되었다는 이야기가 아니라는것을 드러내고 싶어 세부 내용을 너무 디테일하게 언급하지 않았다. 제목과 같이 글의 초점은 무거운 라이브러리나 프레임웍을 쓰는 개발자들이 ECMAScript와 웹 플랫폼에 추가될 새로운 기능을 살펴보고 도입을 검토하는 데 있다.

----

ECMAScript 의 최근 스펙들을 이용하면 프레임웍이나 무거운 라이브러리를 쓰지 않고 개발할 수 있다.

나는 무거운 라이브러리나 프레임웍에 의존하지 않고 자바스크립트를 사용하는 개발 형태와 [바닐라 자바스크립트](http://vanilla-js.com)를 선호한다. [내 직장](http://www.nanigans.com)에서는 다음의 기술을 사용하고 있다.

- jQuery (크로스 브라우저 DOM조작, 애니메이션, AJAX)
- Twig.js (HTML 템플릿)
- RequireJS (패키징 및 의존성 관리)
- Less (규모있는 CSS 관리)

나는 위의 기능들을 순수 자바스크립트로 대체하는 흥미로운 시도에 대해 다루려 한다.

Note: 항상 JavaScript의 새로운 기능에 대해 언급하려 하면, '구형 브라우저에서 (트랜스파일러 없인)아직 사용할 수 없어요' 라는 코멘트가 달리곤 한다. 개인적으로 그런 코멘트들에 일일이 대응하는것이 이젠 지겹다. (특히 글에서 빠진 내용에 대해 '찾아냈다!' 라는 코멘트 말이다)

브라우저는 이전보다 빠른 속도로 업데이트되고 있다. 크롬과 파이어폭스의 릴리즈 주기가 빨라졌고 심리스 업데이트 프로세스를 적용하고 있다. 마이크로소프트는 엣지 브라우저가 evergreen 배포 형태를 지키겠다고 선언했다. (당장은 [논쟁의 여지](https://www.scirra.com/blog/173/just-how-evergreen-is-microsoft-edge)가 있긴 하다) 남은 건 사파리 브라우저인데, [이 글](http://nolanlawson.com/2015/06/30/safari-is-the-new-ie/) 을 봤을 때 걱정하지 않아도 될 것으로 보인다.

> (역자 주) evergreen 은 새 버전을 배포하는 것이 아니고 기존 버전을 계속 업데이트하는 배포 형태를 말한다.

----

## 기본: querySelectorAll 과 Promises

가장 폭넓게 구현된 기능이다, 그래도 다시 언급할 가치가 있다고 생각한다.

'초보 코더'와 'DOM을 다룰 때 거의 jQuery를 쓰는 개발자'를 위해 [document.querySelector](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector) 와 [document.querySelectorAll](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)은 jQuery의 [Sizzle selector engine](https://sizzlejs.com/)의 90%이상의 기능을 제공한다. 과거 DOM은 jQuery의 API보다 별로였지만 최근 몇년 새 굉장히 좋아졌다.

### 사용 가능 브라우저

- IE8을 포함해 거의 모두 쓸 수 있다.

Promises는 아직 이 글에서 언급하기 애매한거 같다. 하지만 글을 쓰는 시점에 크롬은 15가지의 전체 버전에서 지원하기 시작했다.

```js
var message = new Promise(function (resolve, reject) {
  getMessage(function (success, message) {
    if (success) {
      resolve(message);
    } else {
      reject(message);
    }
  });
});

message.then(function (message) {
  message += 'For the win!';
  displayMessage(message);
});
```

코드의 복잡성 측면에서, Promises 는 많은 부분에서 개선점을 가져다 줄 것이다. 이러한 점을 모두가 알고 있기 때문에 브라우저 벤더들도 이 기능을 빠르게 구현하고 있다.

### 사용 가능 브라우저

- Chrome 33+ / Opera 20+
- Firefox 29+
- Edge 12+
- Safari 7.1+

## Fetch API를 이용한 쉬운 비동기 통신
XMLHttpRequest를 사용하는 데 신비로운 비밀 같은건 없다. 그냥 완전 별로다. [속편](http://www.html5rocks.com/en/tutorials/file/xhr2/)은 조금 나을지 몰라도 코드가 참 못났다.

Fetch API는 jQuery와 같은 고수준의 AJAX가 구현된 Promises 라고 생각하면 된다.

XMLHttpRequest Level2:

```js
var xhr = new XMLHttpRequest();
xhr.open('GET', '/user/1', true);
xhr.onreadystatechange = function () {
  if (this.readyState === 4) {
    var user = JSON.parse(xhr.responseText);
  }
};
xhr.send();
```

jQuery:
```js
$.ajax('/user/1')
.done(function (data) {
  var user = data;
});
```

Fetch:
```js
fetch('/user/1')
.then(function (response) {
  return response.json();
})
.then(function (data) {
  var user = data;
});
```

![SO FETCH!](https://cdn-images-1.medium.com/max/800/1*XaE6F2MCYOJIaC9t7tqf-A.gif)

### 사용 가능 브라우저

- Chrome 42+ / Opera 29+
- Firefox 39+

[마이크로소프트는 올해에 Fetch API를 구현하겠다고 했다.](https://dev.windows.com/en-us/microsoft-edge/platform/status/fetchapi) 안타깝지만 Safari의 지원에 관한 내용은 찾을 수 없었다.


## \<template\>, ECMAScript 2015 템플릿 스트링을 이용한 HTML템플리팅

[HTML5의 <template>태그](http://www.html5rocks.com/en/tutorials/webcomponents/template/)는 몇 년전에 추가되어 널리 알려졌고 또 구현되어 있다. <template> 태그 안의 엘리먼트는 존재하기만 하고 초기화, 렌더링이 되지 않는다. 아래의 코드로 template 태그 내의 엘리먼트를 복제해 원하는 곳에 사용할 수 있다.

```html
<template class="hello-template">
  <div class="hello">
    Hello, world!
  </div>
</template>
<script>
  var helloTemplate = document.querySelector('.hello-template');
  var helloDiv = document.importNode(helloTemplate.content, true);
  document.querySelector('body').appendChild(helloDiv);
</script>
```

템플릿 스트링의 장점은 다음과 같다.

1. JavaScript 핵 없이 멀티라인 문자열을 사용할 수 있다.
2. 문자열 연산 없이 쉽게 변수를 사용할 수 없다.
3. `${}` 치환 구문으로 JavaScript 표현식을 실행할 수 있다. 예를 들면 `${1 + 2}`와 같이 말이다.

필자는 아직 템플릿 스트링을 깊이 사용해보진 않았지만 handlebars를 대체하기가 그리 어렵지 않을 것이라 생각한다. 서버 사이드 스크립트에서 `${}` 치환자를 사용하는 HTML파일을 받고, 이를 백틱(\`)으로 감싸고, 웹 상에서 바로 사용할 수 있는 자바스크립트 모듈을 출력할 수 있다.

(Update: 일부 코멘터가 XSS에 대해 언급하고 있다. 내가 말하고 싶은 내용이다. 새로운 기술을 도입할 땐 항상 꼼꼼하게 보안 이슈가 없는지 확인해야 한다.)

이 기능은 브라우저가 네이티브에 가까워지는 만큼 모든 주요 브라우저에서 지원이 되고 있다. 개발 스택의 일부분으로써 자리잡고 있다고 생각한다.

### 사용 가능 브라우저

[모든 브라우저가 <template>태그를 지원한다](http://caniuse.com/#feat=template). 템플릿 스트링은 아래와 같다.

- Chrome 41+ / Opera 28+
- Edge 12+
- Firefox 34+
- Safari 9.0+

## ECMAScript 2015모듈을 이용한 패키지 관리

모듈은 필자가 이 글을 쓰기로 결심한 정말 좋은 기능이다. (아직 지원 브라우저가 많이 없어 대체 기능을 쓰고 있더라도 말이다) JavaScript의 모듈 구현은 현재 두 가지 종류가 있다.

- Asynchronous Module Definition (AMD.) RequestJS가 구현하고 있다. 브라우저 환경에 좀 더 적합하다.
- CommonJS 포멧. NodeJS 패키지들이 이 포멧으로 개발되어 있다. 브라우저 환경과는 비교적 적합하지 않다.

네이티브 JavaScript모듈은 양쪽의 기능을 모두 채용하고 있다.

```js
import square from 'math';
console.log(square(12)); // 144
```

다음의 상황을 모두 지원한다.

- 전체 모듈에서 단일 모듈만을 임포트할 수 있다.
- 외부로 노출할 '기본' 모듈을 지정할 수 있다.
- 클래스를 노출할 수 있다.
- 임포트하는 모든 객체에 이름을 재정의할 수 있다.

모듈은 JavaScript개발에 있어 가장 오랫동안 자주 쓰이는 기능이 될 것이라고 생각한다.

JavaScript 모듈에 대한 좋은 글들을 링크한다.

- [Moving Past RequireJS](http://benmccormick.org/2015/05/28/moving-past-requirejs/) by Ben McCormick
- [Exploring ES6](http://exploringjs.com/es6/ch_modules.html: Modules) by Dr. Axel Rauschmayer
- [Writing Modular JavaScript With AMD, CommonJS & ES Harmony](https://addyosmani.com/writing-modular-js/) by Addy Osmani

### 사용 가능 브라우저

아직 아무 브라우저도 지원하지 않는다. [모듈 스펙은 ECMAScript 2015에 포함되어 있다](http://www.ecma-international.org/ecma-262/6.0/#sec-modules) 하지만 브라우저 벤더들은 조금씩 스펙을 구현하고 있다. [Chrome, Opera, NodeJS](https://bugs.chromium.org/p/v8/issues/detail?id=1569#c8)는 개발 준비중인 것으로 보이고 있고, 마이크로소프트의 [올해 개발 계획](https://blogs.windows.com/msedgedev/2016/02/03/2016-platform-priorities/)에도 포함되어 있다. 

## CSS variables

자바스크립트는 아니지만 쓸모가 없어질 가능성을 배제하고 언급할 가치는 있다고 생각한다. CSS variable은 Less, Sass와 같은 CSS preprocessor의 주요 채택 요인이다. 다른 많은 포스트에서 다루듯이 도움이 되는 다양한 기능을 갖추고 있다. 그 중에서 CSS variable은 주요 셀링 포인트라고 생각한다. CSS variable이 없으면 규모가 큰 CSS코드를 유지보수하기가 만만치 않게 된다.

```css
:root {
  --main-bg-color: #0099cc;
}
.header {
  background-color: var(--main-bg-color);
}
```

이 기능들이 네이티브에 포함되는 것에 정말 뿌듯하다. Less, Sass 에 비해 구문이 조금 못생기고, vanilla CSS는 중첩 절을 지원하지 않지만, 별 문제가 되지 않는다고 생각한다. 차후에 시작할 프로젝트에 Less/Sass를 고려하지 않을 수 있다는 것에 만족한다.

<blockquote class="twitter-tweet" data-lang="ko"><p lang="en" dir="ltr">New in Canary: CSS Custom Properties in the Styles Pane, with changes reflected live on all elements: <a href="https://t.co/VCu1KANry1">pic.twitter.com/VCu1KANry1</a></p>&mdash; Chrome DevTools (@ChromeDevTools) <a href="https://twitter.com/ChromeDevTools/status/696742554402852865">2016년 2월 8일</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

Less, Sass와 같은 CSS preprocessor와 달리, native CSS 변수는 Chrome 개발자 도구에서 실시간 수정이 가능하다. 이 기능은 크롬은 이미 개발되어 있다.

### 사용 가능 브라우저

- Chrome 49+
- Firefox 31+
- Safari 9.3+

[마이크로소프트는 CSS variable은 Edge에 구현될 스펙 중 낮은 우선순위를 가지고 있다고 말했다.](https://dev.windows.com/en-us/microsoft-edge/platform/status/cssvariables)

## 결론

개발자나 엔지니어링 팀에 있어 네트웍 비용, 성능 문제, 기술적인 내용을 막론하고 서드파티 라이브러리나 프레임웍을 사용하는 게 잘못된 것은 아니다. 많은 곳에서 이미 그러고 있고 앞으로도 계속 그럴 것이다. 내가 이 글을 통해 하고 싶은 말은 위의 기능들은 '곧' 구현된다는 것이다. 순수 자바스크립트로 개발하는 것만으로도 프론트엔드 개발을 충분히 커버할 수 있게 될 것이다. 개인적으로 그렇게 개발하는것이 매우 기대된다.
