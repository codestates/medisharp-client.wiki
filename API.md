### `POST` ID find
> 가장 초기 메인 화면에서, 로그인 시도 시에, ID찾기 페이지로 이동해서, mobile과 가입한 이름 기준으로 ID찾음

`http://localhost:4000/users/findid` 

📥 Request 
```
fullname: fullname,
mobile: mobile,
```

📤 Response
- 200:OK
```
email: email
```
- 400
```
"해당하는 유저 정보가 없습니다. 회원가입 혹은 소셜로그인을 시도해보세요"
```
- 500: Internal Server Error
```
'err'
```

***
### `POST` PW find
> 가장 초기 메인 화면에서, 로그인 시도 시에, PW찾기 페이지로 이동해서, email 기준으로 PW 찾음

`http://localhost:4000/users/findpw` 

📥 Request 
```
email: email,
```

📤 Response
- 200:OK
```
password: password
```
- 400
```
"해당하는 유저 정보가 없습니다."
```
- 500: Internal Server Error
```
'err'
```

***
### `POST` signup
> 회원 가입 페이지

`http://localhost:4000/users/signup` 

📥 Request 
```
email: email,
fullname: fullname,
mobile: mobile,
password: password
login : basic
```

📤 Response
- 200: OK
- 401 : 
```
'해당 이메일로는 이미 가입되어 있습니다'.
```
- 500: Internal Server Error
```
'err'
```

***
### `GET` social login page
> client에서 href로 링크 이동하게 되면, get method로 소셜 로그인 실행

`http://localhost:4000/auth/kakao`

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
'err'
```

***
### `GET` social login / redirect page
> 유저가 소셜에 request token 요청하며 redirect page로 이동되며, 서버가 소셜에 token을 기반으로 인증을 요청하는 client화됨.

`http://localhost:4000/auth/kakao/callback`

📥 Request
```
try {
 axios.post => access token 받아옴
   try {
    axios.get => access token으로 소셜에서 유저 데이터 받아옴
   } catch 
}catch

```
📤 Response
- 200:OK
```
{ fullname : ,
  email : ,
  password : ,
  login : 'social'
}
```
- 500: Internal Server Error
```
'err'
```

***
### `POST` Login
> 일반회원가입을 통한 고객

`http://localhost:4000/users/login`

📥 Request
```
email: email
password: password
```
📤 Response
- 200: OK
```
JWT 활용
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
### `GET` main_status
> 로그인 후, 메인 페이지의 현재 상태를 보여준다. client에서 당일의 년,월,일, 인증으로 확인된 userId를 req로 GET요청을 하면 
calendars DB에서 당일-7~당일의 userId의 일자, time(알람), check(복용여부)를 응답으로 준다.

`http://localhost:4000/schedules/main`

📥 Request
```
today: today
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
일주일치 {일자, time(알람),check}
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
### `GET` schedules_calendar
> 달력 기준으로 유저의 복용 현황 보여주기

`http://localhost:4000/schedules/month`

📥 Request
```
month: this_month
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
all {일자, 일정이름, time(알람),check}
```

- 500: Internal Server Error
```
'err'
```

***
### `POST` medicine
> 날짜 클릭해서 알람 등록하기

`http://localhost:4000/schedules/apply`

📥 Request
```
schedule_title: schedule_title
start_date: start_date
end_date: end_date
medicine_name: medicine_name   
use_cam: use_cam   
cycle : cycle
time : time
```
📤 Response
- 200: OK
```
all {일정이름, 일자, time(알람)}
```
- 500: Internal Server Error
```
'err'
```

***
### `GET` medicine_name
> 일정 수정 페이지에서, 기등록된 약이름 받아오기

`http://localhost:4000/schedules/medicinename`

📥 Request
```
schedule_title: schedule_title
```
📤 Response
- 200: OK
```
all {약이름}
```
- 500: Internal Server Error
```
'err'
```

***
### `PUT` medicine
> 해당 일정 수정하기

`http://localhost:4000/schedules/edit`

📥 Request
```
before_schedule_title: before_schedule_title
schedule_title: schedule_title
start_date: start_date
end_date: end_date
medicine_name: medicine_name
cycle : cycle
time : time
```
📤 Response
- 200: OK
```
all {일정이름, 일자, time(알람)}
```
- 500: Internal Server Error
```
'err'
```

***
### `DELETE` schedule_all
> 해당 일정 삭제하기

`http://localhost:4000/schedules/deleteall`

📥 Request
```
schedule_title: schedule_title
```
📤 Response
- 200: OK

- 500: Internal Server Error
```
'err'
```

***
### `DELETE` scheduledate
> 클릭한 날짜/해당 일정만 삭제하기

`http://localhost:4000/schedules/deletedate`

📥 Request
```
schedule_title: schedule_title
clickdate: clickdate
```
📤 Response
- 200: OK

- 500: Internal Server Error
```
'err'
```


***
### `PUT` check
> 해당 날짜/시간의 일정을 true로 check해주기

`http://localhost:4000/schedules/check`

📥 Request
```
schedule_title: schedule_title
clickdate: clickdate
userid: JWT로 인증된 현 유저 정보
time : time
```
📤 Response
- 200: OK
```
{check :  True}
```
- 500: Internal Server Error
```
'err'
```

***
### `PUT` check_push
> 현재 push 온 일정을 true로 check해주기

`http://localhost:4000/schedules/check/push`

📥 Request
```
schedule_title: schedule_title
today: today
userid: JWT로 인증된 현 유저 정보
time : time
```
📤 Response
- 200: OK
```
{check :  True}
```
- 500: Internal Server Error
```
'err'
```

***
### `GET` mymedicine_camera
> 내가 카메라로 등록한 약 현황 보기

`http://localhost:4000/medicine/camera`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
all {약이름}
```

- 500: Internal Server Error
```
'err'
```

***
### `GET` mymedicine_write
> 내가 직접 등록한 약 현황 보기

`http://localhost:4000/medicine/write`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
```
📤 Response
- 200: OK
```
all {약이름}
```

- 500: Internal Server Error
```
'err'
```


***
### `GET` mymedicine_camera_info
> 내가 카메라로 등록한 약정보 자세하게 보기

`http://localhost:4000/medicine/camera/info`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
medicine_name: medicine_name
```
📤 Response
- 200: OK
```
all {약정보}
//open api에 요청 보내는 주체 정하기
```

- 500: Internal Server Error
```
'err'
```

***
### `GET` mymedicine_write_info
> 내가 직접 등록한 약 현황 보기

`http://localhost:4000/medicine/write/info`

📥 Request
```
users_id: 인증방식으로 세션 유지되는 users_id 인증값
medicine_name : medicine_name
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
### `POST` logout
> 로그아웃

`http://localhost:4000/users/logout` 

📥 Request 
```
redirect('/');
```

📤 Response
- 200:OK
```
email: email
```
- 400
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'err'
```

***
### `DELETE` userinfo
> 회원탈퇴

`http://localhost:4000/users/deleteuserinfo` 

📥 Request 

📤 Response
- 200:OK
```
session.destroy()
```
- 500: Internal Server Error
```
'err'
```

***
### `EDIT` userinfo
> 회원정보수정

`http://localhost:4000/users/edituserinfo` 

📥 Request 
```
password: password,
mobile : mobile
```

📤 Response
- 200:OK
```
정보수정 완료
```
- 400
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'err'
```