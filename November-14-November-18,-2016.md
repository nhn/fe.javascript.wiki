## Weekly Magazine
* [Javascript Weekly] [Issue 310 — November 17, 2016](http://javascriptweekly.com/issues/310)
* [FrontEnd Focus] [Issue 266 — November 15, 2016](http://frontendfocus.co/issues/266)
* [Node Weekly] [Issue 164 — November 17, 2016](http://nodeweekly.com/issues/164)

## Weekly Pick!
> 원글: https://www.sitepoint.com/logging-errors-client-side-apps/?utm_source=javascriptweekly&utm_medium=email

## 클라이언트측 애플리케이션의 에러 로깅

![](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2016/11/1478355018LOGB-01.png)

개발하는 동안이든 출시된 후에든 로깅(logging)은 소프트웨어 애플리케이션의 중요한 부분이다.

서버에서 작업할 때에는 언어 선택이나 광범위한 저장 메커니즘 그리고 결과 로그 작업에 사용할 수 있는 각종 도구와 상관없이 사용할 수 있는 라이브러리가 수백 가지나 된다.
그러나 클라이언트측 애플리케이션의 경우 로깅은 종종 간과되는 항목이며 사용자에게 열려있는 옵션은 제한되어 있다.
이 아티클에서는 클라이언트측 애플리케이션, 특히 자바스크립트를 많이 사용하는 단일 페이지 애플리케이션(SPA)에서 로깅을 구현할 수 있는 몇 가지 방법을 살펴보고자 한다.


### 콘솔(`console`)
아마도 로그 에러와 메시지를 얻는 가장 일반적이고 분명한 방법은 콘솔을 사용하는 것이다.
원시적인 해결책으로 보일 수도 있지만, 개발하는 동안의 디버깅을 하기 위한 중요한 도구라는 것은 의심할 여지가 없으므로 로깅을 시작하기에는 좋은 방법이 아닐까 한다.

콘솔 구현이 항상 일관되지는 않지만(특히 IE의 경우) 일반적으로 4가지 주요한 메서드는 사용할 수 있다.

```javascript
console.log();
console.info();
console.warn();
console.error();
```

이 네 가지 메서드 각각의 출력은 미묘하게 다르며, 대부분의 웹 콘솔 구현(예: 개발 도구)을 통해 사용된 메서드에 따라 메시지를 필터링할 수 있다.
즉, 위의 메서드들은 로깅 레벨(level)을 말한다.

브라우저 간의 차이점을 줄이기 위해 [폴 아이리쉬(Paul Irish)가 만든](https://www.paulirish.com/2009/log-a-lightweight-wrapper-for-consolelog/) 래퍼(wrapper) 함수를 사용할 수 있다.
WHATWG는 [콘솔 API를 표준화](https://console.spec.whatwg.org/)하려고 시도하고 있지만, 스펙은 아직 초기 단계에 있으며 일정 얼마 동안은 구현되지 않을 것이다.

> 팁: 코드에 console.log()문이 흩어져있을 경우, Grunt에서는 grunt-remove-logging나 grunt-strip를 Gulp에서는 gulp-strip-debug와 같은 도구를 사용하면 애플리케이션을 프로덕션 환경으로 옮길 때 유용하다.


#### 향상된 콘솔
콘솔을 강력하게 사용할 수 있는 몇 가지 라이브러리가 있다.


##### Logdown
[Logdown](https://github.com/caiogondim/logdown.js)은 콘솔에 몇 가지 향상된 기능을 제공하는 작은 라이브러리다. 여기서 [데모](https://caiogondim.github.io/logdown.js/)를 찾을 수 있다.
Logdown을 통해 인스턴스 생성 시 접두사를 지정할 수 있는데 이를 이용해 로그 메시지를 분리할 수 있다.

```javascript
var uiLogger = new Logdown({prefix: 'MyApp:UI'});
var networkServiceLogger = new Logdown({prefix: 'MyApp:Network'});
```

그런 다음 접두사로 로거를 활성화 또는 비활성화 할 수 있다.

```javascript
Logdown.disable('MyApp:UI');
Logdown.enable('MyApp:Network');
Logdown.disable('MyApp:*'); // wildcards are supported, too
```

로거를 비활성화하면 동작하지 않는다.

하나 이상의 로거를 설치했다면  `log()`, `warn()`, `info()` 및 `error()` 메서드를 사용하여 메시지를 로깅 할 수 있다.
```javascript
var logger = new Logdown();
logger.log('Page changed');
logger.warn('XYZ has been deprecated in favour of 123');
logger.info('Informational message here');
logger.error('Server API not available!');
```

Logdown은 마크다운(markdown)도 지원한다.
```javascript
var logger = new Logdown({markdown: true}); // Technically "markdown: true" isn't required; it's enabled by default
logger.warn('_XYZ_ has been *deprecated* in favour of _123_');
```

##### console.message

[console.message](https://github.com/astoilkov/console.message)는 콘솔 출력을 아름답게 꾸며주는 또 다른 라이브러리다.


다음은 몇 가지 기능을 보여주는 짧은 애니메이션이다.
![console.message](https://camo.githubusercontent.com/30959b6ce07e5e1d86f135555b2f2f8b9be2194c/68747470733a2f2f646c2e64726f70626f7875736572636f6e74656e742e636f6d2f752f343237373630332f636f6e736f6c652e6d6573736167652f6a73626c6f636b732d6578616d706c652e676966)

필수적으로 라이브러리는 텍스트 서식 지정, 메시지 그룹화 및 축소, 상호작용하는 DOM 엘리먼트나 객체 전송 그리고 심지어 이미지를 인클루드 하는 기능 등으로 연결 가능한 인터페이스를 제공한다.

#### 콘솔의 한계

콘솔은 애플리케이션을 빌드하거나 눈앞에 열려있는 동안은 매우 훌륭하지만, 사용자가 브라우저의 웹 콘솔을 열지 않는 한 결과를 볼 수 없다.

우리가 대신 할 수 있는 일은 에러(또는 개발 중의 디버그 메시지)를 서버 어딘가에 보내 원격으로 접근 할 수 있게 하는 것이다.


### 기타 고려해야 할 사항

사용 가능한 설루션을 살펴보았으니 이제 몇 가지 추가적인 고려사항을 살펴보겠다.

#### 전역 에러 캡처(Capturing)

적어도 처리되지 않는 예외는 캡처하고 로깅 할 가치가 있다. `window.onerror`사용해 이를 수행할 수 있다. 다음은 정말 간단한 예제다.

```javascript
window.onerror = function(message, file, line) {
  console.log('An error occured at line ' + line + ' of ' + file + ': ' + message);
};
```

#### 스택 트래이스(Stack traces)
[스택 트래이스](https://en.wikipedia.org/wiki/Stack_trace)는 에러 발생시 추가적인 레벨의 세부 정보를 제공하므로 개발시 사용할 수 있다.
스택 트래이스를 만드는데 도움이 되는 몇가지 라이브러리가 있다.

##### Tracekit
[Tracekit](https://github.com/csnover/TraceKit)을 사용하면 예외에 스택 트래이스를 포함 시킬 수 있으며 구독(`subscribe`)을 통해 무언가 수행할 수 있다.

코드는 다음과 같다.

```javascript
TraceKit.report.subscribe(function yourLogger(errorReport) {
  //send via ajax to server, or use console.error in development
  //to get you started see: https://gist.github.com/4491219
});
```

개발 중인 애플리케이션에서는 다음과 같이 사용할 수 있다.

```javascript
try {
  /*
   * your application code here
   *
   */
  throw new Error('oops');
} catch (e) {
  TraceKit.report(e); //error with stack trace gets normalized and sent to subscriber
}
```

##### stacktrace.js

[stacktrace.js](https://www.stacktracejs.com/)는 제공하는 문서에 따르면 "모든 웹 브라우저에서 스택 트래이스를 얻기 위한 프레임워크에 독립적이고 최소화된 라이브러리"라고 소개하고 있다.

stacktrace.js는 에러 핸들러에서 로깅 기능에 스택 트래이스를 추가하는데 사용할 수 있는 `printStackTrace()`라는 메서드를 제공한다. 예를 들면 다음과 같이 서버측 로거를 개선할 수 있다.

```javascript
function log(data, level) {
  $.post(
    'https://your-app.com/api/logger',
    {
      context     :   navigator.userAgent,
      level       :   level || 'error',
      data         :   data,
      stack_trace :    printStackTrace()
    }
  );
}
```

### 서버에 클라이언트측 에러 로깅하기

로그 항목을 서버로 보내는 것은 다음과 같은 많은 장점이 있다.

1. 물리적으로 컴퓨터에 있지 않아도 애플리케이션에서 로그 항목을 캡처 할 수 있다.(프로덕션 환경에서 완벽함)
2. 잠재적으로 동일한 도구를 사용해 동일한 위치에서 서버측과 클라이언트측 로그를 관리할 수 있다.
3. 알림을 설정할 수 있다 (예: 치명적인 에러가 발생하는 경우 Slack 알림 또는 SMS)
4. 콘솔을 사용할 수 없거나 보기 어려울 경우(예 모바일 웹 뷰를 사용할 때) 상황을 보다 쉽게 파악할 수 있다.

이제 이 방법에 대한 몇 가지 접근법을 살펴보겠다.

#### 서버측 로거 다듬기

경우에 따라 가장 간단한 해결책은 서버측 로깅 메커니즘을 사용하는 것이다.

다음은 jQuery를 사용하는 클라이언트 파트의 아주 작은 예제다.

```javascript
function log(data, level) {
  $.post(
    'https://your-app.com/api/logger',
    {
      context   :   navigator.userAgent,
      level     :   level || 'error',
      data       :   data
    }
  );
}
```

몇가지 사용 예

```javascript
try {
  // some function
} catch (e) {
  log({
    error : e.message
  });
}
```

```javascript
log('Informational message here', 'info');
```

이를 염두에 두고, 이 예제와 함께 제공되는 매우 기본적인 서버측 컴포넌트는 Node.js의 Express와 [Winston](https://www.npmjs.com/package/winston) 로깅 라이브러리로 만들어졌다.

```javascript
/**
 * Load the dependencies
 */
var express = require( 'express' );
var bodyParser = require('body-parser');
var winston = require( 'winston' );

/**
 * Create the Express app
 */
var app = express();

app.use(bodyParser.urlencoded({ extended: true }));

/**
 * Instantiate the logger
 */
var logger = new ( winston.Logger )({
  transports: [
    new ( winston.transports.Console )(
      {
        level: 'error'
      }
    ),
    new ( winston.transports.DailyRotateFile )(
      {
        filename: 'logs/client.log',
        datePattern: '.yyyy-MM-dd'
      }
    )
  ]
});

app.post ('/api/logger', function( req, res, next ) {

  logger.log(
    req.body.level || 'error',
    'Client: ' + req.body.data
  );

  return res.send( 'OK' );

});

var server = app.listen( 8080, function() {
  console.log( 'Listening on port %d', server.address().port );
});
```

사실 단순화된 로거에는 몇 가지 근본적인 제약 사항이 있다.

1. 대부분의 로깅 메커니즘을 사용하면 최소한의 로깅 레벨로만 구성하여 특정 항목을 필터링할 수 있다.
2. 로그 항목이 즉시 전송되므로 서버측 컴포넌트가 과부하 될 수 있다.

두 번째 문제를 해결하는 더 좋은 방법은 로그 항목을 버퍼링 하여 일괄 처리로 전송하는 것이다.
일반적인 접근 방법은 `localStorage`를 사용하여 로그 항목을 저장 한 다음 특정 간격(보류 중인 항목 수가 일정한 임계 값에 도달하거나 사용자가 `window.onbeforeunload` 이벤트를 사용하여 창을 닫거나 애플리케이션에서 벗어날 때)으로 전송하는 것이다.

이러한 문제를 해결하기 위해 JS 애플리케이션에서 로깅 할 수 있는 이미 만들어진 설루션을 살펴보겠다.

#### log4javascript

[log4javascript](http://log4javascript.org/)는 [PHP로도 포팅](http://logging.apache.org/log4php/)되어 있고 서버측 개발자라면 이미 익숙할 수도 있는 자바 로깅 프레임워크인 아주 흔한 [log4j](http://logging.apache.org/log4j/2.x/)를 기반으로 한다.

log4javascript는 로깅 메서드 중 하나를 호출할 때 어떤 일이 발생할지를 결정하는 [appenders](http://log4javascript.org/docs/manual.html#appenders)라는 개념을 사용한다.
대부분의 최신 브라우저에서 제공하는 개발도구를 사용하면 기본값인 `PopUpAppender`는 거의 사용할 일이 없을 것이다.

아마도 로그 항목을 다시 서버로 전송하는데 사용할 수 있는 [`AjaxAppender`](http://log4javascript.org/docs/manual.html#ajaxappender)가 더 유용할 것이다.

`setBatchSize()`를 이용해 확정한 시간에 `setTimed()`을 사용한 일정 간격이거나 setSendAllOnUnload()를 사용해 창을 언로드 할 때 항목을 일괄 적으로 보낼 수 있도록 AjaxAppender를 구성 할 수 있다.

Log4javascript는 [Sourceforge](https://sourceforge.net/projects/log4javascript/)에서 다운로드 할 수 있으며, 유사한 Log4js는 [Github](http://stritti.github.io/log4js/)에서 이용할 수 있다. [Quickstart](http://log4javascript.org/docs/quickstart.html) 참조하여 빠르게 시작할 수 있다.

다음은 그 예제다.

```javascript
var log = log4javascript.getLogger();
var ajaxAppender = new log4javascript.AjaxAppender('http://example.com/api/logger');
ajaxAppender.setThreshold(log4javascript.Level.ERROR);
ajaxAppender.setBatchSize(10); // send in batches of 10
ajaxAppender.setSendAllOnUnload(); // send all remaining messages on window.beforeunload()
log.addAppender(ajaxAppender);
```

또한 특정 간격으로 메시지를 보내려면 다음을 수행하면 된다.

```javascript
ajaxAppender.setTimed(true);
ajaxAppender.setTimerInterval(10000); // send every 10 seconds (unit is milliseconds)
```

#### 기타 라이브러리들

프로젝트에서 jQuery를 사용하는 경우 [jquery.logger](https://github.com/Viximo/jquery-logger)에서 Ajax를 통해 로그를 확인할 수 지만 일괄처리는 지원하지 않는다.
jquery.logger는 백엔드 모듈인 Airbrake(https://airbrake.io/)를 플러그인으로 통합하여 사용할 수 있다.


[loglevel](https://github.com/pimterry/loglevel)은 별도의 [serverEnd](https://github.com/artemyarulin/loglevel-serverSend) 플러인을 통해 Ajax를 지원하는 가볍고 확장 가능한 JS기반 로깅 프레임워크다.

### 일괄처리 호환 로거

다음은 일괄적으로 메시지를 보내는 로거의 간단한 개념 증명이다. ES6 바닐라 자바스크립트를 사용해 작성되었다.

```javascript
"use strict";
class Logger {

  // Log levels as per https://tools.ietf.org/html/rfc5424
  static get ERROR()  { return 3; }
  static get WARN()   { return 4; }
  static get INFO()   { return 6; }
  static get DEBUG()  { return 7; }

  constructor(options) {

    if ( !options || typeof options !== 'object' ) {
      throw new Error('options are required, and must be an object');
    }

    if (!options.url) {
      throw new Error('options must include a url property');
    }

    this.url         =   options.url;
    this.headers     =   options.headers || [ { 'Content-Type' : 'application/json' } ];
    this.level       =   options.level || Logger.ERROR;
    this.batch_size =   options.batch_size || 10;
    this.messages   =   [];

  }

  send(messages) {
    var xhr = new XMLHttpRequest();
    xhr.open('POST', this.url, true);

    this.headers.forEach(function(header){
      xhr.setRequestHeader(
        Object.keys(header)[0],
        header[Object.keys(header)[0]]
      );
    });

    var data = JSON.stringify({
      context   :   navigator.userAgent,
      messages  :   messages
    });
    xhr.send(data);
  }

  log(level, message) {
    if (level <= this.level) {
      this.messages.push({
        level : level,
        message : message
      });
      if (this.messages.length >= this.batch_size) {
        this.send(this.messages.splice(0, this.batch_size));
      }
    }
  }

  error(message) {
    this.log(Logger.ERROR, message);
  }

  warn(message) {
    this.log(Logger.WARN, message);
  }

  info(message) {
    this.log(Logger.INFO, message);
  }

  debug(message) {
    this.log(Logger.DEBUG, message);
  }

}
```

사용방법은 간단하다.

```javascript
var logger = new Logger({
  url : 'http://example.com/api/batch-logger',
  batch_size : 5,
  level : Logger.INFO
});

logger.debug('This is a debug message'); // No effect
logger.info('This is an info message');
logger.warn('This is a warning');
logger.error('This is an error message');
logger.log(Logger.WARN, 'This is a warning');
```

### 자체 호스팅 서버 기반 옵션

#### Errbit

[Errbit](https://github.com/errbit/errbit)은 오픈소스이며 에러 캡처를 위한 자체 호스트 설루션이다. 이는 루비(Ruby)로 개발되었고 저장소로는 MongoDB를 사용했다.

Errbit을 빨리 돌려보고 싶다면 [Chef cookbook](https://github.com/millisami/chef-errbit)이나 [Dockerfile](https://github.com/yosssi/docker-errbit)을 사용할 수 있다.
또한 시도해 볼 수 있는 [온라인 데모](http://errbit-demo.herokuapp.com/users/sign_in)도 있다.
> 온라인 데모에 로그인하려면 메일 주소 "demo@errbit-demo.herokuapp.com"과 암호 "password"를 사용해야 한다.

### SaaS 서버 기반 옵션

[Loggly](https://www.loggly.com/), [track.js](https://trackjs.com/), [ErrorCeption](https://errorception.com/), [Airbrake](https://airbrake.io/) 그리고 [New Relic](http://newrelic.com/)과 같은 로깅을 하기위한 다수의 Saas 설루션이 있다.

이러한 설루션을 간략하게 살펴보겠다.

#### Loggly
[Loggly](https://www.loggly.com/)는 수많은 Saas 설루션 중에 하나다. 쉽고 무료로 시작할 수 있으므로 예제로 사용하겠다.
무료로 사용하면 하루에 200MB까지 기록할 수 있으며 데이터는 7일 동안 저장된다.

클라이언트측 애플리케이션에서 Loggly를 사용하려면 다음 스니펫을 포함시켜야 한다.

```html
<script type="text/javascript" src="http://cloudfront.loggly.com/js/loggly.tracker.js" async></script>
<script>
  var _LTracker = _LTracker || [];
  _LTracker.push({'logglyKey': 'YOUR-LOGGING-KEY',
  'sendConsoleErrors' : true });
</script>
```

> 참고 : "Source Setup"으로 이동해 가입과 로그인 후 얻을 수 있는 애플리케이션 특정 값으로 `YOUR-LOGGING-KEY`를 바꿔야 한다.

이 코드를 살펴보면 `_LTracker` 객체가 초기에 배열로 인스턴스화된 것을 볼 수 있다. 이것은 많은 분석 라이브러리에서 사용되는 "shim" 기술이다.
이는 라이브러리가 로드되기 전에 `push()`를 호출할 수 있다는 것을 의미한다. 해당 배열로 추가한 에러나 메시지는 라이브러리를 사용할 수 있게 되면 대기열에 들어가게 된다.

사용방법은 간단하다.

```javascript
_LTracker.push(data);
```

이를 사용하면 텍스트를 보낼 수 있다.

```javascript
_LTracker.push( 'An error occured: ' + e.message );
```

다음과 같이 JSON을 사용할 수도 있다.

```javascript
try {
  // some operation
} catch (e) {
  _LTracker.push({
    level   : 'error',
    message : e.message,
    trace   : e.trace,
    context : navigator.userAgent
  });
}
```

상당히 기본적인 해결책이지만 다음 코드를 사용에 에러를 캡처할 수 있다.

```javascript
window.onerror = function(message, file, line) {
  _LTracker.push({
    context: navigator.userAgent,
    error: message,
    file: file,
    line: line
  });
};
```

이 접근법에는 몇 가지 제한 사항이 있다. 미묘하게 다른 빌드가 있거나 JS 코드를 압축할 때에는 라인 번호는 사실상 쓸모가 없다.


또한 위의 Loggly 스니펫에서 `sendConsoleErrors`가 `TRUE`로 설정되어있는 것을 확인할 수 있는데 이는 수동으로 보내지 않아도 특정 에러를 자동으로 기록한다.
예를 들어 RequireJS 시간 초과가 발생하면 다음의 내용이 Loggly로 전송된다.

```javascript
{
  "category": "BrowserJsException",
  "exception": {
    "url": "http://example.com/js/require.js",
    "message": "Uncaught Error: Load timeout for modules: main\nhttp://requirejs.org/docs/errors.html#timeout",
    "lineno": 141,
    "colno": 15
  },
  "sessionId": "xyz-123-xyz-123"
}
```

#### {track.js}

[{track.js}](https://trackjs.com/)는 또 다른 Saas 로깅 설루션이다.

무료로 사용하면 분당 10개의 에러 한 달에 10,000개의 hit로 제한되며 데이터는 24시간 동안만 저장된다.
가장 기본적인 유료 요금제는 한 달에 $29.99이다([이용 가격 상세](https://trackjs.com/pricing/)).

> 참고 라이브러리가 초기화될 때마다 hit는 기록된다.

설정하는 것은 간단하다.

```html
<!-- BEGIN TRACKJS -->
<script type="text/javascript">window._trackJs = { token: 'YOUR-TOKEN-HERE' };</script>
<script type="text/javascript" src="//d2zah9y47r7bi2.cloudfront.net/releases/current/tracker.js" crossorigin="anonymous"></script>
<!-- END TRACKJS -->
```

적절한 파일을 가져와서 라이브러리를 초기화 한 경우 `track()`과 같은 메서드를 사용할 수 있다.

```javascript
/**
  * Directly invokes an error to be sent to TrackJS.
  *
  * @method track
  * @param {Error|String} error The error to be tracked. If error does not have a stacktrace, will attempt to generate one.
  */
trackJs.track("Logical error: state should not be null");

try {
  // do something
} catch (e) {
  trackJs.track(e);
}
```

또는 웹 서비스에 메시지를 보낼 콘솔을 사용한다.

```javascript
trackJs.console.debug("a message"); // debug severity
trackJs.console.log("another message"); // log severity
```

{track.js}로 할 수 있는 일이 많이 있다. 자세한 내용은 [문서](http://docs.trackjs.com/tracker/top-level-api)를 확인하면 된다.

### 요약하자면

클라이언측 로깅은 간과되는 경우가 많지만 서버측 에러 로깅 만큼 중요하다. 그러나 설정하기가 더 어렵다는 것은 의심의 여지가 없다.
다양한 옵션이 있기는 하지만 이 아티클의 과정 동안 많은 것을 살펴보았다.

클라이언트 측 애플리케이션에서 로깅을 어떻게 처리하는가? 본인만의 접근 방식을 개발했는가? 여기서 다루지 않은 것을 사용하고 있는가? 나에게 의견을 주기 바란다.