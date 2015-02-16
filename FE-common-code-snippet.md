## FE common code snippet
* Common code snippets 이란, **공통으로 사용하는 코드 조각**을 모아둔 것을 정의
* 아래와 같은 종류의 FE common code snippet이 존재하며 지속적인 추가 및 수정이 이루어 짐
* FE에서 배포하는 모든 컴포넌트 및 Application은 **가독성과 중복코드 방지**등을 위해 FE common code snippet을 사용함
* 기본적인 네임스페이스는 **ne.util**을 사용
<br>

|파일명|설명|비고|
|----|-----------|------|
|inheritance.js|간단한 상속 코드 (Nicholas C. Zakas, YUI Library)| - 부모 생성자를 명시적으로 호출해야 한다.<br />- 자식 프로토타입 메서드를 구현하기 전에 상속받아야 한다. |
|browser.js|브라우저 종류, 버전을 검출하는 모듈| |
|form.js|form 엘리먼트의 요소 및 값들을 받아 올 수 있고, 설정할 수 있다. | |
|customEvent.js| 커스텀이벤트 기능을 추가/제거 및 발생시킬수 있게 하는 커스텀이벤트. 믹스인 방법과 내부객체로 저장하여 사용할수 있다. | |
|type.js| 변수의 타입 체크 모듈 | |
|object.js| 객체 자체를 다루는 모듈 (extend, stamp ...) | |
|func.js| 함수 처리 모듈 (bind ...) | |
|collection.js| 콜렉션을 처리할 수 있는 유틸성 함수들의 모음이다. (forEach, map, reduce ...) | |
|enum.js| 임의의 값으로 중복되지 않는 값을 갖는 상수의 목록을 만든다. | -IE8이하를 제외한 모던브라우저에서는 한번 결정된 값은 추후 변경될 수 없다. |
|string.js| decodeHTMLEntity및, encodeHTMLEntity등의 문자열 조작 모듈을 제공한다. | |
|window.js| 윈도우 팝업등의 window객체와 관련된 모듈들을 제공한다. | -IE11에서 POST를 사용해 팝업에 값을 전달할 땐 꼭 postDataBridgeUrl을 설정해야 한다<br> - 다른 도메인을 팝업으로 띄울 경우 보안 문제로 팝업 컨트롤 기능을 사용할 수 없다. |
|defineClass.js| 클래스를 정의 및 상속할수 있는 모듈들을 제공한다. | |
|hashMap.js| 해시맵 기능을 제공한다. | |

## Code-Snippet 사용법
* repository: https://github.nhnent.com/FE/Share-CodeSnippet
* full version: https://github.nhnent.com/FE/Share-CodeSnippet/tree/dist
* Common code snippets은 빌드된 파일을 전체로 사용할수 있고
* master branch에서 필요한 코드만 복사하여 사용가능
* Common code snippets으로 사용하는 파일 명은 common.js를 권장
* 부분적으로 사용시엔 **의존성을 확인**하여 추출하여 사용
* FE개발팀 Component와 병행사용시, **FE Component의 core**버전과 full version 사용을 권장

## Code-Snippet 사용예제

**defineClass.js**

````javascript
var Parent = ne.util.defineClasss({
     init: function() {
          this.name = 'made by def';
     },
     method: function() {
          //..can do something with this
     },
     static: {
          staticMethod: function() {
              //..do something
          }
     }
});

var Child = ne.util.defineClass(Parent, {
     method2: function() {}
}); 
````
**bowser.js**

````javascript
if (ne.util.browser.msie && ne.util.browser.version === 7) {
    // IE7일 경우의 루틴
}
if (ne.util.browser.chrome && ne.util.browser.version >= 32) {
    // Chrome 32버전 이상일 때의 루틴
}
````
**collection.js**

````javascript

// forEachArray
var sum = 0;
ne.util.forEachArray([1,2,3], function(value){
     sum += value;
});

// => sum == 6

var sum = 0;

// forEachOwnProperties
ne.util.forEachOwnProperties({a:1,b:2,c:3}, function(value){
     sum += value;
});

// => sum == 6

