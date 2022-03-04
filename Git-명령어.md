### 1. git에 작업 push하기

`git add .` -> `git commit -m "커밋메세지"` -> `git push 원격저장소명 현재브랜치명`

* ex


`git add .` -> `git commit -m "대시보드 추가"` -> `git push origin olive`

* ex2(타 브랜치에 push하는게 아닐경우 간단한 버전)


`git add .` -> `git commit -m "대시보드 추가"` -> `git push`

### 2. git 작업 가져오기

`git pull 원격저장소명 가져올브랜치명`
* ex


`git pull origin olive`

### 3. git 상태 확인하기
`git status`

### 4. git 브랜치 확인하기
`git branch -v`

### 5. git log 확인하기
`git log --oneline --graph`
또는
`vscode 확장탭에서 git graph 설치`
