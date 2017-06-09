### rails 콘솔모드로 실행
bundle exec rails c

### has_many
다른 두 개의 모델간의 관계를 명시할 때, 부모 클래스에 has_many '자식' 이렇게 설정해두면, 
해당 클래스의 객체가 삭제/수정될 떄 일괄로 쿼리가 같이 먹는다. 
반대로 자식 클래스 입장에서 명시하는 건 belongs_to
has_one B // B객체를 하나 같는다.
has_many :through B // B객체를 통해 여러개를 갖는다(간접연결)
has_and_belongs_to_many // 여러 개체를 갖는다(직접연결)

### symbol이란
1. 무언가의 이름이다.(그저 텍스트 덩어리가 아니라)
2. 자유로운 형식의 열거형 라벨이다.
3. 유일한 이름이며, 상수이다(constant)
4. '상수화된' 스트링이다.
5. O(1)의 복잡도를 가진 오브젝트
6. keyword 인자들의 keyword이다.
7. 해쉬키로서는 최고의 선택
8. string 한 개를 카피하여 저장하는 가장 탁월한 방법

### 액션팩
'VC'부분을 담당한다. 
행위 item으로
  액션 컨트롤러 // 들어오는 요청 처리, 파라미터 추출, 의도된 액션으로 포워딩, session, template, redirect 관리
  액션 view // view를 관리(HTML, XML...) 템플릿 렌더링과 관련
  액션 dispatch // 웹의 요청을 받아서 원하는 곳으로 연결 시킨다. 

레일즈는 뷰를 포함하는 레이아웃(layouts)이라는 개념을 가지고 있다. 레일즈가 브라우져에 뷰를 보여줄 때, 뷰의 html을 레이아웃의 html에 집어넣는다.

### 뷰헬퍼
app/helpers에 위치하고, 뷰를 위한 재사용 가능한 작은 코드조각을 제공한다. 

### @
루비에서 @는 클래스의 instant 변수라는 뜻. 클래스의 모든 메서드에서 해당 변수를 공유할 수 있다. 

### :
:는 symbold을 사용한다는 의미 
ex) render :json => @product는 클래스 product 변수에 받아온 json을 할당한다느 ㄴ뜻이다. 
비슷하게 render :layout => 'special_layout' 이라고 하면 미리 정의한 레이아웃파일로 현재 action을 넘긴다는 뜻. 
레이아웃을 전혀 않쓴다면 render :layout => false 로 사용하면 된다. 

### 현재 레이아웃 파일 위치
app/views/layouts/컨트롤러와 똑같은 이름.html.erb
즉
class AppicationController <
  ActionController ::Base
  layout "main" // app/views/layout/main_html.erb를 호출한다. 

만약에 runtime에 레이아웃을 지정한 경우라면
layout :product_layout (symbol사용)

레이아웃을 사용하는 것을 상속받을 수 있게 할 수도 있다.
appication_controller.rb에서 
class ApplicationController < ActionController ::Base 
  layout "main"
end // 이렇게 layout을 지정한걸
posts_controller.rb 파일에서
class PostsController < ApplicationController
end // 이렇게 상속받을 수 있다. 

반대로 컨트롤러를 상속받았지만 해당 레이아웃은 쓰고 싶지 않다면,
class SpecialPostsController < PostsController
  layout "special" or layout nil //이라고 쓴다.
end

그리고 만약 상태값에 따라 분기를 나누려면(컨트롤러에서)
def show
  @Book = Book.find(params[:id])
  if @book.special ?
    render :action => "special_show" and return // 여기서 리턴 안하면 if문 밖의 리턴문이 실행됨.
  end
  render :action => "regular_show"
end

### yield와 content_for 이해하기
<html>
  <head>
  <%= yield :head %>
  </head>
  <body>
  <%= yield %>
  </body>
</html>
이렇게 하면 나중에 :head심볼이 yield가 선언된 부분에 채워진다. :head는 
<% content_for :head do%>
  <title> A </titie>
<% end %>
<p>Hello, Rails!</p>
로 정의할 수 있다. 
그럼 최종적으로 렌더되는 html은
<html>
  <head>
    <title> A </title>
  </head>
  <body>
    <p> Hello, Rails!</p>
  </body>
</html>

### 컨터롤러 메서드 안에서 뿌려주는 파일 형식 정의 하기 
respond_to do |format| format.js // 또는 format.html 
end

### Action Model Serializers
JSON형식으로 API에서 렌더해줄 떄 설정파일이 app/serializers/entry_serializer.rb 와 같은 식으로 존재한다면,
보내기전에 해당파일의 설정을 적용해서 일정한 JSON포맷으로 강제 동기화 시켜준다. 

