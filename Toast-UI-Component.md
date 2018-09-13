# Toast UI Component
Toast UI Component(이하 컴포넌트)는 달력, 페이지네이션, 롤링 등 서비스의 일부분으로 동작하지만 재활용이 가능한 독립적인 기능을 갖춘 모듈셋이다.<br>
컴포넌트는 기본적으로 [tui.code-snippet](https://github.com/nhnent/tui.code-snippet)을 기반으로 개발되어 있으며, jQuery와의 의존성 여부는 컴포넌트에 따라 다르다.<br>
모든 컴포넌트는 npm을 통해 버전별로 다운로드가 가능하며, 각 컴포넌트의 저장소(GitHub 페이지)에서도 직접 다운로드할 수 있다.<br>
각 컴포넌트는 모두 Sample 페이지, API 문서, 적용 Tutorial을 제공하고 있으므로, 그 기능을 쉽게 확인하고 서비스에 적용할 수 있다.<br>

컴포넌트 사용 문의, 기능 추가/수정 요청 및 버그는<br>
각 컴포넌트의 Github 이슈 또는 자바스크립트 DL(dl_javascript@nhnent.com)을 이용한다.

![2](https://user-images.githubusercontent.com/35371660/45486199-3c087f00-b795-11e8-8743-a5baffa4b1e8.png)

<br><br>
## 배포
Toast UI Component는 2016년부터 수시배포로 변경 되었으며,

배포 내역은 [Toast UI Component 배포 내역](https://github.com/nhnent/fe.javascript/wiki/Toast-UI-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EB%B0%B0%ED%8F%AC-%EB%82%B4%EC%97%AD) 페이지를 참고한다.

<br><br>
## README
각 컴포넌트는 각각의 Repository를 가지고 있으며, 각 Repository의 README에서 컴포넌트에 관련 자세한 정보를 확인할 수 있다.<br>
README를 통해 제공되는 정보는 아래와 같다.<br>
* 컴포넌트에 대한 간략한 소개 및 제공되는 Feature 목록
* Sample, API, Tutorial 등의 문서 정보
* 의존성 정보
* DownLoad 정보
* 변경 History

<br>

FE개발팀에서 배포/관리하는 **컴포넌트의 목록**은 [[FE개발팀 공식 Repository]](https://github.com/nhnent/fe.javascript)에서 확인할 수 있다.

<br><br>
## Feature
README의 Feature 항목에서 컴포넌트의 기능을 확인할 수 있다.<br>
Feature는 사용자 기능 단위로 정의되어 있으며, 구현 단위의 상세한 내용은 API 문서를 통해 확인할 수 있다.

## 버전 정책
컴포넌트의 버전 정책은 다음과 같다.<br>
**[Compatible].[Major].[Minor]**
- **Compatible** : 이전버전 호환 지원 없는 업데이트
- **Major** : 주요기능 추가 및 변경 (API변경)
- **Minor** : 버그 수정 등의 API 변경 없는 수정 

<br><br>
## Documentation
README 내의 Documentation 항목은 Sample, API, Tutorial 등의 문서 정보를 제공한다.
* Sample : 샘플 페이지로 실제로 컴포넌트의 동작을 확인할 수 있다.
* Tutorial : 컴포넌트의 적용 방법을 확인할 수 있다.
* API : 제공되는 API의 상세한 정보를 확인할 수 있다.

<br><br>
## Dependency
README의 Dependency 항목은 해당 컴포넌트가 갖고 있는 외부 코드와의 의존성 정보를 제공한다.<br>
FE개발팀에서 배포하는 모든 컴포넌트는 기본적으로 Toast UI CodeSnippet 의존성을 가지고 있으며, 그 외 jQuery 등과의 의존성은 각 컴포넌트의 성격에 따라 다르므로 사용전 반드시 이 부분을 확인해야 한다.

<br><br>
## Download/Install
README의 Download/Install 항목은 해당 컴포넌트를 다운로드할 수 있는 정보를 제공한다.<br>
Bower를 이용하거나 Repository에서 직접 다운로드할 수 있으며, 프로젝트 성격에 따라 적절히 사용하면 된다.<br>
또한 사전에 Dependency 정보를 확인하여, 의존성이 있는 코드도 다운로드하도록 한다.
### Bower 이용하기
Bower로 소스코드를 가져올 경우 아래와 같이 커맨트 라인 명령을 이용할 수 있다.
```
bower install tui-component-name
```
name에 "Component 이름"을, version에 "배포 버전"을 넣으면 특정 컴포넌트의 특정 버전을 다운로드할 수 있다.<br>
최신 버전이 필요한 경우라면, version에 "master"를 넣으면 된다.<br>
아래는 Tree Component의 최신 버전을 다운로드하는 예이다.<br>
```
bower install tui-component-tree
```
### 직접 다운로드하기
직접 Respository로 접근하여 Master 브랜치에서 최신 버전의 소스코드를 다운로드할 수 있다.<br>
만약 특정 버전의 소스코드가 필요한 경우라면 Tags에서 필요한 버전을 찾아 다운로드하면 된다.

<br><br>
## History
README의 History 항목은 정기 및 수시 배포 시 변경 내역으로, 특정 버전에서의 변경 내용을 확인할 수 있다.<br>
History 버전의 링크를 이용하여 각 버전별 API문서를 확인 할 수 있다.