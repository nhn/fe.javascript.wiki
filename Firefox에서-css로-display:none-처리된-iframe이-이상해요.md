Firefox에서는 iframe이나 iframe이 속한 부모 노드들 중에 display:none 속성이 있는 경우 iframe의 렌더링과 관련된 작업을
하지 않는 듯 보입니다. 그래서 iframe 내부를 자바스크립트로 접근할 때 사이징이나 기타 등등 렌더링을 하지 않아 생기는 문제들이 발생합니다.  
* [관련 링크1](http://stackoverflow.com/questions/12661614/setting-iframe-css-to-displaynone-during-load)  
* [관련 링크2](https://bugzilla.mozilla.org/show_bug.cgi?id=548397)  

꽤 오래전부터 [bugzilla](https://bugzilla.mozilla.org/)에 이슈로 등록되었는데 아직도 해결 안되는걸 보면 퍼포먼스나 보안 이슈로 의도한 것이 아닌가 추측합니다.

    발생환경        Firefox

> Solution:<br>
지금으로서는 display 속성을 이용하지 말고 레이아웃을 적절히 수정하여 visibility 속성을 이용하는 수밖에는 없어 보입니다.