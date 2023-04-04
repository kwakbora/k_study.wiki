# 사이트 로딩 출력차이
브라우저가 로딩하려고 할 때마다 서버에 HTTP 요청을 해야한다. 웹페이지에 이미지가 많을수록 더 많은 HTTP 요청이 이루어져 사이트 속도가 느려지는 것이다.
SVG는 크기가 작을 뿐만 아니라 SVG코드를 HTML의 인라인에 포함하여 HTTP 요청을 제거할 수 있어 유연성이 빨라지는 것이다.
이전에 PNG를 활용할 때 아이콘들을 하나의 파일에 합쳐서 위치 값 만으로 나머지를 숨기고 표시해서 아이콘을 보이게 했던(image sprite) 이유도 로딩 속도와 용량 때문입니다.
사이트를 만들때 만약 100개의 아이콘이 들어간다고 가정하였을 때 우리는 최대한의 용량을 줄이며 HTTP 요청을 줄여야 했다. 그렇기 때문에 모든 아이콘들을 모아서 하나의 png파일로 만들어서 위치 값으로 아이콘을 보이게 만들었다.
이렇게 항상 UI 디자이너들은 용량은 줄이고 로딩 속도는 빠르게 하기 위해서 노력해왔고, 그렇기 때문에 요즘 더욱 용량이 적고 출력 속도가 빠른 SVG아이콘을 사용하는 것이다.

## Inline SVG

```html
<svg viewBox="0 0 24 24" width="24" height="24">
  <!-- paths, shapes, etc. -->
</svg>
```
HTML svg 엘리먼트 그대로 사용했을 경우 (번들링이나 스프라이트 처리를 하지 않은 경우), 최적화된 아이콘의 경우, 
inline SVG가 성능적으로 가장 좋았다. 반면 최적화되지 않은 경우에는 가장 느리다.

## Symbol Sprite

```html
<svg style="display:none">
  <symbol id="example" viewBox="0 0 24 24" width="24" height="24">
    <!-- paths, shapes, etc. -->
  </symbol>
</svg>

<svg><use href="#example"/></svg>
```
svg를 표현하는 symbol 엘리먼트를 만들고, 개별 아이콘은 해당 symbol을 참조하여 표시된다. 이 방법의 성능은 렌더링하는 엘리먼트의 개수에 따라 영향을 받는다.

## img 태그 사용
```html
<img src="path/to/icon/color.svg" alt="">
```
일반적으로 많이 사용하는 방법인데, inline SVG와 함께 img 태그도 성능면에서 가장 좋은 결과를 보였다. 
img 태그를 사용하여 svg를 사용하면 inline svg와 약간 차이가 발생했다.

## data URI를 사용한 img 태그 사용
```html
<img src="data:image/svg+xml,..." alt="">
```
svg 파일은 마크업 텍스트로 되어 있기 때문에, base64 인코딩 없이 data URI 스트링 형태로 쉽게 변환이 가능하다. 이렇게 쓰는 케이스는 생각해본적 없었는데, 의외로 성능면에서는 좋은 결과를 보였다.

## Background image
```html
<div style="background-image: url(path/to/icon/color.svg);">...</div>
```
백그라운드 이미지는 img 태그나 inline SVG보다는 성능이 떨어졌다. (경로로 사용하거나 data URI 사용시 모두)

## Mask image
```html
<div style="
  -webkit-mask-image: url(path/to/icon.svg);
  mask-image: url(path/to/icon.svg);">
  ...
</div>
```
CSS mask 속성은 아이템이 부분적으로만 보여지게 하거나 혹은 완전히 가려서 보여지지 않게 할 수 있는 기능이다. mask-image 속성을 사용하면 요소의 마스크 레이어로 사용되는 이미지를 설정할 수 있다. 성능은 좋지 못하다