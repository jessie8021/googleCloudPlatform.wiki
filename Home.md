# 1. 계정생성
* https://cloud.google.com/ 접속.
* [콘솔] 및 [콘솔로이동] 클릭.
* Google Cloud 가입.(해외결제 가능한 신용카드 필요)
![스크린샷 2021-04-26 오후 3 22 09](https://user-images.githubusercontent.com/6468203/116182213-d5bea800-a756-11eb-893e-7898c8210973.png)

# 2. 프로젝트생성
* 상단의 [My First Project] 클릭.
* 새 팝업의 우측상단, [새 프로젝트] 클릭.
* 프로젝트 이름 입력 후, [만들기] 클릭.

![스크린샷 2021-04-26 오후 3 23 35](https://user-images.githubusercontent.com/6468203/116182435-3b129900-a757-11eb-8e58-d65084c06a41.png)

# 3. 클라우드 SDK 설치
* https://cloud.google.com/sdk  접속.
* [시작하기] 클릭.
* OS에 맞는 패키지 압축을 해제.
* /Users/본인ID/google-cloud-sdk 에 위치.

![스크린샷 2021-04-26 오후 3 25 05](https://user-images.githubusercontent.com/6468203/116182786-cee46500-a757-11eb-9f7e-24cc1a628f36.png)
* 터미널에서 [$ python -V] 입력 후, 버전확인.(google cloud official은 3.x 버전)

![스크린샷 2021-04-26 오후 3 25 58](https://user-images.githubusercontent.com/6468203/116182792-d0ae2880-a757-11eb-9169-80d793feb77f.png)
* 터미널에서 [$ echo $SHELL] 입력 후, 사용 SHELL 확인.

![스크린샷 2021-04-26 오후 3 26 34](https://user-images.githubusercontent.com/6468203/116182795-d146bf00-a757-11eb-987a-a277da6f1760.png)
* 터미널에서 [$ vi ~/.bashrc] 입력 후, gcloud 경로 지정
* * / : 최상위 디렉토리
* * ~ : 홈 디렉토리
* * vi 에디터 사용법은 검색 추천

![스크린샷 2021-04-26 오후 3 27 23](https://user-images.githubusercontent.com/6468203/116182797-d1df5580-a757-11eb-84ed-1a2cdc0f2e2f.png)
* 터미널에서 [$ source ~/.bashrc] 입력하면, 변경적용. 
* 터미널에서 [$ gcloud -version] 입력 후, gcloud 작동여부 확인.

![스크린샷 2021-04-26 오후 3 28 41](https://user-images.githubusercontent.com/6468203/116182800-d277ec00-a757-11eb-9687-76b8bec0c100.png)
* 터미널에서 [$ gcloud init] 입력 후, [1] 엔터.

![스크린샷 2021-04-26 오후 3 29 45](https://user-images.githubusercontent.com/6468203/116182803-d3108280-a757-11eb-9c97-9e765612d975.png)
* 원하는 계정 번호 엔터

![스크린샷 2021-04-27 오후 1 05 55](https://user-images.githubusercontent.com/6468203/116184424-b295f780-a75a-11eb-9533-ce0eaf24087e.png)

* 브라우저에서 구글 계정으로 로그인 (자동으로 구글 로그인 화면이 뜸)

![스크린샷 2021-04-27 오후 1 05 30](https://user-images.githubusercontent.com/6468203/116184429-b45fbb00-a75a-11eb-8f59-d50db88e21cf.png)

* 연결할 프로젝트 번호 클릭.

![스크린샷 2021-04-27 오후 1 06 33](https://user-images.githubusercontent.com/6468203/116184020-ed4b6000-a759-11eb-876f-06cb657176b4.png)

# 4. 서비스 계정 키설정
* [메뉴] - [IAM관리자] - [IAM] 클릭.

![스크린샷 2021-04-27 오후 1 18 29](https://user-images.githubusercontent.com/6468203/116184782-65665580-a75b-11eb-9926-4d502d8a8910.png)

* 상단의 [추가] 클릭.
* [새 구성원] 명을 입력후, [만들기] 클릭.

![스크린샷 2021-04-27 오후 1 19 09](https://user-images.githubusercontent.com/6468203/116184788-67c8af80-a75b-11eb-8213-c1e0769ff55b.png)

* [역할선택] - [기본] - [소유자] - [저장] 클릭.
* [메뉴] - [서비스계정] - [해당키계정] 클릭.
* 상단의 [키] 클릭 후, [키추가] 클릭.

![스크린샷 2021-04-27 오후 1 20 07](https://user-images.githubusercontent.com/6468203/116184790-68614600-a75b-11eb-98ed-0e132925e19d.png)
* [JSON] - [만들기] 클릭 후, 원하는 위치에 저장.
* 터미널에서 [$ vi ~/.bashrc]입력 후, 키 경로 편집
* * export GOOGLE_APPLICATION_CREDENTIALS = [경로]

![스크린샷 2021-04-27 오후 1 20 07](https://user-images.githubusercontent.com/6468203/116185076-d9086280-a75b-11eb-94e3-1445a5e348df.png)




