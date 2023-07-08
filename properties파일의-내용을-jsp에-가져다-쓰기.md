커밋기록엔 이미 클라이언트 ID가 남아버렸지만 이제부터라도라는 느낌으로 끄적인다


<br><br><br>
oracle.property에 원하는 값을 추가

![1](https://github.com/kimsha1228/FinalProject/assets/17959854/102b2f6c-d938-4046-b2a0-c80ef436103a)

<br><br>
가져다 쓸 class가 필요하므로 생성해준다. (내부적으로 getter,setter를 이용해서 매핑하는듯함)

![4](https://github.com/kimsha1228/FinalProject/assets/17959854/dcce5d0a-e37b-4cbf-a347-395264b1ef69)

servlet-context.xml에 아래추가<br>
id가 mapProperty인 빈을 찾아서 등록하는듯하다

![2](https://github.com/kimsha1228/FinalProject/assets/17959854/5e1ce1d1-cefc-48cf-b553-65a17921c484)

root-context.xml에 아래 추가<br>
여기는 기존에 oracle.properties에서 가져다 쓴 방식이랑 비슷

![3](https://github.com/kimsha1228/FinalProject/assets/17959854/0db77ca3-f5c6-4776-b057-9f713e4534d5)

<br><br>
이제 jsp에서 원하는데로 가져다 쓸 수 있다. ${빈의 아이디.propertyName} 으로 가져다 쓰면 된다
![5](https://github.com/kimsha1228/FinalProject/assets/17959854/31cb59bb-08b5-4573-9dd3-a4dd750a5bc6)
