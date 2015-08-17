# Weekly Magazine
* [Javascript Weekly] [Issue 245 — August 14, 2015](http://javascriptweekly.com/issues/245)
* [HTML5 Weekly] [Issue 201 — August 12, 2015](http://html5weekly.com/issues/201)
* [Node Weekly] [Issue 99 - August 13, 2015](http://nodeweekly.com/issues/99)

<br>
# Weekly Pick!
### Map / Reduce에서 부터 자바스크립트 함수 형 개발까지

> 원문<br>
https://hacks.mozilla.org/2015/01/from-mapreduce-to-javascript-functional-programming/#cite-ref-8

<br><br>
ECMASript 5.1버전 이후로 Array.prototype.map과 Array.prototype.reduce는 주요 브라우저에서 도입하게 되었다. 이 두 함수는 개발자가 더 명확하게 연산을 표현 가능하게 할 뿐만 아니라 배열 탐색을 위한 반복문 작성을 단순화 시키는 역할을 한다. 특히 실제 반복 코드가 새로운 배열을 위해 배열에 맵핑 하는 경우나 수집(accumulation), 검사(checksum) 그리고 다른 유사한 리듀스(축소, reducing) 연산의 반복문 작성을 단순화 시킨다.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/mapreduce_vs_for1.png)<br>
_좌측: 일반 반복문 사용; 우측: map, reduce 사용_

### Map / Reduce
Map은 실제로 결과를 만들기 위해 구조적인 변경 없이 원래의 배열로 계산하는 것을 의미한다. 예를들면, map이 배열을 전달 받았을 때, 결과물은 또다른 배열이 되는 것을 확인할 수 있는데, 기존 배열과의 유일한 차이는 내부요소가 원래의 값이나 타입에서 다른 값이나 타입으로 변형될 것이라는 점이다. 그래서 우리는 위의 예시로 부터 doMap 함수의 다음과 같은 타입 시그니쳐(type signature)를 말할 수 있다.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/doampsig.png)

위의 시그니쳐는 [Number]가 숫자 배열을 의미한다는 것을 나타낸다. 그래서 우리는 시그니쳐를 아래와 같이 읽을 수 있다.

> doMap은 숫자 배열을 불린형 배열로 바꿔주는 함수다.

반면에, 리듀스 연산은 새로운 하나의 입력 데이터 형식의 구조를 변경할 수 있다는 것을 의미한다. 예를 들면, doREduce의 시그니쳐는 다음과 같다.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/doreducesig.png)

여기서는 ```[Number]``` 배열이 사라졌다. 그래서 우리는 ```map```과 ```reduce``` 사이의 주요한 차이를 볼 수 있다.

### 함수형 프로그래밍
사실,  ```map```과 ```reduce```의 개념은 자바스크립트 보다 더 오래됐고, 리스프(Lisp)나 하스켈(Haskell)과 같은 다른 함수형 프로그래밍 언어에서 널리 사용되고 있다. 이에 대한 논평은 더글라스 크락포드가 작성한 유명한 자바스크립트 아티클인 ‘[JavaScript: The World’s Most Misunderstood Programming Language](http://javascript.crockford.com/javascript.html)’에 기록되어있다.

> 중괄호와 투박한 for 문이 포함된 자바스크립트의 C와 같은 문법은 자바스크립트가 일반적인 프로시저형 언어로 보이게 한다. **이는 잘못된 오해인데, 자바스크립트가 C나 자바(Java)보다는 리스프나 스킴(Scheme)과 같은 함수형 언어와 더 유사점이 많이 때문이다.**

이것은 자바스크립트가 함수형 언어와 같은(다른 직교 OOP언어가 할 수 없거나 하지 않는) 일을 할 수 있는 이유중에 하나다. 예를 들면(자바8 이전에는), 자바스크립트에서는 일반적인 ‘콜백(callback)’과 같은 것을 원했다면, 불필요한 ‘익명 클래스’를 생성해야만 했다.

```java
Button button = (Button) findViewById(R.id.button);
button.setOnClickListener(
  new OnClickListener() {
    public void onClick(View v) {
      // do something
    }
  }
);
```

물론 자바스크립트에서 익명 콜백을 사용하는 것에 대해서는 항상 논란이 많다. 특히 구성요소가 계속해서 성장할때에는 콜백 지옥을  경험하기도 한다. 그러나 일급 함수(first-class function)는 콜백의 넘어서는 많은 것을 할 수 있다. 하스켈에서는 함수만으로 퀘이크(Quake) 같은 게임과 유사한 전체 GUI 프로그램을 구성 할 수 있다. 즉, 심지어 일반적으로 프로그램이 구성될 때 필요할 것으로 예상되는 클래스, 메소드, 인터페이스, 탬플릿 및 다른 요소들 없이도 만들 수 있다.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/Frag1.png)<br>
_하스켈로 개발한 퀘이크와 같은 게임의 한부분_

