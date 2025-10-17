# Git 초기세팅
git 설치 후 버전 확
''
git --version
''

## 1)윈도우와 맥의 엔터방식 차이로 인한 오류 방지
''
git config --global core.autocrlf true
''

## 2) 사용자 이름, 이메일 주소 설정
''
git config --global user.name "(본인이름)"
git config --global user.email "(본인이메일)"
''

## 3) 사용자 이름, 이메일 주소 설정 확인
''
git config --global user.name
git config --global user.email
''

# Git 명령어
##  1) 변경사항 확인
''
git status
''

##  2) 변경사항 스테이지에 올리
''
git add (파일명)
git add .	//변경된 모든 파일 add
''

##  3) commit하기
''
git commit -m "(커밋 메세지)"
''

##  4)  commit 로그 확인하기
''
git log
git log --oneline 	//커밋 내역을 한줄씩 보여줌.
git log --branches	//각 브랜치의 커밋내역을 보여줌.
''

## 5) 수정내용 확인하기
''
git diff		//커밋된 내용과 아직 커밋 하지 않은 파일의 현재 어디가 다른지 알려줌
''

## 6) 방금 커밋한 메세지 수정하기
''
git commit --amend
''