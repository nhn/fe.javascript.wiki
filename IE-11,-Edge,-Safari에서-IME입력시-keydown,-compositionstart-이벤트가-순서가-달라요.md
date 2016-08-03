### 발생 환경
Safari

### 발생 현상
- content editable에서 한글을 입력할때 keydown 이벤트가 발생하기 전에 한글이 입력 된다.
- Safari : `compositionstart` -> `keydown` 순서로 이벤트가 발생한다.

> Solution:<br>
Safari : 한글 입력 시작을 잡아낼 목적이라면 `compositionstart`이벤트에서 처리해야 한다.<br> 동일 처리를 `keydown`에서도 한다면 필요하지 않은 이벤트는 무시하는 대책이 필요하다.<br> 입력된 한글 문자는 `keydown`이벤트의 keyidentifier 속성에 유니코드로 인코딩 되어있다.<br>
