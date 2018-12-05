서로 다른 엘리먼트끼리 스크롤 관련 이벤트를 통해 각 엘리먼트들을 조작할 경우, 특정 부분에서 이벤트가 발생하지 않는 경우가 있음<br>
Windows7 - IE11 에서는 버그 없음<br>
```
발생환경      Windows10 - IE11
```

<br>


#### Windows7 - IE11

![image](https://cloud.githubusercontent.com/assets/12269563/8176287/d0006320-1433-11e5-8024-909f4c12d0c1.gif)

<br>


#### Windows10 - IE11

![image](https://cloud.githubusercontent.com/assets/12269563/8176295/dc116920-1433-11e5-81d6-03e93addd01f.gif)

> 원인:<br>
스크롤바영역에서 mousedown 이벤트가 발생하지 않았음.