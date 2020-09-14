GitHub 에서 수정하고 폴더를 VS code 에서 수정하려고 했을때 충돌 메세지가 뜨게된다. 

> Please commit your changes or stash them before you merge.



### 해결방법 (git bash)

1. git pull [ 리파짓 주소 : origin master ]
2. git stash : 내가 수정한 소스를 저장하고 이전 커밋 시점으로 되돌린다.
3. git status : 현 상태 확인
4. git pull [ 리파짓 주소 : origin master ] : 다시 git에서 소스를 내려받는다.
5. git stash pop : 내가 수정한 소스와 내려받은 소스가 merge 된다.
6. vs code 소스 수정
7. git commit -m "커밋문구"
8. git push origin master