## Weekly Magazine
* [Javascript Weekly] [Issue 370 — February 2, 2018](http://javascriptweekly.com/issues/370)
* [FrontEnd Focus] [Issue 325 — February 1, 2018](http://frontendfocus.co/issues/325)
* [Node Weekly] [Issue 222 — February 1, 201](http://nodeweekly.com/issues/222)

## Weekly Pick!
> 원문 : https://medium.com/@baphemot/understanding-cors-18ad6b478e2b

# CORS 이해하기

![동작은 하지만, 이렇게 하면 안 된다.](https://cdn-images-1.medium.com/max/1600/1*AAtbKMYYz5wgxed7Tu6tzw.png)

AJAX 요청을 사용해본 적이 있다면 아마도 다음과 같은 에러를 브라우저 콘솔에서 자주 봤을 것이다.

![Failed to load https://example.com/: No ‘Access-Control-Allow-Origin’ header is present on the requested resource. Origin ‘https://anfo.pl' is therefore not allowed access. If an opaque response serves your needs, set the request’s mode to ‘no-cors’ to fetch the resource with CORS disabled.](https://cdn-images-1.medium.com/max/1600/1*U2MpZQXPI-RW2JASIoeaFQ.png)

이 메시지가 보이면 응답은 실패했지만, 네트워크 탭에서 반환된 데이터는 확인할 수 있다는 것을 의미한다. 왜 이런 일이 일어날까?


## 교차 출처간 자원 공유 : Cross-Origin Resource Sharing (CORS)

앞서 지켜본 증상은 브라우저의 CORS 구현 때문에 발생한 것이다.

CORS가 표준화되기 전에는 보안상의 문제 때문에 도메인이 다른 서로 다른 종단의 API를 호출할 방법이 없었다. 이것은 동일 출처 정책으로 인해 막혀있었다(아직 막혀있는 경우도 있다).

**CORS는 사용자를 대신하여 요청을 허용하고, 악의적인 JS에 의해 만들어진 요청을 차단하고 HTTP 요청을 할 때마다 실행되도록 하는 메커니즘이다.**

다른 도메인 (ex. [example.com](example.com) 에서 [api.com](api.com) 호출)
다른 하위 도메인 (ex. [example.com](example.com) 에서 [api.example.com](api.example.com) 호출)
다른 포트 (ex. [example.com](example.com) 에서 [example.com:3001](example.com:3001) 호출)
다른 프로토콜 (ex. [http://example.com](http://example.com) 에서 [https://example.com](https://example.com) 호출)

이 메커니즘은 다양한 웹사이트들에 심어진 공격을 예방하고(ex. Google Ads에 보여지는 광고 등), 당신이 로그인된 경우에 www.yourbank.com 로 당신의 신분 정보로 거래 AJAX 요청을 보낼 수 있도록 해준다.

서버가 `GET`이나 `POST` 요청 응답으로 특정 헤더들을 "simple"(역- [CORS에 안전하다고 기록된 응답 헤더](https://developer.mozilla.org/en-US/docs/Glossary/Simple_header))로 응답하지 않은 경우, 요청을 보내고 결과를 받을 수는 있지만 브라우저는 JavaScript에서 그 응답에 접근하지 못하게 할 것이다.

만약 브라우저가 "non simple" 요청을 보내려고 하면 (ex. 쿠키를 포함하거나, `Content-type`이 `application/x-ww-form-urlencoded`, `multipart/form-data` or `text-plain`인 요청의 경우) **사전 전달**(preflight)로 메커니즘이 호출되고 `OPTIONS` 요청이 서버로 보내지게 된다.

"non simple" 요청의 보편적인 예제는 요청에 쿠키나 사용자 정의 헤더들을 추가하는 것이다. 만약 브라우저가 이런 요청들을 보낸 뒤에 서버가 적절히 응답하지 않으면 사전 전달 요청만 보내며(추가된 헤더들 없이) 실제 브라우저의 HTTP 요청은 보내지 않는다.

## Access-Control-Allow-뭐?
CORS는 몇 가지 HTTP 헤더들을 응답이나 요청 모두에 사용한다. 하지만 어떻게 동작하는지 알기 전에 이해해야 할 것이 있다.

### Access-Control-Allow-Origin

**이 헤더는 서버로부터 받은 것을 의미하며, 어떤 클라이언트 도메인에서 이 서버의 자원에 접근할 수 있는지를 가리킨다. 여기에 올 수 있는 값들은 다음과 같다.**

- `*` — 모든 도메인의 접근을 허용한다.
- 유효한 도메인 이름 (ex. https://example.com)

만약 클라이언트가 인증 헤더를 전달해야 한다면 (ex. 쿠키) 이 값은 `*`**이 올 수 없다!** 반드시 유효한 도메인 이름이어야 한다.


### Access-Control-Allow-Credentials

이 헤더는 서버가 쿠키를 통한 인증을 지원하는 경우에만 응답에 있어야 한다. 유효한 값은 `true` 뿐이다.


### Access-Control-Allow-Headers
서버가 지원할 요청 헤더 값들의 쉼표로 구분된 목록을 받을 수 있다. 사용자 정의 헤더를 사용하는 경우(ex. `x-authentication-token`) 반드시 `OPTION` 요청에 `Access-Control-Allow` 헤더 응답에서 이 헤더를 반환해야 한다. 그렇지 않은 경우 요청은 차단된다.

### Access-Control-Expose-Headers
마찬가지로, 이 응답은 호출에 대한 실제 응답에 존재할 헤더 목록을 포함해야 하며 클라이언트가 그것들을 사용해야 한다. 이 응답에 없는 다른 헤더들은 차단된다.

### Access-Control-Allow-Methods
서버가 지원하는 HTTP 요청 타입(ex. `GET`, `POST`)의 쉼표로 구분된 목록이다.

### Origin
이 헤더는 클라이언트가 보내는 요청의 일부이며, 응용 프로그램이 시작된 도메인을 포함한다. 브라우저는 보안상의 이유로 이 값을 덮어쓸 수 없다.

## CORS "에러"는 어떻게 고칠까?

알다시피 CORS의 동작은 에러가 아니다. 이것은 여러분, 사용자, 여러분이 호출하는 사이트들을 의도한 대로 동작하도록 지켜주는 메커니즘이다.

가끔 클라이언트의 구현이 잘못되어 올바른 헤더가 빠지는 경우가 있다(ex. API 키 등의 인증 데이터 누락).

**다음은 여러분에게 닥친 시나리오에 의한 "에러를 수정하는" 몇 가지 해결책이다.**

### A - 나는 프론트엔드를 개발하고 있고 백엔드를 수정할 수 있거나, 백엔드 개발자를 알고 있다.

이 시나리오가 최고의 시나리오이다. 여러분이 호출하는 서버에서 올바른 CORS 응답을 주도록 구현할 수 있다. 만약 API가 node를 위한 `express`를 사용한다면 간단한 [cors](https://github.com/expressjs/cors) 패키지들을 사용할 수도 있다. 웹 사이트에 충분한 보안이 필요하다면 `Access-Control-Allow-Origin` 헤더로 화이트 리스트를 사용하는 것을 추천한다.

### B - 나는 프론트엔드를 개발하고 있지만 지금 당장은 백엔드를 수정할 수 없어서 임시방편이 필요하다.

이 시나리오는 두 번째로 좋은 시나리오다. 하지만 시간적 제약이 있다. 임시로 이 문제를 해결하기 위해서는 브라우저가 CORS 메커니즘을 무시하도록 만들어야 한다. 예를 들어 [ACAO](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) Chrome 확장을 사용하거나, 다음의 플래그를 사용해서 Chrome에서 이를 완전히 무시하도록 설정해야 한다.

```
chrome --disable-web-security --user-data-dir
```

**중요** 이 플래그는 브라우저 세션이 종료되기 전까지 **모든** CORS 메커니즘을 무시한다는 것을 기억해라. 주의해서 사용해야 한다.

다른 대안은 [devServer.proxy](https://webpack.js.org/configuration/dev-server/#devserver-proxy) 나(여러분의 앱이 webpack을 통해 제공될 때를 가정) [https://cors-anywhere.herokuapp.com/](https://cors-anywhere.herokuapp.com/) 와 같은 CORS-as-a-service 솔루션을 사용하는 것이다.

### C - 나는 프론트엔드를 개발하고 있고 백엔드는 절대 수정하지 않을 것이다.

좋다. 이제 점점 복잡해지기 시작한다. 먼저 여러분은 **왜** 서버가 올바른 헤더를 보내주지 못하는지 분명히 해야 한다.

서드파티 애플리케이션이 그들의 API로 접근해서 인가? 그들의 API는 브라우저가 아닌 서버 측 애플리케이션이 사용하도록 고안된 것은 아닌가? 인증 토큰을 대충 URL로 보내지 않았는가?

그런데도 브라우저에서 그 데이터들에 접근이 필요하다고 생각된다면, 브라우저 애플리케이션과 API 사이에 여러분의 proxy를 작성해야 한다. 이는 `해결책 B`에서 한 것과 비슷하다.

![proxy를 가운데에 추가하기](https://cdn-images-1.medium.com/max/1600/1*5ceGGBjNyh3qIlnSB0hDlw.png)

프락시와 클라이언트간 CORS를 제대로 지원하는 한, 애플리케이션과 같은 도메인에서 실행될 필요가 없다. 프락시와 API 간의 통신은 CORS를 지원하지 않아도 된다.

직접 여러분의 플랫폼에 프락시를 작성하거나, 이미 준비된 [https://www.npmjs.com/package/cors-anywhere](https://www.npmjs.com/package/cors-anywhere) 같은 솔루션을 사용해도 된다.

만약 여러분이 신용 정보를 지원할 때, 이와 같은 해결은 보안 위협을 초래한다는 것을 명심해야 한다.

## CORS에 대한 자세한 정보

CORS에 대한 자세한 정보를 배우고 싶다면, 자세한 사항은 [MDN 사설](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)에서 확인하면 된다.

