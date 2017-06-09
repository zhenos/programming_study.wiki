### 새로운 구조(일종의 커스텀 태그)를 추가하려면, 먼저 클래스를 정의해 주어야 함.
class NewComponent extends React.Component{
  render(){
    return (실제 마크업 넣는 자리); 
  }
}

이렇게 추가하면 나중에
<NewComponent></NewComponent> 와 같은 식으로 쓸 수 있다.
주의할 점은 class 대신 className으로 class를 설정해 주어야 한다. 
이 안에 html 설정과 같은 문법으로 인자를 넘길 수도 있다. 
<Comment author = "Act" body = "Great"/> // 이 Comment라는 컴포넌트 객체 마크업으로 넣어주면,
미리 다른데서 정의해둔 Comment가 해당 데이터를 받아 렌더해준다. 
ex)
Class Comment extends React.Component{
  render(){
    return(
    ...
    <p className ="comment.header">
      {this.props.author}
      {this.props.body} // 여기서 this는 아까 다른 쪽에서 정의될 때 동적으로 스콥이 변하는 객체 
    </p>
   ...
   );
  }
}

그럼 
<Comment author="A" body="B" /> 이렇게 하드 코딩하는 거 말고 동적으로 데이터를 넘기려면 어떻게 해야하나?
우선 배열을 하나 정의한다.(CommentBox 객체안에)
const commentList =[
  {id:1, author: "A", body:"B"},
  {id:2, author: "C", body:"D"}
];
그걸 _getComments(){}로 감싼다. // 밑줄은 커스텀 메서드와 리액트 네이티브 메서드를 구분하기 위해 붙인 것. 
긜고 return을 그냥 하지 않고, 인자를 넘겨준다(자바스크립트 map)
return commentList.map(comment) => { // 이렇게 하면 map함수가 임시변수인 comment의 프로퍼티로 author와 body를 매핑 
  return (<Comment
    author={comment.author}
    body={comment.body}
    key={comment.id}/>); // 나중에 접근할 때 좋다. 
}); 

이렇게 하고 마지막 CommentBox에서 렌더해줄 때는
render() {
  const comments(여기에 아까 정의된 다수의comments들이 정의된다.) = this._getComments();
  return(
    <div className = "comment-box">
    <h3> Comments </h3>
    <h4 className="comment-count">
      {comments.length} comments</h4>
    <div className = "comment_list">
      {comments} // jsx가 알아서 넣어줌
    </div>
  </div>
  );
}

### Componenet State 고나리
버튼 동작에 따라 comment show or none 
class CommentBox extends React.Component{
  render(){
    const comments = this._getComments();
    let commetNodes;
    if(this.state.showComments){ // 상태값 체크
      commentNodes= <div className ~>{comments}</div>;
    }
  return(
    ...
    html code
    {commentNodes}
  ); // 만약에 state가 false이면 commentNodes의 값에는 아무것도 들어있지 않다. 
  }
}

그럼 상태값을 어떻게 바꾸나? 
this.state.showComments = true; // 이렇게는 동작안한다.
this.setState({showComments=true;}); // 이렇게 해야 동작

### 버튼에 이벤트 먹이기
<button onclick={this._handleClick.bind(this)}>button이름</button>
_handleClick(){
  this.setState({
    showComments: !this.state.showComments // 현재 상태를 반대로 만들어서 상태를 변경
  });
}

요는 this.state에 들어가면 get()메서드 처럼 상태값에 접근할 수 있고,
this.setState는 set()함수처럼 상태값을 변경할 수 있다. 

### this.state를 생성하려면
contructor(){
  super();
  this.state = {};
}
이렇게 정의함. 여기에 미리 상태값을 초기화 해두고 싶다면
contructor(){
  super();
  this.state = {
    isOpen :false,
    isNew :true
  };
}

*이벤트와 관련된 함수를 jsx에서 사용하려면 bind(this)를 걸어야 동적으로 스콥이 맞춰진다. 

### 리액트란?
javascript 라이브러리의 일종으로 mvc중 v에만 집중한다.
지속적으로 바뀌는 웹앱형태의 사이트를 구축하는데 용이. 
ES2015의 class syntax, spread operator 개념을 알고 있어야 한다.
리액트는 'component' 단위로 움직인다. HTML의 마크업을 나눌 때와 비슷한 고민, 이점이 있다. 

모든 리액트 component는 React.Component를 상속받아야 한다.
ex) 간단한 StoryBox Component생성
class StoryBox extends React.Component{
  render(){ // 렌더 함수는 모든 component에서 필수 정의해야함
    return( <div>Story Box</div>); // 따옴표 필요 없다. 
  }
}

이렇게 정의하면 리액트의 렌더러가 
ReactDom.render(
  <StoryBox />, document.getElementById('story-app') // story-app은 해당 컴포넌트가 삽입될 위치
); 
으로 최종 렌더한다.

html에서는 해당 js를 관련 라이브러리와 함께 정의한다. 
ex)
<!DOCTYPE html>
<html>
  <body>
    <div id = "story-app"></div>
    <script src="/vendors/react.js"></script>
    <script src="/vendors/react-dom.js></script>
    <script src="/vendors/bable.js"></script>
    <script type="text/bable" src="component.js"></script>
  </body>
</html>

### jsx
자바스크립터 코드 마크업이다. 
js를 xml로 바꿔줌.
JSX > JS > HTML 
누가? 리액트가 수행한다. 


### prop vs state
prop은 컴포넌트의 구성 정보에 해당한다. 속성은 상위 컴포넌트로부터 받으며, 이를 받은 컴포넌트내에서는 변경할 수 없다. 
state는 컴포넌트의 생성자에 정의된 기본값에서 시작해 일반적으로 사용자 이벤트의 의해 여러차례 변경될 수 잇다. 
컴포넌트는 자신의 상태를 내부적으로 관리한다. 또한 상태가 변경될 때마다 컴포넌트가 다시 렌더링된다. 

### 컴포넌트 수명주기
1. 초기 컴포넌트 생성 
2. 상태와 속성이 변경됨
3. 트리거된 업데이트 
4. 컴포넌트의 언마운트 단계 

### CSS 스타일링 관련
리액트는 인라인 스타일을 작성한다. 
기존 CSS를 따로 로드하는 것과의 차이점은 
1. 셀렉터 없이 스타일의 범위 지정 가능
2. 특정성 충돌이 예방됨
3. 소스 순서에 관계가 없음 


### 제어컴퍼넌트 vs 비제어컴퍼넌트
제어 컴퍼넌트는 setState으로 관리하는 반면, 비제어 컴퍼넌트들의 초기값 설정은 value값 대신 defaultValue속성을 이용한다.

### propTypes vs contextTypes
propTypes는 해당 컴퍼넌트가 그려질 때 필요한 것들 이라면,
contextTypes는 최상위에서 선언되며 어떤 컴퍼넌트에서도 참조할 수 있는 전역값.
