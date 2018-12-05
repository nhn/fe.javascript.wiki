## IE7에서 overflow:hidden과 position:absolute 사용시 width 제한 문제

### 기본 스펙
1. 일반적으로 `overflow:hidden`을 지정해도 `width`를 지정하지 않으면 내용이 가로로 넘쳐도 `overflow:hidden`되지 않는다.
2. 이 때, 부모요소의 `width`를 지정하면 해당 요소의 `width`를 지정한 것과 마찬가지로 `overflow:hidden` 처리가 된다.
3. 하지만 hidden된 요소가 `position:absolute` 이고 부모 요소가 `position:relative`인 경우에는 `overflow:hidden` 처리가 되지 않는다.

```
발생환경        IE7
```

### IE7의 경우
위의 3번항목까지 다 적용이 된 경우에 IE7은 해당 요소가 부모요소의 `width`에 맞춰서 `overflow:hidden` 처리가 된다.

### 예제
```html
<style>
#outer {position:relative; width:50px; height:50px;}
#inner {position:absolute; overflow:hidden;}
#content {width:100px; height:100px; background:#aaa;}
</style>
...
<div id="outer">
    <div id="inner">
        <div id="content"></div>
    </div>
</div>
```
#### 일반 브라우저
![screen shot 2016-01-29 at 11 58 50 am](https://cloud.githubusercontent.com/assets/12269489/12666081/7302f32c-c680-11e5-9f6f-3821fb1ffd95.png)

#### IE7
![screen shot 2016-01-29 at 12 00 20 pm](https://cloud.githubusercontent.com/assets/12269489/12666083/763ca65a-c680-11e5-90e5-61cc4796a04c.png)


> Solution:<br>
`overflow:hidden`이 지정된 요소의 `width`를 컨텐츠의 넓이에 맞게 직접 지정해 주는 방법 외에는 현재까지 발견된 해결책이 없다.