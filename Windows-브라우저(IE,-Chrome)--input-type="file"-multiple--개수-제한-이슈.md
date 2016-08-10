### 현상
윈도우 브라우저(IE, Chrome)에서 <input type="file" multiple> 엘리먼트에 다수의 파일을 선택했을때 무시되고 change 이벤트가 발생하지 않는 등의 문제 현상이 발생한다.


    발생환경        Windows IE, Chrome

> Solution: 없음. (Windows Firefox는 문제 현상 발생하지 않음)

### 원인

우선 원인은 파일 이름 길이 때문이다. 버그 리포팅은 크로미움 페이지에서 확인할 수 있다.
https://bugs.chromium.org/p/chromium/issues/detail?id=112538

<br>
윈도우 환경에서 파일 인풋 엘리먼트를 통해 파일 선택을 하게되면 아래와 같이 파일 이름을 처리한다.
![image](https://cloud.githubusercontent.com/assets/12269563/17544498/a24b8312-5f12-11e6-9095-4bbf232e1fa8.png)

<br>
이때 **많은 수의 파일을 선택하면 두 가지 문제가 발생한다.**

<br><br>
**1. 파일 이름의 총 길이가 32kb가 넘어가면 브라우저가 파일 처리를 무시한다.**

`mockFile0 ~ mockFile2700 선택한 경우 파일 선택이 무시된다.`<br>
![1](https://cloud.githubusercontent.com/assets/12269563/17545048/be45a4dc-5f15-11e6-8592-102d47a75b26.gif)

[테스트 페이지](http://fiddle.jshell.net/Ehhk5/2/light/)

파일 이름 사이즈 약 32kb 전후로 파일 선택이 동작하거나 무시되고 IE와 Chrome에서 똑같이 발생하는 문제이다.<br>
이런 경우 아직 해결 방안은 없다. 다만 크롬의 경우 폴더 업로드를 통해 선택하면 폴더 내부의 파일 이름이나 개수와 무관하게 처리할 수 있다.

<br><br>
**2. 파일 이름들이 특정 길이가 넘어가면 선택창 화면에 표시하지 않는다.**

`mockFile1 ~ mockFile422 까지 선택한 경우`<br>
![image](https://cloud.githubusercontent.com/assets/12269563/17544623/65ebc98a-5f13-11e6-88b9-199bfb6326a1.png)

`mockFile1 ~ mockFile423 까지 선택한 경우`<br>
![image](https://cloud.githubusercontent.com/assets/12269563/17544666/96a21bf6-5f13-11e6-8098-e27b00bc466b.png)

이 경우는 파일 이름이 선택창에 표시만 되지 않을 뿐 change등의 이벤트는 정상적으로 동작하고 파일을 확인할 수 있다.<br>
![image](https://cloud.githubusercontent.com/assets/12269563/17544774/47d61eae-5f14-11e6-97c8-861127ea02ad.png)


