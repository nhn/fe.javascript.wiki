# DTD
HTML 문서의 최상단에 작성하는 DTD의 정의와 종류에 대해 설명한다.

<br><br>
## DTD
Document Type Declaration의 약자로 브라우저가 어떤 렌더링 모드로 동작할지 결정하게 되는 기준이다.<br> 
문서 안에 작성된 markup language가 어떤 종류의 표준을 따르고 있는지 브라우저에게 알려주는 역할을 한다.<br> 
문서 최 상단에 DTD가 존재하지 않거나, 잘못 설정되어 있다면 브라우저는 Quirks Mode로 동작하게 되어, 의도치 않은 방식으로 렌더링 될 수 있다.<br> 
실제 브라우저에서 DTD는 어떤 렌더링 모드를 사용할지 여부를 결정하는 용도로만 사용된다.<br> 
다시 말하면 각각의 DTD 별로 정의된 제약조건을 지키지 않는다면 HTML Validator에서는 오류로 검출되지만, 브라우저에서 표현될 때 렌더링 모드에 따른 차이점만 있을 뿐, 정상적으로 동작하게 된다.

<br><br>
## 브라우저 렌더링 모드
### Quirks Mode
호환 모드로 기존에 비표준 방식으로 제작된 웹사이트들을 표현하기 위해 Netscape Navigator 4와 IE5의 비표준 동작들을 에뮬레이팅 하는 모드

### Almost Standards Mode
유사 표준 모드로 표준 모드로 동작하나, 몇몇 호환모드를 지원하는 모드

### Standards Mode
표준 모드로 DOCTYPE 정보가 명확할 때 W3C나 IETF의 표준을 엄격히 준수하는 모드

### Edge Mode
에지 모드로 IE에서 최신 랜더링 모드를 지칭하는 말로 IE8부터 되입되어 가장 최신 모드를 사용하여 렌더링

<br><br>
## IE의 Quirks Mode 렌더링 차이
아래와 같은 현상이 발생한다면 DTD가 제대로 선언되어 있는지 확인해야 한다.

### Box model

    Standard Mode     width와 height는 padding과 border를 제외한 값으로 표현된다.
    IE Quirks Mode    width와 height는 padding과 border를 포함한 값으로 표현된다.

```html
<!-- IE Quirks mode 에서는 전체 크기가 100*100, Standard Mode 에서는 130*130 로 표현된다.-->
<div style="background:red;width:100px;height:100px;border:5px solid blue;padding:10px">
Box model sample
</div>
```

### white-space:pre

    Standard Mode     pre 속성이 적용된다.
    IE Quirks Mode    pre 속성이 적용되지 않는다.

```html
<!-- IE Quirks mode 에서는 white-space:pre 속성이 적용되지 않는다.-->
<p style="white-space:pre;background:lightgray">
    One, Two, Three, Four     Space      , Five, Enter
    Six, Seven, Eight     Done
</p>
```

### margin:0 auto

    Standard Mode     적당한 width 값과 margin:0 auto를 설정했을 때, 가운데 정렬된다.
    IE Quirks Mode    가운데 정렬되지 않는다.

```html
<p style="margin:0 auto; width: 100px">
    One, Two, Three, Four     Space      , Five, Enter
    Six, Seven, Eight     Done
</p>
```

### width와 같은 수치값을 지정하는데, px과 같은 단위가 없을때의 동작

    Standard Mode     할당된 값 자체가 무시된다.
    IE Quirks Mode    px 값을 자동으로 붙여서 계산된다.

```html
<p style="width: 100">
    One, Two, Three, Four     Space      , Five, Enter
    Six, Seven, Eight     Done
</p>
```

### .test:hover

    Standard Mode     hover 속성이 적용된다.
    IE Quirks Mode    hover 속성이 적용되지 않는다.

```html
<style>
    .test:hover {font-style:italic}
</style>
<p class="test">
    One, Two, Three, Four     Space      , Five, Enter
    Six, Seven, Eight     Done
</p>
```

### img display

    Standard Mode     default로 display:inline 속성이 적용된다.
    IE Quirks Mode    default로 display:block 속석이 적용된다.

### overflow: visible

    Standard Mode     엘리먼트의 영역보다 contents 내용이 길어질 경우, contents가 영역 밖으로 흘러나온다.
    IE Quirks Mode    지정한 영역보다 contents 값이 길어지면 영역이 contents 길이 만큼 늘어난다.

```html
<p style="border:1px solid black;height:30px;overflow:visible">
    One,<br />
    Two,<br />
    Three, <br />
    Four, <br />
    Five,<br />
    Six, <br />
    Seven, <br />
    Eight <br />
</p>
```

