# WAI-ARIA 웹퍼블리싱
W3C에 의해 제정된 RIA(Rich Internet Applications)의 웹 접근성에 대한 표준 기술 규격을 의미함.

RIA(Rich Internet Applications)는 화려하고 편리한 웹 애플리케이션이지만 스크린리더와 같은 보조기술을 사용하는 장애인들이 접근하기에 취약하다.

자바스크립트, AJAX등을 활용하여 의미를 가지지 않는 요소(<div>,<span>)로 특정 컴포넌트를 구현할 때 스크린리더 등 보조기기에서 해당 컴포넌트의 기능을 명확하게 파학하기 어려움.
주식 시세나 RSS Feed 등 시간에 따라 정보가 자동으로 업데이트 되는 경우 스크린리더 등 보조기기에서 업데이트 된 정보를 파악하기 어려움

때문에 WAI-ARIA는 RIA에서 스크린리더 및 보조기기 등에서 접근성 및 상호 운용성을 향상시키기 위한 목적으로 탄생 했으며 웹 애플리케이션에 역할(Role), 속성(Property), 상태(State) 정보를 추가하여 이를 개선 할 수 있도록 제공하고 있다.

## Role (역할)
유저 인터페이스(User Interface, 이하 UI)에 포함된 특정 컴포넌트의 역할을 정의
Abstract Roles / Widget Roles / Document Structure Roles / Landmark Roles로 분류됨

예) 
"tablist"를 사용한 탭메뉴 예시
탭목록(tablist)과 본문(tabpanel)이 따로 나뉘어져 있는 마크업구조는 스크린리더 등 보조기기를 사용하는 사용자에게는 정보 접근이 어려울 수 있다. 이 때 Tab 관련 Widget Role을 사용하면 보조기기를 사용하는 사용자에게 보다 정확한 정보를 제공할 수 있다.

```html
<div class="tab_wrap">
    <!-- 탭메뉴 --> <!-- role="tablist"을 사용하여 탭메뉴 역할 부여 -->
    <ul class="list_tab" role="tablist">
        <!-- 
            1. role="tab"을 사용하여 탭메뉴의 탭요소 역할 부여
            2. aria 사용하여 해당 탭의 본문과 연결
            3. aria-seleceted="{boolen}" 탭이 선택유무 명시
            4. 초점을 받지 못하는 li요소에 tabindex="0" 받게함
        -->
        <li tabindex="0" role="tab" aria-selected="ture" aria-controls="section1">탭메뉴1</li>
        <li tabindex="0" role="tab" aria-selected="false" aria-controls="section2">탭메뉴2</li>
        <li id="tab3" tabindex="0" role="tab" aria-selected="false" aria-controls="section3">탭메뉴3</li>
    </ul>
    <!-- 탭메뉴 본문 -->
    <div class="tab_content">
        <!--
            1. role="tabpanel"을 사용하여 탭메뉴의 본문 역할 부여
            2. aria 사용하여 탭메뉴와 본문 연결"
        -->
        <section id="section1" role="tabpanel" aria-labelledby="tab1">탭메뉴1의 본문</section>
        <section id="section2" role="tabpanel" aria-labelledby="tab2">탭메뉴2의 본문</section>
        <section id="section3" role="tabpanel" aria-labelledby="tab3">탭메뉴3의 본문</section>
    </div>
</div>
```

***
1. role="tablist" : role="tab"과 함께 사용되는 복합형 Role속성이며 요소에 탭목록 역할을 부여한다.
2. role="tab" : role="tablist"의 자식속성으로 사용되며 탭 역할을 부여한다.
3. role="tabpanel" : 탭의 본문 역할을 부여한다.
4. aria-controls="" : 현재 요소가 제어하는 대상을 명시하는 속성으로 탭메뉴와 본문을 연결시켜준다. 상태 값은 tabpanel의 id명 입력
5. aria-selected="" : 탭메뉴 선택 유무를 알려준다. 상태 값은 선택되었을 때 true / 선택되지 않았을 때 false 입력
6. tabindex="" : 키보드로 포커스를 받을 수 없는 요소일 때 포커스를 받을 수 있게 해준다. 상태 값은 포커스를 받지 않을 때 -1 / 포커스 받을 때 0 / 우선으로 포커스 받을 때 1
7. aria-labelledby="" : 레이블 제공을 위한 aria-속성. 상태 값은 연결시킬 레이블 id를 입력한다.

