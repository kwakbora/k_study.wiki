# Git 초기세팅
git 설치 후 버전 확인
git --version

## 1)윈도우와 맥의 엔터방식 차이로 인한 오류 방지
git config --global core.autocrlf true

## 2) 사용자 이름, 이메일 주소 설정
git config --global user.name "(본인이름)"
git config --global user.email "(본인이메일)"

## 3) 사용자 이름, 이메일 주소 설정 확인
git config --global user.name
git config --global user.email

***

# Git 명령어
##  1) 변경사항 확인
git status

##  2) 변경사항 스테이지에 올리
git add (파일명)
git add .	//변경된 모든 파일 add

##  3) commit하기
git commit -m "(커밋 메세지)"

##  4)  commit 로그 확인하기
git log
git log --oneline 	//커밋 내역을 한줄씩 보여줌.
git log --branches	//각 브랜치의 커밋내역을 보여줌.

## 5) 수정내용 확인하기
git diff		//커밋된 내용과 아직 커밋 하지 않은 파일의 현재 어디가 다른지 알려줌

## 6) 방금 커밋한 메세지 수정하기
git commit --amend


***
# 브랜치
## 1) 브랜치 목록보기
git branch

## 2) 새 브랜치 만들기
git branch (브랜치명)

## 3) 브랜치로 이동
git checkout (브랜치명)

## 4) 브랜치 병합
git checkout (브랜치명A)			//A로 이동(보통 main)
git merge (병합할 브랜치명B)		//A에 B를 병합

## 5) 로컬저장소 브랜치 삭제
git branch -d (브랜치명)


***

# 되돌리기
## 1) 스테이징 되돌리기
git reset HEAD (파일명)

## 2) 최신 커밋 + 스테이징 되돌리기
git reset HEAD^			//최근 커밋 취소되고, 스테이징도 함께 취소됨
git reset HEAD^3		//최근 3개의 커밋 취소
git reset --soft HEAD^		//최근 커밋만 취소됨.
git reset --mixed HEAD^		//최근 커밋 + 스테이징도 취소됨(default)
git reset --hard HEAD^		//최근 커밋 + 스테이징 취소되고 파일도 삭제됨(복구 못함)

## 3) 특정 커밋으로 되돌리기
git reset (커밋해시)		//해당 해시로 커밋되고, 스테이징도 함께 취소됨(변경 내용은 그대로)
git reset --hard (커밋해시)	//해당 해시로 커밋되고, 이 전 커밋내용은 모두 삭제됨

## 4) 커밋 삭제하지 않고 되돌리기
git revert (취소할 커밋해시)	//커밋내역이 그대로 남아서 돌아갈 수 있음


***


# 원격저장소
## 1) 원격저장소 연결
git remote add origin (원격 주소)	//원격저장소(origin)를 추가하겠다고 깃에게 알려주는 것

## 2) 원격저장소 연결확인
git remote -v

## 3) 맨 처음 원격 저장소에 파일 올리기
git push -u origin main			//내 컴퓨터에 있는 내용을 원격 저장소에 처음에 한번 연결할 때

## 4) 원격 저장소에 파일 올리기
git push				//초기 연결이 끝나면 그냥 push하면 됨.
git push origin (브랜치명)		//원격저장소에 해당브랜치 푸쉬

## 5) 원격저장소 연결 해제
git remote remove origin
