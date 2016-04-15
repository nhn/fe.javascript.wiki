## 새 창에 Post로 Form Submit시 새 탭이 열려요<br>
IE11에서 새 창으로 팝업을 열고, 열린 팝업에 Post로 Form Submit을 하면 팝업엔 아무런 반응이 없고, 새 탭이 열리는 현상이 있다.<br>

    발생환경        IE11

> Solution:<br>
Post로 Form Submit이 필요한 경우, LocalStorage를 이용하여 별도의 루틴으로 처리한다.<br>

<br>
[부모 페이지]
```javascript
var url = '..path../preview.nhn',
    param = { .. };

// 1) IE11에서 Form Submit할 데이터를 LocalStorage에 넣는다.
if(!!navigator.userAgent.match(/Trident.*rv\:11\./)){
    window.localStorage.setItem('postData', $.toJSON(param));
}

// 2) LocalStorage에 있는 값을 꺼내오기 위한 정보와 실제 열고 싶었던 url을 파라메터로 새 url을 만든다.
url = '..path../postDataBridge.php?storageKey=postData&redirectUrl=' + encodeURIComponent(url);

// 3) 팝업을 Get로 연다.
window.open(url, 'name', 'width=100, height=100, left=10, top=10');
```

<br>
[Get으로 열린 팝업]
```javascript
var form = $("#form"),
    storageKey = request.get('storageKey'),
    redirectUrl = request.get('redirectUrl'),
    dataToPost = $.parseJSON(localStorage.getItem(storageKey));

// 4) LocalStorage에 넣은 데이터를 꺼내서 hidden으로 Form 데이터를 세팅한다.  
for (var key in dataToPost) {
    if (dataToPost.hasOwnProperty(key)) {
        form.append('<input type="hidden" name="' + key + '" value="' + dataToPost[key] + '">"');
    }
}

// 5) redirectUrl을 설정한다.  
form.attr("action", redirectUrl);

// 6) WebStorage를 비우고, Post방식으로 Submit한다.
window.localStorage.removeItem(storageKey);
form.submit();
```

<br>

    [참고 사항]
        1. 서비스에서 이미 LocalStorage를 사용하고 있는 경우 문제가 있을 수 있다.
           이 경우, IE11에서 사용 가능한 LocalStorage 종류가 여러 가지이니, 겹치지 않는 선으로 변경하면 된다.
        2. 전송해야 할 데이터의 용량이 클 경우 indexedDB를 사용하면 제한 없이 쓸 수 있다. (보통 2.5MB의 LocalStorage를 사용한다.)
        3. 해당 페이지의 도메인이 Microsoft IE Compatibility View에 들어가 있을 경우, 브라우저에서 IE10으로 인식되기 때문에 이 방법을 사용할 수가 없다.
           이때는 MS에 해당 도메인을 삭제해달라고 요청하면 된다. (처리 기간은 약 한 달이 걸린다.)
        4. 브라우저에 따라 뒤로가기 시 우회를 위한 팝업 페이지가 보일 수 있습니다.
