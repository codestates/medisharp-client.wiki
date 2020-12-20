***
## 회원 관련 API


***
### `POST` Signup   
> 회원 가입 페이지   

`http://localhost:4000/users/signup`    

📥 Request    
```
full_name: full_name,
email: email,
password: password,
mobile: mobile,
login : 'basic'
```

📤 Response   
- 200: OK   
- 409: fail     
```
'Already a Registered User.'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

### `GET` Email Check    
> 회원 가입시 이메일 중복 여부 확인  

`http://localhost:4000/users/email`    

📥 Request    
```   
email: email
```

📤 Response   
- 200: OK   
```
'사용 가능한 이메일입니다.'  
```
- 201: fail  
```
'이미 가입되어있는 이메일입니다. 혹시 비밀번호를 잊으셨나요?'   
```
- 400: fail  
```
'이미 가입되어있는 이메일입니다. 혹시 비밀번호를 잊으셨나요?'   
```
- 500: Internal Server Error   
```
'Some Internal Server Error occurred.'
```

### `GET` Find ID    
> 앱의 첫 화면에서 로그인을 시도하다가 ID를 잊었을 때, ID찾기 페이지로 이동해서 mobile과 full_name으로 ID를 찾는다.   

`http://localhost:4000/users/email`    

📥 Request    
```   
full_name: full_name,   
mobile: mobile
```

📤 Response   
- 200: OK   
```
email: email   
```
- 201: fail   
```
'Unvaild Info. Try to Sign up or Social Login.'
```
- 404: fail   
```
'Unvaild Info. Try to Sign up or Social Login.'
```
- 500: Internal Server Error   
```
'Some Internal Server Error occurred.'
```

***
### `GET` Find User     
> 앱의 첫 화면에서 로그인을 시도하다가 비밀번호를 잊었을 때, 비밀번호 찾기 페이지로 이동해서 email을 기준으로 사용자의 user_id를 찾고, 임시 비밀번호를 보내준다.   

`http://localhost:4000/users/id`    

📥 Request    
```
email: email
```

📤 Response   
- 200: OK
```
id: 해당 email을 가진 user의 id,
password: 해당 user의 password
```
- 400: fail   
```
'Unvaild Info. Try to Sign up or Social Login'
```
- 500: Internal Server Error   
```
'Some Internal Server Error occurred.',
```

***
### `PATCH` Edit Temp PW      
> 임시 비밀번호를 보냄과 동시에 users DB에서 비밀번호 수정해주기   

`http://localhost:4000/users/password`    

📥 Request    
```
id: user_id,   
password: (변경할)password

```

📤 Response   
- 200: OK   
- 400: fail
```
'fail to change password.'
```
- 500: Internal Server Error   
```
'Some Internal Server Error occurred.'
```


***
### `GET` Go Social Login Page
> client에서 href로 링크 이동하게 되면, get method로 소셜 로그인 실행

`http://localhost:5000/auth/kakao`

📥 Request
```
```
📤 Response
- 200:OK
```
const kakaoAuthUrl =
      'https://kakao.com/login/oauth/authorize?client_id=' +
      kakao.clientID +
      '&redirect_uri=' +
      kakao.redirectUri;

    res.redirect(kakaoAuthUrl)
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `GET` Social Login / Redirect Page
> 유저가 소셜에 request token 요청하며 redirect page로 이동되며, 서버가 소셜에 token을 기반으로 인증을 요청하는 client화됨.

`http://localhost:5000/auth/kakao/callback`

📥 Request
```
code = request.args.get("code")
//request_token 받기

requests.get 
("https://kauth.kakao.com/oauth/token?grant_type=authorization_code&client_id={client_id}&redirect_uri={redirect_uri}&code={code}")
//해당 과정으로 access_token 받음

profile_request = requests.get(
                    "https://kapi.kakao.com/v2/user/me", headers={"Authorization" : f"Bearer {access_token}"},
                )
//카카오에 유저의 정보 받아오기

```
📤 Response
- 200: OK (회원가입 진행)
```
'status': 'success',
'message': '회원가입 되었습니다.',
'Authorization': token

```
- 201: OK (기존 가입 고객 로그인 진행)
```
'status': 'already signin',
'message': '이미 가입된 회원입니다.',
'Authorization': token
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `POST` Login
> 일반회원가입을 통한 고객

`http://localhost:4000/users/login`

