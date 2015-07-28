# Weekly Magazine
* [Javascript Weekly] [Issue 242 — July 24, 2015](http://javascriptweekly.com/issues/242)
* [HTML5 Weekly] [Issue 198 — July 22, 2015](http://html5weekly.com/issues/198)
* [Node Weekly] [Issue 96 - July 23, 2015](http://nodeweekly.com/issues/96)

<br><br>
# Weekly Pick!
### React 배우기 - 3. React, Flux를 이용하여 간단한 쇼핑 카트 만들기

Learning React.js: Creating A Simple Shopping Cart with React.js and Flux

> 원문<br>
https://scotch.io/tutorials/creating-a-simple-shopping-cart-with-react-js-and-flux

<br>
## 목차

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [API & Mock Data](#api--mock-data)
- [Dispatcher](#dispatcher)
- [Actions](#actions)
- [Stores](#stores)
- [Constoller View](#controller-view)
- [Product View](#[product-view)
- [Cart View](#cart-view)
- [Wrap Up](#wrap-up)

<br>
## Introduction

이번에는 Shopping cart application을 만드려 한다.<br>
아직 준비가 덜 되었다면, 아래의 글들을 읽어보길 바란다.<br>

* Learning React: Getting Started and Concpets [원문](https://scotch.io/tutorials/learning-react-getting-started-and-concepts), [번역](https://github.com/nhnent/fe.javascript/wiki/July-6-%E2%80%94-July-10,-2015),
* Build A Real-Time Twitter Stream with Node and React.js [원문](https://scotch.io/tutorials/build-a-real-time-twitter-stream-with-node-and-react-js)
* Get To Know Flux, the React.js Architecture [원문](https://scotch.io/tutorials/getting-to-know-flux-the-react-js-architecture), [번역](https://github.com/nhnent/fe.javascript/wiki/July-13-%E2%80%94-July-17%2C-2015)


이 글이 쓰여지는 도중,<br>
아래의 3가지 변화를 포함하여 React 0.12 버전이 릴리즈 되었다. *([Changelog - v0.12](http://facebook.github.io/react/blog/2014/10/28/react-v0.12.html))*

* `/** @jsx React.DOM */` 해더는 더이상 필요치 않다.
* renderComponent --> ***render***
* renderComponentToString --> ***renderToString***

*(역: 현재 최신 버전은 0.13.3 버전이다. - [Changelog - v0.13.3](http://facebook.github.io/react/blog/2015/05/08/react-v0.13.3.html))*

<br>
## Getting Started

스펙

* 옵션들과 함께 상품을 표시한다.
* 옵션을 선택할 때 가격이 변경된다.
* 카트에 상품을 추가한다.
* 카트에서 상품을 제거한다.
* 카트의 상품 개수를 표시한다.
* 카트에 담긴 상품들의 총 가격을 표시한다.
* 주어진 옵션에 대한 상품이 다 팔렸다면 "Add to Cart"버튼을 "Sold Out"버튼으로 변경하고 비활성화 시킨다.
* "View Cart" 버튼을 클릭하거나, 새로운 상품을 카트에 더하면 그 목록을 보여준다.

아래와 같은 화면을 구성할 것이다.
![image](https://cloud.githubusercontent.com/assets/12269563/8906718/c8410796-34ab-11e5-9622-fdf6d3ae3e1f.png)

**Directory Structure**
```
css/
---- app.css
img/
---- scotch-beer.png
js/
---- actions/
-------- FluxCartActions.js     // Our app's action creators
---- components/
-------- FluxCart.react.js      // Cart Component
-------- FluxCartApp.react.js   // Main Controller View
-------- FluxProduct.react.js   // Product Component
---- constants/
-------- FluxCartConstants.js   // Our app's action constants
---- dispatcher/
-------- AppDispatcher.js       // Our app's dispatcher
---- stores/
-------- CartStore.js           // Cart Store
-------- ProductStore.js            // Product Store
---- utils/
-------- CartAPI.js             // Mock API
---- app.js                     // Main app.js file
---- ProductData.js             // Mock Data
index.html
package.json
```

아래 모듈들에 대한 의존성이 있다.

* Browserify
* Reactify
* React
* Flux
* Watchify
* Uglify
* Underscore
* Envify

**Package.json**을 아래와 같이 구성하고,<br>
***npm install*** 이후 ***npm start***

```json
{
  "name": "flux-pricing",
  "version": "0.0.1",
  "description": "Pricing component with flux",
  "main": "js/app.js",
  "dependencies": {
    "flux": "^2.0.0",
    "react": "^0.12.0",
    "underscore": "^1.7.0"
  },
  "devDependencies": {
    "browserify": "~6.2.0",
    "envify": "~3.0.0",
    "react": "^0.12.0",
    "reactify": "^0.15",
    "watchify": "~2.1.0"
  },
  "scripts": {
    "start": "watchify -o js/bundle.js -v -d .",
    "build": "browserify . | uglifyjs -cm > js/bundle.min.js"
  },
  "author": "Ken Wheeler",
  "browserify": {
    "transform": [
      "reactify",
      "envify"
    ]
  }
}
```

<br>
## API & Mock Data

Flux & React에 집중하기 위해,<br>
우리는 mock API와 mock data를 사용해서 화면에 상품들을 표시할 것이다.<br>

***ProductData.js***

```javascript
module.exports = {
  // 상품 mock 데이터들을 로컬 스토리지에 저장.
  init: function() {
    localStorage.clear();
    localStorage.setItem('product', JSON.stringify([
      {
        id: '0011001',
        name: 'Scotch.io Signature Lager',
        image: 'scotch-beer.png',
        description: 'The finest lager money can buy. Hints of keyboard aerosol, with a whiff of iKlear wipes on the nose. If you pass out while drinking this beverage, Chris Sevilleja personally tucks you in.',
        variants: [
          {
            sku: '123123',
            type: '40oz Bottle',
            price: 4.99,
            inventory: 1

          },
          {
            sku: '123124',
            type: '6 Pack',
            price: 12.99,
            inventory: 5
          },
          {
            sku: '1231235',
            type: '30 Pack',
            price: 19.99,
            inventory: 3
          }
        ]
      }
    ]));
  }
};
```

위에서 볼 수 있듯, 상품은 variants 옵션을 가지고 있도록 정의하였다.<br>
우리의 mockAPI가 우리의 app에서 데이터들을 가져오고 로드하기 위해서 *localStorage*에 저장한다.<br>

우리의 mockAPI가 어떻게 *localStorage*에서 데이터를 가져오고 Flux를 통해 그 데이터들을 *ProductStore*에 보내는지 아래 코드에서 확인할 수 있다.

***CartAPI.js***

```javascript
var FluxCartActions = require('../actions/FluxCartActions');

module.exports = {
  // 로컬 스토리지로부터 Action을 통해 ProductStore에 상품 mock 데이터를 로드
  getProductData: function() {
    var data = JSON.parse(localStorage.getItem('product'));
    FluxCartActions.receiveProduct(data);
  }
};
```

*이제 우리는 샘플 데이터와 샘플 API를 가졌다. 어떻게 우리의 어플리케이션을 "서버" 데이터와 함께 연결 할 수 있을까?*

이는 우리의 데이터들을 초기화 하고, API를 호출하고, 컨트롤러 뷰를 마운팅 하는것으로 정말 간단하다.
메인 `app.js`파일을 보자.

***app.js***

```javascript
window.React = require('react');
var ProductData = require('./ProductData');
var CartAPI = require('./utils/CartAPI')
var FluxCartApp = require('./components/FluxCartApp.react');

// 로컬스토리지를 통한 상품 mock 데이터
ProductData.init();

// Mock API 호출
CartAPI.getProductData();

// FluxCartApp 컨트롤러 뷰를 만듬
React.render(
  <FluxCartApp />,
  document.getElementById('flux-cart')
);
```
정말로 단순히 데이터들을 초기화하고, API를 호출하고, 컨트롤러 뷰를 마운팅했다.

<br>
## Dispatcher

> *역: Dispatcher, action, payload, data, store 등에 대한 개념은 앞의 글에 자세히 설명되어있다.*<br>
> -- *Get To Know Flux, the React.js Architecture [원문](https://scotch.io/tutorials/getting-to-know-flux-the-react-js-architecture), [번역](https://github.com/nhnent/fe.javascript/wiki/July-13-%E2%80%94-July-17%2C-2015)*

우리가 Flux 아키텍처를 사용하고 있기에, Facebook의 Dispatcher librar library 인스턴스를 생성할 필요가 있다.<br>
또한 `handleAction` 헬퍼 메서드를 통해 동작을 식별할 수 있다.

현재 어플리케이션에서는 아직 명확하게 요구되지 않더라도

만약 우리가 실제 API를 hook하길 원하거나, 뷰 이외의 곳에서 다루기를 원하고, <br>
뷰에서 파생된 다른 곳들에서 액션들을 다룰 필요가 있을 때, 이 아키텍처를 갖는게 좋다.

***AppDispatcher.js***

```javascript
var Dispatcher = require('flux').Dispatcher;

// 인스턴스를 생성한다.
var AppDispatcher = new Dispatcher();

// 요청을 쉽게 다루기 위한 헬퍼 메서드
AppDispatcher.handleAction = function(action) {
  this.dispatch({
    source: 'VIEW_ACTION',
    action: action
  });
}

module.exports = AppDispatcher;
```

`handleAction` 메서드에서는 매개변수로 넘어온 그 액션을 `source` 프로퍼티와 함께 보낼 수 있도록 한다.

<br>
## Actions

우리의 어플리케이션에서 각 기능들이 동작할 수 있도록 Actions를 상수로 정의하자.

***FluxCartConstants.js***

```javascript
var keyMirror = require('react/lib/keyMirror');

// Action 상수 정의
module.exports = keyMirror({
  CART_ADD: null,       // Adds item to cart
  CART_REMOVE: null,    // Remove item from cart
  CART_VISIBLE: null,   // Shows or hides the cart
  SET_SELECTED: null,   // Selects a product option
  RECEIVE_DATA: null    // Loads our mock data
});

/**
 * 역)
 * keyMirror Example
 * @see {@link https://github.com/STRML/keyMirror}
 * @example
 *
 *  var keyMirror = require('keymirror');
 *  var COLORS = keyMirror({
 *          blue: null,
 *          red: null
 *      }),
 *      myColor = COLORS.blue,
 *      isColorValid = !!COLORS[myColor];   //true, 'blue'
 */
```

상수들을 정의하고 나서, 이에 상응하는 Action creator methods를 구현하도록 하자.<br>
이 메서드들은 views/components 에서 호출할 수 있으며, Dispatcher가 그 액션들을 우리의 Stroes에 전해줄 것이다.

아래 코드는 Action creator methods를 정의한다.<br>
Dispatcher의 `handleAction` 메서드에게 *actionType*과 *payload(data)*를 전달한다.

***FluxCartActions.js***

```javascript
var AppDispatcher = require('../dispatcher/AppDispatcher');
var FluxCartConstants = require('../constants/FluxCartConstants');

// Actions 객체 정의
var FluxCartActions = {

  // 초기 상품 데이터를 받는다.
  receiveProduct: function(data) {
    AppDispatcher.handleAction({
      actionType: FluxCartConstants.RECEIVE_DATA,
      data: data
    })
  },

  // 상품을 선택한다.
  selectProduct: function(index) {
    AppDispatcher.handleAction({
      actionType: FluxCartConstants.SELECT_PRODUCT,
      data: index
    })
  },

  // 카트에 담는다.
  addToCart: function(sku, update) {
    AppDispatcher.handleAction({
      actionType: FluxCartConstants.CART_ADD,
      sku: sku,
      update: update
    })
  },

  // 카트에서 제거한다.
  removeFromCart: function(sku) {
    AppDispatcher.handleAction({
      actionType: FluxCartConstants.CART_REMOVE,
      sku: sku
    })
  },

  // 카트의 보이기/숨김 설정
  updateCartVisible: function(cartVisible) {
    AppDispatcher.handleAction({
      actionType: FluxCartConstants.CART_VISIBLE,
      cartVisible: cartVisible
    })
  }

};

module.exports = FluxCartActions;
```

<br>
## Stroes

Actions는 정의되었고 이제 Stores를 구현할 차례이다.<br>
각 Store는 어플리케이션의 상태를 관리한다.

*(역: Actions는 Action creator methods가 정의된 객체)*

***ProductStore.js***

```javascript
var AppDispatcher = require('../dispatcher/AppDispatcher');
var EventEmitter = require('events').EventEmitter;
var FluxCartConstants = require('../constants/FluxCartConstants');
var _ = require('underscore');

// 데이터 포인트 초기화
var _product = {}, _selected = null;

// mock API로부터 데이터를 로드하기 위한 메서드
function loadProductData(data) {
  _product = data[0];
  _selected = data[0].variants[0];
}

// 현재 선택된 상품을 저장
function setSelected(index) {
  _selected = _product.variants[index];
}


// EventEmitter를 통한 ProductStore 확장
var ProductStore = _.extend({}, EventEmitter.prototype, {

  // 상품 반환
  getProduct: function() {
    return _product;
  },

  // 선택된 상품 반환
  getSelected: function(){
    return _selected;
  },

  // change이벤트
  emitChange: function() {
    this.emit('change');
  },

  // change 이벤트 리스너 등록
  addChangeListener: function(callback) {
    this.on('change', callback);
  },

  // change 이벤트 리스너 제거
  removeChangeListener: function(callback) {
    this.removeListener('change', callback);
  }

});

// AppdDispatcher의 - Register callback
AppDispatcher.register(function(payload) {
  var action = payload.action;
  var text;

  switch(action.actionType) {

    // RECEIVE_DATA 액션에 대한 동작
    case FluxCartConstants.RECEIVE_DATA:
      loadProductData(action.data);
      break;

    // SELECT_PRODUCT 액션에 대한 동작
    case FluxCartConstants.SELECT_PRODUCT:
      setSelected(action.data);
      break;

    default:
      return true;
  }

  // 액션에 대한 동작이 끝났다면 change이벤트 발생
  ProductStore.emitChange();
  return true;
});
module.exports = ProductStore;
```

위에서 두개의 private 메서드를 정의하였다. 

* **localProductData**: `_product` 객체의 mock product data를 로드한다.
* **setSelected**: 상품의 변화를 저장하기 위해 사용한다.

Public 메서드인 `getProduct`와 `getSelected`는 내부 객체를 반환한다.

그리고 마지막으로, `AppDispatcher`에게 switch statement를 가지고있는 하나의 콜백을 등록했다.<br>
이는 *payload*와 *action*에 따라 알맞는 동작을 수행하기 위해 필요하며, 마지막에 *change*이벤트를 발생시킨다.<br>
따라서 뷰에서 새로운 상태를와 업데이트를 표시할 수 있다.

***CartStore.js***

```javascript
var AppDispatcher = require('../dispatcher/AppDispatcher');
var EventEmitter = require('events').EventEmitter;
var FluxCartConstants = require('../constants/FluxCartConstants');
var _ = require('underscore');

// 데이터 포인트 초기화
var _products = {}, _cartVisible = false;

// 카트에 상품을 추가한다.
function add(sku, update) {
  update.quantity = sku in _products ? _products[sku].quantity + 1 : 1;
  _products[sku] = _.extend({}, _products[sku], update)
}

// 카트의 보임/숨김을 설정한다.
function setCartVisible(cartVisible) {
  _cartVisible = cartVisible;
}

// 카트에서 상품을 제거한다.
function removeItem(sku) {
  delete _products[sku];
}

// EventEmitter를 통한 CartStore 확장.
var CartStore = _.extend({}, EventEmitter.prototype, {

  // 카트 상품들을 반환
  getCartItems: function() {
    return _products;
  },

  // 상품 갯수 반환
  getCartCount: function() {
    return Object.keys(_products).length;
  },

  // 카트 상품들의 총 가격 반환
  getCartTotal: function() {
    var total = 0;
    for(product in _products){
      if(_products.hasOwnProperty(product)){
        total += _products[product].price * _products[product].quantity;
      }
    }
    return total.toFixed(2);
  },

  // 카트의 보임/숨김 상태 반환
  getCartVisible: function() {
    return _cartVisible;
  },

  // change 이벤트 발생
  emitChange: function() {
    this.emit('change');
  },

  // change 이벤트 리스너 등록
  addChangeListener: function(callback) {
    this.on('change', callback);
  },

  // change 이벤트 리스너 제거
  removeChangeListener: function(callback) {
    this.removeListener('change', callback);
  }

});

// AppDispathcer에 콜백 등록
AppDispatcher.register(function(payload) {
  var action = payload.action;
  var text;

  switch(action.actionType) {

    // CART_ADD action에 대한 동작
    case FluxCartConstants.CART_ADD:
      add(action.sku, action.update);
      break;

    // CART_VISIBLE action에 대한 동작
    case FluxCartConstants.CART_VISIBLE:
      setCartVisible(action.cartVisible);
      break;

    // CART_REMOVE action에 대한 동작
    case FluxCartConstants.CART_REMOVE:
      removeItem(action.sku);
      break;

    default:
      return true;
  }

  // 이벤트 발생
  CartStore.emitChange();
  return true;
});

module.exports = CartStore;
```

*CartStore*는 *ProductStore*와 유사한 패턴으로 구현되었다.

`_products`객체를 현재 카트에 담긴 상품들을 저장하기 위해 사용하였고,<br>
`_cartVisibility`boolean은 현재 카트의 숨김/보임 상태를 저장한다.

이 다음 구현할 Controller View에서 사용하기 위한 좀 더 복잡한 public 메서드들을 추가하였다.

* getCartItems
* getCartCount
* getCartTotal

<br>
## Controller View

ControllerView는 top level의 컴포넌트로써 Store의 public 메서드를 호출했을 때 chnage 이벤트를 받고 어플리케이션의 상태를 업데이트한다. 이 상태는 props를 통해 자식 컴포넌트들에게 전달된다.

*(역: props는 단순한 객체의 프로퍼티들이 아닌, 자식 컴포넌트들에게 전달할 값들을 저장하는 공간)*

ControllerView는 다음과 같은 책임을 갖는다.

* Store의 public 메서드를 호출했을 때 어플리케이션의 상태를 저장한다.
* 자식 컴포넌트들을 구성하고 props를 통해 상태를 나타내는 프로퍼티들을 전달한다.
* Store의 change이벤트를 받는다.

***FluxCartApp.react.js***

```javascript
var React = require('react');
var CartStore = require('../stores/CartStore');
var ProductStore = require('../stores/ProductStore');
var FluxProduct = require('./FluxProduct.react');
var FluxCart = require('./FluxCart.react');

// Stores로부터 State(정보)를 받는 메서드
function getCartState() {
  return {
    product: ProductStore.getProduct(),
    selectedProduct: ProductStore.getSelected(),
    cartItems: CartStore.getCartItems(),
    cartCount: CartStore.getCartCount(),
    cartTotal: CartStore.getCartTotal(),
    cartVisible: CartStore.getCartVisible()
  };
}

// 메인 ControllerView 정의
var FluxCartApp = React.createClass({

  // Stores로부터 초기상태를 받아온다.
  getInitialState: function() {
    return getCartState();
  },

  // change 이벤트 리스너를 Stores에 추가한다.
  componentDidMount: function() {
    ProductStore.addChangeListener(this._onChange);
    CartStore.addChangeListener(this._onChange);
  },

  // Stroes에서 change 이벤트 리스너를 제거한다.
  componentWillUnmount: function() {
    ProductStore.removeChangeListener(this._onChange);
    CartStore.removeChangeListener(this._onChange);
  },

  // 자식 컴포넌트들을 렌더링하고 props를 통해 상태를 전달한다.
  render: function() {
    return (
      <div className="flux-cart-app">
        <FluxCart products={this.state.cartItems} count={this.state.cartCount} total={this.state.cartTotal} visible={this.state.cartVisible} />
        <FluxProduct product={this.state.product} cartitems={this.state.cartItems} selected={this.state.selectedProduct} />
      </div>
    );
  },

  // Store의 변경에 따라 state를 저장하는 메서드(이벤트 리스너)
  _onChange: function() {
    this.setState(getCartState());
  }

});
module.exports = FluxCartApp;
```

*getCartState* 메서드를 구현하면서 시작하였다. 이 메서드는 각 Store의 현재 상태를 받아오고 저장한다.<br>
이 메서드는 getInitialState에서 처음으로 호출되고, Stores의 change 이벤트리스너에서 호출된다.

change 이벤트를 받기위해 각 Store에 리스너를 등록하였고, 해제할 수 있는 메서드도 정의하였다.

*render*메서드에서 *FluxCart*와 *FluxProduct* 컴포넌트들을 연결하였다. 또 이 부분에서 상태 porps을 전달할 수 있도록 하였다.

<br>
## Product View

이제 ControllerView에서 전달된 props를 받아 상품 출력 부분을 풍부하고 인터렉티브하게 만들어보도록 한다.

![image](https://cloud.githubusercontent.com/assets/12269563/8906723/cf42e00a-34ab-11e5-9ffe-2e33a04b55f0.gif)

***FluxProduct.react.js***

```javascript
var React = require('react');
var FluxCartActions = require('../actions/FluxCartActions');

// FluxProduct View
var FluxProduct = React.createClass({

  // Actions를 통해 상품을 카트에 추가한다.
  addToCart: function(event){
    var sku = this.props.selected.sku;
    var update = {
      name: this.props.product.name,
      type: this.props.selected.type,
      price: this.props.selected.price
    }
    FluxCartActions.addToCart(sku, update);
    FluxCartActions.updateCartVisible(true);
  },

  // Actions를 통해 상품을 선택한다.
  selectVariant: function(event){
    FluxCartActions.selectProduct(event.target.value);
  },

  // ProductView를 렌더링한다.
  render: function() {
    var ats = (this.props.selected.sku in this.props.cartitems) ?
      this.props.selected.inventory - this.props.cartitems[this.props.selected.sku].quantity :
      this.props.selected.inventory;
    return (
      <div className="flux-product">
        <img src={'img/' + this.props.product.image}/>
        <div className="flux-product-detail">
          <h1 className="name">{this.props.product.name}</h1>
          <p className="description">{this.props.product.description}</p>
          <p className="price">Price: ${this.props.selected.price}</p>
          <select onChange={this.selectVariant}>
            {this.props.product.variants.map(function(variant, index){
              return (
                <option key={index} value={index}>{variant.type}</option>
              )
            })}
          </select>
          <button type="button" onClick={this.addToCart} disabled={ats  > 0 ? '' : 'disabled'}>
            {ats > 0 ? 'Add To Cart' : 'Sold Out'}
          </button>
        </div>
      </div>
    );
  },

});
module.exports = FluxProduct;
```

우선 *render*메서드에서 컴포넌트의 Action method와 엘리먼트가 묶이도록 정의하였다.<br>
Actions를 임포팅 함으로써, 각 action을 호출할 수 있고 업데이트를 할 수 있게 되었다.

* **selectProduct** - 현재 선택된 상품과 옵션(option, variant)을 저장한다.
* **addToCart** - 현재 선택된 상품을 카트에 추가하고 카트가 보이도록 한다.

*render*메서드 안에서 판매 가능한 상품들이 얼마나 있는지 계산하였다.<br>

<br>
## Cart View

Cart를 보여주도록 한다. 그런데 무엇을 보여줄 것인가를 정하기 위해 CartView를 구현한다.<br>
어플리케이션에서, 한 상품이 cart에 추가되었을 때, 그 상품이 선택된 옵션을 한 줄로 보여준다.<br>
만약 더 많은 개수의(variant) 상품으로 변경하였다고 할지라도 화면의 출력에서 새로운 줄을 추가하지는 않는다.<br>
대신 표시되는 그 개수가 선택된 값으로 증가할 것이며, 그에 따른 가격도 재 조정 될 것이다.<br>
*(역: Interactive한 View를 설명하는 내용)*

![image](https://cloud.githubusercontent.com/assets/12269563/8906722/cf1c92ce-34ab-11e5-9c29-cd5a8bd3182f.gif)

***CartView.js***

```javascript
var React = require('react');
var FluxCartActions = require('../actions/FluxCartActions');

// Flux cart view
var FluxCart = React.createClass({

  // Hide cart via Actions
  closeCart: function(){
    FluxCartActions.updateCartVisible(false);
  },

  // Show cart via Actions
  openCart: function(){
    FluxCartActions.updateCartVisible(true);
  },

  // Remove item from Cart via Actions
  removeFromCart: function(sku){
    FluxCartActions.removeFromCart(sku);
    FluxCartActions.updateCartVisible(false);
  },

  // Render cart view
  render: function() {
    var self = this, products = this.props.products;
    return (
      <div className={"flux-cart " + (this.props.visible ? 'active' : '')}>
        <div className="mini-cart">
          <button type="button" className="close-cart" onClick={this.closeCart}>×</button>
          <ul>
            {Object.keys(products).map(function(product){
              return (
                <li key={product}>
                  <h1 className="name">{products[product].name}</h1>
                  <p className="type">{products[product].type} x {products[product].quantity}</p>
                  <p className="price">${(products[product].price * products[product].quantity).toFixed(2)}</p>
                  <button type="button" className="remove-item" onClick={self.removeFromCart.bind(self, product)}>Remove</button>
                </li>
              )
            })}
          </ul>
          <span className="total">Total: ${this.props.total}</span>
        </div>
        <button type="button" className="view-cart" onClick={this.openCart} disabled={Object.keys(this.props.products).length > 0 ? "" : "disabled"}>View Cart ({this.props.count})</button>
      </div>
    );
  },

});

module.exports = FluxCart;
```

3개의 이벤트 메서드를 갖는다.

* **closeCart** - cart를 다든다.
* **openCart** - cart를 연다.
* **removeFromCart** - cart에 저장된 상품을 제거하고 cart를 닫는다.

cart를 렌더링 할 때, `map`메서드를 사용하여 `<li>`태그를 구성하고 `key`속성을 추가하였다.<br>
이 key속성은 속성은 컴포넌트에게 동적인 자식 엘리먼트같은 것들을 추가할 때 유용하다.<br>
만약 이 코드를 지우고 콘솔창을 열어보면<br>
React가 `key`가 셋팅되지 않았다고 말하고 있는 경고를 던져줄 것이며, 꽤 이상한 렌더링을 경험할 것이다.<br>

<br>
## Wrap Up

직접 구현한 어플리케이션과 아래의 데모 페이지와 비교해보고 이런 저런 동작들을 테스트해보도록 하자.

여기에 그치지 말고, 데모 소스코드를 가져와서 새로운 피처들을 추가해보도록 하자. 예를 들어, 상품을 *react-router*를 활용하여 그리드로 출력한다던가 1개 이상의 여러 옵션을 선택할 수 있게 한다던가 해보도록 하자.

* [SourceCode](https://github.com/scotch-io/react-flux-cart)
* [Demo Page](http://react-flux-cart.scotch.io/)



