# Reflow와 Repaint
브라우저 렌더링 과정을 포함하여 Reflow와 Repaint, 그리고 렌더링 성능 개선을 위한 DOM 조작 전략을 설명한다.

<br><br>
## 브라우저의 렌더링 과정
렌더링은 화면에 컨텐츠를 그리는 과정으로, 브라우저들은 각자의 렌더링 엔진으로 이를 구현해놓았다.<br>
크롬과 사파리는 "Webkit 엔진"을 사용하며 파이어폭스는 "Gecko 엔진"을 사용한다. <br>
아래 그림은 렌더링 엔진이 렌더링을 수행하는 과정이다.<br><br>
![flow](https://github.nhnent.com/github-enterprise-assets/0000/0093/0000/0452/a910eccc-e7f0-11e4-9c55-725f7c78cd86.png)<br>

**[Step1]** 문서 파싱<br>
HTML 문서를 파싱하여 "Content Tree"에서 태그를 DOM 노드로 변환하고, 외부 CSS 파일을 포함하여 스타일 요소도 파싱한다.<br>

**[Step2]** 렌더 트리 생성<br>
Step1에서 얻은 스타일 정보와 HTML 표시 규칙을 가지고 "렌더 트리"를 생성한다.<br>
렌더 트리는 색상과 면적과 같은 시각적 속성 정보를 가지고 있다.<br>

**[Step3]** 렌더 트리 배치<br>
Step2에서 생성된 렌더 트리를 기반으로 각 노드가 화면에 정확한 위치에 표시되도록 배치하는 과정이다.<br>

**[Step4]** 렌더 트리 배치<br>
Step3에서 배치된 노드들을 가로지르며 그리는 과정으로 visibility, outline, background-color와 같이 시각적 속성에 해당하는 정보를 입힌다.<br>

렌더링 엔진은 보다 나은 사용자 경험을 위해 위의 과정을 순차적으로 수행하지 않고 점진적으로 수행한다.<br>
즉, 1번 과정인 HTML 파싱이 끝날때까지 기다리지 않고, 수행되는대로 배치와 그리기 과정을 동시에 수행하도록 되어있다.<br>
단, TABLE의 경우는 기본적으로 점진적 렌더링이 적용되지 않는다. (table-layout:fixed일 경우에만 점진적 렌더링이 적용)

아래 그림은 렌더링 엔진 별 렌더링이 진행되는 과정이다.<br>
**[Webkt 엔진]**<br>
![webkitflow](https://github.nhnent.com/github-enterprise-assets/0000/0093/0000/0453/efc07212-e7f2-11e4-8341-d02e8c06c1e3.png)<br><br>
**[Gecko 엔진]**<br>
![image008](https://github.nhnent.com/github-enterprise-assets/0000/0093/0000/0454/f7884fd8-e7f2-11e4-8b33-9cbab6ad9176.jpg)<br>

<br><br>
## 렌더 트리의 구조와 생성
렌더링이 시작되면 브라우저는 HTML 문서를 파싱하여 렌더 트리를 생성한다.<br>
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
## Dom 트리와 렌더 트리



<br><br>
## Reflow


<br><br>
## Repaint


<br><br>
## 최적화 방법
### 애니메이션 효과와 같이 위치와 크기의 변경이 빈번한 요소는 position:absolute 혹은 fixed로 지정하여 전체 노드에서 분리 시킨다.
[As-Is]
```html
<div id="sample" style="position:relative;background:red; width:150px;height:50px">
    animate
</div>
```
```javascript
//setInterval 을 사용하여 요소 위치를 우측으로 이동시키는 함수.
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
<!-- reflow를 최소화하기 위해 position을 absolute로 변경하여 전체 노드로부터 분리한다. -->
<div id="sample" style="position:absolute;background:red;width:150px;height:50px">
    animate
</div>
```
```javascript
//setInterval 을 사용하여 요소 위치를 우측으로 이동시키는 함수.
function moveDivPosition() {
    var sampleEl = document.getElementById('sample'),
        left = parseInt(sampleEl.style.left, 10) || 0;
        left += 1;
        sampleEl.style.left = left + 'px';
}
setInterval(moveDivPosition, 10);
```
### 동일 요소에 스타일 변경은 가급적 한번에 처리한다.
[As-Is]
```html
<div id="container">
    <div id="sample" style="position:absolute;background:red; width:150px;height:50px">
        Sample BOX
    </div>
</div>
```
```javascript
// setInterval 을 사용하여 요소 위치를 우측으로 이동시키는 함수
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