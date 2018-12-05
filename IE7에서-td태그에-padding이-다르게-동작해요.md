## IE7에서 td태그에 padding이 다르게 동작해요.<br>

- table 태그에 table-layout:fixed 가 지정되어 있음
- col 태그에 width가 지정되어 있음 (attribute 혹은 style)
- td 태그에 가로방향의 padding이 적용되어 있음 (ex: padding:0 10px)

이 경우 일반적으로 td의 padding값은 col에서 지정된 넓이에 영향을 주지 않고, 해당 td의 안쪽으로(box-sizing:border-box인 듯이) 적용이 되어야 하는데, IE7에서는 padding에서 지정된 값만큼 td의 넓이가 늘어난다. 단, table에 지정된 width가 늘어난 td들의 넓이의 합보다 큰 경우에는 영향이 없다.


```
발생환경        IE7
```

> Solution:<br>
table 태그에서 table-layout:fixed 속성을 제거하면 된다. 해당 속성을 제거할 수 없는 상황에서의 해결책은 없는듯 (box-sizing 속성은 table에 적용되지 않는다). 보조적으로 script를 사용하도록 한다.