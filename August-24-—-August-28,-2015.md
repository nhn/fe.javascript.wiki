# Weekly Magazine
* [Javascript Weekly] [Issue 247 — August 28, 2015](http://javascriptweekly.com/issues/247)
* [HTML5 Weekly] [Issue 203 — August 26, 2015](http://html5weekly.com/issues/203)
* [Node Weekly] [Issue 101 - August 27, 2015](http://nodeweekly.com/issues/101)

<br>
# Weekly Pick!
### Javascript 디버깅 팁과 기법들

> 원문<br>
http://www.zsoltnagy.eu/javascript-debugging-tips-and-tricks/

<br>
## 브라우저 개발자 도구

내가 개인적으로 가장 좋아하는 툴은 **Chrome 개발자 도구**다. Safari나 Firefox는 Chrome이 만든 높은 기준에 부합하지 못하지만, 점점 나아지고는 있다. Firefox는 Firebug와 개선된 Firefox 개발자 도구의 조합을 갖고 있다. 만약 Firefox 팀이 내장된 개발자 도구를 개선시키는 데에 계속해서 훌륭한 작업을 해준다면, Firebug는 언젠가 쓸모 없어질지도 모른다.

당신의 개인적인 선호와 관계없이, 당신은 어떤 코드이든, 목표로 하는 어떤 브라우저에서든 테스트하고 디버깅할 수 있어야 한다. 이는 그 유명한(?) Internet Explorer 8을 포함할 수도 있고 아닐 수도 있다.

당신이 선택한 개발자 도구에 익숙해져라. 당신은 IDE(통합 개발자 도구)나 써드파티 소프트웨어에서 추가적인 도움을 받을수도 있다.

디버깅의 기초에 대한 지식은 하나의 툴에서 다른 툴로 이전될 수 있다. 사실 나는 디버깅의 기초를 90년대에 Borland의 C개발 환경에서 배웠다. 중단점, 조건부 중단점 그리고 Watches 는 정확히 당신의 최신 Chrome 개발자 도구에 있는 것과 동일하다. 나는 2000년 즈음해서 Java에서 처음으로 예외(exception)를 잡았다. 스택 추적(trace)의 개념은 여전히 적용되며, Javascript의 용어로는 이 객체들을 Error라고 부르기는 하지만, 스택 추적을 확인하는 것은 예전과 마찬가지로 유용하다.

몇가지 지식들은 프론트-엔드 개발에 한정된다. 예를 들면.

* DOM 탐색
* DOM 중단점
* 이벤트 디버깅
* 메모리 누수 프로파일링

## 중단점

`debugger` 선언문을 사용해서 소스코드에 중단점을 추가하는 것이 가능하다. `debugger` 선언문에 도달하면 실행이 멈춘다. 현재 scope의 context가 모든 로컬, 전역 변수들과 함께 콘솔에 노출된다. 마우스 커서를 변수들 위에 올리면 값을 검사할 수 있다.

조건부 중단점도 코드안에서 생성될 수 있다.

```javascript
if ( condition ) {
    debugger;
}

```

중단점과 조건부 중단점은 개발자 도구에서도 추가될 수 있다. Chrome 개발자 도구에서는, **Sources** 뷰에 있는 행번호를 클릭하면 중단점을 추가할 수 있다. 중단점에서 우클릭을 한 후에 **"Edit Breakpoint"**를 선택하면, 조건을 추가할 수도 있다.

## 노드가 변경될때 중단하기

당신이 아주 형편없는 코드를 디버깅한다면, 실행중에 대체 왜 DOM 노드가 변경되는지 알 수 없을 수도 있다. Chrome 개발자 도구는 요소(Element) 트리에서 노드가 변경될 때를 감지할 수 있는 편리한 중단점을 제공한다.

**Elements** 탭에서 해당 요소에 우클릭을 하고, 메뉴에서 **"Break on..."** 항목을 선택한다.

![Break on Node Change](http://www.zsoltnagy.eu/wp-content/uploads/2015/08/debug_break_on.png)

사용가능한 DOM 중단점 타입 :

* 선택된 노드의 하위 트리에 속한 노드가 변경되었을 때
* 선택된 노드의 속성이 변경되었을 때
* 노드가 삭제되었을 때

## 참조 타입에 대한 로깅을 피하라

객체나 배열을 로깅할 때, 로깅된 참조 내부의 원시 값들이 변경될 수도 있다. 참조 타입을 살펴볼 때, 로깅되는 시점과 값을 관찰하는 시점 사이에 실행된 코드들은 관찰되는 값들에 영향을 미칠 수 있다는 것을 염두에 두도록 하라.
예를 들어, 다음의 코드를 Chrome 개발자 도구에서 실행해 보라.

```javascript
var wallets = [{ amount: 0 }];

setInterval( function() { 
    console.log( wallets, wallets[0], wallets[0].amount ); 
    wallets[0].amount += 100; 
}, 1000 );

```

로그의 두번째와 세번째 속성들은 올바른 값을 반영하는 반면, 첫번째 속성인 객체 참조*(역: 배열 참조 변수 wallets)*는 신뢰할 수 없는 값을 보여준다. `amount` 필드의 값은 개발자 도구에서 속성값을 가져오는 시점에 할당된다. 이 값은 당신이 동일한 참조를 얼마나 많이 닫고, 여는지에 관계없이 똑같이 유지된다.

![Logging Reference Types](http://www.zsoltnagy.eu/wp-content/uploads/2015/08/loggingreftypes.png)

*(역: 위의 그림에서 열려있는 객체의 amount 값이 800이라 표시되고 있는 것을 볼 수 있다. 실제 로그되는 시점의 amount 값은 100 이지만, 해당 참조 타입의 로그를 열어보는 시점의 값이 800이었기 때문에 800으로 표시된다. 실제로는 타이머를 통해 amount의 값은 계속 증가하고 있지만, 해당 로그 항목은 이후로도 계속 800으로 표시되게 된다.)

항상 당신이 무엇을 로깅하고 있는지에 대해 알고있어야 한다. 원시 타입이라면 Watch 표현식과 중단점을 사용하라. 비동기 코드의 경우, 참조 타입에 대한 로깅을 피하라.

## 테이블 형식의 로그

몇몇 개발자 도구에서는, 객체의 배열에 대한 로그를 남길 때 `console.table`을 사용할 수 있다. 

```javascript
console.table(
    [
        { 
            id: 1, 
            name: 'John', 
            address: 'Bay street 1'
        }, 
        {
            id: 2, 
            name: 'Jack', 
            address: 'Valley road 2.'
        }, 
        {
            id: 3, 
            name: 'Jim', 
            address: 'Hill street 3.' 
        }
    ] );
 
```
멋진 테이블 형태의 결과를 볼 수 있다. 모든 원시 타입은 그대로 표시되며, 로깅되는 시점의 상태를 그대로 반영한다. 복잡한 타입의 경우 값이 아닌 타입이 표시되며, 이들의 내용은 확인할 수 없다. 그러므로 `console.table`은 원시값을 갖는 객체의 배열로 이루어진 2차원 데이터 구조만 표시해야 한다. 

## XHR 중단점

가끔 당신은 잘못된 AJAX 요청을 다루게 될 지도 모른다. 만약 당신이 요청을 직접 보내는 코드가 어디인지 알아낼 수 없다면, XHR 중단점이 시간을 절약해 줄 것이다. XHR 중단점은 특정한 형식의 AJAX 요청이 발송되면 코드의 실행을 멈추고, 해당 코드블럭으로 유저를 안내해 준다.

Chrome 개발자 도구의 **Sources** 탭 내부에 정의되어 있는 여러 중단점 중의 하나가 XHR 중단점이다. `+` 아이콘을 클릭하면, URL Fragment를 입력할 수 있다. 해당 URL Fragment가 AJAX 요청의 URL에 나타날 때마다 Javascript 코드가 중단된다.

## 이벤트 리스너 중단점

Chrome 개발자 도구는 모든 타입의 이벤트를 잡을 수 있어서, 유저가 키를 누르거나 마우스 버튼을 클릭하는 등의 경우, 발생하는 현상에 대해 디버깅을 할 수 있게 해준다.

## 예외(exception) 멈추기
Chrome 개발자 도구는 Javascript 코드가 예외(exception)를 던질 때에도 실행을 멈출수 있게 해준다. 이는 Error 객체가 생성되는 시점의 어플리케이션 상태를 확인할 수 있게 해 준다.

![Pause on Exceptions](http://www.zsoltnagy.eu/wp-content/uploads/2015/08/pauseonexceptions.png)


## 스니펫
**Sources** 탭의 왼쪽에는 **Snippets**라는 서브탭이 있어서 디버깅을 도와주는 코드 스니펫들을 저장할 수 있다.
만약 당신이 계속해서 콘솔을 사용해서 디버깅을 하면서 같은 코드를 반복해서 다시 작성하고 있다면, 코드를 디버거 스니펫으로 추상화 하는 것이 좋다. 이를 통해, 당신의 디버깅 비법을 동료들에게 전달할 수도 있다.
Paul Irish는 함수가 실행되기 전에 중단점을 삽입하는 등의 몇가지 기본적인 [디버깅 스니펫](https://github.com/paulirish/devtools-addons/wiki/Snippets)을 공개했다. 이 스니펫들을 검토해보고 다른 것들을 웹에서 찾아보는 것은 가치가 있을 것이다.

## 함수 앞에 중단점 삽입하기
만약 어떤 함수의 참조에 대해 접근이 가능하다면, 당신은 그 함수가 실행되기 직전에 실행을 중단하는 중단점을 추가할 수도 있다. 만약 `f`라는 함수에 대해 디버깅하길 원한다면 `debug(f)` 선언문이 중단점을 추가해줄 것이다.

## Minified된 코드를 되돌리기
가능하다면 항상 소스맵을 사용하라. 경우에 따라 소스맵이 제품에 포함될 수 없을수도 있지만, 어쨌든 [실제 제품에서는 테스트를 하면 안된다](http://www.zsoltnagy.eu/principles-of-debugging-web-applications/).
소스맵을 사용할 수 없는 상황에서 당신이 의존할 수 있는 마지막 방법은  Chrome 개발자 툴의 **Sources** 탭에 있는 Pretty Print 버튼이다. `{}` Pretty Print 버튼은 소스코드를 보여주는 텍스트 영역의 아래에 있다. Pretty Print는 소스코드를 보기좋게 만들어주고 행번호를 변경해 주어, 디버깅을 쉽게 해 주고 스택 추적을 더 유용하게 만들어준다.
Pretty Print는 마지막 수단이 되어야만 한다. 난독화된 코드는 여전히 의미없는 네이밍으로 되어 있기 때문에 여전히 읽기 어려울 것이다.

## DOM 요소를 위한 콘솔 북마크
Chrome 개발자 툴과 Firebug에서는 **Elements**(Chrome)나 **HTML**(Firebug) 탭에서 당신이 마지막으로 클릭한 Dom 요소를 위한 북마크를 제공한다. 만약 당신이 요소 `A`, `B` 와 `C`를 순서대로 선택했다면 

- `$0` 는 `C`
- `$1` 는 `B`
- `$2` 는 `A`

가 된다. 만약 당신이 또다른 요소인 `D`를 선택한다면, `$0`, `$1`, `$2`, `$3`은 각각 `D`, `C`, `B`, `A`가 될 것이다. 

## 호출 스택에 접근하기
`console.trace` 명령으로 행번호를 포함한 스택 추적 로그를 남길 수 있다.

```javascript
var f = function() { g(); } 
var g = function() { h(); }
var h = function() { console.trace('trace in h'); }
 
f();
```

Chrome 개발자 도구의 **Sources** 탭 또한 Watch 표현식 아래에 호출 스택을 표시해준다

## Audits
성능 분석 도구들은 종종 유용하다. 이 도구들은 광범위한 누수를 제거하는 데에 사용된다. 이 도구들은 당신의 웹사이트의 어디가 최적화되어야 하는지를 찾아낸다. 이 도구들은 당신의 제품에 대해 잘 모르기 때문에, 몇가지 조언들은 무시해야 할 지도 모른다. 하지만 당신의 웹사이트를 최적화 하기 위한 중요한 포인트가 어디인지에 대해서 주로 유효한 지적을 해 준다.

분석 도구들의 예
- Chrome 개발자 도구의 Audit 탭
- [YSlow](http://yslow.org/)

## 연습이 완벽을 만든다
몇가지 디버깅 기법들은 당신에게 이미 친숙할지도 모르지만, 다른 것들은 당신의 시간을 절약해 줄 지도 모른다. 만약 당신이 이 기법들 중 몇가지를 실제로 적용하기 시작한다면, 몇주 후에 이 글을 다시 읽어보길 권한다. 당신의 관점이 몇주만에 얼마나 변했는지에 대해 놀라게 될 것이다. 


