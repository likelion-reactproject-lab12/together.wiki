## ✨ 개인 로컬 브랜치 컨벤션

|feature|config|bug|refactor|
|:---:|:---:|:---:|:---:|
|`feature/#이슈번호`|`config/#이슈번호`|`bug/#이슈번호`|`refactor/#이슈번호`|





## ✨ How to Merge & PR [원본 링크](https://www.notion.so/How-to-merge-and-PR-1295569881c64b9ab66eea63dd30696e)

|순서|명령어|
|---|---|
|1️⃣ clone 후, 새로운 `develop`브랜치를 생성해 프로젝트 진행<br />(main 브랜치에서 진행 ❌)|`git checkout -b develop`|
|2️⃣ develop 브랜치로부터 `작업 할 브랜치`를 생성해 앞으로의 작업 진행|`git checkout -b <작업할 브랜치 명>`|
|3️⃣ PR 시, `작업한 브랜치를 commit` & `develop 브랜치로 switch`|`git commit ~`<br />`git switch develop`|
|4️⃣ develop브랜치 에서 upstream으로부터 develop브랜치 최신화 진행<br />➡️ 그 후, `작업한 브랜치`를 `develop`브랜치에 병합 (🚨충돌 해결 필요)|// in develop branch<br />`git pull upstream develop`<br />`git merge <작업한 브랜치 명>`|
|5️⃣ 병합된 develop브랜치를 개인 원격 저장소로 `push`|`git push origin develop`|
|6️⃣ `개인원격저장소`에서 `organization` 원격 저장소로 `pr`|






## ✨ PR 타이틀 컨벤션

> 프로젝트에 등록된 이슈 제목과 동일해야함
[참고링크](https://github.com/likelion-reactproject-lab12/together/pull/6#pullrequestreview-1335033659)
![image](https://user-images.githubusercontent.com/113448786/224468158-cdf13574-ff24-468c-ad21-a0b02b5b5e68.png)


## ✨ PR을 통한 코드리뷰(23.03.12 추가)

### 📍코드리뷰 =/= 도움요청(23.03.12 추가) 

- 코드리뷰와 도움요청은 같지 않다.

### 📍코드리뷰 방법(23.03.12 추가)

- PR전 화면공유로 라이브 코드리뷰
- PR과 깃헙 코드리뷰 기능을 사용
    - PR시 요청자가 할 일
        - PR시, 구체적인 질문이나 고민이 있다면 기술한다.
        - Reviewer에는 모두를 지정한다.
    - PR시 리뷰어가 할 일
        - Reviewer로 지정된 사람은 리뷰를 남긴다. 잘 모르겠거나 할 말이 없으면 그러하다고 짧게라도 코멘트를 남긴다.
        - 깃헙에서 제공하는 코드리뷰 기능을 사용한다 (아래 벨로그의 `**②-3**`, `**②-4**` 항목을 참고한다.)
            
            [[똑똑하게 PR을 통해 코드리뷰 하기](https://velog.io/@soyeon207/%EB%98%91%EB%98%91%ED%95%98%EA%B2%8C-PR%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%BD%94%EB%93%9C%EB%A6%AC%EB%B7%B0-%ED%95%98%EA%B8%B0)](https://velog.io/@soyeon207/똑똑하게-PR을-통해-코드리뷰-하기)
            

### 📍PR 후 코드수정이 필요할 때(23.03.12 추가)

- 방법1: 기존 PR close 후 코드 수정 하여 다시 PR
- 방법2: 기존 PR close 하지 않고 코드 수정 반영하기
    - 방법 2-1: ~~force를 사용하는 방법 (안정성 문제로 사용하지 않기로 함)~~
    - 방법 2-2:  ([[참고링크](https://mine-it-record.tistory.com/689)](https://mine-it-record.tistory.com/689))
        - 로컬에서 코드 수정 후 commit 추가.
        - git push origin <branch>로 원격 저장소에 push하면, 기존 PR에 커밋 이력이 하나 더 생긴다.

### 📍MERGE는 팀원 2인 이상이 approve 하면 활성화 된다.(23.03.12 추가)
- 팀원 2인 이상 approve시, 활성화된 merge PR 버튼은 PR 요청자가 누른다.


### 📍작업중 최신의 merge된 공동저장소 브랜치 내역을 반영하고자 할 때(23.03.13 추가)
- 작업중인 개인 브랜치에서, develop 개인 브랜치로 switch 한다.
- `git remote update` 로 리모트 저장소를 업데이트한다.
- `git pull upstream develop` 으로 변경사항 pull 및 conflict 발생시 해결.
- 작업중이던 개인 브랜치로 switch 한다.
- `git merge <합칠 브랜치. 이 경우 develop 브랜치>` 로 merge 및 conflict 발생시 해결.
- 참고문서([우형 기술블로그: 2. develop 변경사항을 feature로 가져오기](https://techblog.woowahan.com/2553/)) 
  - 내용이 완전히 일치하지는 않으니 그냥 참고만 해주세요.
