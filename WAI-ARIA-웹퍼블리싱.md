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




