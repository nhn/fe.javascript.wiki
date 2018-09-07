# Angular UI Router를 이용한 보다 쉬운 AngularJS 라우팅

> 원문: [https://www.codemag.com/article/1505061/Easier-AngularJS-Routing-with-Angular-UI-Router](https://www.codemag.com/article/1505061/Easier-AngularJS-Routing-with-Angular-UI-Router)

AngularJS는 라우터를 기본으로 제공하지만, 어떤 경우에는 이 기능에 한계를 느낄 수 있다. AngularJS UI Router 프레임워크는 이에 대한 해결점이 될 수 있다. 네이티브 AngularJS 라우터는 애플리케이션의 라우팅 경로와 일치하는 컨트롤러를 초기화한다. 이 기능은 단순한 시나리오에서는 잘 동작한다. 그러나 더 복잡한 상황에서 AngularJS의 기본 라우터를 사용하면, 아래와 같은 상황을 마주하게 된다.

* URL이 변경될 때, 코드에서 직접 URL 문자열을 변경해야 한다.
* 페이지 이동을 위한 라우팅 규칙을 기억해야 한다.
* 뷰를 중첩할 수 없다.
* 뷰에 이름을 붙일 수 없다.
* 네비게이션 과정에서 데이터를 전달할 수 없다.

이에 대한 대안인 ```Angular UI Router 프레임워크는 보다 더 선언적인 방식으로 네비게이션 기능을 하는 추상 레이어이다.``` UI Router 프레임워크는 뷰의 중첩, 뷰에 이름 붙이기, 뷰 사이의 데이터 전달 등이 가능하게 해 네이티브 라우팅이 갖는 간극을 채워준다.

이 글에서는 UI Router 프레임워크를 사용하는 간단한 애플리케이션을 만드는 법을 배울 것이다. 이 과정에서 의존성을 주입하는 방법과 상태(State)를 알게 되고, 네비게이션을 위한 여러 방법을 배울 것이다.

## 상태 이해하기

웹의 본질을 생각해보면, 아마도 UI Router 프레임워크가 해결하고자 하는 문제에 대해 알 수 있을 것이다. 대부분의 애플리케이션에서 페이지에 대한 링크를 만들 때, 명시적인 URL 경로를 정의한다. 예를 들어, 제품 페이지로 이동하는 URL은 이렇게 생겼다:

**코드 샘플1:** Version 2 Flexible Container

```
http://www.example.com/products
```

명시적으로 URL을 선언하는 방식에는 두 가지 문제점이 있다. 첫째로, 제품 페이지에 대한 링크를 만들 때마다 정확한 경로를 기억하고 있어야 한다. 예로 든 URL은 매우 단순하지만, 실제 URL들은 기억하기 쉽지 않다. 누군가 불가피하게 이 경로를 바꾸면, 두 번째 문제에 직면하게 된다. URL이 변경되면 모든 링크가 새로운 링크로 변경되었는 지 확인해야만 한다.

URL 경로를 계속해서 주시하는 대신, 애플리케이션에게 "제품 페이지로 이동해줘"라고 말하는 것은 어떨까? 애플리케이션이 스스로 네비게이션 기능을 관리하면, 문자열로 된 경로를 알 필요가 없고, 불가피한 변경으로 인한 링크 깨짐 현상을 막을 수 있다. **상태**<span style="color:#000000">는 URL 위치, 상태 이름, 뷰에 필요한 데이터를 캡슐화하고, 뷰를 찾거나 생성하는 방법을 식별하며 사용자 지정 이벤트를 발생할 수도 있다</span>.

## Angular UI Router 소개

```Angular UI Router는 AngularJS의 네이티브 라우팅 방식을 완전히 대체하는 프레임워크이다.``` UI Router는 AngularJS의 내장 라우터와 매우 유사한데, 애플리케이션이 동적 컨텐츠의 플레이스홀더를 가진 쉘이라는 점이 그렇다. **그림 1**은 애플리케이션 쉘이 **ui-view** 디렉티브를 사용하는 엘리먼트를 호스팅하는 방법을 설명한다. 프레임워크에서 상태 규칙을 처리하면서 HTML 컨텐트가 플레이스홀더로 렌더링된다.

![그림 1](https://www.codemag.com/Article/Image/1505061/image1.png)

**그림 1**: UI Router 프레임워크는 HTML 컨텐트를 페이지의 플레이스홀더 안에 추가한다.

UI Router 프레임워크는 HTML 컨텐트 렌더링 이외에, URL 라우팅, 컨트롤러 초기화 전 의존성 주입, 뷰 중첩과 명명, 유틸리티 필터, 상태 변경 이벤트, 선언적 상태 전환 기능을 제공한다.

### 상태 간 이동

다른 상태로 이동할 수 있는 몇가지 방법이 있다. 첫 번째는 **ui-sref** 디렉티브를 사용하는 것이다. HTML 앵커 태크의 **href** 어트리뷰트를 알고 있을 텐데(**h**ypertext **ref**erence를 의미한다); **ui-sref** 디렉티브는 비슷하게 **s**tate **ref**erence를 뜻한다. 앵커 태그의 **ui-sref** 디렉티브에 상태 명을 넣어서 사용하면 된다. 예를 들어:

``` html
<a ui-sref="about">About</a>
```

UI Router 프레임워크는 이 디렉티브를 변경하기 때문에, 앵커는 적절한 URL 값으로 변경된다.

``` html
<a ui-sref="about" href="#about">About Us</a>
```

엘리먼트가 **href** 어트리뷰트를 갖도록 업데이트 되었다. 이 어트리뷰트의 값은 **About US** 페이지로 이동하기 위해 필요한 URL값과 일치한다. **ui-sref** 디렉티브는 간단한 시나리오, 중첩된 상태, 파라미터화된 값을 처리하는 방식도 유연하게 지원한다.

상태를 이동하는 또 다른 방법은 Angular의 컨트롤러에서 **$state** 객체의 메서드를 사용하는 것이다. 다음 코드 스니펫에서 네비게이션 메서드가 어떻게 구현되는 지 확인할 수 있다. **$state.go**를 호출하여 애플리케이션을 **about** 상태로 전환한다.

``` javascript
angular.module('app')
       .controller('PageController',
            ['$scope', '$state',
    function ($scope, $state) {
        $scope.navigate = function () {
            $state.go('about');
        };
    }]);
```

UI Router 프레임워크에서 주입된 **$state** 객체는 애플리케이션의 상태를 관리하는 많은 메서드를 갖고 있다. 여기서는 애플리케이션에게 **about** 상태로 "가"라고 요청하는 데, 이 방식은 페이지의 URL 경로를 알 필요가 없다.

### 다운로드와 설치

UI Router 프레임워크를 설치하는 다양한 방법이 있다. 깃헙 리포지토리 [https://github.com/angular-ui/ui-router](https://github.com/angular-ui/ui-router)에서 최신버전을 바로 다운로드 받을 수 있다. 또는, Bower, NuGet을 이용하거나 페이지에 CDN 링크를 추가함으로서 프레임워크를 설치할 수 있다; [http://cdnjs.com/libraries/angular-ui-router](http://cdnjs.com/libraries/angular-ui-router) 에서 모든 CDN 링크를 제공한다.

## Angular UI Router 사용하기

우리가 따라할 것은 UI Router 프레임워크로 간단한 정적 컨텐츠 애플리케이션을 작성하는 튜토리얼이다. **그림 2**는 이 글에서 만들 샘플 애플리케이션의 홈페이지이다. 스크린샷을 보면, 애플리케이션 쉘을 확인할 수 있고, 홈페이지의 컨텐츠가 **ui-view** 디렉티브를 사용한 플레이스홀더로 주입되었음을 확인할 수 있다.

![그림 2](https://www.codemag.com/Article/Image/1505061/image2.png)

**그림 2**: 홈페이지 및 애플리케이션의 기본 상태

**그림 3**처럼 연락처 페이지로 이동하기 위해서는 상태를 바꿔야 한다. 연락처 페이지에서는 **$state**객체의 **go** 메서드에 상태명을 넘겨서 상태를 변경했다.

![그림 3](https://www.codemag.com/Article/Image/1505061/image3.png)

**그림 3**: 연락처 페이지

다음 상태는 **그림 4**의 게시글 목록 페이지와 연관이 있다. UI 프레임워크가 raw 데이터를 컨트롤러로 주입한 후, 뷰에 대한 게시글 데이터 배열을 사용할 수 있다. 이 페이지로의 이동은 **ui-sref** 디렉티브를 통해 이뤄진다. 이 디렉티브에 이동하고자 하는 애플리케이션의 상태를 선언하면 한다.

![그림 4](https://www.codemag.com/Article/Image/1505061/image4.png)

**그림 4**: 게시글 목록 페이지

**그림 5**의 마지막 페이지는 애플리케이션에서 중첩된 상태를 사용하는 방법을 보여준다.

![그림 5](https://www.codemag.com/Article/Image/1505061/image5.png)

**그림 5**: 게시글 상세 페이지

### 설정

UI Router 프레임워크를 사용하기 위해서, 페이지 설정이 필요하다. 먼저 페이지의 HTML 엘레먼트의 **ng-app** 어트리뷰트에 애플리케이션 이름을 추가한다. 여기서는 앱 이름을 간단하게 **app**으로 하자.

``` html
<html ng-app="app">
```

그 다음, _ui-view_ 디렉티브를 페이지 안의 어떤 엘리먼트에 추가해야 한다. 이 엘리먼트는 프레임워크에 의해 주입되는 컨텐트의 플레이스홀더이다. 여기서는 **div** 엘리먼트에 이 디렉티브가 추가되었다.

``` html
<div ui-view></div>
```

마지막으로, Angular와 Angular UI Router에 대한 레퍼런스를 추가한다.

``` html
<script
  src="scripts/lib/angular.min.js">
</script>
<script
  src="scripts/lib/angular-ui-router.min.js">
</script>
<script
  src="scripts/app/app.js"></script>
```

이 코드 조각은 **script/app** 폴더 안에 있는 **app.js** 스크립트에 대한 레퍼런스를 포함한다. 이 스크립트는 앵귤러 애플리케이션을 초기화하는 코드를 갖고 있다. 초기화 과정에서 대부분의 설정과 UI Router 프레임워크의 인터페이스가 구현된다.

### 상태 정의

앞서 말했듯이, UI Router 프레임워크의 기본은 애플리케이션 안에서 서로 다른 상태를 사용하는 것이다. 이러한 각 상태에 접근함으로써 애플리케이션은 애플리케이션 라이프사이클 내의 환경으로 이동하거나 어떤 상태로 이동할 수 있다. 다음 섹션은 애플리케이션의 상태를 정의하는 방법을 설명한다. 모든 코드는 **app.js** 파일 안에 작성되어 있다. 모든 섹션은 독립되어 있지만, 전체 초기화 스크립트 코드를 보고 싶다면, **목록 1**을 참고해라.

첫번째로, AngularJS 애플리케이션에서 UI Router를 설정해야 한다. 모듈의 이름 뒤에, **ui.router**를 의존성 배열에 추가하면 UI Router 프레임워크를 애플리케이션의 의존성 모듈로 등록한다.(주석은 다음에 올 코드 조각에 대한 플레이스홀더이다).

``` javascript
angular.module('app', ['ui.router'])
    .config(/* add configuration here */);
```

모듈이 정의되고 의존성 객체가 주입되면, 애플리케이션은 애플리케이션의 구성 단계에서 동작하는 익명의 함수를 실행한다. 여기서 UI Router 프레임워크와 관련있는 몇 개의 리소스를 함수에 주입한다.

``` javascript
    ['$stateProvider',
     '$urlRouterProvider',
     function ($stateProvider,
                     $urlRouterProvider) {
        /* configure states here */
    }
```

**$stateProvider** 객체는 애플리케이션의 세부적인 상태를 정의하는 _state_ 메서드를 제공한다. 이 객체는 URL 변경과 관련이 있을 수도, 없을 수도 있다. **$urlRouterProvider**로 브라우저의 로케이션을 관리할 수 있다. **$urlRouterProvider**는 UI Router의 컨텍스트의 포괄적인 네비게이션 시나리오들을 정의하는 데 사용된다. 각각의 객체들은 다음에 나올 코드 조각들에서 자세히 다뤄진다.(뒤 이어 오는 코드 조각은 직전의 코드 조각의 주석 자리에 들어간다는 점을 다시 한 번 강조한다.)

각각의 애플리케이션 상태를 정의할 때, 상태의 이름과 뷰의 마크업 경로를 설정해야 한다. 예제에서는 home 상태를 정의할 때, **url**로 루트 로케이션을 설정하고, **templateUrl** 속성에 대한 값을 설정했다.

``` javascript
$stateProvider
    .state('home', {
        url: '/',
        templateUrl: '/partials/home.html'
    })
```

이 부분은 사용자가 애플리케이션의 루트로 네비게이션했을 때, 애플리케이션이 **home.html** 파일을 **ui-view**의 플레이스홀더로 로드하게 한다. 여기서, 상태 기반의 라우팅이 가지는 한가지 장점을 확인할 수 있다. 만약, 어떤 이유로 인해, home 상태에 대한 URL을 루트 로케이션(/)이 아닌 **/home**으로 변경하고 싶다면, 위의 설정 부분만 변경하면 된다. 이 상태는 복잡한 설정없이 정적 페이지를 브라우저로 로드한다. 특정한 컨트롤러와 상태를 연결짓고 싶다면, 여러 군데를 수정해야 할 수도 있다.

연락처 상태는 **ui-view** 플레이스홀더에 **contact.html** 페이지의 마크업을 로드하기 위한 설정이다. 기본적인 마크업 교체 기능 말고도 **ContactController**는 **ui-view** 디렉티브를 호스트하는 DOM 엘리먼트 레벨로 스코프를 지정한다.

``` javascript
    .state('contact', {
        url: '/contact',
        templateUrl: '/partials/contact.html',
        controller: 'ContactController'
    })
```

**그림 3**에서, 연락처 페이지는 게시글 페이지로 이동하는 버튼을 갖고 있다. 네비게이션은 **ContactsController**에서 수행되고, UI Router 프레임워크의 요청 시 로드된 뷰를 컨트롤러에 연결하는 방법을 설명한다.

게시글 페이지의 상태는 한 가지 설정을 더 하는 데, 객체의 속성으로 어떤 값을 추가하는 것이다. 이 상태는 웹 사이트에 게시글 목록을 렌더링한다. 이 상태는 컨트롤러가 초기화되기 전에 게시글 정보들을 사용할 수 있도록 설정한다. 다음 코드 조각에서 상태는 객체 안에 어떤 값을 정의한다.

``` javascript
    .state('articles', {
        url: '/articles',
        templateUrl: '/partials/articles.html',
        resolve: {
            articles: 'ArticlesService'
        },
        controller: 'ArticlesController'
    })
```

이 경우, **articles** 프로퍼티는 **ArticleService** 문자열을 받는다. **resolve** 프로퍼티의 값으로 문자열을 넘기면, 프레임워크는 같은 이름으로 등록된 서비스를 값으로 내려준다. 이 경우, **ArticlesService**는 프로미스를 반환하고, 프로미스가 종료되어 서비스 객체가 컨트롤러에서 주입가능한 객체로 변경되기 전까지, 연결된 컨트롤러는 초기화되지 않는다. **ArticleService**의 구현은 **목록 3**에서 확인할 수 있다.

**그림 4**와 같이 사용자는 게시글 목록을 확인한 후에, 어떤 게시글을 클릭해서 사이트에서 내용을 확인하고 싶어할 수도 있다. 이 동작은 중첩 상태로 구현할 수 있다. **articles**와 **article** 사이에 포함된 온점(.)을 포함하는 상태명이 상태들 간의 부모, 자식 관계를 표시하는 방식이다.

``` javascript
    .state('articles.article', {
        url: '/:pageName',
        templateUrl: function ($stateParams) {
            return '/partials/articles/' +
                $stateParams.pageName + '.html';
        }
    });
```

여기서 **url** 프로퍼티를 변환하는 특별한 규칙이 있다. 중첩된 뷰이기 때문에(점으로 표시된 상태명이 가리키듯) **url** 프로퍼티의 값은 부모 상태의 **url** 값과 연결될 것이다. 매칭되는 상태는 항상 **/articles**로 시작하고 게시글의 페이지명을 포함하는 URL을 가진다는 것을 의미한다.

콜론(:)은 URL 파라미터를 나타낸다. URL의 파라미터를 사용해서 자신과 일치하는 모든 상태를 유연하게 다룰 수 있다. 이 상태는 또한 **templateUrl**에 대한 값을 반환하는 함수를 갖고 있다. 이 함수는 상태 **url** 속에 정의된 파라미터를 사용할 수 있게 한다. url 속성의 매개 변수 이름은 **$stateParams** 객체의 속성 이름과 일치한다. 그래서 이 상태에서 URL을 통해 전달된 **pageName**을 **templateUrl** 함수에서 사용할 수 있고, **ui-view** 디렉티브를 호스팅하는 엘리먼트에서 개별적인 컨텐츠파일에 접근할 수 있도록 주입될 것이다.

이것이 애플리케이션에서 정의된 마지막 상태이다. 모든 상태가 스크립트에서 어떻게 초기화되는 지 보려면, **목록 1**을 참고해라.

마지막으로 설명할 커맨드는 사용자가 **configure** 메서드에서 정의되지 않는 URL에 접근하려고 할 때의 동작을 정의하기 위해 필요하다. **$urlRouterProvider** 객체의 **otherwise** 메서드를 사용함으로서, 모든 분명하지 않은 URL은 버려지고, 애플리케이션은 기본 로케이션으로 리다이렉트된다. 여기에선, 주어진 URL이 정의된 상태와 매칭되는 것이 없는 경우, 루트 URL로 리다이렉트되도록 설정되었다.

``` javascript
$urlRouterProvider.otherwise('/');
```

이제, 애플리케이션의 모든 상태가 정의되었다. _ArticleService_ 로 관심을 돌려보자.

### 게시글 서비스로 데이터 보내기

게시글의 상태 구성은 **resolve** 옵션의 값을 포함한다. 이 객체는 **ArticleService**라는 문자열 값을 **articles** 프로퍼티의 값으로 설정하도록 구성된다(이해를 위해 **목록 1**을 보자). 객체에 문자열을 넘기면, 프레임워크는 애플리케이션에 등록된 서비스를 내려준다. **ArticleService**는 프로미스를 리턴하도록 구현되어 있다.

``` javascript
angular.module('app').factory('ArticlesService',
            ['$q',
    function ($q) {
        var deferred = $q.defer();
        deferred.resolve([
            /* data values */
        ]);
        return deferred.promise;
    }]);
```

여기서 서비스는 배열을 반환하는 프로미스를 생성하기 위해 **$q** 서비스를 사용하고 있다. 예시에서 값들은 하드코딩되어 있지만, 실제로 사용할 때는 데이터를 제공하기 위해 원격 서버에 접근해야할 수 있다. 어떤 경우든지 서비스는 항상 라우터 프레임워크가 관련된 컨트롤러를 실행하기 전에 전달되어야 한다. 그래서 게시글의 상태가 전환되면, 컨트롤러는 게시글 배열을 의존성있는 값으로 주입한다.

### 보내진 데이터를 게시글 컨트롤러에서 사용하기

UI Router 프레임워크를 사용하는 장점 중 하나는 관심사를 분리할 수 있다는 것이다. articles라는 선언이 주입된 객체를 나타내기 때문에, 컨트롤러에 articles라는 배열이 주입된다.

``` javascript
angular.module('app')
       .controller('ArticlesController',
            ['$scope', 'articles',
    function ($scope, articles) {
        $scope.articles = articles;
    }]);
```

이 접근법은 **ArticlesController**가 **ArticlesService**에 대해 "알"도록 요구하는 것보다 좋은 방법이다. 왜냐하면 테스트를 위해 서비스 자체를 모킹하는 것보다 배열을 모킹하는 것이 더 쉽기 때문이다. 애플리케이션의 컨트롤러들에 대한 모든 구현은 **목록 2**에서 확인할 수 있다.

### 게시글 목록 렌더링하기

이제 애플리케이션은 게시글 상태로 이동했다. 그리고 컨트롤러는 **articles** 배열을 스코프 안에 포함한다. 뷰는 이제 렌더링될 준비가 되었다. 아티클의 뷰는 두 부분으로 구성되어 있다. 첫 번째 부분은 중첩 뷰를 만들기 위해 **ui-view** 디렉티브를 사용하는 또다른 **div** 플레이스홀더이다. 두번째는 게시글의 목록 부분이다. 이렇게 뷰를 구조화하면 클릭할 수 있는 게시글 목록을 만들 수 있다. (**그림 5**에서 이 예시를 확인할 수 있다) 이는 페이지가 애플리케이션 쉘의 **ui-view**에 로드되는 동안, 페이지의 내용이 게시글 영역에 해당하는 **ui-view**에 로드되기 때문에 가능하다. 애플리케이션 쉘의 전체 구현은 **목록 4**를 확인하라.

다음 코드 조각은 게시글 뷰가 어떻게 중첩 뷰를 갖는 지 설명한다.

``` javascript
<div ui-view>
    <!-- default content goes here -->
</div>
...
<ul class="list-group">
    <li
       class="list-group-item"
             c>
        <a ui-sref="articles.article({pageName:
                             '{{article.pageName}}'})">
            {{article.title}}</a>
    </li>
</ul>
```

위의 마크업에는 UI Router 프레임워크를 사용하는 세 가지 방법이 사용되었다. 첫째로, **div** 엘리먼트는 **ui-view** 디렉티브를 플레이스홀더로 사용했다. 그리고 주석에서 말했듯이 프레임워크에 의해 컨텐트가 렌더링되기 전 플레이스홀더에 디폴트 컨텐트를 전달해서 렌더링할 수 있다. **목록 5**는 뷰에 컨텐트가 로드되기 전에 플레이스홀더의 컨텐트로 정적 메시지를 사용하는 방식을 설명한다.

두 번째로, 앵커 엘리먼트에 **ui-sref** 디렉티브가 적용되어 있다. 이는 UI Router 프레임워크의 컨텍스트 안에서 링크를 처리하도록 한다. 그래서 결국에는 표준인 **href** 어트리뷰트에 전달된 상태에 대한 URL로 렌더링하도록 한다(**목록 1**을 보자).

프레임워크가 사용되는 세 번째 방식은 **ui-sref**의 값에 중첩된 상태에 대한 URL을 생성하는 것을 허용하는 것이다. 여기서 한 개의 해시가 중첩된 상태 구조에 전달되었다(**artices.article**). 이 계층 구조에서 아티클의 **pageName**을 **pageName** 변수의 값으로 설정했다. UI Router 프레임워크가 이 표현식을 처리하면, 대응하는 URL 값이 각각의 아티클에 대해 생성되고, 이는 선언된 상태 규칙에 부합한다.

### 더 추상적인 네비게이션

구현할 마지막 컨트롤러는 **ContactController**이다. 이 컨트롤러에서는 $state의 **go** 메서드를 써서 애플리케이션이 새로운 상태로 이동한다.

``` javascript
app.controller('ContactController',
            ['$scope', '$state',
    function ($scope, $state) {
        $scope.navigate = function () {
            $state.go('articles');
        };
    }]);
```

여기서 간단히 상태 명과 함께 **go**를 호출하면, 컨트롤러는 애플리케이션 안의 복잡한 라우팅 스킴 대신 변경하고 싶은 상태를 선언하는 부분만 신경쓰면된다.

## 결론

AngularJS는 라우팅 기능을 내장하고 있지만, 복잡한 애플리케이션에서 상태 기반의 라우팅 프레임워크를 사용하는 이점을 곧 깨닫게 될 것이다. UI Router 프레임워크는 상태를 선언하고, 의존성을 주입하고, 중첩된 뷰를 사용하는 쉬운 방법을 제공한다. 프레임워크가 할 수 있는 것에 대한 더 자세한 정보는 깃헙의 프로젝트 홈페이지인 [https://github.com/angular-ui/ui-router/](https://github.com/angular-ui/ui-router/) 에서 확인해라.

- - -

사이드바:

#### 직접 실행해보고, 코드를 확인하기

이 글에서 설명한 코드를 직접 다뤄보려면 [http://craigshoemaker.github.io/angular-ui-router-demo/](http://craigshoemaker.github.io/angular-ui-router-demo/) 를 방문하면 된다. 전체 소스코드는 깃헙의 [https://github.com/craigshoemaker/angular-ui-router-demo](https://github.com/craigshoemaker/angular-ui-router-demo) 에서 확인할 수 있다.

#### 컨트롤러에 값을 넣기

**state** 메서드의 resolve 옵션은 꽤 유연하다. 프로퍼티를 문자열로 지정하면, 프레임워크는 같은 이름으로 된 서비스를 값으로 내려준다. 프로퍼티를 함수로 지정하면, 함수가 실행되고 함수의 리턴 값이 관련된 컨트롤러에 주입된다. 객체에 설정된 값들은 반드시 컨트롤러가 초기화되기 전에 이것들의 최종 값으로 변환되어야 한다.

#### HTML5 모드

HTML5 모드를 켜면, UI Router 프레임워크는 사이트를 위해 생성된 URL에 대한 궁극적인 조작을 할 수 있다. 이 모드에서는, 깔끔한 URL을 생성하기 위해 해시(#) 로케이션을 생성하지 않고, HTML5의 히스토리 API를 사용한다. 이 방법에 대한 유일한 주의사항은 대부분의 싱글 페이지 애플리케이션에서 일반적으로 사용되는 방식인 루트 패스를 사용하지 않고, 각각 생성된 경로에서 작동하도록 애플리케이션을 빌드해야한다는 것이다.

- - -

**목록 1**: 애플리케이션 초기화

``` javascript

(function (window) {

    'use strict';

    angular.module('app', ['ui.router'])

        .config(
                    ['$stateProvider',
                     '$urlRouterProvider',

            function ($stateProvider,
                      $urlRouterProvider) {

                $stateProvider

                    .state('home', {
                        url: '/',
                        templateUrl: '/partials/home.html'
                    })

                    .state('contact', {
                        url: '/contact',
                        templateUrl: '/partials/contact.html',
                        controller: 'ContactController',
                    })

                    .state('articles', {
                        url: '/articles',
                        templateUrl: '/partials/articles.html',
                        resolve: {
                            articles: 'ArticlesService'
                        },
                        controller: 'ArticlesController'
                    })

                    .state('articles.article', {
                        url: '/:pageName',
                        templateUrl: function ($stateParams) {
                            return '/partials/articles/' +
                                $stateParams.pageName + '.html';
                        }
                    });

                $urlRouterProvider.otherwise('/');
            }]);

}(window));
```

**목록 2**: 컨트롤러들

``` javascript
(function (window) {

    'use strict';

    var app = angular.module('app');

    app.controller('ContactController',

                ['$scope', '$state',
        function ($scope, $state) {

            $scope.navigate = function () {
                $state.go('articles');
            };

        }]);

    app.controller('ArticlesController',

                ['$scope', 'articles',
        function ($scope, articles) {

            $scope.articles = articles;

        }]);

}(window));
```

**목록 3**: 게시글 서비스

``` javascript
(function (window) {

    'use strict';

    angular.module('app').factory('ArticlesService',

                ['$q',
        function ($q) {

            var deferred = $q.defer();

            deferred.resolve([
                {
                    title: 'Introduction to IndexedDB: The ' +
                           'In-Browser Database',
                    pageName: 'indexeddb'
                },
                {
                    title: 'HTML5 History: Clean URLs for ' +
                           'Deep-linking Ajax Applications',
                    pageName: 'html5-history'
                },
                {
                    title: 'Build an HTML5 Offline Application ' +
                           'with Application Cache, Web Storage ' +
                           'and ASP.NET MVC',
                    pageName: 'offline-apps'
                },
                {
                    title: 'Introduction to HTML5',
                    pageName: 'html5'
                }
            ]);

            return deferred.promise;
        }]);

}(window));
```

**목록 4**: HTML 쉘

``` html
<!DOCTYPE html>
<html data-ng-app="app">
<head>
    <meta charset="utf-8" />
    <meta
          name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>Angular UI Router</title>
    <link
          rel="stylesheet"
          href="css/bootstrap.min.css" type="text/css" />
    <link
          rel="stylesheet"
          href="css/global.css" type="text/css" />
    <link rel="icon" type="image/png" href="favicon.png" />
</head>
<body>
    <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <a ui-sref="home" class="navbar-brand">Home</a>
            </div>
            <ul class="nav navbar-nav">
                <li><a ui-sref="contact">Contact</a></li>
                <li><a ui-sref="articles">Articles</a></li>
            </ul>
        </div>
    </div>
    <div class="container page-content">
        <div ui-view></div>
    </div>
    <script src="scripts/lib/angular.min.js"></script>
    <script src="scripts/lib/angular-ui-router.min.js"></script>
    <script src="scripts/app/app.js"></script>
    <script src="scripts/app/services.js"></script>
    <script src="scripts/app/controllers.js"></script>
</body>
</html>
```

**목록 5**: Articles의 일부

``` html
<div class="row">
    <div class="col-sm-8">
        <div ui-view>
            <h1>Articles</h1>
            <p>
                I've had the pleasure of writing for CODE
                Magazine for a number of years. Select an
                article title for more information.
            </p>
        </div>
    </div>
    <div class="col-sm-3 col-sm-offset-1 push-down-top">
        <ul class="list-group">
            <li class="list-group-item"
          ng-repeat="article in articles">
                <a ui-sref="articles.article({pageName:
                   '{{article.pageName}}' })">{{article.title}}</a>
            </li>
        </ul>
    </div>
</div>
```
