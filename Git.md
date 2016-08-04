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