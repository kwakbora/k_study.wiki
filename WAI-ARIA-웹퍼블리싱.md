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

## Property (속성) & State (상태)
* Property (속성) : 해당 컴포넌트의 특징이나 상황을 정의하며 속성명으로 "aria-*"라는 접두사를 사용
* State (상태) :해당 컴포넌트의 상태 정보를 정의
* Property (속성) & State (상태)는 Widget states / Live Regions / Drag and Drop / Relationships 로 분류됨

예)
"combobox"를 사용한 자동완성 폼 예시
```html
<div class="combobox_wrap">
    <!-- 
        1. role="combobox"을 사용하여 펼쳐지는 메뉴를 가지고 있다는 것을 알려준다.
        2. aria 사용하여 하위메뉴 펼쳐짐 여부를 알려준다.
        3. aria-owns="{ID}" 하위메뉴와의 부모관계를 설정한다.
        4. aria-haspopup="listbox" 갖고있는 하위메뉴의 성격을 알려준다. 
    ---->
    <div id="combobox" class="combobox" role="combobox" aria-haspopup="listbox" aria-expanded="false" aria-owns="comboListbox">
        <label id="comboboxLabel" for="comboboxInput">성별 입력 (여성 or 남성)</label>
        <!-- 
            1. aria 사용하여 해당요소의 참고컨텐츠를 연결한다.
            2. aria-autocomplete="list" 자동완성 기능이 있음을 알려준다.
         -->
        <input id="comboboxInput" name="comboboxInput" type="text" aria-autocomplete="list" aria-labelledby="comboboxLabel">
    </div>
    <!-- 하위메뉴 -->
    <ul id="comboListbox" aria-labelledby="comboboxLabel"></ul>
</div>
```

***
1. role="combobox" : 아래에 매뉴가 펼쳐지는 UI의 역할을 부여한다.
2. aria-expanded="" : 펼쳐지거나 닫힐 수 있는 컨텐츠의 상태를 표시하는 aria-속성. 상태 값은 펼침 true / 닫힘 false
3. aria-labelledby="" : 레이블 제공을 위한 aria-속성. 상태 값은 연결시킬 레이블 id를 입력한다.
4. aria-autocomplete="" : 사용자 입력에 대한 자동완성 지원 여부를 설정하는 aria-속성. 상태 값은 inline / list / both / none(default)
5. aria-owns="" : 부모/자식 관계 형성하는 aria-속성. 상태 값은 자식으로 설정할 요소의 id값 (aria-controls와 관련)
6. aria-haspopup="" : 팝업요소가 하위에 존재하고 있다는걸 인식 시켜주는 aria-속성. 상태 값은 false(default) / true / menu / listbox / tree / gird / dialog

예)
"aria-live"를 사용한 알럿창 예시
```html
<div role="alert" aria-live="assertive">
    <p data-ke-size="size16">접속 할 수 없습니다!</p>
</div>
```

***
1. role="alert" : 경고,알림 등의 컨텐츠 역할 부여
2. aria-live : 페이지의 어떤 위치에 있든 업데이트된 정보를 사용자에게 알려주는 aria-속성. 상태 값은 assertive / off(default) / polite