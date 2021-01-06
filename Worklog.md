---
### Role 👷‍♂️ 👷‍♀️ 
* **Client** : 문상현
* **Server** : 박혜인, 송현주, 정현정   
---

### Individuals With Specific Role

<details>
<summary>:art: 문상현</summary>
<div markdown="1">

 - ![GitHub message](https://img.shields.io/badge/position-front-yellow)

 - Contributions 

     - Basic 

       - 

     - Front 

       - 

     - Back

</div>
</details>

<details>
<summary>:bulb: 박혜인</summary>
<div markdown="1">


 - ![GitHub message](https://img.shields.io/badge/position-back-green)

 - Contributions 

     - Basic 

       -

     - Front

     - Back 

       - 

</div>
</details>

<details>
<summary>:bulb: 송현주</summary>
<div markdown="1">

 - ![GitHub message](https://img.shields.io/badge/position-back-green) ![GitHub message](https://img.shields.io/badge/position-front-yellow)
 - Role : Team Leader
 - Position : Full Stack(Back-end → Front-end)
 - Language : `Python`, `JavaScript`
 - Stack :  `Flask`, `MySQL`, `Flask-SQLAlchemy`,  `Expo`, `Axios` , `JWT`
 - Deploy: `Heroku`, `S3` , `AWS`
 - Contributions 
   1. 공동작업 
    - 프로젝트 기획
    - MVC 폴더 구성 및 세팅
    - 각 단계별 리뷰및 에러 핸들링
    - API별 server / client 통신 구현
   2. server 
    - 회원관련 API 구현 및 에러 핸들링
        - OAuth 2.0 활용한 카카오 소셜로그인 구현 
        (소셜로그인 성공 후, 유저 정보 DB에 저장. JWT 인증 토큰 client 전달)
        - 회원 로그인 API 에러 핸들링
        - 회원 ID찾기 API 에러 핸들링
        - 비밀번호 찾을 시, 임시 비밀번호 메일로 전달 및 DB 수정 기능
    - 일정 등록 및 관리 API 에러 핸들링
        - 달력에 구현될 월별 복용여부 API 에러핸들링
        - 특정한 날(today/ clicked date)의 모든 일정 불러오는 API 에러핸들링
        - 촬영된 이미지 S3 upload 후, url을 DB에 저장하여 데이터 관리
    - 일정 수정 API 구현 및 에러 핸들링
        - 약 등록 & 다대다 테이블 data 등록하는 API 수정 
        (중복 데이터 저장 방지를 위한 분기 추가)
        - 기등록된 일정 client 전달 API 구현
        - 해당 일정에 등록된 약 데이터 API 구현
        - 일정 수정 API 구현
        - 각 일정에 대한 알람 수정 API 구현
    - 일정 삭제 API 구현
        - 전체 일정 삭제 API
        - 일정에서 클릭한 날짜만 삭제 API
   3. client
    - 회원관련 API 연동
    - 등록된 일정 관리 API 연동
        - home screen의 오늘의 알람 데이터 API 연동
        - calendar screen의 월별 데이터 API 연동
    - 일정 등록 추가 기능 구현 및 API 연동
        - 일정 등록 시, 촬영된 약 이미지 캐싱처리
        (server에 전달 시에, 캐싱 처리된 이미지 전달)
        - 일정 등록 API 연동
    - 일정 수정 API 연동
    - 일정 push 기능 구현
    - error alert창 추가
   4. deploy
    - server
        - heroku 서버 배포 및 에러 핸들링
    - database
        - clear DB 배포
        - 배포 DB connection 에러 헨들링
        - 실제 서버 통신 과정에서 DB transaction 관리

</div>
</details>


<details>
<summary>:bulb: 정현정</summary>
<div markdown="1">

 - ![GitHub message](https://img.shields.io/badge/position-back-green) ![GitHub message](https://img.shields.io/badge/position-front-yellow)

- Position :  Full Stack(Back-end → Front-end)
- Language : `Python`, `JavaScript`
- Stack : `Flask`, `MySQL`, `Flask-SQLAlchemy`,  `Tensorflow`, `Keras`, `Expo`, `Axios`
- Deploy: `Heroku`
- Works :
    1. 공동작업
        - 프로젝트 기획
        - DB스키마 구조 설계 및 세팅
        - MVC 폴더 구성 및 세팅
        - 단계별 배포
        - Client & Server 통신 연동
        - 코드 리뷰
    2. Server
        - 메인 페이지에 필요한 API 구현
        - 알람등록 페이지에 필요한 API 구현
        - 알람수정 페이지에 필요한 API 구현
        - 약통 및 약 정보 상세페이지에 필요한 API 구현
        - My 페이지에 필요한 API구현
    3. DeepLearning
        - Data Download & Sampling
        - Data Labeling & Augmentation
        - Image Classification Model Training
        - Model Deployment
    4. Client
        - 메인 페이지 CountTimer 구현
        - 알람등록 페이지에 필요한 기능 및 API 연동
        - 알람수정 페이지, 약통 페이지, 약 상세 페이지, Mypage에 필요한 데이터 API 연동 및 랜더링
        - 개인정보 수정, 약 삭제에 필요한 데이터 API 연동
        - 로그아웃 기능
        - Push notification 초기세팅   
</div>
</details>