따라서, 자바스크립트 세계에서는 ‘클래스'와 ‘클래스 시스템'을 황급히 구현하는 것이 아닌(개발자가 문제에서 시작할 때 종종 행하는), 프로그램 구성을 하기 위해 유사한 패턴을 따라하는 것이 가능하다.

자바스크립트에서 **함수형 플래버**를 추가하는 것은 전체적으로, 특히 네이티브 API에서 지원하는  map, reduce와 같은 기능을 사용할 때 그렇게 나쁘지 않다. 이 방법을 받아들이는 것은 기능을 재정의 하는 대신 결합하여 보다 간결한 코드를 작성할 수 있다는 것을 의미한다. 유일한 한계는 충분히 기능을 하지 못하는 언어 자체이기에, 우리가 올바른 라이브러리로 해결할 수 있을 지라도 너무 많은 트릭을 사용하면 문제에 직면한다.

```map```과 ```reduce```는 인자나 그에대한 결과물로 다른 함수를 전달 받는다. 이러한 방법들은 함수형 세계의 연산을 구성하는 기본 개념을 제시하고, 유연성 및 확장성과 함께 작은 조각을 붙일 수 있기 때문에  중요하다. 예를들어, 위에서 언급한 map의 표현 시그니처를 살펴보자.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/mapsig.png)

두번째 인수가 “Number -> Boolean’유형의 함수를 나타내는 것을 알수 있다. 사실  ‘a -> b’ 유형이라면 어떤 함수든 다 가능하다. 이것은 아마도 자바스크립트 세계에서는 특이한 일이 아닐 것이다(일상 업무에서 콜백을 유행처럼 사용한다). 그러나 중요한 것은 고차 함수 역시 함수라는 점이다. 

그들은 커다란 하나로 결합할 수 있다. 우리가 완성된 프로그램을 만들기 까지 일급 함수와 몇몇 파워풀한 고차 함수
오직 일급 객체 함수와 id, reduce, curry, uncurry, arrow, bind와 같은 몇몇 파워풀한 고차함수로 완성된 프로그램을 생성 할 때 까지 그들은 더 큰 것들로  구성될 수 있다.

### Map / Reduce 연습
언어의 한계가 발생할 수 있기에, 자바스크립트 코드를 완전한 함수형 스타일로 작성할 수는 없다. 그러나 유형 아이디어와 더 많은 것을 하기 위한 구성은 차용할 수 있다. 예를 들면, 유형에 대해 생각할때, map은 단지 데이터 처리를 위해서만 사용되는게 아니라는 것을 발견할 것이다.

![](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2015/01/realmapfold.png)

이 ```map```과 ```reduce``` 타입 시그니쳐는 하스켈과 같다. 어떤 것이든 ```a```와 ```b```를 대신할 수 있다. 그래서 ```a```가 ```SQL```이 되고 ```b```가 ```IO x```가 된다면? 형태로 생각하고 있으면 ```IO x```는 숫자형이나 ```URL```과 같은 일반 적인 형식에 불과하다는 것을 기억해야한다.

```haskell
-- Let's construct queries from SQL statements.
makeQueries strs = map str  prepare conn str
doQuery qrys = foldl (results query  results >> query) (return ()) qrys 
-- Do query and get results.
let stmts = [ "INSERT INTO Articles ('Functional JavaScript')"
            , "INSERT INTO Gecko VALUES ('30.a1')"
            , "DELETE FROM Articles WHERE version='deprecated'"
            ]
main = execute (doQuery (makeQuery stmts))`
```