📥 Request
```
email: email,
password: password
```
📤 Response
- 200: OK
```
Authorization: 발급한 token
```
- 201: fail
```
'unvalid user password'
```
or
```
'unvalid user email'
```
- 401: Unauthorized
```
'unvalid user'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `PATCH` User Info
> 회원정보수정

`http://localhost:4000/users/id` 

📥 Request 
```
id : token으로 등록된 user id
```

📤 Response
- 200: OK
```
mobile : 수정한 mobile,
full_name : 수정한 full_name
```
- 400: Fail
```
'Fail To Change Your Data.'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `GET` User Info
> 회원정보가져오기

`http://localhost:4000/users` 

📥 Request 
```
id : user_id(token)
```

📤 Response
- 200: OK
```
email
full_name
```
- 400: Fail
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `POST` Logout
> 로그아웃

`http://localhost:4000/users/logout` 

📥 Request 
```
id : user id(token)
```

📤 Response
- 200: OK
```
redirect : ('/')
```
- 400
```
'You Are Currently Not Logined.'
```
- 500: Internal Server Error
```
''Some Internal Server Error occurred.'
```

***
### `DELETE` User Info
> 회원탈퇴

`http://localhost:4000/users/signout` 

📥 Request 
```
id : user id(token)
```
📤 Response
- 200: OK
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```


***
## 회원 관련 API

***
### `GET` Get Today Checked   
> main_status page에 들어가자마자 GET 요청을 보내어 <관리 메세지(ex. 어제는 총 6알 중 6알을 복용하셨군요)>를    
계산하기 위해 일주일간 등록된 모든 알람의 check(bool) 값 데이터를 응답해주는 API이다.    

`http://localhost:5000/schedules-dates/check/today`   

📥 Request
```
start_day: moment().subtract(8, 'd').format('YYYY-MM-DD'),
end_day: moment().subtract(1, 'd').format('YYYY-MM-DD'),
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response   
- 200: OK   
```
일주일치 
{
    "status": "OK",
    "message": "Successfully get today checked.",
    "results": [
        {
            "check": true
        },
        {
            "check": true
        }
    ]
}
```
- 401: Unauthorized   
```
'unvalid user'   
```
- 500: Internal Server Error
```
'err'
```

***
### `GET` Get Alarms List   
> 달력 기준으로 유저의 복용 현황 보여주기   
> 메인 페이지에서 오늘의 알람 리스트 보여주기 / 캘린더 페이지에서 클릭한 날짜 알람리스트 보여주기

`http://localhost:5000/schedules-dates/schedules-commons/alarm?date`   

