# Weekly Magazine
* [Javascript Weekly] [Issue 268 — Jan 29, 2016](http://javascriptweekly.com/issues/268)
* [HTML5 Weekly] [Issue 224 — Jan 27, 2016](http://html5weekly.com/issues/224)
* [Node Weekly] [Issue 122 — Jan 28, 2016](http://nodeweekly.com/issues/124)

<br>

# Weekly Pick!
### 2016년은 웹 스트림(web stream)의 해다.

> 원문<br>
https://jakearchibald.com/2016/streams-ftw/?utm_source=javascriptweekly&utm_medium=email#streaming-results

<br><br>

그렇다. 신년 초부터 한해의 일에 대해 이야기한다는 것은 가벼운 일은 아니다. 그러나 웹 스트림 API의 잠재력은 나를 매우 흥분 시켰기에 그런 일을 가능하게 했다.

요약하면, 스트림은 클라우드(cloud)를 버트(butt)으로 변경:내부링크 하거나 MPEG를 GIF로 변환:내부링크 하는 작업과 같이 익숙한 일들을 할 수있다. 그러나 가장 중요한것은 제공 컨텐츠를 가장 빠르게 서비스 워커로 결합시킬 수 있다는 것이다.


## 스트림, 과연 뭐가 좋은겁니까?

좋은 것은 분명한데...

프라미스(promise)는 단독 값에 대한 비동기 전송을 대체하는 가장 좋은 방법이다. 그러나 여러 값에 대한 전송이나 큰값을 분산하여 전송해야 하는 경우에는 좋은 방법이 아닐 수 있다.

이미지를 가져오고  표현하기 원할때에는 다음의 절차대로 진행된다.
1. 네트워크로 부터 데이터를 가져온다.
1. 가져온 데이터를 가공하고 압축된 데이터를 raw pixel 데이터로 변환한다.
1. 화면에 보여준다.

우리는 한번에 하나의 스탭씩 실행하거나 아니면 스트림을 이용할 수 있다.
![streaming](https://cloud.githubusercontent.com/assets/2888775/13210627/65b881e4-d974-11e5-8f75-204f63fb88a0.gif)

만약 우리가 비트단위로 핸들링하고 변환한다면, 이미지의 일부를 빨리 렌더링 하는 방법을 얻을 수 있다. 심지어 데이터를 병렬로 가져올 수 있기 때문에, 전체 이미지를 빠르게 렌더링하는 것도 가능하다. 이것이 스트리밍이다! 우리는 네트워크로부터 스트림을 읽고 압축데이터를 픽셀 데이터로 변환한 후 화면에 그리게 된다.

당신은 이벤트로도 비슷한 성과를 얻을 수 있다. 그러나 스트림은 또다른 이점을 제공한다.
* 시작/종료 지점 - 스트림은 무한이라고 하더라도 처리할 수 있다.
* 읽지 않은 값의 버퍼링 - 반면에 리스너가 등록되기 전의 이벤트는 손실된다.
* 파이핑(piping)을 통한 변경 - 당신은 비동기 시퀀스 형성과 함께 스트림을 파이핑 할 수 있다
* 에러 핸들링 내장 - 에러는 파이프를 타고 아래로 전파될 것이다.
* 취소 지원 - 그리고 취소 메시지는 파이프로 다시 전달된다.
* 흐름 제어 - 당신은 독자(reader)의 속도에 반응할 수 있다.

위의 항목 중 마지막 하나는 정말 중요하다. 다운로드와 영상을 표현하는데 스트림을 사용한다고 가정해보자. 만약에 초당 200 프레임의 비디오를 다운로드하고 디코딩 한다고 해도 화면에는 초당 24 프레임만 표현될 것이며 결국 디코드 프레임의 거대한 백로그와 메모리 부족의 결과만 얻게 될 것이다.

여기가 흐름제어가 들어오는 곳이다. 렌더링을 핸들링하는 스트림은 초당 24회의 디코더 스트림으로 부터 프레임을 가져온다. 디코더는 읽혀지것 보다 프레임을 생성하는것이 더 빠르며 점점 느려진다고 알려져있다. 네트워크 스트림은 가져오는 데이터가 디코더에의해 읽혀지는 것 보다 빠르며 느리게 다운로드 된다고 알려져있다.

스트림과 리더의 타이트한 관계 때문에 스트림은 오로지 하나의 리더만 가질 수 있다. 그러나 읽지 않은 스트림은 “티드(teed)”할 수 있는데, 이는 동일한 데이터를 두개의 스트림으로 나누는 것을 의미한다. 이 경우 티(tee)는 양 리더 모두를 통해 버퍼를 관리한다.

좋다. 그것이 이론일 뿐이고 내 이야기에 전적으로 동의한다고 볼 수는 없지만, 당신이 계속해서 이야기를 듣길 바란다.

브라우저 스트림은 기본적으로 많은 것을 로드한다. 다운로드하는 것 같은 페이지/이미지/비디오 등의 일부를 표시하는 브라우저를 볼 때마다 스트리밍 덕분이라는 것을 알아야 한다. 또한 그것은 최근에 스트림을 스크립트에 노출되게 한 [표준화 노력](https://streams.spec.whatwg.org/) 덕분이기도 하다.

## 스트림 + 패치(fetch) API

[응답(response)](https://developer.mozilla.org/en-US/docs/Web/API/Response) 객체는 [패치 스펙(fetch spec)](https://fetch.spec.whatwg.org/#response-class)에 정의된 대로, 다양한 형식으로 응답을 읽을 수 있게 한다. 하지만 ```response.body```는 근본적인 스트림에 엑세스 할 수 있게 한다.
```response.body```는 크롬의 현재 안정 버전에서 지원한다.

스트림을 이용하면 메모리에 전체 응답을 유지하지 않고 헤더에 의존하지 않으면서 응답 내용의 길이를 얻을 수 있다.
```javascript
// fetch() returns a promise that
// resolves once headers have been received
fetch(url).then(response => {
  // response.body is a readable stream.
  // Calling getReader() gives us exclusive access to
  // the stream's content
  var reader = response.body.getReader();
  var bytesReceived = 0;

  // read() returns a promise that resolves
  // when a value has been received
  reader.read().then(function processResult(result) {
    // Result objects contain two properties:
    // done  - true if the stream has already given
    //         you all its data.
    // value - some data. Always undefined when
    //         done is true.
    if (result.done) {
      console.log("Fetch complete");
      return;
    }

    // result.value for fetch streams is a Uint8Array
    bytesReceived += result.value.length;
    console.log('Received', bytesReceived, 'bytes of data so far');

    // Read some more, and call this function again
    return reader.read().then(processResult);
  });
});
```
[데모 보기](http://jsbin.com/vuqasa/edit?js,console) (1.3mb)

데모에서는 서버로부터 1.3mb의 gzip으로 압축된(압축전 7.7mb) HTML파일을 가져왔다.  그러나, 결과는 메모리에 저장되지 않는다. 각 조각의 사이즈는 기록되지만 조각들 자체는 GC(garbage collected)된다.

result.value는 스트림이 제공하는 것은 무엇이든(string, number, date, ImageData, DOM엘리먼트, …) 간에 생성하지만, 이경우의 가져오는 스트림은 항상 이진 데이터 [Unit8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array)다. 전체 응답은 각각의 Unit8Array를 모아서 맞춘 것이다. 텍스트로 응답을 원한다면 아래 예제와 같이 [TextDecoder](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder/TextDecoder)를 사용할 수 있다.

```javascript
var decoder = new TextDecoder();
var reader = response.body.getReader();

// read() returns a promise that resolves
// when a value has been received
reader.read().then(function processResult(result) {
  if (result.done) return;
  console.log(
    decoder.decode(result.value, {stream: true})
  );

  // Read some more, and recall this function
  return reader.read().then(processResult);
});
```

```{stream: true}```는 디코더의 버퍼 유지를 의미한다. 만약 ```result.value```가 UTF-8 코드 지점을 통과해 중간에서 종료된다면, ```♥```와 같은 문자는 3 bytes(```[0xE2, 0x99, 0xA5]```)만 보여주게 된다.

TextDecoder는 현재는 작고 볼품없지만 향후에는 변환 스트림(transform stream)이 될 가능성이 있다(한번의 변환 스트림은 정의되어있다). 변환 스트림은 ```.writable```에 쓰기 가능한 스트림과 ```.readable```에 읽을 수 있는 스트림 객체이다. 그것은 조각들을 쓰기가능하며 가공된 상태로 취해, 읽기 가능한 상태로 내보낸다. 변환 스트림을 사용예제는 다음과 같다.

###### Hypothetical future-code:
```javascript
var reader = response.body
  .pipeThrough(new TextDecoder()).getReader();

reader.read().then(result => {
  // result.value will be a string
});
```

브라우저는 자신이 소유한 응답 스트림과 TextDocoder 변환 스트림 모두를 최적화할 수 있다.

#### 가져오기(fetch) 취소하기

스트림은 ```stream.cancel()```(패치의 경우 ```response.body.cancel()```을 사용한다)이나 ```reader.cancel()```을 사용하여 취소할 수 있다. 다운로드를 중지하여 반응을 얻어낸다.

[데모 보기](https://jsbin.com/gameboy/edit?js,console)

이 데모에서는 검색어로 큰 문서를 찾는데, 메모리에서 작은 일부분만을 유지하며, 일치하는 부분이 발견되면 가져오기를 멈춘다.

어쨌든, 이 모든것은 2015년도 가능했던 일이다. 이제부터 재미있는 새로운 것에 대해 이야기하겠다.

## 자신의 읽을 수 있는 스트림을 생성하자

크롬 카나리아(Chrome Canary, 개발자 및 얼리어답터 용)에서 "실험적인 웹 플랫폼 기능(```Experimental web platform features```)"을 활성화 시키면 바로 자신의 스트림(your own stream)을 생성할 수 있다.

```javascript
var stream = new ReadableStream({
  start(controller) {},
  pull(controller) {},
  cancel(reason) {}
}, queuingStrategy);
```

* ```start```는 곧바로 호출된다.  이는 모든 기반 데이터 소스를 설정하는데 사용된다(문자열과 같은 이벤트, 다른 스트림 또는 변수 등에서 데이터를 얻을 때를 의미함). 만약 당신이 프라미스(promise)를 반환하고 거절한다면, 스트림을 통해 에러 신호를 보낼 것이다.
* ```pull```은 스트림의 버퍼가 가득차지 않았을 때 호출되며, 가득찰 때 까지 호출된다. 다시말해 만약 당신이 프라미스를 반환하고 거절한다면, 스트림을 통해 에러 신호를 보낼 것이다. 또한, ```pull```은 완전한 프라미스가 반환될 때 까지 다시 호출되지 않을 것이다.
* ```cancel```은 스트림이 취소되면 호출된다. 이는 모든 기본 데이터 소스를 취소 하는데 사용된다.
* ```queuingStrategy```는 하나의 아이템에 기본적으로 얼마나 많은 스트림이 이론적으로 쌓이는지를 정의한다. - 더 자세한 사항은 [여기](https://streams.spec.whatwg.org/#blqs-class)를 참조하길 바란다.

controller에 대해서는
* ```controller.enqueue(whatever)``` - 스트림 버퍼의 큐 데이터
* ```controller.close()``` - 스트림의 종료 신호
* ```controller.error(e)``` - 터미널 에러 신호
* ```controller.desiredSize``` - 남아있는 버퍼의 총량(버퍼가 가득차면 음수일 수 있음). 이 숫자는 ```queuingStrategy```를 사용하여 계산된다.



