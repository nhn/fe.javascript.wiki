# Weekly Magazine
* [Javascript Weekly] [Issue 235 — June 5, 2015](http://javascriptweekly.com/issues/235)
* [HTML5 Weekly] [Issue 191 — June 3, 2015](http://html5weekly.com/issues/191)
* [Node Weekly] [Issue 89 - June 4, 2015](http://nodeweekly.com/issues/89)

<br><br>
# Weekly Pick!
### 자바스크립트 코드의 냄새

    Javascript Code Smell

> 원문 링크 : (http://elijahmanor.com/javascript-smells/)


<br><br>
## 



## Code Smell
1. 코드를 본다.
2. 뭔가 이상하다. 꺼림칙하다.
3. 구린내가 난다.
4. 리팩토링을 한다.

> A code smell is a surface indication that usually corresponds to a deeper problem in the system<br>
> --- CodeSmell by Martin Fowler

## JavaScript Code Smell
여러분의 자바스크립트 코드가 JSHint rules를 잘 지킨다고 해서, 그 코드가 올바르고 깨끗하다는 것을 나타내는 것은 아니다.<br>
그래서, 자주 마주하게 되는 냄새나는 코드들을 소개하고 어떻게 리팩토링을 하는지 알아보고자 한다.

<br><br>
## 1. 중복 코드 (구린내의 제왕)
> 깨끗한 코드는 중복이 없고 표현력이 높다.<br>
> 초반부터 간단한 추상화를 고려하여 개발한다.<br>
> --- Ron Jeffries (Extreme Programming Installed, Extream Programming Adventure in C# 저자)

#### 예시
![image](https://cloud.githubusercontent.com/assets/12269563/8151927/5ba85768-1351-11e5-9fc0-49c0763cee02.png)<br>
```javascript
var boxes = document.querySelectorAll('.Box');

[].forEach.call(boxes, function(element, index) {
    element.innerText = "Box: " + index;
    element.style.backgroundColor = 
        '#' + (Math.random() * 0xFFFFFF << 0).toString(16);
});

var circles = document.querySelectorAll(".Circle");

[].forEach.call(circles, function(element, index) {
    element.innerText = "Circle: " + index;
    element.style.color = 
        '#' + (Math.random() * 0xFFFFFF << 0).toString(16);
});
```

#### 문제
* Copy & Paste Smell
* 비슷한 흐름을 가진 로직

#### 감지
* jsinspect (`npm install jsinspect`)<br>
  ![image](https://cloud.githubusercontent.com/assets/12269563/8097921/e4aab67c-1023-11e5-9e50-29f7e7545630.png)

* gulp나 grunt를 통해 jsinspect 사용할 수 있다.
  * `npm install grunt-jsinpsect`
  * `npm install gulp-jsinspect`

* jscpd라는 유사한 툴도 있으며,<br>
  JavaScript, TypeScript, C#, Ruby, CSS, SCSS, HTML 등 여러 언어를 지원한다.

#### 리팩토링
```javascript
function getRandomColor() {
    return '#' + (Math.random() * 0xFFFFFF << 0).toString(16);
}

function $$(selector) {
    return [].slice.call(document.querySelectorAll(selector || '*'));
}

function updateElement(selector, textPrefix, styleProperty) {
    $$(selector).forEach((element, index) => {
        element.innerText = textPrefix + ': ' + index;
        element.style[styleProperty] = getRandomColor();
    });
}

updateElement('.Box', 'Box', 'backgroundColor');
updateElement('.Circle', 'Circle', 'color');
```


<br><br>
## 2. Switch Statement
> 깨끗한 코드는 결코 설계자의 의도를 숨기지 않는다. 오히려 명쾌한 추상화와 단순한 제어문으로 가득하다.<br>
> --- Grady Booch (Object Oriented Analysis and Design with Application 저자)

switch문을 사용하는 이유는 무엇인가? 혹은 왜 `if...else if...else`를 사용하는가?<br>
아마도, 심사숙고한 이후의 선택이기 보단 그냥 당장 손쉬운 선택이니까 사용한 것은 아닌가?<br>

switch문은 보통 개방-폐쇄 원칙(open/close principle, OCP)을 지키기 어렵고,<br>
두개 이상의 책임을 갖는 경우가 대부분이다.<br>
또한 다형성을 고려해봐야 할 여지를 남겨둔다.<br>

자바스크립트에서는 switch문을 다른 언어들 보다 더 쉽게 대체할 수 있다.

#### 예시
```javascript
function getArea(shape, options) {
    var area = 0;

    switch (shape) {
        case 'Triangle':
            area = .5 * options.width * options.height;
            break;
        case 'Square':
            area = Math.pow(options.width, 2);
            break;
        case 'Rectangle':
            area = options.width * options.height;
            break;
        case 'Circle':
            area = Math.PI * Math.pow(options.radius, 2);
            break;
        default:
            throw new Error('Invalid shape: ' + shape);
    }
    return area;
}
```

#### 문제
* 일단 함수가 길다. 너무 길다.
* 개방 폐쇄 원칙을 위반한다.
* 단일 책임 원칙을 위반한다.
* Magic String
  * http://en.wikipedia.org/wiki/Magic_string

#### 감지
* esLint
  * [esLint-plugin-smells](https://github.com/elijahmanor/eslint-plugin-smells)
    * `no-switch`
    * `no-complex-switch-case`

#### 리팩토링
1) 전략 패턴 사용
```javascript
(function(shapes) { // triangle.js
    var Triangle = shapes.Triangle = function(options) {
        this.width = options.width;
        this.height = options.height;
    };
    Triangle.prototype.getArea = function() {
        return 0.5 * this.width * this.height;
    };  
}(window.shapes = window.shapes || {}));

function getArea(shape, options) {
    var Shape = window.shapes[shape], area = 0;
  
    if (Shape && typeof Shape === 'function') {
        area = new Shape(options).getArea();
    } else {
        throw new Error('Invalid shape: ' + shape);
    }
  
    return area;
}

getArea('Triangle',  { width: 100, height: 100 });
getArea('Square',    { width: 100 });
getArea('Rectangle', { width: 100, height: 100 });
getArea('Bogus');
```

2) 확장
```javascript
// circle.js
(function(shapes) {
    var Circle = shapes.Circle = function(options) {
        this.radius = options.radius;
    };

    Circle.prototype.getArea = function() {
        return Math.PI * Math.pow(this.radius, 2);
    };

    Circle.prototype.getCircumference = function() {
        return 2 * Math.PI * this.radius;
    };
}(window.shapes = window.shapes || {}));
```

#### 그렇지만..
switch문은 완전히 사용하지 않을 수는 없고 허용되어야만 하는 경우도 있다.<br>
(보통 컴파일 언어의 factory메서드 같은 경우)<br>
또한 때론 다형성 구현보다 switch문으로 구현하는 것이 더 효과적인 경우도 있다. (사실 거의 없다.)<br>
(새로운 유형의 추가보다는 함수의 추가가 더 많이 이루어질 경우)<br>


<br><br>
## 3. `this`의 구렁텅이
여러 종류의 context binding 기법이 모던브라우저에서 native레벨로 지원되고 있다.<br>
이제 `that`, `self`, `selfie` 방식을 굳이 사용할 필요는 없다.<br>
만약 하위버전 브라우저가 지원범위에 포함된다면<br>
bind와 forEach등의 함수들은 폴리필을 사용하면 된다.

#### 예시
```javascript
function Person() {
    this.teeth = [{ clean: false }, { clean: false }, { clean: false }];
};

Person.prototype.brush = function() {
    var that = this;

    this.teeth.forEach(function(tooth) {
        that.clean(tooth);
    });
    console.log('brushed');
};

Person.prototype.clean = function(tooth) {
    tooth.clean = true;
}

var person = new Person();
person.brush();
console.log(person.teeth);
```

#### 문제
* `that`

#### 탐지
* esLint
  * `consistent-this`
  * `no-extra-bind`
  * [esLint-plugin-smells](https://github.com/elijahmanor/eslint-plugin-smells)
    * `no-this-assign`


#### 리팩토링
1) bind
```javascript
Person.prototype.brush = function() {
    this.teeth.forEach(function(tooth) {
        this.clean(tooth);
    }.bind(this));

    console.log('brushed');
};
```

2) forEach의 context parameter
```javascript
Person.prototype.brush = function() {
    this.teeth.forEach(function(tooth) {
        this.clean(tooth);
    }, this);

    console.log('brushed');
};
```

3) ECMAScript 2015(ES6)
```javascript
Person.prototype.brush = function() {
    this.teeth.forEach(tooth => {
        this.clean(tooth);
    });

    console.log('brushed');
};
```

4) Functional Programming
```javascript
Person.prototype.brush = function() {
    this.teeth.forEach(this.clean.bind(this));

    console.log('brushed');
};
```


<br><br>
## 4. String 연산
문자열 연산은 개발에서 피할 수는 없으면서 가독성은 떨어진다.<br>
반복되는 문자열 연산을 깔끔하고 구조적으로 바꿀 필요가 있다.<br>

#### 예시
```javascript
var build = function(id, href) {
    return $( "<div id='tab'><a href='" + href + "' id='"+ id + "'></div>" );
}
```

#### 문제
* 반복되는 문자열 연산

#### 감지
* esLint
  * [esLint-plugin-smells](https://github.com/elijahmanor/eslint-plugin-smells)
    * `no-complex-string-concat`

#### 리팩토링
1) [Tweet Sized JavaScript Templating Engine](http://mir.aculo.us/2011/03/09/little-helpers-a-tweet-sized-javascript-templating-engine/)
```javascript
function t(s, d) {
    for (var p in d) {
        s = s.replace(new RegExp('{' + p + '}', 'g'), d[p]);
    }
    return s;
}

var build = function(id, href) {
    var options = {
        id: id
        href: href
    };

    return t('<div id="tab"><a href="{href}" id="{id}"></div>', options);
}
```

2) ES6
```javascript
var build = (id, href) => `<div id="tab">
    <a href="${href}" id="${id}">
</div>`;
```

3) 또다른 대안
* Lodash or Underscore
* Angular
* React
* Ember
* 등등..


<br><br>
## 5. 복잡한 체이닝
유지보수, 디버깅이 어렵고 가독성도 떨어진다.<br>
나눌건 나누고 합칠건 합치자.<br>
체이닝이 만능은 아니다.<br>

#### 예시
```javascript
$(document).ready(function() {
    $('.Component')
        .find('button')
        .addClass('Component-button--action')
        .click(function() { alert('HEY!'); })
    .end()
    .mouseenter(function() { $(this).addClass('Component--over'); })
    .mouseleave(function() { $(this).removeClass('Component--over'); })
    .addClass('initialized');
});
```

#### 문제
* `.Component`였다가 중간엔 `button`으로 바꼈다가 다시 `.Component`로 바뀐다.<br>
  복잡하다.

#### 감지
* esLint
  * [esLint-plugin-smells](https://github.com/elijahmanor/eslint-plugin-smells)
    * `no-complex-chaining`

#### 리팩토링
* `.Component` 분리
* `.Component button` 분리
* `$(document).ready()` 분리

```javascript
// Event Delegation before DOM Ready
$(document).on('mouseenter mouseleave', '.Component', function(e) {
    $(this).toggleClass('Component--over', e.type === 'mouseenter');  
});

$(document).on('click', '.Component button', function(e) {
    alert('HEY!');
});

$(document).ready(function() {
    $('.Component button').addClass('Component-button--action');
});
```


<br><br>
## 6. 지나친 관여
> 논리가 간단해야 버그가 숨어들지 못한다. 의존성을 최대한 줄여야 유지보수가 쉬워진다.<br>
> ...<br>
> 원칙 없는 최적화로 코드를 망치려는 유혹은 하지 말자. 깨끗한 코드는 한 가지만을 제대로 한다.<br>
> --- Bjarne Stroustrup (C++)

클래스들간의 관계가 지나치게 친밀하다면 구린내가 난다.<br>
서로 지나치게 관여하는 클래스는 고전에 나오는 비운의 연인처럼 갈라놔야 한다.<br>
메서드 이동, 필드 이동, 단방향 전환, 클래스 추출, 의존성주입, 메세지 브로커 등 수많은 기술을 동원해서라도 ***꼭 갈라놓자***.

#### 예시
```javascript
function ShoppingCart() { 
    this.items = [];
}
ShoppingCart.prototype.addItem = function(item) {
    this.items.push(item);
};

function Product(name) {
    this.name = name;
}
Product.prototype.addToCart = function() {
    shoppingCart.addItem(this);
};

var shoppingCart = new ShoppingCart();
var product = new Product('Socks');
product.addToCart();
console.log(shoppingCart.items);
```

#### 문제
* 숨막히게 쪼이는 의존성

#### 리팩토링
```javascript
function ShoppingCart() { this.items = []; }
ShoppingCart.prototype.addItem = function(item) {
    this.items.push(item);
};

function Product(name, shoppingCart) {
    this.name = name;
    this.shoppingCart = shoppingCart;
}
Product.prototype.addToCart = function() {
    this.shoppingCart.addItem(this);
};

var shoppingCart = new ShoppingCart();
var product = new Product('Socks', shoppingCart);
product.addToCart();
console.log(shoppingCart.items);
```


<br><br>
## 7. 쉴새없는 요청/호출/응답
데이터 바인딩 도중 데이터가 매우 빠르게 변하는 상황이 있다고 하면,<br>
적절히 참아내는게 중요하다.

#### 예시
```javascript
var search = document.querySelector('.Autocomplete');

search.addEventListener('input', function(e) {
    // Make Ajax call for autocomplete
    console.log(e.target.value);
});
```

#### 문제
* 문자 입력할 때마다 이벤트 발생 및 Ajax 호출

#### 리팩토링 (With [lodash](https://lodash.com/))
1) Throttle
```javascript
var search = document.querySelector('.Autocomplete');

search.addEventListener('input', _.throttle(function(e) {
    // Make Ajax call for autocomplete
    console.log(e.target.value);
}, 500));
```

2) Debounce
```javascript
var search = document.querySelector('.Autocomplete');

search.addEventListener('input', _.debounce(function(e) {
    // Make Ajax call for autocomplete
    console.log(e.target.value);
}, 500));
```

#### 참고 : Throttle과 Debounce
키를 입력하는 동안 발생하는 이벤트가 있다.<br>
어떤 키를 10초동안 누른다.<br>
기본적으로는 10초동안 쉴새없이 이벤트가 계속 발생한다.<br>

Throttle과 Debounce의 대기시간을 3초로 잡으면,<br>
Throttle은 3초, 6초, 9초, 12초에 이벤트가 발생한다.<br>
Debounce는 13초에 이벤트가 발생한다.<br>


<br><br>
## 8. 익명함수의 냄새
익명함수는 함수표현식을 이용하는 방법이다.<br>
람다 함수와 즉시실행함수, 모듈패턴 등의 다양한 활용성이 있지만 동시에 여러가지 문제점을 가지고 있다.<br>

#### 1. Stack Trace
* 예시
  ```html
  <input type="text" id="test1">
  <input type="text" id="test2">

  <script>
      var test1 = document.getElementById('test1'),
          test2 = document.getElementById('test2');

      test1.addEventListener('keypress', function() {
          console.log('event - keypress');
      });
      test2.addEventListener('keyup', function() {
          console.log('event - keyup')
      });
  </script>
  ```
  ![image](https://cloud.githubusercontent.com/assets/12269563/8147799/2f8eeca8-12b8-11e5-98ce-48407658c283.png)

* 문제
  * 이벤트 리스너를 구별할 수 없다.

* 개선
  ```html
  <input type="text" id="test1">
  <input type="text" id="test2">
  
  <script>
      var test1 = document.getElementById('test1'),
          test2 = document.getElementById('test2');

      test1.addEventListener('keypress', function keypressEvent() {
          console.log('event - keypress');
      });
      test2.addEventListener('keyup', function keyupEvent() {
          console.log('event - keyup')
      });
  </script>
  ```
  ![image](https://cloud.githubusercontent.com/assets/12269563/8147834/4d83f360-12b9-11e5-83d9-120df128a0d9.png)

#### 2. Dereference
* 예시
  ```javascript
  var btn = document.getElementById('myButton');

  btn.addEventListener('click', function() {
      alert('alert-once');
      //btn.removeEventListener('click', ????);
  });
  ```

* 문제
  * 익명함수의 reference를 모르기 때문에 이벤트를 제거할 수 없다.

* 개선
  ```javascript
  var btn = document.getElementById('myButton');

  btn.addEventListener('click', function handler() {
      alert('alert-once');
      this.removeEventListener('click', handler);
  });
  ```

#### 3. Code Reuse
* 예시
  ```javascript
  var btn1 = document.getElementById('myBtn1'),
      btn2 = document.getElementById('myBtn2');

  btn1.addEventListener('click', function() {
      console.log('myBtn1 - hello world');
  });
  btn2.addEventListener('click', function() {
      console.log('myBtn2 - hello world');
  });
  ```

* 문제
  * 중복 로직

* 해결
  ```javascript
  var btn1 = document.getElementById('myBtn1'),
      btn2 = document.getElementById('myBtn2'),
      reuseFn = function(event) {
          var target = event.target || event.srcElement;  // Support IE6 - 8
          console.log(target.id + ' - hello world');
      };

  btn1.addEventListener('click', reuseFn);
  btn2.addEventListener('click', reuseFn);
  ```

<br>
#### 참고: 익명함수 관련 버그 (~IE8 - JScript 5.8)


![image](https://cloud.githubusercontent.com/assets/12269563/8160235/e33ea6e4-13a8-11e5-94fd-2a4857750083.png)

<br>
1. 익명함수의 기명(식별자, identifier)이 Enclosing Scope에 노출된다.
  * Bug ( ~IE8 )
    ```javascript
    var f = function funcId(){};
    typeof funcId;  // "function"
    ```
  
  * In normal operation
    ```javascript
var f = function funcId(){};
typeof funcId;  // "undefined"
    ```

<br>
2. 함수 표현식임에도 불구, 기명(식별자, identifier)이 있다면 호이스팅 현상에 노출된다.
  * Bug ( ~IE8, hoisting )
    ```javascript
    typeof funcId; // "function"
    var f = function funcId(){};
    ```

  * In normal operation
    ```javascript
    typeof funcId; // "undefined"
    var f = function funcId(){}
    ```

<br>
3. 함수 표현식에서 서로다른 두개의 함수 객체를 생성한다.(중복생성)
  * Bug( ~IE8)
    ```javascript
    var f = function funcId(){};
    f === funcId; // false

    f.expando = 'foo';
    funcId.expando; // undefined
    ```

  * In normal operation
    ```javascript
    var f = function funcId(){};
    f === funcId; // Uncaught ReferenceError

    f.expando = 'foo';
    funcId.expando; // Uncaught ReferenceError
    ```

<br>
4.  Condition Block에 영향을 받지 않는다.

  * Bug (~IE8)
    ```javascript
    var f = function funcId() {
        return 1;
    };
    if (false) {
        f = function funcId(){
            return 2;
        };
    }
    funcId(); // 2
    ```

  * In normal operation
    ```javascript
    var f = function funcId() {
        return 1;
    };
    if (false) {
        f = function funcId(){
            return 2;
        };
    }
    funcId(); // Uncaught ReferenceError
    f(); // 1
    ```

> 출처: http://kangax.github.io/nfe/#jscript-bugs


<br><br>
## Reference
> JavaScript Code Smells, http://elijahmanor.com/javascript-smells/<br>
> 로버트 C.마틴, 『클린코드』, 박재호-이해영 옮김, 인사이트<br>
> 마틴 파울러, 『리팩토링』, 김지원 옮김, 한빛미디어