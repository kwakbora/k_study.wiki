## 1. Git과 Github의 이해

**Git**<br />
Git은 분산 버전 관리 시스템이다.<br />
Git으로 프로젝트를 개발하는 사람은 모두 현재 상태의 파일뿐만 아니라 그 프로젝트의 전체 이력을 가지고 있게 된다는 뜻이다.<br />
버전관리 시스템 : 파일의 변경 내역을 계속 추적하도록 개발된 소프트웨어

**GitHub**<br />
GitHub는 Git 저장소(repository)를 업로드 할 수 있는 웹사이트를 말한다.<br />
GitHub는 다른 사람들과의 협업을 매우 용이하게 해준다.<br />
리포지토리를 공유할 수 있는 중앙저장소<br />
* 웹 기반 인터페이스<br />
* forking<br />
* pull requests<br />
* issues<br />
* wikis<br />

Github는 위와 같은 기능을 제공하여 팀원들과 보다 효율적으로 변경안을 구체화하고 토론하며 검토할 수 있게 해준다.<br />

***
### Git & Github 주요개념
**commit :** 하나 또는 다수의 파일에 변경 내용을 저장할 때마다 새로운 commit 생성한다.

`ex) ”이 변경 내용을 commit하고 이를 GitHub로 push 합시다.”`

**commit message :** commit을 생서할 때 마다 왜 변결을 했는지에 대한 이유를 설명하는 메시지를 제공해야한다. 이 commit message는 변경을 한 이유를 추후에 이해할 때 매우유용하다.

`ex) ”새로운 SEC 가이드라인에 대한 수잔의 의견을 commit 메시지에 꼭 넣으세요.”`

**branch :** 테스트를 해보거나 새로운 기능을 개발하기 위해 사용할 수 있는 따로 떨어진 독립적인 commit들을 말한다.

`ex) “새로운 검색기능을 구현하기 위해 branch를 생성합시다.”`

**master branch :** 새로운 Git 프로젝트를 만들 때마다 ‘master’라고 불리는 기본 branch가 생성된다. 배포할 준비가 되면 작업이 최종적으로 마무리되는 branch이다.

`ex) “master로 바로 commit 하면 안 된다는 것을 기억하세요”`

**feature or topic branch :** 새로운 기능을 개발할 때마다 작업할 브랜치를 만드는데, 이를 feature branch라고 한다.

`ex) “feature branch가 너무 많습니다. 이들 중 하나나 두개를 완료해서 출시하는데 주력합시다.”`

**release branch :** 직접 QA(품질보증) 작업을 하거나 고객의 요구로 구 버전의 소프트웨어를 지원해야 한다면 모든 수정이나 업데이트를 위한 장소로 release branch가 필요하다. feature branch와 release branch는 기능적 차이는 없지만, 팀월들과 프로젝트에 대해 이야기할 때 확연히 구별할 수 있어 유용하다.

`ex) “release branch 전체에 대한 보안 버그를 수정해야 합니다.”`

**Merge :** 병합(merge)은 한 branch에서 완성된 작업을 가져와 다른 branch에 포함하는 방법이다. 흔히 feature branch를 master branch로 merge한다.

`ex) “‘내 계정’기능이 훌륭합니다. 배포할 수 있게 master로 merge 해줄 수 있습니까?”`

**Tag :** 특정 이력이 있는 commit에 대한 참조. 어떤 버전의 코드가 언제 배포(release)되었는지 정확히 알 수 있도록 제품 배포 기록에 가장 자주 사용된다.

`ex) “이번 배포판에 tag를 달고 출시합시다.”`

**Check out :** 프로젝트 history의 다른 버전으로 이동해 해당 시점의 파일을 보기 위해 ‘checkout’ 한다. 가장 일반적으로 branch에서 완료된 작업을 모두 보기 위해 branch를 checkout하지만, commit도 checkout할 수 있다.

`ex) ”최종 릴리즈 태그(release tag)를 checkout 해주시겠어요? 제품에 버그가 있어서 검증하고 수정해야 합니다.”`

**Pull request :** 원래 pull request는 branch에서 완료된 작업을 다른 사람이 리뷰하고 master로 merge요청을 하기 위해 사용되었다. 요즘은 개발 가능한 기능에 대한 논의를 시작하는 초기 단계에서 자주 사용한다.

`ex) “다른 팀원들이 어떻게 생각하는지 알 수 있게 새로운 투표 기능에 대한 pull request를 만드십시오.”`

**Issue :** GitHub는 기능에 대해 논의하거나 버그를 추적하거나 혹은 두 가지 경우 모두 사용될 수 있는 Issue라는 기능을 갖고 있다.

`ex) “당신이 옳아요, 아이폰에서는 로그인이 도지 않네요. 버그를 검증하기 위한 단계를 기록하면서 GitHub에 issue를 생성해 주시겠습니까?”`

**Wiki :** Ward Cunningham이 최초로 개발하였다. wiki는 링크들 간을 연결해 간단하게 웹페이지를 만드는 방법이다. GitHub 프로젝트는 문서 작성에 자주 Wiki를 사용한다.

`ex) “복수의 서버에서 작동하게끔 프로젝트 환경 설정 방법을 설명하는 페이지를 추가해 주시겠습니까?”`

**Clone :** 종종 로컬로 작업하기 위해 프로젝트 복사본을 GitHub에서 다운로드 한다. repository를 사용자의 컴퓨터로 복사하는 과정을 복제(cloning)라고 한다.

`ex) “repository를 clone하고, 버그를 수정한 다음 오늘 밤 수정본을 다시 GitHub로 push 해주시겠습니까?”`

**Fork :** 때로는 프로젝트를 직접 변경하는 데 필요한 권한을 보유하지 못할 때가 있다. 잘 알지 못하는 사람이 작성한 오픈소스 프로젝트이거나, 회사에서 작업을 같이 많이 하지 않는 다른 그룹이 작성한 프로젝트일 수도 있다. 그러한 프로젝트를 변경하고 싶다면 먼저 GitHub의 사용자 계정에 프로젝트 복사본을 만들어야한다. 그 과정을 repository를 fork한다고 한다. 그런다음 복제(clone)하고, 변경하고, pull request를 이용해 원본 프로젝트에 변경 내용을 반영할 수 있다.

`ex) “홈페이지 마케팅 원고를 당신이 어떻게 재작성 했는지 보고 싶습니다. repository를 fork하고 수정안과 함께 pull request를 제출해주세요.”`

GitHub 개인 블로그로 만들기
[https://www.holaxprogramming.com/2017/04/16/github-page-and-hexo/](https://www.holaxprogramming.com/2017/04/16/github-page-and-hexo/)