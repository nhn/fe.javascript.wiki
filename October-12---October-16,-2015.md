# Weekly Magazine
* [Javascript Weekly] [Issue 254 — October 9, 2015](http://javascriptweekly.com/issues/254)
* [HTML5 Weekly] [Issue 210 — October 7, 2015](http://html5weekly.com/issues/210)
* [Node Weekly] [Issue 108 — October 8, 2015](http://nodeweekly.com/issues/108)

<br>
# Weekly Pick!
### Javascript의 Iterator와 Generator

> 원문<br>
http://www.ociweb.com/resources/publications/sett/javascript-iterators-and-generators/?utm_source=javascriptweekly&utm_medium=email

<br>
ECMAScript 2015(a.k.a. ES6)에서 새롭고 많은 기능들이 추가되었다. 대부분은 이해하기 쉽지만, iterator와 generator는 좀더 이해하기 위한 노력이 필요하다.<br>
이 글은 여러분이 iterator와 generator를 활용할 수 있도록 가이드(baseline)를 제공한다.

(역: 예제코드는 NodeJS-v4.1.1(V8) 지원 문법을 기준으로 변경하였다. 원문은 ES6, Firefox 지원 문법 기준)

이 글은 ES6의 문법, arrow, class, destructing, for-of, let/const, spread operator들이 사용되었는데, 문법들에 대한 이해가 필요하다면 아래 사이트들을 참고하면 된다.

1. [https://github.com/lukehoban/es6features](https://github.com/lukehoban/es6features)
2. [http://java.ociweb.com/mark/](http://java.ociweb.com/mark/)
3. (역: [NHNEnt-javascript](https://github.com/nhnent/fe.javascript/wiki/FE-Weekly)에 ES6의 문법들을 잘 설명한 글들이 있다.)

Iterator
--

Iterator는 `next`메서드를 가지고있는 객체이다. 이 메서드는 순차적으로 원소들을 탐하며, 각 `next`메서드 호출마다 새로운 객체를 반환한다.
이 객체들은 `value` 와(또는 = and/or) `done` 프로퍼티들을 가지고 있으며, 탐색이 완료되면 `done`프로퍼티가 true가 된다.
대부분의 iterator들은 탐색이 완료될때, `value`를 생략한다. —> `return {done: true};`

Iterable은 `Symbol.iterator`라는 메서드를 가지고있는 객체이다. 이 메서드가 iterator를 반환한다.

#### Iterable/Iterator Example
피보나치 수열을 생성하는 코드를 작성하였다. `fibonacci`가 참조하고 있는 객체는 iterable이다.<br>

```javascript
const fibonacci = {
    [Symbol.iterator]() {
        let n1 = 0, n2 = 1, value;
        return {
            next() {
                value = n1;
                n1 = n2;
                n2 = value + n2;
                // [value, n1, n2] = [n1, n2, n1 + n2]

                if (value > 100) {
                    return {done: true};
                } else {
                    return {value};
                }
            }
        };
    }
};

for (const n of fibonacci) {
    console.log(n);
}

```
![fibonacci](http://leeminkyu.github.io/images/javascript/fibonacci.png)

Iterable Object
--

아래는 기본적인 iterable 객체들 이다.

1. `Array` - 원소들을 탐색한다.
2. `Set` - 원소들을 탐색한다.
3. `Map` - 원소들을 key/value 쌍으로 탐색한다.
4. DOM `NodeList` - `Node`객체들을 탐색한다.
5. primitive `string` - 각 유니코드별로 탐색한다.

<br>
`Array`(typed array 포함), `Set`, `Map`의 아래 메서드들은 iterator를 반환한다.

1. `entries` - key,value쌍 [key, value]
2. `keys`
3. `values`

이 메서드들에서 리턴되는 객체는 iterable이면서 iterator이다.<br>
`Array`에서 key는 인덱스들을 나타내며, `Set`에서의 key,value는 둘다 value이다.

커스텀 객체는 `Symbol.iterator` 메서드를 추가함으로써 iterable이 될 수 있다.

```javascript
function objectEntries(obj) {
    let index = 0,
        keys = Object.getOwnPropertyNames(obj)
                .concat(Object.getOwnPropertySymbols(obj)); // Reflect.ownKeys(obj);

    return {
        [Symbol.iterator]() {
            return this;
        },
        next() {
            if (index === keys.length) {
                return {done: true};
            } else {
                let k = keys[index],
                    v = obj[k];
                index += 1;

                return {value: [k, v]};
            }
        }
    };
}

let obj = {foo: 1, bar: 2, baz: 3};
for (const pair of objectEntries(obj)) {    // for (let [k, v] of objectEntries(obj))
    console.log(pair[0], 'is', pair[1]);  // console.log(k, 'is', v);
}
```
![iterable](http://leeminkyu.github.io/images/javascript/iterable.png)

Iterable Consumers
--

다음 문법들은 iterable을 사용한다.

<br>
**for-of loop**

```javascript
for (const value of someIterable) {
    // ...
}
```

<br>
**spread Operator**

```javascript
// iterable의 모든  value들이 arr에 추가된다.
let arr = [firstElem, ...someIterable, lastElem];

// iterable의 모든 value들이 arguments에 추가된다. 
someFunction(firstArg, ...someIterable, lastArg);
```
![spread](http://leeminkyu.github.io/images/javascript/spread.png)

<br>
**Positional Destructing**

```javascript
// iterable의 첫 3개 값들이 저장된다.
let [a, b, c] = someIterable;
```
![positional-destructing](http://leeminkyu.github.io/images/javascript/positional-destructing.png)

<br><br>

Generators
--

Generator는 iterable이자 iterator인 객체의 특별한 종류이다. 이 객체들은 일시정지와 재시작 기능을 여러 반환 포인트들을 통해 사용할 수 있다. 이러한 반환 포인트들은 `yield` 키워드를 통해 구현할 수 있으며, 오직 generator 함수에서만 사용할 수 있다. 각 `next`호출마다 다음 `yield`의 expression이 반환된다.<br>
`yield value`를 사용하면 한가지 값을 반환할 수 있고, `yield* iterable`을 사용하면 해당되는 iterable에서 값들을 순차적으로 반환시킬 수 있다.

generator의 반복이 끝나는 지점은 `return` 키워드 또는 에러 발생 또는 함수의 끝부분까지 모두 수행된 이후이다. 그리고 이때 done 프로퍼티가 true가 될 것이다.

이러한 generator함수는 generator 객체를 반환하며, `function*` 키워드로 정의할 수 있다. 또는 클래스에서 메서드 이름 앞에 `*`을 붙여 정의할 수도 있다.

A Basic Generator
--

```javascript
function* myGenFn() {
    yield 1;
    yield 2;
    return 3;
}

let iterator = myGenFn(),
    capture;

console.log('--------------- do-while loop ---------------');
do {
    capture = iterator.next();
    console.log(capture);
} while (!capture.done);

//또는
console.log('\n--------------- for-of loop ---------------');
for (const n of myGenFn()) {
    console.log(n);
}
```
<br>
![generator](http://leeminkyu.github.io/images/javascript/generator.png)

`return`문을 사용하지 않았다면, 마지막 `next`호출에서 value가 3이 아닌 undefined가 반환되었을 것이다.

Fibonacci Generator
--

다음은 generator를 이용한 fibonacci 수열 생성이다.

```javascript
function* fibonacci() {
    let prev = 0, curr = 1; // [prev, curr] = [0, 1];
    yield prev;
    yield curr;
    while (true) {
        let temp = prev;
        prev = curr;
        curr = temp + curr;
        // [prev, curr] = [curr, prev + curr];
        
        yield curr;
    }
}

for (const n of fibonacci()) {
    if (n > 100) break;
    console.log(n);
}
```

또한 generator 메서드를 포함하고 있는 객체로 구현할 수 있다.

```javascript
let fib = {
    *[Symbol.iterator]() {
        let prev = 0, curr = 1; // [prev, curr] = [0, 1];
        yield prev;
        yield curr;
        while (true) {
            let temp = prev;
            prev = curr;
            curr = temp + curr;
            // [prev, curr] = [curr, prev + curr];
            
            yield curr;
        }
    }
};

for (const n of fib) {
  if (n > 100) break;
  console.log(n);
}
```

Generator Methods
--

* `next(value)`<br>
이 메서드는 다음 밸류를 얻는 역할을 하며, iteraotr의 `next`메서드와 유사하다. 이는 optional arguments를 받는다는 점이 다른데, (첫번째 호출에서는 받지 않는다.) 이 매개변수는 이전 `yield [expression]` 의 반환값으로 사용된다. (아래 예시를 참고.)<br>
![generator-next-arguments](http://leeminkyu.github.io/images/javascript/generator-next-arguments.png)<br>

```javascript
    function* fibonacci() {
        var fn1 = 1;
        var fn2 = 1;
        while (true) {  
            var current = fn2;
            fn2 = fn1;
            fn1 = fn1 + current;

            var reset = yield current;
            console.log('----> reset', reset);
            if (reset) {
                fn1 = 1;
                fn2 = 1;
            }
        }
    }

    var sequence = fibonacci();
    console.log(sequence.next().value);     // 1
    console.log(sequence.next().value);     // 1
    console.log(sequence.next().value);     // 2
    console.log(sequence.next().value);     // 3
    console.log(sequence.next().value);     // 5
    console.log(sequence.next().value);     // 8
    console.log(sequence.next(true).value); // reset = true -> yield 1
    console.log(sequence.next().value);     // 1
    console.log(sequence.next().value);     // 2
    console.log(sequence.next().value);     // 3
```

* `return(value)`<br>
이 메서드는 매개변수로 온 값을 value로써 반환하고, generator를 종료시킨다. `{value: value, done: true}`

* `throw(exception)`<br>
이 메서드는 에러를 받아서 발생시키고, generator를 종료시킨다.  generator내부에서 에러를 catch 구문을 통해 잡아낼 수 있다. 또한 내부에서 catch구문으로 처리할 경우 generator는 종료되지 않는다.<br>
![generator-throw-error](http://leeminkyu.github.io/images/javascript/generator-throw-error.png)

Summary
--
Iterator가 훌륭하다면 Generator 더욱 훌륭하다. for-of loop, spread operator, destructing을 완벽하게 활용하기 위해서 Iterator와 Generator에 대한 이해가 중요하다.
