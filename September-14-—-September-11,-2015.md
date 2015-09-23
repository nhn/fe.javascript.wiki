# Weekly Magazine
* [Javascript Weekly] [Issue 250 — September 18, 2015](http://javascriptweekly.com/issues/250)
* [HTML5 Weekly] [Issue 207 — September 16, 2015](http://html5weekly.com/issues/207)
* [Node Weekly] [Issue 104 — September 17, 2015](http://nodeweekly.com/issues/104)

<br>
# Weekly Pick!
### 거의 알려지지않은 ES5 객체 리터럴에 대한 사실

> 원문<br>
http://www.2ality.com/2015/08/object-literals-es5.html?utm_source=javascriptweekly&utm_medium=email

<br>

이 포스트는 다음과 같은, ES5객체에 대해 거의 알려지지 않은 사실들을 다룬다.

1. [ES5는 getter와 setter를 다룬다.](#user-content-1-es5는-getter-들과-setter들을-가지고있다)
2. [마지막 속성 뒤 콤마는 맞는 문법이다.](#user-content-2-마지막-속성-뒤-콤마는-맞는-문법이다)
3. [가끔 속성키에 쿼테이션을 사용할 필요가 없다.](#user-content-3-가끔-속성키에-쿼테이션을-사용할-필요가-없다)
4. [예약어들을 따옴표로 감싸진 속성키로 사용할수 있다.](#user-content-4-예약어를-쿼테이션-처리가-되지-않은-속성키로-사용할수-있다)
5. [딕셔너리 처럼 객체를 사용하는 것은 놀랍도록 까다롭다.](#user-content-5-딕셔너리-처럼-객체를-사용하는-것은-놀랍도록-까다롭다)


### 1. ES5는 getter들과 setter들을 가지고있다.

ES5는 getter들과 setter들을 지원한다. [속성 디스크립터](http://speakingjs.com/es5/ch17.html#_defining_accessors_via_property_descriptors)나 객체 리터럴을 통해 생성할 수 있다.

```javascript
    var obj = {
        get foo() {
            return Math.random();
        },
        set foo(value) {
            console.log('SET foo = '+value);
        },
    };
```

REPL 에서 obj를 사용해보자: 

```javascript
    > obj.foo
    0.6029663002118468
    > obj.foo
    0.99780507478863
    > obj.foo = 123;
    SET foo = 123
```

### 2. 마지막 속성 뒤 콤마는 맞는 문법이다.

ES5 부터 마지막 프로퍼티 후에 들어가는 콤마는 틀린 문법이 아니다. 그것은 속성들을 재배열 하려할때 도움이 될것이다. 특히, 한라인에 하나의 프로퍼티가 사용될 경우.

```javascript
  var translations = {
        yes: 'ja',
        no: 'nein',
        perhaps: 'vielleicht',
    };
```

### 3 가끔 속성키에 쿼테이션을 사용할 필요가 없다.

ES5 명세의 속성 문법룰은 객체리터럴의 속성명은 다음과 같다고 말한다.

* 하나의 식별자
* 문자리터럴
* 숫자 리터럴

#### 3.1 속성명으로서의 문자 리터럴

쿼테이션으로 감싼 임의의 문자열을 속성키로 사용할수 있다.
 
```javascript
    var obj = {
        '#§$%': true,
        " \t\n": true,
    };
```

#### 3.2 속성 이름으로서의 식별자들

만약 속성키가 하나의 식별자라면, 쿼테이션으로 감쌀필요가 없다. 식별자들은 반드시 유니코드문자 또는 언더스코어, 달러문자로 시작되어야 한다.

```javascript
    var obj = {
        π: true,
        привет: true,
        café: true,
        $$$: true,
    };
```

#### 3.3 속성 이름으로서의 숫자

만약 당신이 숫자 리터럴을 객체리터럴의 프로퍼티명으로 사용한다면, 쿼테이션으로 감쌀 필요가 없다. 숫자리터럴은 16진법 표기를 포함한다. 하지만 음수표기법은 불가능하다. 마이너스 즉, 대쉬는 자바스크립트 숫자객체에 일부로 포함되지 않기 때문이다. 자바스크립트에선 연산자일 뿐이다.

```javascript
    var obj = {
        1e2: true,
        1e-2: true,
        .234: true,
        0xFF: true,
    }
```

숫자 리터럴에 의해 표현되는 숫자들은 오브젝트 키가 되기 전에 문자열로 변환된다.

```javascript
    > Object.keys(obj)
    [ '100', '255', '0.01', '0.234' ]
```

식별자들에 반해서, 숫자 리터럴들은 점(dot) 연산자 뒤에 사용될수 없다.

```javascript
    > obj.0xFF
    SyntaxError: Unexpected token
    > obj[0xFF]
    true
```

#### 3.4 권고

나의 추천은(ES5 혹은 그 다음버전을 위해)

* 코드를 위한 객체에선, 프로퍼티 명으로 식별자만을 사용할것을 권한다. 가능하면 쿼테이션은 사용하지 말라.
* 데이터를 위한 객체에선, 종종 속성명으로 쿼테이션을 사용한다.
* JSON 데이터 포맷은 필수적으로 더블 쿼테이션 처리를 해야 한다. 

```javascript
    > JSON.parse('{ hello: 3 }')
    SyntaxError: Unexpected token h
    > JSON.parse("{ 'hello': 3 }")
    SyntaxError: Unexpected token 
    > JSON.parse('{ "hello": 3 }')
    { hello: 3 }
```

### 4. 예약어를 쿼테이션 처리가 되지 않은 속성키로 사용할수 있다.

ES3 에서는, instanceof나 new 같은 예약어들을 속성명으로 사용하려면 쿼테이션으로 감싸야 했다.

```javascript
    > var obj = { 'new': 123 };
    > obj['new']
    123
```

ES5에서는 더 이상 그럴 필요가 없다.

```javascript
    > var obj = { new: 123 };
    > obj.new
    123
```

### 5. 딕셔너리 처럼 객체를 사용하는 것은 놀랍도록 까다롭다.

ES5는 내부적으로 딕셔너리같은(맵이란 이름으로 잘 알려진)데이터 구조를 위한 지원을 하지 않는다. 그러므로 문자열에서 임의의 값들로 구조 객체를 딕셔너리로 프로그래밍 하는것은 좋지않다. 게다가 키값을 문자열로 구성하는 데에는, 3가지의 문제가 있다.
<br>

먼저 맵객체로 사용된 객체의 메서드들을 실행할수 없다. 당신이 실행할 어떤 메소드의 이름이 데이터값이 될수도 있다.

```javascript
    > var data = { hasOwnProperty: true };
    > data.hasOwnProperty('someKey')
    TypeError: boolean is not a function
```

두번째로, 상속에 주의해야 한다. 속성이나 in 연산자를 통해 받아온 값들은 상속된 속성들을 포함하여, 다음과 같은 원치 않는 경우를 보게 될수도 있다.

```javascript
    > var data = {}; // empty dictionary
    > 'toString' in data
    true
    > data.toString
    [Function: toString]
```

세번째로, 속성키인 ``` __proto__ ``` 는 다양한 엔진에서 특별한 동작을 발생시킨다. 그래서 이 속성을 데이터를 위해 사용할 수 없다. 다음처럼 이 키를 그냥 넘기도록 우회적인 방법이 있다.

```javascript
    function escapeKey(key) {
        // Escape '__proto__', its escaped version etc.
        if (key.indexOf('__proto__') === 0) {
            return key+'%';
        } else {
            return key;
        }
    }
    function getValue(obj, key) {
        return obj[escapeKey(key)];
    }
    function setValue(obj, key, value) {
        obj[escapeKey(key)] = value;
    }
```


#### 5.1 dict 패턴

만약 prototype이 null이 되면 객체는 딕셔너리로 가장 잘 동작한다. (소위 말하는 dict 패턴이다)<br>
이는 두개의 문제를 해결한다.

```javascript
    > var dict = Object.create(null);
    > dict.foo = 123;
    > 'toString' in dict
    false
    > dict.toString
    undefined
    > 'foo' in dict
    true
```

문제 1과 3은 여전히 남아있다. 어떤 메소드를 dict 패턴(프로토타입이 없기 때문에 어떤 상속도 하지 않는) 에서 구동시킬수 없고, 반드시 ``` __proto__ ``` 를 피해야한다.
<br>
ES6는 임의의 키를 가진 데이터를 위해 사용할수 있는, 내장된 Map 구조를 가지고 있다.
<br>

dict 패턴에 대해서 더 많은 정보를 위해선 : "말하는 자바스크립트"의 "[The dict Pattern: 프로토타입들이 없는 객체들은 맵보다 더 낫다](http://speakingjs.com/es5/ch17.html#dict_pattern)" 섹션을 참조 하라.

### 6. 객체 리터럴에 대한 추가적인 이야기

* ES5의 객테리터럴 : "말하는 자바스크립트"의 "[객체 리터럴](http://speakingjs.com/es5/ch17.html#object_literals)"
* ES6의 객체리터럴 : "Exploring ES6"의 "[New OOP features besides classes](http://exploringjs.com/es6/ch_oop-besides-classes.html)"
