# 내가 절대로 얕은(shallow) 렌더링을 하지 않는 이유

> 원문: https://blog.kentcdodds.com/why-i-never-use-shallow-rendering-c08851a68bb7

> 테스트는 어플리케이션이 잘 작동한다는 확신을 갖도록 도움을 주어야만 하며, 이를 위해서는 얕은(shallow) 렌더링보다 더 유용한 방법이 있다.

몇 년 전 리액트를 처음 시작하면서 리액트 컴포넌트를 어떻게 테스트할지 결정하려 했던 때가 생각난다. 당시 enzyme의 [shallow](http://airbnb.io/enzyme/docs/api/shallow.html) 함수를 사용해 보고는, 그 즉시 리액트 컴포넌트를 테스트할 때 절대로 shallow 함수를 사용하지 않겠다고 결심했다. 사람들이 주기적으로 물어볼 때마다, 나는 내가 왜 얕은 렌더링에 대해 이런 의견을 갖고 있는지, 그리고 왜 [react-testing-library](https://github.com/kentcdodds/react-testing-library)가 얕은 렌더링을 지원할 생각이 전혀 없는지에 대해 설명하곤 했다.

이제 내가 왜 절대로 얕은 렌더링을 하지 않는지, 그리고 왜 모두가 얕은 렌더링을 하지 말아야 하는지에 대해 정식으로 커밍아웃해 보려고 한다. 주장의 요지는 다음과 같다.

> 얕은 렌더링을 사용하면, 컴포넌트의 구현을 리팩토링 했을 때에도 테스트가 깨지게 된다. 얕은 렌더링을 사용하면, 애플리케이션의 로직을 망가뜨려도 테스트가 여전히 잘 동작한다.

나는 이 문제를 아주 중요하게 생각하는데, 왜냐하면 이 문제가 테스트를 무용지물로 만들 뿐만 아니라, 코드가 안전하다는 거짓된 느낌을 갖게 만들기 때문이다. 내가 테스트 코드를 작성하는 이유는 애플리케이션이 잘 작동한다는 확신을 갖기 위함이며, 이를 위해서는 얕은 렌더링보다 훨씬 좋은 방법이 있다.

## 대체 얕은 렌더링이 뭔데?

이 글의 목적을 위해서, 아래의 예제를 이용해 테스트를 해 보기로 하자.

```javascript
import React from 'react'
import {CSSTransition} from 'react-transition-group'

function Fade({children, ...props}) {
  return (
    <CSSTransition {...props} timeout={1000} className="fade">
      {children}
    </CSSTransition>
  )
}

class HiddenMessage extends React.Component {
  static defaultProps = {initialShow: false}
  state = {show: this.props.initialShow}
  toggle = () => {
    this.setState(({show}) => ({show: !show}))
  }
  render() {
    return (
      <div>
        <button onClick={this.toggle}>Toggle</button>
        <Fade in={this.state.show}>
          <div>Hello world</div>
        </Fade>
      </div>
    )
  }
}

export {HiddenMessage}
```

다음은 enzyme과 얕은 렌더링을 이용해 테스트하는 예제이다.

```javascript
import React from 'react'
import Enzyme, {shallow} from 'enzyme'
import Adapter from 'enzyme-adapter-react-16'
import {HiddenMessage} from '../hidden-message'

Enzyme.configure({adapter: new Adapter()})

test('shallow', () => {
  const wrapper = shallow(<HiddenMessage initialShow={true} />)
  expect(wrapper.find('Fade').props()).toEqual({
    in: true,
    children: <div>Hello world</div>
  })
  wrapper.find('button').simulate('click')
  expect(wrapper.find('Fade').props()).toEqual({
    in: false,
    children: <div>Hello world</div>
  })
})
```

얕은 렌더링을 이해하기 위해, `console.log(wrapper.debug())`를 추가해서 enzyme이 렌더링 한 결과의 구조를 로그로 남겨보자.

```html
<div>
  <button onClick={[Function]}>
    Toggle
  </button>
  <Fade in={true}>
    <div>
      Hello world
    </div>
  </Fade>
</div>
```

`Fade`가 렌더링 하는 `CSSTransition`이 실제로는 보이지 않는 것을 발견했을 것이다. 이는 얕은 렌더링이 `Fade` 컴포넌트를 직접 호출해서 실제로 렌더링 하는 대신에, 단지 `CSSTransition` 컴포넌트가 React Element화 시켜 만들어내는 props만을 이용하기 때문이다. 실제로 `HiddenMessage` 컴포넌트의 `render` 메서드가 반환하는 값을 `console.log`를 이용해 확인해 본다면, 다음과 같은 결과를 보게 될 것이다.

```javascript
{
  "type": "div",
  "props": {
    "children": [
      {
        "type": "button",
        "props": {
          "onClick": [Function],
          "children": "Toggle"
        }
      },
      {
        "type": [Function: Fade],
        "props": {
          "in": true,
          "children": {
            "type": "div",
            "props": {
              "children": "Hello world"
            }
          }
        }
      }
    ]
  }
}
```

뭔가 감이 오는가? 즉, 얕은 렌더링이 하는 일은 주어진 컴포넌트의 render 메서드가 반환하는 값(리액트 요소 - React Element가 된다. [What is JSX?](https://blog.kentcdodds.com/what-is-jsx-310ab98c463e)에 잘 설명되어 있다)을 받아서 `wrapper` 객체로 감싸면서, 이 객체를 탐색할 수 있는 몇 가지 도구들을 함께 제공하는 것이 전부이다. 이 말은, 얕은 렌더링이 생명 주기(lifecycle) 메서드를 호출하지도 않고(사용할 리액트 요소를 이미 갖고 있으므로), 실제 DOM 요소들과 상호작용을 할 수 있는 방법을 제공해주지도 않으며(아무것도 실제로는 렌더링 되지 않으므로), 커스텀 컴포넌트가 실제로 반환하는 리액트 요소들을 가져오려는 시도도 하지 않는다(`Fade` 컴포넌트처럼)는 의미이다.

## 사람들은 왜 얕은 렌더링을 하는가

내가 처음에 얕은 렌더링을 하지 않기로 마음먹었던 이유는, 얕은 렌더링이 강제하는 단점들을 피하면서도 얕은 렌더링을 통해 얻을 수 있는 것들을 더 잘 해낼 수 있는 방법을 알고 있기 때문이었다. 나는 최근에 사람들에게 [왜 얕은 렌더링을 사용하는지를 물어보았다](https://twitter.com/kentcdodds/status/1016084196421296133). 다음은 얕은 렌더링을 이용하는 몇 가지 이유이다.

1.  [리액트 컴포넌트의 메서드를 호출하기 위해](https://twitter.com/Raed667/status/1016095856481701888)
2.  [테스트하는 컴포넌트의 모든 자식 컴포넌트를 테스트할 때마다 수백 번, 수천 번 렌더링 하는 것은 낭비인 것 같다](https://twitter.com/MattTrifilo/status/1016101577667403778).
3. [진정한 단위 테스트를 위해서. 조합된 컴포넌트를 테스트하게 되면 새로운 의존성을 추가하게 되어 테스트하는 단위가 잘 동작하는 경우에도 에러를 발생시킬 수 있다](https://twitter.com/janhoogeveen/status/1016207627859251200).

더 많은 답변들이 있었지만, 위의 답변들이 얕은 렌더링 사용에 대한 주된 논점을 잘 대변하고 있다. 이 답변들을 하나씩 살펴보도록 하자.

## 리액트 컴포넌트의 메소드 호출

혹시 다음과 같은 테스트를 작성해 본 적이 있는가?

```javascript
test('toggle toggles the state of show', () => {
  const wrapper = shallow(<HiddenMessage initialShow={true} />)
  expect(wrapper.state().show).toBe(true) // initialized properly
  wrapper.instance().toggle()
  wrapper.update()
  expect(wrapper.state().show).toBe(false) // toggled
})
```

이러한 테스트는 얕은 렌더링을 사용하는 중요한 이유지만, 사실 정말 나쁜 테스트 방법이다. 나는 테스트할 때 다음 두 가지를 가장 중요하게 생각한다.

1.  실제 환경에서 컴포넌트를 망가뜨릴만한 실수를 했을 때 이 테스트가 실패하는가?
2.  하위 호환성을 온전히 유지한 채 리팩토링을 할 때 이 테스트가 계속해서 동작(성공)하는가?

이런 종류의 테스트는 두 가지의 고려 사항을 모두 만족시키지 못한다.

1.  실수로 `button` 의 `onClick` 핸들러를 `this.toggle` 가 아닌 `this.tgogle` 로 설정하는 경우. 컴포넌트는 망가졌지만, 테스트는 여전히 성공한다.
2.  `toggle` 을 `handleButtonClick` 이라는 이름으로 변경(`onClick` 참조도 함께 갱신)하는 경우. 리팩토링을 수행했음에도 테스트가 실패한다.

이런 종류의 테스트가 두 가지 고려 사항을 만족시키지 못하는 이유는 불필요하게 상세 구현을 테스트하고 있기 때문이다. 사용자는 어떤 것들이 호출되고 있는지 전혀 관심이 없다. 사실, 이 테스트는 `show` 상태가 `false` 일 때 메시지가 숨겨지는지, `show` 상태가 `true` 일 때 메시지가 보이는지에 대한 검증조차 제대로 하지 못한다. 즉, 오류로부터 우리를 안전하게 보호해주는 역할도 제대로 못할 뿐 아니라, 애초에 컴포넌트가 존재하는 이유에 대해서도 제대로 테스트하지 못한다.

요약하면, `instance()`나 `state()`를 사용하는 테스트는 사용자가 전혀 알지도 못하거나 관심도 없는 것들에 대한 테스트이며, 이는 실제 사용자가 사용할 때 잘 동작한다는 확신을 주는 것과는 거리가 먼 테스트이다.

## ... 낭비인 것 같다 ...

리액트 컴포넌트를 테스트하는 다른 방법들에 비해 얕은 렌더링이 더 빠르다는 사실은 거부할 수 없는 사실이다. 얕은 렌더링은 리액트 컴포넌트를 직접 마운트 하는 것보다 확실히 빠르다. 하지만 여기서 말하는 속도란 단지 밀리초 단위이다. 물론, 사소한 차이도 누적이 되면 커지겠지만, 나는 실제 사용자의 손에서 애플리케이션이 잘 동작한다는 확신을 준다는 장점을 위해서, 기꺼이 테스트 실행을 위해 몇 초 혹은 몇 분을 더 기다릴 용의가 있다.

덧붙여서, Jest를 이용하면 테스트를 작성할 때 변경사항에 대해서만 테스트가 실행되도록 할 수 있으며, 이 경우 로컬에서 테스트를 실행할 때의 속도 차이는 거의 체감할 수 없을 것이다.

## 진정한 단위 테스트를 위해

이 답변은 아주 흔한 오해이다. "리액트 컴포넌트를 테스트하려면, 다른 컴포넌트들이 렌더링 되지 않도록 하기 위해 반드시 얕은 렌더링을 사용해야 한다." 얕은 렌더링이 다른 컴포넌트를 테스트하지 않는 것은 사실이지만(위에서 설명했듯이), 문제는 너무 과하게 얕은 나머지 다른 "어떤" 컴포넌트도 렌더링 하지 않는다는 것이다. 선택권이 없다.

얕은 렌더링은 외부 컴포넌트를 렌더링하지 않을 뿐만 아니라, 심지어 직접 작성한 컴포넌트도 렌더링 하지 않는다. 예를 들어 앞서 사용한 `<Fade />` 컴포넌트는 `<HiddenMessage />` 컴포넌트의 상세 구현이지만, 얕은 렌더링을 사용하면 `<Fade />`가 렌더링 되지 않기 때문에 이 컴포넌트가 애플리케이션을 망가뜨리더라도 테스트가 깨지지 않는다. 나는 이 문제가 아주 중요하다고 생각하며, 테스트가 상세 구현을 테스팅하고 있다는 증거가 된다고 생각한다.

뿐만 아니라, 얕은 렌더링을 하지 않더라도 충분히 리액트 컴포넌트를 단위 테스트할 수 있다. 이 단락의 마지막에 있는 예제를 참고하면, Jest의 기능을 이용해서 `<CSSTransition />` 컴포넌트를 목킹하는 테스트(react-testing-library를 이용하고 있지만, enzyme으로도 동일하게 만들 수 있다)를 확인할 수 있을 것이다.

나는 심지어 외부(third party) 컴포넌트를 목킹하는 것까지도 100% 반대하는 입장이라는 것을 분명히 해 두고 싶다. 외부 컴포넌트를 목킹하는 것에 대해 내가 흔히 듣는 주장은 [조합된 컴포넌트를 테스트하게 되면 새로운 의존성을 추가하게 되어 해당 단위는 여전히 잘 동작함에도 불구하고 에러가 발생할 여지가 생긴다](https://twitter.com/janhoogeveen/status/1016207627859251200)는 주장이다. 하지만, 테스트의 주된 목적은 애플리케이션이 잘 동작한다는 확신을 주기 위함이 아닐까? 앱이 망가진 채로 특정 단위만 잘 동작한다는 게 대체 무슨 소용인가? 나는 당연히 외부 라이브러리가 사용성을 망가뜨리는지를 알고 싶다. 내가 해당 컴포넌트의 전체 테스트 코드를 새로 작성하겠다는 말을 하는 것이 아니다. 하지만 만약 단지 목킹을 하지 않는 것만으로 손쉽게 사용성을 테스트해 볼 수 있다면, 그냥 목킹을 하지 않고 추가적인 신뢰까지 얻을 수 있는 게 낫지 않을까?

한가지 더 분명히 하고 싶은 점은, [나는 통합 테스트에 훨씬 많이 의존하는 것을 선호한다](http://kcd.im/write-tests)는 점이다. 통합 테스트에 더 의존하게 되면, 단순한 컴포넌트에 대한 단위 테스트는 줄어들고, 오직 컴포넌트의 몇 가지 엣지 케이스에 대한 단위 테스트(이 경우 필요한 만큼 목킹할 수 있다)만 작성하면 된다. 하지만, 이런 상황에서도 나는 여전히 전체 마운트와 명시적 목킹을 사용해서 어떤 컴포넌트가 목킹 되고 어떤 컴포넌트가 실제 렌더링 되는지를 명확하게 해 주는 것이 테스트 코드를 더 신뢰감 있고 유지 보수하기 좋게 만들어준다고 생각한다.

## 얕은 렌더링을 사용하지 않는 테스트

나는 [react-testing-library](https://github.com/kentcdodds/react-testing-library)가 추구하는 아래의 원칙을 강하게 믿는 사람이다.

> 실제 소프트웨어가 사용되는 방식으로 테스트할수록, 더 많은 자신감을 얻게 된다. - Kent C. Dodds

그래서 내가 가장 먼저 이 라이브러리를 만든 것이다. 이 글은 얕은 렌더링에 대한 글이지만, 몇 가지 덧붙이자면 이 라이브러리는 사용자가 할 수 없는 것들은 거의 할 수 없도록 만들어졌다. 다음은 react-testing-library가 할 수 없는 몇 가지에 대한 목록이다.

1.  얕은 렌더링
2.  정적 렌더링 (enzyme의 [render](http://airbnb.io/enzyme/docs/api/render.html) 함수와 같은)
3.  컴포넌트 클래스나, 심지어 컴포넌트의 `displayName` 등을 찾을 수 있도록(다시 말하건대, 사용자는 컴포넌트가 어떻게 불리는지에 대해 전혀 상관하지 않으므로, 테스트도 마찬가지여야 한다) enzyme에서 제공하는 대부분의 요소 탐색 메서드들 ([find](http://airbnb.io/enzyme/docs/api/ReactWrapper/find.html) 와 같은). 참고로, react-testing-library는 접근성을 장려하는 방식으로 컴포넌트를 탐색할 수 있는 함수들을 지원하며, 테스트를 더 유지 보수하기 쉽게 만들어준다.
4.  컴포넌트의 인스턴스를 가져오기 (enzyme의 [instance](http://airbnb.io/enzyme/docs/api/ReactWrapper/instance.html) 와 같은)
5.  컴포넌트의 props를 가져오거나 변경하기 (`props()`)
6.  컴포넌트의 state를 가져오거나 변경하기 (`state()`)

위의 모든 것들은 컴포넌트를 사용하는 사용자가 할 수 없는 것들이므로, 테스트에서도 해서는 안 된다. 아래는 `<HiddenMessage />` 컴포넌트를 좀 더 사용자의 입장과 유사한 방식으로 테스트하는 코드이다. 덧붙여서, 이 코드는 `<CSSTransition />`이 제대로 사용되고 있는지도 검증할 수 있다. (얕은 렌더링을 사용하는 예제에서는 불가능했던 테스트이다)

```javascript
import 'react-testing-library/cleanup-after-each'
import React from 'react'
import {CSSTransition} from 'react-transition-group'
import {render, fireEvent} from 'react-testing-library'
import {HiddenMessage} from '../hidden-message'

// NOTE: you do NOT have to do this in every test.
// Learn more about Jest's __mocks__ directory:
// https://jestjs.io/docs/en/manual-mocks
jest.mock('react-transition-group', () => {
  return {
    CSSTransition: jest.fn(({children, in: show})  =>  (show  ?  children  :  null))
  }
})

test('you can mock things with jest.mock', () => {
  const {getByText, queryByText} = render(
    <HiddenMessage initialShow={true} />
  )
  const toggleButton = getByText('Toggle')

  const context = expect.any(Object)
  const children = expect.any(Object)
  const defaultProps = {children, timeout: 1000, className: 'fade'}

  expect(CSSTransition).toHaveBeenCalledWith(
    {in: true, ...defaultProps},
    context
  )
  expect(getByText('Hello world')).not.toBeNull()

  CSSTransition.mockClear()

  fireEvent.click(toggleButton)

  expect(queryByText('Hello world')).toBeNull()
  expect(CSSTransition).toHaveBeenCalledWith(
    {in: false, ...defaultProps},
    context
  )
})
```

## 마치며

몇 주 전에, [DevTipsWithKent](http://kcd.im/devtips) (매주 진행되는 내 유튜브 라이브)에서 나는 "[리액트 컴포넌트를 얕은 렌더링에서 명시적 목킹으로 마이그레이션 하기](https://www.youtube.com/watch?v=LHUdxkThTM0&list=PLV5CVI1eNcJgCrPH_e6d57KRUTiDZgs0u)"를 진행했었다. 이 라이브에서 나는 앞서 설명한 얕은 렌더링의 몇 가지 단점 뿐만 아니라, Jest 목킹으로 어떻게 이를 대체할 수 있는지에 대해서 설명했었다.

이 글이 도움이 되었기를 바란다! 우리는 그저 사용자들에게 멋진 경험을 제공하려고 최선을 다할 뿐이다. 그 노력에 행운이 따르기를!

## P.S

뉴스레터를 발송하고 나서, 누군가 나에게 이러한 의견을 보내왔다.

> 얕은 렌더링은 작은 독립적인 컴포넌트를 테스트할 때에 좋다. 얕은 렌더링과 적절한 직렬화(serializer)를 함께 사용하면 깔끔하고 이해하기 쉬운 스냅샷을 만들어낼 수 있다.

나는 스냅샷 테스팅을 거의 사용하지 않으며, 분명 얕은 렌더링과 함께 사용하지도 않을 것 같다. 이는 상세 구현을 테스트하도록 만든다. 전체 스냅샷은 단순히 상세 구현일 뿐이다 (컴포넌트와 prop 이름으로 채워져 있으며, 이들은 리팩토링을 할 때마다 변경될 것이다). 스냅샷 테스트는 컴포넌트를 건드릴 때마다 실패할 것이며, 스냅샷에 대한 git diff는 변경된 컴포넌트와 거의 차이가 없을 것이다.

사실 변경은 항상 있는 일이기 때문에, 스냅샷 테스트의 이러한 특징은 사람들이 별 생각없이 스냅샷을 업데이트하도록 만든다. 그러므로 이러한 테스트는 기본적으로 무의미하다. (실제로는 테스트가 되고 있지 않음에도 불구하고 테스트가 존재한다고 생각하게 만들며, 이는 실제 필요한 테스트를 작성하지 않도록 만든다. 즉, 테스트를 작성하지 않는 것보다 더 나쁠 수도 있다.)

그럼에도 불구하고, 스냅샷 테스트가 유용할 때도 있다고 생각한다. 여기에 대한 나의 생각을 좀 더 알고 싶다면, 다음 글을 참고하길 바란다.

[Effective Snapshot Testing](https://blog.kentcdodds.com/effective-snapshot-testing-e0d1a2c28eca)

도움이 되었길 바란다!