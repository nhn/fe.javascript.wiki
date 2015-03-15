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

### 페이지네이션

* 컴포넌트 필요 파일들을 로드한다.
	* jquery1.8.3.js 이상
    * code-snippet.js
    * component-calendar.js
	
* 서비스에서 페이지네이션 생성코드를 작성한다.
	* itemCount : 리스트의 전체 아이템 개수
	* itemPerPage : 한 페이지에 표시 될 아이템의 개수를 정의한다.
	* itemPerPageList : 페이지 목록에 표시 될 페이지의 개수를 정의한다.
	* pagePerPageList : Pagination 컴포넌트가 로딩되었을 때 보여 주는 페이지이다. 기본값으로는 1이 설정된다. 아래의 이미지에서는 12페이지를 선택한 경우이다.
	* page : 이전/다음 버튼을 누르는 경우 한 페이지씩(page) 또는 페이지 목록(pagelist) 단위로 이동하게 해주는 설정 값이다.
	* isCenterAlign : 현재 페이지가 항상 가운데에 오도록 정렬해주는 값이다. 이전 또는 다음 버튼을 눌러서 페이지를 이동하는 경우 이동 된 페이지가 중앙에 오게 된다.<br/>※ 이 값을 true로 할 경우엔 moveUnit이 항상 "page"로 설정되어야 한다.
	* insertTextNode : 페이지 목록에서 페이지의 마크업들을 연결해주는 문자열이다. 설정 값에 따라서 각각의 페이지를 보여주는 노드 (예 &lt;a href="#">11&lt;/a>&lt;a href="#">12&lt;/a>에서 a태그)를 "\n" 또는 " "등으로 설정해서 변경할 수 있다. (위의 예에서는 a태그 사이의 간격이 한 줄 또는 하나의 공백문자로 변경되게 된다.)<br/>※ 주의할 점은 이 옵션에 따라 렌더링이 달라질 수 있다는 점이다.
	* classPrefix : 클래스명 접두어
	* firstItemClassName : 페이지 목록에서 첫 번째 페이지 항목에 추가되는 클래스명
	* lastItemClassName 페이지 목록에서 마지막 페이지 항목에 추가되는 클래스명
	* pageTemplate : 1, 2, 3, .. 과 같은 페이지를 보여주는 엘리먼트를 어떤 마크업으로 보여줄 지를 설정한다. {=page}가 페이지 번호로 교체된다.
	* currentPageTemplate : 페이지 목록에서 보여주고 있는 현재 페이지를 어떻게 보여줄 지 설정하는 마크업 템플릿이다. {=page}가 현재 페이지 번호로 교체된다.
	* $pre_endOn 페이지 목록에서 페이지의 맨 처음으로 이동하는 버튼으로 사용되는 엘리먼트이다. 처음으로 이동할 수 있는 경우만 노출되며 값을 지정하지 않거나 pre_end 클래스 명을 가진 a 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 pre_end 클래스 명을 가지고 있는 a 엘리먼트
	* $preOn : 페이지 목록에서 이전 페이지 또는 이전 페이지목록으로 이동하는 버튼으로 사용되는 엘리먼트이다. 이전으로 이동할 수 있는 경우만 노출되며 값을 지정하지 않거나 pre 클래스 명을 가진 a 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 pre 클래스 명을 가지고 있는 a 엘리먼트
	* $nextOn : 페이지 목록에서 다음 페이지 또는 다음 페이지목록으로 이동하는 버튼으로 사용되는 엘리먼트이다. 다음으로 이동할 수 있는 경우만 노출되며 값을 지정하지 않거나 next 클래스 명을 가진 a 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 next 클래스 명을 가지고 있는 a 엘리먼트
	* $lastOn 페이지 목록에서 페이지의 맨 마지막으로 이동하는 버튼으로 사용되는 엘리먼트이다. 마지막으로 이동할 수 있는 경우만 노출되며 값을 지정하지 않거나 next_end 클래스 명을 가진 a 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 next_end 클래스 명을 가지고 있는 a 엘리먼트
	* $pre_endOff : 처음으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 값을 지정하지 않거나 pre_end 클래스 명을 가진 span 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 pre_end 클래스 명을 가지고 있는 span 엘리먼트
	* $preOff : 이전으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 값을 지정하지 않거나 pre 클래스 명을 가진 span 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 pre 클래스 명을 가지고 있는 span 엘리먼트
	* $nextOff : 다음으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 값을 지정하지 않거나 next 클래스 명을 가진 span 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 next 클래스 명을 가지고 있는 span 엘리먼트
	* $lastOff : 마지막으로 이동할 수 없는 경우에 사용자에게 비활성화된 상태를 보여주기 위한 엘리먼트이다. 값을 지정하지 않거나 next_end 클래스 명을 가진 span 엘리먼트가 존재하지 않으면 버튼이 생성되지 않는다.<br/>기본 값 : 페이지 목록 엘리먼트 아래의 next_end 클래스 명을 가지고 있는 span 엘리먼트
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


### 트리

* 컴포넌트 필요 파일들을 로드한다.
    * code-snippet.js
    * component-calendar.js
	
* 서비스페이지에서 트리생성 코드를 작성한다.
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
* 사용자이벤트 실행예제

https://github.nhnent.com/pages/fe/component-tree/tutorials/index_event.html



