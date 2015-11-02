# Weekly Magazine
* [Javascript Weekly] [Issue 256 — October 30, 2015](http://javascriptweekly.com/issues/256)
* [HTML5 Weekly] [Issue 212 — October 28, 2015](http://html5weekly.com/issues/212)
* [Node Weekly] [Issue 110 — October 29, 2015](http://nodeweekly.com/issues/110)

<br>

# Weekly Pick!
### CSS에서의 유사 주석 (브라우저가 스타일을 해석하는 방법)

> 원문<br>
http://www.sitepoint.com/pseudo-comments-in-css-or-how-browsers-parse-styles/?utm_source=html5weekly&utm_medium=email

<br>
CSS 스펙에 언급되지는 않았지만, CSS 파일에서는 C나 유닉스 스타일 라인 주석을 흉내낼 수 있다 (일부 사항에 유의). 다른 사람들은 전부터 그것들에 대한 글을 작성했었다 (특히 SitePoint사 Web Foundations섹션의 [CSS 주석](http://www.sitepoint.com/web-foundations/css-comments/)을 다루는 포스트를 참조하기 바란다). 현재 포스트에서는 더 상세하게 조사 해보려 한다.

#### CSS 주석

CSS파서는 각 스펙에 대해 공식적으로 다음 예제와 같이 ```/*```로 시작하고 ```*/```로 끝나는 C스타일 언어로 부터 온 여러줄 주석 스타일을 제공하고 있다.

```css
/*
  characters between, and including, the start and
  end tokens are ignored by the parser,
*/
```

그리고 주석 내부에 선언된 규칙은 무시된다.

```css
body {
  background: red;
  /*
  background: white;
  */
}
```

마찬가지로 주석 내부에 선언된 블럭도 무시된다.

```css
/*
body {
  background: red;
}
*/
```

각각의 예제에서는 해석기가 컨텐츠를 무시하도록 지시하기 위해 의도적으로 주석 문법을 사용했다.

그러나 우리는 다음 예제와 같이 의도치 않게 잘못된 유형의 선언을 할 수 있다.

```css
body {
  background: red    /* missing semi-colon */
  background: blue;      
}
```

이 예제에서는 누락된 세미콜론으로 인해, 선언된 어느 background도 적용되지 않는다. 해석기는 다음 세미콜론까지 훑어본 후 두 라인 문장 모두가 잘못 유형임을 밝혀내고 해당 내용을 무시한다. 다음과 같이 속성 값을 생략하는 경우에도 같은 현상이 발생하게된다.

```css
body {
  background:
  background: blue; /* this declaration is not applied */
}
```

그리고 그것은 우리가 잘못된 유형 선언을 이용할 수 있음을 보여준다.

#### 유사 주석(Pseduo-comments)

우리는 “유사 주석"에 대해 알아볼 것이다. 엄밀히 말하면 이들은 라인 끝 문자에 의해 종료되기 때문에 주석은 아니다.

대신 그들은 따라오는 입력 심지어 후속 행에 까지도 잘못된 동작을 하게 한다. 그리고 이는 [룰셋(Rule sets), 선언 블록, 선택자(selector)](http://www.w3.org/TR/CSS2/syndata.html#rule-sets)에 대한 에러 처리 프로세스에 영향을 미친다.

> CSS 2.1에 합리적으로 보일 수 있음에도 불구하고 어느곳이든 선택자에서 에러가 발생하면 전체 문장은 무시되어야 한다.

스펙에서 가져온 다음 예제에서 두번째 룰셋은 선택자안의 유효하지 않은 존재인 ```&``` 문자로 인해 무시된다.
```css
h1, h2 {color: green }
h3, h4 & h5 {color: red } /* <= ignored */
h6 {color: black }
```

또한 다음 예제에서는 ```background``` 속성 이름 안에 있는 외부 문자의 존재로 인해 두번째와 세번째에 선언된 ```background```는 무시된다.

```css
body {
  background: red;
  xbackground: white;    /* property name is not recognized */
  y background: blue;    /* property name is not well-formed */
}
```

영문 키보드에서 입력 가능한 특수 문자는 한줄 선언 주석 역할을 한다. 

```css
selector {
  ~ property-name: ignored;
  ` property-name: ignored;
  ! property-name: ignored;
  @ property-name: ignored;
  # property-name: ignored;
  $ property-name: ignored;
  % property-name: ignored;
  ^ property-name: ignored;
  & property-name: ignored;
  * property-name: ignored;
  _ property-name: ignored;
  - property-name: ignored;
  + property-name: ignored;
  = property-name: ignored;
  | property-name: ignored;
  \ property-name: ignored;
  : property-name: ignored;
  < property-name: ignored;
  . property-name: ignored;
  > property-name: ignored;
  , property-name: ignored;
  ? property-name: ignored;
  / property-name: ignored;
}
```

아무 문자나 사용하기 보다는 C나 유닉스 규칙을 고수하는 ```#```이나 ```//```를 사용하자.

```css
// background: ignored;
  # background: ignored;
```

#### 세미콜론

세미콜론은 룰 선언의 마지막 토큰이기 때문에 다음에 오는 텍스트를 주석 처리 할 수 없다. 스펙에서 말하는 해석기는 세미콜론을 이름, 콜론, 값을 누락 시키는 잘못된 유형 선언과 같은 골칫거리로 여기고 있다.

앞서서 본 바과 같이 정석적인 여러줄 주석에서 시작과 끝 토큰이 룰셋이나 선언을 균형이 맞지 않게 감싸는 경우는 잘못된 유형이기에 다음의 선언이나 룰셋은 해석기에 의해 무시된다. 

다음 예제에서, 해석기는 영향 받은 선언의 다음 선언 마지막 토큰(세미콜론)을 찾기 때문에 배경과값과 선언 밖의 “주석"에 영향을 받을 것이다.

```css
body {
  background:
  background: blue;      /* both lines ignored */
}
```

다음은 선택자(selector) 와 다음 선언 사이에 세미콜론을 추가하여 수정한 내용이다. (파란색 배경 선언이 적용될 것이다.)

```css
body {
  background: ;          /* ignored */
  background: blue;      /* processed */
}
```

세미콜론이 누락된 라인의 유사 주석도 마찬가지로 영향을 받는다.

```css
body {
  background: # red   /* ignored */
  background: blue;   /* also ignored */
}
```

이것 역시 세미콜론을 추가하면 제대로 동작한다.

```css
body {
  background: # red;  /* ignored */
  background: blue;   /* processed */
}
```

#### 동일 라인에 위치할 경우와 다음 라인에 위치할 경우

> 유사 주석"이라는 용어에 “유사"가 포함되는 것은 C나 유닉스 스타일 라인 주석의 라인 끝 규칙을 지키지 못하기 때문이다

유사 주석은 다음 라인의 선언을 제한할 것이다. 다음 예제에서 배경은 파란색이 된다.

```css
body { 
  //
  background: white !important;  /* ignored */
  background: blue;
}
```

유사 주석이 동일라인의 유효한 선언 후에 위치해도 다음 라인의 선언을 제한할 것이다.
다음의 예제의 배경은 파란색이 아닌 흰색일 것이다.

```css
body {
  background: white; // next line is ignored... 
  background: blue !important;
}
```

심지어 동일 라인의 유사 주석과 CSS 선택자의 “압축(minified)” 버전도 단일 주석처럼 동작할 것이다. 다음 예제에서 첫번째 배경 선언은 주석 토큰 다음 세미콜론에서의 종료로 해석기에 의해 알려진 #의 존재 때문에 무시되고, 두번째 배경 선언은 올바른 형식으로 인식되어 적용될 것이다(이 경우에는 파란색이 ```body```의 배경색으로 적용된다).

```css
body { # background: red !important; background: blue; }
```

#### 선택자 (Selector)

동일 규칙 기반의 동작은 선택자에 적용된다.

선택자 룰셋은 선택자 앞에있는 유사 주석에 의해 무시된다

```css
// body {
  background: white !important;
}
```

유사 주석 다음라인에서도 마찬가지다.

```css
//
body {
  background: white !important;
}
```

#### 잘못됨의 대상이되는 유사 주석

유사 주석은 스팩의 [해석 오류를 다루기 위한 규칙](http://www.w3.org/TR/CSS2/syndata.html#parsing-errors)의 이점을 이용하여 동작한다.
사실상 그들은 그들의 잘못됨을 이용하여 동작한다.


##### 알수없는 값(Unknown values)

> 사용자 에이전트(user agents)는 알 수 없는 속성 선언을 무시해야 한다.

다음 예제의 body 룰셋 안에있는 comment 속성 처럼 인식할 수 없는 속성명을 포함하는 선언은 평가되지 않는다.

```css
body {
  comment: 'could be text or a value';
}
```

##### 부정된 값

> 사용자 에이전트는 부정된 값 선언을 무시해야 한다.

값은 문자열이 아닌 값이나 색상 키워드여야 하기 때문에 아래에 정의된 color속성은 무시된다.

```css
body {
  color: "red";
}
```

##### 잘못된 선언과 문장

> 사용자 에이전트는 ```()```, ```[]```, ```{}```, ```“”```, ```‘’```의 쌍 매칭을 위한 규칙을 관찰하고 올바른 이스케이프(escape)처리를 하면서 선언이나 문장의 마지막 까지 읽어들여 선언이나 문장을 해석하는 동안 발생하는 예기치 못한 토큰을 처리해야한다.

```css
body {
  -color: red;
}
```

```()```, ```[]```, ```{}```, ```“”```, ```‘’```들의 매치되지 않은 쌍의 잘못된 선언은 다른것들 보다 더 완전히 무시(따라서 더 위험함)된다.
그리고 따옴표 문자 ```“”```와 ```‘’```는 다른 그룹핑 문자 ```()```, ```[]```, ```{}`` 와는 또 다르게 처리된다.

##### 따옴표 문자
아래 예제에서 두번째 선언된 짝없는 어퍼스트로피(apostrophe)는 처리중인 룰셋안의 다음의 선언을 막을 것이다(따라서 배경색은 빨간색이 된다).

```css
body {
  background: red;
  'background: white;  /* ignored */
  background: blue;    /* also ignored */
}
```

그러나 어퍼스트로피 이후에 있는 세번째 선언은 처리될 것이다(따라서 배경색은 금색이 된다).

```css
body {
  background: red;
  'background: white;  /* ignored */
  background: blue;    /* also ignored */
  background: gold;    /* processed */
}
```

요약하면, 해당 라인에서 작은 따옴표 문자를 종료 할 수 없다.

##### 그룹핑 문자

일반적으로 그룹핑 문자 ```()```, ```[]```, ```{}```는 유사 주석으로의 사용을 피해야한다. 이유는 그것들이 파서의 블록 인식 규칙을 더 광범위하게 방해한다는 점에서 더 극단적인 효과를 가지 있고 그로인해 한줄 선언보다 더 많이 주석 처리하기 때문이다. 완전성을 위해서 우리는 이들 중 몇가지를 검토해야 할 것이다.

다음 예제에서는 background: red; 선언만 처리된다. 전체 스타일시트에서 그 이후 포함된 모든 선언과 선택자는 무시된다.

```css
body {
  background: red;

  {  /* *every* declaration that follows will be ignored, 
        including all subsequent selectors, to the 
        end of the stylesheet. */

  background: white;
  color: aqua;
  margin: 5px;

  ...
}
```

그룹핑 문자가 일치하는 경우, 룰셋에서 그룹과 다음의 그룹이아닌 선언은 제한될 것이다. 다음 예제에서 배경색은 금색이 아닌 빨간색이 된다.

```css
body {
  background: red;

  (
  background: white;
  background: blue;
  background: fuchsia;
  )

  background: gold;
}
```

닫힘 대괄호(bracket)는 보여지는 다음 선언만 제한할 것이다. 다음 예제에서 배경색은 파란색이 된다.

```css
body {
  background: red;

  ]
  background: white;  
  background: blue;
}
```

닫힘 중괄호(brace) ```}```는 룰셋의 끝으로 모든 선언을 제한할 것이다.  다음 예제에서 배경색은 빨간색이 된다.

```css
body {
  background: red;

  }
  background: white;
  background: blue;
}
```

#### @(At) 규칙

@규칙은 두가지 형태를 가지고 있다.

* 중괄호로 표시된( ```{ … }```) 바디 선언 (ex: ```@media```)
* 세미콜론(```;```)으로 닫혀진 규칙 선언 (ex: ```@charset```)

body 블럭에서의 유사 주석은 선택자의 처리와 동일하다(즉, @규칙은 무시됨).


#### body 블럭과 @규칙에 적용되는 유사 주석

```@keyframes```, ```@media```, ```@page```, ```@font-face```등과 같은 body블럭을 포함하는 룰셋 안쪽의 @규칙은 동일라인 여부와 관계없이 유사 주석을 앞세울 때 무시된다.

```css
// @media (min-width: 0) {
  body {
    background: white !important;
  }
}
```

```css
//
@media (min-width: 0) {
  body {
    background: white !important;
  }
}
```

#### body블럭이 없는 @규칙에 적용되는 유사 주석

```@charset```, ```@import```와 같이 블럭이 없는 @규칙은 동일행의 유사 주석 동작으로 부터 매력적인 예외를 제공받는다.

@규칙은 키워드 뒤에 있는 유사 주석으로 인해  인해 무시된다.

```css
/* the pseudo-comment before url()
   suppresses the entire @import */
@import // url('libs/normalize.css');
```

그러나 유사 주석은 앞선 @규칙 import와 import 뒤에오는 첫번째 룰 이나 선택자 모두를 제한한다.
이것은 파서가 잘못된 형태의 문장의 ```@import```를 유사 주석으로 치부하고 다음 룰을 완료하기 위해 다음의 일치하는 괄호를 찾기 때문이다.

따라서, 여러 ```@import``` 규칙들 중에서 하나의 ```@import``` 전에 있는 유사 주석은 다음에 오는 모든 @import 규칙들과 마지막 import 뒤의 첫 선언이나 선택자를 제한한다.

```css
// @import url('libs/normalize.css');

/* NONE of these loads because previous statement is
   processed as a malformed statement, and the parser
  looks for the next matching braces. */
@import url('libs/normalize.css');
@import url('libs/example.css');
@import url('libs/other.css');
@import url('libs/more.css');
@import url('libs/another.css');
@import url('libs/yetmore.css');
```

이제 대한 수정은 의외로 간단하다. 단지 주석 ```@import``` 뒤에 빈 body블럭을 추가하면 된다.

```css
// @import url('libs/normalize.css');

{}  /* now, the next import will load */

@import url('libs/normalize.css');
```

이는 디버깅을 위한 재미요소일 뿐이며 이상한 방식이기 때문에 body블럭이 없는 @규칙에 유사 주석을 사용하는 것은 피해야 하고 대신에 여러줄 구문을 사용해야 한다.

##### @규칙과 알수없는 @키워드
“사용자 에이전트는 유효하지 않은 @키워드 와 함께 유효하지 않은 @키워드를 포함하고 있는 블럭의 끝 부분이거나 다음 세미콜론을 포함하고 있거나 다음 블럭(```{...}```) 들 중 먼저 발견되는 부분까지를 무시해야 한다.”

우리는 여러 줄 주석 구문에 대한 대안으로, 알수없는 @키워드인 @comment라는 사용자 정의 @규칙을 사용하여 모든 것을 설명할 수 있다. 예를 들어, 다음의 @규칙은 닫힘 중괄호 ```}```로 해석되고 잘못된 유형으로 판단되어 무시된다.

```css
@comment { 
  I'm not processed in any way.
}
```

처음에는 악의가 없고 읽기 쉬워 보이지만 ```I’m```에 있는 어퍼스트로피의 존재에 영향받아 따옴표 문자 문제를 다시 살펴봐야했다(즉, 동일 라인에서 작은 따옴표 문자를 종료 할 수 없다). 그 의미는, 다음의 @규칙이나 선택자가 우리의 사용자 정의 ```@commet```의 body블럭이 해당 라인에서 닫히며 또 무시된다는 뜻인데, 이는 규칙의 선언이 ```I’m```의 어퍼스트로피의 존재에 의해 잘못된 형태가 되었기 때문이다.

```css
@comment { 
  I'm not processed in any way. }

body { background: blue; }   /* this whole block will not be processed either! */
```

해당 문제는 중괄호 안에서 외부 따옴표와 함께 사용한다면 해결 가능하다.

```css
@comment { 
  "I'm not processed in any way."  }  /* fixed */

body { background: blue; }   /* this block will work */
```

또는 중괄호를 없애는 대신 세미콜론과 유사 주석으로 종료시키는 방법도 있다.

```css
@comment "I'm not processed in any way.";

body { background: blue; }   /* this works */
```
```css
@comment 
"I'm not processed in any way.";

body { background: blue; }   /* this works */
```

#### 전 처리기

다양한 CSS 전처리기는 유사한 여러줄과 한 줄 주석을 지원한다.


##### Sass
“Sass는 표준 여러 줄 CSS 주석인 ```/* */```에 더하여 한 줄 주석 ```//```을 지원한다. 한 줄 주석을 제거하는 동안 여러줄 주석은 가능하면 CSS 출력에 보존된다.”

[Sass 소스](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#comments)

압축모드는 일반적으로 주석 앞에 ```/*!```이 앞에 있지 않는 한 모든 주석을 제거한다.

그러나 ```#```과 같은 단일 문자 유사 주석을 사용할 수 있고 출력물은 주석된 라인을 포함할 것이다.

```css
body {
   # background: red; 
}
```

##### Less

> 블럭 스타일과 인라인 주석 둘다 사용가능하다.

[Less 소스](http://lesscss.org/features/#features-overview-feature-comments)

Less가 주석을 제한하거나 결과물에 포함시키는지 여부에 대해서는 (적어도 나에게는) 명확하지 않다.

스택오버플로(StackOverflow) 게시물에서, Less는 블럭 레벨에서의 한줄 주석을 종합하여 표현하는 것으로 나타난다. 

##### Stylus
Stylus 또한 여러줄 주석 ```/* */```과 한줄 주석 ```//```을 지원하지만 compress 지시가 허용된다면 결과물에는 제한된다. 여러줄 주석을 항상 사용하기 원한다면  Multi-line buffered를 사용하여 결과물에 작성해야 한다.

> 시작을 제한하지 않는 여러줄 주석.  이것은 압축에 관계없이 주석을 출력하는 Stylus에 대해 말해준다.

```css
/*!
 * This will appear in the output.
 */
```
[Stylus 소스](https://learnboost.github.io/stylus/docs/comments.html)

#### 모범 사례

> 가독성 숫자세기 - [Zen of Python](https://www.python.org/dev/peps/pep-0020/)

주석은 잘 알려지지 않은 코드를 더 읽기 좋게 만들지만 가독성은 하나 이상의 규칙에 영향을 받는다. CSS에서의 유사 주석은 규칙에 대한 실행이기보다는 가독성에 대한 것이다.

##### 만약 유사 주석 사용을 필요로 하는 부분을 찾는다면
* C와 유닉스 문법을 고수하는 유사 주석 기호인 ```//```나 ```#```을 사용
* 무시해야 하는 아이템의 동일라인 앞부분에 유사 주석 위치
* 의도된 규칙에서 유사 주석 구분 기호를 구분하기 위해 공백을 사용. ex)  ```# background: ignored```;

##### 유사 주석 사용
* 상호작용하는 CSS 편집 패널을 사용할 때(특히, 크리스 페더릭(Chris Pederick)의 [웹 개발 확장 플러그인](http://chrispederick.com/work/web-developer/) (크롬, 파이어폭스, 오페라)), 디버깅* 을 위해 유사 주석을 사용한다.
* 처리중인 프로세스에서 **개인적인** 선언, 선택자, body블럭 @규칙 등을 방지하기 위해 유사 주석을 사용한다.

##### 유사 주석을 피해야 하는 상황
* 텍스트 설명과 body가 없는 @규칙을 사용할 때 유사 주석을 피해야한다. - 대신 여러줄 주석 ```/* … */``` 을 사용하자.
* 따옴표 문자```‘’```, ```“”```는 피해야 한다.  - 그것들은 사람의 눈으로  훑어보기 어렵고 해당 라인에서 종료될 수 없다.
* 그룹핑 문자 ```()```, ```[]```, ```{}```는 피해야 한다. - 그것들은 더 복잡한 검사를 유발한다.(그리고 해당 라인에서 종료될 수 없다.)
* **제품** 코드에서 유사 주석은 피해야 한다. - 비록 손해는 끼치지 않아도, 그 시점에서는 단지 추가되는 바이트일 뿐이다.