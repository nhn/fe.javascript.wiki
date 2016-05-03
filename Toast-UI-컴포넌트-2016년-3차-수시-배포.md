# Toast UI 컴포넌트 2016년 3차 수시 배포
    2016/04 - 2016/05

## 신규 컴포넌트

### [ImageEditor](https://github.com/nhnent/tui.component.image-editor) - *v1.0.0*
* IE9 이상 브라우저 지원
* 피처
  * 이미지 로드
  * 되돌리기 / 다시하기 (Undo/Redo)
  * 이미지 자르기 (Crop)
  * 이미지 뒤집기 (Flip)
  * 이미지 회전 (Rotate)
  * 펜 기능 (FreeDrawing)

![imageeditor](https://cloud.githubusercontent.com/assets/12269563/14948542/7b400b60-107c-11e6-8774-cc9ccf305846.png)

* HTML
```html
<div id="my-image-editor" style="height: 800px">
    <canvas></canvas>
</div>
```

* Javascript
```js
// 이미지 에디터 생성
var imageEditor = new tui.component.ImageEditor('#my-image-editor canvas', {
    cssMaxWidth: 1000,
    cssMaxHeight: 800
});

// 이미지 로드
imageEditor.loadImageFromURL('img/sampleImage.jpg', 'My sample image')
```

* 튜토리얼: [Github wiki page](https://github.com/nhnent/tui.component.image-editor/wiki/Tutorial)
* 기능: [Sample page](http://nhnent.github.io/tui.component.image-editor/latest/tutorial-basic.html)

<br>
## 기능 개선 컴포넌트
### [DatePicker](https://github.com/nhnent/tui.component.date-picker) - _v1.2.1_
* 타임피커 관련 버그 수정

<br>
### [GestureReader](https://github.com/nhnent/tui.component.gesture-reader) - _v1.0.0_
* 샘플페이지 에러 수정

<br>
### [m.AppLoader](https://github.com/nhnent/tui.component.m-app-loader) - _v1.0.2_
* iOS의 타이머 기본값을 2초로 변경
* 기타 이슈
  * [기존 페이지 유지 이슈](https://github.com/nhnent/tui.component.m-app-loader/wiki/%EA%B8%B0%EC%A1%B4-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%9C%A0%EC%A7%80-%EC%9D%B4%EC%8A%88)
  * [iOS 스토어 이동 및 얼럿창 관련 이슈](https://github.com/nhnent/tui.component.m-app-loader/wiki/iOS9-%EC%8A%A4%ED%86%A0%EC%96%B4-%EC%9D%B4%EB%8F%99-%EB%B0%8F-%EC%96%BC%EB%9F%BF%EC%B0%BD-%EA%B4%80%EB%A0%A8-%EC%9D%B4%EC%8A%88)

<br>
### 기타
* 기존 `MouseGesture` 컴포넌트를 제거
  * `MouseGesture` 컴포넌트는 `GestureReader` 컴포넌트로 대체하여 사용 가능