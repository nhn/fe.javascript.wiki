## Weekly Magazine
* [Javascript Weekly] [Issue 358 — October 27, 2017](http://javascriptweekly.com/issues/358)
* [FrontEnd Focus] [Issue 313 — October 25, 2017](http://frontendfocus.co/issues/313)
* [Node Weekly] [Issue 211 — October 26, 2017](http://nodeweekly.com/issues/211)

## Weekly Pick!
> 원글 : https://medium.com/dev-channel/treebo-a-react-and-preact-progressive-web-app-performance-case-study-5e4f450d5299

*역자 주: 직역이 어색한 경우 부득이 의역이 포함되어 있습니다. 문어체로 사용되었으나 first-paint, time-to-interactive등 중요한 값을 이야기 하는 경우는 번역하지 않고 이탤릭으로 표현했습니다.*

# 프로그래시브 웹앱 성능에 대한 React, Preact 케이스 스터디 : Treebo

![image](https://cdn-images-1.medium.com/max/2000/1*0s8jbREtTX-vTJ9t5JRGaA.png)



트리보(Treebo) 는 200억 달러에 달하는 여행 산업 부문에서 활동중인 가성비 좋은 호텔 체인입니다. 트리보는 최근 새로운 PWA(Progressive Web App) 모바일 사이트를 배포했습니다. 처음엔 React를 사용했지만, 결국 production에서 Preact로 바꿨습니다.

그들은 이전의 모바일 사이트에 비해 *time-to-first-paint*이 70%이상, *time-to-interactive* 31%가 향상 되었고, 일반적인 고객이 사용하는 3G망에서 4초 이내에 로드되는 것을 확인했습니다. 새로운 웹 사이트는 WebPageTest를 통한 느린 3G 에뮬레이션에서도 5초 이내에 *interactive* 가능했습니다.

![image](https://cdn-images-1.medium.com/max/1000/1*gVklUhiYIWw3LAKSL8wJjg.png)

React에서 Preact로 전환하는 것 만으로 *time-to-interactive*에 15%의 향상 되었습니다. Treebo.com에 접속해서 경험해 볼 수 있겠지만, 오늘은 트레보가 PWA를 제공할 수 있게한 몇가지 기술적적인 면을 여행(여행 사이트니 만큼) 해보겠습니다.

![image](https://cdn-images-1.medium.com/max/1000/1*QSIGKBY4t49YdOENePb2Jw.png)

## A Performance Journey
### 이전 모바일 사이트
트리보의 이전 모바일 사이트는 전통적인 구조의(monolithic) Django로 구동되었습니다. 사용자는 매 페이지 전환마다 서버의 응답을 기다려야 했습니다. 이 기존 셋업에서 *first-paint-time*은 1.5초, *first-meaningful-paint-time*이 5.9초, 그리고 *first-interactive*는 6.5초가 걸렸죠.

![image](https://cdn-images-1.medium.com/max/2000/1*zEQEtv1mzxBaE7lg4cpurg.png)

### 기본적인 Single Page React app
첫 시도로, 트리보는 React와 간단한 Webpack 설정과 함께, 이전 웹사이트를 SPA(Single Page Application)로 다시 만들었습니다. 실제 사용되었던 코드를 아래서 볼 수 있습니다. 이 코드는 javascript와 CSS 번들을 한 덩어리씩 만들어 냅니다.

```js
entry: {
  main: './client/index.js',
},
output: {
  path: path.resolve('./build/client'),
  filename: 'js/[name].[chunkhash:8].js',
},
module: {
  rules: [
    { test: /\.js$/, exclude: /node_modules/, use: ['babel-loader'] },
    { test: /\.css$/, loader: ExtractTextPlugin.extract({ fallback: ['style-loader'], use: ['css-loader'] }) },
  ],
}
new ExtractTextPlugin('css/[name].[contenthash:8].css'),
```

이 설정으로 *first-paint* 4.8초, *first-interactive* 5.6초, 그리고 중요한 헤더 이미지가 그려지기 까지는 7.2초가 걸렸습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*e623cjcetyonpGXys4yOLQ.png)

### Server-side Rendering(SSR)
다음으로, *first-paint*를 약간 최적화하기 위해 서버 측 렌더링(SSR)을 시도했습니다. 잊지 마시길 바랍니다. **서버 사이드 랜더링은 공짜가 아니고, 하나를 희생해서 하나를 최적화 하는 일 입니다.**

> 서버 사이드 렌더링 을 사용하면 브라우저에 대한 서버의 응답이 렌더링 준비된 페이지의 HTML이므로 브라우저는 모든 javascript가 다운로드되고 실행될 때까지 기다리지 않고 렌더링을 시작할 수 있습니다.

트리보는 React의 `renderToString()` 을 사용하여 컴포넌트를 HTML 문자열로 렌더링하고, 초기 부팅시 응용 프로그램의 상태를 설정했습니다.

```jsx
const serverRenderedHtml = async (req, res, renderProps) => {
  const store = configureStore();
  //call, wait, and set api responses into redux store's state (ghub.io/redux-connect)
  await loadOnServer({ ...renderProps, store });
  //render the html template
  const template = html(
    renderToString(
      <Provider store={store} key="provider">
        <ReduxAsyncConnect {...renderProps} />
      </Provider>,
    ),
    store.getState(),
  );
  res.send(template);
};

const html = (app, initialState) => `
  <!doctype html>
  <html lang="en">
    <head>
      <link rel="stylesheet" href="${assets.main.css}">
    </head>
    <body>
      <div id="root">${app}</div>
      <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
      <script src="${assets.main.js}"></script>
    </body>
  </html>
`;
```

트리보의 경우 서버 SSR을 사용하면 *first-paint-time*이 1.1초, *first-meaningful-paint-time*은 2.4초로 줄었습니다. 이것은 사용자 입장에서 페이지가 더 빠르게 준비되었다고 인식할 수 있고, 페이지 내용을 읽을 수 있도록 향상된 것이며, SEO도 약간 나아졌습니다. 그러나 반대로 *time-to-interactive*에 상당한 부정적인 영향을 미쳤다는 점이 있습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*SSKzzeSML-gTmWZQB9EqSQ.png)

사용자가 콘텐츠를 볼 수는 있지만, javascript가 부팅되는 동안 메인 스레드가 묶여 멈추게 된 것이죠.

**SSR을 사용하면 브라우저가 이전보다 훨씬 더 많은 HTML 페이로드를 가져와 처리 한 다음 여전히 javascript를 가져오고, 구문 분석 / 컴파일하고 실행해야했습니다. 그것은 결과적으로 더 많은 일을 하게 된 것입니다.**

이로써 *first-interative*가 6.6초에 발생했고, 이는 퇴보했음을 의미합니다.

SSR은 또한 성능 낮은 기기에서 메인 스레드를 잠금으로써 TTI(Time-to-interactive)를 늦추게 만들기도 합니다.

### 코드 분할(Code-splitting) & 경로 기반 조각내기(route-based chunking)
그 다음으로 트리보는 *time-to-interactive*수치를 낮추기 위해 경로 기반 조각내기를 생각했습니다. 

> 경로 기반 조각내기는 경로의 코드를 필요에 따라로드 할 수있는 "덩어리(chunk)"로 코드 분할 하여, 경로에 따라  필요한 최소한의 코드를 제공하는 것을 목표로합니다. 이렇게하면 그것들이 사용된 세부 수준에 가깝게 가공된 리소스를 제공 할 수 있습니다.

여기서 트리보가 한 일은 vendor dependencies, Webpack 런타임 메니페스트, 그리고 경로를 여러개의 조각으로 나누는 것 이었습니다.

```html
//add the webpackManifest and vendor script files to your html
<body>
  <div id="root">${app}</div>
  <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
  <script src="${assets.webpackManifest.js}"></script>
  <script src="${assets.vendor.js}"></script>
  <script src="${assets.main.js}"></script>
</body>
```
```js
import 'redux-pack';
import 'redux-segment';
import 'redux-thunk';
import 'redux';
// import other external dependencies
```
```js
entry: {
  main: './client/index.js',
  vendor: './client/vendor.js',
},
new webpack.optimize.CommonsChunkPlugin({
  names: ['vendor', 'webpackManifest'],
  minChunks: Infinity,
}),
```
```html
<Route
  name="landing"
  path="/"
  getComponent={
    (_, cb) => import('./views/LandingPage/LandingPage' /* webpackChunkName: 'landing' */)
      .then((module) => cb(null, module.default))
      .catch((error) => cb(error, null))
  }
</Route>
```
```js
//extract css from all the split chunks into main.hash.css
new ExtractTextPlugin({
  filename: 'css/[name].[contenthash:8].css',
  allChunks: true, 
}),
```

이 작업은 *time-to-first-interactive*를 4.8초까지 낮추었습니다. 어썸!

유일한 단점은 현재 경로의 초기 번들 실행이 완료된 후에만 javascript 다운로드를 시작하게 되었고, 이는 좋지 않습니다.

그러나 이 결과는 그들의 경험에 긍정적 인 영향을 미쳤습니다. 경로 기반 코드 분할과 나아진 결과를 놓고, 그들은 조금 더 뭔가를 하고자 했습니다. 그들은 분할된 코드 조각들이 비동기적으로 로드하기 위해서 React Router의 `getComponent`에 대한 선언적 지원과 Webpack `import()`를 사용했습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*YEJIN_D73FLy6bT-F2p1WA.png)

### The PRPL 성능 패턴
경로기반 조각내기는 영리하게 코드를 번들링하여보다 섬세한 서빙과 캐싱을위한 큰 첫 걸음입니다. 트리보는 이것을 기반으로 영감을 얻기 위해 [PRPL 패턴](https://developers.google.com/web/fundamentals/performance/prpl-pattern/)을 고찰했습니다.

> PRPL은 앱이 배포되고 실행되는 성능에 중점을두고 PWA를 구조화하고 제공하는 패턴입니다.

PRPL은 다음의 약자입니다 :
* Push: 초기 URL 경로에 대한 중요한 리소스를 푸시.
* Render: 초기 경로 렌더.
* Pre-cache: 앞의 경로를 미리 캐시.
* Lazy-load: 지연 로드하고 요청에 따라 경로 생성.

![image](https://cdn-images-1.medium.com/max/1000/1*wSy1jUPr08N8UKL_fHhXlw.png)

"푸시 (Push)"는 브라우저가 빠르게 *first-paint*를 하면서도 캐시를 최적화할 수 있도록, HTTP/2를 지원하는 서버/브라우저 콤비로 번들하지 않은 빌드를 제공하기를 권장합니다. 이러한 리소스의 전달은 `<link rel="preload">` 또는 [HTTP/2 Push](https://developers.google.com/web/fundamentals/performance/http2/#server-push)를 사용하여 효율적으로 시작 할 수 있습니다.

트리보는 `<link rel = "preload"/>`를 사용하여 미리 현재 경로의 코드 덩어리를 미리 로드하기로 했습니다. 이것은 *first-interactive-time*을 줄이는데 영향을 미칩니다. 왜냐하면 Webpack이 초기 번들들이 실행된 이후 현재 경로의 코드 덩어리를 서버에서 가져오려하면 이것은 이미 캐시에 있기 때문입니다. 이것으로 시간이 조금 줄어 들었고 *first-interactive*는 4.6 초에 일어났습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*Uhwf9VgUNDWtxV7Gp9NZkg.png)

Preload 의 유일한 단점은 크로스 브라우저로 구현되지 않았다는 것입니다. 그러나 Safari Tech Preview에는 링크 rel preload가 구현되어 있습니다. 그것이 올해 안착되었으면 좋겠습니다. 파이어폭스 역시 적용을 준비 하고 있습니다.

### HTML 스트리밍
> `renderToString()` 의 한 가지 어려움은 이것이 동기적으로 실행되며, 서버 사이드 렌더링에서 성능 병목 현상이 될 수 있다는 것입니다. 서버는 전체 HTML이 만들어 질 때까지 응답을 보내지 않습니다. 하지만 웹 서버가 콘텐츠를 스트리밍하면 브라우저는 전체 응답이 완료되기 전에 사용자를위한 페이지를 렌더링 할 수 있습니다. react-dom-stream 과 같은 프로젝트가 여기서 도움이 될 수 있습니다.

체감 성능을 개선하고 프로그레시브 렌더링을 앱에 도입하기 위해 트리보는 **HTML 스트리밍**을 고려했습니다 . 이들은 CSS와 javascript에서 초기 preload를 위해 link rel preload 를 담은 head 태그를 스트리밍합니다. 그런 다음 서버 사이드 렌더링을 수행하고 나머지를 브라우저로 보냅니다.

이것의 이점은 자원 다운로드가 초기에 시작되어 0.9초로 *first-paint*를 떨어 뜨리고 4.4초로 *first-interactive*를 떨어뜨리는 것입니다. 앱은 일관되게 4.9/5초 정도로 사용가능(interactive)했습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*6PgaKR-HCQctzQVE7dIRqg.png)

여기서 단점은 클라이언트와 서버 사이에 어느정도 긴 시간 연결을 열어 두었기 때문에 대기 시간이 길어지면 문제가 발생할 수 있다는 것입니다. HTML 스트리밍의 경우, 트리보는 `<head>`에 컨텐츠가있는 초기 코드 조각을 정의한 다음 메인 컨텐츠와 늦어도 되는 코드 조각을 정의했습니다. 이 모든 것들이 페이지에 삽입됩니다. 아래와 같이 말이죠.

```js
earlyChunk(route) {
  return `
    <!doctype html>
    <html lang="en">
      <head>
        <link rel="stylesheet" href="${assets.main.css}">
        <link rel="preload" as="script" href="${assets.webpackManifest.js}">
        <link rel="preload" as="script" href="${assets.vendor.js}">
        <link rel="preload" as="script" href="${assets.main.js}">
        ${!assets[route.name] ? '' : `<link rel="preload" as="script" href="${assets[route.name].js}">`}
      </head>`;
},
lateChunk(app, head, initialState) {
  return `
      <body>
        <div id="root">${app}</div>
        <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
        <script src="${assets.webpackManifest.js}"></script>
        <script src="${assets.vendor.js}"></script>
        <script src="${assets.main.js}"></script>
      </body>
    </html>
  `;
},
```
```js
const serverRenderedChunks = async (req, res, renderProps) => {
  const route = renderProps.routes[renderProps.routes.length - 1];
  const store = configureStore();
  //set the content type since you're streaming the response
  res.set('Content-Type', 'text/html');
  //flush the head with css & js resource tags first so the download starts immediately
  const earlyChunk = html.earlyChunk(route);
  res.write(earlyChunk);
  res.flush();
  //call & wait for api's response, set them into state
  await loadOnServer({ ...renderProps, store });
  //flush the rest of the body once app the server side rendered
  const lateChunk = html.lateChunk(
    renderToString(
      <Provider store={store} key="provider">
        <ReduxAsyncConnect {...renderProps} />
      </Provider>,
    ),
    Helmet.renderStatic(),
    store.getState(),
    route,
  );
  res.write(lateChunk);
  res.flush();
  //let client know the response has ended
  res.end();
};
```

사실상, 초기 코드 조각에서 모든 스크립트 태그는 `rel=preload` 문을가집니다. 늦어도 되는 코드 조각은 서버에서 랜더링 된 html이나 그외에 상태를 포함하는 어떤것들이 포함되게 됩니다.

### 중요 경로 CSS 인라이닝
> CSS 스타일 시트는 렌더링을 멈출 수 있습니다. 브라우저가 스타일 시트를 요청, 수신, 다운로드 및 구문 분석 할 때까지는 페이지가 비어있는 채로 방치될 수 있습니다. 브라우저가 처리해야하는 CSS의 양을 줄이고 페이지에서 인라인 (중요 경로 스타일)하여 HTTP 요청을 제거함으로써 페이지를 더 빨리 렌더링 할 수 있습니다.

트리보는 현재 경로에 대한 [중요 경로 CSS](https://jonassebastianohlsson.com/criticalpathcssgenerator/#what-is)를 인라이닝 하고 DOMContentLoaded에서 [loadCSS](https://github.com/filamentgroup/loadCSS)를 사용하여 CSS의 나머지 부분을 비동기적으로 로드 하도록 했습니다.

그것은 랜더링을 멈추는 주요 경로의 link 태그를 보다 적은 주요 CSS만 인라인하여 'first-paint-time'을 약 0.4초 향상시키는 효과를 얻었습니다.

```js
import assetsManifest from '../../build/client/assetsManifest.json';
//read the styles into an assets object during server startup
export const assets = Object.keys(assetsManifest)
  .reduce((o, entry) => ({
    ...o,
    [entry]: {
      ...assetsManifest[entry],
      styles: assetsManifest[entry].css
        ? fs.readFileSync(`build/client/css/${assetsManifest[entry].css.split('/').pop()}`, 'utf8') : undefined,
    },
  }), {});
export const scripts = {
  //loadCSS by filamentgroup
  loadCSS: 'var loadCSS=function(e,n,t){func...',
  loadRemainingCSS(route) {
    return Object.keys(assetsManifest)
      .filter((entry) => assetsManifest[entry].css && entry !== route.name && entry !== 'main')
      .reduce((s, entry) => `${s}loadCSS("${assetsManifest[entry].css}");`, this.loadCSS);
  },
};
```
```js
//use the assets object to inline styles into your lateChunk template generation logic during runtime
lateChunk(route) {
  return `
        <style>${assets.main.styles}</style>
        <style>${assets[route.name].styles}</style>
      </head>
      <body>
        <div id="root">${app}</div>
        <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
        <script src="${assets.webpackManifest.js}"></script>
        <script src="${assets.vendor.js}"></script>
        <script src="${assets.main.js}"></script>
        <script>${scripts.loadRemainingCSS(route)}</script>
      </body>
    </html>
  `;
},
```
```js
//replace ExtractTextPlugin with ExtractCssChunks from 'extract-css-chunks-webpack-plugin'
module: {
  rules: isProd ? [
    { test: /\.js$/, exclude: /node_modules/, use: ['babel-loader'] },
    { test: /\.css$/, loader: ExtractCssChunks.extract({ use: [{ loader: 'css-loader', options: { importLoaders: 1 } }, 'postcss-loader'] }) },
    //...
    
plugins: [
  new ExtractCssChunks('css/[name].[contenthash:8].css'),
  //this generates a css chunk alongside the js chunk for each dynamic import() call (route-split path in our case) for eg,
  //main.hash.js, main.hash.css
  //landing.hash.js, landing.hash.css
  //cities.hash.js, cities.hash.css

  //the landing.hash.css and cities.hash.css will contain the css rules for their respective chunks 
  //but will also contain shared rules between them like button, grid, typography css and so on
  //to extract these shared rules to the main.hash.css use the CommonsChunkPlugin
  //bonus: this also extracts the common js code shared between landing.hash.js and cities.hash.js into main.hash.js
  new webpack.optimize.CommonsChunkPlugin({
    children: true,
    minChunks: 2,
  }),

  //use the assets-webpack-plugin to get a manifest of all the generated files
  new AssetsPlugin({
    filename: 'assetsManifest.json',
    path: path.resolve('./build/client'),
    prettyPrint: true,
  }),
  //...
```

단점으로 다운로드 크기가 인라인 스타일로 더 커지고 javascript가 실행되기 전에 구문 분석하는 데 시간이 걸리면서 *first-interactive*까지의 시간이 4.6초가 조금 넘게 되었죠.

![image](https://cdn-images-1.medium.com/max/2000/1*pnXHVJYx4wnb5NogNcBcTg.png)

### 정적 자원을 오프라인 캐싱
> [Service Worker](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers)는 프로그래밍 가능한 네트워크 프록시로서 페이지의 네트워크 요청 처리 방법을 제어 할 수 있습니다.

트리보는 사용자 정의 오프라인 페이지뿐만 아니라 정적 자원의 Service Worker 캐싱에 대한 지원을 추가했습니다. 아래에서는 Service Worker 등록과 리소스 캐싱을 위해 [sw-precache-webpack-plugin](https://www.npmjs.com/package/sw-precache-webpack-plugin)을 어떻게 사용했는지 확인할 수 있습니다.

```js
// register the service worker after the onload event to prevent 
// bandwidth resource contention during the main and vendor js downloads
export const scripts = {
  serviceWorker:
    `"serviceWorker" in window.navigator && window.addEventListener("load", function() {
      window.navigator.serviceWorker.register("/serviceWorker.js")
        .then(function(r) {
          console.log("ServiceWorker registration successful with scope: ", r.scope)
        }).catch(function(e) {
          console.error("ServiceWorker registration failed: ", e)
        })
    });`,
};
```
```html
<script src="${assets.webpackManifest.js}"></script>
<script src="${assets.vendor.js}"></script>
<script src="${assets.main.js}"></script>
<script>${scripts.loadRemainingCSS(route)}</script>
//add the serviceWorker script to your html template
<script>${scripts.serviceWorker}</script>
```
```js
//serve it at the root level scope
app.use('/serviceWorker.js', express.static('build/client/serviceWorker.js'));
```
```js
new SWPrecacheWebpackPlugin({
  cacheId: 'app-name',
  filename: 'serviceWorker.js',
  staticFileGlobsIgnorePatterns: [/\.map$/, /manifest/i],
  dontCacheBustUrlsMatching: /./,
  minify: true,
}),
```

![image](https://cdn-images-1.medium.com/max/1000/0*TwNbHKi9HH60PKa7.)

CSS 및 JavaScript 번들과 같은 정적 자원 캐싱은 페이지가 매번 네트워크로 돌아 가지 않고 디스크 캐시에서로드 될 때 재 방문시 (거의) 즉시로드된다는 것을 의미합니다. 성실히 정의된 캐싱 헤더는 디스크 캐시 적중률에 비례하는 효과를 가질 수 있지만, 오프라인 지원을 제공하는 것은 결국 Service Worker입니다.

![image](https://cdn-images-1.medium.com/max/800/0*ISP4LE8o1LO-DbFI.)

Cache API를 사용하는 Service Worker를 사용하여 캐시된 javascript를 제공하면 ([JavaScript Start-up Performance](https://medium.com/reloading/javascript-start-up-performance-69200f43b201) 에서 다루었 듯) 스크립트를 V8의 코드 캐시에 초기 등록하는 좋은 효과가 있으므로, 재방문시 시작하는 데 약간의 시간 이득을 볼 수 있습니다.

### React에서 Preact로 전환
Preact는 React ES2015 API에 상응하는 3KB용량의 대안 라이브러리입니다. 이것은 React 호환 레이어를 통해 React 에코 시스템에서 동작하면서도 높은 성능을 제공하는 것을 목표로 합니다.

Preact는 React의 Synthetic Event와 PropType validation을 제거하여 작은 용량만을 가집니다. 여기에 더해:
* Virtual DOM을 직접 DOM에 diff
* for, class 같은 props 허용
* render에 props, state 전달
* 표준 브라우저 이벤트 사용
* 완전한 비동기 렌더링 지원
* 기본적으로 subtree invalidation

많은 PWA에서 Preact로 전환하면 JS 번들 크기가 작아지고 응용 프로그램의 초기 javascript 부팅 시간이 단축됩니다. Lyft, Uber 및 Housing.com과 같은 최근의 PWA 출시는 모두 production에서 Preact를 사용합니다.

**참고 : 작업은 React로 하면서도, Preact로 배포하고자 하나요? 이상적으로는 개발자, 시험 및 테스트 빌드에 preact 와 preact-compat을 사용해야합니다. 이렇게하면 초기에 호환성 버그를 발견 할 수 있습니다. 만약 Webpack production 빌드에서만 preact 와 preact-compat를 사용하고자 하는 경우(Enzyme을 사용하는 경우라던가) 서버에 배포하기 전에 모든 것이 제대로 작동하는지 철저히 테스트하십시오.**

트리보의 경우 React에서 Preact로의 전환은 vendor bundle 크기를 140kb에서 100kb까지 줄이는 효과가있었습니다. gzipped의 경우에 말이죠. 이것은 트리보가 대상으로 하는 모바일 하드웨어에서 *first-interactive time*을 4.6 초에서 3.9초로 줄였습니다.

![image](https://cdn-images-1.medium.com/max/2000/1*asckjwAnPWgEnH5UcAKd3w.png)

Webpack config에서 react의 alias로 preact-compat, react-dom의 alias로 preact-comat을 사용해보세요.

```js

resolve: {
  alias: {
    react: 'preact-compat',
    'react-dom': 'preact-compat',
  },
},
```

이 접근 방식의 단점은 Preact가 사용하고자하는 모든 종류의 React 생태계와 정확하게 작동하도록 몇 가지 해결 방법을 모아야한다는 것입니다.

React를 사용하려 한다면, 대부분(95%)의 경우 Preact를 사용할 수 있습니다. 나머지 5%정도는 아직 고려되지 않은 edge case를 해결하기 위해 버그를 신고해야 할 수도 있습니다.

*참고 : WebPageTest는 현재 인도에서 직접 실제 Moto G4를 테스트 할 수있는 방법을 제공하지 않으므로 "Mumbai - EC2 - Chrome - Emulated Motorola G (gen 4) - 3GSlow - Mobile"설정에서 성능 테스트를 수행했습니다. 이 내용을보고 싶다면 [여기](https://gist.github.com/addyosmani/d2fc259e1f1d19b64ae0fcbdfac025a2) 에서 찾을 수 있습니다.*

### 스켈레톤 스크린
> "스켈레톤 스크린은 기본적으로 정보가 점차로드되는 페이지의 빈 버전입니다." - “A skeleton screen is essentially a blank version of a page into which information is gradually loaded.”
~Luke Wroblewski

![image](https://cdn-images-1.medium.com/max/1000/1*sahnJCMruB6mmvjMwzDkUQ.png)

트리보는 preview enhanced components (각 컴포넌트의 스켈레톤 스크린같은)를 사용하여 골격 화면을 구현합니다. 이 접근법은 기본적으로 작은 구성 요소 (텍스트, 이미지 등)를 미리보기 버전으로 향상시켜 컴포넌트에 필요한 원본 데이터가 없으면 대신 컴포넌트의 미리보기 버전을 표시합니다.

예를 들어, 위의 목록 항목에서 호텔 이름, 도시 이름, 가격 등을 보면 `<Text />`와 같은 타이포그래피 구성 요소를 사용하여 구현됩니다. 두 개의 추가적인 프로퍼티들인 preview와 previewStyle이 그렇게 사용됩니다.

```js
<Text 
  preview={!hotel.name} 
  previewStyle={{width: 80%}}
>
  {hotel.name}
</Text>
```

기본적으로 `hotel.name`이 존재하지 않으면 컴포넌트는 배경을 previewStyle로 전달된 크기의 회색으로 변경하고 다른 스타일은 그대로 적용합니다. (previewStyle이 전달되지 않으면 너비는 기본적으로 100%가됩니다).

```css

.text {
  font-size: 1.2rem;
  color: var(--color-secondary);

  &--preview {
    opacity: 0.1;
    height: 13px;
    width: 100%;
    background: var(--color-secondary);
  }

  @media (--medium-screen) {
    font-size: 1.4rem;

    &--preview {
      height: 16px;
    }
  }
}
```
```js
import React, { PropTypes } from 'react';
import cn from 'classnames';

const Text = ({ 
  className, 
  tag, 
  preview, 
  previewStyle, 
  children, 
  ...props 
}) =>
  React.createElement(tag, {
    style: preview ? previewStyle : {},
    className: cn('text', {
      'text--preview': preview,
    }, className),
    ...props,
  }, children);

Text.propTypes = {
  className: PropTypes.string,
  tag: PropTypes.string.isRequired,
  preview: PropTypes.bool.isRequired,
  previewStyle: PropTypes.object,
  children: PropTypes.node,
};

Text.defaultProps = {
  tag: 'p',
  preview: false,
};

export default Text;
```

트레보는 미리보기 모드로 전환하는 로직이 실제로 표시된 데이터와 독립적이기 때문에 이러한 접근 방식을 선호합니다. "Incl. of all taxes" 부분을 살펴보면, 이는 정적 텍스트 일뿐이며 시작시 표시 될 수 있지만, API가 호출되는 동안 가격이 보이지 않으므로 사용자에게 혼란스러워 보일 수 있습니다.

그러므로 정적 텍스트 "Incl. of all taxes"가 프리뷰로 보일지 여부는 다른 UI와 함께 가격 데이터가 로드 되었는지를 기준으로 합니다.

```js
<Text preview={!price.sellingPrice}>
  Incl. of all taxes
</Text>
```

이렇게하면 가격이로드되는 동안 미리보기 UI가 표시되고 API가 성공하면 모든 데이터를 볼 수 있습니다.

### Webpack-bundle-analyzer
이 시점에서 트레보는 손쉽게 최적화 할 수 있는 것들이 무엇이 있는지 번들 분석을 수행하고자 했습니다.

**참고 : 모바일에서 React와 같은 라이브러리를 사용한다면, 가져오는 vendor libraries에 대해 부지런히 조사해야합니다. 그렇게하지 않으면 성능에 부정적인 영향을 미칠 수 있습니다. 경로가 필요한 것만로드하도록 vendor libraries를 더 잘 잘라보십시오.**

트레보는 각 경로들에 포함 된 모듈을 모니터링하고 번들의 크기를 추적하기 위해 webpack-bundle-analyzer 를 사용 했습니다. 또한 moment.js 로케일 정보를 제거하고 깊은 곳에 있는 dependency library를 재사용하는 등 번들 사이즈를 줄이기 위해 이 도구를 사용했습니다.

### webpack으로 moment.js 최적화하기
트레보는 날짜 처리를 위해 moment.js에 많이 의존합니다. moment.js를 가져 와서 Webpack과 함께 번들하면 번들은 모든 moment.js와 기본적으로 압축하여 ~61.95kb 로케일을 포함합니다. 이렇게하면 최종 공급 업체 번들 크기가 심각하게 커집니다.

![image](https://cdn-images-1.medium.com/max/1000/0*hCQTD69-U1v7tO8x.)

moment.js의 크기를 최적화하기 위해 사용할 수있는 webpack 플러그인 은 [두 가지](https://github.com/jmblog/how-to-optimize-momentjs-with-webpack)가 있습니다 : [IgnorePlugin](https://webpack.js.org/plugins/ignore-plugin/), [ContextReplacementPlugin](https://webpack.js.org/plugins/context-replacement-plugin/)

트레보는 로케일 정보가 필요 없기 때문에 IgnorePlugin으로 모든 로케일 파일을 제거하기로했습니다.

**new webpack.IgnorePlugin(/^\.\/locale$/, /moment$/)**

로케일이 제거되고, moment.js 압축한 번들 크기가 ~16.48kb로 떨어졌습니다.

![image](https://cdn-images-1.medium.com/max/800/0*ZjW0M4b_xhN_GFaE.)

moment.js 로케일을 제거하는 추가적인 효과로 가장 큰 개선점은 vendor 번들 크기가 ~179kb에서 ~119kb로 떨어진 것입니다. 첫 번째로드에서 제공해야하는 중요한 번들에서 작지 않은 60kb가 떨어졌습니다. 이 모든 것이 *first-interaction-time*을 크게 줄입니다. [여기](https://github.com/jmblog/how-to-optimize-momentjs-with-webpack)서 moment.js 최적화에 대해 더 자세히 읽어 보세요.

### 기존의 깊은 곳에 있는 dependencies 재사용
트레보는 초기에 "qs"모듈을 사용하여 쿼리 문자열 작업을 수행했습니다. 트레보는 webpack-bundle-analyzer를 사용하여 "react-router"에는 "history"모듈이 포함되어 있으며, 이 모듈에는 "query-string"모듈이 포함되어 있음을 찾아냈습니다.

![image](https://cdn-images-1.medium.com/max/800/0*8yOSbnWVyHeXltKM.)

동일한 작업을 수행하는 두 개의 다른 모듈이 있었기 때문에 "qs"를 "query-string"의 이 버전 (명시 적으로 설치하여)을 소스 코드로 바꾸면 번들에서 압축하여 2.72kb(qs 모듈 크기)가 줄어 듭니다.

트레보는 훌륭한 오픈 소스 시민입니다. 그들은 많은 오픈 소스 소프트웨어를 사용 해왔다죠. 그 답례로, 그들은 Webpack config 대부분을 오픈 소스로 공개했을 뿐 아니라, 그들이 production 환경에서 사용하고있는 많은 설정을 포함하는 boilerplate를 공개했습니다. 여기에서 둘러보세요 : https://github.com/lakshyaranganath/pwa

![image](https://cdn-images-1.medium.com/max/800/0*u6wzzX7XAxJFBQ0T.)

그들은 또한 공개한 오픈소스를 최신 정보로 유지하려고 노력했습니다. 그것들이 발전함에 따라 당신은 또 다른 PWA 구현의 참조로서 활용할 수 있습니다.

## 결론과 미래
트레보는 세상에 완벽한 응용 프로그램은 없다는 것을 알고 있기에, 사용자에게 제공되는 경험을 향상시키기 위해 많은 방법을 적극적으로 모색합니다. 그 중 일부는 다음과 같습니다.

### 이미지 lazy loading
몇몇 분들은 이미 웹 사이트 이미지 다운로드가 JS 다운로드와 대역폭을두고 경쟁하고 있다는 것을 network waterfall graph를 보고 파악했을 것입니다.

![image](https://cdn-images-1.medium.com/max/2000/0*a_0WeA_JrALu8-lV.)

이미지 다운로드는 브라우저가 img 태그를 파싱하자마자 트리거되므로 JS 다운로드 중에 대역폭을 공유합니다. 간단한 해결 방법은 이미지가 사용자의 뷰포트에 들어올 때만 이미지를 lazy load하는 것으로, *time to interactive*시간 크게 개선 될 것입니다.

Lighthouse는 오프 스크린 이미지 감사에서 이러한 문제를 잘 찾아줍니다.

![image](https://cdn-images-1.medium.com/max/800/1*fbZP4KSAzZdUD6_q1WnO1Q.png)

### Dual Importing
트레보는 또한 나머지 부분들의 CSS(critical CSS를 인라인 하고 남은)를 비동기로 로드하지만, 앱이 성장함에 따라 장기적으로는 사용자에게 노출되지도 않는다는 것을 알아챘습니다. 더 많은 기능과 경로는 더 많은 CSS를 필요로 하고, 그 모두를 다운로드하면 대역폭을 많이 소비하고 낭비하게됩니다.

[LoadCSS](https://github.com/filamentgroup/loadCSS)와 [babel-plugin-dual-import](https://github.com/faceyspacey/babel-plugin-dual-import)가 수반되는 결합방식으로, 
CSS 덩어리를 병렬로 다운로드 하기 위해, js덩어리 별로 `import(‘chunkpath’)` 호출에서 커스텀한 `importCss('chunkname')`를 명시적으로 호출합니다.

```js
import assetsManifest from '../../build/client/assetsManifest.json';

lateChunk(app, head, initialState, route) {
    return `
          <style>${assets.main.styles}</style>
          // inline the current route's css and assign an id to it
          ${!assets[route.name] ? '' : `<style id="${route.name}.css">${assets[route.name].styles}</style>`}
        </head>
        <body>
          <div id="root">${app}</div>
          <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
          <script>window.__ASSETS_MANIFEST__ = ${JSON.stringify(assetsManifest)}</script>
          <script src="${assets.webpackManifest.js}"></script>
          <script src="${assets.vendor.js}"></script>
          <script src="${assets.main.js}"></script>
        </body>
      </html>`;
  },
```
```js
export default (chunkName) => {
  if (!__BROWSER__) {
    return Promise.resolve();
  } else if (!(chunkName in window.__ASSETS_MANIFEST__)) {
    return Promise.reject(`chunk not found: ${chunkName}`);
  } else if (!window.__ASSETS_MANIFEST__[chunkName].css) {
    return Promise.resolve(`chunk css does not exist: ${chunkName}`);
  } else if (document.getElementById(`${chunkName}.css`)) {
    return Promise.resolve(`css chunk already loaded: ${chunkName}`);
  }

  const head = document.getElementsByTagName('head')[0];
  const link = document.createElement('link');
  link.href = window.__ASSETS_MANIFEST__[chunkName].css;
  link.id = `${chunkName}.css`;
  link.rel = 'stylesheet';

  return new Promise((resolve, reject) => {
    let timeout;

    link.onload = () => {
      link.onload = null;
      link.onerror = null;
      clearTimeout(timeout);
      resolve(`css chunk loaded: ${chunkName}`);
    };

    link.onerror = () => {
      link.onload = null;
      link.onerror = null;
      clearTimeout(timeout);
      reject(new Error(`could not load css chunk: ${chunkName}`));
    };

    timeout = setTimeout(link.onerror, 30000);
    head.appendChild(link);
  });
};
```
```jsx
<IndexRoute
  name="landing"
  getComponent={(_, cb) => {
    Promise.all([
      import('./views/LandingPage/LandingPage' /* webpackChunkName: 'landing' */),
      importCss('landing'),
    ]).then(([module]) => cb(null, module.default));
  }}
/>

<Route
  name="search"
  path="/search/"
  getComponent={(_, cb) => {
    Promise.all([
      import('./views/SearchResultsPage/SearchResultsPage' /* webpackChunkName: 'search' */),
      importCss('search'),
    ]).then(([module]) => cb(null, module.default));
  }}
/>
```
이 새로운 접근 방식을 사용하면, 모든 CSS가 DOMContentLoaded에 다운로드되는 이전 접근 방식과 달리 두 개의 병렬 비동기 요청(JS요청 하나, CSS요청 하나)가 경로가 바뀔때 발생합니다. 사용자가 경로에 방문할 때 꼭 필요한 CSS만 다운로드하기 때문에 이것은 더욱 성공적일 수 있습니다.

### A/B 테스트
트레보는 서버와 클라이언트 랜더링 동안 사용자 필요에 따라 변형된 것을 다운로드 시켜주기 위해 서버 사이드 랜더링과 코드 자르기에서 AB테스트 접근법을 구현하고 있습니다. (트리보는 그들이 이것에 어떻게 대처했는지에 대한 블로그 게시물을 후속 조치 할 것입니다).

### Eager Loading
트레보는 중요한 리소스 다운로드에 대한 대역폭 경합을 피하기 위해 초기 페이지로드시 앱의 모든 분할 된 덩어리를 언제나 로드하지 않고자 합니다. 또한 Service Worker로 캐싱하지 않아 재 방문시 발생하는 대역폭은, 특별히 모바일 사용자에게 귀중한 대역폭의 낭비입니다. 만약 Consistently Interactive와 같은 메트릭에서 트래보가 얼마나 잘 수행하고 있는지 살펴 본다면 여전히 개선의 여지가 많이 있습니다.

![image](https://cdn-images-1.medium.com/max/1000/1*jSAh4rt_B2qhJsKfYMfuBA.png)

이것은 그들이 개선을 위해 실험하고있는 영역입니다. 하나의 예는 버튼의 잔물결 애니메이션 동안 다음 경로의 코드 덩어리를 eager load하는 것 입니다. Treebo를 클릭하면 webpack [dynamic import()](https://webpack.js.org/guides/code-splitting/#dynamic-imports)를 호출하여 다음 경로의 코드 덩어리 항목을 만들고 setTimeout을 사용하여 경로 전환을 지연합니다. 그들은 또한 다음 경로의 코드 덩어리가 느린 3g 네트워크에서 주어진 400ms 타임 아웃 내에 다운로드하기에 충분히 작게 만들려 합니다.

### 마치며
이 글을 쓰는 동안 재미 있었어요. 물론 더 많은 일을 해야하지만, 트래보의 성능개선 이야기가 여러분께 재미있었으면 좋겠네요. :) 트위터에서 @addyosmani 와 @\_\_lakshya(언더스코어 2개 맞아요)로 우리를 찾을 수 있습니다. 여러분의 생각을 들려주세요.