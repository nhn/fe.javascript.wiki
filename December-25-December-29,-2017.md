## Weekly Magazine
* [Javascript Weekly] [Issue 367 — December 29, 2017](http://javascriptweekly.com/issues/367)
* [FrontEnd Focus] [Issue 322 — December 27, 2017](https://frontendfoc.us/issues/322)
* [Node Weekly] [Issue 220 — December 28, 2017 ](https://nodeweekly.com/issues/220)

## Weekly Pick!
> 원글 : https://medium.com/@pddivine/bitcoin-mining-under-the-hood-an-example-in-javascript-e90ad99c6713

# 비트코인 채굴이란 무엇인가?

## 소개

요즘 비트코인 채굴은 핫하지만 소프트웨어 엔지니어링 세계에서는 잘 이해하기 힘든 개념이다. 엔지니어로서는 기술적인 측면으로 접근하고 싶을 뿐이다. 그게 아직 명확하지 않은 개념일지라도 말이다. 이 글을 통해 나는 비트코인 채굴이 포인트들을 분해하고 그것이 무엇인지 설명하고 간단한 예제를 자바스크립트를 통해 전하려고 한다.


## 블럭

비트코인이나 혹은 여타 다른 암호화폐에 근간이 되는 기술은 블럭체인이라는 기술이다. 블럭은 주어진 순간에 변수들의 상태를 기록하는 암호화된 스냅샷이다. 암호 화폐에서는 주어진 순간의 모든 계좌의 잔액의 스냅샷을 의미한다.


## 블럭체인

블럭이 잔액의 암호화된 스냅샷이라면, 블럭체인은 이런 스냅샷의 연결이다. 각 스냅샷은 이전의 스냅샷으로 향한 포인터를 가지고 있어 잔액의 히스토리를 시작점까지 모두 추적할 수 있다.


## SHA256 암호화

암호화를 한다는 것은 문자열을 변조하는 것이다. 주로 보안을 목적으로 사용되며 정보를 읽지 못하게 만든다. 비트코인은 데이터를 읽지 못하게 하려고 SHA256이라는 암호화 체계를 사용한다.

```
이전: 'Patrick'

이후: ‘2aba5dd8596b2dc0a86cc0fd514986ef09f279ee4cda6416ffa2dc51f2ed047e’
```

역) 'Patrick'을 SHA256을 이용해 암호화하면 위와 같은 문자열을 얻게 된다. (암호화를 시연해 볼 수 있는 서비스의 링크가 적혀있는데 현재 서비스되지 않음)


## 블럭에서 다음 블럭으로

이어지는 다음 비트코인 블럭 즉 스냅샷을 만드려면 이전 블럭은 이전 블럭이 만들어진 이후에 발생된 트랜젝션들과 그룹화된다. 이렇게 그룹화된 정보는 sha256을 이용해 하나의 해시코드로(암호화) 만든다.

```
Grouping Before:
{
  previousBlock: ‘ca978112ca1bbdcafac231b39a23dc4da786eff8147c4e72b9807785afee48bb’,
  newTransactions: [
    ‘3e23e8160039594a33894f6564e1b1348bbd7a0088d42c4acb73eeaed59c009d’,
    ‘A3a5e715f0cc574a73c3f9bebb6bc24f32ffd5b67b387244c2c909da779a1478’,
    ‘18ac3e7343f016890c510e93f935261169d9e3f565436429830faf0934f4f8e4’
  ]
}

Grouping After:
f1bbbfae6397bdfb000c151c2a1a842a26e774354bb6d1109761e885544989b4
```

바로 이것이 하나의 블럭에서 다음으로 이어지는 방법이다. 다만 문제가 있다.. 너무 빠르다..


### 채굴의 난이도 설정

비트코인은 자산으로써 금이나 다른 귀한 금속과 같은 안정적인 가치를 지향하고 있다. 이를 위해 안정적인 가치를 제공하는 귀한 금속들의 속성을 채택했다. 이런 금속들의 속성 중 하나는 일정 기간을 두고 발견이 되며 발견하기가 쉽지가 않다는 것이다. 이점을 흉내 내기 위해 비트코인 네트워크는 블럭체인의 다음 블럭을 제일 먼저 생산하는 개인에게 매 10분마다 새로운 비트코인을 제공한다.

문제는 블럭을 암호화하는 건 매우 적은 시간이 소요된다는 것이다. 10분이 아니다. 다음 블럭을 계산해내는 속도를 늦추기 위해 비트코인은 SHA256 암호화를 수행할 뿐 아니라 특정 수의 리딩 제로(선행 0)을 사용해서 생성해야 한다.. 만약 SHA256 해시가 올바른 리딩 제로 없이 생성되면 그룹화된 블럭데이터를 조금 업데이트 한 뒤 다시 해시코드를 만들고 확인한다. 이 과정은 계속 반복하고 반복해 기준에 만족하는 해시를 찾을 때까지 반복된다.

```
Difficulty: Require one leading zero(생성되는 해쉬는 0가 한개 필요하다.)
No Good: ‘88561a75d1f047f8afa4630c43d82a9e6b08632117f90a8f18091963c9f9ee0b’
Good: ‘098057fbf586fd939a034da9b1175b2f06cb2b261c4879246688647d699ddde8’
```

평균적으로 블럭이 너무 빨리 발견되면 비트코인 네트워크는 난이도 조절을 위해 추가해야 하는 리딩 제로의 개수를 증가시킨다.

```js
Example to hash:
{
  last_name: ‘Divine’,
  first_name: ‘Patrick’,
  count: 0,
}

Difficulty 0 (Found on 1st Attempt):
88561a75d1f047f8afa4630c43d82a9e6b08632117f90a8f18091963c9f9ee0b
Difficulty 1 (Found on 33rd Attempt):
098057fbf586fd939a034da9b1175b2f06cb2b261c4879246688647d699ddde8
Difficulty 2 (Found on 231st Attempt):
00ebad5f73665c99422bd4fd160675090fcfa845b59aa04cb13de8c03c8da988
```

위의 코드는 주어진 리딩 제로 갯수에 맞는 해시코드를 찾기위해 수백번의 연산까지 한 뒤에 찾은 정확한 해쉬 코드들이다. 리딩 제로가 더 필요하게 되면 난이도는 더 올라가게 된다. 해시코드를 찾는 과정은 다소 랜덤하다. 이런 과정을 "채굴"이라고 부른다.


## 블럭을 찾은 후에..

가용한 블럭을 찾게 되면, 시스템에 전달하게 되고 그것을 받아 받은 사람은 해시를 찾은 사람의 조건을 이용해 직접 만들어 쉽게 검증할 수 있게 된다. 이런 검증이 완료되면 찾은 사람은 비트코인을 그 보상으로 획득한다.

Try It Yourself!

브라우저를 이용해 해시를 만드는 코드는 [여기](https://jsfiddle.net/pddivine/6t4kmqcu/1/)에서 확인할 수 있다.


### 자료

-   <http://www.bitcoinblockhalf.com/>
-   <https://www.reddit.com/r/Bitcoin/comments/18q2jx/eli5_bitcoin_mining_xpost_in_eli5/>