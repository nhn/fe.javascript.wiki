# Weekly Magazine
* [Javascript Weekly] [Issue 239 — July 3, 2015](http://javascriptweekly.com/issues/239)
* [HTML5 Weekly] [Issue 195 — July 1, 2015](http://html5weekly.com/issues/195)
* [Node Weekly] [Issue 93 - July 2, 2015](http://nodeweekly.com/issues/93)

<br><br>
# Weekly Pick!
### React.js를 소개합니다.

An Introduction to React.js

> 원문<br>
http://www.instrument.com/latest/an-introduction-to-react-js

<br><br>
React는 재사용 가능한  UI 컴포넌트를 만들기 위한 자바스크립트 프레임워크다. React는 쉽게 자신의 상태와 속성을 관리하고 동일한 데이터를 공유하는 다른 컴포넌트와의 동기화를 유지한다. React의 데이터 바인딩과 상태 관리는 동적 어플리케이션을 개발하는데 많은 도움이 된다.
<br><br>
우리 Instrument사에서는 최근에 React를 사용하여 프로젝트를 시작했는데, React는 매우 유용하면서도 빠른시간에 습득하는 것이 가능했다.
<br><br>
여기서는 React의 매우 기초적인 부분에 대해 다루고자 한다. 다른 애드온 내에서의 기능이나 nodeJS, Browserify와 함께 했을 때의 향상된 React에 관한 고급 정보는 [React문서](http://facebook.github.io/react/docs/getting-started.html)에서 찾을 수 있다.
<br><br>

### 주요 기능
#### 성능
React는 가상 DOM에서의 관리 보다, 브라우저의 실제 DOM에서 즉시 감시와 갱신을 할 때 더 잘 동작한다. 가상 DOM은 단순한 data가 아닌 렌더링된 콘텐츠 이기 때문이다. React는 변경된 조각에 대해 효율적인 반영이 가능하다. 변경이 수행되면, 갱신된 DOM은 최적의 성능을 보장하기 위해 requestAnimationFrame 같은 기능을 이용하여 효율적으로 다시 렌더링 하게된다.
<br><br>

#### JSX
다른 주요 기능은 XML과 유사한 JSX 언어다. React는 JSX없이도 사용은 가능하지만,
JSX를 사용하면 컴포넌트 마크업 작성과 이벤트 바인딩을 더욱 빠르게 처리할 수 있다.
<br><br>
React 문서에서는 JSX와 자바스크립트의 컴포넌트를 작성하는 차이를 보여주는 아주 좋은 예제를 제공한다. 먼저, 컴포넌트의 기본 render 메소드에서 DOM 엘리먼트를 생성과 출력하는 방법의 예제를 살펴보자.

```javascript
render: function() {
  return React.DOM.a({
    href: 'http://facebook.github.io/react'
  }, 'React');
}
```

위의 코드는 표준 앵커 태그를 아래와 같이 렌더링 해준다.

```html
<a href="http://facebook.github.io/react">React</a>
```

JSX로 동일한 앵커 태그를 렌더링 하기 위해서는 컴포넌트 기본 render 메소드 안쪽에 다음과 같은 코드를 작성하면 된다.

```javascript
render: function() {
  return <a href="http://facebook.github.io/react">React</a>;
}
```

JSX에서는 표준 HTML로만 작성된 것을 확인할 수 있다. 이를 위해 JSX 인터프리터는 DOM 엘리먼트의 innerHTML 속성을 변경하지 않는다. 단지 렌더되는 실제 DOM노드를 표현하기만 한다. 이는 속성, 상태의 전달과 JSX객체 이벤트 바인딩에도 허용된다. 다음은 해당 예제다.

```javascript
clickHandler: function() {
  console.log('Hello');
},

render: function() {
  return <a href="http://facebook.github.io/react"
            onClick={this.clickHandler}>React</a>;
}
```

코드에서 보면 이벤트 바인딩 메소드가 엘리먼트 인라인에서 수행되는 것 같지만, JSX는  단지 실제 DOM 노드의 참조를 만드는 인터프리터 역할만 한다. 거기에는 컴포넌트에 결합 가능한 원천적으로 정규화된 이벤트 핸들러들이 다양하게 존재한다. 이들은 실제 HTML로 렌더링 되지 않는다.  React에서 지원하는 이벤트의 전체 목록은 [http://facebook.github.io/react/docs/events.html](http://facebook.github.io/react/docs/events.html) 에서 확인 할 수 있다. 
<br><br>
코드 작성 시 JSX 문법 사용이 수월하다면,  환상적이면서도 빠른 컴포넌트 개발이 가능해 질 것이다.
<br><br>

#### 한 방향 데이터 흐름
전통적인 MVC 프레임워크에서, 다른 뷰들간에는 응용프로그램의 크기와 복잡도가 증가함에 따라 데이터 동기화 유지가 어렵다고 서로 이야기 할 수 있을 것이다. React는 다운스트림 데이터만을 지원하기 위해서 만들어졌다. 이는 서로간의 데이터 처리보다 업스트림으로 부터의 데이터만을 받아들이는 불변의 컴포넌트를 갖기 위함이다. 이것은 컴포넌트간에 주의를 기울여 동기화를 유지하는 정규 데이터 소스를 훨씬 쉽게 생성할 수 있게 한다.
<br><br>

데이터 어딘가의 업스트림이 업데이트될 때, 그 데이터를 활용하는 컴포넌트는 변화를 반영하기 위해 자동으로 재렌더링을 하게 될 것이다. 이 데이터 바인딩 스타일을 지원하기 위해, React는 MVC의 대안인 Flux라 불리는 방법론을 사용한다. Flux의 개요와 어플리케이션의 설계방법에 대한 정보는 [React문서](http://facebook.github.io/react/docs/flux-overview.html)에서 찾을 수 있다.
<br><br>

### 데모
사용중인 다른 컴포넌트를 갱신하는 단순 입력 폼 구축에서 이전에 논의된 개념을 사용해보겠다. 이번 데모의 목적은 상태 업데이트 방법과 데이터 바인딩 그리고 이벤트 동작 대해 보여주는 것이다.

#### 첫번째 단계
우선, 입력 내용을 반영하기 위한 입력 폼과 DOM엘리먼트를 자리잡기 위해 컴포넌트를 생성한다. JSX를 사용해야 한다는 것과 인접한 JSX 컴포넌트들은 ```<div>```태그로 부모 DOM 엘리먼트내에 그룹화 해야 한다는 사실을 기억해야 한다.

```javascript
var InputDemo = React.createClass({
  render: function() {
    return <div>
      <input type="text" />
      <ContentArea />
    </div>;
  }
});
```

#### 다른 컴포넌트 생성하기
먼저 작성한 코드는 첫번째 컴포넌트인 ContentArea의 정의 없이는 실제로 동작하지 않는다. 아래는 동작하는 코드다.

```javascript
var InputDemo = React.createClass({
  render: function() {
    return <div>
      <input type="text" />
      <ContentArea />
    </div>;
  }
});

var ContentArea = React.createClass({
  render: function() {
    return <div></div>;
  }
});
```

#### 상태 만들기
아직까지는 별로 재미없다. 빈 입력폼 이후에 페이지에 렌더링 된 것은 아무것도 없다. 이제 첫번째 컴포넌트 안에서 상태를 관리할 수 있는 방법을 살펴보겠다.

```javascript
var InputDemo = React.createClass({
  getInitialState: function() {
    return {
      hasContent: false,
      content: ''
    }
  },

  render: function() {
    return <div>
      <input type="text" />
      <ContentArea />
    </div>;
  }
});
```

지금 초기 상태를 갖고 있긴 하지만, 그것을 어떻게 갱신시킬까? 또한 그것으로 무엇을 할 수 있을까? CSS 셀렉터를 이용해 활성화 비활성화 상태 스타일을 할 수 있다. 콘텐츠 자체의 상태는 결국 ContentArea 컴포넌트에 사용될 수 있다.

```javascript
var InputDemo = React.createClass({
  getInitialState: function() {
    return {
      hasContent: false,
      content: ''
    }
  },

  render: function() {
    var classes = this.state.hasContent ?
      'active' :
      'inactive';
    return <div className={classes}>
      <input type="text" />
      <ContentArea />
    </div>;
  }
});
```

이것은 컴포넌트에서 상태를 사용하는 방법의 매우 기초적인 예제다. 이 경우에는, 컴포넌트안에 감싸고있는 ```<div>```는 상태에 기반하여 className을 할당받는다. JSX 안쪽에서는  if/else 분기문을 대신하여 3항 연산자를 사용해야 한다.

#### 상태 변경
현재, 상태를 사용하여 렌더링 변화를 주고 있다. 상태 변경이 필요할 때에는 setState 네이티브 메소드를 사용하면 된다. 이제, onChange이벤트를 통해 입력을 검출해 내는 방법을 시도해 보겠다.

```javascript
var InputDemo = React.createClass({
  getInitialState: function() {
    return {
      hasContent: false,
      content: ''
    }
  },

  changeHandler: function(e) {
    this.setState({content: e.target.value});
    this.setState({hasContent: this.state.content !== ''});
  },

  render: function() {
    var classes = this.state.hasContent ?
      'active' :
      'inactive';
    return <div className={classes}>
      <input type="text" onChange={this.changeHandler} />
      <ContentArea />
    </div>;
  }
});
```

```<input />```필드에 change이벤트가 발생하면, InputDemo의 상태는 입력창에 내용이 있을 경우에는 true, 아닌 경우에는 false일 것이다.

#### 데이터 전달
몇가지 기본적인 상태를 갖고 있기는 하지만, 여전히 ContentArea 컴포넌트에서 데이터를 얻어야 한다. 이 경우에는 콘텐츠의 상태를 전달하면 된다.

```javascript
render: function() {
  var classes = this.state.hasContent ?
    'active' :
    'inactive';
  return <div className={classes}>
    <input ref="textInput" type="text"
           onChange={this.changeHandler} />
    <ContentArea content={this.state.content} />
  </div>;
}
```

#### 데이터 사용
ContentArea 컴포넌트 안쪽에서, this.props.content를 사용하여 content라는 내부 속성에 접근할 수 있다. 이 속성은 상위의 어딘가로부터 상속받았기 때문에, 변경될 가능성이 있다. 컴포넌트의 속성이나 상태가 변경될 때에는 자동으로 재렌더링을 하게 된다. 이것이 입력시에 콘텐츠가 업데이트 되는 이유이다.

```javascript
var ContentArea = React.createClass({
  render: function() {
    return <div>
      <p>{this.props.content}</p>
    </div>;
  }
});
```

#### 모두 함께 퍼팅
여기에 지금까지 작업했던 작은 앱의 모든 것을 모아두었다. 마지막으로 할 일은 React의 renderComponent 메소드를 호출하고, React 코드로 렌더링된 페이지에 InputDemo 컴포넌트와 DOM 엘리먼트를 전달하는 것이다. ```<body>```에 렌더링 했다고 가정해 보자. JSX 주석 블럭을 포함하는 것을 잊으면 안된다. 이는 JSX 파싱을 위해 필요하다.

```javascript
/** @jsx React.DOM */

var InputDemo = React.createClass({
  getInitialState: function() {
    return {
      hasContent: false,
      content: ''
    }
  },

  changeHandler: function(e) {
    this.setState({content: e.target.value});
    this.setState({hasContent: this.state.content !== ''});
  },

  render: function() {
    var classes = this.state.hasContent ?
      'active' :
      'inactive';
    return <div className={classes}>
      <input type="text"
             onChange={this.changeHandler} />
      <ContentArea content={this.state.content} />
    </div>;
  }
});

var ContentArea = React.createClass({
  render: function() {
    return <div>
      <p>{this.props.content}</p>
    </div>;
  }
});

React.renderComponent(<InputDemo />, document.body);
```

### 최종 노트
여기서는 React 운영 과 목적에 대한 기본적인 이해와 함께, 프로젝트를 진행하면서 필요로 하는 것에 대해 얻을 수 있었다. 다시 한번 말하지만, [React 사이트](http://facebook.github.io/react/index.html)는 프로젝트 설정과 코딩에 필요한 모든 정보를 제공하고 있다.

<br><br>
> 역: 원문에서 제공하는 예제 코드 실행 링크입니다.<br>
http://codepen.io/bhefter/pen/gnfew