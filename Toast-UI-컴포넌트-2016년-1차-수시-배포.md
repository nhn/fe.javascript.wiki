# Toast UI 컴포넌트 2016년 1차 수시 배포
    2016/01/25

## 기능 추가 및 개선 컴포넌트

### [File Uploader](https://github.com/nhnent/tui.component.file-uploader) - *v1.0.2*
**[버그 수정]**
* 배치 전송 시 submit과 AJAX가 겹치는 버그 수정
* 배치 전송 시 request에 빈파일 추가되는 버그 수정
* 배치 전송 시 IE11에서 파일 목록이 업데이트 되지 않는 버그 수정
* 중복파일 삭제 시 동작 변경

### [Tree](https://github.com/nhnent/tui.component.tree) - *v1.1.0*
**[개선 사항]**
* 전체 혹은 특정 부분에 대한 **순회, 정렬 및 CRUD 관련 API 추가**
```js
tree.eachAll(function(node, nodeId) {
    //....
});
 
tree.sort(function(nodeA, nodeB) {
    //...
});
 
// ... 
// 더 많은 API와 자세한 사항 및 샘플은 아래 API 페이지 참고
// http://nhnent.github.io/tui.component.tree/latest/
```
* **Selection, Drag&Drop, Edit 기능들 enable/disable**

![tree-example](https://cloud.githubusercontent.com/assets/12269563/14977856/b3f92b86-1152-11e6-960e-96eed857367c.gif)


**[버그 수정]**
* Drag&Drop 코드 에러 수정
* 클릭시 노드를 찾을 수 없는 경우 셀렉션이 최상위로 이동하던 버그 수정