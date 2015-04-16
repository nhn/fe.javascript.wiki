# DTD
HTML 문서의 최상단에 작성하는 DTD의 정의와 종류에 대해 설명한다.

<br><br>
## 브라우저 렌더링 모드

<br><br>
## Document Type Declaration(문서 형식 선언)

<br><br>
## IE의 Quirks Mode 랜더링 차이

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