// forEach
ne.util.forEach([1,2,3], function(value){
     sum += value;
});

// => sum == 6

// map
ne.util.map([0,1,2,3], function(value) {
    return value + 1;
});

// => [1,2,3,4];

// reduce
ne.util.reduce([0,1,2,3], function(stored, value) {
     return stored + value;
});

// => 6;

// toArray
var result = ne.util.toArray({
   0: 'one',
   1: 'two',
   2: 'three',
   3: 'four',
   length: 4
});

// => ['one', 'two', 'three', 'four'];

// filter
ne.util.filter([0,1,2,3], function(value) {
    return (value % 2 === 0);
});

// => [0, 2];

ne.util.filter({a : 1, b: 2, c: 3}, function(value) {
    return (value % 2 !== 0);
});

// => {a: 1, c: 3};

// inArray
ne.util.inArray('one', ['one', 'two', 'three', 'four']);
// => return 0

ne.util.inArray('one', ['one', 'two', 'three', 'four'], 3);
// => return -1

````
**customEvent.js**

````javascript

//# 커스텀 이벤트 믹스인
function Model() {}
ne.util.CustomEvents.mixin(Model);

var model = new Model();
model.on('changed', function() {}, this);

//# customEvent.on
// 기본적인 등록
customEvent.on('onload', handler);

// 컨텍스트 전달
customEvent.on('onload', handler, myObj);

// 이벤트명: 핸들러 객체로 등록
customEvent.on({
  'play': handler,
  'pause': handler2
});

// 4. 이벤트명: 핸들러 + 컨텍스트
customEvent.on({
  'play': handler
}, myObj);

//# customEvent.off
// 컨텍스트 전달
customEvent.off(myObj);

// 이벤트명 전달
customEvent.off('onload');

// 핸들러 전달
customEvent.off(handler);

// 이벤트명, 핸들러 전달
customEvent.off('play', handler);

// 컨텍스트, 핸들러 전달
customEvent.off(myObj, handler);

// 컨텍스트, 이벤트명 전달
customEvent.off(myObj, 'onload');

// 이벤트명: 핸들러 전달 (특정 핸들러만 해제 원할때)
customEvent.off({
  'play': handler,
  'pause': handler2
});

// 모든 등록 핸들러 제거
customEvent.off();

//# customEvent.invoke
if (instance.invoke('beforeZoom')) {    // 사용자가 등록한 리스너 결과 체크
    // 리스너의 실행결과가 true 일 경우
    // doSomething
}

// 이벤트 핸들러 처리
map.on({
    'beforeZoom': function() {
        if (that.disabled && this.getState()) {    //서비스 페이지에서 어떤 조건에 의해 이벤트를 취소해야한다
            return false;
        }
        return true;
    }
});

// customEvent.fire
instance.fire('move', 'left');

// 이벤트 핸들러 처리
instance.on('move', function(direction) {
    var direction = direction;
});

````

**type.js**

````javascript

//# isExisty

var obj = {a: {b: {c: 1}}};
// a 가 존재하는지 확인한다(존재함, true반환)
ne.util.isExisty(a);
// => true

// a 에 속성 b 가 존재하는지 확인한다.(존재함, true반환)
ne.util.isExisty(a, 'b');
// => true

// a 의 속성 b에 c가 존재하는지 확인한다.(존재함, true반환)
ne.util.isExisty(a, 'b.c');
// => true

// a 의 속성 b에 d가 존재하는지 확인한다.(존재하지 않음, false반환)
ne.util.isExisty(a, 'b.d');
// => false

//#isUndefined
var a, b = 10;
ne.util.isUndefined(a);
// => true
ne.util.isUndefined(b);
// => false

//#isNull
var a, b = 10, c = null;
ne.util.isNull(a);
// => false
ne.util.isNull(b);
// => false
ne.util.isNull(c);
// => true

//#isTruthy
var a, b = 10, c = true;
ne.util.isTruthy(a);
// => false
ne.util.isTruthy(b);
// => true
ne.util.isTruthy(c);
// => true