📥 Request   
```
date: YYYY-MM-DD (default 오늘날짜) / 이벤트 실행 시에, 날짜가 클릭한 날짜로 바뀌고 해당 API 실행
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response   
- 200: OK   
```
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "results": [
        {
            "title": "비타민",
            "cycle": 1,
            "memo": "아침마다",
            "schedules_common_id": 2,
            "time": "22:00",
            "check": false
        },
        {
            "title": "처방받은 관절약",
            "cycle": 2,
            "memo": "자기 전에 꼭 먹어",
            "schedules_common_id": 5,
            "time": "23:30",
            "check": false
        }
    ]
}
```
- 401: Unauthorized
```
{
        "status": "fail",
        "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `GET` Get Monthly Checked   
> calendar page에 들어가자마자 GET 요청을 보내어 복용현황을 보내주어 달력에 색으로 표시해주기 위해 해당 월에 등록된 모든 알람의    check(bool) 값 데이터를 응답해주는 API이다.(default는 당월)   

`http://localhost:5000/schedules-dates/check/month`   

📥 Request
Request headers에 'Authorization': token화된 user의 id
```
start_day = 'YYYY-MM(보고싶은 달)-DD'
end_day = 'YYYY-MM(보고싶은 달의 다음 달)-DD'
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "results": [
        {
            "alarmdate": "01", 
            "time": "08:30",
            "check": true
        },
        {
            "alarmdate": "03",
            "time": "08:30",
            "check": true
        },
        {
            "alarmdate": "05",
            "time": "08:30",
            "check": false
        },
        {
            "alarmdate": "07",
            "time": "08:30",
            "check": false
        }
    ]
}

```
- 401: Unauthorized
```
{
        "status": "fail",
        "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```
1. 클라에서 오늘 날짜를 보내줌   
2. 서버에서는 오늘 날짜에서 YY-MM + user_id(session) /    
    schedules_date DB 탐색해서 {[{date : int ,time: str , check : bool},{date : 02, time : 14:00 , check:F},   
                   {date:02 , time: 10:00 , check:T},....]}   
3. 서버에서 date오름차순 정렬 후 time 오름차순 정렬  
4. 정렬된 최종 데이터 응답
 
***
## 알람 등록 관련된 API
client에서는 전반적으로 
```
axios(post, Post Medicine api) 
.then( axios(post, post Post Schedules Common api)
  .then( axios(post, Post Schedules Date api)    
    .then( axios(post, Post Schedules_common_medicine api)
```
이렇게 적절한 id와 데이터값을 함께 전달하면서 API를 연속으로 호출해야합니다. 

### `POST` Post Medicine
> 알람등록 시에, 여러 개의 약 정보가 배열형태로 주어졌을 때 각 약 정보를 DB에 등록

`http://localhost:4000/medicines`

📥 Request
usersid : 세션으로 인증받은 usersid 와 함께 
```
{
  "medicine": [
    {"name": "타이레놀", 
      "title": "머리 아플 때 먹어",
      "image_dir": "https://s3.amazonaws.com/bucketname/foldername/image1.jpg",
      "effect": "두통",
      "capacity": "성인2알",
      "validity": "개봉 후 2년",
      "camera": false
    }, 
    {"name": "이가탄", 
      "title": "이 아플 때 먹어",
      "image_dir": "https://s3.amazonaws.com/bucketname/foldername/image2.jpg",
      "effect": "치통",
      "capacity": "성인1알",
      "validity": "개봉 후 2년",
      "camera": true
    }
  ]
}

```
📤 Response
- 200: OK
```
{
    'status': 'OK',
    'message': 'Successfully get monthly checked.',
    'medicine_id' : [medicine_id1, medicine_id2, ...] (medicines 테이블에 insert된 data들의 id)

}
ex) 
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "medicine_id": [
        30,
        31
    ]
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```
***
### `POST` Post Schedules Common
> 일정정보(통합) 등록하기

`http://localhost:4000/schedules-commons`

📥 Request
```
title
memo
startdate
enddate
cycle
time(schedules_date DB에 전달)

ex) 
{
  "schedules_common": 
    {"title": "처방받은 관절약", 
      "memo": "자기 전에 꼭 먹어",
      "startdate": "2020-12-01",
      "enddate": "2020-12-15",
      "cycle": 2,
      "time": "23:30:00"
    }
}
```
📤 Response
- 200: OK
```
schedules_common id : id
time(schedules_date DB에 전달)
ex) 
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "results": {
        "new_schedules_common_id": 10,
        "time": "23:30:00",
        "startdate" : "2020-12-16",
        "enddate" : "2020-12-30",
        "cycle" : 3
    }
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```


***
### `POST` Post Schedules Date
> 일정정보(통합)기반으로 날짜/주기 계산해서 각 일자별 일정 등록하기

`http://localhost:4000/schedules-commons/schedules-dates`

📥 Request
```
medicines_id
schedules_common_id
time
ex) 
{
  "schedules_common":
    {
      "medicines_id": [1, 2, 3],
      "schedules_common_id": 7, 
      "time": "20:30:00",
      "startdate" : "2020-12-16",
      "enddate" : "2020-12-30",
      "cycle" : 3
    }
}
```
flow1 - schedules_common_id 를 가지고 schedules_common 테이블에서 startdate, enddate, cycle을 가져옴  
flow2 - 주기계산(Date로 형변환 -> 주기 계산 -> schedules_date 테이블에 insert  
flow3 - medicine_id와 schedules_common_id를 응답  

📤 Response
- 200: OK
```
medicine_id
schedules_common_id
ex) 
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "results": {
        "medicine_id": [1, 2, 3],
        "schedules_common_id": 7
    }
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `POST` Post Schedules_common_medicine
> 위의 과정에서 전달된 id 값을 바탕으로 N:N 테이블에 id 값 저장

`http://localhost:4000/medicines/schedules-medicines`

📥 Request
```
schedules_common_id : schedules_common_id
medicine_id : medicine_id

ex)
{
  "schedules_common_medicines":
  {
    "schedules_common_id": 1,
    "medicine_id": [1, 2, 3]
  }
}

```
📤 Response
- 200: OK
``` 
{
    "status": 'OK',
    "message": 'Successfully post schedules_common_id, medicines_id in schedules_medicines table.',
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `POST` Post Users_medicine
> 위의 과정에서 전달된 id 값을 바탕으로 N:N 테이블에 id 값 저장

`http://localhost:4000/medicines/users-medicines`

📥 Request
```
user_id : 토큰으로 인증된 연재 유저정보
medicine_id : medicine_id

ex)
{
  "medicines":
  {
    "medicine_id": [1, 2, 3]
  }
}

```
📤 Response
- 200: OK
``` 
{
    "status": 'OK',
    "message": 'Successfully post schedules_common_id, medicines_id in schedules_medicines table.',
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

###클릭한 날짜의 수정 페이지 구현하기

***
### `GET` Search schedule_common Alarm to Edit/Delete
> 특정한 날짜의 일정을 클릭했을 경우, 해당일정 정보값 받아오기   
> push check 페이지에서 schedule_common id 서치하는 통신에서 재사용

`http://localhost:5000/schedules-commons`

📥 Request
```
title
schedules_common_id
check
time
cycle
memo

```
📤 Response
- 200: OK
```
"results": [
        {
            "schedules_common_id": "5",
            "title": "소화제",
            "startdate": "2020-12-01",
            "enddate": "2020-12-20",
            "cycle": "1",
            "memo": "아침마다",
            "time": "22:00",
            "check": "false"
        }
    ]
```
- 500: Internal Server Error
```
'err'
```

***
### `GET` Get Clicked Day Medicine
> 특정한 날짜의 일정을 클릭했을 경우, 해당날짜/일정의 기등록된 약 정보

`http://localhost:5000/medicines?schedules_common_id`

📥 Request
```
schedules_common_id : id

```
📤 Response
- 200: OK
  
```
medicine name 
```
- 500: Internal Server Error
```
'err'
```

***
### `DELETE` Delete Whole Cycle of schedule_common Alarms
> 해당 일정 전체 삭제하기
1) schedule_common id 해당 데이터를 기준으로, schedules_date DB 삭제
2) schedule_common id 해당 데이터를 기준으로, schedules_common DB 삭제

