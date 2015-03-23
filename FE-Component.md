# FE Component
### 컴포넌트란?
**FE 컴포넌트 소개**

* FE 컴포넌트는 달력, 페이지네이션, 롤링등의 독립적인 기능으로 이루어졌지만 서비스의 일부분으로 동작하는 컴포넌트들을 말한다.
* FE 개발팀에서는, code-snippets 을 기반으로 한 javascript 컴포넌트들을 제공한다.
* FE 개발팀에서 제공하는 모든 컴포넌트는 code-snippet에 의존성이 있으며, 컴포넌트 성격에 따라, jQuery에 의존성을 가지고 있다.
* FE 개발팀에서 제공하는 모든 컴포넌트는 bower를 통해 버전별로 다운이 가능하며, github 페이지에서 직접 다운이 가능하다.

**FE개발팀 컴포넌트 종류**

* [달력(+데이트피커)](https://github.nhnent.com/fe/component-calendar)
* [페이지네이션](https://github.nhnent.com/fe/component-pagination)
* [마우스제스처](https://github.nhnent.com/fe/component-mouse-gesture)
* [자동완성](https://github.nhnent.com/fe/component-auto-complete)
* [심플그리드](https://github.nhnent.com/fe/component-simple-grid)
* [무한스크롤](https://github.nhnent.com/fe/component-infinite-scroll)
* [트리](https://github.nhnent.com/fe/component-tree)
* [롤링](https://github.nhnent.com/fe/component-rolling)

### 의존 라이브러리 설치

* 소스를 가져오는 방법에 따라, 의존라이브러리 설치 방법이 달라질 수 있다.
	* bower를 통한 방법
    	* 자동으로 의존성이 존재하는 라이브러리들을 설치해준다.
	* master branch에서 소스를 가져오는 방법
    	* 각 의존라이브러리를 수동으로 다운받아야 한다.
		* 의존라이브러리는 각 컴포넌트 README에 명시되어 있다.


### 컴포넌트 적용 방법

#### 달력

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js
    * code-snippet.js
    * component-calendar.js
	
* 서비스페이지에서 달력생성 코드를 작성한다.
	* sClassprefix : 생성되는 달력에 prefix를 설정할수있다.
    * nYear : 처음 표시되는 연도를 설정할 수 있다.
    * nMonth : 처음 표시되는 월을 설정할 수 있다.
    * nDate : 처음 표시되는 일을 설정할 수 있다.
    * nTitleFormat : 타이틀 형식을 설정할 수 있다.
    * nYearTitleFormat : 연도 title의 형식을 설정할 수 있다.
    * nMonthTitleFormat : 월 title의 형식을 설정 할 수 있다.
    * bDrawOnload : 처음 로드와 동시에 바로 렌더링 할 것인지 여부를 설정할 수 있다.
    
````javascript
// 생성
var calendar = new ne.component.Calendar({
	sClassPrefix : "calendar-",
	nYear : 1983,
	nMonth : 5,
	nDate : 12,
	sTitleFormat : "yyyy-mm",
	sYearTitleFormat : "yyyy",
	sMonthTitleFormat : "m",
	monthTitle : ["JAN", "FEB", "MAR", "APR", "MAY", "JUN", "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"],
	bDrawOnload : true
}, $('#d_layer'));
````

* 데이터피커를 추가할 경우, 데이트 피커를 생성한다.
	* dateForm: input 창에 표시될 날짜 형식을 설정 할 수 있다.
    * data : 초기 입력 날짜 값 해시를 설정할 수 있다.
    * isRestrict : 선택 가능한 날짜 제한여부를 설정할 수 있다.
    * selectableClass : 선택 가능한 영역을 표시하기 위한 css 클래스를 추가할 수 있다.
    * startDate : 선택 가능한 날짜가 존재할 경우, 시작날짜
    * endDate : 선택가능한 날짜가 존재할 경우 종료일
    * defaultCentury : yy형식일때 자동으로 붙여지는 세기를 설정할 수 있다.

````javascript
var picker = new ne.component.DatePicker({
    dateForm: 'yyyy-mm-dd',
    date: {
        year: 1984,
        month: 4,
        date: 15
    },
    element: document.getElementById('datePick')
}, calendar);
````

* 사용자이벤트를 추가한다.
	* 오늘날짜 표시 예제

````javascript

/**
 * @param {String} type 커스텀 이벤트명
 * @param {Boolean} isPrevMonth 그려질 날이 이전달의 날인지 여부
 * @param {Boolean} isNextMonth 그려질 날이 다음달의 날인지 여부
 * @param {jQueryObject} $date 날이 쓰여질 대상 엘리먼트
 * @param {jQueryObject} $dateContainer className이 [prefix]week로 설정된 엘리먼트의 자식 엘리먼트, elDate와 같을 수 있음
 * @param {Number} date 그려질 날의 일
 * @param {Number} month 그려질 날의 월
 * @param {Number} year 그려질 날의 연
 * @param {String} html 대상 엘리먼트에 쓰여질 HTML

**/
calendar.on('draw', function(drawData) {
	var today = new Date(),
	isToday = true;
	if(drawData.year !== today.getFullYear()) {
		isToday = false;
	}
	if(drawData.month !== (today.getMonth() + 1)) {
		isToday = false;
	}
	if(drawData.date !== (today.getDate())) {
		isToday = false;
	}

	if(isToday) {
		drawData.$date.html('<span class="today">' + drawData.html + '</span>');
	}
});


````

![커스텀적용예제이미지](http://fe.nhnent.com/etc/sample/component-calendar/caltoday.png)

* 적용시 주의사항 
	* 데이트피커는 단독으로 사용할 수 없다(하나 이상의 달력이 생성되어 있어야한다).
	


### 페이지네이션

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js 이상
    * code-snippet.js
    * component-pagination.js
	
* 서비스에서 페이지네이션 생성코드를 작성한다.
	* itemCount : 리스트의 전체 아이템 개수
	* itemPerPage : 한 페이지에 표시 될 아이템의 개수를 정의한다.
	* itemPerPageList : 페이지 목록에 표시 될 페이지의 개수를 정의한다.
	* pagePerPageList : Pagination 컴포넌트가 로딩되었을 때 보여 주는 페이지이다. 기본값으로는 1이 설정된다. 아래의 이미지에서는 12페이지를 선택한 경우이다.
	* page : 이전/다음 버튼을 누르는 경우 한 페이지씩(page) 또는 페이지 목록(pagelist) 단위로 이동하게 해주는 설정 값이다.
	* isCenterAlign : 현재 페이지가 항상 가운데에 오도록 정렬해주는 값이다. 이전 또는 다음 버튼을 눌러서 페이지를 이동하는 경우 이동 된 페이지가 중앙에 오게 된다.
	* insertTextNode : 페이지 목록에서 페이지의 마크업들을 연결해주는 문자열이다. 설정 값에 따라서 각각의 페이지를 보여주는 노드 (예 &lt;a href="#">11&lt;/a>&lt;a href="#">12&lt;/a>에서 a태그)를 "\n" 또는 " "등으로 설정해서 변경할 수 있다.
	* classPrefix : 클래스명 접두어
	* firstItemClassName : 페이지 목록에서 첫 번째 페이지 항목에 추가되는 클래스명
	* lastItemClassName 페이지 목록에서 마지막 페이지 항목에 추가되는 클래스명
	* pageTemplate : 1, 2, 3, .. 과 같은 페이지를 보여주는 엘리먼트를 어떤 마크업으로 보여줄 지를 설정한다. {=page}가 페이지 번호로 교체된다.
	* currentPageTemplate : 페이지 목록에서 보여주고 있는 현재 페이지를 어떻게 보여줄 지 설정하는 마크업 템플릿이다. {=page}가 현재 페이지 번호로 교체된다.
	* $pre_endOn 페이지 목록에서 페이지의 맨 처음으로 이동하는 버튼으로 사용되는 엘리먼트이다. 
	* $preOn : 페이지 목록에서 이전 페이지 또는 이전 페이지목록으로 이동하는 버튼으로 사용되는 엘리먼트이다.
	* $nextOn : 페이지 목록에서 다음 페이지 또는 다음 페이지목록으로 이동하는 버튼으로 사용되는 엘리먼트이다.
	* $lastOn 페이지 목록에서 페이지의 맨 마지막으로 이동하는 버튼으로 사용되는 엘리먼트이다. 
	* $pre_endOff : 처음으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 
	* $preOff : 이전으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 
	* $nextOff : 다음으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다.
	* $lastOff : 마지막으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다.
* element : 페이지목록을 생성할 jQuery객체가 랩핑된 엘리먼트


````javascript
var pagination = new ne.component.Pagination({
    itemCount: 10,
    itemPerPage: 10,
    pagePerPageList: 10,
    page: 1,
    moveUnit: 'pagelist',
    isCenterAlign: false,
    insertTextNode: '',
    classPrefix: '',
    firstItemClassName: 'first-child',
    lastItemClassName: 'last-child',
    pageTemplate: '<a href="#">{=page}</a>',
    currentPageTemplate: '<strong>{=page}</strong>',
	$pre_endOn: $('.page1').find('.first'),
    $preOn: $('.page1').find('.prev'), 
    $nextOn: $('.page1').find('.next'),
    $lastOn: $('.page1').find('.last'),
    $pre_endOff: $('.page1').find('first_off'),
    $preOff: $('.page1').find('pre_off'),
    $nextOff: $('.page1').find('.next_off'),
    $lastOff: $('.page1').find('.last_off')
}, $('.page1'));
````    

* 사용자이벤트를 추가한다.
	* 페이지를 서버에 호출 한 후, 페이지가 유효하면 이동한다.

````javascript
pagination.on('beforeMove', function(eventData) {

	var ePage = eventData.page,
		result = ajax.call({page: ePage});
    if(result) {
    	pagination. movePageTo(ePage);
    } else {
    	return false;
    }

});
````
* 사용자이벤트 적용예제
	* 순영전임님 적용그리드 링크(@todo)

* 적용시 주의사항
	* 옵션의 isCenterAlign 값을 true로 할 경우엔 moveUnit이 항상 "page"로 설정되어야 한다.
    * 옵션 insertTextNode에 따라 렌더링이 달라질 수 있다.
    * 각 버튼들은 이동할 수 있는 경우만 노출되며 값을 지정하지 않거나 해당 클래스 명을 가진 A또는 SPAN 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.

### 마우스제스처

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js
    * json2
    * code-snippet
    * component-mouse-gesture.js

* 서비스페이지에서 마우스제스처 생성 코드를 작성한다.
	* longTabTime : 롱탭 시간 간격. 이 시간보다 길게 클릭되면 롱탭으로 정의.
    * flickScroll : flick,scroll에 대한 옵션
    	* availability: flick 과 scroll 구분하는지 여부 설정.
        * clickDistance : drag가 이 값보다 길게 이루어졌을 경우 플리킹/스크롤을 구분하지 않고 drag처리한다.
        * 플리킹과 스크롤을 구분하는 타입.
    * callback : mouseGesture정보를 받을 콜백함수를 등록한다.
    * debugMode : debugLog 출력 여부 (true로 설정하면 디버깅 로그가 console로 출력됨)

````javascript
var obj = new ne.component.MouseGesture({
        'targetElement' : $("#test-area"),
        'longTabTime': 200,
        'clickDistance': 10,
        'flickScroll': {
            'availability': true,
            'timeLimit': 800,
            'measureType': 'degree'
        },
        'callback' : printCallback,
        'debugMode' : false
    });
````

* 마우스제스처 적용 예제

https://github.nhnent.com/pages/fe/component-mouse-gesture/tutorials/sample_default.html

* 적용시 주의사항
	* **json2**를 사용한다.
    * 한페이지내에 두개의 마우스제스처를 사용하지 않는다고 가정한다.


### 자동완성

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js
    * code-snippet.js
    * component-auto-complete.js

* 서비스페이지에서 자동완성 생성 코드를 작성한다.
	* resultListElement : 자동완성 결과를 보여주는 엘리먼트
    * searchBoxElement : 검색어를 입력하는 input 엘리먼트
    * orgQueryElement : 입력한 검색어를 넘기기 위한 hidden element
    * toggleBtnElement : on,off 버튼 엘리먼트
    * onoffTextElement : on,off 상태를 알리는 엘리먼트
    * toggleImg : on, off상태일때 변경 이미지 경로
    * viewCount : 컬렉션아이템별 보여질 리스트 갯수
    * subQuerySet : 서브쿼리로 넘어갈 키 값들의 배열(컬렉션 명 별로 지정 할 수 있다, 따로 지정하지 않으면 defaults가 적용된다.)
    * listConfig : 컬렉션 인덱스별 자동완성 리스트의 config를 설정한다.
    * template : 컬렉션 타입 별로 표시될 마크업, 데이터가 들어갈 부분은 @key@ 형식으로 사용한다.(지정하지 않으면, defaults가 적용된다.)<br>형식은 수정 가능하지만, keyword-field는 키워드가 들어가는 부분에 필수로 들어가야함. 단 title에는 들어가면 안됨.
    * actions : 컬렉션 타입별 form action 을 지정한다. (지정하지 않으면 defaults가 적용된다)
    * staticParams : 컬렉션 타입별 추가 스테틱한 옵션들을 설정
    * useTitle : 타이틀을 보일지 여부
    * formElement : 검색창을 감싸고 있는 form앨리먼트
    * cookieName : 자동완성을 끄고 켤때 사용되는 쿠키명
    * mouseOverClass  : 선택된 엘리먼트에 추가되는 클래스명
    * searchUrl : 자동완성API 주소
    * searchApi : 자동완성API request 설정

````javascript

var Plane = {
    'resultListElement': '._resultBox',
    'searchBoxElement':  '#ac_input1',
    'orgQueryElement' : '#org_query',
    'toggleBtnElement' : $("#onoffBtn"),
    'onoffTextElement' : $(".baseBox .bottom"),
    'toggleImg' : {
        'on' : '../img/btn_on.jpg',
        'off' : '../img/btn_off.jpg'
    },
    'viewCount' : 3,
    'subQuerySet': [
        ['key1', 'key2', 'key3'],
        ['dep1', 'dep2', 'dep3'],
        ['ch1', 'ch2', 'ch3'],
        ['cid']
    ],
    'listConfig': {
        '0': {
            'template': 'department',
            'subQuerySet' : 0,
            'action': 0
        },
        '1': {
            'template': 'srch_in_department',
            'subQuerySet' : 1,
            'action': 0
        },
        '2': {
            'template': 'srch_in_department',
            'subQuerySet' : 2,
            'action': 1,
            'staticParams': 0
        },
        '3': {
            'template': 'department',
            'subQuerySet' : 0,
            'action': 1,
            'staticParams': 1
        }
    },
    'template' :  {
        department:    {
            element: '<li class="department">' +
                '<span class="slot-field">Shop the</span> ' +
                '<a href="#" class="keyword-field">@subject@</a> ' +
                '<span class="slot-field">Store</span>' +
            '</li>',
        	attr: ['subject']
        },
        srch : {
            element: '<li class="srch"><span class="keyword-field">@subject@</span></li>',
            attr: ['subject']
        },
        srch_in_department :    {
        element: '<li class="inDepartment">' +
            '<a href="#" class="keyword-field">@subject@</a> ' +
            '<span class="slot-field">in </span>' +
            '<span class="depart-field">@department@</span>' +
        '</li>',
        attr: ['subject', 'department']
        },
        title: {
            element: '<li class="title"><span>@title@</span></li>',
            attr: ['title']
        },
        defaults: {
            element: '<li class="srch"><span class="keyword-field">@subject@</span></li>',
            attr: ['subject']
        }
    },
    'actions': [
        "http://www.fashiongo.net/catalog.aspx",
        "http://www.fashiongo.net/search2.aspx"
    ],
    'staticParams':[
        "qt=ProductName",
        "at=TEST,bt=ACT"
    ],
    'useTitle': true,
    'formElement' : '#ac_form1',
    'cookieName' : "usecookie",
    'mouseOverClass' : 'emp',
    'searchUrl' : 'http://10.24.136.172:20011/ac',
    'searchApi' : {
        'st' : 1111,
        'r_lt' : 1111,
        'r_enc' : 'UTF-8',
        'q_enc' : 'UTF-8',
        'r_format' : 'json'
        }
    }
}


new ne.component.AutoComplete({"config" : Plane});

````

* 자동완성 적용 예제

http://fe.nhnent.com/etc/sample/component-auto-complete/demo/default.html


* 적용시 주의사항
	* **jsonp** 방식으로 이뤄져있다.
    * **form submit**을 사용한 검색이어야 한다.

### 심플그리드

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js
    * code-snippet.js
    * component-simple-grid.js

* 서비스페이지에서 심플그리드 생성 코드를 작성한다.
     * options :  옵션 객체
     * $el : root 엘리먼트
     * headerHeight : header 영역의 높이값
     * hasHeader : header 를 노출할지 여부.
     * height : grid 의 높이값. displayCount 보다 우선한다.
     * useSelection : selection 기능을 사용할 지 여부
     * useColumnResize : 열 resize 기능을 사용할 지 여부
     * rowHeight : 한 행의 높이값. height 가 설정될 경우 무시된다.
     * displayCount : 한 화면에 보여질 행 개수
     * scrollX : 가로 스크롤 사용 여부
     * scrollY : 세로 스크롤 사용 여부
     * scrollFix : prepend 로 데이터 추가 시 현재 scroll 위치 유지 여부
     * defaultColumnWidth : 컬럼 모델에 너비 값을 지정하지 않았을 때 설정될 기본 column 너비
     * minimumColumnWidth : resize 시 최소 컬럼 너비값
     * idAttribute : 행의 key 값으로 사용될 필드명. 값을 지정하지 않을경우 내부에서 자동으로 값을 생성한다.
     * columnModelList : 컬럼모델 정보
        * columnName : data field 명
        * title : Header 영역에 표시될 컬럼 이름
        * width : 해당 컬럼의 너비. %로 지정할 수 있음
        * align : 해당 컬럼의 정렬기준
        * formatter : 데이터를 화면에 표시할 때 값의 포맷팅 처리를 하기 위한 함수.<br>값을 출력하기 전에 formatter 함수에 해당 컬럼의 값을 전달하고 해당 함수가 리턴한 값을 화면 상에 표시한다.
     * opacity : 선택 영역 레이어 투명도
     * border : 테이블 border 두께
     * color : 색상 정보
        * border : 태두리 색상
        * th : 테이블 헤더 색상
        * td : 테이블 바디 색상
        * selection : 선택영역 색상
     * className : table 의 디자인 클래스 정보
        * table : table 의 className 정의
        * tr : tr의 className 정의
        * td : td의 className 정의
        
````javascript
var simpleGrid = new ne.component.SimpleGrid({
    $el: $('#simpleGrid2'),
    rowHeight: 25,    //line 당 pixel
    displayCount: 20,  //영역에 보여줄 line 갯수
    headerHeight: 30,
    scrollX: false,
    scrollY: true,
    keyEventBubble: false,  //key 입력시 이벤트 버블링 할지 여부
    defaultColumnWidth: 50,
    //keyColumnName: 'column1',
    color: {
        border: 'red',
        th: 'yellow',
        td: '#FFFFFF',
        selection: 'blue'
    },
    className: {
        table: 'table_class',
        tr: 'tr_class',
        td: 'td_class'
    },
    border: 0,
    opacity: '0.5',
    columnModelList: [
        {
            columnName: 'column1',
            title: '컬럼1',
            width: 70,
            align: 'center',
            formatter: function(value, rowData) {
                return '<input type="button" class="test_click" value="' + value + '"/>';
            }
        },
        {
            columnName: 'column2',
            title: '컬럼2',
            width: 60
        },
        {
            columnName: 'column3',
            title: '컬럼3',
            width: 70
        },
        {
            columnName: 'column4',
            title: '컬럼4',
            width: 80
        },
        {
            columnName: 'column5',
            title: '컬럼5',
            width: 90
        }
    ]
});
````

* 데이터를 뒤로 이어붙인다.

````javascript
simpleGrid.append([{	
    'column1': 'append',
    'column2': 'append',
    'column3': 'append',
    'column4': 'append',
    'column5': 'append'
},{
    'column1': 'append',
    'column2': 'append',
    'column3': 'append',
    'column4': 'append',
    'column5': 'append'
}]);
````

* 데이터를 앞으로 이어붙인다.

````javascript
simpleGrid.prepend([{
    'column1': 'prepend',
    'column2': 'prepend',
    'column3': 'prepend',
    'column4': 'prepend',
    'column5': 'prepend'
},{
    'column1': 'prepend',
    'column2': 'prepend',
    'column3': 'prepend',
    'column4': 'prepend',
    'column5': 'prepend'
}]);
````

* 적용시 주의사항
	* ieMaxHeight가 존재한다.(브라우저 특성)
    * 전체적인 구조를 변경하는 마크업은 변경 불가능한다.(단 fomater를 사용한 셀 단위의 마크업변경은 가능)


### 무한스크롤


* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3
    * code-snippet.js
    * component-infinite-scroll.js

* 서비스페이지에서 무한스크롤 생성코드를 작성한다.
	* $el : 무한 스크롤을 생성할 div jQuery 엘리먼트
    * lineHeight : 한 행의 높이에 (default : 20)
    * displayCount : 화면에 보여질 line 갯수 (default : 15)
    * scrollX : 가로 스크롤 여부    (default : true)
    * scrollY : 세로 스크롤 여부    (default : true)
    * scrollFix : prepend 로 데이터 추가 시 현재 scroll 영역 유지 여부 (default : true)
    
````javascript
var infinite = new ne.component.InfiniteScroll({
    $el : $('#infiniteScroll'),
    lineHeight : 20, 
    displayCount : 15,
    scrollX : true,
    scrollY : true,
    scrollFix : true
}).setList(dummy); // dummy는 배열데이터

````

* 스크롤 데이터를 뒤로 붙인다.

````javascript
infinite.append(dummy); // dummy는 이어붙일 데이터 배열
````

* 스크롤 데이터를 앞으로 붙인다.

````javascript
infinite.prepend(dummy); // dummy는 앞으로 붙일 데이터 배열
````

* 적용시 주의사항
	* 대용량 데이터를 보여주기 위한 무한 스크롤이므로, 경량화 시스템에 적합함.



### 트리

* 컴포넌트 필요 파일들을 로드한다.
    * code-snippet.js
    * component-tree.js
	
* 서비스페이지에서 트리 생성코드를 작성한다.
	* id : 엘리먼트 아이디를 설정할 수 있다.
	* data : 트리에 사용될 데이터를 설정할 수 있다.
	* options : 트리에 사용될 셋팅 값을 설정할 수 있다.
		* modelOption : 모델에 들어갈 옵션 값을 설정 할 수 있다.
        * template : 트리 노드에 사용되는 마크업 템플릿을 설정 할 수 있다.
        * openSet : 노드가 열린 상태일때, 클래스 명과 버튼에 표시될 값을 설정할 수 있다.
        * closeSet : 노드가 닫힌 상태일때, 클래스 명과 버튼에 표시될 값을 설정 할 수 있다.
        * selectClass : 선택된 노드에 부여되는 클래스 명을 설정할 수 있다.
        * valueClass : 더블클릭이 되는 영역에 클래스명을 부여할 수 있다.
        * inputClass : input 엘리먼트에 부여되는 클래스 명을 설정 할 수 있다.
        * subtreeClass : 서브트리에 부여되는 클래스 명을 설정할 수 있다.
        * depthLabels : 각 노드에 뎁스별로 부여되는 기본 레이블을 설정 할 수 있다.
		* helperPos : 헬퍼객체가 표시되는 위치의 상대적 좌표를 설정 할 수 있다.
        * useDrag : 드래그 사용여부를 설정할 수 있다.
        * useHelper : 헬퍼객체 사용여부를 설정 할 수 있다.
        
````javascript
var tree = new ne.component.Tree('treeRoot1', data, {
    modelOption: {defaultState: 'open'},
    template: {
        EDGE_NODE: '<li class="edge {{State}}">' +
                    '<button type="button">{{StateLabel}}</button>' +
                    '<span id="{{NodeID}}" class="depth{{Depth}} {{ValueClass}}">{{Title}}</span><em>{{DepthLabel}}</em>' +
                    '<ul class="{{Subtree}}" style="display:{{Display}}">{{Children}}</ul>' +
                '</li>',
        LEAP_NODE: '<li class="leap">' +
                    '<span id="{{NodeID}}" class="depth{{Depth}} {{ValueClass}}">{{Title}}</span><em>{{DepthLabel}}</em>' +
                '</li>'
    },
    openSet: ['open', '+'],
    closeSet : ['close', '-'],
    selectClass : 'selected',
    valueClass: 'values',
    inputClass: 'edit',
    subtreeClass: 'subtree',
    useDrag: true,
    useHelper: true,
    helperPos : {
        x: 10,
        y: -10
    },
    depthLabels: ['층', '열', '구역', '블록']
});
````

* 사용자이벤트를 추가한다.

````javascript

// 노드 선택시 발생
t.model.on('select', function(object) {
	document.getElementById('selectValue').value = object.value;
});

// 노드 이름 변경시 발생
t.model.on('rename', function(object) {
	document.getElementById('selectValue').value = object.value + '노드 이름 변경';
    return true;
});

````
* 사용자이벤트 실행 예제

https://github.nhnent.com/pages/fe/component-tree/tutorials/index_event.html

* 적용시 주의사항
	* 트리데이터 형식에 주의한다.(기본적인 디렉터리 구조와 같은 데이터를 입력한다.)
    * 트리가 적용될 엘레먼트의 아이디 값을 첫번째 인자로 넣어준다.
    * jquery가 적용되어 있지 않으므로, 서비스코드 작성시 jqeury 코드를 사용하려면 jquery를 따로 추가하여야 한다.

### 롤링

* 컴포넌트 필요 파일들을 로드한다.
    * code-snippet.js
    * component-calendar.js

* 서비스페이지에서 롤링 생성 코드를 작성한다.
	* options : 롤링에 사용되는 옵션값 모음
        * element : 루트 엘리먼트 혹은 엘리먼트 아이디 값
        * isVariable : 가변성이 있는 데이터 인지여부. (기본값은 false)
        * isCircular : 순환하는 롤링인지 여부.
        * isAuto :  자동롤링 할 것인지 여부(기본값 false)
        * delayTime : 자동롤링 간격(기본값 3초)
        * direction : 패널 이동방향(기본값은 horizontal)
        * duration : 패널의 이동속도
        * initNum : 초기 이동페이지
        * motion : 패널 이동효과(기본값은 noeffect)
        * unit : 롤링을 하는 단위를 설정한다
        * flow : 롤링의 방향을 결정한다. (좌에서 우로, 우에서 좌로이 이동중에 선택, 기본값 next)
        * wrapperTag : 패널의 래퍼에 사용되는 태그, .으로 클래스 연결(기본값 ul)
        * panelTag : 패널에 사용되는 태그, .으로 클래스를 연결(기본값 li)
    * data : 롤링 데이터값

````javascript
var roll = new ne.component.Rolling({
     element: document.getElementById('rolling'),
     initNum: 0,
     direction: 'horizontal',
     isVariable: true,
     unit: 'page',
     isAuto: false,
     motion: 'easeInOut',
     duration:2000
}, ['<div>data1</div>','<div>data2</div>', '<div>data3</div>']);
````

* 사용자이벤트를 추가한다.

````javascript

// !선행작업 : 상태를 보여줄 statusElement 를 하나 추가한다.

var statusElement = document.getElementById('status');
roll.on('beforeMove', function() {
    statusElement.style.backgroundColor = 'yellow';
    statusElement.innerHTML = '상태 : 무브';
});
roll.on('afterMove', function() {
    statusElement.style.backgroundColor = 'green';
    statusElement.innerHTML = '상태 : 무브끝';
});
````

* 적용시 주의사항
	* isVariable이 true일 경우는 isCircular속성은 무시된다.