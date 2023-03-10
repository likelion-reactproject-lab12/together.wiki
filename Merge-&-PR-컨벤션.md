https://github.com/likelion-reactproject-lab12/together/tree/develop

> **`clone` 후 `main` 브랜치에서 진행하는 것이 아닌 새로운 `develop` 브랜치를 생성 후 프로젝트 진행**
> 
> 
> ```bash
> git checkout -b develop
> ```
> 

> **`develop`**브랜치로부터 **작업 할 브랜치**를 생성해 앞으로의 작업을 진행
> 
> 
> ```bash
> git checkout -b <작업할 브랜치 명>
> ```
> 

> **PR** 진행 시, **작업한 브랜치**를 `**commit**`하고 `**develop`브랜치**로 `**switch`**
> 
> 
> ```bash
> git commit ~ 
> git switch develop
> ```
> 

> `**develop` 브랜치** 에서 `**upstream**`으로 부터 `**develop` 브랜치** 최신화 진행
그 후, 작업한 **브랜치**를 `**develop`브랜치**에 병합(충돌 해결 필요)
> 
> 
> ```bash
> // in develop branch
> git pull upstream develop
> 
> git merge <작업한 브랜치 명>
> ```
> 

> 병합된 `**develop`브랜치**를 개인의 원격 저장소로 `**push`**
> 
> 
> ```bash
> git push origin develop
> ```
> 

>**개인” 원격 저장소**에서 “**organization” 원격 저장소**로 **PR**
>
>**PR시 프로젝트에 등록된 이슈와 제목이 같아야합니다.** [예시](https://github.com/likelion-reactproject-lab12/together/pull/6)
>
>