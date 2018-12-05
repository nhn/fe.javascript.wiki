### 현상
- 예제 조건의 `textarea` 요소를 `cloneNode(true)` 사용하여 딥 클로닝 할 때 발생
- 복사된 노드의 `value` 값에 `placeholder` 값이 복사됨
- [https://jsfiddle.net/bjs4x9uv/](https://jsfiddle.net/bjs4x9uv/)


```
발생 환경    IE10,11
```

> Solution:<br>
복사하려는 `textarea` 요소가 _`placeholder` 프로퍼티를 가지면서 `value` 값이 없는 경우_를 체크해 클로닝 후 `value` 값을 리셋해준다.


```html
<textarea id="test" placeholder="clone"></textarea>
```

```js
var textarea = document.getElementById('test');
var clonedTextarea = textarea.cloneNode(true); // deep clone

document.body.appendChild(clonedTextarea);

alert(clonedTextarea.placeholder === clonedTextarea.value); // IE10,11 true 반환
```