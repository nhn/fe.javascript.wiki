# Weekly Magazine
* [Javascript Weekly] [Issue 226 — April 3, 2015](http://javascriptweekly.com/issues/226)
* [HTML5 Weekly] [Issue 182 — April 1, 2015](http://html5weekly.com/issues/182)
* [Node Weekly] [Issue 80 - April 2, 2015](http://nodeweekly.com/issues/80)
<br><br>

# Weekly Pick!
### AngularJS? 그게 뭔데?

    AngularJS is ...


> 원문<br>
> [https://angularjs.org/](https://angularjs.org/)  
> [http://helloworld.naver.com/helloworld/1172239](http://helloworld.naver.com/helloworld/1172239)  
> [http://code.tutsplus.com/tutorials/5-awesome-angularjs-features--net-25651](http://code.tutsplus.com/tutorials/5-awesome-angularjs-features--net-25651)  
> [http://www.codecademy.com/learn/learn-angularjs](http://www.codecademy.com/learn/learn-angularjs)  

<br>
## Why AngularJS?
HTML은 static document를 만드는데 굉장히 훌륭하지만, dynamic web-application을 만들기 위해서는 많은 비용이 필요하다.  
AngularJS는 HTML(정확히는 HTML Vocabulary)을 확장하여 쉽고 빠르게 개발할 수 있도록 만들어주는 프레임워크이다.
  
<br><br>
## Introduce
프론트엔드 프레임워크로서 SPA(Single Page Application)개발에 특히 빠르다.<br>
DOM 제어 중심이 아닌 **데이터 중심**이다.<br>

#### 장점
* 직관적이다.
* 개발자가 작성할 코드를 상당량 줄여준다.
* TDD(Test Driven Development)에 친화적이다.

#### 단점
* 모던 브라우저만 지원한다. <br>
(IE호환성  - https://docs.angularjs.org/guide/ie)
* 어느정도의 성능 저하가 있다.  <br>
(Two-Way Data Binding으로 인한 성능 저하 - 이는 장점이자 단점이다.)

#### 유사 프레임워크
BackboneJS, ExtJS, EmberJS 등

#### MVC 또는 MVW ?  
  AngularJS는 많은 사람들이 생각하는 전통적인 MVC보단  
  MVVM(Model-View-ViewModel)에 조금 더 가깝다는 평이 많다.,  
  많은 사람들 사이에서 프레임워크 구별에 있어서 아래와 같은 목록으로 혼란이 있었다.  
  * *MVC*(Model-View-Controller)  
  * *MVP*(Model-View-Presenter)
  * *MVVM*(Model-View-ViewModel)  
  * *MVW*(Model - View - Whatever)<br>

> ***AngularJS팀은 MVW로 정의하였다.***
  
<br><br>
## Conceptual Overview
| Concpet | Description |
|----------|-------------|
| [Template](https://docs.angularjs.org/guide/templates) | AngularJS에서 사용하는 HTML 마크업 |
| Model | Plain Old Javascript Object, 사용자와 상호작용하는 데이터 |
| [Service](https://docs.angularjs.org/guide/services) | 재사용이 가능하고 View와 독립적인 비지니스 로직<br> Lazily instantiated, Singletons - 두 가지 특징 |
| View | DOM - Document Object Model |
| [Controller](https://docs.angularjs.org/guide/controller) | View뒤에서의 비지니스 로직을 갖는다.<br>(Service는 View와 독립적인 비지니스 로직이다.) |
| [Module](https://docs.angularjs.org/guide/module) | 각 인스턴스, 컴포넌트들을(Controllers, Services, Filters, ...)을 묶어주는 컨테이너 |
| [Directives](https://docs.angularjs.org/guide/directive) | HTML View를 만들기 위해 다수의 템플릿들을 결합하는 새로운 개념(지시자, Directives) |
| [Scope](https://docs.angularjs.org/guide/scope) | 모델이 저장된 컨텍스트로써 컨트롤러와 지시자들 표현식들이 접근할 수 있도록 한다. |
| [Expressions](https://docs.angularjs.org/guide/expression) | 스코프 안의 변수나 함수에 접근할 수 있게 한다. ```{{expresion}}``` |
| [Dependency Injection](https://docs.angularjs.org/guide/di) | 일반적인 소프트웨어 디자인패턴에서 말하는 것과 같다.<br>각 컴포넌트들의 의존성을 정의하는 프로세스이다. 이러한 프로세스는 Angular injector가 담당한다.  |
| [Compiler](https://docs.angularjs.org/guide/compiler) | 템플릿을 해석하고 지시자와 표현식들을 인스턴스화한다.<br> Life Cycle의 두 번째 단계이며, <br>DOM트리를 순회하여 AngularJS의 지시자를 찾고(Compile) 스코프와 결합(Link)하여 모델의 변경을 뷰에 출력하는 프로세스 |
| [Filter](https://docs.angularjs.org/guide/filter) | 표현식의 값을 사용자에게 나타내준다.(format)<br>```{{ expression | filter1 | filter2 | ... }}```<br>```{{ expression | filter:argument1:argument2:... }}``` |
| [Data Binding](https://docs.angularjs.org/guide/databinding) | 모델과 뷰 사이의 데이터들의 동기화 (Two-Way Data Binding) |
| Injector | 컴포넌트들을 만들며 이들의 의존성을 해결하고, 요청된 다른 컴포넌트들을 제공 |
  
<br><br>
## Two-Way Data Binding
Data Binding은 가장 먼저 이해하고 넘어가야하는 부분이라고 생각한다.  
어플리케이션에서 자동으로 모델과 뷰 사이의 데이터들을 연결하는 기능이다.  
Angular는 모델을 진짜 데이터들이 모인 소스 - 단일 소스(Single-Source-Of-Truth, SSOT)로 인식하고 이러한 모델의 데이터들이 뷰에서는 항시 반영되도록 구현한다.  
즉 모델의 데이터가 변경되면 뷰에서 사용자에게 보여지는 데이터도 자동으로 변경되는 것이다.  
또한 반대로 뷰에서 데이터가 변경되면 모델의 데이터도 같이 변경된다.  
Anuglar는 이러한 기능구현에서 전통적인 One-Way Data Binding 방식이 아닌 Two-Way Data Binding 방식을 사용한다.  

#### One-Way Data Binding
![image](https://docs.angularjs.org/img/One_Way_Data_Binding.png)  
단방향 데이터 바인딩은 템플릿과 모델의 데이터를 조합하여 뷰를 갱신하는 형태로 이루어진다.  
데이터가 변경될 때마다 템플릿과 모델의 데이터를 조합하는 과정을 반복적으로 수행하며, 사용자가 뷰에서 데이터를 갱신했을 때 모델의 데이터는 갱신되지 않는다.  
따라서 개발자는 뷰와 모델 간의 데이터들의 동기화(뷰->모델, 모델->뷰)를 시켜주는 코드를 작성해야 한다.

#### Two-Way Data Binding
![image](https://docs.angularjs.org/img/Two_Way_Data_Binding.png)  
Angular의 양방향 데이터 바인딩은 템플릿을 컴파일한 후, 모델과 뷰의 변화를 지속해서 감지하고 모델 데이터에 반영한다.
따라서 한 번 데이터를 바인딩하면 이후에는 별도로 뷰와 모델의 업데이트에 대한 동기화를 신경 쓸 필요가 없다.  
개발자는 모델과 뷰를 완전히 분리해서 개발할 수 있다.

> 아마 Two-Way Data Binding이 없다면 DOM을 탐색하고 조작하고, 다시 DOM으로부터 데이터를 읽어오는 것이 어플리케이션 코드의 80%정도를 차지할 것이다.  
>  
> A typical web application may contain up to 80% of its code base, dedicated to traversing, manipulating, and listening to the DOM. Data-binding makes this code disappear, so you can focus on your application.

> example
> ```html
<!doctype html>
<html ng-app>
    <head>
        <script src="http://code.angularjs.org/angular-1.0.0rc10.min.js"></script>
    </head>
    <body>
        <div>
            <label>Name:</label>
            <input type="text" ng-model="yourName" placeholder="Enter a name here">
            <hr>
            <h1>Hello, {{yourName}}!</h1>
        </div>
    </body>
</html>
> ```  
> 
> ``` ng-model="yourName" ``` Input element에 글자를 타이핑하는 동시에,  
> ```<h1>Hello, {{yourName}}!</h1>``` 안의 {{yourName}}이 변경될 것이다.  
> keyup, keydown, change 등의 이벤트를 핸들링할 필요가 없다.
  
<br><br>
## Directives
Angular와 HTML과의 연결을 위해서는 지시자가 필요하다.
예를 들어 어플리케이션 모듈을 선언한다고 생각해보자.  
```javascript
var app = angular.module('myApp', []);
```
위와 같은 형태인데 myApp이 어떻게 HTML과 연결되는가가 바로 이 지시자의 역할이다.  
```html
<html ng-app='myApp'>
```
여기에서 ng-app이라는 attribute가 바로 Angualr의 지시자이다.  
엘리먼트를 지시자로 가리키게 하면 Angular의 컴파일러가 해당 엘리먼트를 템플릿으로 인식한다.  
그 결과 AngularJS 프레임워크에서 해당 엘리먼트 혹은 자식 엘리먼트들까지 조작할 수 있게 되는 것이다.
  <br>

> HTML 템플릿을 컴파일 한다는것은 무슨 의미인가?  
> --> 이벤트 리스너를 HTML에 등록해서 모델과 뷰의 상호작용이 가능케 한다.  
> '컴파일'이라는 단어를 사용하는 이유는?  
> --> 결국 지시자를 찾아서 등록하는 반복적인 프로세스는 컴파일러형 프로그래밍 언어에서 소스코드를 컴파일링하는 프로세스와 유사하기 때문이다.  
> 
> **What does it mean to "compile" an HTML template?** For AngularJS, "compilation" means attaching event listeners to the HTML to make it interactive. The reason we use the term "compile" is that the recursive process of attaching directives mirrors the process of compiling source code in compiled programming languages.
  
<br><br>
## MVC
***Model***  
단순한 데이터 객체이다.  
Plain Old Javascript Object이며 프레임워크로부터의 상속이라던가 특별한 getter/setter 메서드들은 필요없다.  
  
<br>
***View***  
뷰는 Angular가 파싱하고 컴파일한 HTML 템플릿이다.  
템플릿은 Angular만의 엘리먼트와 속성을 포함하는 HTML인데, Angular는 이 템플릿을 모델과 컨트롤러로부터 정보를 받아 조합하고 사용자에게 동적인 뷰를 보여주도록 만든다.  
  
뷰는 레이아웃을 다루며, 컨트롤러에 따라 응답하는 상호작용은 뷰의 책임이 아니다.  
> the view handles the layout and handing off interaction to the controller to respond accordingly.
  
<br>
***Controller***  
Angular Scope를 매개변수로 사용하는 생성자 함수이다. (Scope에 대해서는 밑에서 더 자세히 설명한다.)  
컨트롤러의 역할은 두 가지이다.  
  1. ```$scope```객체를 초기화 한다.  
  2. ```$scope```객체에 동작을 추가한다.  
  
컨트롤러는 다음과 같은 역할로 사용하지 않는다.  
  1. DOM을 조작하지 않는다. - 컨트롤러는 비지니스 로직에 대한 책임만 갖는다.
  2. input(form) 구성하지 않는다. - [angular form controls](https://docs.angularjs.org/guide/forms)를 대신 사용하라.
  3. output 필터링하지 않는다. - [angular filters](https://docs.angularjs.org/guide/filter)를 대신 사용하라.
  4. 코드 또는 상태(state)를 컨트롤러들끼리 공유하지 않는다. - [angular service](https://docs.angularjs.org/guide/services)를 대신 사용하라.
  5. 다른 컴포넌트들의 생명주기를 관리하지 않는다. - 예를 들어 서비스 객체를 생성한다던지 등의 이런 책임을 갖지 말라는 것이다.
  
> **Example**  
> Javascript  
> ```javascript
> var myApp = angular.module('myApp',[]);
> 
> myApp.controller('GreetingController', ['$scope', function($scope) {
>   $scope.greeting = 'Hola!';
> }]);
> ```  
> HTML  
> ```html
> <div ng-controller="GreetingController">
>   {{ greeting }}
> </div>
> ```  
  
<br><br>
## Scope
Scope란 어플리케이션 모델을 참조하는 하나의 객체이자  
AnuglarJS의 표현식들(Expressions)을 위한 Execution Context라고 할 수 있다.  
Scope는 DOM 구조를 흉내낸 계층 구조에 존재하고, 스코프가 나타내는 범위 안에서의 표현식과 이벤트 발생을 주시한다.  
<br>
완벽하진 않지만, 아래 두 예시에서 AngularJS와 jQuery를 비교 한다.  
(관점에 따라 비교대상이 아닐 수 있다.)<br>

***jQuery example***
```html
<div id="my-div">
    your name : 
    <input type="text" id="username">
    <button id="greet-button">greet</button>
    <hr>
    <div class="greeting"></div>
</div>

<script>
    var myElementScope = $('#my-div'),
        username = 'minkyu';
    
    function setUsername(scope) {  // 데이터 저장
        username = scope.find('#username').val();
    }
    
    function sayHello(event) {    // 동작 함수
        var scope = event.data.scope;
        setUsername(scope);
        scope.find('.greeting').html('Hello ' + username + '!');
    }

    myElementScope.find('#username').val(username); // 초기화
    $('#greet-button').on('click', {scope: myElementScope}, sayHello); // 이벤트 등록
</script>
```
`#my-div` 엘리먼트 스코프를 명시하고,  
이 스코프안에서의 `#username`과 `.greeting`의 데이터와 로직을 관리하고 DOM을 조작한다.  
또한 버튼 클릭에 따라 동작할 수 있도록 'click'이벤트에 리스너를 등록한다. <br>  
즉, 데이터를 가져오고, 로직을 작성하고, DOM을 조작하고 이벤트 리스너를 등록하는 것까지 모두 직접 코드를 작성하였다.
  
***AngularJS Example***
```html
<div ng-controller="MyController">
    Your name:
    <input type="text" ng-model="username">
    <button ng-click='sayHello()'>greet</button>
    <hr>
    {{greeting}}
</div>

<script>
    angular.module('scopeExample', [])
    .controller('MyController', ['$scope', function($scope) {
        $scope.username = 'minkyu';
        $scope.sayHello = function() {
            $scope.greeting = 'Hello ' + $scope.username + '!';
        };
    }]);
</script>
```
`ng-controller="MyController"`지시자로 가리키고,   
`angular.module('scopeExample', []).controller(...)` 컨트롤러 생성자를 통해 스코프 객체와 결합하였다.  
`$scope`는 username데이터와 sayHello라는 동작을 갖도록 컨트롤러에서 정의하였다.  

<hr>
jQuery를 사용한 경우 데이터 저장, 동작 함수, DOM조작, 초기화, 이벤트 리스너 등록 등의 절차가 필요하였지만  
AngularJS의 경우 컨트롤러를 생성하면서 스코프 객체를 결합하고 데이터와 동작을 정의하는 한번의 프로세스로 완료되었다.
  
<br><br>
## Testing

자바스크립트는 문법의 제약사항이 크지 않는 장점으로 매우 강력하지만 동시에 강력한 테스트셋들이 필요하다.  
Angular는 테스트를 쉽게하기 위한 많은 특징들을 가지고 있다.
  
<br>
***관심(또는 걱정 Concerns)의 분리***  
보통 단위테스트는 다음과 비슷한 질문에 대한 답을 찾고자 한다.  
* "내가 생각한 로직이 올바른가?"
* "정렬 함수는 데이터들을 올바른 순서로 정렬시켰나?"
  
위의 질문에 대한 답을 찾기 위해 테스트의 단위 코드들을 독립시키는 것은 매우 중요하다.  
예를 들어 정렬 함수를 테스트하는데 연관되는 DOM 엘리먼트들을 만들어 연관시키지 않길 원하고, 데이터들을 얻기위해 XHR 객체를 부르지 않길 원한다는 것이다.<br>  

전형적인 프로젝트의 이런 개별적인 함수들을 호출한다는 것은 분명히 어려울 수 있다. 왜냐면 개발자는 결국 XHR객체를 통해 요청을 보내고 데이터 응답을 받아서 정렬하고 DOM을 조작하는 등 일련의 과정에 대한 복합적인 걱정들을 하게 될것이니까.<br>  

Angualr는 이런 복합적인 관심과 걱정들을 쉽게 해결해주고자 한다. 그래서 XHR 객체의 요청을 위한 의존성주입(DI, Dependency Injection)을 제공하여 Mock 객체로 만들 수 있게 한다. 그리고 Model이 DOM을 조작하는 것에 의지하지 않고 테스트할 수 있도록 추상화를 제공한다.  
결론적으로, DOM 엘리먼트를 만들거나 엘리먼트의 상태를 확인한다던가, 또는 XHR 객체의 요청에서 데이터가 반환되기를 기다린다는 등의 것들에서 벗어나 독립적으로 테스트를 할 수 있다.
  
<br>
***With great power comes great responsibility***
> '큰 힘에는 큰 책임이 따른다.' - 영화 스파이더맨  

Angular는 테스트셋 작성을 고려하여 만들어졌지만, 여전히 개발자의 올바른 테스트를 요구한다.  
Angualr는 올바른 테스트를 최대한 쉽게 할 수 있도록 만들었지만 개발자가 테스트 가이드라인을 무시한다면 결국 테스트 불가능한 어플리케이션으로 끝날 것이다.
  
<br>
***Dependency Injection***  
Angular는 의존성 주입을 제공한다. 컴포넌트들간의 의존성을 Mock객체나 Stub구현으로 개발자가 원하는대로 만들어서 컴포넌트들의 테스트를 쉽게 한다. 다른 테스트들에 영향을 줄 수 있는 전역변수들과 같은 것들 없이 컴포넌트들이 쉽게 Mock객체화 되어 테스트기반을 이룰 수 있도록 한다.
  
<br>
***Angular application 테스트를 위한 추가적인 툴***
* [Karma](http://karma-runner.github.io/)
* [Jasmine](http://jasmine.github.io/1.3/introduction.html)
* Angular-mocks
  - Angular는 `ngMock`모듈을 제공한다. 단위 테스트에서 angular services를 mock과 inject하는데 사용한다.
  
<br>
***Testing Controller Example***  
```javascript
angular.module('app', [])
.controller('PasswordController', function PasswordController($scope) {
  $scope.password = '';
  $scope.grade = function() {
    var size = $scope.password.length;
    if (size > 8) {
      $scope.strength = 'strong';
    } else if (size > 3) {
      $scope.strength = 'medium';
    } else {
      $scope.strength = 'weak';
    }
  };
});
```
```javascript
describe('PasswordController', function() {
  beforeEach(module('app'));

  var $controller;

  beforeEach(inject(function(_$controller_){
    // The injector unwraps the underscores (_) from around the parameter names when matching
    $controller = _$controller_;
  }));

  describe('$scope.grade', function() {
    var $scope, controller;

    beforeEach(function() {
      $scope = {};
      controller = $controller('PasswordController', { $scope: $scope });
    });

    it('sets the strength to "strong" if the password length is >8 chars', function() {
      $scope.password = 'longerthaneightchars';
      $scope.grade();
      expect($scope.strength).toEqual('strong');
    });

    it('sets the strength to "weak" if the password length <3 chars', function() {
      $scope.password = 'a';
      $scope.grade();
      expect($scope.strength).toEqual('weak');
    });
  });
});
```
  
<br><br>
## Life Cycle

**Bootstrap** -> **Compile** -> **Runtime** 순서로 진행되는 과정.  
Angular application은 웹페이지가 브라우저에 로딩될 때마다 위와 같은 과정으로 진행된다.
  
<br>
####Bootstrap
angular사용을 위한 `<script>`태그
```html
<!doctype html>
<html xmlns:ng="http://angularjs.org" ng-app>
  <body>
    ...
    <script src="angular.js"></script>
  </body>
</html>
```
* `ng-app`을 어플리케이션 상단에 선언해주어야 한다. 보통은 angular가 자동으로 부트스트랩을 하기 위해 `html`태그에 선언한다.
  * `ng:`지시자를 사용하는 것은 조금 오래된 스타일인데 IE와의 호환성을 위해 xml을 포함시킨다.  
    (여기에는 angular의 역사적인 이유가 있다고 한다. 그렇지만 `ng:`의 사용은 사실 더이상 권장하지는 않는다.)
  
Angular의 초기화는 두가지로 나뉜다.  

1. `DOMContentLoaded` 이벤트 발생시 자동으로 초기화 한다.  (Automatic Initialization)  
2. `document.readState`가 `'complete'`될 때 초기화를 한다. (Manual Initialization)  

초기화 과정은 다음과 같다.  
![image](https://docs.angularjs.org/img/guide/concepts-startup.png)  

1. `ng-app`지시자를 확인한다.
2. 지시자와 함께 연관된 모듈들을 로드한다.
3. injector를 생성한다.
4. DOM을 컴파일 한다.
5. Dynamic DOM형태로 출력한다.

> 결론적으로 처음 렌더링된 static DOM은 angualr에 의해 컴파일되어 dynamic DOM이 되는 것이다.
  
<br>
#### Compile
static DOM -> dynamic DOM이 되는 과정은 두 부분으로 구성된다.  

1. static DOM을 순회하여 모든 지시자를 수집하는 부분. (Compile)  
2. 지시자와 스코프를 결합하는 부분. (Link)  
  - 스코프 모델에서의 데이터 변화는 뷰에 반영되고, 뷰가 사용자와의 상호작용을 통해 데이터가 변화되면 스코프 모델에 반영된다.
  - 이러한 방식이 스코프 모델을 SSOT로 만드는 것이다.

  
<br>
#### 런타임 데이터 바인딩 단계
페이지가 다시 로드될 때까지 계속해서 런타임 단계이다.  
컴파일 과정에서 링크를 통해 뷰와 스코프 모델은 결합되었다. 이 결합을 통해 스코프 모델의 데이터를 단일 소스로(SSOT) 활용하며 변화를 반영시킨다.
이때 데이터바인딩 방식이 앞서 설명한 Two-Way Data Binding이다.


<br><br>
# "AngularJS.. 나도 한 번 해볼까?"

    AngularJS 배우기 : 대화형 코스

> 원문<br>
[Learn AngularJS Page - http://www.codecademy.com/learn/learn-angularjs?utm_source=javascriptweekly&utm_medium=email](http://www.codecademy.com/learn/learn-angularjs?utm_source=javascriptweekly&utm_medium=email)

<br>
## File structure 
index.html  
**css**  
   - main.css  
  
**img**  
   - program-or-be-programmed.jpg  
   - the-book-of-trees.jpg  
  
**js**  
   - app.js  
   - **controllers**
       - MainController.js
   - **shared**
       - angular-mocks.js
       - angular-route.min.js  
       - angular.min.js  
  
(파일은 Learn AngularJS Page에서 확인 할 수 있다.)  

<br><br>
## Instruction  
1\. AngularJS Application 선언 ( *app.js* )  
```javascript
var app = angular.module('myApp', []);
``` 
  
2\. *index.html* 파일을 열고 \<body\>태그 수정  
```html
<body ng-app='myApp'>
```  
  
* *index.html* 전체
  
```html
<!doctype html>
<html>
  <head>
    <link href="http://s3.amazonaws.com/codecademy-content/projects/bootstrap.min.css" rel="stylesheet" />
    <link href='http://fonts.googleapis.com/css?family=Roboto:500,300,700,400' rel='stylesheet' type='text/css'>
    <link href="css/main.css" rel="stylesheet" />

    <!-- Include the AngularJS library -->
    <script src="js/shared/angular.min.js"></script>
  </head>
  <body ng-app="myApp">
    <div class="header">
      <div class="container">
        <h1>Book End</h1>
      </div>
    </div>

    <div class="main">
      <div class="container">
        <h1>  </h1>
      </div>
    </div>

    <div class="footer">
      <div class="container">
        <h2>Available for iPhone and Android.</h2>
        <img src="http://s3.amazonaws.com/codecademy-content/projects/shutterbugg/app-store.png" width="120px" />
        <img src="http://s3.amazonaws.com/codecademy-content/projects/shutterbugg/google-play.png" width="110px" />
      </div>
    </div>

    <!-- Modules -->
    <script src="js/app.js"></script>

    <!-- Controllers -->
    <script src="js/controllers/MainController.js"></script>

  </body>
</html>
```

3\. *js/controllers/MainController.js*  파일을 열고 아래 코드 작성.
```javascript
app.controller('MainController', ['$scope', function($scope) {
    $scope.title = 'Top Sellers in Books';
}]);
```

4\. *index.html* 수정.
```html
<!-- before -->
<div class='main'>
```  
```html
<!-- after -->
<div class='main' ng-controller='MainController'>
```

5\. *index.html*파일 안에 `<div class='main' ng-controller='MainController'>` 밑에 `<h1>`태그안에 title을 삽입해보기  
* 3번에서 $scope.title = 'Top Sellers In Books'라고 정의하였음.
```html
<h1>{{ title }} </h1>
```
  
<br><br>
## 동작 원리
1. *app.js* 에서 `MyApp`이라는 새로운 모듈을 만들었다. 하나의 모듈은 각각의 AngularJS 앱의 컴포넌트들을 가지고 있다.
  
2. *index.html* 에서 `<body ng-app='myApp'>`으로 수정하였다. = `ng-app` directive를 지정.
   `MyApp`이 `<body>` 엘리먼트에 속할 것이라는 것을 나타내면서 그 범위를 표시한것이다.  
   결론적으로, `ng-app` directive는 어플리케이션의 스코프를 정의하였다.
  
3. *MainController.js*에서 `MainController`라는 이름의 새로운 컨트롤러를 만들었다.  
   이 컨트롤러는 앱의 데이터들을 관리한다.  
   여기에서 `$scope`에 등록된 `title`은 문자열을 저장하기 위해 사용하였다.  
  
4. 그리고나서 *index.html* 에서 `<div class="main" ng-controller="MainController">`와 같이 수정하였는데,  
   `ng-controller`도 마찬가지로 directive로써 컨트롤러 스코프를 정의하였다.
   `Main Controller`안의 `$scope`에 프로퍼티를 등록하면 `<div class="main" ...>` 엘리먼트 안에서 사용할 수 있게 된다.
  
5. `<div class='main' ...>` 엘리먼트 안에서 `{{ title }}`표현식을 통해 `$scope.title`에 접근하였다.  
   이런 표현식들은 뷰에 데이터 값들을 보여주기 위해 사용된다.
  
6. `{{ title }}`의 값 'Top Sellers in Books'는 브라우저에서 확인할 수 있다.

> `MainController`와 *index.html* 양쪽에서 `$scope`에 접근할 수 있다.  
> 즉 `$scope`는 컨트롤러와 뷰사이의 커뮤니케이션을 담당했던 것이다. (Data Binding)

  <br>
