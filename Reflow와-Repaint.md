# Reflow와 Repaint
브라우저 렌더링 과정을 포함하여 Reflow와 Repaint, 그리고 렌더링 성능 개선을 위한 DOM 조작 전략을 설명한다.

<br><br>
## 브라우저의 렌더링 과정
![render](https://github.nhnent.com/github-enterprise-assets/0000/0093/0000/0446/aba291c6-e4d9-11e4-864e-4fe4c6757218.png)

    [Step1]        HTML, CSS 파싱
                   HTML 과 CSS 스타일을 파싱하여, DOM Tree와 스타일 문맥을 생성한다.

    [Step2]        Render Tree 생성
                   Step1에서 생성된 DOM Tree와 스타일 문맥을 기반으로 
                   엘리먼트의 색상, 면적 등의 정보를 가진 Render Tree(RenderObject로 구성)를 생성한다. 

    [Step3]        Render Tree 배치 (Reflow)
                   Step2에서 생성된 Render Tree를 기반으로 각 노드가 화면에 정확한 위치에 표시되도록 배치하는 과정이다.

    [Step4]        Render Tree 그리기 (Repaint)
                   Step3에서 배치된 노드들을 가로지르며 그리는 작업이다.
                   visibility, outline, background-color와 같이 시각적 속성에 해당하는 정보를 입히는 과정이다.

렌더링 엔진은 보다 나은 사용자 경험을 위해 위의 과정을 순차적으로 수행하지 않고 점진적으로 수행한다.<br>
즉, 1번 과정인 HTML 파싱이 끝날때까지 기다리지 않고, 수행되는대로 배치와 그리기 과정을 동시에 수행하도록 되어있다.<br>
단, TABLE의 경우는 기본적으로 점진적 렌더링이 적용되지 않는다. (table-layout:fixed일 경우에만 점진적 렌더링이 적용)

<br><br>
## Render Tree의 구조와 생성
Render 트리는 RenderObject(Renderer)로 구성되어 있다.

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

