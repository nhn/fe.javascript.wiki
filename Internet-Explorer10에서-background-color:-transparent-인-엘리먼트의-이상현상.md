## Internet Explorer10에서 background-color: transparent 인 엘리먼트의 이상현상

### 현상
Interner Explorer11+, Edge, Chrome, Safari, Firefox에서는 `background-color`가 `transparent`일때와 `rgba(0, 0, 0, 0)`가 동일하다.
실제로 `transparent`가 계산된 값이 `rgba(0, 0, 0, 0)`이기 때문.

하지만 Interner Explorer10(이하 IE10)에서는 `background-color: transparent`이고 `position: absolute`일때 형제 엘리먼트들에 가려지는 효과가 나타난다.
`z-index`를 높여도 현상은 동일하다.

```
발생 환경    IE10
```

> Solution:<br>`rgba(0, 0, 0, 0)`으로 변경하면 해당 엘리먼트가 가려지지 않고 DOM 이벤트가 정상적으로 동작한다.

---

> tui.chart에서 `webpack-less-loader`를 통해 minify한 파일에는 `rgba(0,0,0,0)`을 `transparent`로 압축해버리는 문제가 있어서 해당 현상을 발견했다.

IE10에서도 정상적으로 동작하게 하려면 `rgba(0,0,0,0)`이 `transparent` 로 파싱되지 않도록 minify 옵션을 변경해야한다.