### inline elements의 width 값

    Standard Mode     display:inline-block 속성을 주지 않으면, 
                      기본적으로 inline element는 width를 가질 수 없다. 
                      즉, width 속성은 무시된다.
    IE Quirks Mode    display:inline-block을 준 것과 동일하게 width 값이 적용된다.

```html
<span style="border:1px solid black;width:20px">one, two, three, four, five</span>
```

### td의 font-size 속성을 %값으로 주었을 때

    Standard Mode     body에 적용되어있는 font size의 값을 기준으로 설정된다.
    IE Quirks Mode    body가 아닌 브라우저의 기본 폰트 사이즈(보통 16px)을 기준으로 설정된다.

```html

<body style="font-size:50px">
    <table>
        <tr>
            <td style="font-size:50%">
                ABCDEFG
            </td>
        </tr>
    </table>
</body>
```

<br><br>
## 표준 모드로 동작할 때 IE 에서의 문서 모드(랜더링 엔진) 변경 방법
DOCTYPE이 정의되어 표준 모드로 동작하고 있을 때, <head></head>에 아래의 META 태그를 추가하여 특정 랜더링 엔진을 사용하여 동작하도록 할 수 있다.<br>
DOCTYPE이 정의되어 있지 않다면 브라우저는 쿼크 모드로 동작하게 되며, 해당 태그는 무의미 하게 된다.<br>
**[Quirks Mode]**로 동작<br>
```html
<meta http-equiv="X-UA-Compatible" content="IE=5" />
```

IE7의 **[Standard Mode]**로 동작<br>
```html
<meta http-equiv="X-UA-Compatible" content="IE=7" />
```

IE8의 **[Standard Mode]**로 동작<br>
```html
<meta http-equiv="X-UA-Compatible" content="IE=8" />
```

가장 최신 버전의 **[Standard Mode]**로 동작<br>
```html
<meta http-equiv="X-UA-Compatible" content="IE=Edge" />
```

IE에 Chrome Frame 플러그인이 설치되었다면 **[Chrome Frame]**을 사용하여 동작<br>
```html
<meta http-equiv="X-UA-Compatible" content="IE=edge, chrome=1" />
```

<br><br>
## HTML5와 HTML 4.01, XHTML의 문서 선언의 차이점
HTML 4.01와 XTML 문서는 SGML(Standard Generalized Markup Language) 기반으로 작성되었기 때문에, 마크업 문서 규칙을 정의한 DTD(Document type definition) 주소가 필요하지만 HTML5의 경우 SGML 기반이 아니기 때문에 필요하지 않다.

> 참고<br>
[DOCTYPE에 따라 사용 가능한 태그 리스트](http://www.w3schools.com/tags/ref_html_dtd.asp)

<br>
### HTML5 DTD
HTML5는 SGML 기반이 아니기 때문에 DTD 주소를 필요로 하지 않는다.
```html
<!DOCTYPE html>
```

<br>
### HTML 4.01 DTD
SGML기반이기 때문에 DTD 주소를 필요가 필요하며, 규칙 위반시 브라우저에서 랜더링은 정상적으로 동작하나 HTML validator 에서 오류가 감지된다.<br>
**[Strict]**<br>
Frameset을 사용할 수 없으며, presentational 혹은 deprecated element를 제외한 모든 HTML element와 attribute를 포함한다.

    사용할 수 없는 태그 목록          <basefont>
                                  <applet>
                                  <center>
                                  <dir>
                                  <font>
                                  <iframe>
                                  <menu>
                                  <noframes>
                                  <s>
                                  <strike>
                                  <u>

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
```

**[Transitional]**<br>
Frameset을 제외한 모든 HTML element와 attribute를 포함한다.
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
```

**[Frameset]**<br>
HTML 4.01 Transitional에 Frameset이 포함된 것을 말한다.
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/TR/html4/frameset.dtd">
```

<br>
### XHTML DTD
HTML 4.01과 대부분 동일하나, XML 문법을 따라 시작 태그와 닫는 태그가 쌍으로 이루어져야 한다.<br>
XHTML은 XML 문법을 따르기 때문에 오류에 대한 검사를 수행할 수 있다.<br>
규칙 위반시 브라우저에서 랜더링은 정상적으로 동작하나, HTML validator에서 오류가 감지된다.<br>

#### XHTML 1.0 
**[Strict]**<br>
HTML 4.01 Strict와 동일하나, XML 문법에 맞게 작성되어야 한다.
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

**[Transitional]**<br>
HTML 4.01 Transitional와 동일하나, XML 문법에 맞게 작성되어야 한다.
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

**[Frameset]**<br>
HTML 4.01 Frameset와 동일하나, XML 문법에 맞게 작성되어야 한다.
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-frameset.dtd">
```

#### XHTML 1.1 
XHTML 1.0 Strict와 동일하나, 추가 모듈을 지원한다.
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
```