`http://localhost:4000/schedules-commons/schedules_dates`

📥 Request
```
schedules_common_id: id
```
📤 Response
- 200: OK   
```
{
    "status": "OK",
    "message": "Successfully delete all schedules common and date."
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `DELETE` Delete just Clicked Alarm
> 클릭한 날짜/해당 일정만 삭제하기

`http://localhost:4000/schedules-commons/schedules_dates`

📥 Request
```
schedules_common_id: id
date: '사용자가 클릭한 날짜'
uesr_id
```
📤 Response
- 200: OK
```
{
     'status': 'OK',
     'message': 'Successfully delete clicked schedules date.',
 }
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```


***
### `PATCH` check
> 약 복용 여부 체크 박스 상태 변경을 위한 API. 해당 날짜/시간의 알람 check을 true->false or false->true로 상태변경 해주면 됨. 
> push를 통한 check 값 수정시에도 이 API를 동일하게 사용하면 됨.

`http://localhost:4000/schedules_dates/check`

📥 Request
```
schedule_common id: id
clickdate: '사용자가 클릭한 날짜'
uesr_id
ex) 
{
  "schedules_common": 
    {"schedules_common_id": 1, 
      "clickdate": '2020-12-12',
    }
}
```
📤 Response   
조건문으로 현check값의 반대값으로 변경시켜주면 됨.   
`check? false:true`   
- 200: OK
```
{
    "status": "OK",
    "message": "Successfully Convert check False to True or True to False.",
    "results": {
        "check": true[상태 변경된 check bool값]
    }
} 
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```


***
### `GET` Get My Medicines
> 내가 등록한 약 현황 보기

