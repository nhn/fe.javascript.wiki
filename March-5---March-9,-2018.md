## Weekly Magazine
* [Javascript Weekly] [Issue 376 — March 9, 2018](http://javascriptweekly.com/issues/376)
* [FrontEnd Focus] [Issue 330 — March 7, 2018](http://frontendfocus.co/issues/330)
* [Node Weekly] [Issue 228 — March 8, 2018](http://nodeweekly.com/issues/228)

## Weekly Pick!
> 원문: [Prosper Otemuyiwa](https://twitter.com/unicodeveloper)의 [Webpack 4.0 Release: What's New?](https://auth0.com/blog/webpack-4-release-what-is-new/)

# Webpack 4.0 릴리스: What's New?

Webpack 4.0이 공식적으로 릴리스되었다. 새로 등장한 기능은 무엇이고, 어떤 부분이 개선되었을까? 이번의 새 릴리스로 웹 어플리케이션을 더 빨리 빌드하는 법을 알아보자.

**TL;DR:** 2018년 2월 25일 일요일, **Webpack 4.0**이 공식적으로 릴리스되었다. **Legato**(_Webpack 4.0의 코드명_)는 자바스크립트 모듈 번들러의 메이저 릴리스다. 3.0이 릴리스된 이후 8개월만이다. 이 아티클은 **Webpack 4.0**의 새로운 점과 몇 가지 변화들 그리고 디프리케이션에 대해 다룬다.

***

Webpack은 자바스크립트 애플리케이션을 위한 유능한 모듈 번들러이다. 이것은 애플리케이션 내 모든 모듈을 적어도 한 개 이상의 파일(대개는 한 개다)로 변환하여 브라우저에서 사용할 수 있게 한다. 어쨌든, Webpack은 모듈 번들러 그 이상이다. Webpack 사용 시 로더와 플러그인을 추가하면 번들링 전 파일의 변경, 최소화, 최적화 등을 수행할 수 있다. Webpack은 자바스크립트, CSS, 폰트, 이미지, HTML과 같은 다양한 리소스를 처리하여, 브라우저에서 사용할 수 있도록 변환한다. Webpack의 강점은 이런 부분에서 나온다.

Webpack은 소개는 이쯤에서 끝내야겠다. Webpack에 대한 자세한 소개는 [여기](https://auth0.com/blog/webpack-a-gentle-introduction/)에서 확인할 수 있다. 이제 Webpack 4.0의 새로운 점들을 살펴보자.

## Webpack 4.0의 새로운 점

### 1\. Node\.js 4 지원 중단

Node.js 4 버전은 더 이상 지원되지 않는다. Webpack의 소스코드가 높은 버전의 ECMAScript 버전으로 업그레이드되었다.

<img width="502" alt="2018-03-12 3 37 51" src="https://user-images.githubusercontent.com/13758710/37261092-184fd6d4-25dd-11e8-9dbd-c8c9ab16acaa.png">

> #webpack 4 legato를 사용할 때는 꼭 node >= 8.9.4 버전을 사용해주세요. 오래된 node 버전들은 성능을 저하시킬 것입니다. 왜냐하면 오래된 V8 버전에서 잘 최적화되지 않는 새로운 JS 기능을 사용하기 시작했기 때문입니다. v8 팀의 성능에 대한 멋진 일들 감사합니다.

Webpack 개발자인 Tobias는 성능 최적화를 위해 Node >= 8.9.4 버전을 사용하라고 알렸다. 이번 릴리스부터 자바스크립트의 새로운 특징(newer JavaScript features)들이 사용되기 때문이다.

### 2\. 잘 가요 CommonsChunkPlugin\, 반가워요 SplitChunksPlugin

`CommonChunkPlugin`아, 너가 사라진다니 정말 슬프구나\. 악명높은 _CommonsChunkPlugin_ 은 제거되고 `optimize.splitChunks`와 `optimization.runtimeChunk`라 불리는 두 가지 API로 대체되었다.

Webpack 4에는 청크의 그래프 구조 개선 및 청크 스플릿팅 시의 새로운 최적화 기법 적용이 포함되었다. 개선 과정에서 `SplitChunksPlugin`이라 불리는 새로운 플러그인이 등장하였다. `SplitChunkPlugin`은 경험적 방법으로 분리되어야 하는 모듈을 자동으로 식별하여 청크로 나눈다. 또한 비동기 청크들이 효율적으로 동작하게 하고, 여러 청크들로 스플릿팅을 수행하는 등의 좋은 점이 있다.

기본적으로, Webpack 4의 공유 청크(shared chunks)는 자동으로 생성되며, `optimize.splitChunks`를 사용하면 된다. `optimization.runtimeChunk: true` 옵션은 런타임만 포함하는 각 엔트리 포인트에 추가 청크를 붙일 수 있게 한다.

[여기](https://gist.github.com/sokra/1522d586b8e5c0f5072d7565c2bee693) Tobias가 작성한 새로운 최적화 기법에 대한 자세한 예시가 있다.

### 3\. WebAssembly 지원

웹 어셈블리(wasm)은 웹으로의 컴파일에 적합한, 이식성이 있으며 효율적인 로드 타임이 특징인 새 포맷이다. 이것은 매우 빠르고, 개발자 커뮤니티에서 빠르게 퍼지고 있다. 이런 이유로 웹팩 4에서 웹 어셈블리를 지원하기 시작한다. 이제 웹 어셈블리 모듈을 import하고 export할 수 있다. 그래서 C++, C, Rust를 직접적으로 임포트하는 로더를 만들 수 있게 되었다.

**참고:** 웹 어셈블리 모듈은 비동기 청크로만 사용할 수 있다.

### 4\. 다양한 모듈 타입 지원

Webpack 4에서는 5개의 모듈 타입을 지원한다.

* **javascript/auto:** Webpack 3에서부터 지원 시작. `CommonJS`, `AMD`, `ESM` 등의 모듈 시스템에서 사용하는 모듈 타입 허용
* **javascript/esm:** ECMAScript 모듈만 지원
* **javascript/dynamic:** CommonJS와 AMD만 지원
* **json**: JSON 데이터만 지원, `require`와 `import`를 통해 가능
* **webassembly/experimental:** 웹 어셈블리 모듈만 지원. 지금은 실험적인 기능이다.

<img width="412" alt="2018-03-12 4 12 20" src="https://user-images.githubusercontent.com/13758710/37261094-1d688238-25dd-11e8-93dd-1a92a97d75a4.png">

### 5\. 모드로 불을 밝히자

이 기능에 대해 말하는 지금 이 순간 그 누구보다 너무 흥분된다. Webpack 팀은 zero-config(#0CJS) 모듈 번들러를 구현하기 위해 `mode`라는 새로운 설정용 속성을 도입했다. `mode` 옵션은 두 가지 타입으로 설정할 수 있다; `development`, `production`(기본값).

`production` 옵션을 사용하면 다음 내용이 기본으로 제공된다:

* 작은 번들 파일 크기
* 런타임 시의 빠른 속도(Fast code at runtime)
* 개발용 코드 생략
* 소스코드나 파일경로 노출 없음
* 번들 파일과 리소스를 사용하기 쉬움

`development` 옵션에서는 다음 내용이 기본으로 제공된다:

* 브라우저 디버깅을 위한 더 좋은 툴
* 신속한 개발 주기를 위한 빠르고 점진적인 컴파일
* 런타임 시의 에러 메시지 개선

`mode` 옵션으로 인해 영향을 받는 설정용 옵션은 [여기](https://medium.com/webpack/webpack-4-mode-and-optimization-5423a6bc597a)에서 확인할 수 있다.

**참고:** Webpack 설정의 `mode` 옵션이 없으면 워닝이 출력된다.

![modewarning](https://user-images.githubusercontent.com/13758710/37261158-9a3fb100-25dd-11e8-967e-0c3ddee15aef.png)

### 6\. Zero Config 모듈 번들러 \#OCJS

이전에는 번들링을 위해 `webpack.config.js` 파일에 엔트리 포인트가 지정되어야 했다. 그러나 Webpack 4에서는 `./src/index.js`가 기본 엔트리 포인트로 설정되기 때문에 별도로 지정할 필요가 없다.

뿐만 아니라, 번들 파일 경로를 지정할 필요도 없다. `./dist/main.js`로 번들 파일을 출력한다.

<img width="627" alt="2018-03-12 4 29 14" src="https://user-images.githubusercontent.com/13758710/37261153-995ea9e4-25dd-11e8-8e50-2bf4c50ccd81.png">

> Webpack 4는 zero-config(#0CJS) 셋업을 지원한다. 예를 들자면, Webpack 4는 ./src/index.js를 기본 엔트리 포인트로 사용한다.

작은 프로젝트라면 이 기능이 돋보일 것이다. 설정 파일 없이 Webpack을 사용하면 된다!

![withoutindex](https://user-images.githubusercontent.com/13758710/37261160-9ab7ca5a-25dd-11e8-85cf-5faf56047570.png)

_엔트리 파일과 별도의 설정 없이 Webpack 4 사용할 때(엔트리 파일이 없어서 에러가 난다)_

![withindex](https://user-images.githubusercontent.com/13758710/37261159-9a6aec80-25dd-11e8-9981-9acab59b9354.png)

_src/index.js 파일이 있고 설정 없이 Webpack 4 사용할 때_

### 7\. 빨라진 빌드 시간

Webpack 4의 빌드 타임은 이전 메이저 버전보다 최대 98% 빨라졌다. 내 말을 믿지만 말고 직접 해보라.

Webpack 4 사용은 다음과 같이 하면 된다:

```sh
npm i webpack --save-dev
```

또는 yarn을 사용할 수도 있다:

```sh
yarn add webpack --dev
```

package.json의 `devDependencies` 옵션을 보면 아래 내용이 추가된 것을 확인할 수 있다.

```
"webpack": "^4.0.0"
```

Webpack 3의 빌드 시간: 2405ms

![buildtime](https://user-images.githubusercontent.com/13758710/37261157-9a0f100e-25dd-11e8-8161-ec71d0bff316.png)

Webpack 4의 빌드 시간: 1388ms

![buildtime 1](https://user-images.githubusercontent.com/13758710/37261156-99e38948-25dd-11e8-8014-2b8850133ee6.png)

Webpack 4의 빌드 타임이 웹팩 3보다 거의 2배 빠르다.

커뮤니티 내의 다른 성능 테스트들은 여기서 찾을 수 있다.

<img width="453" alt="2018-03-12 4 42 13" src="https://user-images.githubusercontent.com/13758710/37261154-998ae8e2-25dd-11e8-9197-05ffc2b67c71.png">


### 8\. 새로운 플러그인 시스템

Webpack 4에는 플러그인 시스템의 완전한 개편이 포함되었다. 플러그인과 후킹을 위한 새 API는 단순하고, 다음 설정을 통해 적용할 수 있다.

* `hook` 객체는 확장가능한 클래스의 프로퍼티 형태로 모든 hook들을 포함한다.
* hook 타입에 따라 다양한 `Hook` 클래스가 있다: `sync`, `async`, `normal`, `bailing`, `waterfall`, `looping`
* 플러그인을 추가할 때, 이름을 설정해야 한다.
* 플러그인을 추가할 때 플러그인의 타입(sync/callback/promise)을 선택할 수 있다.
* `this.hooks = { myHook: new SyncHook(...) }`은 hook을 등록하는 새로운 방법이다. `hooks` 객체의 속성으로 Hook 객체를 생성한다.

Tobias는 [새로운 플러그인 시스템이 어떻게 동작하는 지](https://medium.com/webpack/the-new-plugin-system-week-22-23-c24e3b22e95)에 대해 자세히 적었다. 플러그인 메서드는 하위 버전과 호환된다.

### 9\. webpack\-cli로의 거대한 움직임

Webpack의 커맨드라인 인터페이스는 [webpack-cli](https://github.com/webpack/webpack-cli)로 이동되었다. 이 CLI를 사용하기 위해서는 `webpack-cli`를 설치하면 된다.

`webpack-cli`를 적절하게 사용하는 방법은 [웹팩 CLI 문서](https://webpack.js.org/api/cli/)를 확인해보면 된다.

### 디프리케이션과 기타 업데이트

* `NoEmitOnErrorsPlugin`, `ModuleConcatenationPlugin`, `NamedModulesPlugin`은 디프리케이트되었으며, `optimization.noEmitOnErrors`, `optimization.concatenateModules`, `optimization.namedModules`로 대체해서 사용하면 된다.
* `import()`는 항상 새로운 네임스페이스 객체를 반환한다
* 이제 Webpack은 미사용 브랜치를 기본으로 지운다.
* `webpackInclude`와 `webpackExclude`는 `import()`라는 엄청 좋은 커맨트를 통해 지원된다. 동적 표현식을 사용할 때 파일을 필터링할 수 있게 한다.

### Webpack 5로의 로드맵

Webpack 5에 대한 몇 가지 계획이 진행 중이다. 이러한 계획 중 일부는 다음과 같다:

* 안정적인 웹어셈블리 지원
* 커스텀 모듈 타입을 생성할 수 있는 기능
* CSS 모듈 타입을 지원하여 `ExtractTextWebpackPlugin` 덜어내기
* HTML 모듈 타입 지원
* 영구적인 캐싱

### 옆길로 새기: Auth0에서의 Webpack과 자바스크립트

[Auth0](https://auth0.com/)에서는 자바스크립트를 개발에 많이 사용하고, Webpack과 같은 빌드툴을 사용해서 작업을 자동화한다. 자바스크립트 웹 앱의 인증 및 권한 부여 서버를 사용하는 것이 제공하는 우리가 제공하는 기능 중 일부다.

> [Auth0는 무료 플랜](https://auth0.com/pricing)을 제공하며, 모던한 인증을 경험해볼 수 있다.

`auth0-js`와 `jwt-decode` 노드 모듈을 설치하면 된다.

```
npm install jwt-decode auth0-js --save
```

```javascript
import auth0 from 'auth0-js';

const auth0 = new auth0.WebAuth({
    clientID: "YOUR-AUTH0-CLIENT-ID",
    domain: "YOUR-AUTH0-DOMAIN",
    scope: "openid email profile YOUR-ADDITIONAL-SCOPES",
    audience: "YOUR-API-AUDIENCES", // See https://auth0.com/docs/api-auth
    responseType: "token id_token",
    redirectUri: "http://localhost:9000" //YOUR-REDIRECT-URL
});

function logout() {
    localStorage.removeItem('id_token');
    localStorage.removeItem('access_token');
    window.location.href = "/";
}

function showProfileInfo(profile) {
    var btnLogin = document.getElementById('btn-login');
    var btnLogout = document.getElementById('btn-logout');
    var avatar = document.getElementById('avatar');
    document.getElementById('nickname').textContent = profile.nickname;
    btnLogin.style.display = "none";
    avatar.src = profile.picture;
    avatar.style.display = "block";
    btnLogout.style.display = "block";
}

function retrieveProfile() {
    var idToken = localStorage.getItem('id_token');
    if (idToken) {
        try {
            const profile = jwt_decode(idToken);
            showProfileInfo(profile);
        } catch (err) {
            alert('There was an error getting the profile: ' + err.message);
        }
    }
}

auth0.parseHash(window.location.hash, (err, result) => {
    if(err || !result) {
        // Handle error
        return;
    }

    // You can use the ID token to get user information in the frontend.
    localStorage.setItem('id_token', result.idToken);
    // You can use this token to interact with server-side APIs.
    localStorage.setItem('access_token', result.accessToken);
    retrieveProfile();
});

function afterLoad() {
    // buttons
    var btnLogin = document.getElementById('btn-login');
    var btnLogout = document.getElementById('btn-logout');

    btnLogin.addEventListener('click', function () {
        auth0.authorize();
    });

    btnLogout.addEventListener('click', function () {
        logout();
    });

    retrieveProfile();
}

window.addEventListener('load', afterLoad);
```

[이 코드에 대한 전체 예제](https://github.com/auth0-blog/es2015-rundown-example)는 여기서 확인해보면 된다.

우리가 준비한 [퀵스타트](https://auth0.com/docs/quickstarts)를 보면 언어와 플레임워크 별로 인증을 구현하는 방법을 알 수 있다.

### 결론

이제 Webpack에 새로 추가된 내용을 알게되었다. Webpack 4는 다양한 새 기능과 개선 사항을 포함하고 있다. Webpack 팀은 몇 주 또는 몇 달 내에 Webpack 4에 대한 완벽한 마이그레이션 및 추가 가이드를 제공할 것이다. Webpack이 처음이라면 내가 작성한 [모듈 번들러에 대한 자세한 소개글](https://auth0.com/blog/webpack-a-gentle-introduction)을 보라. [Sean Larkin](https://twitter.com/thelarkinn)은 [Webpack Academy](https://webpack.academy/)에서 괜찮은 Webpack 코스를 제공한다.

Webpack 4를 사용할 준비가 되었는가? 당신의 생각은 어떤가? 댓글을 통해 당신의 생각을 알려줘라.