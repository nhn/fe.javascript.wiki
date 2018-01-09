## Weekly Magazine
* 위클리 매거진들은 연말 연시로 인해 추가 업데이트 없이 전주와 동일합니다. 
* [Javascript Weekly] [Issue 367 — January 5, 2018](http://javascriptweekly.com/issues/367)
* [FrontEnd Focus] [Issue 321 — December 20, 2017](https://frontendfoc.us/issues/321)
* [Node Weekly] [Issue 219 — December 21, 2017 ](https://nodeweekly.com/issues/219)

## Weekly Pick!
> 원글 : https://medium.com/@pddivine/bitcoin-mining-under-the-hood-an-example-in-javascript-e90ad99c6713

# Render Prop 을 사용하자!

몇달 전에 나는 이런 내용을 [트위터에 올렸다](https://twitter.com/mjackson/status/885910701520207872?ref_src=twsrc%5Etfw&ref_url=https%3A%2F%2Fcdb.reacttraining.com%2Fmedia%2F81d51832a444ecc437fa9288cc33d28a%3FpostId%3D50de598f11ce).

> 나는 일반 컴포넌트와 render prop을 이용해서 당신이 HOC로 하고 있는 무엇이든 할 수 있다. 덤벼라 (Come fight me).

나는 많은 리액트 코드베이스에서 재사용을 위해 사용되고 있는 유명한 방식인 HOC(Higher Order Component) 패턴이 일반 컴포넌트와 “render prop” 으로 100% 대체될 수 있다고 제안했다. “덤벼라” 라고 했던 부분은, 나머지 리액트 커뮤니티를 친근하게 비꼬면서 좋은 토론을 이끌어내려 했던 것이었는데,  결국 나는 내가 말하고자 하는 바를 140글자 내에 온전히 표현할 수 없는 무능력함에 절망할 수 밖에 없었다. 대신에 나는 좀더 긴 글을 써서 기존의 글을 재평가 받기로 결심했다.

[타일러](https://twitter.com/tylercollier)가 2주 전 나에게 [Phoenix ReactJS 밋업](https://www.meetup.com/Phoenix-ReactJS/events/242296327/)에서 발표를 해달라고 요청했을 때, 나는 이 생각을 좀더 발전시킬 좋은 기회라고 생각했다. 그 주에 이미 나는 [리액트 기초와 상급 리액트 워크샵](https://reacttraining.com/)을 위해 Phoenix에 있을 예정이었고, [4월에 그곳에서 강연을 했던](https://www.youtube.com/watch?v=hEGg-3pIHlE) 내 사업 파트너인 [Ryan](https://medium.com/@ryanflorence)으로부터 그 밋업에 대한 좋은 이야기를 들었었다.

그 밋업에서, 나는 내가 생각할 수 있는 가장 자극적인 (click-bait-y) 제목: *다시는 HOC를 만들지 마라* 로 발표를 했다. 이 발표는 [Phoenix ReactJS 의 유튜브 채널](https://www.youtube.com/watch?v=BcVAq3YFiuc)에서 볼 수 있다.

다음 이어질 내용은 위의 영상보다 글로 읽고 싶은 사람들을 위해 이 발표를 간략하게 요약한 것이다. 하지만 진지하게 말해서, 영상을 보기를 권한다. 더 재미있을 것이다 :)

만약 영상을 보지 않고 글을 읽기 시작했는데, 내가 무슨 말을 하는지 잘 모르겠다면, 부디 영상을 보기를 바란다. 말로 전달할 때 훨씬 많은 뉘앙스가 담겨 있다!

## 믹스인의 문제점들

나는 HOC가 해결하려고 하는 주된 문제인 **코드 재사용**에 대해 논의하면서 발표를 시작했다.

React.createClass 를 사용하던 2015년 쯤으로 돌아가보자. 마우스의 위치를 트랙킹하면서 화면에 출력해주는 간단한 리액트 앱을 만들었다고 가정해 본다면, 코드는 아마 다음과 같을 것이다.

```js
import React from 'react'
import ReactDOM from 'react-dom'

const App = React.createClass({
  getInitialState() {
    return { x: 0, y: 0 }
  },

  handleMouseMove(event) {
    this.setState({
      x: event.clientX,
      y: event.clientY
    })
  },

  render() {
    const { x, y } = this.state

    return (
      <div style={{ height: '100%' }} onMouseMove={this.handleMouseMove}>
        <h1>The mouse position is ({x}, {y})</h1>
      </div>
    )
  }
})

ReactDOM.render(<App/>, document.getElementById('app'))
```

이제, 다른 컴포넌트에서도 마우스의 위치를 트랙킹하길 원한다고 상상해보자. `<App>` 에서 어떤 코드를 재사용할 수 있을까?

`createClass` 패러다임에서는 코드 재사용을 믹스인이라고 불리는 기법으로 해결했다. `MouseMixin` 을 만들어서 누구든 마우스 위치를 트랙킹할 수 있도록 해 보자.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// 이 믹스인은 마우스 위치를 트랙킹하기 위해 필요한 코드들을 담고 있다.
// 다른 컴포넌트들에서 쉽게 공유할 수 있도록, 믹스인 형태로 작성되었다.
const MouseMixin = {
  getInitialState() {
    return { x: 0, y: 0 }
  },

  handleMouseMove(event) {
    this.setState({
      x: event.clientX,
      y: event.clientY
    })
  }
}

const App = React.createClass({
  // 믹스인 사용하기!
  mixins: [ MouseMixin ],

  render() {
    const { x, y } = this.state

    return (
      <div style={{ height: '100%' }} onMouseMove={this.handleMouseMove}>
        <h1>The mouse position is ({x}, {y})</h1>
      </div>
    )
  }
})

ReactDOM.render(<App/>, document.getElementById('app'))
```

문제는 해결됐다. 그렇지 않나? 이제 누구든 쉽게 `MouseMixin`을  자신의 컴포넌트 클래스에 “첨가(mix in)”해서 `this.state`에 있는 `x`와 `y` 값을 얻을 수 있다!

## HOC는 새로운 믹스인이다.

이후, 작년(2016년)에 ES6 클래스가 출현했고, 리액트 팀은 `createClass` 대신에 ES6 클래스를 쓰기로 결정했다. 이는 현명한 판단이었다. 자바스크립트가 이미 내장된 클래스 모델을 갖고 있는데 누가 자신만의 것을 만들기를 원하겠는가?

하지만 문제가 하나 있었는데, **ES6 클래스는 믹스인을 지원하지 않는다** 는 것이었다. 또한 믹스인은 ES6의 클래스 명세에 속하지 않는다는 사실 외에 다른 문제점들도 갖고 있었는데, 이는 [리액트 블로그에 있는 Dan의 글](https://facebook.github.io/react/blog/2016/07/13/mixins-considered-harmful.html)에 상세하게 설명되어 있다.

요약하자면, 믹스인의 문제점들은 :

* **ES6 클래스** : 믹스인을 지원하지 않는다.
* **간접성 (Indirection)** : state를 변경하는 믹스인은 state가 어디서 왔는지를 파악하기 어렵게 만들며, 특히 하나 이상의 믹스인이 있는 경우 더 문제가 된다.
* **네이밍 충돌** : 두 개의 믹스인이 state의 동일한 부분을 변경하려고 하면 서로를 덮어쓸 수도 있다. `createClass` API는 2개의 믹스인이 동일한 키를 참조하는 `getInitialState`를 갖고 있을 때 경고를 주는 검사 로직을 포함하고 있었지만, 완벽한 방어책은 아니었다.

그래서 믹스인을 사용하는 대신, 리액트 커뮤니티의 많은 사람들은 결국 코드 재사용을 위해 HOC(Higher Order Component)로 알려진 대안적인 기법에 정착했다.
이 패러다임에서 코드는 [데코레이터](https://en.wikipedia.org/wiki/Decorator_pattern)와 유사한 방식으로 재사용된다.
먼저 렌더링될 대부분의 마크업들을 정의한 컴포넌트를 만들고, 공유할 행위들을 담고 있는 다른 컴포넌트들로 감싸면 된다.
필요한 행위들을 "첨가(mixing in)" 하는 대신, 컴포넌트를 장식(decorate)하면 되는 것이다! 😎

```js
import React from 'react'
import ReactDOM from 'react-dom'

const withMouse = (Component) => {
  return class extends React.Component {
    state = { x: 0, y: 0 }

    handleMouseMove = (event) => {
      this.setState({
        x: event.clientX,
        y: event.clientY
      })
    }

    render() {
      return (
        <div style={{ height: '100%' }} onMouseMove={this.handleMouseMove}>
          <Component {...this.props} mouse={this.state}/>
        </div>
      )
    }
  }
}

const App = React.createClass({
  render() {
    // 직접 state를 관리하는 대신, prop을 통해 마우스 위치를 전달받는다!
    const { x, y } = this.props.mouse

    return (
      <div style={{ height: '100%' }}>
        <h1>The mouse position is ({x}, {y})</h1>
      </div>
    )
  }
})

// 단순히 컴포넌트를 withMouse로 감싸기나 하면 마우스 prop를 사용할 수 있다!
const AppWithMouse = withMouse(App)

ReactDOM.render(<AppWithMouse/>, document.getElementById('app'))
```

이는 ES6 클래스의 눈부시게 새로운 세상에서 코드 재사용의 문제를 우아하게 해결한 좋은 방법이었으며, 리액트 커뮤니티에서 상당수가 채택하였다.

이 시점에서 잠깐 멈추고 질문을 던져보겠다. HOC로 전환해서 무엇을 얻을 수 있을까? 우리는 믹스인에 있던 문제들을 해결했을까?

살펴보자.

* **ES6 클래스** : 그렇다! 여기는 전혀 문제가 없다. ES6 클래스로 만들어진 컴포넌트는 HOC와 함께 사용될 수 있다.
* **간접성** : 여전히 믹스인을 사용할 때와 동일한 간접성의 문제가 있다. state가 어디서 오는지를 알아야 하는 대신, 어떤 prop이 어떤 HOC에 의해 제공되는지에 대해서 알아야 한다는 것만 다를 뿐이다.
* **네이밍 충돌** : 불행하게도, 이 문제도 여전히 존재한다. 동일한 prop명을 사용하는 두 개의 HOC는 충돌할 수 있으며, 하나가 다른 하나를 덮어쓸 수 있다. 이 경우는 좀 더 교묘한데, 리액트는 prop 이름 충돌에 대해 경고를 해 주지 않기 때문이다. 😳

믹스인과 HOC가 공유하는 또 다른 문제는, 이들이 동적인 조합 대신에 정적인 조합을 이용한다는 점이다. 스스로에게 질문해보자: HOC 패러다임에서 조합이 발생하는 곳은 어디인가?
정적 조합은 컴포넌트 클래스가 생성될 때 단 한 번 발생한다. (위의 예제에서 `AppWithMouse`가 생성될 때)

`render` 메소드 내에서는 믹스인이나 HOC를 사용하지 않는데, 사실 리액트의 *동적* 조합 모델에서 중요한 부분은 `render` 메소드이다.
`render` 메소드 내에서 조합을 하게 되면 리액트 전체 생명 주기의 모든 이점을 누릴 수 있다.
이 부분은 미묘한 내용이라 나중에 또다른 블로그 글을 통해 설명해야 할 것 같은데, 지금은 논점을 벗어난 것 같다. 😅

정리하자면 : HOC를 ES6 클래스와 함께 사용하는 것은 `createClass`와 믹스인을 사용할 때 갖고 있던 문제들을 그대로 가진 채 방식만 약간 변경되었을 뿐이다.

새로운 믹스인에 세계에 온 것을 환영한다!

이러한 단점들 뿐만 아니라, HOC는 기존에 존재하는 컴포넌트에 추가하는 방식이 아닌, 새로운 컴포넌트를 만들어서 감싸는 방식이기 때문에 **더 많은 불필요한 코드들을 만들어낸다**.
HOC로부터 반환되는 컴포넌트는 자신이 감싸고 있는 컴포넌트와 유사하게 동작해야 한다. (한가지 예로, 동일한 props를 넘겨 받아야 함) 이 사실 하나만으로도 HOC를 만들기 위해서 많은 장황한 코드들이 필요해진다.

내가 말하는 내용의 좋은 예제를 [React Router](https://github.com/ReactTraining/react-router)에 포함된 [`withRouter` HOC](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/modules/withRouter.js)에서 찾을 수 있을 것이다.
[prop 전달](https://github.com/ReactTraining/react-router/blob/f77440ec9025d463c6713039ab1a6db1faca99bb/packages/react-router/modules/withRouter.js#L14), [`wrappedComponentRef`](https://github.com/ReactTraining/react-router/blob/f77440ec9025d463c6713039ab1a6db1faca99bb/packages/react-router/modules/withRouter.js#L22),[`감싸진 컴포넌트의 정적 프라퍼티 끌어올리기`,](https://github.com/ReactTraining/react-router/blob/f77440ec9025d463c6713039ab1a6db1faca99bb/packages/react-router/modules/withRouter.js#L25) 그리고 다른 것들 모두가 리액트 라이브러리에 HOC를 장착하기 위해 필요한 춤의 일부이다.

## Render Props

믹스인과 HOC의 단점들을 피할 수 있는 또다른 코드 재사용 기법이 있다. [React Training](https://reacttraining.com/)에서, 우리는 이 기법을 "Render Props" 라고 부른다.

내가 처음 render prop을 본 건 React Europe에서 [Cheng Lou](https://medium.com/@chenglou)의 [react-motion 발표](https://www.youtube.com/watch?v=1tavDv5hXpo)를 볼 때였는데,
삽입된 애니메이션 값들을 부모 컴포넌트와 공유하기 위해 사용하는 `<Motion Children>` API에서 사용되고 있었다. 이 기법을 정의해 보라고 한다면, 이렇게 말 할 수 있을 같다.

> render prop은 컴포넌트가 무엇을 렌더링해야 할지를 알기 위해 사용하는 함수 prop 이다.

더 일반적으로 말하자면, 아이디어는 다음과 같다. 행위를 공유하기 위해 "첨가(mixing in)" 하거나 컴포넌트를 장식하는 대신에, **그저 상태를 공유하기 위해 사용할 수 있는 함수 prop를 이용해서 일반 컴포넌트를 렌더링하면 된다.**

위의 예제를 이어가보면, `withMouse` HOC를 단순화하여 함수 형식의 `render` prop을 받는 일반 `<Mouse>` 컴포넌트로 만들 수 있다. 그러면 `<Mouse>`의 `render` 메소드 내에서, 무엇을 렌더링할 지를 알기 위해 해당 prop을 사용할 수 있다!

```js
import React from 'react'
import ReactDOM from 'react-dom'
import PropTypes from 'prop-types'

// HOC를 사용하는 대신에 일반 컴포넌트와
// render prop을 사용해서 코드를 공유할 수 있다!
class Mouse extends React.Component {
  static propTypes = {
    render: PropTypes.func.isRequired
  }

  state = { x: 0, y: 0 }

  handleMouseMove = (event) => {
    this.setState({
      x: event.clientX,
      y: event.clientY
    })
  }

  render() {
    return (
      <div style={{ height: '100%' }} onMouseMove={this.handleMouseMove}>
        {this.props.render(this.state)}
      </div>
    )
  }
}

const App = React.createClass({
  render() {
    return (
      <div style={{ height: '100%' }}>
        <Mouse render={({ x, y }) => (
          // render prop이 여기서 렌더링에 필요한 상태를 전달해준다.
          <h1>The mouse position is ({x}, {y})</h1>
        )}/>
      </div>
    )
  }
})

ReactDOM.render(<App/>, document.getElementById('app'))
```

이 부분을 이해하기 위한 중요한 개념은 `Mouse` 컴포넌트가  `render` prop을 통해 자신의 상태를 필수적으로 `<App>` 컴포넌트에게 노출한다는 점이다. 그러므로 `<App>`은 그 상태를 이용해 원하는 무엇이든 렌더링할 수 있다. 멋지지 않은가. 😎

이 시점에서 명확히 해야 할 것 같은데, "children as a function" 은 이와 정확히 동일한 개념이며,  단지 `render` prop 대신에 `children` 을 사용하는 것이 다를 뿐이다.
내가 "render prop" 이라고 말하는 것은 prop 의 이름이 무조건 `render` 이어야 한다는 것이 아니라, 렌더링할 때 사용할 수 있는 prop을 갖는 것에 대한 개념을 말하는 것이다. 😅

이 기법은 믹스인과 HOC가 갖고 있던 모든 문제들을 피할 수 있다.

* **ES6 클래스** : 그렇지, 문제 없다. ES6 클래스로 만들어진 컴포넌트에서 render prop을 사용할 수 있다.
* **간접성** : state나 prop이 어디서 오는지에 대해 알아낼 필요가 없다. render prop의 인자 목록에서 확인할 수 있다.
* **네이밍 충돌** : 자동으로 프라퍼티명이 합쳐지는 방식이 아니므로, 네이밍 충돌이 발생할 여지가 없다.

또한 render prop은 다른 컴포넌트를 감싸거나 장식하는 것이 아니기 때문에, 전혀 추가적인 코드가 필요 없다. 그냥 단순히 함수일 뿐이다!
사실, 만약 타입스크립트나 Flow를 사용하고 있다면, HOC를 사용할 때보다 render prop을 사용할 때가 훨씬 타입 정의를 하기 쉽다는 것을 알게 될 것이다. 이 부분도 별개의 주제를 갖고 글을 써야할 것 같다!

추가적으로, **이 조합 모델은 동적이다!** 모든 것은 render 내부에서 발생하기 때문에, 리액트의 생명주기와 자연스러운 props, state의 흐름이 주는 이점을 모두 취할 수 있다.

이 패턴을 이용하면, 어떤 HOC든 일반 컴포넌트와 render prop으로 대체할 수 있다. 그걸 증명해 낼 수도 있다! 😅

## Render Props > HOCs

render prop이 HOC보다 더 강력한 패턴이라는 가장 설득력 있는 증거는 어떤 HOC든 render prop으로 구현될 수 있지만, 그 반대는 불가능하다는 점이다.
다음 코드는 `withMouse` HOC를 일반 `<Mouse>` 컴포넌트를 이용해 만든 것이다.

```js
const withMouse = (Component) => {
  return class extends React.Component {
    render() {
      return <Mouse render={mouse => (
        <Component {...this.props} mouse={mouse}/>
      )}/>
    }
  }
}
```

주의 깊은 독자들은 아마 React Router의 코드베이스에 있는 실제 `withRouter` HOC가 [render prop](https://github.com/ReactTraining/react-router/blob/f77440ec9025d463c6713039ab1a6db1faca99bb/packages/react-router/modules/withRouter.js#L13) 으로 구현되었다는 것을 눈치챘을 것이다!

더 나아가서, 당신의 코드베이스에서 render prop을 적용해보자! 몇가지 HOC를 찾아서 일반 컴포넌트와 render prop으로 변경해 보자.
하면 할 수록, HOC를 위한 많은 불필요한 코드들이 사라지고, 리액트가 우리에게 주는 (엄청나게 멋진 😎) 동적 조합 모델의 더 많은 이점들을 누리기 시작할 것이다.