`http://localhost:4000/medicines`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
약 이름이 중복된 경우가 있기 때문에 약 id값도 함께 응답해줍니다.
```
{
    "status": "OK",
    "message": "Successfully get my medicines.",
    "ressults": [
        {
            "id": 1,
            "name": "오메가정",
            "camera": false,
            "image_dir": 'https://medisharp.s3.ap-northeast-2.amazonaws.com//4444444-DCC1-451F-B331-458580722917.jpg_L'

        },
        {
            "id": 2,
            "name": "타이레놀정500밀리그람",
            "camera": true,
            "image_dir": 'https://medisharp.s3.ap-northeast-2.amazonaws.com//5555555-DCC1-451F-B331-458580722917.jpg_L'
        }
    ]
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```
*** 
### `GET` Get My Medicine Info
> 현재(2020/12/14)API 문서에 있는 Get My Medicine_camera_info와 Get My Medicine_write_info를 하나의 uri에서 코드분기를 통해 구현해 준 것입니다.
> camera의 true/false에 따라 service 의 get_my_medicines_info 코드 분기가 이루어집니다.이 API를 사용하면 아래의 Get My Medicine_camera_info와 Get My Medicine_write_info API는 따로 구현하지 않아도 됩니다. 

`http://localhost:4000/medicines/name`

📥 Request
```
id: 약 ID
camera : true or false
name: 약 이름
```
📤 Response
> camera가 false인 경우 image_dir, title, camera, validity, capacity, effect정보를 Medicines DB에서 가져옵니다. 
- 200: OK
camera는 이미 client가 알고있기때문에 따로 응답해주지 않습니다. 
```
{
    "status": "OK",
    "message": "Successfully get my medicines.",
    "results": [
        {
            "title": "혈액순환에 좋음!",
            "image_dir": "https://s3.amazonaws.com/bucketname/foldername/image1.jpg",
            "effect": "혈액순환",
            "capacity": "매일 3알",
            "validity": "개봉 후 1년"
        }
    ]
}
```
> camera가 true인 경우 image_dir, title, camera값은 Medicines DB에서, 나머지 validity, capacity, effect정보는 openAPI를 통해 가져옵니다. 
- 200: OK
camera는 이미 client가 알고있기때문에 따로 응답해주지 않습니다. 
```
{
    "status": "OK",
    "message": "Successfully get my medicines.",
    "results": [
        {
            "title": "머리 아플 때 먹어",
            "image_dir": "https://s3.amazonaws.com/bucketname/foldername/image2.jpg",
            "name": "타이레놀정500밀리그람(아세트아미노펜)(수출명:TylenolExtraStrengthCaplets)",
            "validity": "제조일로부터 36 개월",
            "effect": [
                "1. 주효능·효과",
                "감기로 인한 발열 및 동통(통증), 두통, 신경통, 근육통, 월경통, 염좌통(삔 통증)",
                "2. 다음 질환에도 사용할 수 있다.",
                "치통, 관절통, 류마티양 동통(통증)"
            ],
            "capacity": [
                "만 12세 이상 소아 및 성인:",
                "1회 1~2정씩 1일 3-4회 (4-6시간 마다) 필요시 복용한다.",
                "1일 최대 4그램 (8정)을 초과하여 복용하지 않는다.",
                "이 약은 가능한 최단기간동안 최소 유효용량으로 복용한다."
            ]
        }
    ]
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```



***
### `GET` Get My Medicine_camera_info
> 내가 카메라로 등록한 약정보 자세하게 보기
> 클라이언트에서 {약이름 , 카메라 인식여부 값} 해당 데이터를 가지고 있다가,   
서버로 보내줄 약의 카메라 인식여부가 True인경우 해당 API

`http://localhost:4000/medicines/name`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
camera : true
name: 약 이름
```
📤 Response
- 200: OK
```
all {약정보}
-> open api
```

- 500: Internal Server Error
```
'err'
```

***
### `GET` Get My Medicine_write_info
> 내가 직접 등록한 약 현황 보기   
> 클라이언트에서 {약이름 , 카메라 인식여부 값} 해당 데이터를 가지고 있다가,   
서버로 보내줄 약의 카메라 인식여부가 False인 경우 해당 API

`http://localhost:4000/medicines/name`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
camera : false
name: 약 이름
```
📤 Response
- 200: OK
```
all {약정보}
```

- 500: Internal Server Error
```
'err'
```

***
### `DELETE` Delete My Medicine
> 특정 약 삭제하기

`http://localhost:4000/medicines`

📥 Request
```
(params로 전달)
id: 약 id
```
📤 Response
- 200: OK
```
{
    "status": "OK",
    "message": "Successfully delete this medicines."
}
```

- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```
***
### `PATCH` Edit My Medicine
> 직접등록한 약에 대한 정보 수정하기
* 사진도 새로 등록 가능 즉 client에서의 flow는
사진 찍고-> 예측단계를 거치지 않고 ->체크화면(해당 사진으로 수정하시겟습니까?) 했을때 S3 업로드 후(Upload Medicine API), 링크 받아오기 -> 수정페이지에서 나머지 수정하고 S3 업로드 주소 저장하기-> 수정완료 누르면 -> 그때 Edit My Medicine API 실행* 

`http://localhost:4000/medicines`

📥 Request
usersid : 세션으로 인증받은 usersid 와 함께 
```
{
    "medicine":
    {
        "id": 1,
        "name": "2수정오메가정",
        "title": null,
        "image_dir": "https://edit.jpg",
        "effect": "2수정효과",
        "capacity": "수정복용",
        "validity": "수정유효" 
    }
}

```
📤 Response
- 200: OK
```
{
    "status": "OK",
    "message": "Successfully Edit My Medicines.",
    "results": 수정된 약의 id
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `POST` Upload Medicine to S3
> 알람등록 전에, 약 이미지를 S3에 업로드 한 후, 링크를 응답받는다

`http://localhost:4000/medicines/upload`

📥 Request
```
headers: {
          'Authorization': token
          'content-type': 'multipart/form-data',
        },
form_data.append('image', {
      name: '약이름',
      type: 'image/jpeg',
      uri: this.state.photo,
    });
```
📤 Response
- 200: OK
```
{
    'status': 'OK',
    'message': 'Successfully upload to S3',
    'img_s3_link' : 'S3에 저장된 이미지 링크주소'

}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```
***
### `POST` Predict Medicine Name
> 사용자가 촬영한 후 최종 선택(체크 버튼)을 누른 이미지가 서버로 전송되고, 해당 이미지를 cnn모델을 통해 약 이름을 예측하여 이를 응답한다. 

`http://localhost:4000/medicines/image`

📥 Request
```
fileName = this.state.photo.split('Camera')[1] //촬영한 사진의 URI 파싱부분
headers: {
          'Authorization': token
          'content-type': 'multipart/form-data',
        },
form_data.append('image', {
      name: fileName,
      type: 'image/jpeg',
      uri: this.state.photo,
    });
```
📤 Response
- 200: OK
```
{
    'status': 'OK',
    'message': 'Successfully predict image class',
    'prediction' : 예측한 약 이름
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `PATCH` Edit Schedules Common
> 일정정보(통합) 수정하기

`http://localhost:4000/schedules-commons`

📥 Request
```
schedules_common_id
title
memo
startdate
enddate
cycle
time(schedules_date DB에 전달)

ex) 
{
  "schedules_common": 
    { "schedules_common_id" : 1,
      "title": "처방받은 관절약", 
      "memo": "자기 전에 꼭 먹어",
      "startdate": "2020-12-01",
      "enddate": "2020-12-15",
      "cycle": 2,
      "time": "23:30:00"
    }
}
```
📤 Response
- 200: OK
```
time(schedules_date DB에 전달)
ex) 
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
    "results": {
        "time": "23:30:00"
    }
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
### `PATCH` Edit Schedules Date
> 일정정보(통합)기반으로 날짜/주기 계산해서 각 일자별 일정 수정하기

`http://localhost:4000/schedules-commons/schedules-dates`

📥 Request
```
schedules_common_id
cycle
time
```
flow1 - schedules_common_id 를 가지고 schedules_common 테이블에서 startdate, enddate, cycle을 가져옴  
flow2 - 주기계산(Date로 형변환 -> 주기 계산 -> schedules_date 테이블에 insert  
flow3 - medicine_id와 schedules_common_id를 응답  

📤 Response
- 200: OK
```
schedules_common_id
ex) 
{
    "status": "OK",
    "message": "Successfully get monthly checked.",
}
```
- 401: Unauthorized
```
{
     "status": "fail",
     "message": "Provide a valid auth token.",
}
```
- 500: Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Some Internal Server Error occurred."
}
```

***
제외한 API들 우선 하단에 정리해둘게요! 나중에 필요할지도 모르니

***
### `GET` Get Clicked Day Checked/Time
> 특정한 날짜의 일정을 클릭했을 경우, 해당날짜/일정의 check값과 time값

`http://localhost:4000/schedules-dates/{schedules_common_id}`

📥 Request
```
schedules_common_id : id
date : 클릭한 날짜
users_id : 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
check
time
```
- 500: Internal Server Error
```
'err'
```