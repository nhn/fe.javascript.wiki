# Weekly Magazine
* HTML, Node, Javascript 위클리는 크리스마스 연휴로 발행되지 않았습니다.

<br>
# Weekly Pick!
###Composition and Compose

> 원문<br>
http://www.chrisstead.com/archives/1026/composition-and-compose/

<br><br>
##### *역: 원문의 예제 코드와 계산이 다 틀려있어서 예제 코드를 조금씩 변경하였음*

<br><br>
함수형 프로그래밍에서 다수의 함수를 합성하는 것은 새로운 함수를 만드는것에서 가장 핵심이 되는 부분이다.

### Lodash 방식 (The Lodash Way)
Lodash나 Underscore와 같은 라이브러리들을 보면, 그들은 아래와 같은 방식의 함수 체이닝을 통해서 함수를 합성한다.

```javascript
_(myValue).chain()
    .filter(fn1)
    .map(fn2)
    .reduce(fn3);
```

<br>
### Naive Generic Composition

아래 예시에 나와있는 합성은 다음과 같은 경우를 제외하면 적용하기에 훌륭하다.

1. 합성하려는 함수들의 매개변수와 반환 값들의 통로가 직관적으로 딱 맞지는 않은 경우
2. 합성을 위한 일반적이지 않은 특별한 전략이 필요한 경우

이 합성방식은 새로운 변환 동작들을 만들고 말끔하게 연결할 수 있도록 해준다.<br>
아래 예시는 일반적인 함수 합성 방식의 기초적인 구현이다.

```javascript
// arguments와 같은 유사배열 객체를 실제 배열 객체로 변환
// @param {*} arrayLike Array-like object
function toArray(arrayLike) {
    return arr = Array.prototype.slice.call(arrayLike);
}

// 이 방식은 수학적인 함수합성과 굉장히 유사하다.
// 그래서 매개변수 이름도 그냥 "f", "g"이다.
function simpleCompose(f, g) {
    return function() {
        var args = toArray(arguments);

        // f(g(x)) 이때 x = args
        return f.call(null, g.apply(null, args));
    };
}
```

두 함수가 `simpleCompose`를 통해 합성되면 우리는 새로운 동작의 함수를 얻게 된다.<br>
`x * (y + z)`동작을 하는 함수를 `add`함수와 `multiply`함수의 합성만으로 만들 수 있는 것이다. 이 방식이 어쩌면 먼 길을 돌아가는 것처럼 보일 수 있지만 더욱 크고 복잡한 로직에서 함수합성은 그 흐름을 단순화시켜줄 수 있다.

```javascript
function add(a, b) {
    return a + b;
}
function multiply(a, b) {
    return a * b;
}
function multiplySumByX(x) {
    return simpleCompose(multiply.bind(nulll, x), add);
}

multiplySumByX(5)(6, 7); // 65
multiplySumByX(10)(9, 3); // 120

// 3 * (x + y)
var tripleSum = multiplySumByX(3);
tripleSum(15, 6); // 63
tripleSum(8, 4); // 36
```

그런데 안타깝게도 위의 합성 방식은 함수를 한번에 두 개씩 밖에 합성하지 못한다.<br>
그때그때 두 개 이상의 여러 함수를 합성할 수 있다면 더욱 효과적일 것이다.

<br>
### Iterative Composition

기존의 `simpleCompose`함수를 업그레이드시켜보자. `simpleCompose`함수를 기반으로 더욱 파워풀한 합성방식을 만들어 사용할 수 있다. 아직은 여전히 `simpleCompose`가 두 개의 함수만 받을 수 있지만, 앞으로 더 많은 함수를 받아서 합성시킬 것이다.

```javascript
// initial function
function identity(value) {
    return value;
}

// f(g(x));
function compositor(f, g) {
    return function() {
        var args = toArray(arguments);
        return f.call(null, g.apply(null, args));
    };
}

//@param {...Function} fns
function iteratingCompose(fns) {
    var finalFn = identity;

    fns = toArray(arguments);
    fns.forEach(function(fn) {
        finalFn = compositor(finalFn, fn);
    });

    return finalFn;
}
```

코드가 조금 더 늘었지만, 훨씬 더 파워풀해졌다. 다음 예제를 통해 새로운 함수들을 만들고 검증해보자.

```javascript
var add3 = add.bind(null, 3),
    double = multiply.bind(null, 2),
    subtract5 = add.bind(null, -5),
    divideBy10 = multiply.bind(null, 0.1),
    // (((x + 3) * 2) - 5) / 10
    doSomeArithmetic = iteratingCompose(divideBy10, subtract5, double, add3);

doSomeArithmetic(8); // 1.7
doSomeArithmetic(99); // 19.9
```

