제이슨 크랜포드 티그 지음 / 유윤선 옮김 위키북스

선택자

조합 선택자

a b c // c가ㅣ b의 자손, b가 a의 자손 a * b // b가 b의 부모와 상관없이 a내에 속함 a > b // b가 a의 직계 자식 a + b // 형제 b가 a바로 다음에 나옴 a ~ b // 형제 b는 a다음 어디에든 위치함

의사클래스 링크 및 동적 의사 클래스 :link // href의 값이 히스토리에 없는 경우 :visited // href의 값이 히스토리에 있는 경우 :target // 대상 앵커 링크 :active // 엘리먼트를 클릭한 경우 :hover // 마우스 포인트가 엘리먼트 위에 있는 경우 :focus // 엘리먼트가 화면 포커스를 갖고 있는 경우

구조적/기타 의사 클래스 :root // 문서 최상위 엘리먼트 :empty // 자식이 없는 엘리먼트 :only-child // 형제가 없는 엘리먼트 :only-of-type // 형제 가운데서 고유 선택자를 갖는 엘리먼트 :first-child // 다른 엘리먼트의 첫 번째 자식인 엘리먼트 :nth-of-type(n) // 해당 선택자를 갖는 n번째 엘리먼트 :nth-last-of-type(n) // 해당 선택자를 갖는 마지막 엘리먼트로부터 시작해 같은 선택자를 갖는 n번째 엘리먼트 :last-child // 부모 엘리먼트의 마지막 자식 엘리먼트 :first-of-type // 부모 엘리먼트에서 특정 선택자 타입을 갖는 첫 번째 자식 엘리먼트 :last-of-type // 부모 엘리먼트에서 특정 선택자 타입을 갖는 마지막 자식 엘리먼트 :lang() // 지정한 언어 코드를 갖는 엘리먼트 :not(s) // 특정 선택자를 사용하지 않는 엘리먼트

미디어 쿼리

미디어쿼리 값 screen // 컴퓨터 디스플레이 print // 종이 all // 모든 기기

미디어 쿼리 속성들 // 단위 aspect-ratio // max-aspect-ratio // min-aspect-ratio // device-aspect-ration // max-device-aspect-ratio // min-device-aspect-ratio // color // max-color // min-color // color-index // max-color-index // min-color-index // device-height // max-device-height // min-device-height // height // max-height // min-height // monochrome // max-monochrome // min-monochrome // orientation // portrait, landscape resolution // max-resolution // min-resolution // scan // progressive, interlaced width // max-width // min-width // height // max-height // min-height //

html에 기본, 인쇄용, 아이폰용을 나누어서 css 파일을 로딩하는 경우

// 해당 경우 재정의 하는 방식.
딩뱃 공식적인 CSS범주에 들어가지느 않지만 또 다른 주요 폰트 범주로 고려할 폰트가 있다. 바로 기호 또는 그림 폰트라고 부르는 딩뱃으로, 이 폰트는 숫자나 글자를 나타내는 대신 키보드 각 글자에 해당하는 아이콘이나 픽토그램(pictogram)을 보여준다. 이 폰트 유형의 가장 흔한 예로는 대부분의 컴퓨터에 설치된 Webdings가 있다. Webdings는 일반적인 국제 기호를 보여준다.

웹 안전 폰트의 목록은 필자의 웹 사이트인 www.fluidwebtype.info/websafefonts에서 확인할 수 있다.

양쪽 정렬 text-align : justify;

공백 간격 정의 방법

CSS 규칙에 공백 속성을 추가한다. CSS 선언 목록에 white-space를 입력하고 이어서 콜론(:)을 입력한다. white-space:
공백 처리 방식을 지정한다. pre; 이때 다음 값 중 하나를 입력한다. pre // 여러 공백을 그대로 유지한다. nowrap // 
태그를 사용하지 않을 경우 줄바꿈을 방지한다. normal // 브라우저가 공백을 어떻게 처리할지 판단하게 한다. 이 설정을 사용하면 보통 여러 공백이 공백 하나로 합쳐진다.
색상 키워드 목록 책 185page

커스텀 커서로 사용할 이미지 파일(보통 PNG 형식)을 참조하도록 URL을 추가할 수도 있다. 이때 이미지의 전체 웹 주소나 로컬 파일명을 사용하면 된다. ex) cursor : url(../_imgages/cursor-02.png) 20 20, crosshair;

커서 타입(OS에 따라 다르다.) crosshair e-resize help move ne-resize n-resize nw-resize pointer progress se-resize s-resize sw-resize text wait w-resize

엘리먼트의 가시 영역 잘라내기 엘리먼트의 크기를 제어하는 엘리먼트의 너비 및 높이 설정과 달리 절대 또는 고정 위치의 엘리먼트를 잘라내면 엘리먼트의 컨텐츠 가운데 얼마만큼을 보여줄지 지정할 수 있다. 이때 가시 영역으로 지정하지 않은 부분은 여전히 그대로 남지만 브라우저에서 공백으로 처리하기 때문에 사용자는 이 영역을 볼 수 없게 된다.

ex) rect( <left); clip : rect(50px 250px 250px 50px);

밑줄 핵은 CSS 선언 앞에 있는 밑줄을 처리하는 실수를 활용해 쿼크 모드의 인터넷 익스플로러 전용 CSS 코드를 포함시키는 가장 간단한 방법이다. CSS 표준에 따르면 밑줄로 시작하는 모든 선언은 마치 주석을 사용한 것처럼 무시된다. 하지만 마이크로소프트가 인터넷 익스플로러 초기 버전을 만들었을 때는 마이크로소프트에서 이러한 표준을 이해하지 못해 쿼크 모드의 인터넷 익스플로러에서는 모두 이러한 CSS선언을 사용할 수 있게 됐다. 이런 실수를 활용하면 쿼크 모드에 사용할 CSS 재정의를 다른 브라우저가 해석하지 않게 할 수 있다. ex) width : 100%; _width : 800px;

IE 조건문 CSS lt IE // 지정한 버전보다 낮은 버전 lte IE // 지정한 버전 이하의 버전 IE // 지정한 버전 gte IE // 지정한 버전 이상의 버전 gt IE // 지정한 버전보다 높은 버전
