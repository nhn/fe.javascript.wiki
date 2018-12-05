## IE에서 tbody의 innerHTML값을 지정할 수가 없어요

IE9 이하의 브라우저에서 tbody의 innerHTML 값을 지정할 수가 없다. [MSDN](https://msdn.microsoft.com/en-us/library/ms533897(VS.85).aspx)을 참고하면, `COL`, `COLGROUP`, `FRAMESET`, `HEAD`, `HTML`, `STYLE`, `TABLE`, `TBODY`, `TFOOT`, `THEAD`, `TITLE`, `TR` 의 `innerHTML` 속성은 `readonly` 라고 명시되어 있다.


```
발생환경        IE9 이하
```


> Solution:


```javascript
function setTBodyInnerHTML(tbody, html) {
  var temp = tbody.ownerDocument.createElement('div');
  temp.innerHTML = '<table>' + html + '</table>';
  tbody.parentNode.replaceChild(temp.firstChild.firstChild, tbody);
}
```


위와 같이 임시로 새로운 div요소를 생성해서 table,tbody 를 포함한 innerHTML 값을 지정하여 생성한 후, replaceChild 하는 식으로 우회가 가능하다. [관련 stackoverflow 링크](http://stackoverflow.com/questions/4729644/cant-set-innerhtml-on-tbody-in-ie)


단, table에 스타일 관련 속성이 정의되어 있거나 colgroup이나 thead를 통해 레이아웃이 지정되어 있는 경우 임시 테이블의 tbody와 레이아웃이 달라 틀어지는 경우가 발생한다. 그런 경우에는 table의 `outerHTML` 문자열을 받아 tbody부분만 replace 하여 tbody 외의 HTML 문자열을 똑같이 맞춰주면 된다.