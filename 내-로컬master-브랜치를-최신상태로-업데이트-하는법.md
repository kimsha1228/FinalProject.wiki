자신의 브랜치에서 작업하던 내용을 미리 저장하고 commit해놓자
<br><br>


일단 pull을 해서 원격 저장소의 최신상태를 가져온다

![20230630_231826](https://github.com/kimsha1228/FinalProject/assets/17959854/0d81e2c4-04a8-486d-8370-fa9d5f40aa09)

원격 저장소의 master 브랜치가 업데이트 되어있는 상태다
![20230630_231626](https://github.com/kimsha1228/FinalProject/assets/17959854/fdea1050-c248-4d0c-b8ee-52cbb6d64806)


로컬master 브랜치를 checkout한다 (더블클릭 해도 됨)<br>
![20230630_232028](https://github.com/kimsha1228/FinalProject/assets/17959854/cc258fe6-0851-49a4-a320-356fcb1bd9d6)


로컬master 브랜치 우클릭 -> rebase


![20230630_232328](https://github.com/kimsha1228/FinalProject/assets/17959854/b66ff9e8-e090-4006-9f5f-06d4068a487a)

원격저장소인 origin/master를 선택하고 rebase 클릭


![20230630_232433](https://github.com/kimsha1228/FinalProject/assets/17959854/669fbf9a-23b3-4433-a934-30b940d6afd6)


결과:<br>

![20230630_232525](https://github.com/kimsha1228/FinalProject/assets/17959854/83fb107c-e1d1-4967-a620-26538d6a5fb0)

origin/master와 로컬master가 같아졌다 (최신상태)