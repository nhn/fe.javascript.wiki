## Dom Node안에서의 "\&nbsp;" HTML entity 구별 문제
"\&nbsp;"는 캐릭터 코드가 160(0xA0)으로 식별되는데 innerText에서는 일반 스페이스인 32(0x20)으로 인식된다.
textContent를 이용하면 되는데 IE7과 IE8은 textContent를 제공하지 않는다.

```
발생환경        IE7, IE8
```


> Solution:<br>
innerText를 이용하지말고 text node의 nodeValue를 이용한다 nodeValue에서는 정상적으로 160(0xA0)코드로 인식되어
일반 스페이스인 32(0x20)과 구분할 수 있다.