# Getting started
## 목차
* [Javascript 개발을 위한 에디터 소개](#1-javascript-개발을-위한-에디터-소개)
	* [텍스트 에디터](#11-텍스트-에디터)
	* [IDE(Integrated development environment)](#12-ideintegrated-development-environment)
* [개발 시작하기](#2-개발-시작하기)
	* [자바스크립트 소개](#21-자바스크립트-소개)
	* [Hello World](#22-hello-world)
	* [디렉토리 구성](#23-디렉토리-구성)

***
## 1. Javascript 개발을 위한 에디터 소개
### 1.1. 텍스트 에디터
1. Notepad++<br>
무료 에디터 중 가장 알려진 오픈소스 에디터로 아래 url 에서 다운로드 받을 수 있다.<br>
Syntax highlighting 등 기본적인 에디터 기능을 포함하고 있다.
FTP 를 포함한 여러가지 플러그인을 제공한다.<br>
http://notepad-plus-plus.org
![notepad](https://github.nhnent.com/github-enterprise-assets/0000/0089/0000/0387/2ff6017c-cebb-11e4-8ce4-8098e13bebbf.png)
<br>**\[그림-1\] Notepad++**<br><br>

### 1.2. IDE(Integrated development environment)
1. Eclipse<br>
무료 IDE임에도 불구하고 프로그래밍 언어를 지원하고, 다양한 플러그인을 제공하기 때문에 가장 많이 사랑받는 IDE 이다.<br>
https://www.eclipse.org/<br>
![eclipse](https://github.nhnent.com/github-enterprise-assets/0000/0089/0000/0389/ff00916a-cec2-11e4-8a97-750887f30de9.png)
<br>**\[그림-2\] Eclipse**<br><br>
2. JetBrains IDE<br>
JetBrains 사에서 개발한 유료 IDE이다.<br>
각 언어별로 제품군이 나뉘어 있으며, Javascript 를 지원하는 제품군은 WebStorm 과 IntelliJ 가 있다.<br>
![intellij](https://github.nhnent.com/github-enterprise-assets/0000/0089/0000/0388/13c4b886-cec0-11e4-8f03-adc861168bdb.png)
<br>**\[그림-3\] IntelliJ**<br><br>
<table>
<thead>
<tr>
<th colspan='2'></th><th>IntelliJ</th><th>WebStorm</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan='2'>지원 언어 범위</td><td>모든 언어</td><td>Javascript</td>
</tr>
<tr>
<td rowspan='2'>1년 라이센스<br>가격</td><td>신규</td><td>$199</td><td>$49</td>
</tr>
<tr>
<td>갱신</td><td>$99</td><td>$29</td>
</tr>
</tbody>
</table>
**\[표-1\] IntelliJ 와 WebStorm 와 비교**<br><br>
Javascript IDE 중 가장 독보적이라고 할 수 있을 만큼 강력한 기능을 제공한다.<br>
자세한 설명은 홈페이지에서 확인할 수 있다.<br>
https://www.jetbrains.com/<br><br>
3. Sublime Text<br>
타 IDE 에 비해 가벼운 것이 특징이며, 다양한 언어를 지원한다.<br>
http://www.sublimetext.com/<br>
![sublimetext](https://github.nhnent.com/github-enterprise-assets/0000/0089/0000/0390/56a5fcc0-cec3-11e4-8b13-544903c8204d.png)
<br>**\[그림-4\] Sublime Text**<br><br>

## 2. 개발 시작하기
## 2.1. 자바스크립트 소개
자바스크립트는 ECMAScript 표준 명세를 따라 구현된 객체 기반 스크립트 프로그래밍 언어이다.<br>
브라우저에서 구현된 자바스크립트는 HTML 태그 또는 엘리먼트라고 불리우는 DOM(Document Object Model)과 BOM(Browser Object Model)을 조작하거나, SPA(Single Page Application)에서 서버와 ajax 통신하는 용도 위주로 사용된다.

### 2.2. Hello World
가장 간단하게 자바스크립트를 브라우저에서 동작 시키는 방법은 다음과 같이 script 태그와 코드를 직접 HTML 문서 내부에 입력하는 방법이다.<br>
```
<!DOCTYPE html>
<html>
<head lang="ko">
    <meta charset="UTF-8">
    <title>index.html</title>
</head>
<body>
<script type="text/javascript">
    alert('Hello, World!');
</script>
</body>
</html>
```
HTML 페이지가 로드될 때 문서의 상단부터 순차적으로 해석하면서 랜더링 되기 때문에, script 태그 정의를 가급적 body 태그의 최 하단에 추가하는 것을 권장한다. <br>
만일 네트워크 상태가 안좋을 경우 스크립트 태그가 head 에 정의되어 있다면, script 가 전부 로드되기 전까지 브라우저에는 텅 빈 화면이 노출된다.

### 2.3. 디렉토리 구성
외부 라이브러리를 사용하거나 복잡한 프로그램을 작성할 경우, 디렉토리별로 스크립트 파일을 파일을 나누어 효율적으로 관리할 수 있다.<br>
아래는 디렉토리 구성 예제이다.<br>
![directory](https://github.nhnent.com/github-enterprise-assets/0000/0089/0000/0283/1bd0e31e-c796-11e4-9723-1fca7d677d42.png)
<br>**\[그림-1\] 디렉토리 구성예제**<br><br>
\[그림-1\] 을 보면, js 폴더 하위에 lib 폴더를 생성하여 외부 라이브러리를 별도로 관리하는 것을 확인할 수 있다.<br>
위 \[그림-1\]은 예시이며, 디렉토리 구조는 프로젝트 성격에 맞추어 구성한다.<br><br>

위와 같이 HTML 문서와 별도로 존재하는 스크립트 파일은 다음과 같이 로드한다.
```
<!DOCTYPE html>
<html>
<head lang="ko">
    <meta charset="UTF-8">
    <title>test1.html</title>
</head>
<body>
<h1>Sample</h1>
<script type="text/javascript" src="./js/lib/jquery.min.js"></script>
<script type="text/javascript" src="./js/main.js"></script>
</body>
</html>
```