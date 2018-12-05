## mousedown 이벤트 발생시 기존에 focus된 요소에서 blur가 일어나지 않도록 하기

```
발생 환경    IE8
```

## 현상

특정 요소가 포커스를 갖고 있을 때 다른 요소에서 `mousedown` 이벤트가 발생하면 `blur`가 발생하게 된다.
이를 방지하기 위해서는 `mousedown` 이벤트 핸들러에서 `ev.preventDefault()` 등을 이용해 기본 동작을 취소시키면 된다.

```javascript
$('.anotherEl').mousedown(function(ev) {
  ev.preventDefault();
});
```
> solution:<br>IE 전용 속성인 `unselectable` 값을 `true`로 설정.

하지만 IE8 에서는 이렇게 해도 blur 이벤트가 발생하게 되는데, 이를 막기 위해서는 IE 전용 속성인 `unselectable` 값을 `true`로 설정해주면 된다.

```javascript
$('.anotherEl').mousedown(function(ev) {
  ev.preventDefault();
  ev.target.unselectable = true;
});
```

참고 URL : http://stackoverflow.com/a/17525223/362030


