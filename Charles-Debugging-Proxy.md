# 목차

* [소개](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#소개)
* [설치 및 사용](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#설치-및-사용)
* [모드 설명](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#모드-설명)
* [세션 상세보기 패널 설명](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#세션-상세보기-패널-설명)
* [Map Local / Map Remote](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#map-local--map-remote)
* [기타 설정](https://github.nhnent.com/fe/javascript/wiki/Charles-Debugging-Proxy#기타-설정)

# 소개

현재까지 OSX에서 사용할 수 있고 잘 동작하는 거의 유일한 디버깅 프록시. Fiddler의 autoResponder 기능과 같은 Map Local/Map Remote 라는 기능 포함해 JavaScript 세션 디버깅에 필요한 기능들이 있다.

특징으로는 HTTP, HTTPS를 지원하고 세션을 path구조 위주로 보는 "Structure" 형태와 순서 위주로 보는 "Sequence" 모드가 있다는 점이다.

# 설치 및 사용

공식 사이트에서 이미지 파일을 내려받아 설치한다. 유료 라이센스이므로 구매팀 문의 또는 별도 구매가 필요하다.

설치 후 실행시키면 자동으로 시스템에 프록시를 설정하도록 되어있다. 만약 안될 경우 아래 화면에서 현재 시스템에서 사용하고 있는 포트와 겹치지 않는지, 2번 탭에서 OSX 프록시가 제대로 설정되어 있는지 확인한다.

만약 시스템의 VPN또는 브라우저의 플러그인으로 VPN이 동작하고 있을 경우 세션이 캡쳐되지 않는다. 문제 발생시 이 부분도 참고 바란다.

![_2015-03-13_20_35_36](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0358/4d2d4c1e-c975-11e4-9d50-b8c43a354896.png)

설정을 끝내고 나면 자동으로 시스템의 네트워크 세션을 캡쳐하게 된다. 이 때부터 아래에 나오는 세션 탭에 목록이 로깅되기 시작한다.

# 모드 설명

Charles 에서는 세션 목록을 보는 모드를 2가지로 제공한다. Structure, Sequence 모드로 각각 디버깅의 목적에 따라 전환하여 사용하기 용이하도록 되어 있다.

### Sequence 모드

Fiddler와 마찬가지로 모든 요청을 시간순으로 쌓아 보여주는 모드. 각 요청에 대한 상세 정보를 테이블 형태로 빠르게 볼 수 있는 장점이 있다.

![_2015-03-13_20_20_10](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0357/0eff2eaa-c973-11e4-98b6-e7f9b31371c2.png)

### Structure 모드

트래픽을 감지하는 동안 쌓이는 세션들을 path기준으로 트리 형태로 노출시켜주는 모드. 아래 화면과 같이 도메인별로 나뉘기 때문에 단순 나열보다 보기 편한 부분이 있다. 같은 요청이 들어간 경우에는 마지막 폴더에서 요청이 쌓이는 구조이다.

![_2015-03-13_20_12_56](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0356/09b13f84-c972-11e4-9423-7d08fbd3ff64.png)

1. 서버와 주고 받은 세션의 목록을 볼 수 있다. 각 항목을 클릭하면 2번에서 상세 내용을 볼 수 있다
1. 1번 영역에서 클릭한 세션의 상세 내용을 볼 수 있다

둘 중 어떤 모드를 선택해도 개발하는데 어려움은 없지만 보통 JavaScript개발 시 문제점은 한 도메인 내에서 생기는 경우가 많기 때문에 Structure 모드를 사용하는 것이 빠르게 문제가 되는 세션을 찾고 API를 혼동하지 않는 장점이 있다.


# 세션 상세보기 패널 설명

세션 상새 패널은 6개의 탭으로 구성되어 있으며 각 탭은 다음의 정보를 보여준다

#### Overview 탭

![charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0359/2832aad4-c976-11e4-8a94-a1db1809695e.png)

세션의 상세 정보를 간략히 보는 탭으로 요청의 방법, 시간, 용량 등을 확인할 수 있다.

#### Request 탭

![charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0360/3dd201f4-c977-11e4-859c-8323b987a6d3.png)

세션의 Request를 보는 탭. 

#### Response 탭

![charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0361/65fa40f6-c977-11e4-95da-cc83027c5e85.png)

세션의 Response를 보는 탭 아래 탭에서 데이터를 여러 모드로 볼 수 있다 (단일 파일요청은 위와 같이 단순하나 json의 경우 구조도로 볼 수 있는 모드도 제공한다)

#### Summary 탭

![charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0362/7f77adca-c977-11e4-92d4-1ff9ca8e8d50.png)

세션의 정보를 테이블 형태로 확인하는 탭. 단일 세션을 보는 용도라기보다 다른 세션과 비교하는 용도로 사용한다.

#### Chart 탭

![charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0363/9fe1c1fe-c977-11e4-9ef3-d0c5605942cc.png)

세션의 타임라인을 막대 그래프로 보는 탭.

#### Note 탭

Charles는 세션을 저장해두었다가 수동으로 다시 발생시키는 기능도 가지고 있다. 그렇기 때문에 세션에 특정 메모를 하고 싶을 경우 사용한다.

# Map Local / Map Remote

Fiddler의 AutoResponder와 같은 기능으로 세션의 응답을 다른 요청의 응답으로 돌려받거나 로컬의 특정 파일로 받도록 할 수 있다.

### Map Local

서버의 응답 중 특정 파일을 로컬에 파일로 대체할 수 있다 다음의 사용 예를 참고할 것.

#### 서버에서 로컬 파일로 응답을 대체하고 싶은 세션을 찾는다.

![_2015-03-13_21_43_22](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0365/99ef5642-c97e-11e4-8b36-5f5c4b3b61e2.png)

#### 옵션에서 "Map Local..." 을 선택하거나 메뉴의 Tools 에 "Map Local"을 선택한다.

#### Map Local 설정 패널에서 1번 항목을 체크하고 2번으로 항목을 추가한다

![map_local_settings__charles_3_9_3_-_session_1__](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0366/f256c3b0-c97e-11e4-84b1-0f6ef5a3d14a.png)

#### 매핑 항목을 기입한다

![edit_mapping__charles_3_9_3_-_session_1____charles_debugging_proxy__fe_javascript_wiki](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0368/e3d9c12c-c981-11e4-8391-c6c7f3e99beb.png)

만약 매핑할 파일의 우측 컨텍스트 메뉴에서 Map Local... 을 눌렀다면 1번 항목이 자동으로 채워진다. 아닐 경우 직접 입력해야 한다.

2번 항목에 이 요청을 로컬의 어떤 파일로 대체할 것인지를 기입한다.

#### 결과를 확인한다

![whatsup](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0369/02511dee-c982-11e4-817a-1d2b3c18cc11.png)

### Map Remote

서버의 응답을 다른 서버의 요청 응답으로 대체할 수 있다.

#### 대체하고 싶은 파일을 찾는다

![charles_3_9_3_-_session_1________nhn_entertainment](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0370/63a5bb1c-c983-11e4-8533-80e42092779b.png)

#### 우측 컨텍스트 메뉴에서 "Map Remote..." 또는 메뉴의 Tools > "Map Remote"를 선택

#### 항목을 다음과 같이 추가한다

![edit_mapping__charles_3_9_3_-_session_1](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0371/c0b6e100-c983-11e4-9301-78f713e97c33.png)

#### 결과 확인

![____nhn_entertainment](https://github.nhnent.com/github-enterprise-assets/0000/0084/0000/0372/e5fbb594-c983-11e4-97a3-6a6165f3d4c0.png)



# 기타 설정

## 세션 로깅할 사이트를 지정하기

Preferences > Recording Settings 를 선택하여 include, exclude 도메인을 설정할 수 있다.

## SSL이 적용된 사이트에서도 사용

Preferences > Proxy Settings 를 선택하여 SSL탭에서 Enable SSL proxying을 선택하고 아래에 도메인을 추가한다. 