//#isFalsy
var a, b = 10, c = true;
ne.util.isFalsy(a);
// => true
ne.util.isFalsy(b);
// => false
ne.util.isFalsy(c);
// => false

//#isArguments
(function() {
  o1 = arguments;
})();
ne.util.isArguments(o1);
// => true
ne.util.isArguments(o2);
// => false

//#isArray
var o1 = new Array(3), o2 = [], o3 = 'arr';
ne.util.isArray(o1);
// => true
ne.util.isArray(o2);
// => true
ne.util.isArray(o3);
// => false

// #isObject
var o1 = new Object(),
     o2 = {},
     o3 = 'object';
ne.util.isObject(o1);
// => true
ne.util.isObject(o2);
// => true
ne.util.isObject(o3);
// => false

//#isFunction
var o1 = function() {},
     o2 = {},
     o3 = 1004;
ne.util.isFunction(o1);
// => true
ne.util.isFunction(o2);
// => false
ne.util.isFunction(o3);
// => false

//#isNumber
var o1 = 1004,
     o2 = [],
     o3 = 'number';
ne.util.isNumber(o1);
// => true
ne.util.isNumber(o2);
// => false
ne.util.isNumber(o3);
// => false

//#isString
var o1 = 'string', 
     o2 = {},
     o3 = 1004;
ne.util.isString(o1);
// => true
ne.util.isString(o2);
// => false
ne.util.isString(o3);
// => false

//#isBoolean
var o1 = true,
     o2 = false,
     o3 = 0;
ne.util.isBoolean(o1);
// => true
ne.util.isBoolean(o2);
// => true
ne.util.isBoolean(o3);
// => false

//#isHTMLNode
var o1 = document.createElement('div'),
     o2 = document.crerateTextNode('Heal the world'),
     o3 = {};
ne.util.isHTMLNode(o1);
// => true
ne.util.isHTMLNode(o2);
// => true
ne.util.isHTMLNode(o3);
// => false

//#isHTMLTag
var o1 = document.createElement('div'),
     o2 = document.crerateTextNode('Heal the world'),
     o3 = {};
ne.util.isHTMLTag(o1);
// => true
ne.util.isHTMLTag(o2);
// => false
ne.util.isHTMLTag(o3);
// => false

//#isEmpty
var o1 = {},
     o2 = [],
     o3 = { a: 1 };
ne.util.isEmpty(o1);
// => true
ne.util.isEmpty(o2);
// => true
ne.util.isEmpty(o3);
// => false

//#isNotEmpty
var o1 = {},
     o2 = [],
     o3 = { a: 1 };
ne.util.isNotEmpty(o1);
// => false
ne.util.isNotEmpty(o2);
// => false
ne.util.isNotEmpty(o3);
// => true
````

**func.js**

````javascript
var a = {
     word: 'hello'
};
var b = function() {
     return this.word;
};
var curried = ne.util.bind(b, a);
// => 'hello'
````

**objcet.js**

````javascript
//# extend

var target = {
     firstName: 'MinHyeong',
     lastName: 'Kang'
};
var source = {
     lastName: 'Kim',
     middleName: '-',
     myprop: {
          test: 'good',
          testFunc: function(x) {
               return x + 2;
          }
     }
};
ne.util.extend(target, source);
console.log(target.lastName);
// => 'Kim'

//#stamp
var myFn = function() {};

var myObj = {};

ne.util.stamp(myFn);
// => 1
ne.util.stamp(myObj);
// => 2

//#hasStamp
var myFn = function() {};
ne.util.stamp(myFn);
ne.util.hasStamp(myFn);
// => true

//#keys
ne.util.keys({'key1': 1, 'key2': 2});
// => ['key1', 'key2'];

//#compareJSON 
var objA = {url: "http://119.205.249.132/ac", st: 1, r_lt: 1, r_enc: "UTF-8", q_enc: "UTF-8"},
     objB = {url: "http://120.120.266.1/", st: 11, r_lt: 2, r_enc: "UTF-8", q_enc: "UTF-8"};
     objC = {a: 100, b: [1,2,3], dt: {age: 12}},
     objD = {a: 100, b: [1,2,3], dt: {age: 12}};
