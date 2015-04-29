# Weekly Magazine
* [Javascript Weekly] [Issue 229 — April 24, 2015](http://javascriptweekly.com/issues/229)
* [HTML5 Weekly] [Issue 185 — April 23, 2015](http://html5weekly.com/issues/185)
* [Node Weekly] [Issue 83 - April 23, 2015](http://nodeweekly.com/issues/83)

<br><br>

# Weekly Pick!

    Elimate JavaScript Code Smells

> ELIMINATE JAVASCRIPT CODE SMELLS
> http://elijahmanor.github.io/talks/js-smells/#/

이번 위클리중에서는 Elijah Manor가 만든 javascript code smell에 관한 사이트가 제일 눈이 띄었는데 사이트다보니 전부 다룰순 없고 몇개를 선정해 소개하려 한다.
사이트 타이틀에서 알수 있듯 자바스크립트에서 문제가 있을만한 코드와 그것의 리팩토링 방법을 다루고 있고 아마도 지속적으로 업데이트가 될것같다.

### Switch statement smell

#### Smelly Code

``` javsacript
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

    default:
      throw new Error('Invalid shape: ' + shape);
  }

  return area;
}

getArea('Triangle',  { width: 100, height: 100 });
getArea('Square',    { width: 100 });
getArea('Rectangle', { width: 100, height: 100 });
getArea('Bogus');
```

위 코드는 [Uncle Bob](https://twitter.com/unclebobmartin)이 제안한 SOLID 원칙중 Open/closed principle을 위반했다. 
Open/close priciple(OCP)는 소프트웨어의 엔터티들(클래스, 모듈, 함수등등)은 확장에는 열려있고 수정에는 닫혀있어야한다는 원칙으로
각 엔터티들은 코드를 수정하지 않고도 행동이 확장 될수 있어야한다는 뜻이다.

#### 새로운 모양을 추가해보자

``` javascript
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

기능의 확장(모양의 추가)이 이루어질때 기존 코드가 수정될수 밖에 없다.

#### 그래서 무었을?

전략패턴을 이용한다.
전략 패턴을 이용해 수정한 코드는 아래와 같다.

``` javascript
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

이렇게 수정하면 getArea의 내용을 수정하지 않고 shapes에 모양들을 추가하는것으로 getArea 펑션의 기능이 확장된다

#### 새로운 모양의 추가

``` javascript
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

Circle이란 모양이 추가 되었고 기존코드의 수정없이 getArea에서 사용할 수 있다.

#### 또 다른 문제??

모양의 이름에 해당하는 **매직스트링**이 있다.

``` javascript
function getArea(shape, options) {
  var area = 0;

  switch (shape) {
    case 'Triangle':
      area = .5 * options.width * options.height;
      break;
    /* ... more code ... */
  }

  return area;
}

getArea('Triangle', { width: 100, height: 100 });
```

Triangle과 같은 모양의 이름이 하드코딩되어 들어간 매직스트링이 있다.
오브젝트 타입의 상수로 정의 해서 사용한다.

``` javascript
var shapeType = {
  triangle: 'Triangle'
};

function getArea(shape, options) {
  var area = 0;
  switch (shape) {
    case shapeType.triangle:
      area = .5 * options.width * options.height;
      break;
  }
  return area;
}

getArea(shapeType.triangle, { width: 100, height: 100 });
```

혹은 ES6의 Const와 Symbol을 이용해 상수 객체를 정의한다.

``` javsacript 
const shapeType = {
  triangle: new Symbol()
};
```

#### 툴
이런 문제들을 완벽하게 검증해내는 방법은 없지만
eslint의 no-switch옵션과 no-complext-switch-case 옵션을 통해 부분적으로는 감지가 가능하다