예)
"tooltip"을 사용한 툴팁 예시
```html
<!-- 생년월일 요소에 대한 참고문구 요소를 작성하고  요소에 input aria-describedby로 연결시켜준다. -->
<label for="input_birthday">생년월일</label>
<input type="password" id="input_birthday" name="input_birthday" aria-describedby="birth_tip">
<p id="birth_tip" role="tooltip">주민등록번호 앞자리를 입력해주세요</p>
```

***
1. role="tooltip" : 초점을 받으면 노출되는 컨텐츠 혹은 참고용 컨텐츠의 역할을 부여한다.
2. aria-describedby="" : 현재 요소에 설명을 제공하는 속성. 속성 값은 참조(연결)시킬 요소의 ID값을 작성

## ARIA 속성들
### 2-1. role="checkbox" aria-checked="true"
```html
<span role="checkbox" aria-checked="false" tabindex="0" aria-labelledby="chk1-label"></span> 
<label id="chk1-label">Remember my preferences</label>

<!-- native 요소로 사용할 수 있는 경우 -->
<input type="checkbox" id="chk1-label">
<label for="chk1-label">Remember my preferences</label>
```

특정 요소에 체크박스 역할을 부여합니다.
aria-checked 를 사용해서 체크됨, 체크안됨 여부를 판단할 수 있습니다.
focus 되지 않는 요소일 경우 tabindex 를 사용하기도 합니다.
가능하면 HTML native checkbox 를 사용하는게 권장되지만 사용할 수 없는 경우에 ARIA 속성을 사용합니다.

### 2-2. aria-label, aria-labelledby, aria-describedby
특정 요소를 설명하는 데 사용되는 ARIA 속성들입니다.
비슷해보이지만 조금씩 차이가 있습니다.
```html
<button aria-label="menu" class="button"></button>
```
aria-label 은 우리가 흔히 알고 있는 Label 목적을 위한 속성입니다.
특정 요소에 대한 설명을 그대로 적습니다.
텍스트 대신 그래픽을 사용하는 경우처럼 추가 설명이 필요한 경우 사용할 수 있습니다.
```html
<span id="rg-label">음료수 옵션</span>
<div role="radiogroup" aria-labelledby="rg-label"></div>
```
aria-labelledby 은 aria-label 과 비슷하지만 조금 다릅니다.
aria-label 은 어떤 요소에 대한 설명을 직접 적는 반면, aria-labelledby 은 다른 요소의 ID 값을 매칭시킵니다.
aria-labelledby 은 Label 자체를 재정의하기 때문에 다른 모든 Label 속성들, aria-label 또는 HTML native label 과 함께 쓰여도 항상 aria-labelledby 을 우선합니다.

### 2-3. aria-live
JavaScript 를 사용하면 페이지를 새로 로드하지 않고 일부만 동적으로 변경하는게 가능합니다.
동적인 변경은 페이지를 볼 수 있는 사용자들은 알 수 있지만, 시각 장애인들은 알아채기 어렵습니다.
그래서 이런 동적인 (실시간) 변경들을 알려줄 수 있는 aria-live 라는 속성이 제공됩니다.
```html
<input type="text" name="email">
<div role="alert" aria-live="assertive">이메일 형식이 올바르지 않습니다.</div>
```
회원가입 또는 로그인 페이지에서 사용하는 Email Input 은 실시간으로 Email 형식 검사를 하여 올바른 형식이 아니면 빨간색 에러 메시지를 사용자에게 노출합니다.

페이지를 볼 수 있는 사용자는 그 정보를 실시간으로 확인할 수 있지만 시각장애인은 에러 메시지가 노출되었다는 사실을 모를 수 있습니다.

이럴 때 role="alert" 로 경고 역할을 갖고 있는 요소를 만들고 실시간 변화를 감지해서 알려주는 aria-live 속성을 추가할 수 있습니다.

aria-live 의 값으로는 다음 값들이 올 수 있습니다.

* off (default)
* polite : 현재 진행중인 음성 또는 타이핑 이후에 알림
* assertive : 현재 진행중인 알림을 중단하고 즉시 알림
assertive 값은 사용자의 현재 작업을 방해할 수 있기 때문에 신중하게 적용해야 합니다.

### 2-4. role="alert"
alert 역할은 사용자에게 동적인 변화를 알려줄 때 사용합니다.
스크린 리더는 alert 역할이 붙은 요소가 업데이트 되면 바로 읽기 시작합니다.
role="alert" 로 설정한다는 건 aria-live="assertive" aria-atomic="true" 와 동일합니다.