ne.util.compareJSON(objA, objB);
// => false
ne.util.compareJSON(objC, objD);
// => true
````

**enum.js**

````javascript

var inst = new Enum();
inst.set('CONST1', 'CONST2');
inst.set('CONST3', 'CONST4');
inst.CONST === inst.CONST2;
// => false
inst.CONST3 === inst.CONST4);
// => false
````

**hashMap.js**

````javascript

var hash = new ne.util.HashMap();
hash.set('key1', 'value1');
hash.set({
     'key2', 'value2',
     'key3', 'value3'
});
hash.remove('key3');
// => 'value3'
hash.length
// => 2
````

**string.js**

````javascript
var htmlEntityString = "A &#39;quote&#39; is &lt;b&gt;bold&lt;/b&gt;";
var result = decodeHTMLEntity(htmlEntityString); 
// => "A 'quote' is <b>bold</b>";

var htmlEntityString = "<script> alert('test');</script><a href='test'>";
var result = encodeHTMLEntity(htmlEntityString); 
// => "&lt;script&gt; alert(&#39;test&#39;);&lt;/script&gt;&lt;a href=&#39;test&#39;&gt;"
````

**form.js**

````javascript

/**
// 엘리먼트가 아래와 같을때
<form id="test_form">
     <table>
          <tr>
               <td>송장번호 :</td>
               <td><input name="delivery_number" type="text" value=""/></td>
          </tr>
          <tr>
               <td>이름 :</td>
               <td><input name="user_name" type="text" value=""/></td>
          </tr>
          <tr>
               <td>계절 :</td>
               <td>
                    <select name="weather">
                         <option value="spring" selected>봄</option>
                         <option value="summer">여름</option>
                         <option value="fall">가을</option>
                         <option value="winter">겨울</option>
                    </select>
               </td>
          </tr>
          <tr>
               <td>술:</td>
               <td>
                    <select multiple="" name="drink">
                         <option value="soju">소주</option>
                         <option value="beer">맥주</option>
                         <option value="koreanWine">막걸리</option>
                         <option value="redWine">레드와인</option>
                         <option value="whiteWine">화이트와인</option>
                         <option value="whiskey">위스키</option>
                         <option value="vodca">보드카</option>
                    </select>
               </td>
          </tr>
          <tr>
               <td>성별 :</td>
               <td>
                    <input type="radio" name="gender" value="male"/>남
                    <input type="radio" name="gender" value="female"/>여
               </td>
          </tr>
          <tr>
               <td>취미 :</td>
               <td>
                    <input type="checkbox" name="hobby" value="sport"/>스포츠
                    <input type="checkbox" name="hobby" value="sewing"/>재봉틀
                    <input type="checkbox" name="hobby" value="drinking"/>음주
                    <input type="checkbox" name="hobby" value="dancing"/>가무
               </td>
          </tr>
     </table>
     <input type="submit" value="submit"/>
</form>
*/

//#getFormElement
var $form = $('#test_form'),
     deleveryNumber = ne.util.getFormElement($form, 'delivery_number'),
     userName = ne.util.getFormElement($form, 'user_name'),
     weather = ne.util.getFormElement($form, 'weather'),
     gender = ne.util.getFormElement($form, 'gender'),
     hobby = ne.util.getFormElement($form, 'hobby');

console.log(deleveryNumber.length, userName.length, weather.length, gender.length, hobby.length);
// => 1, 1, 1, 2, 4

//#getFormData
var htmlText = '<input type="text" name="user_name" value="defaultText"/>',
     formData,
     expectResult = 'defaultText';
$form.append(htmlText);
formData = ne.util.getFormData($form);
formData['user_name'] === expectResult;
// => true

//#setFormElementValue
var $form = $('#test_form'),
     formData;
ne.util.setFormElementValue($form, 'hobby', ['sewing', 'drinking', 'sport', 'dancing']);
formData = ne.util.getFormData($form);
formData['hobby'].sort() === ['sewing', 'drinking', 'sport', 'dancing'].sort();
// => true

````
