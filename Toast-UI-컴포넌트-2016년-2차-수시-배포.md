# Toast UI 컴포넌트 2016년 2차 수시 배포
    2016/01 - 2016/04

## 신규 컴포넌트
### [Placeholder](https://github.com/nhnent/tui.component.placeholder) - *v1.0.0*
* **IE7 이상 브라우저 지원**
* Input element에 placeholder attribute를 넣어 적용

![placeholder](https://cloud.githubusercontent.com/assets/12269563/14452916/ada3ab4e-00cc-11e6-859f-386c1ae84bfd.png)
```html
<input type="text" placeholder="아이디를 입력하세요.">
<input type="password" placeholder="비밀번호를 입력하세요.">
```

<br>
## 기능 추가 및 개선 컴포넌트
### [DatePicker](https://github.com/nhnent/tui.component.date-picker) - *v1.2.0*
* showAlways옵션을 추가
* 선택 가능 날짜 범위 밖 기간에 대하여 이전년도/이전달/다음달/다음년도 버튼을 노출시키지 않도록 변경
* **선택 가능 날짜** 기능 추가

![date-picker](https://cloud.githubusercontent.com/assets/12269563/14452928/be35bd12-00cc-11e6-9ed5-ddc67ab6fb1a.png)
![date-picker2](https://cloud.githubusercontent.com/assets/12269563/14452903/9a47b590-00cc-11e6-94dd-4fce13e72e78.gif)

```js
var picker1 = new tui.component.DatePicker({
    // ..
    selectableRanges: [
        [{year: 2015, month: 11, date: 17}, {year: 2016, month: 2, date: 15}],
        [{year: 2016, month: 3, date: 5}, {year: 2016, month:3, date: 17}],
        [{year: 2016, month: 2, date: 24}, {year: 2016, month:2, date: 26}],
        //....
    ],
    // ..
}, calendar);

picker1.open();
```

<br>
### [Tree](https://github.com/nhnent/tui.component.tree) - *v1.2.0a*
* **3상태 체크박스** 기능 추가
* `search`, `getSelectedNodeId`, `removeAllChildren`, `resetAllData`, `contains` 등의 API를 추가
* 기타 버그 수정

![tree](https://cloud.githubusercontent.com/assets/12269563/14453762/b080376a-00d1-11e6-84a6-3d7a90c0319f.gif)

```js
var tree = new tui.component.Tree(data, {
        nodeDefaultState: 'opened',
        rootElement: 'treeRoot1'
    })
    .enableFeature('Checkbox', {
        checkboxClassName: 'tui-tree-checkbox'
    });
```

<br>
### [FileUploader](https://github.com/nhnent/tui.component.file-uploader) - *v1.1.0*
* **IE7 이상 브라우저 CORS를 포함한 비동기 다중 파일 업로드 지원**
* 4가지 커스텀 이벤트(`success`, `update`, `remove`, `error`) 발생
* 필요없는 초기 생성자 옵션들 제거
* nodeJS로 개발된 샘플용 서버 소스코드를 제공

![fileuploader](https://cloud.githubusercontent.com/assets/12269563/14453601/c3516946-00d0-11e6-9e87-a7fdab17432f.gif)

<br>
### [AutoComplete](https://github.com/nhnent/tui.component.auto-complete) - *v1.1.2*
* 초기 생성자 옵션 `searchApi`의 **필수 파라메타 체크 로직 제거**
* **쿠키 관련 모듈 디펜던시가 추가**

![autocomplete](https://cloud.githubusercontent.com/assets/12269563/14452919/b3943280-00cc-11e6-89c7-26f87e6424fb.png)