*(역: [함수형 프로그래밍 컨셉](https://github.com/nhnent/fe.javascript/wiki/November-9---November-13,-2015) 위클리에서 언급했던 것처럼 compose의 매개변수는 반대 순서대로 수행)*

간단한 수식부터 시작해서 꽤 복잡한 수식까지 합성함수를 통해 쉽게 해결하였다. 다음 예제에서 전체 코드를 확인하고 수식이 아닌 조금 더 복잡한 문제들을 함수 합성을 통해 해결해보자.

```javascript
/***************
 * 유틸리티
 ***************/
function toArray(arrayLike) {
    return Array.prototype.slice.call(arrayLike);
}
function add(a, b) {
    return a + b;
}
function multiply(a, b) {
    return a * b;
}

/***************
 * 함수 합성
 ***************/
// initial function
function identity(value) {
    return value;
}

// f(g(x));
function compositor(f, g) {
    return function() {
        var args = toArray(arguments);
        return f.call(null, g.apply(null, args));
    };
}

//@param {...Function} fns
function iteratingCompose(fns) {
    var finalFn = identity;

    fns = toArray(arguments);
    fns.forEach(function(fn) {
        finalFn = compositor(finalFn, fn);
    });

    return finalFn;
}

/***************
 * 어플리케이션 코드
 ***************/
function filter(predicate, list) {
    return list.filter(predicate);
}

function map(fn, list) {
    return list.map(fn);
}

function reduce(fn, list) {
    return list.reduce(fn);
}

function isTaxable(record) {
    return record.taxable;
}

function computeSubtotal(record) {
    return record.price * record.quantity;
}

function salesTaxFactory(rate) {
    return multiply.bind(null, rate);
}

// 세금 구하기
var getSalesTax = iteratingCompose(
    salesTaxFactory(0.075), // 7.5%가 세금
    reduce.bind(null, add), // 전체 가격 (세금 포함)
    map.bind(null, computeSubtotal), // 과세 물품 중간 정산
    filter.bind(null, isTaxable) // 과세 물품 필터링
);

// 물품 리스트
var saleItems = [
    {
        name: 'Paper Towels',
        quantity: 3,
        price: 2,
        taxable: true
    },
    {
        name: 'Paring Knife',
        quantity: 1,
        price: 7,
        taxable: true
    },
    {
        name: 'Bananas',
        quantity: 11,
        price: .7,
        taxable: false
    },
    {
        name: 'Trash Bags',
        quantity: 1,
        price: 11,
        taxable: true
    }
];

getSalesTax(saleItems); // 1.8
```

순차적인 연산을 통해 간단하면서도 깔끔하게 문제를 해결하였다. 즉, 함수 연결을 위해 합성을 사용함으로써, 문제를 해결하기 위한 각 스텝의 간단한 함수 셋들을 정의할 수 있게 되고, 이 각각의 것들이 간단하고 이해하기 쉬우면서도 조합이 되면 복잡한 연산을 수행할 수 있다는 것이다.

<br>
### Reducing Composition

이제 `reduce`를 사용하여, `forEach` 루프를 타지 않는, 조금 더 깔끔한 구현을 해보려고 한다.
결과는 `iteratingCompose`와 똑같다.

```js
function identity(value) {
    return value;
}

function compositor(f, g) {
    return function () {
        var args = toArray(arguments);
        return f.call(null, g.apply(null, args));
    };
}

//@param {...Function} fns
function reducingCompose(fns) {
    fns = toArray(arguments);
    return fns.reduce(compositor, identity);
}
```

이제 단 한 가지 문제가 남았는데, 함수 합성에서 함수가 아닌 값이 매개변수로 들어오면 에러가 발생한다는 것이다.

<br>
### The Final

지금까지 총 3단계의 과정을 거쳐왔고 이제 마지막 예외처리 과정만이 남았다.

1. 두 함수의 단순한 합성 `simpleCompose`
2. forEach iteration을 통한 합성 `iteratingCompose`
3. reduce를 활용한 합성 `reducingCompose`
4. **예외처리**

예외처리는 단순하게 매개변수들에서 함수가 아닌 타입이 있는지만 확인하면 된다.
reduce를 적극적으로 활용하면 손쉽게 예외처리를 할 수 있다.

```js
function identity(value) {
    return value;
}

function compositor(f, g) {
    return function () {
        var args = toArray(arguments);
        return f.call(null, g.apply(null, args));
    };
}

function checkFunctionArgs(args) {
    var badArgs = args.filter(function (value) {
        return (typeof value !== 'function');
    });
    if(badArgs.length) {
        throw new Error('Compose cannot be applied to non-function values', badArgs);
    }
}

function compose(fns) {
    fns = toArray(arguments);
    checkFunctionArgs(fns);
    return fns.reduce(compositor, identity);
}
```
