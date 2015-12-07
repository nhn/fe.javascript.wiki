# Weekly Magazine
* [Javascript Weekly] [Issue 261 — December 4, 2015](http://javascriptweekly.com/issues/261)
* [HTML5 Weekly] [Issue 217 — December 2, 2015](http://html5weekly.com/issues/217)
* [Node Weekly] [Issue 115 — December 3, 2015](http://nodeweekly.com/issues/115)

<br>

# Weekly Pick!
### 웹폰트 로더(Web Font Loader)로 웹 폰트(Web Fonts) 로딩하기

> 원문<br>
https://css-tricks.com/loading-web-fonts-with-the-web-font-loader/?utm_source=html5weekly&utm_medium=email
<br>

몇년 전 커뮤니티에서 폰트 로딩에 대해 합의한 바로는, 웹사이트 로드 시 정확한 리소스들이 다운로드 될 때 까지 모든 폰트는 숨겨져야 했다. 많은 디자이너와 개발자들은 FOUT(Flash of Unstyled Text, 스타일되지 않은 텍스트를 잠깐 보이는 것)이라고 하는 기본 폰트 로딩 방법이 사용자를 짜증나게 한다고 주장했다. 조지아(Georgia)라고 하는 이 대체 웹폰트는 화면에 보여 졌다가 로드가 완료된 후 사용자 정의 폰트로 변경됐다. 그들은 사용자가 하나의 서체에서 다른 서체로 변경되는 경험을 하는 대신 모든 것을 다운받기 위해 단순히 기다리기만 한다면, 더 응집력있는 브라우징을 경험하게 될 것이라고 주장했다.

그러나 오늘날은 그렇지 않다.

사실, 브라우저가 사용자 정의 폰트로 스타일되어야 하는 모든 텍스트를 숨기게 허락하는 이 방법은 FOIT(Flash of Invisible Text, 텍스트를 잠깐 보이지 않게 하는 것)라고 하며, 종종 가능한 모든 옵션의 최악으로 간주된다. [스캇 젤(Scott Jehl)](https://www.filamentgroup.com/lab/font-events.html)은 이것이 성능과 사용성에 매우 좋지 않은 의견이라고 주장해 왔다.

> FOIT은 중단되고 기본 폰트로 렌더링하기 전 최대 30초 동안 텍스트를 숨기는 iOS 사파리와 같은 브라우저에 뿐만 아니라 크롬, 파이어폭스, 오페라와 같이 짧은 기간 숨겨지는 브라우저에서도 문제가 될 소지가 있다.

마찬가지로 이 문제에 대해 Typekit [도움말 페이지](http://help.typekit.com/customer/portal/articles/6852)에서는 "FOUT 접근방식은 특히 느린 네트워크 연결에서 조금 더 즉각적으로 사용가능한 페이지로 만든다"라고 말하고 있다. 그래서 디자이너와 개발자인 우리는 FOUT이나 FOIT 사이에서 결정을 해야 한다.

##### FOIT (Flash of Invisible Text)
1. 폰트 다운로드를 시작
1. 폰트가 요청되는 동안 텍스트는 보이지 않음
1. 시간이 매우 느리게 지나감
1. 웹폰트가 로드됨
1. 웹폰트로 텍스트가 표현됨

##### FOUT(Flash of Unstyled Text)
1. 폰트 다운로드를 시작
1. 텍스트를 대체 폰트로 즉시 보여줌
1. 웹폰트가 로드됨
1. 대체 폰트가 웹폰트로 교체됨

이 두가지 접근방식의 차이는 종종 놀랄만 하다. 스캇은 FOIT 접근방식이 필라멘트 그룹(Filament Group) **웹사이트의 텍스트를 3G연결에서 2.7초에 보여지도록 하게 한 반면 FOUT 접근방식은 0.6초만에 가능**하게 했다고 말했다. 만일 가능한 빠르게 우리의 인터페이스를 느끼게 해주고 싶다면 FOUT 방법의 사용이 필요하다. 사용자 경험과 네트워크 성능은 확실히 이 기법의 주요 우선순위다.

#### FOUT 접근 방식의 문제점

이 접근방식은 분명히 몇몇 약점을 갖고있다. 예를들면 대체 폰트와 희망 폰트 사이의 교체가 발생할 때 폰트의 두께와 높이의 차이로 흔들림이 굉장히 많을 수 있다. 그 결과 회사에서는 브랜딩을 위해 특정 서체로 소통 하기를 원하지만 FOUT 기법으로는 확실히 불가능하다.<br>

가끔은 이 약점은 완화시킬 수 있다. 브람 [스테인스(Bram Stein)의 웹사이트](http://bramstein.com) 사례를 보면, 스타일 되지않은 텍스트의 약간의 깜빡임은 순간이고 페이지의 포맷은 로딩이 완료되기 전과 후가 거의 정확히 동일하게 유지된다. 적절한 대체 폰트를 찾을 수 없는 표현 서체를 사용하기 원하는 경우 또한, 아마도 대신에 텍스트를 표시하는 SVG를 사용할 수 있다.

#### FOUT 기법 적용하기

나는 개발자가 폰트가 FOUT을 통해 처리되는 방법에 대해 조금 더 제어 할 수 있도록 최근에 [웹폰트 로더](https://github.com/typekit/webfontloader)로 실험을 했다. 우선 마크업에 웹폰트 로더 코드를 포함시켜야 한다.

```javascript
(function(d) {
  var wf = d.createElement('script'), s = d.scripts[0];
  wf.src = 'https://ajax.googleapis.com/ajax/libs/webfont/1.5.18/webfont.js';
  s.parentNode.insertBefore(wf, s);
})(document);
```

페이지에 스크립트를 비동기로 로드하는 부분은 body의 마지막 이전이나 head에 추가할 수 있는데 이로인해 나머지 리소스는 차단되지 않을 것이다. 이 기법은 [IE9](http://caniuse.com/#feat=script-async)에서 유용하지만 IE9지원이 프로젝트에 중요한 부분이 아니라면 대신 다음의 방법을 사용할 수 있다.

```html
<script src="https://ajax.googleapis.com/ajax/libs/webfont/1.5.18/webfont.js" async></script>
```

스크립트를 얻었다면, 이제 폰트를 추가할 수 있다. 이 사이드 프로젝트에서는 마크업 head영역에 link태그를 추가하여 [Typonine](http://www.typonine.com/)에서 @font-face로 제공하는 폰트로 실험했다.

```html
<link rel="preconnect" href="https://fonts.typonine.com/" crossorigin>
```

```preconnect```는 자동으로 [네트워크 핸드 쉐이크](https://css-tricks.com/prefetching-preloading-prebrowsing/)를 만들어주기 때문에 유용하다. 이는 우리가 스크립트로 부터 정보를 요청하기 전에 프로세스를 조금 빠르게 할 수 있는 자산(asset)을 가져와야만 하는 브라우저에 대한 정보를 이미 가지고 있게 해준다.


이제 우리는 ```WebFontConfig``` 객체를 사용하여 폰트가 페이지에 로드되었는지 여부 확인이 가능하다.

```javascript
WebFontConfig = {
  custom: {
    families: [
      'Nocturno Display Medium 3',
      'Nocturno Book 2',
      'Nocturno Regular Italic 24',
      'Nocturno Regular 26',
      'Nocturno Regular 25'
    ],
    urls: [
      'https://fonts.typonine.com/WF-000000-001254.css',
      'https://fonts.typonine.com/WF-000000-001255.css'
    ]
  },
  timeout: 2000
};
```

```custom``` 객체는 웹폰트 로더(Web Font Loader)가 우리가 사용할 수 있는 Typekit이나 구글, FontDesk, Fonts.com등의 폰트가 아닌 외부 스타일시트로부터 로딩하는 것을 허락한다. ```families``` 배열로 우리는 다른 CSS에서 직접 사용할 수 있는 font-family명 모두를 식별할 수 있다.<br>

예제에서 2초의 ```timeout```을 설정 했는데, 그것은 완전히 주관적인 수치다. 그러나 내 생각에는 네트워크 요청을 만들기에 충분한 시간이다.<br>

로더는 해당 글꼴 로딩을 완료한 후  ```html``` 엘리먼트에 다음의 class들을 추가할 것이다.

```html
<html class="wf-nocturnoregularitalic24-n4-active wf-nocturnoregular26-n4-active wf-nocturnoregular25-n4-active wf-nocturnodisplaymedium3-n4-active wf-nocturnobook2-n4-active wf-active">
   <!-- markup for the website goes here -->
</html>
```

이 클래스들은 우리가 폰트가 로드되었는지 여부에 따라 페이지의 스타일을 필요로하는 훅(hook)이다. 다음은 우리를 돕기위해 추가될 수 있는 더 많은 클래스들이다. 

* ```loading```: 모든 폰트가 요청 된 경우의 트리거
* ```active```: 폰트를 렌더링 할 때의 트리거
* ```inactive```: 브라우저가 링크를 지원하지 않거나 폰트가 없어서 로드할 수 없을 때의 트리거
* ```fontloading```: 각 폰트가 로딩되었을 때 한번 발생하는 트리거
* ```fontactive```: 각 폰트가 렌더링 할 때 한번 발생하는 트리거
* ```fontinactive```: 본트가 로딩할 수 없을 때의 트리거

스타일시트에 이제 ```.wf-active```클래스로 올바른 폰트(font-family) 설정을 할 수 있다.
```css
$fallback: Georgia, serif;

h1, .h1 {
  font-family: $fallback;

  .wf-active & {
    font-family: "Nocturno Display Medium 3";
  }
}
```

그래서 우리의 사용자들은 즉각적으로 ```$fallback``` 변수에 포함된 폰트를 보게 되지만  ```.wf-active``` class가 웹폰트 로더에 의해 추가된 다음 폰트는 희망하는 웹폰트로 교체될 것이다. 우리는 지금 폰트로딩을 위한 점진적인 개선 방식을 취하고 있다.


#### 흔들림(jank) 방지

발견한 한가지 문제는 일단 폰트가 로딩되면 라인에 맞는 단어들의 수가 변경되며 이 새로운 페이지 추가 때문에 특정 엘리먼트가 너무 넓어지거나 좁아진다는 것이다.<br>

이 문제의 해결을 위해 우리는 항상 매끄러운 경험을 만들 수 있는 다른 ```font-size```와 ```line-height``` 조합을 설정할 수 있다.

```css
h1, .h1 {
  font-size: 30px;
  line-height: 35px;
  font-family: Georgia, serif;

  .wf-active & {
    font-size: 26px;
    line-height: 30px;
    font-family: "Nocturno Display Medium 3";
  }
}
```

#### 스타일되지 않은 텍스트의 깜빡임 최소화 하기

최초 페이지 로드 후, 필라멘트 그룹은 마크업 마다 ```.wf-active``` 클래스가 추가되어있는 동안에는 스타일되지 않은 텍스트를 갖지 않도록 하는 [쿠키 설정](https://www.filamentgroup.com/lab/font-loading.html)을 권장했다. 그러나 쿠키 옵션은 실제 유용하지 않아 내 실험에서는 그냥 일반, 정적 마크업만을 사용했다. 대신에 ```sessionStorage```를 업데이트 하기 위해 웹폰트 로더에서 사용 가능한 많은 이벤트 중 바로 다음과 같은 하나를 사용했다.

```javascript
WebFontConfig = {
  // other options and settings
  active: function() {
    sessionStorage.fonts = true;
  }
}
```

[사용 가능한 이벤트 전체 리스트](https://github.com/typekit/webfontloader#events)를 보는 것을 잊으면 안된다. 하지만 이 특정한 이벤트로  문서의 헤더에서 ```sessionStorage```에 키(key)가 존재하는지 여부 대해 우리는 즉각적으로 확인할 수 있다. 그리고 만약 그렇다면 가능한 빠르게 ```html``` 엘리먼트에 클래스네임(className)을 추가할 수 있다.

```html
<head>
  <script>
    (function() {
      if (sessionStorage.fonts) {
        console.log("Fonts installed.");
        document.documentElement.classList.add('wf-active');
      } else {
        console.log("No fonts installed.");
      }
    })();
  </script>
</head>
```

이것은 아마 어느쪽이든 문제가 될 것이기에 스타일되지 않는 텍스트의 깜박임을 완전히 막을 수는 없다. 그러나 그것은 확실히 FOIT에 대해 개선된 결과를 보여준다.

#### 폰트 로딩은 좋은 타이포그래피에 중대한 역할을 한다.

이 기법을 사용해본 후 나는 [웹에서 좋은 타이포그래피가 무엇인지](https://twitter.com/robinrendle/status/660061228212035584)에 대한 나의 시각이 완전히 변하는 경험을 하게됐다. 

당신이 지금가지 위에서 본 방법을 개선하는 방안에 대한 아이디어를 가지고 있다면  코멘트로 그것에 대해 알려주기 바란다.