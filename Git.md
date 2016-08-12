# Git 명령어
## 초기화
* git init :  로컬 git repository 생성(초기화)

## 변경 내용 반영
* git add . : 변경내용 index에 반영
* git reset 파일명 : index 반영내용 취소
* git commit -m ‘comment’ : index에 반영된 변경내용 commit;

## Branch
* git branch -m master develop : master 브랜치로 develop 브랜치를 머지 후 develop 브랜치 삭제
* git branch develop : develop 브랜치 생성
* git checkout develop : develop 브랜치로 변경
* master 브랜치는 최초 commit 후 생성됨.

## 원격 Repository
* git remote -v : 로컬 git에 연결된 원격 repository 확인
* git remote add origin http://~~~ : 로컬 git에 원격 repository 연결
* git push -u origin master : 로컬 repository 내용 원격 repository에 반영

## Fetch & Merge
* git fetch dev1repo : dev1repo 원격 저장소의 최신소스 로컬로 받아옴
* get merge origin/master : origin 저장소의 master 브랜치의 내용을 현재 로컬 브랜치에 반영

## gitignore 
* git rm -r --cached .idea : .idea 폴더를 git에서 관리에서 제외 및 캐쉬 삭제

## 참조링크
* [Git 작업취소 명령어](http://ecogeo.tistory.com/276)
* [Git Commit / Push 유저 변경](http://minsone.github.io/git/why-are-my-commits-linked-to-the-wrong-user)
* [Git Push HTTP 403 오류시](http://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed)

***

# Fork한 Repository Sync 하기
## 동기화 Overview
￼
## git shell 에서 sync 하기
0. git 설치 및 remote repository fork 및 clone등은 이미 수행되어 있다는 전제하에서 그 다음 단계부터 진행
1. git shell 실행
2. 해당 프로젝트 폴더로 이동
3. 현재 branch 변경 내용 commit : git add . --> git commit -m ‘코멘트 내용 작성’
4. master branch로 이동 : git checkout master
    * 이미 master 브랜치일 경우에는 이 단계는 SKIP
5. master branch 변경 내용 commit : git add . --> git commit -m ‘코멘트 내용 작성’
6. fork한 remote repository의 최신소스 내려받음 : git fetch upstream
    * fork한 remote repository의 remote가 ‘upstream'이란 이름으로 되어 있을 경우, 위처럼 사용
    * 비밀번호를 물어볼경우, 내 github 혹은 bitbucket의 비밀번호를 입력
7. 내려받은 소스를 로컬 master 브랜치에 합침 : git merge upstream/master
8. merge한 최신소스를 내 remote repository에 합침 : git push -u origin master
        1. 내 remote repository의 remote가 ‘origin’이란 이름으로 되어 있을 경우, 위처럼 사용
9. 로컬 develop 브랜치로 이동 : git checkout develop
10. develop 브랜치 변경내용 commit : git add . —> git commit -m ‘코멘트 내용 작성’
11. develop에 master의 내용 반영 : git merge master

## eclipse 에서 sync 하기
0. git 설치 및 remote repository fork 및 clone등은 이미 수행되어 있다는 전제하에서 그 다음 단계부터 진행
    * 사전준비단계는 아래의 ‘별첨 - 사전준비사항’을 참조
1. 프로젝트 선택
2. 현재 브랜치 변경사항 commit : project 우클릭 > team > commit > 코멘트 작성 > commit 버튼 클릭
    * 주의사항 : commit and push 버튼 클릭하지 말것!!
3. master 브랜치로 이동 : project 우클릭 > team > switch to > master 선택
    * 이미 master 브랜치일 경우 이 단계는 SKIP
4. master branch 변경 내용 commit : 2와 동일
5. fork한 remote repository의 최신소스 내려받음 : project 우클릭 > team > remote > fetch from > remote repository로 ‘upstream’ 선택 > source ref : master, destination ref : upstream/master 선택 > finish
6. 내려받은 소스를 로컬 master 브랜치에 합침 : project 우클릭 > team > merge > remote tracking의 upstream/master 선택 > merge
7. merge한 최신소스를 내 remote repository에 합침 : project 우클릭 > team > push upstream > 변경내용(커밋내용) 확인 > OK
8. 로컬 develop 브랜치로 이동 : project 우클릭 > team > switch to > develop 선택
9. develop 브랜치 변경내용 commit : 2와 동일
10. develop에 master의 내용 반영 : project 우클릭 > team > merge > local의 master 선택 > merge

## 별첨 - 사전준비사항
* git 설치
* 로컬 git repository 생성하기
* github 혹은 bitbucket 가입 및 Repository 생성하기
* 타인의 remote repository 내 remote repository로 fork 하기
* 내 remote repository 로컬로 clone 하기
* 내 로컬 git에 fork한 remote repository로의 remote 추가하기
    * 명령어 : git remote add upstream ‘원격 저장소 주소'
* 내 local repository에 branch 생성하기