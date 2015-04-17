# Weekly Magazine
* [Javascript Weekly] [Issue 226 - April 3, 2015](http://javascriptweekly.com/issues/226)
* [HTML5 Weekly] [Issue 182 - April 1, 2015](http://html5weekly.com/issues/182)
* [Node Weekly] [Issue 80 - April 2, 2015](http://nodeweekly.com/issues/80)

<br><br>
# Weekly Pick!

    AngularJS 배우기 : 대화형(상호 작용하는) 코스

> 원문<br>
Learn AngularJS Page - http://www.codecademy.com/learn/learn-angularjs?utm_source=javascriptweekly&utm_medium=email

### Learn
AngularJS는 웹 어플리케이션을 간단하게 만들고 쉽게 유지할수 있도록 하기 위한 자바스크립트 웹 프레임워크이다.  
간단한 AngularJS 앱을 만들고 이후 이를 좀더 다양한 기능의 앱으로 만들기 위한 몇몇 단계를 갖는다.  
이 단계적인 과정을 통해 자신만의 AngularJS 앱들을 만들 수 있게 될 것이다.  

### File structure 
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
  
(파일은 Learn AngularJS Page에서 받을 수 있다.)
  
  
### Instruction  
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

5\. *index.html*파일 안에 \<div class='main' ng-controller='MainController'\> 밑에 \<h1\>태그안에 title을 삽입해보기  
* 3번에서 $scope.title = 'Top Sellers In Books'라고 정의하였음.
```html
<h1>{{ title }} </h1>
```
  
### 동작 원리
1. *app.js* 에서 **MyApp**이라는 새로운 모듈을 만들었다. 하나의 모듈은 각각의 AngularJS 앱의 컴포넌트들을 가지고 있다.
  
2. *index.html* 에서 \<body ng-app='myApp'\>으로 수정하였다. **ng-app**을 directive라 부른다.  
   이는 **MyApp**이 \<body\> 엘리먼트에 속할 것이라는 것을 나타내면서 ***어플리케이션 스코프***를 정한다.  
   즉, **ng-app** directive는 ***어플리케이션 스코프***를 정의하기위해 사용한 것이다.  
  
3. *MainController.js*에서 **MainController**라는 이름의 새로운 컨트롤러를 만들었다. 이 컨트롤러는 앱의 데이터들을 관리한다.  
   여기에서 **$scope**에 등록된 **title**이라는 프로퍼티(속성)는 문자열을 저장하기 위해 사용하였다.  
  
4. 그리고나서 *index.html* 에서 \<div class="main" ng-controller="MainController"\>으로 수정하였는데,  
   **ng-controller**가 **ng-app**과 같이 하나의 directive로써 컨트롤러 스코프를 정의하기 위해 사용된 것이다.  
   즉, **Main Controller**안의 **$scope**에 프로퍼티를 등록하면 \<div class="main" ...\> 태그에서 사용할 수 있게된다.
  
5. \<div class='main' ...\>  태그 안에서 ***{{ title }}***표현을 통해 **$scope.title**에 접근하였다.  
   ***{{ title }}***를 표현식(Expression)이라고 부른다. 이러한 표현식들은 페이지에 값들을 보여주기 위해 사용된다.
  
6. ***{{ title }}***의 값 'Top Sellers in Books'는 브라우저에서 확인할 수 있다.

> **MainController**와 *index.html* 양쪽에서 **$scope**에 접근할 수 있다.  즉  **$scope**는 컨트롤러와 뷰사이의 커뮤니케이션을 담당한다.

<br><br>
# JavaScript Weekly

    JavaScript Weekly                                     Issue 226 — April 3, 2015

> 원문<br>
http://javascriptweekly.com/issues/226

<br>
#### [TypeScript의 성공?](http://developer.telerik.com/featured/the-rise-of-typescript/?utm_source=javascriptweekly&utm_medium=email)  
TypeScript + AngularJS 발표의 중요성,  
TypeScript가 결국 자바스크립트 솔루션 컴파일의 주류가 되는 이유


<br>
#### [ECMAScript 6 특징 요약과 비교](http://es6-features.org/?utm_source=javascriptweekly&utm_medium=email#BlockScopedConstants)  
code example - ES6의 34가지 주요 차이점 혹은 특징

<br>
#### [Babel 5.0.0 릴리즈](http://babeljs.io/blog/2015/03/31/5.0.0/?utm_source=javascriptweekly&utm_medium=email)  
Babel은 ES6+ 를 ES5로 변환해주는 transpiler,  
([transpiler - Source-to-Source compiler](http://en.wikipedia.org/wiki/Source-to-source_compiler))  
현재 몇몇 React 최적화와 3가지 새로운 ES7의 제안: 데코레이터, 클래스 속성, export 확장(export extensions)을 포함하였다.  
당신이 자바스크립트의 미래와 함께 일하길 원한다면 Babel은 훌륭한 선택이 될것이다.


<br>
#### [온라인/생생한 워크샵: Jafar Husain과 함께하는 비동기 자바스크립트](https://frontendmasters.com/workshops/async-javascript/)  
비동기 프로그램을 만들고 관리하는 방법을 배우는것은 실질적인 자바스크립트 프로그래머가 되는데 아마도 가장 중요한 부분일것이다.  
친숙한 배열 메서드를 사용하여 비동기 프로그램을 만드는것을 놀랄만큼 잘 나타낸다.

<br>
#### [Airbnb의 ES6스타일 가이드](https://github.com/airbnb/javascript/tree/es6?utm_source=javascriptweekly&utm_medium=email)  
ES5 버전은 인기있었지만 지금은 ES6버전이다.

<br>
#### [Angular 2 렌더링 아키텍처](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic?viewopt=127&pli=1#)  
Google Doc은 Angular 2 개발에 렌더링 아키텍처의 목적과 디자인적 접근법에 대한 개요를 작성했다.  

<br>
#### [Amok: Javascript 실시간 작성](http://amokjs.com/?utm_source=javascriptweekly&utm_medium=email)  
(코딩할때 실시간으로 브라우저가 스스로 수정된 코드 업데이트)  
크로스 플랫폼, 빠른 프로토타이핑을 위한 오픈소스 커맨드라인 도구.
파일의 수정사항, 전처리기, 컴파일, 번들을 모니터링하고 새로고침.

<br>
#### [AngularJS 배우기: 대화형(상호작용하는) 코스(과정)](http://amokjs.com/?utm_source=javascriptweekly&utm_medium=email)  
많은 이슈들로써 연관되어있는데, 3번째 Angular JS 인터렉티브 무료 과정은 코드아카데미에서 진행.
Angular 1.x에 집중.
  
  
  
  
  


  
***