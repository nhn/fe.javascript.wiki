# Weekly Magazine
* [Javascript Weekly] [Issue 250 — September 25, 2015](http://javascriptweekly.com/issues/251)
* [HTML5 Weekly] [Issue 206 — September 23, 2015](http://html5weekly.com/issues/207)
* [Node Weekly] [Issue 104 — September 24, 2015](http://nodeweekly.com/issues/105)

<br>
# Weekly Pick!
### 자바스크립트 생성자(constructors) 이해하기

> 원문<br>
https://css-tricks.com/understanding-javascript-constructors/

<br><br>
생성자(constructors)에 대해 제대로 아는것은 자바스크립트 언어를 진짜로 이해하기 위해 중요한 일이다. 자바스크립트는 많은 다른 언어와 달리 클래스를 지원하지 않지만, 유사한 기능을 하는 생성자를 갖고 있다. 이 튜토리얼에서, 구체적으로 생성자를 탐구하고 자바스크립트 객체를 만들기 위해 사용하는 방법을 확인 할 수 있다.<br>
생성자는 일반 함수와 같은 형태지만, 일반 함수와는 달리  "new" 키워드를 사용한다. 생성자에는 두가지 유형이 있는데, 런타임 실행 환경에서 자동으로 이용가능한 Array, Object와 같은 네이티브(native) 생성자와 객체 자신의 타입에 대한 속성과 메소드를 정의한 사용자 정의 생성자가 있다.
<br><br>
생성자는 동일한 속성과 메소드를 갖고있는 다수의 유사 객체를 생성 할 때 유용하다. 다음은 일반 함수와 구별하기 위해 생성자의 이름을 대문자로 시작하는 컨벤션(convention)이다. 다음 코드를 살펴보자.

```javascript
function Book() { 
  // unfinished code
} 
var myBook = new Book();
```
위 코드의 마지막 라인에서는 Book의 인스턴스를 생성하면서 변수에 할당했다. Book 생성자에서 아무것도 하지 않아도 myBook은 Book의 인스턴스다. 여기서 Book 생성자는 "new" 키워드와 함수 이름을 대문자로 시작하는 것을 제외하고는 일반 함수와 다르지 않은 것을 볼 수 있다.

### 인스턴스 타입 결정

객체가 다른 하나의 인스턴스인지 여부를 확인하려면, instanceof 연산자를 사용하면된다.
```javascript
myBook instanceof Book    // true
myBook instanceof String  // false
```

instanceof 연산자의 오른쪽이 함수가 아니면 에러가 발생되므로, 주의해야한다.
```javascript
myBook instanceof {};
// TypeError: invalid 'instanceof' operand ({})
```

인스턴스 타입을 찾는 또다른 방법은 생성자 속성을 사용하는 것이다. 모든 객체 인스턴스는 생성자 함수를 가리키는 생성자 속성을 갖고 있다. 다음 코드를 보자.
```javascript
myBook.constructor == Book;   // true
```

myBook의 생성자 속성이 Book을 가리키기 때문에, 결과는 true이다. 모든 객체는 prototype으로 부터 생성자 속성을 상속받는다.
```javascript
var s = new String("text");
s.constructor === String;      // true

"text".constructor === String; // true

var o = new Object();
o.constructor === Object;      // true

var o = {};
o.constructor === Object;      // true

var a = new Array();
a.constructor === Array;       // true

[].constructor === Array;      // true
```

인스턴스 타입을 체크하기 위해 생성자 속성 체크를 사용할 수 있다고 해도, instanceof 연산자만을 사용하도록 권고하고있다. 왜냐하면 생성자 속성은 덮어 쓸 수 있으므로, 인스턴스의 유형을 확인하는 신뢰할 수 있는 방법이 아니기 때문이다.

### 사용자 정의 생성자 함수
생성자는 유사한 기능을 가진 두개 이상의 객체를 만들 수 있는 빵틀과 같다. 즉, 생성자를 사용하는 이점은 쉽게 동일한 속성과 메소드를 갖고 있는 다수의 객체를 생성할 수 있다는 것이다.
<br><br>
다음의 코드를 보자.
```javascript
function Book(name, year) {
  this.name = name;
  this.year = '(' + year + ')';
}
```

Book 생성자는 현재 인스턴스의 name과 year속성에 전달된 매개변수를 할당하는 "new" 키워드로 호출될 때, 두개의 매개변수 name과 year를 예상한다. 그래서 생성자는 초기화 된 name과 year 속성을 가진 객체를 만드는데 사용될 수 있다.

```javascript
var firstBook = new Book("Pro AngularJS", 2014);
var secondBook = new Book("Secrets Of The JavaScript Ninja", 2013); 
var thirdBook = new Book("JavaScript Patterns", 2010);
 
console.log(firstBook.name, firstBook.year);           
console.log(secondBook.name, secondBook.year);           
console.log(thirdBook.name, thirdBook.year); 
```
이 코드는 콘솔에 다음과 같은 로그를 남긴다.

![](https://cdn.css-tricks.com/wp-content/uploads/2015/09/console-log.png)

위에서 볼 수 있듯이, 각각의 인수로 Book생성자를 호출하여 빠르게 많은 수의 다양한 book 객체들을 구축할 수 있다. 이것은  자바스크립트 Array()와 Data() 같은 내장 된 생성자에서 사용하는 것과 동일한 패턴이다.

### Object.defineProperty 함수

Object.defineProperty()는 모든 필요 속성을 설정하는데 도움을 주기 위해 생성자 안쪽에서 사용할 수 있다. 다음의 코드를 살펴보자.

```javascript
function Book(name) { 
  Object.defineProperty(this, "name", { 
      get: function() { 
        return "Book: " + name;       
      },        
      set: function(newName) {            
        name = newName;        
      },               
      configurable: false     
   }); 
}

var myBook = new Book("Single Page Web Applications");
console.log(myBook.name);    // Book: Single Page Web Applications

// we cannot delete the name property because "configurable" is set to false
delete myBook.name;    
console.log(myBook.name);    // Book: Single Page Web Applications

// but we can change the value of the name property
myBook.name = "Testable JavaScript";
console.log(myBook.name);    // Book: Testable JavaScript
```
이 코드에서는 Object.defineProperty() 내부 접근자 속성을 사용했다. 접근자 속성은 어떤 속성이나 메소드도 포함하고 있지 않지만, 속성을 읽을 때 호출하는 getter와 속성에 쓸때 호출하는 setter를 정의하고 있다.
<br><br>
getter는 setter가 전달 받은 인수로 속성에 할당한 값을 반환할 것으로 예상된다. 이 생성자는 설정을 하거나 인스턴스의 name 속성 변경은 허용하지만 삭제하는 것은 허용하지 않는다. 그리고 name의 값을 얻을 때, getter는 name 앞에 “Book: “문자열을 붙여서 반환한다.

### 객체 리터럴(literal) 표기법은 생성자보다 선호된다

자바스크립트 언어는 Object(), Array(), String(), Number(), Boolean(), Date(), Function(), Error(), RegExp()와 같은 아홉개의 내장된 생성자를 갖고있다. 값을 생성할 때, 객체 리터럴과 생성자 중 어떤 것을 사용하느냐는 사용자 마음이지만, 객체 리터럴이 생성자에 비해 쉽게 읽을 수 있을 뿐만 아니라 구문 분석시에 최적화 될 수 있기 때문에 더 빠르게 실행된다는 것은 염두해 두어야 한다. 간단한 객체가 필요하다 하더라도 리터럴을 고수하는 것이 최선이다.

```javascript
// a number object
// numbers have a toFixed() method
var obj = new Object(5);
obj.toFixed(2);     // 5.00

// we can achieve the same result using literals
var num = 5;
num.toFixed(2);     // 5.00

// a string object
// strings have a slice() method 
var obj = new String("text");
obj.slice(0,2);     // "te"

// same as above
var string = "text";
string.slice(0,2);  // "te"
```
위 코드에서 볼 수 있듯이 리터럴과 생성자 사이에는 거의 차이기 없고, 리터럴에서도 메소드를 호출 할 수 있다. 왜냐하면 우리가 리터럴에서 메소드를 호출할 때, 뒤에서 동작하는 자바스크립트는 리터럴을 변환하여 임시 객체를 생성함으로써  프리미티브(primitive)값에서 객체 메소드 사용이 가능해지기 때문이다. (그 후에 자바스크립트는 임시 객체를 삭제한다.)

###  “new” 키워드 사용이 핵심이다

모든 생성자 전에 new 키워드를 사용하는 것을 기억하는 것은 중요하다. 만약 우리가 실수로 “new”를 잊었다면 새롭게 생성되는 객체 대신 글로벌 객체가 수정될 것이다. 다음 코드를 보자.

```javascript
function Book(name, year) {
  console.log(this);
  this.name = name;
  this.year = year;
}

var myBook = Book("js book", 2014);  
console.log(myBook instanceof Book);  
console.log(window.name, window.year);

var myBook = new Book("js book", 2014);  
console.log(myBook instanceof Book);  
console.log(myBook.name, myBook.year);
```

new 키워드 없이 Book생성자를 호출한다면, 사실상 그냥 return문 없는 함수를 호출 한 것이다. 그리고 Book생성자 안의 this는 myBook이 아닌 Window일 것이다. 다시말해 의도하지 않는 결과를 생산하는 코드를 만드는 두 글로벌 변수을 무심코 생성한 것이다. 하지만 우리가 “new”와 함께 함수를 호출할때 컨텍스트는 글로벌(window)에서 인스턴스로 전환된다. 그러므로 “this”는 myBook을 가리키게 된다. 아래는 위 코드의 로그를 브라우저에서 확인한 것이다.

![](https://cdn.css-tricks.com/wp-content/uploads/2015/09/console-log-2.png)

strict모드에서 이 코드는 에러를 발생시킨다. 왜냐하면 strict모드는 실수로 불려지는 new 키워드가 없는 생성자에 대해 보호하기 때문이다.

### 스코프 세이프(scope-safe) 생성자

생성자는 단지 함수이기 때문에 new 키워드 없이 호출 가능하지만, 예상치 못한 결과와 오류에 이르게 할 수 있다. 이 문제에 대한 해결책은 스코프 세이프 생성자다. 우리는 new키워드의 유무와 상관없이 스코프 세이프 생성자를 호출할 수 있다. 그리고 그들은 각각의 형태에서 동일한 결과를 반환한다.
<br><br>
Object, Regex, Array와 같은 대부분의 내장 생성자는 스코프 세이프 생성자다. 그들은 생성자가 new 키워드로 호출되는지 여부를 알아내기 위해 패턴을 사용한다.
<br><br>
만약 new 키워드가 사용되지 않는다면, 객체의 제대로된 인스턴스는 다시 new 키워드로 생성자를 호출하여 생성된다. 다음 코드를 살펴보자.
```javascript
function Book(name) { 
  if (!(this instanceof Book)) { 
    
    // the constructor was called without "new".
    return new Book(name);
  } 
}
```
이 패턴을 사용하여, 위에서 작성한 생성자의 스코프 세이프 버전을 쉽게 다시 작성할 수 있다.

```javascript
function Book(name, year) { 
  if (!(this instanceof Book)) { 
    return new Book(name, year);
  }
  this.name = name;
  this.year = year;
}

var person1 = new Book("js book", 2014);
var person2 = Book("js book", 2014);
console.log(person1 instanceof Book);    // true
console.log(person2 instanceof Book);    // true
```
“this”가 사용자정의 타입의 인스턴스라는 사실은 new 키워드를 사용하지 않았을 때, new 키워드로 다시 생성자를 실행하게 하는 것을 결정하게 해준다.

### 결론
자바스크립트는 (class문을 갖고 있는 언어의 사용자는 이해할 수 없겠지만) class문을 갖고 있지 않다. 하지만, 자바스크립트는 유사한 기능을 하는 생성자를 갖고있다. 생성자는 단지 new 키워드와 함께 사용하는 일반적인 함수다. 생성자는 같은 속성과 메소드를 갖고있는 다수의 유사한 객체를 만들 필요가 있을 때 유용하다.