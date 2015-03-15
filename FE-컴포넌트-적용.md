### 컴포넌트란?
**FE 컴포넌트 소개**

* FE 컴포넌트는 달력, 페이지네이션, 롤링등의 독립적인 기능으로 이루어졌지만 서비스의 일부분으로 동작하는 컴포넌트들을 말한다.
* FE 개발팀에서는, code-snippets 을 기반으로 한 javascript 컴포넌트들을 제공한다.
* FE 개발팀에서 제공하는 모든 컴포넌트는 code-snippet에 의존성이 있으며, 컴포넌트 성격에 따라, jQuery에 의존성을 가지고 있다.
* FE 개발팀에서 제공하는 모든 컴포넌트는 bower를 통해 버전별로 다운이 가능하며, github 페이지에서 직접 다운이 가능하다.

**FE개발팀 컴포넌트 종류**

* [달력(+데이트피커)](https://github.nhnent.com/fe/component-calendar)
* [트리](https://github.nhnent.com/fe/component-tree)
* [페이지네이션](https://github.nhnent.com/fe/component-pagination)
* [롤링](https://github.nhnent.com/fe/component-rolling)
* [마우스제스처](https://github.nhnent.com/fe/component-mouse-gesture)
* [자동완성](https://github.nhnent.com/fe/component-auto-complete)
* [심플그리드](https://github.nhnent.com/fe/component-simple-grid)
* [무한스크롤](https://github.nhnent.com/fe/component-infinite-scroll)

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



