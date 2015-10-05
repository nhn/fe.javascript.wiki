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

2013년 여름에 진행했던 프로젝트에서, [JSDoc](http://usejsdoc.org/)의 nightly build 버전에 [T3](http://t3js.org/) 패턴을 인식하고 문서를 자동으로 생성할 수 있도록 플러그인을 만들었다. (역자 주: JSLint를 썼다는 이야가 같다) 하지만 원하는 결과가 나오지 않아 이리저리 방법을 찾아 보다가 결국 [JSHint](http://jshint.com/) 로 바꿨다. 하지만 JSHint는 플러그인을 지원하지 않았다.

그때까지 나는 linter에 플러그인 형태로 런타임 규칙을 추가한다는 생각을 하지 못했다. [Esprima](http://esprima.org/) 추상 구문 트리를 익히는데 많은 시간을 할애하면서 생각했다. "AST를 사용해서 런타임을 쉽게 설정할 수 있는 정적 코드 분석기를 만드는 게 어려울까?" 이 생각이 [ESLint](http://eslint.org/)를 만들게 된 계기가 되었다.

Note: ESlint의 ES는 "ECMAScript"의 머릿글자를 땄다. "ECMAScript"는 자바스크립트 코어 기능의 이름이다.

![eslint-opt1](https://cloud.githubusercontent.com/assets/12269564/10271691/b4ce702e-6b4f-11e5-806c-b05fa19753c2.png)

## 기존 방법의 문제

나는 몇년간에 걸쳐 JSHint 리포지토리에 컨트리뷰팅도 하고 개인적으로도 [CSSLint](http://csslint.net/)를 만들고 있었다. 양쪽을 오가며 작업을 하는 것은 매우 짜증나는 일이었다. 문제는 CSSLint를 만들면서 이 기능으로는 내가 생각했던 linter의 모습이 아니라는 것을 느꼈다는 점이다. 어쨌든 JSHint와 CSSLint를 통해 나는 기존 방법에 문제점들을 볼 수 있었고 새 linter를 만든다면 반드시 해결해야겠다고 생각했다.

기존의 방법에는 많은 문제점이 있다. JSHint는 JSLint의 방법을 따르면서 기능을 추가했기 때문에 그 문제점들을 그대로 가져오게 되었다고 생각한다. 새 linter를 위한 첫 번째 빈 소스 코드 파일을 작성하면서 이런 문제를 해결하는 방법에 대해 생각해볼 수 있었다. 아래는 내가 생각한 해결 방법들이다.

### 1. 단일 런타임만 지원하자

JSHint, CSSLint는 Rhino, Node.js 런타임을 둘 다 지원한다. 기능을 양쪽에서 지원하기 위해 추상화해야 하는데 여기에 어마어마한 시간이 소요되었고 유지하는데에도 엄청 힘들었었다. 또 테스트하기도 매우 힘들었었다.

### 2. 규칙을 쉽게 비활성화할 수 있게 하자

JSHint를 썼을 때 규칙명이 코드로 되어있어 비활성화하기 어려웠다. (예를 들어 "++연산자 사용금지" 규칙에 대한 코드 W030를 누가 알 것인가?) 새로 만들 linter는 human-readable한 규칙명으로 비활성화 할 수 있어야 한다고 생각했다.

### 3. 괜찮은 문서를 제공하자

JSHint는 그나마 괜찮지만 JSLint는 거의 문서가 없다고 봐도 된다. 하지만 JSHint도 앞서 설명한 W030이 뭔지 알기 위해서는 문서를 한참 봐야 한다. [CSSLint 문서](https://github.com/CSSLint/csslint/wiki)는 괜찮은데 새 linter를 만들때 꼭 필요한 부분이라 생각했다.

### 4. 직관적인 규칙 설정파일

JSHint에서 각 규칙을 설정할 때 true, false를 사용한다. 하지만 어떤 규칙에서는 이 두 가지 플래그만 가지고 커버하기 어려운 부분이 있다. 그래서 좀 더 상세하게 설정할 수 있는 방법이 필요했다.

### 5. 오류 레벨 설정 기능

JSHint, JSLint는 규칙을 어겼을 때 바로 Error를 반환한다. 내 경험 상 특정 룰에 대해서는 빌드를 깨트리지 않고 경고 정도만 출력해주었으면 하는 경우가 있었다. CSSLint는 이런 기능이 있다. ESLint도 이를 지원하도록 개발했다.

### 6. 규칙 커스터마이징 기능 제공

나는 JSHint, CSSLint가 규칙의 수요를 따라잡지 못했던 점과 특정 규칙에 대해 커뮤니티에서 끊임없이 이슈되는 것을 봤다. 나는 ESLint가 단일 규칙을 가진 소스 파일이 되는 것을 원하지 않는다. 내가 이 규칙을 어떻게 가져가야 하는지 고민하지 않고 사용자가 직접 규칙을 쓸 수 있게 개발했다.


## ESLint 사용하기

새 linter를 적용하는데 제일 어려운 점은 바로 최초 적용 시점이 아닐까 싶다. 초기 설치와 구성에서 linting결과를 표시하고 결과를 얻기 위해 시간이 걸릴 수 있다. ESLint는 최대한 빨리 적용할 수 있도록 개발했다.

ESLint는 다음의 명령어로 설치할 수 있다.

`npm install -g eslint`

위처럼 하면 eslinter를 전역에 설치하는데 이는 시연하는 데 유용하다. 대부분의 프로젝트들은 빌드 프로세스와 연결하기 위해 ESLint를 로컬에 설치한다. (`-g` 옵션을 제거하면 된다)

일반적인 다른 linter들은 설정 파일을 초기에 수동으로 작성해야 한다. 이 점이 상당히 귀찮을 수 있다. ESLint는 기본적인 설정 파일을 인터렉티브하게 만들 수 있는 도구를 제공한다. 다음의 명령을 사용하면 된다.

`eslint --init`

설정과 관련된 프롬프트를 전부 작성하고 나면 기본적인 `.eslintrc` 파일을 만들어 준다.

```bash
$ eslint --init
? What style of indentation do you use? Tabs
? What quotes do you use for strings? Double
? What line endings do you use? Unix
? Do you require semicolons? Yes
? Are you using ECMAScript 6 features? No
? Where will your code run? Browser
? Do you use JSX? No
? What format do you want your config file to be in? css
Successfully created .eslintrc file in c:\Users\Nicholas\projects\personal\tmp
```

ESLint는 ECMAScript6와 JSX를 완벽하게 지원한다.

이렇게 `.eslintrc` 파일을 생성하고 나면 eslint 바이너리는 자동으로 이 설정 파일을 사용하게 된다. (하위 폴더에서 규칙을 덮어쓰게 만들수도 있다) 다음의 명령어로 사용하면 된다.

```bash
$ eslint test.js src/
```

## 설정 파일

[설정 파일](http://eslint.org/docs/user-guide/configuring)을 통해 ESLint의 규칙을 유연하게 바꿀 수 있다. `.eslintrc` 파일 안에 다음의 항목에 대한 설정을 기술할 수 있다.

- 소스 파일에 적용하고 싶은 규칙
- 소스 파일에서 사용하는 전역 변수에 대한 프리셋
- 소스 파일이 실행될 환경 (브라우저, Server, etc…)
- 상속에 대한 기본 규칙
- 로드할 플러그인
- 적용하고 싶은 다른 파서

이해를 돕기 위해 예제를 추가했다. eslint --init 을 하면 나오는 파일 내용이다.

```yaml
rules:
  indent:
    - 2
    - tab
  quotes:
    - 1
    - double
  linebreak-style:
    - 2
    - unix
  semi:
    - 2
    - always
env:
  browser: true
extends: 'eslint:recommended'
```

첫 섹션의 rules를 통해 기본적인 규칙을 정의할 수 있다. 각 indent, quotes, linebreak-style, semi 키워드는 ESLint를 통해 적용된다. 각 키워드 밑의 숫자로 룰의 적용 방법을 정할 수 있다. 다음의 값이 사용된다.

- 0: 규칙 비활성화
- 1: 규칙을 warning 레벨로 활성화
- 2: 규칙을 error 레벨로 활성화

각 숫자는 eslint의 exit code에 사용된다. 오류가 없다면 0으로 종료되고 아니면 1로 오류와 함께 종료된다. 이 동작을 응용하면 번들 프로세스를 중간에 취소시킬 수 있다.

각 규칙은 몇 가지 옵션을 가지고 있을 수 있다. 이전의 예제에서 indent는 tab이라는 옵션을 적용하도록 되어 있는데, 이는 들여쓰기를 공백이 아닌 탭으로 하겠다는 이야기이다. 다른 규칙들도 옵션을 가지고 있다. 이는 [문서](http://eslint.org/docs/rules/)에서 확인 가능하다.

env 키를 동해 소스 코드가 동작할 [환경](http://eslint.org/docs/user-guide/configuring#specifying-environments)을 미리 정해줄 수 있다. "browser", "node" 가 일반적으로 많이 사용된다.

아마 가장 강력한 기능이 아닐까 생각하는 부분이 바로 extends 키워드이다. eslint:recommended는 ESLint가 가진 기본적인 규칙 파일로 이를 [상속](http://eslint.org/docs/user-guide/configuring#extending-configuration-files)받겠다는 이야기이다. 이 기능을 이용하면 특정 폴더에서는 상속받아서 다른 룰을 적용할수도 있다.

## 출력 결과 보기

기본적인 출력 양식은 Sindre Sorhus 라는 사람이 디자인했다, 아래가 그 예제이다.

```bash
$ eslint test.js

test.js
  1:11  error    Expected linebreaks to be 'LF' but found 'CRLF'  linebreak-style
  2:1   error    Unexpected console statement                     no-console
  3:9   warning  Strings must use doublequote                     quotes

✖ 3 problems (2 errors, 1 warning)
```

결과는 파일별로 분할해서 나오며 (예제에서는 test.js) 각 라인은 다음의 정보를 가지고 있다.

1. 이슈가 있는 줄 번호와 컬럼 번호
2. 규칙의 레벨
3. 메시지
4. 메시지에 대한 규칙 이름

eslint는 [other fomatter](http://eslint.org/docs/user-guide/command-line-interface#f-format)를 사용하면 다른 형태의 결과로도 출력할 수 있다.

## 플러그인

앞서 언급한 대로 ESLint의 초기 목적은 개발자가 자신의 [플러그인](http://eslint.org/docs/developer-guide/working-with-plugins)을 개발해 적용할 수 있게 한다는 점이다.

예를 들어 [eslint-plugin-react](https://www.npmjs.com/package/eslint-plugin-react) 는 유명한 ESLint플러그인으로 React 라이브러리를 쓸 때 유용한 규칙들을 추가해준다. 이 규칙을 사용하려면 먼저 npm을 통해 설치해야 한다.

```bash
$ npm install eslint-plugin-react --save-dev
```

다음, 설정 파일에서 이 플러그인을 로드할 수 있도록 plugin 키워드를 사용한다. 아래와 같이 작성한다.

```yaml
plugins:
  - react
rules:
  react/display-name: 2
  indent:
    - 2
    - tab
  quotes:
    - 1
    - double
  linebreak-style:
    - 2
    - unix
  semi:
    - 2
    - always
env:
  browser: true
ecmaFeatures:
  jsx: true
extends: 'eslint:recommended'
```

`eslint-plugin-` 프리픽스를 뺀 플러그인 이름을 적어준다. 규칙 `react/display-name` 은 원래 플러그인이 없으면 오류가 발생해야 하지만 룰이 있기 때문에 인식하여 동작하게 된다.

npm을 통해 80개 이상의 [ESLint 플러그인](https://www.npmjs.com/browse/keyword/eslintplugin)이 배포되어 있고. 여러 회사 자체적으로도 규칙을 만들어서 사용하고 있다. 누구라도 이 [커스텀 규칙](http://eslint.org/docs/developer-guide/working-with-rules)을 적용한 플러그인을 만들 수 있고 [ESLint Yeoman Generator](https://npmjs.com/package/generator-eslint)를 사용하면 쉽게 플러그인을 만들 수 있다.

## 커스텀 파서

ESLint의 [커스텀 파서](http://eslint.org/docs/user-guide/configuring#specifying-parser)도 설정할 수 있다. 기본적으로 ESLint는 ECMAScript6와 JSX를 파싱할 수 있는 [Espree](https://github.com/eslint/espree) 라는 파서 (Esprima의 fork 버전)를 사용한다. 그 외에도 ESTree 호환 AST를 생성하는 파서는 모두 사용할 수 있다. ESLint는 [Babel](http://www.babeljs.io/)을 지원하는 첫 번째 linter인데,  [babel-eslint](https://npmjs.com/package/babel-eslint) 파서를 통해 가능하다. 

> 역자 주: Babel은 아직 구현되지 않은 JavaScript 최신 버전의 구문을 소스코드에서 사용할 수 있게 해주는 일종의 트랜스파일러이다

babel-eslint는 Babel이 만든 AST포멧 문서를 ESLint가 이해할 수 있는 문서로 바꿔준다. (아직 이슈가 있긴 하다) babel-eslint를 사용하기 위해서는 먼저 설치한다.

```bash
$ npm install babel-eslint --save-dev
```

그 다음 parser키워드로 설정해주면 된다.

```yaml
parser: babel-eslint
rules:
  react/display-name: 2
  indent:
    - 2
    - tab
  quotes:
    - 1
    - double
  linebreak-style:
    - 2
    - unix
  semi:
    - 2
    - always
env:
  browser: true
ecmaFeatures:
  jsx: true
extends: 'eslint:recommended'
```
## 정적 분석 성능 관련

linter들은 사실 모두 같은 작업을 한다: 정적분석할 파일을 리스팅하고, 각 파일을 분석하고, 결과를 보고한다.  하지만 ESLint 개발진들은 정적분석을 좀 더 효과적으로 하도록 노력하고 있다. 최근에 추가된  ESLint의 기능을 소개한다.

- `--fix` 옵션을 통해 eslint의 오류들을 코드상에서 자동으로 교정할 수 있다.
- `--cache` 옵션으로 파일이 변경된 부분에 한에서만 정적 분석을 수행할 수 있다.

## FE개발팀에서 사용하고 있는 `.eslintrc`

팀 내에서 개발하는 모든 산출물에 적용되는 `.eslintrc` 파일을 공유한다. 자바스크립트 [코딩 컨벤션](https://github.com/nhnent/fe.javascript/wiki/%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98)을 쉽게 체크할 수 있으므로 사용해 보길 권장한다.

```json
{
    "env": {
        "browser": true,
        "amd": true,
        "node": true,
        "jasmine": true,
        "jquery": true
    },
    "globals": {
        "ne": true,
        "loadFixtures": true,
        "ActiveXObject": true
    },
    "rules": {
        "strict": [2, "global"],
        "no-shadow": 0,

        //Possible Errors 
        "no-console": 1,
        "no-extra-parens": 0,
        "valid-jsdoc": [2, {
            "requireReturn": false
        }],
        "valid-typeof": 1,

        //Best Practices
        "block-scoped-var": 2,
        "complexity": 1,
        "default-case": 2,
        "guard-for-in": 2,
        "no-else-return": 1,
        "no-eq-null": 2,
        "no-floating-decimal": 2,
        "no-self-compare": 1,
        "no-warning-comments": 1,
        "no-new": 1,
        "radix": 2,
        "vars-on-top": 2,
        "wrap-iife": [2, "any"],

        //Variables
        "no-undefined": 2,
        "no-unused-var": 2,
        "no-use-before-define": [2, "nofunc"],
        "no-alert": 0,

        //Stylistic Issues
        "brace-style": [2, "1tbs", {"allowSingleLine": true}],
        "comma-spacing": [2, {"before": false, "after": true}],
        "comma-style": [2, "last"],
        "eol-last": 1,
        "new-cap": 2,
        "no-array-constructor": 2,
        "no-lonely-if": 2,
        "no-multiple-empty-lines": [2, {"max": 2}],
        "no-nested-ternary": 2,
        "no-underscore-dangle": 0,
        "quotes": [1, "single"],
        "one-var": 0,
        "padded-blocks": [2, "never"],
        "space-after-keywords": 2,
        "space-before-blocks": 2,
        "object-curly-spacing": [2, "never"],
        "space-in-parens": 2,
        "array-bracket-spacing": [2, "never"],

        //Node.js
        "no-mixed-requires": [2, true],

        //Legacy
        "no-plusplus": 2
    }
}
```