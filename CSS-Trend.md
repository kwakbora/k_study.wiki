# CSS Trend 

## 사용자 지정 CSS 속성 사용하기 (변수)
사용자 지정 속성(CSS 변수, 종속 변수)은 CSS 저작자가 정의하는 개체로, 문서 전반적으로 재사용할 임의의 값을 담습니다. 사용자 지정 속성은 전용 표기법을 사용해 정의하고, (--main-color: black;) [var()](https://developer.mozilla.org/ko/docs/Web/CSS/var) 함수를 사용해 접근할 수 있습니다. (color: var(--main-color);)

복잡한 웹사이트는 어마어마한 양의 CSS를 가지고 있는데, 종종 많은 값을 반복적으로 사용합니다. 예를 들어, 수 백 곳의 서로 다른 위치에서 같은 색상을 사용한다면, 그 색을 바꿔야 할 상황이 왔을 때 대규모 전역 검색 바꾸기를 피할 수 없습니다. 사용자 지정 속성을 사용하면 한 영역에 값을 저장해놓고 다른 여러 곳에서 참조해갈 수 있습니다.

### [기본 사용법]
사용자 지정 속성은 두 개의 붙임표로 시작하는 속성의 이름과 함께, 유효한 CSS 값이라면 아무거나 그 값으로 지정해 선언합니다. 다른 일반적인 속성과 마찬가지로 사용자 지정 속성도 아래와 같이 규칙 집합 내에 작성합니다.

```css
element {
  --main-bg-color: brown;
}
```

규칙 집합의 선택자는 사용자 지정 속성을 사용할 수 있는 범위를 정의합니다. 흔히 보이는 패턴은 [:root] 의사 클래스에 선언해서 여러분의 HTML 문서 어디에서나 사용자 지정 속성에 접근할 수 있도록 구성하는 것입니다.

```css
:root {
  --main-bg-color: brown;
}
```
그러나 반드시 이렇게 선언해야 하는 것은 아닙니다. 범위를 제한해야 하는 적절한 이유가 있을 수도 있으니까요.

### [사용자 지정 속성 대안 값]
주어진 변수가 아직 정의되지 않았을 때, [var()] 를 이용하여 여러 개의 대체 변수를 정의할 수 있다. 
이는 사용자 정의 요소(Custom Element)및 섀도우 돔(Shadow DOM)으로 작업할 때 유용하게 쓸 수 있다.

함수에 있어서의 첫번째 논쟁은 대체될 [사용자 속성]의 이름이다. 
두번째는 아래와 같이 잘못된 [사용자 속성]을 참조하였을 때 대신 사용할 수 있는 대체 변수이다.

```css
.two {
  color: var(--my-var, red); /* --my-var가 정의되지 않았을 경우 red로 표시됨 */
}

.three {
  background-color: var(--my-var, var(--my-background, pink)); /* my-var와 --my-background가 정의되지 않았을 경우 pink로 표시됨 */
}

.three {
  background-color: var(--my-var, --my-background, pink); /* 유효하지 않음: "--my-background, pink" */
}
```
### [유효하지 않은 변수를 만날 때]
만일 브라우저가 유효하지 않은 var() 구문을 만나게 되면, 그 속성의 초기값이나 상속된 값이 사용된다.
```css
:root { --text-color: 16px; }
p { color: blue; }
p { color: var(--text-color); }
```
예상대로 브라우저는 --text-color 의 값으로 var(--text-color) 를 대체했지만 16px 는 [color]에 유효한 값이 아니다. 
대체한 결과, 그 속성은 의미가 통하지 않는다. 브라우저는 이 상황을 두 단계로 처리한다:

color 속성이 상속되었는지를 확인한다. 
그런데 <p> 가 color 속성과 연관된 부모 엘리먼트가 없다. 그렇다면 다음 단계로 넘어간다.
값을 default initial value,(초기 설정 디폴트값) 즉, black 으로 처리한다.

#CSS 수학함수 사용
수학 함수인 calc() , min() , max() 및 clamp() 사용하면 덧셈(+), 뺄셈(-), 곱셈(*) 및 나눗셈(/)이 있는 수학 표현식을 구성 요소 값으로 사용할 수 있습니다.
Safari는 2019년 4월에 완전한 기능 세트를 최초로 [출시](https://bugs.webkit.org/show_bug.cgi?id=167000) 했으며, 그해 후반에 Chromium이 버전 79를 출시했습니다. 

## 사용하기
적절한 경우 CSS 표현식의 오른쪽에 min() , max() 및 clamp() 를 사용할 수 있습니다. 
min() 및 max()의 경우 값의 인수 목록을 제공하고 브라우저는 각각 가장 작은 값 또는 가장 큰 값을 결정합니다. 

* min(1rem, 50%, 10vw)의 경우 브라우저는 이러한 상대 단위 중 가장 작은 단위를 계산하고 해당 값을 실제 값으로 사용합니다.
* max() 함수는 쉼표로 구분된 표현식 목록에서 가장 큰 값을 선택합니다.
* clamp()를 사용하려면 최소값, 이상적인 값(계산할 값) 및 최대값의 세 가지 값을 입력합니다.

이러한 함수는 <length> , <frequency> , <angle> , <time> , <percentage> , <number> 또는 <integer> 가 허용되는 모든 곳에서 사용할 수 있습니다. 
이러한 함수는 단독으로 사용하거나(예: font-size: max(0.5vw, 50%, 2rem)), calc()와 함께 사용하거나
(font-size: max(calc(0.5vw - 1em), 2rem)), 구성하여 사용할 수 있습니다((font-size: max(min(0.5vw, 1em), 2rem))

## 완벽한 너비
로버트 브링허스트(Robert Bringhurst)의 [타이포그래피 스타일의 요소(Elements of Typographic Style)]에 따르면 
"텍스트 사이즈가 설정되고 세리프 텍스트 페이스를 사용하는 단일 열 페이지에서 가장 이상적인 줄 당 길이는 45자자에서 75자로 간주된다."고 합니다

텍스트 블록이 45자보다 좁거나 75자보다 넓지 않도록 하려면 clamp() 및 ch(0-width [character advance]) 단위를 사용하면됩니다.
```css
p {
  width: clamp(45ch, 50%, 75ch);
}
```
이렇게 하면 브라우저가 단락의 너비를 결정할 수 있습니다. 50%의 너비가 45ch보다 작은 경우가 아니면 너비를 50%로 설정하며 작은 경우 45ch가 선택됩니다. 50%가 75ch보다 넓은 경우도 동일합니다. 이 데모에서는 카드 자체가 고정됩니다.

min() 또는 max() 함수로 이것을 분해할 수 있습니다. 요소의 너비가 50%이고 75ch 를 초과하지 않도록 하려면(즉, 더 큰 화면에서) 다음과 같이 코드를 작성하세요. width: min(75ch, 50%);. 이는 min() 함수를 사용하여 "최대" 크기를 설정합니다.

## 패딩 관리
min() 함수가 "최대" 값을 설정하고 max() 가 "최소" 값을 설정하는 위와 같은 개념을 사용하여 max()로 최소 패딩 크기를 설정할 수 있습니다.
요소가 더 큰 화면 크기에서 추가 패딩을 가질 수 있도록 하고 특히 인라인 패딩에서 더 작은 화면 크기에서는 최소 패딩을 유지하는 것입니다. 
이를 달성하려면 calc()을 사용하고 양쪽에서 최소 패딩을 뺍니다. calc((100vw - var(--contentWidth)) / 2),
혹은 max를 사용하세요. max(2rem, 50vw - var(--contentWidth) / 2). 합치면 이렇게 됩니다.
```css
footer {
  --contentWidth: 400px;
  
  background: lightcoral;
  padding: 2rem calc((100% - var(--contentWidth)) / 2);
}
```

# [object-fit / object-position] CSS로 이미지를 영역 안에 배치하기

## object-fit
* fill - 기본 값. 또는 "object-fit" 속성이 없을 때 이미지를 늘려 영역 전체를 채우며, 가로 세로 비율이 유지 되지 않습니다.
* contain - 가로/세로 비율을 유지한 채 이미지 크기를 조절해 영역 안에 전체 이미지가 보이도록 합니다.
* 영역 안에 전체 이미지가 보일 수 있는 최대 크기가 되며, 영역과 가로/세로 비율이 다른 경우 영역 배경이 보이게 됩니다.
* cover - 가로/세로 비율을 유지한 채 이미지 크기를 조절해 영역을 모두 채웁니다. 영역과 이미지의 가로/세로 비율이 다른 경우 가로, 또는 세로의 일부가 잘립니다. 영역에 빈 여백 없이 채우는 최소 크기가 됩니다.
* none - 이미지 크기 조절 없이 1:1 크기로 이미지를 영역에 표시합니다. 이미지는 가로/세로 가운데 정렬됩니다.
* scale-down - "none" 과 "contain" 속성 값 결과 중 더 작은 이미지를 표시합니다.
* 이미지 가로/세로 모두 영역보다 작으면 "none" 이 적용되고, 일부라도 크면 "contain" 이 적용됩니다.

"object-fit: contain;" 속성은 영역의 크기와 비율에 관계없이 이미지가 가운데 정렬되어 자동으로 채워집니다.

## object-position
"object-fit" 속성으로 영역에 이미지를 채웠을 때, 여백이 남는 경우 비트맵이 여백 남는 공간에 위치하는 정렬 속성을 추가로 부여할 수 있습니다.
"object-fit" 으로 이미지를 배치한 후 비트맵과 영역 사이에 여백이 있는 경우에만 적용되는 속성으로 단독으로는 사용할 수 없습니다.
또한, 여백이 없는 방향으로는 정렬 속성이 적용되지 않습니다.

정렬 속성의 기본 값은 "center" 입니다. 수직, 수평 정렬 속성 값 중 지정되지 않은 방향은 "center"로 처리됩니다.
정렬 속성은 방향 속성 값 외에 "%"와 "px"를 사용할 수 있습니다.

* "px" 값은 영역의 왼쪽 위 모서리를 기준으로 오른쪽 아래 방향으로 이동하는 픽셀 크기를 정합니다. 
* "%" 값은 비트맵 좌우, 또는 상하의 여백 비율을 정합니다. 
* 100%는 비트맵 크기를 제외한 나머지 여백 공간 전체를 말합니다.

1. "object-position: 50% 50%;" 로 지정하면 비트맵 왼쪽 위에 전체 여백의 50%를 배분하기 때문에 정 가운데 비트맵이 위치합니다. "object-position: center center;" 와 동일합니다.
1. "object-position: 100% 100%;" 는 왼쪽 위에 모든 여백을 배치하기 때문에 비트맵이 오른쪽 하단 구석으로 이동합니다. "object-position: right bottom;"과 같습니다.
1. % 값으로 정하는 여백 비율은 100%보다 큰 값을 사용할 수도 있습니다. 100%보다 크면 비트맵이 오른쪽 아래 방향으로 벗어나면서 보이지 않게 됩니다.

# Aspect Ratio
이미지, box 비율이 4:3, 16:9등 다양한 비율로 디자인이 오는 경우가 많다.
width: 100px, height:80px 등 단순 지정을 해줘서 하는 경우가 많지만, 모바일의 경우 디바이스에 마다 너비값이 다른 경우가 존재한다. 
이런 경우 %단위나 padding을 이용하여 이미지 높이를 지정해주는데 aspect-ratio는 이러한 문제를 쉽게 해결해 주는 css 속성이다.
```css
/* Keyword values */
aspect-ratio: auto; /* default */

/* Ratio values */
aspect-ratio: 1 / 1; /* width and height are equal proportion */
aspect-ratio: 2 / 1; /* width is twice the height*/
aspect-ratio: 1 / 2; /* width is half the height */
aspect-ratio: 16 / 9  /* typical video aspect ratio */
aspect-ratio: auto 4 / 3; /* width:height, unless it's a replaced element */
aspect-ratio: 0.5; /* float value */

/* Global values */
aspect-ratio: inherit;
aspect-ratio: initial;
aspect-ratio: unset;
```
auto: 고유 비율로 사용합니다. 만약 비율이 없는 경우 동일하기 비율이 가지지 않습니다.
<ratio>: 상자의 기본 가로 세로 비율은 지정된 width / height 비율입니다 . height 와 앞의 슬래시 문자를 생략하면 높이는 height 으로 1 로 설정 됩니다. 
기본 종횡비와 관련된 크기 계산은 box-sizing 으로 지정된 상자의 크기로 작동 합니다.