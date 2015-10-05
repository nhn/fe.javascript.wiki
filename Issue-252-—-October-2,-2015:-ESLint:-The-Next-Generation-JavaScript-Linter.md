# Weekly Magazine
* [Javascript Weekly] [Issue 252 — September 25, 2015](http://javascriptweekly.com/issues/252)
* [HTML5 Weekly] [Issue 208 — September 30, 2015](http://html5weekly.com/issues/208)
* [Node Weekly] [Issue 106 — October 1, 2015](http://nodeweekly.com/issues/106)

<br>
# Weekly Pick!
### ESLint: The Next-Generation JavaScript Linter

> 원문<br>
http://www.smashingmagazine.com/2015/09/eslint-the-next-generation-javascript-linter/?utm_source=javascriptweekly&utm_medium=email

<br><br>

2013년 여름에 진행했던 프로젝트에서, JSDoc의 nightly build 버전에 T3 패턴을 인식하고 문서를 자동으로 생성할 수 있도록 플러그인을 만들었다. (역자 주: JSLint를 썼다는 이야가 같다) 하지만 원하는 결과가 나오지 않아 이리저리 방법을 찾아 보다가 결국 JSHint 로 바꿨다. 하지만 JSHint는 플러그인을 지원하지 않았다.

그때까지 나는 linter에 플러그인 형태로 런타임 규칙을 추가한다는 생각을 하지 못했다. Esprima 추상 구문 트리를 익히는데 많은 시간을 할애하면서 생각했다. "AST를 사용해서 런타임을 쉽게 설정할 수 있는 정적 코드 분석기를 만드는 게 어려울까?" 이 생각이 ESLint를 만들게 된 계기가 되었다.

Note: ESlint의 ES는 "ECMAScript"의 머릿글자를 땄다. "ECMAScript"는 자바스크립트 코어 기능의 이름이다.

![eslint-opt1](https://cloud.githubusercontent.com/assets/12269564/10271691/b4ce702e-6b4f-11e5-806c-b05fa19753c2.png)

## 기존 방법의 문제

나는 몇년간에 걸쳐 JSHint 리포지토리에 컨트리뷰팅도 하고 개인적으로도 CSSLint를 만들고 있었다. 양쪽을 오가며 작업을 하는 것은 매우 짜증나는 일이었다. 문제는 CSSLint를 만들면서 이 기능으로는 내가 생각했던 linter의 모습이 아니라는 것을 느꼈다는 점이다. 어쨌든 JSHint와 CSSLint를 통해 나는 기존 방법에 문제점들을 볼 수 있었고 새 linter를 만든다면 반드시 해결해야겠다고 생각했다.

기존의 방법에는 많은 문제점이 있다. JSHint는 JSLint의 방법을 따르면서 기능을 추가했기 때문에 그 문제점들을 그대로 가져오게 되었다고 생각한다. 새 linter를 위한 첫 번째 빈 소스 코드 파일을 작성하면서 이런 문제를 해결하는 방법에 대해 생각해볼 수 있었다. 아래는 내가 생각한 해결 방법들이다.