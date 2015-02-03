# 기본
## 1. 개발에 앞서 알아두기
### 1.1 코딩 컨벤션
* 코딩 컨벤션이 필요한 이유 : 코딩 컨벤션은 소프트웨어 개발자들이 새로운 코드를 더 빠르고 완벽하게 이해할 수 있게 하며, 소프트웨어의 가독성을 향상시킨다.
* 코드 기반에 있는 모든 코드는 마치 한 사람이 작성한 것처럼 보여야 한다. 그러한 취지에 있어서 다음의 가이드 라인을 따르도록 한다.

#### (1) 기본 포맷
**공백**
> 소스 코드 내에서 공백을 표현할 때 절대로 space와 tab을 섞어 쓰면 안된다.
이를 위하여 코드 작성을 시작하기 전에 먼저 space와 tab중 하나를 선택하도록 한다. 

**문장 종료**
> 자바스크립트에서는 세미콜론 생략이 가능하지만, 이렇게 하면 코드를 명확하게 하지 못할 우려가 있으므로 반드시 세미콜론을 사용하여 문장을 끝낸다.

**줄바꿈**
> if ~ else / for while / try 문을 쓸 때에는 항상 빈 칸을 띄우고, 여러 줄로 나누어 쓴다. <br>

(bad) 줄바꿈하지 않아 가독성이 떨어지는 구문의 예

    if(condition) doSomething(); 
    while(condition) iterating++; 
    for(var i=0; i<100; i++) someFunction(); 

(good) 줄바꿈 적용으로 가독성이 향상된 구문의 예

    if (condition) {
       doSomething(); 
    }
    while (condition) {
       iterating++; 
    }
    for (var i=0; i<100; i++) {
       someFunction(); 
    }

**이름 규칙**
* 문자열 : dog
* 배열 : dogs 
* 함수와 변수 : functionNamesLikeThis, variableNamesLikeThis
* 생성자 함수 이름 : PascalCase
* 정규표현식 이름 : rDesc 
* 상수이름 : SYMBOLIC_CONSTANTS_LIKE_THIS 
* 이벤트 핸들러 : on 으로 시작할 것.  onMouseDown, onClick 
* private멤버 : 언더바( _ ) 로 시작할 것. _checkValues , _count

#### (2) 문장과 표현식
**중괄호 넣기**
> 중괄호는 복합문이 시작하는 줄에 입력한다.

    if(condition) {
      //코드..
    } else {
      //코드..
    }
    
**switch문**
> switch문은 보통 if ~ else 문이 여러 차례 반복되는 문장을 리팩토링하는 경우에 많이 사용되며
case문안에서는 코드를 들여쓰기하고 break; 로 명확하게 종료하도록 한다.
그리고 반드시 default: 문을 사용한다.

    switch (expression) {
       case 'a' : 
           //code
           break;
       case 'b' : 
           //code
           break;
       default: 
           //code
           break;
    }
    
**for문**
> array를 순회할 때 array의 length를 비교해야 한다면, 그 값은 반드시 캐싱하여 사용한다.

(bad) 

    for( var i =0; i<myArray.length; i++) { 
        // ...
    }

(good)
  
    var i=0, 
        len = myArray.length;
    for ( ; i < len; i++) {
        // ...
    }


**for..in 문**
> for-in 루프는 배열이 아닌 ‘객체’ 의 프로퍼티를 순회하는 statement이다. 배열에는 사용하지 않는다.
보통 배열 값을 순회할 때에는 순차적인 작업이 많으나, for-in문으로 순회할 때에는 순서를 보장하지 않기 때문이다.

    var object = {a: 'a', b: 'b'};
    for (var n in object) {
        var hasOwnProperty = Object.prototype.hasOwnProperty;
        if (hasOwnProperty.call(object, n)) {
           alert(n);
        }
    }






#### (3) 변수,함수,연산자
1. 변수 선언
2. 전역 변수
3. 함수 선언
4. eval

#### (4) 자료형 및 조건 확인하기
1. 자료형 확인하기
2. 조건 확인하기

### 1.2 안티패턴

### 1.3 자바스크립트 라이브러리 jQuery

## 2. 개발 시작하기
### 2.1 개발하기
* 개발툴 설치
* 디버깅 환경을 제공하는 플러그인 설치.
* 디버깅 도구의 종류와 사용법

### 2.2 디버깅
* 디버깅 도구의 종류, 사용법

### 2.3 테스트
* 테스트 프레임워크 소개
* karma-jasmine 사용법 안내

### 2.4 압축과 난독화
* 압축과 난독화의 필요성
* 방법 소개



# 심화
## 1. 코드 품질 검증 도구
### JSHint, JSLint의 사용법 안내

## 2. 자바스크립트 모듈화와 디펜던시 관리
### AMD, CommonJS 소개

## 3. Code-snippet을 이용한 개발
* 팀에서 만든 code-snippet 소개 및 이를 활용하는 예제 소개

## 4. FE 컴포넌트 적용해보기
* 팀에서 만든 컴포넌트를 소개하고 그 중 몇몇 간단한 컴포넌트들은 적용해본다.