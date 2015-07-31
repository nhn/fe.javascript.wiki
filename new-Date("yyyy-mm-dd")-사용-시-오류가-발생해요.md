## new Date("yyyy-mm-dd") 사용 시 오류가 발생해요
IE8 이하 환경에서 Date 객체에 "yyyy-mm-dd" 형식으로 텍스트 인자를 넘기면 오류가 발생한다.<br>
이는 브라우저 버그로 텍스트 인자의 형식을 "yyyy/mm/dd"로 변경하여 해결할 수 있다.

    발생환경        IE6, IE7, IE8

> Solution:<br>
"yyyy-mm-dd" 대신 "yyyy/mm/dd"를 사용한다.

<br>
[As-Is]
```javascript
var day = new Date("2014-04-23");
```

<br>
[To-Be]
```javascript
// IE8 이하 모든 브라우저에서 동작되므로 이렇게 사용하는 것을 권장
var day = new Date("2014/04/23"); 
```