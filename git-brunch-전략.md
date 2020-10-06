- git flow 설치

    ```bash
    sudo apt-get install git-flow -y
    ```

- 개발할 프로젝트에 git flow init

    ```bash
    $ git checkout -t origin/develop
    $ git checkout -t origin/master
    $ git flow init
    Which branch should be used for bringing forth production releases?
       - develop
       - master
    Branch name for production releases: [master] # 엔터
    Which branch should be used for integration of the "next release"?
       - develop
    Branch name for "next release" development: [develop] # 엔터

    How to name your supporting branch prefixes? # 엔터
    Feature branches? [feature/] # 엔터
    Release branches? [release/] # 엔터
    Hotfix branches? [hotfix/] # 엔터
    Support branches? [support/] # 엔터
    Version tag prefix? [] # 엔터
    ```
* TASK ID로 아래 명령어을 터미널에 입력해서 feature 브랜치를 생성한다.
    * TASK ID는 trello 작업 이름에서 키워드를 따서 작성

```bash
git flow feature start -F <TASK ID>
// 예시
git flow feature start -F login-front
```