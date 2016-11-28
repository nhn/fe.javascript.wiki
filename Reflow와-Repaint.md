# Reflow와 Repaint
브라우저 렌더링 과정을 포함하여 Reflow와 Repaint, 그리고 렌더링 성능 개선을 위한 DOM 조작 전략을 설명한다.

<br><br>
## 브라우저의 렌더링 과정
렌더링은 화면에 컨텐츠를 그리는 과정으로, 브라우저들은 각자의 렌더링 엔진으로 이를 구현해놓았다.<br>
크롬과 사파리는 "Webkit 엔진"을 사용하며 파이어폭스는 "Gecko 엔진"을 사용한다. <br>
아래 그림은 렌더링 엔진이 렌더링을 수행하는 과정이다.<br><br>

![render](https://cloud.githubusercontent.com/assets/12269489/16250639/0de707ca-385a-11e6-94b4-59b98bbd2c4a.png)<br>

*(출처 : http://www.phpied.com/rendering-repaint-reflowrelayout-restyle/)*


**[Step1]** 문서 파싱<br>
HTML 문서를 파싱하여 "Content Tree"에서 태그를 DOM 노드로 변환하고, 외부 CSS 파일을 포함하여 스타일 요소도 파싱한다.<br>

**[Step2]** 렌더트리 생성<br>
Step1에서 얻은 스타일 정보와 HTML 표시 규칙을 가지고 "렌더트리"를 생성한다.<br>
렌더트리는 색상과 면적과 같은 시각적 속성 정보를 가지고 있다.<br>

**[Step3]** 렌더트리 배치(Reflow)<br>
Step2에서 생성된 렌더트리를 기반으로 각 노드가 화면에 정확한 위치에 표시되도록 배치하는 과정이다.<br>

**[Step4]** 렌더트리 배치(Repaint)<br>
Step3에서 배치된 노드들을 가로지르며 그리는 과정으로 visibility, outline, background-color와 같이 시각적 속성에 해당하는 정보를 입힌다.<br>

렌더링 엔진은 보다 나은 사용자 경험을 위해 위의 과정을 순차적으로 수행하지 않고 점진적으로 수행한다.<br>
즉, 1번 과정인 HTML 파싱이 끝날때까지 기다리지 않고, 수행되는대로 배치와 그리기 과정을 동시에 수행하도록 되어있다.<br>
단, TABLE의 경우는 기본적으로 점진적 렌더링이 적용되지 않는다. (table-layout:fixed일 경우에만 점진적 렌더링이 적용)

아래 그림은 렌더링 엔진 별 렌더링이 진행되는 과정이다.<br><br>
**[Webkit 엔진]**<br>
![webkitflow](https://cloud.githubusercontent.com/assets/12269489/16250793/4b560696-385b-11e6-8706-e30da99f8195.png)<br><br>

**[Gecko 엔진]**<br>
![geckoflow](https://cloud.githubusercontent.com/assets/12269489/16250804/5d499958-385b-11e6-9b84-9c0115923ba0.jpg)<br>

*(출처: http://taligarsiel.com/Projects/howbrowserswork1.htm)*

<br><br>

## 렌더트리의 구조와 생성
렌더링이 시작되면 브라우저는 HTML 문서를 파싱하여 렌더트리를 생성한다.<br>
화면에 표시해야할 구성 요소의 위치 정보와 시각적 속성 정보로 이 구성 요소를 "형상(frames)" 또는 "렌더 객체, 렌더러(render object or renderer)"라 한다.<br>

아래 코드는 웹킷 렌더러의 기본 클래스인 RenderObject 클래스의 내용이다.
```java
// RenderObject 의 기본 클래스 정의
class RenderObject { virtual
    void layout(); virtual
    void paint(PaintInfo); virtual
    void rect repaintRect();
    Node * node;                     //the DOM node
    RenderStyle * style;             // the computed style
    RenderLayer * containgLayer;     //the containing z-index layer
}
```
렌더러는 자신과 자식 요소를 어떻게 배치하고 그려내야 하는지 알고 있다. <br>
크기, 위치에 대한 정보를 저장할 공간은 할당되지만, 실제 계산된 값은 할당되지 않는다.<br><br>

다음은 DOM 노드를 생성하는 웹킷의 코드이다.
```c
RenderObject* RenderObject::createObject(Node* node, RenderStyle* style)
{
    Document* doc = node->document();
    RenderArena* arena = doc->renderArena();
    ...
    RenderObject* o = 0;
 
    switch (style->display()) {
        case NONE:
            //NONE 일 경우 renderer 를 생성하지 않는다.
            break;
        case INLINE:
            o = new (arena) RenderInline(node);
            break;
        case BLOCK:
            o = new (arena) RenderBlock(node);
            break;
        case INLINE_BLOCK:
            o = new (arena) RenderBlock(node);
            break;
        case LIST_ITEM:
            o = new (arena) RenderListItem(node);
            break;
        case RUN_IN:
        case COMPACT:
            o = new (arena) RenderBlock(node);
            break;
        case TABLE:
        case INLINE_TABLE:
            o = new (arena) RenderTable(node);
            break;
        case TABLE_ROW_GROUP:
        case TABLE_HEADER_GROUP:
        case TABLE_FOOTER_GROUP:
            o = new (arena) RenderTableSection(node);
            break;
        case TABLE_ROW:
            o = new (arena) RenderTableRow(node);
            break;
        case TABLE_COLUMN_GROUP:
        case TABLE_COLUMN:
            o = new (arena) RenderTableCol(node);
            break;
        case TABLE_CELL:
            o = new (arena) RenderTableCell(node);
            break;
        case TABLE_CAPTION:
            o = new (arena) RenderBlock(node);
            break;
        case BOX:
        case INLINE_BOX:
            o = new (arena) RenderFlexibleBox(node);
            break;
    }
 
    return o;
}
```
노드의 "display"속성에 따라 어떤 유형의 렌더러를 만들어야 할지 결정한다.

<br><br>
## DOM트리와 렌더트리
렌더러는 DOM 요소에 부합하지만, 1:1로 대응하는 것은 아니다.<br>
예를 들어, \<head\>와 같은 비시각적인 요소나 "display:none;"과 같은 요소는 렌더트리에 표현되지 않는다.<br>
반대로 하나의 DOM 요소가 여러 개의 렌더러로 구성될 수도 있는데 \<select\>가 한 예이다.<br><br>

![rendertree](https://cloud.githubusercontent.com/assets/12269489/16250862/e454f21c-385b-11e6-8d36-5be4d7574ca9.png)

*(출처: http://taligarsiel.com/Projects/howbrowserswork1.htm)*


간단히 정리하면 아래와 같다.<br>
* \<head\>와 같은 비시각적 요소들은 제외된다.
* display:none이 할당된 요소는 제외된다. (visibility:hidden은 포함됨)
* 하나의 사각형으로 표현하기 어려운 하나의 DOM 요소는 여러개의 렌더러로 구성된다.<br>
    * \<select\> 예
        * 표시영역 렌더러
        * 드롭다운 목록 렌더러
        * 버튼 렌더러
* 한줄에 충분히 표시할 수 없는 문장의 경우, 여러줄로 변경될 때 각 줄은 새로운 렌더러로 추가된다.
* 인라인과 블럭이 섞인 경우, 인라인을 감싸기 위한 익명 블럭 렌더러가 추가적으로 생성된다.
* position:absolute 혹은 position:fixed인 요소들은 흐름에서 벗어나 트리의 다른 곳에 배치된다.

<br><br>
## Reflow
**렌더트리가 배치**되는 과정으로 렌더러가 생성되어 렌더트리에 추가될 때 할당되지 않았던 정보(크기, 위치 등)를 계산한다.
### 렌더트리 배치 과정
렌더트리의 각 요소(렌더러)들은 아래와 같은 과정을 거쳐 화면에 배치된다.
* 최상위 렌더러의 위치는 0,0으로 결정되며, 뷰포트(브라우저 창에서 보이는 영역 크기) 만큼의 면적을 갖는다.
* HTML 문서의 \<html\> 요소에 해당하는 최상위 렌더로로부터 계층적으로 배치된다.<br>
배치는 화면의 왼쪽에서 오른쪽, 그리고 위에서 아래 순으로 이루어진다.

배치가 순차적으로 진행될 때 나중에 등장하는 요소는 앞서 등장한 요소의 위치나 크기에 영향을 미치지 않는다.

### 배치의 종류
##### 전역 배치(Global reflows)
전체 렌더러를 다시 배치할 필요가 있을 때 수행한다.<br>
아래와 같은 상황에서 발생한다.
* 화면 첫 진입 시
* 글꼴 크기 변경과 같은 전역 스타일 변경
* 화면 사이즈 변경

##### 점증 배치(Incremental reflows)
작은 변경이 있을 때 전체를 다시 배치하지 않기 위한 최적화 기법이다.<br>
점증 배치가 수행될 때 성능 향상을 위해 Queue를 사용하여 비동기적으로 수행된다.<br>
추가 혹은 변경 요소가 있는 렌더러와 그 자식을 "더티"라는 플래그를 사용하여 구분한다. 이를 "더티 비트 체제" 라고 한다.<br>

### 위치 결정 방법
##### Normal
렌더트리에서의 위치가 DOM트리에서의 위치와 같고, 문서안의 위치는 박스 유형과 면적에 따라 배치된다.
##### Float
Normal과 같이 배치된 후 왼쪽이나 오른쪽으로 흘러 이동한다.
##### Absolute
position:absolute, position:fixed의 경우로, DOM트리와는 다른 자리의 렌더트리에 렌더러가 배치된다.<br>

<br><br>
## Repaint
렌더러의 시각적 요소(visibility, outline, background-color 등)가 표현되는 과정으로 렌더러의 "paint" 메서드가 호출된다.<br>
다음과 같은 순서로 진행된다.

    배경색  >  배경이미지  >  테두리  >  자식  >  아웃라인

아래는 Repaint가 발생하는 코드와 Repaint 발생 시 타임라인 그래프(소요시간 1ms)이다.
```html
<div id="sample" style="background:red;width:150px;height:50px;">
    Sample
</div>
```
```javascript
var sample = document.getElementById('sample');
sample.style.backgroundColor = 'blue';
```
![repaint](https://cloud.githubusercontent.com/assets/12269489/16250888/300ffe86-385c-11e6-8cf5-ab5871967b62.png)
* Recalculate : 변경된 스타일 수치 계산 수행
* Paint : Repaint 수행

하지만 아래와 같은 경우에는 해당 노드의 자식, 형제의 Reflow 및 Repaint 모두 발생하게 된다.
* 노드의 위치 또는 크기가 변경되는 경우
* 노드가 추가 또는 삭제되는 경우

아래는 자식, 형제에까지 Repaint가 발생하는 코드와 Repaint 발생 시 타임라인 그래프(소요시간 2ms)이다.
```html
<div id="sample" style="background:red;width:150px;height:50px;">
    Sample
</div>
```
```javascript
var sample = document.getElementById('sample');
sample.style.width = '400px';
```
![reflow](https://cloud.githubusercontent.com/assets/12269489/16250894/33d2862e-385c-11e6-8e44-1a676a9643b7.png)
* Recalculate : 변경된 스타일 수치 계산 수행
* Layout : Reflow 수행
* Paint : Repaint 수행


<br><br>
## 최적화 방법
### 변경이 잦은 요소는 전체 노드에서 분리하다
애니메이션과 같이 위치와 크기 등의 스타일 변경이 잦은 요소는 position:absolute 또는 position:fixed로 전체 노드에서 분리시킨다.
[As-Is]
```html
<div id="sample" style="position:relative;background:red; width:150px;height:50px">
    animate
</div>
```
```javascript
// setInterval을 사용하여 요소 위치를 우측으로 이동시키는 함수
function moveDivPosition() {
    var sampleEl = document.getElementById('sample'),
        left = parseInt(sampleEl.style.left, 10) || 0;
        left += 1;
        sampleEl.style.left = left + 'px';
}
setInterval(moveDivPosition, 0);
```
[To-Be]
```html
<!-- reflow를 최소화하기 위해 position:absolute를 이용하여 전체 노드로부터 분리한다 -->
<div id="sample" style="position:absolute;background:red;width:150px;height:50px">
    animate
</div>
```
### 동일 요소에 스타일 변경은 가급적 한번에 처리한다
[As-Is]
```html
<div id="container">
    <div id="sample" style="position:absolute;background:red; width:150px;height:50px">
        Sample BOX
    </div>
</div>
```
```javascript
function changeDivStyle(){
    var sampleEl = document.getElementById('sample');
    sampleEl.style.left = '200px';
    sampleEl.style.width = '200px';
    sampleEl.style.backgroundColor = 'blue';
}
changeDivStyle();
```
[To-Be]
```html
<div id="container">
    <div id="sample" style="position:absolute;background:red; width:150px;height:50px">
        Sample BOX
    </div>
</div>
```
```javascript
// cloneNode를 사용하는 방법
function changeDivStyle(){
    var sampleEl = document.getElementById("sample"),
        clone = sampleEl.cloneNode(true);
        clone.style.left = '200px';
        clone.style.width = '200px';
        clone.style.backgroundColor = 'blue';
        document.getElementById("container").replaceChild(clone, sampleEl);
}
changeDivStyle();
```
또는 
```javascript
// cssText 프로퍼티를 사용하는 방법
function changeDivStyle(){
    var sampleEl = document.getElementById("sample");
        sampleEl.style.cssText = 'position:absolute;background:blue; width:200px;height:50p;left:200px;';
}
changeDivStyle();
```

### 테이블 사용을 지양한다
점진적 렌더링을 위해 테이블을 이용해서 레이아웃을 잡는 것은 가급적 지양한다. <br>
하지만 반드시 필요한 경우라면 table-layout:fixed를 사용하여 점진적 렌더링을 방해하지 않도록 한다.

### 스타일 변경은 DOM 구조상 끝단 노드에서 수행한다
쉽지 않은 전략이지만, 가능하다면 DOM 구조상 끝단 노드에서 위치나 크기 등의 스타일 변경을 처리하면 Reflow의 반경을 줄일 수 있다.<br>