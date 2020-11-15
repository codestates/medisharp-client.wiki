### Team rules 📝 
#### 1️⃣　Commit Message Rule
1. Title : **#issue number/:art:(client) or :bulb: (server)/이슈명/commit 제목(완료한 기능에 대해 자세하게)**   
2. Body : **완료한 job + if 에러 발생 시 에러 내용(없으면 작성하지 않습니다)**   
3. Sample_commit message

    > #1/:art:/issue practice/이슈 작성 연습  
    >   
    > job 1 - 이슈 작성 완료  
 
#### 2️⃣　Branch Rule(기존 작성)
1. Branch name : sprint-number/issue-이슈번호
ex) sprint-1/issue-1
      - 참고1: https://velog.io/@jinuku/Git-%ED%98%91%EC%97%85-%EA%B0%80%EC%9D%B4%EB%93%9C
      - 참고2: https://hyeran-story.tistory.com/99

#### 2️⃣　Branch Making Rule(참고자료 반영안)
1. Feature : **feature/#issue number/issue title**　 ➡️　하위에는 픽스 브랜치만 생성 가능
2. Fix : **fix/#issue number/내용**　 ➡️　버그 수정 후 해당 상위 브랜치에 병합
3. Release : **release/내용**　 ➡️　하위에는 픽스 브랜치만 생성 가능   
4. Sample_branch making

    > feature/#1/issue practice  
    >   
    > fix/#1/babel 에러 수정
    >   
    > release/연습용 이슈 배포

 
#### 3️⃣　PR Form & Rule
###### PR Form
1. Title : **[Client or Server]/#issue number/내용**   
2. Body : **내용/논의사항**   
3. Sample_commit message

    > [Client]/#1/연습용 이슈 작성  
    >   
    > job 1 - 이슈 작성 완료  

###### PR Rule
1. 리뷰어 모든 팀원으로 할당
2. req/res 예시 PR 메세지에 남기고, 담당자가 API 수정
3. 모든 팀원 리뷰 완료 시 merge 진행
4. 적어도 한 명이서 통신확인 한 이후에 merge 하기   
5. 마지막 리뷰어가 merge하기


#### 4️⃣　Issue Template
    ### ISSUE
    - Group:  `client`, `server`, `sr`
    - Type: `bug`, `feature`, `delete` 
    - Detail: fix actions from client redux
    
    ### TODO
    1. [ ] Job1
    2. [ ] Job2
    3. [ ] Job3
    
    ### Estimated time
    ###### `0.5h`, `1h`, `1.5h`, `2h`, `2.5h`, `3h`

### 5️⃣　Labels
- Estimated time: `E: 1h`
- Group : `client`, `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`

### 6️⃣　Code Style
   1.  변수 이름 : lowerCamelCase
   2.  파일, 생성자 이름 : PascalCase
   3.  디자인 패턴 : MVC 패턴
   4.  lint : eslint
   -> prettier 기준 / formatOnSave : true로 설정하기
    prettier 설정(setting.json)

 ```
    {
  "terminal.integrated.inheritEnv": false,
  "workbench.activityBar.visible": true,
  "workbench.preferredDarkColorTheme": "Default High Contrast",
  "workbench.colorTheme": "Material Theme Darker High Contrast",
  "prettier.singleQuote": true, // 따옴표 고정
  "prettier.semi": true, // 코드 끝에 ; 설정
  "prettier.useTabs": false, // Tap 사용여부
  "prettier.tabWidth": 2, // Tap 크기
  "prettier.trailingComma": "all", // 객체 끝 부분에도 Comma 추가
  "prettier.printWidth": 100,
  "window.zoomLevel": -1,
  "editor.formatOnSave": true,
  "launch": {
    "prettier.printWidth": 100
  }, // 줄 당 max length
  "editor.tokenColorCustomizations": {
    "comments": "#ffc2c2"
  },
  "editor.tabSize": 2,
  "javascript.preferences.quoteStyle": "single",
  "typescript.preferences.quoteStyle": "single",
  "editor.codeActionsOnSave": null
}
```