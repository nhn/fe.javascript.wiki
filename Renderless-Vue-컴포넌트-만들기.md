# "Renderless" Vue 컴포넌트 만들기

> 원글: [https://css-tricks.com/building-renderless-vue-components/](https://css-tricks.com/building-renderless-vue-components/)

Vue에서는 이런 유명한 비유가 있다. _Vue는 React와 Angular가 만나서 자식을 낳았을 때 얻는 것과 같다_. 나도 항상 이런 의견을 나누었다. Vue를 조금만 공부해보면, 많은 사람들이 Vue를 좋아하는 것은 당연한 것이다. Vue는 개발자에게 컴포넌트 이상의 기능과 가능한 최대한의 구현을 할 수 있도록 제공하려 하고 있고, 이는 오늘의 주제로 이어졌다.

**Renderless 컴포넌트**라는 용어는 아무 것도 그리지 않는 컴포넌트를 의미한다. 이 글에서 Vue가 컴포넌트를 어떻게 렌더링하는지 다루어 볼 것이다.

또한 Renderless 컴포넌트를 만들기 위해 `render()` 함수를 어떻게 사용할 수 있는지 또한 살펴볼 것이다.

> 이 글을 최대한 활용하기 위해서는 Vue에 대해 약간 알아야할 수도 있다. 입문자라면 [Sarah Drasner](https://css-tricks.com/guides/vue/)의 강의가 도움될 것이다. [공식 문서](https://vuejs.org/) 또한 아주 좋은 교재이다.

## Vue가 컴포넌트를 렌더링하는 방법에 대해 이해하기

Vue에는 아래와 같이 컴포넌트 마크업을 정의하는 여러 가지 방법이 있다. 

* [단일 파일 컴포넌트](https://vuejs.org/v2/guide/single-file-components.html)는 컴포넌트와 일반적인 HTML 파일이 하는 것처럼 마크업을 정의한다.
* `template` 컴포넌트 속성은 컴포넌트의 마크업을 정의하기 위해 자바스크립트의 템플릿 리터럴을 사용한다.
* `el` 컴포넌트 속성은 템플릿으로 사용할 마크업을 DOM에서 찾을 수 있도록 Vue에게 알려준다.

_결국 가장 중요한 것은 Vue와 그 모든 컴포넌트는 결국 자바스크립트이다_ 라는 (다소 짜증나는) 말을 아마 들어보았을 것이다. 나는 이 말이 여러분이 작성한 HTML과 CSS가 잘못된 것이라고 여길 수도 있겠다는 생각이 든다. 단일 파일 컴포넌트의 사례와 중요한 점을 살펴보자.

단일 파일 컴포넌트에서 Vue 컴포넌트를 다음과 같이 정의할 수 있다.

```html
<template>
  <div class="mood">
    {{ todayIsSunny ? 'Makes me happy' : 'Eh! Doesn't bother me' }}
  </div>
</template>

<script>
  export default {
    data: () => ({ todayIsSunny: true })
  }
</script>

<style>
  .mood:after {
    content: '&#x1f389;&#x1f389;';
  }
</style>
```

위에서 정의한 것들을 보고 Vue가 "결국 자바스크립트"이다 라고 어떻게 말할 수 있을까? 하지만, 결국 따지고 보면 그 말이 맞다. Vue는 스타일과 다른 애셋 파일의 관리를 위해 보기 편하도록 노력한 것뿐이다. 하지만 Vue가 직접적으로 관여하지는 않고 [webpack](https://webpack.js.org/)의 빌드 프로세스가 그 과정을 담당한다.

Webpack은 `.vue` 파일을 대상으로 변환 과정을 거친다. 이 과정에서 CSS는 컴포넌트로부터 분리되어 별도 파일에 위치하게 된다. 그리고 해당 파일의 다른 컨텐츠는 자바스크립트로 변환된다. 다음처럼 말이다.

```js
export default {
  template: `
    <div class="mood">
      {{ todayIsSunny ? 'Makes me happy' : 'Eh! Doesn't bother me' }}
    </div>`,
  data: () => ({ todayIsSunny: true })
}
```

음... 위에 본 것처럼 많은 소스가 있지는 않다. 다음에 어떤 일이 일어나는지를 이해하려면 템플릿 컴파일러에 대해 이야기할 필요가 있다.

## 템플릿 컴파일러와 Render 함수

이 부분은 Vue 컴포넌트의 빌드 과정 중에서 Vue가 현재 구현하는 모든 최적화 기술을 컴파일하고 실행하기 위해서 필요하다.

템플릿 컴파일러가 다음 코드를 만나면:

```js
{
  template: `<div class="mood">...</div>`,
  data: () => ({ todayIsSunny: true })
}
```

`template` 속성을 가지고 그 내용을 자바스크립트로 컴파일한다. _그러면 render 함수가 컴포넌트 오브젝트에 추가된다._ 그런 후에 이 render 함수는 자바스크립트로 변환된 template 속성의 컨텐츠를 반환한다.

다음 코드가 위의 template이 render 함수처럼 보이는 것이다.

```js
...
render(h) {
  return h(
    'div',
    { class: 'mood' },
    this.todayIsSunny ? 'Makes me happy' : 'Eh! Doesn't bother me'
  )
}
...
```

> [render 함수](https://vuejs.org/v2/guide/render-function.html)에 대해 더 알아보려면 공식 문서를 참고하자.

이제 컴포넌트 오브젝트가 Vue로 전달되면, 컴포넌트의 render 함수는 최적화를 과정을 거치게 되고 VNode(가상 노드)가 된다. VNode는 [snabbdom](https://github.com/snabbdom/snabbdom) (Vue가 내부적으로 가상 DOM을 관리할 때 사용하는 라이브러리)에게 전달된다. Sarah Drasner가 render 함수 내부의 ["h" 에 대해서 잘 설명한 글](https://css-tricks.com/what-does-the-h-stand-for-in-vues-render-method/)을 참고하자.

VNode는 Vue가 컴포넌트를 렌더링하는 방법이다. 그런데, render 함수는 [Vue에서 JSX도 사용]((https://scotch.io/tutorials/using-jsx-with-vue-and-why-you-should-care))할 수 있도록 해준다!

그리고 Vue가 render 함수를 추가하는 과정을 다 기다릴 필요는 없다. render 함수를 정의하고 `el`이나 `template` 속성보다 먼저 처리해 버리면 된다. [render 함수와 그 옵션에 대해 배우기]((https://vuejs.org/v2/guide/render-function.html)) 위해 읽어 볼 글이다.

> Vue CLI 혹은 고유의 빌드 과정을 사용하여 Vue 컴포넌트를 생성할 때, 빌드된 파일 사이즈를 증가시킬 수 있는 템플릿 컴파일러를 들고 있을 필요는 없다. 컴포넌트는 매우 빠른 속도와 가벼운 자바스크립트 파일을 만들기 위해 미리 최적화되기 때문이다.

## 그래서...Renderless Vue 컴포넌트는

앞서 말했듯이, **Renderless 컴포넌트**는 아무 것도 그리지 않는 컴포넌트를 말한다. _그럼 왜 아무 것도 그리지 않는 컴포넌트가 필요할까?_

우리는 공통 컴포넌트 기능의 추상화하여 자체 컴포넌트로 만들고 컴포넌트를 확장하여 보다 나은 강력한 컴포넌트를 만들 수 있다. 또한 [S.O.L.I.D.](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) 를 만족한다.

S.O.L.I.D의 단일 책임 원칙에 따르면,

> 하나의 클래스는 하나의 목적만 가져야 한다.

이 개념을 각 컴포넌트가 하나의 책임만 가지도록 Vue 개발에 적용해 볼 수 있다.

여러분은 [Nicky]((https://media.giphy.com/media/jYDz9GpKzYhVu/giphy.gif))처럼 "푸, 그래 나도 알아" 할지도 모른다. 그래, 좋다! 여러분이 "password-input"이라는 이름의 컴포넌트를 가지고 있고 컴포넌트는 패스워드 입력을 그린다고 하자. 이런 방식의 문제점은 컴포넌트를 다른 프로젝트에 재사용할 때다. 여러분은 컴포넌트 소스를 열고 스타일과 마크업을 변경하여 새로운 프로젝트의 스타일 가이드에 맞추어야 한다. 

이는 다음에 서술하는 **개방-폐쇄 원칙**이라고 알려진 S.O.L.I.D.의 규칙을 어기는 것이다.

> 이 경우, 하나의 클래스나 컴포넌트는 확장에 개방적이어야 하고 변경에 폐쇄적이어야 한다.

이 말은 _컴포넌트 소스를 수정하는 대신 확장할 수 있게 하라_ 고 설명할 수 있다.

Vue는 S.O.L.I.D. 원칙을 따르고 있기 때문에, 컴포넌트는 _컴포넌트의 통신과 확장을 쉽게 만들기 위해_ [props](props), [events](https://vuejs.org/v2/guide/events.html), [slots](https://vuejs.org/v2/guide/components-slots.html), 그리고 [scoped slots](https://vuejs.org/v2/guide/components-slots.html#Scoped-Slots)을 가지고 있다. 이제 스타일이나 마크업은 제외하고 모든 기능을 가지는 컴포넌트를 만들 수 있다. 이는 재사용성과 코드 효율성에 매우 좋은 컴포넌트이다.

## "토글" Renderless 컴포넌트 만들기

이 예제는 간단하다. Vue CLI 프로젝트 환경을 설정할 필요도 없다.

토글 컴포넌트는 on과 off 상태를 전환한다. 그리고 상태를 전환할 수 있도록 헬퍼 함수 또한 제공한다. 커스텀 체크박스나 on/off 상태가 필요한 어떠한 on/off 컴포넌트라도 만들 수 있을만큼 유용하다.

우리의 컴포넌트 스텁을 빠르게 작성해 보자. [CodePen의 펜](https://codepen.io/pen)의 자바스크립트 부분으로 가서 아래와 같이 작성한다.

```js
// toggle.js
const toggle = {
  props: {
    on: { type: Boolean, default: false }
  },
  render() {
    return []
  },
  data() {
    return { currentState: this.on }
  },
  methods: {
    setOn() {
      this.currentState = true
    },
    setOff() {
      this.currentState = false
    },
    toggle() {
      this.currentState = !this.currentState
    }
  }
}
```

이제 Slot을 사용할 때이다!

## Renderless 컴포넌트에서 Slot

[Slot](https://vuejs.org/v2/guide/components-slots.html)은 Vue 컴포넌트의 열고 닫는 태그 사이에 컨텐츠를 놓을 수 있도록 해준다. 아래와 같이 말이다.

```html
<toggle>
  This entire area is a slot.
</toggle>
```

Vue의 단일 파일 컴포넌트에서는 Slot을 이렇게 정의한다.

```html
<template>
  <div>
    <slot/>
  </div>
</template>
```

또, `render()` 함수에서는 이렇게 사용할 수 있다.

```js
// toggle.js
render() {
  return this.$slots.default
}
```

우리의 토글 컴포넌트 내부에 자동으로 컨텐츠를 놓을 수 있다. 마크업도, 어떤 것도 필요 없다.

## Sending Data up the Tree with Scoped Slots
## Scoped Slot을 사용하여 Tree 윗방향으로 데이터 보내기

`toggle.js`에서 `on` 상태와 `methods` 오브젝트에 몇 개의 헬퍼 함수를 작성했다. 만약 개발자에게 이것들에 접근할 수 있도록 권한을 준다면 좋을 것이다. 우리는 지금 Slot을 쓰고 있고 자식 컴포넌트는 접근할 수 있는 어떠한 것도 노출하지 않은 상태이다. 

우리가 원하는 것은 **Scoped Slot**이다. Scoped Slot은 이벤트 발생을 하지 않고도 데이터를 노출할 수 있도록 스코프가 제한된 Slot을 가지는 컴포넌트의 장점이 있는 Slot과 동일하게 동작한다.

이렇게 할 수 있다.

```html
<toggle>
  <div slot-scope="{ on }">
    {{ on ? 'On' : 'Off' }}
  </div>
</toggle>
```

`div`에 있는 저 `slot-scope` 속성은 토글 컴포넌트가 제공하는 객체를 비구조화 할당한 것이다.

`render()` 함수에서는 다음과 같이 쓸 수 있다.

```js
render() {
  return this.$scopedSlots.default({})
}
```

이번에는, Scoped Slot은 하나의 인자를 받는 함수이기 때문에 `$scopedSlots` 객체의 default 속성을 함수로 호출한다. 이 경우 함수의 이름은 default이고 Scoped Slot은 이름 없기 때문에 오직 해당 영역에서만 스코프가 제한된 Slot이 된다. Scoped Slot에 전달된 인자는 이후 컴포넌트로부터 노출된다. 우리 예제에서는 `on`의 현재 상태를 제공하고 상태를 조작할 수 있도록 헬퍼 함수를 노출하자.

```js
render() {
  return this.$scopedSlots.default({
    on: this.currentState,
    setOn: this.setOn,
    setOff: this.setOff,
    toggle: this.toggle,
  })
}
```

## 토글 컴포넌트 활용하기

CodePen에서 모든 예제를 실습해볼 수가 있다. 이것이 우리가 만든 예제이다.

![image](https://user-images.githubusercontent.com/26706716/43757974-9259d83e-9a55-11e8-8c66-0df200711e50.png)

Samuel Oloruntoba의 [코드펜](https://codepen.io) 예제 [ZRaYWm](https://codepen.io/kayandrae07/pen/ZRaYWm/)

이것은 동작이 추가된 마크업 코드이다.

```html
<div id="app">
  <toggle>
    <div slot-scope="{ on, setOn, setOff }" class="container">
      <button @click="click(setOn)" class="button">Blue pill</button>
      <button @click="click(setOff)" class="button isRed">Red pill</button>
      <div v-if="buttonPressed" class="message">
        <span v-if="on">It's all a dream, go back to sleep.</span>
        <span v-else>I don't know how far the rabbit hole goes, I'm not a rabbit, neither do I measure holes.</span>
      </div>
    </div>
  </toggle>
</div>
```

1. 먼저, Scoped Slot으로부터 상태값과 헬퍼 함수를 비구조화할당 시킨다.
1. 그런 다음, Scoped Slot내부에서 버튼 두 개를 생성하고, 하나는 현재 on 상태를 토글하고 나머지는 off 상태를 토글한다.
1. `click` 함수는 결과를 표시하기 전에 버튼이 실제로 눌렸는지 확인하기 위해서 만든다. 아래에서 click 함수를 확인할 수 있다.

```js
new Vue({
  el: '#app',
  components: { toggle },
  data: {
    buttonPressed: false,
  },
  methods: {
    click(fn) {
      this.buttonPressed = true
      fn()
    },
  },
})
```

우리는 여전히 props를 전달할 수 있고 토글 컴포넌트로부터 이벤트를 발생시킬 수도 있다. Scoped Slot을 쓴다고 변경되는 것은 없다.

```js
new Vue({
  el: '#app',
  components: { toggle },
  data: {
    buttonPressed: false,
  },
  methods: {
    click(fn) {
      this.buttonPressed = true
      fn()
    },
  },
})
```

이것은 기본적인 예제이지만, 데이트 피커나 자동완성 위젯 등의 컴포넌트를 만들 때 얼마나 강력한지 알 수 있다. 귀찮은 스타일 시트 변경을 걱정할 필요 없이 이런 컴포넌트을 여러 프로젝트에서 재사용할 수 있다.

또 한 가지 더 가능한 것은 Scoped Slot으로부터 접근이 필요한 속성을 노출할 수 있다는 것이다. 그리고 이 컴포넌트에 접근하기 위해 확장 컴포넌트를 만들 필요도 없다.

## 요약하면

* 컴포넌트의 render 함수는 매우 강력한 기능을 한다.
* 빠른 런타임 동작을 위해 Vue 컴포넌트는 빌드된다.
* 컴포넌트의 `el`, `template`이나 단일 파일 컴포넌트는 모두 render 함수로 컴파일된다.
* 더욱 재사용가능한 코드를 위해서 좀 더 작은 컴포넌트를 만드는 노력을 하라.
* 여러분의 코드가 S.O.L.I.D.일 필요는 없지만, 코드 작성하는데 매우 훌륭한 방법이다.

## 출처

* [Demystifying Vue.js internals](https://blog.imaginea.com/demystifying-vue-js-internals/)
* [Vue component slots](https://vuejs.org/v2/guide/components-slots.html)
* [The Trick to Understanding Scoped Slots in Vue.js](https://www.youtube.com/watch?v=GWdOucfAzTo&t=505s) by Adam Wathan
* [Renderless Components in Vue.js](https://adamwathan.me/renderless-components-in-vuejs/) by Adam Wathan
* [WIP: a collection of Renderless Vue Components](https://vuejara.com/) by [Samuel Oloruntoba](https://twitter.com/kayandrae07)
