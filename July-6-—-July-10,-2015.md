# Weekly Magazine
* [Javascript Weekly] [Issue 240 — July 10, 2015](http://javascriptweekly.com/issues/240)
* [HTML5 Weekly] [Issue 196 — July 8, 2015](http://html5weekly.com/issues/196)
* [Node Weekly] [Issue 94 - July 9, 2015](http://nodeweekly.com/issues/94)

<br><br>
# Weekly Pick!
### React 배우기 - 1. 컨셉의 이해과 기본적인 사용법

Learning React.js: Getting Started and Concepts

> 원문<br>
https://scotch.io/tutorials/learning-react-getting-started-and-concepts

<br><br>

## 목차

- [소개](#소개)
- [React?](#react)
- [Virtual DOM](#virtual-dom)
- [코딩해보기](#코딩해보기)
- [기본 페이지 설정](#기본 페이지 설정)
- [기본](#기본)
- [JSX](#jsx)
- [Component](#component)
- [Props](#props)
- [Specs, Lifecycle & State](#specs-lifecycle--state)
- [State](#state)
- [Events](#events)
- [단방향 데이터 흐름](#단방향 데이터 흐름)
- [결론](#결론)

<br><br>

## 소개

이 글을 시작으로 React에 대한 튜토리얼을 다섯 장에 걸쳐 진행하려고 한다. 이 튜토리얼의 목표는 독자가 Facebook 의 React 라이브러리 사용에 숙달하여 실무에 바로 사용할 수 있게 하는 것이다.

실제로 코딩을 하기 전에 React의 기본 컨셉을 아는 것이 매우 중요하다. 이번 시간에는 이 부분에 대해 다룬다.

글에 앞서 React의 브라우저 지원범위는 기본 IE9이상 모던 브라우저이다. IE8이하는 별도의 플러그인을 추가해야 사용할 수 있다.

## React?

React는 Facebook이 개발한 UI라이브러리이다. 이 라이브러리를 이용하면 UI컴포넌트의 주요 기능인 사용자 인터렉션, 상태 관리를 쉽게 구현할 수 있다.

React는 Facebook의 서비스에 실제로 사용되고 있고 특히 Instagram.com 은 전체가 React로 개발되어 있다.

React 의 Key Feature는 특정 태스크를 클라이언트 뿐만 아닌 서버 사이드에서도 할 수 있다는 점이다. 서로 나눠서 수행하도록 하는 것도 가능하다.

또 Virtual DOM이라는 개념을 사용해 뷰의 갱신 시 실제로 변경이 이루어진 부분만 계산해 렌더링하고 있다. 때문에 개발되는 컴포넌트들은 JavaScript의 주요 성능 하락 요인으로 꼽히는 DOM조작이 최소화된다.

## Virtual DOM

사람을 표현하는 모델 객체를 가지고 있다고 생각해 보자. 이 객체는 사람이 가질 수 있는 특징들을 프로퍼티로 가지고 있고, 이 객체를 미러링해 ‘현재 상태’로 저장하고 있다. 이것이 React가 DOM을 가지고 있는 형태와 유사하다.

이제 이 객체의 몇 가지 프로퍼티가 변한다고 생각해 보자. 콧수염이 생기고, 멋진 구렛나루와 원빈의 눈빛을 가지게 되었다. React에서는 이 때 내부적으로 두 가지 기능이 동작한다.

먼저 변경점을 찾기 위한 알고리즘을 수행한다. 변경점을 찾고 나면 내부적으로 가지고 있는 DOM에서 변화가 이뤄진 부분만 재구성한다.

앞서 설명한 모든 DOM 조작은 실제 HTML의 DOM이 아닌 In-memory DOM에서 수행한다. 이렇게 모든 과정이 끝나면 이 변화만을 브라우저의 엘리먼트에 적용하는데 이 과정을 Reconcilation이라고 한다.

예를 들면 특정 텍스트 인풋에 값을 입력했을 때 텍스트 인풋의 부모 엘리먼트가 Reconcilation을 하지 않는 이상 입력 값은 유지된다.

이렇게 React가 Virtual DOM(fake DOM이라고도 한다)을 다루는 기능이 있기 때문에 서버 사이드에서도 같은 로직을 이용해 뷰를 만들 수 있다는 장점이 있다.

## 코딩해보기

React Starter Kit을 사용해 간단하게 코딩을 시작해 보자.

[React Starter Kit](http://facebook.github.io/react/downloads/react-0.11.2.zip)

또는 Facebook이 제공하는 JSFiddle을 Fork해 코딩해볼수도 있다.

[React JSFiddle](http://jsfiddle.net/vjeux/kb3gN/)

## 기본 페이지 설정

간단하게  코딩을 해보기 위해 React의 메인 파일인 react.js와 JSX 문법의 코드를 JavaScript로 변환해주는 JSXTransformer.js를 추가하자.

그 다음 script 태그 안에 코딩을 하면 되는데 이 때 `type`을 `text/jsx`로 하는 것이 이 코드가 React 기반이라는 것을 알리는 규칙이다.

```jsx
<!DOCTYPE html>
<html>
  <head>
    <script src="build/react.js"></script>
    <script src="build/JSXTransformer.js"></script>
  </head>
  <body>
    <div id="mount-point"></div>
    <script type="text/jsx">
      // React Code Goes Here
    </script>
  </body>
</html>
```

React에서 컴포넌트는 항상 특정 엘리먼트 내부에서만 동작하게 되어 있다. 때문에 예제에서는 `mount-point` 라는 id를 가진 division을 부모 컨테이너로 사용하도록 개발하고 있다.

지금은 파일이 잘 나눠진거 같지 않을 수 있지만 번들이 필요한 때가 오면 Webpack이나 Browserify 같은 의존성 관리 모듈을 사용해 나눌 수 있다. 그 전까지는 쉽게 코딩해보자.

## 기본

React의 기본 빌딩 블록들을 컴포넌트라고 한다. 정말 간단하게 만들어 보자.

```html
<script type="text/jsx">
    /** @jsx React.DOM */
    React.render(
        <h1>Hello, world!</h1>,
        document.getElementById('myDiv')
    );
</script>
```

위의 코드와 같이 HTML과 JS가 혼용된 문법은 처음 볼것이다. 이런 문법을 React에서 JSX형태라고 한다.

## JSX

문법이 이상하고 오류가 발생할꺼 같지만 그렇지 않다. 이는 JS에서 HTML처럼 태그를 사용할 수 있게 하기 위한 고민의 결과물이다.

이 HTML처럼 태그를 쓰는 부분은 단순 XML이다. 앞서 소개한 JSXTransformer 가 이 부분을 파싱하여 fake DOM으로 만들도록 변환해줄 뿐이다.

원한다면 JSX를 사용하지 않을수도 있다. 대신 같은 결과를 원한다면 다음과 같이 코딩하면 된다.

```jsx
React.render(
  React.DOM.h1(null, 'Hello, world!'),
  document.getElementById('myDiv')
);
```

이전의 코드 예제에서 코드의 첫 줄에 `/** @jsx React.DOM */` 주석을 볼 수 있는데. 이 주석은 이 파일은 마크업 생성에 있어 JSX를 사용하니 브라우저에서 실행되기 전에 변환이 필요하다는 뜻이다. 그러므로 JSX를 사용하려면 소스코드의 첫 줄에 항상 이 주석이 있어야 한다.

## Component

이전 코드 예제에서 사용한 `React.render` 메서드는 첫 번째 인자로 컴포넌트를 받고, 두 번째 인자로 컴포넌트 뷰의 컨테이너로 사용될 엘리먼트를 받는다.

예제에서는 단순하게 마크업만 생성했지만 `createClass` 메서드를 사용하면 커스텀 컴포넌트 클래스를 만들 수 있다. 이 메서드는 컴포넌트의 특성을 정의한 객체를 인자로 받는다. 아래의 코드를 보자.

```jsx
var MyComponent = React.createClass({
    render: function(){
        return (
            <h1>Hello, world!</h1>
        );
    }
});
```

위와 같이 MyComponent란 이름으로 만든 커스텀 클래스를 아래처럼 사용할 수 있다.

```jsx
React.render(
    <MyComponent/>,
    document.getElementById('myDiv')
);
```

##Props

컴포넌트를 정의할 때 “props”라 불리는 컴포넌트의 고유 속성들을 정의할 수 있다. 이 속성들은 컴포넌트에서 `this.props` 라는 구문을 통해 접근할 수 있다.

이 속성들은 동적 데이터 출력을 위해 렌더링 메서드에서도 역시 사용할 수 있다.

```jsx
var MyComponent = React.createClass({
    render: function(){
        return (
            <h1>Hello, {this.props.name}!</h1>
        );
    }
});

React.render(<MyComponent name="Handsome" />, document.getElementById('myDiv'));
```

## Specs, Lifecycle & State

render 메서드는 커스텀 컴포넌트 클래스를 만들 때 필수로 정의해야 하는 것이 기본 스펙이다. 이 외에도 옵션으로 지정할 수 있는 유용한 Spec들과 Lifecycle 메서드들이 있다.

#### Lifecycle Methods

- componentWillMount: 클라이언트와 서버 사이드에서 렌더링이 일어나기 직전에 딱 한 번 수행된다.
- componentDidMount: 클라이언트와 서버 사이드에서 렌더링이 일어난 직후에 딱 한 번 수행된다.
- shouldComponentUpdate: 컴포넌트가 업데이트되어야 하는지 여부를 결정하는 값을 반환한다.
- componentWillUnmount: 컴포넌트가 컨테이너에서 분리되기 직전에 수행된다.

#### Specs

- getInitialState: 컴포넌트의 초기 상태 값을 반환한다.
- getDefaultProps: props 가 제공되지 않을 때 사용할 기본값을 제공한다.
- mixins: 객체의 배열 형태이며 컴포넌트의 각 기능을 확장할 수 있다.

## State

모든 컴포넌트들은 `state`라는 객체와 앞서 설명한 `props`라는 객체를 가지고 있다. State는 `setState` 메서드를 이용해 값을 할당 할 수 있다.

`setState`를 호출하면 UI 업데이트가 수행되는데, 이는 React의 인터렉션에서 바늘과 실 같은 역할을 하고 있다. 초기 값을 지정하고 싶으면 Spec 의 `getInitialStats` 메서드를 옵션으로 전달하면 된다. 아래의 코드를 통해 확인하자.

```jsx
var MyComponent = React.createClass({
    getInitialState: function(){
        return {
            count: 5
        }
    },
    render: function(){
        return (
            <h1>{this.state.count}</h1>
        )
    }
});
```

## Events

React는 크로스 브라우징 처리가 된 이벤트 시스템을 가지고 있다. 이 이벤트들도 커스텀 컴포넌트를 만들 때 단순히 메서드로 전달하면 사용할 수 있다. 아래는 버튼을 누르면 state.count 를 증감하는 예제이다.

```jsx
/** @jsx React.DOM */
var Counter = React.createClass({
  incrementCount: function(){
    this.setState({
      count: this.state.count + 1
    });
  },
  getInitialState: function(){
     return {
       count: 0
     }
  },
  render: function(){
    return (
      <div class="my-component">
        <h1>Count: {this.state.count}</h1>
        <button type="button" onClick={this.incrementCount}>Increment</button>
      </div>
    );
  }
});

React.render(<Counter/>, document.getElementById('mount-point'));
```

## 단방향 데이터 흐름

React는 two-way 바인딩을 지원하는 AngularJS와 대조적으로, state와 props객체를 통해 데이터들이 단방향으로만 전달되는 구조이다.

그래서 여러 컴포넌트들이 재귀적으로 사용되는 경우 부모 컴포넌트에서 상태를 보고 필요의 경우 하위 컴포넌트로 전달하도록 관리를 해줘야 한다.

컴포넌트의 State는 UI 갱신이 필요할 때 `setState` 메서드를 사용해야 한다. 이 때 자식 컴포넌트에서 그 값을 사용해야 하는 경우 JSX마크업을 작성할 때 자식 컴포넌트의 props로 그 값을 전달해야 한다.

아래의 예제에서 FilteredList 클래스의 render 메서드에 `<List items={this.state.items}/>` 가 바로 그 내용이다.

```jsx
/** @jsx React.DOM */
var FilteredList = React.createClass({
  filterList: function(event){
    var updatedList = this.state.initialItems;
    updatedList = updatedList.filter(function(item){
      return item.toLowerCase().search(
        event.target.value.toLowerCase()) !== -1;
    });
    this.setState({items: updatedList});
  },
  getInitialState: function(){
     return {
       initialItems: [
         "Apples",
         "Broccoli",
         "Chicken",
         "Duck",
         "Eggs",
         "Fish",
         "Granola",
         "Hash Browns"
       ],
       items: []
     }
  },
  componentWillMount: function(){
    this.setState({items: this.state.initialItems})
  },
  render: function(){
    return (
      <div className="filter-list">
        <input type="text" placeholder="Search" onChange={this.filterList}/>
      <List items={this.state.items}/>
      </div>
    );
  }
});

var List = React.createClass({
  render: function(){
    return (
      <ul>
      {
        this.props.items.map(function(item) {
          return <li key={item}>{item}</li>
        })
       }
      </ul>
    )  
  }
});

React.render(<FilteredList/>, document.getElementById('mount-point'));
```

## 결론

여기까지 React의 기본을 확인했다. 시간 여유가 날 때 React와 JSX의 공식 API문서를 보면 이해하는 데 도움이 된다.

다음 글에서는 nodejs 의 Express 모듈을 사용하여 앞서 설명한 서버 사이드 뷰 렌더링과 클라이언트 사이드 뷰 렌더링에 대한 내용을 다룬다. 또 socket.io를 이용해 두 뷰 간 동기화에 대한 내용도 다룬다.