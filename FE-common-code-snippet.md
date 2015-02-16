# FE common code snippet
Common code snippets 이란, 공통으로 사용하는 코드 조각을 모아둔 것을 정의합니다.
아래와 같은 종류의 FE common code snippet이 존재하며 지속적인 추가 및 수정이 이뤄질 수 있습니다.
FE에서 배포하는 모든 컴포넌트 및 Application은 가독성과 중복코드 방지등을 위해 FE common code snippet을 사용합니다.

|파일명|설명|비고|
|----|-----------|------|
|inheritance.js|간단한 상속 코드 (Nicholas C. Zakas, YUI Library)|- 부모 생성자를 명시적으로 호출해야 한다.<br />- 자식 프로토타입 메서드를 구현하기 전에 상속받아야 한다.|
|browser.js|브라우저 종류, 버전을 검출하는 모듈| |
|util.js|공통으로 사용하는 유틸리티 메서드 모음| |
|form.js|form 엘리먼트를 핸들링하는 메서드 모음| |
|customEvent.js|인스턴스에게 커스텀 이벤트 기능을 추가하는 믹스인 모듈| |
|type.js|변수 타입 체크 모듈| |
|object.js|객체 자체를 다루는 모듈 (extend, stamp ...)| |
|func.js|함수 처리 모듈 (bind ...)| |
|collection.js|콜렉션 처리 모듈 (forEach, map, reduce ...)| |
|variable.js|전역변수의 get, set을 지원하는 모듈| |
# 사용법


Code-Snippet사용예제