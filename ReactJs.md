영문으로된 스타트 키트를 나름 이해하면서 정리
가장 먼저 target이 되는 html 구조가 html파일안에 표기되어 있어야 한다. 
<div id = "content"></div>
같은 것을 넣어두면, 해당 요소안에 react 컴퍼넌트와 렌더러가 있는 js파일에서 타켓을 걸어줄 수 있다. 
그러면 하위요소로 설정한 컴터넌트들이 설정값대로 렌더되어 화면에 나타나는 방식이다. 

우선 가장 중요한 것은 리액트란, 'component'단위로 작업하는 것이 원칙이 된다는 점이다. 
해당 스타트킷에서는 
CommentBox 
  CommentList
    Comment
  CommentForm
의 구조로 개발하는 것을 예로 들었다. 

가장 기본 틀이되는 CommentBox를 정의하는 문법은 아래와 같다. 

var CommentBox = React.createClass({
  render: function(){
   return (
     <div className="commentBox">
       Hello, world! I am a CommentBox.
     </div> 
   );
  }
});

그리고 해당 컴퍼넌트를 렌더라하는 구문은,
ReactDOM.render(
  <CommentBox />
  document.getElementById('content')
);
이다.

그 다음 요소인 CommentList와 CommentForm도 마찬가지로 정의해보면,

var CommentList = React.createClass({
  render: function() {
    return (
      <div className="commentList">
        Hello, world! I am a CommentList.
      </div>
    );
  }
});

var CommentForm = React.createClass({
  render: function() {
    return (
      <div className="commentForm">
        Hello, world! I am a CommentForm.
      </div>
    );
  }
});

이렇게 된다. 

이런 녀석들은 상위 객체의 return()문 안에서 커스텀 태그 방식(<CommentList />)으로 사용할 수 있다. 
이 컴포넌트들을 사용해서 CommentBox에 삽입하면 

var CommentBox = React.createClass({
  render: function() {
    return (
      <div className="commentBox">
        <h1>Comments</h1>
        <CommentList />
        <CommentForm />
      </div>
    );
  }
});

와 같이 된다. 

이때 이런식으로 하드 코딩해서 넣는 것이 아니라, 데이터를 기반해서 사용할 것이기 때문에 this.props를 활용한다. 
이를 통해서 Comment 컴포넌트를 정의하면

var Comment = React.createClass({
	rawMarkup: function(){ // 해당 구문을 마크다운 시켜준다. 
		var rawMarkup = marked(this.props.children.toString(), {sanitize: true}); 
		return { __html: rawMarkup };
	},
	render: function(){
		return(
			<div className="comment">
				<h2 classNAme = "commentAuthor">
					{this.props.author}
				</h2>
				<span dangerouslySetInnerHTML={this.rawMarkup()} /> // inner html으로 들어가면 XSS attack을 받을 수 있으므로, 내부 함수로 마크다운 시킨다. 
			</div>
		);
	}
});

이 객체는 CommentList에서 다음과 같이 활용된다. 

var CommentList = React.createClass({
  render: function() {
    return (
      <div className="commentList">
        <Comment author="Pete Hunt">This is one comment</ Comment>
        <Comment author="Jordan">This is anther comment</ Comment>
      </div>
    );
  }
});

이렇게 되면, CommentList의 render함수안에서 <Comment> 커스텀 태그를 만나는 순간, Comment 컴포넌트를 참조하면서 
this를 생성하는데, 이때의 this.props.author에서는 "Pete Hunt", this.props.children에서는 컴포넌트 안의 내용이 들어간다. 

그럼, 해당 comment 컴포넌트에서 다시 값을 읽어서 <h2>로 감싼 Pete Hunt와 그 아랫 문장으로, This is one comment라는 결과를 뱉는다. 


문제는 이런식으로 하드코딩하여 들어가는 경우가 거의 없고, 대개는 json형태로 받아올 것이기 때문에, 관련하여 코드를 개선해보자.
var data = [
	{id: 1, author : "Pete Hunt", text: "This is one comment"},
	{id: 2, author : "Jordan Walke", text: "This is two comment"}
];

그런 다음 해당 데이터를 꺼내서 쓰려면 먼저 
ReacDOM.render(
	<CommentBox data={data} /> // 여기에 'data'라는 키로 만들어둔 var data를 삽입
	document.getElementById('content')
);

해당 data를 그럼 키로 CommentBox 컴포넌트 정의 안에서 사용할 수 있는데 
var CommentBox = React.createClass({
	render: function(){
		return(
			<div className="commentBox">
				<h1>Comments</h1>
				<CommentList data={this.props.data} /> // 여기서 데이터를 this.props.data로 삽입 할 수 있다. 
				<CommentForm />
			</div>
		);
	}
});

그럼 마찬가지로 commentList 컴포넌트 정의구문에서 
var CommentList = React.createClass({
	render: function(){
		var commentNodes = this.props.data.map(function(comment){ // 리턴전에 먼저 commentNodes를 정의. 받아온, 객체를  map(무명함수(comment))함수를 이용해서 데이터를 요소들과 맵핑시킨다. 
			return (
				<Comment author = {comment.author} key = {comment.id}> // 
					{comment.text}
				</Comment>
			);
		});
		return {
			<div className="commentList">
				{commentNodes}
			</div>
		}
	}
});

그 다음 작업으로는 로컬 변수로 data를 가져오는게 아니라, 서버로 요청해서 값을 가져와야 하니, 
ReactDOM.render할 때, url을 미리 정의해서 상수 값을 넘겨준다. (이 부분은 나중에 )

ReactDOM.render(
	<CommentBox url="/api/comments" />,
	document.getElementById('content')
);

그리고 이렇게 서버에서 값을 받아오게되면, 해당 데이터를 조회할 때마다 결과값을 다르게 받아오게 될 것이다. 
그런데 이전 코드에서 적용된 props속성은 고정값으로, 변경 불가능한 속성이다. 이를 state 속성값으로 대체한다. 
그리고 바로 받아온 값을 컴퍼넌트에 setInterval로 자동갱신하여 마운트 해주는 함수를 추가한다. 

var CommentBox = React.createClass({
	getInitalState : function(){ // 초기 값을 서버로 부터 받아오는 함수
		return (data: []);
	},
	loadCommentsFromServer: function() {
		$.ajax({
			url: this.props.url,
			dataType: 'json',
			cache: false,
			success: function(data){
				this.setState({data: data});
			}.bind(this), // callback이므로 this를 bind
			error: function(xhr, status, err){
				console.error(this.props.url, status, err.toString());
			}.bind(this)
		});
	},
	componentDidMount: function(){
		this.loadCommentsFromServer();
		setInterval(this.loadCommentsFromServer, this.props.pollInterval); // ReadtDOM.render에서 pollInterval 상수값을 받아온다. 
	},
	render : function(){
		return(
			<div className="commentBox">
				<h1>Comments</h1>
				<CommentList data={this.state.data} /> // state로 접근.
				<CommentForm />
			</div>
		);
	}
});

ReadctDOM.render(
	<CommentBox url = "/api/comments" pollInterval={2000} />,
	document.getElementById('content')
);

이렇게 새로 갱신되게 만들어 놓으면, 이제 동적으로 값을 서버로 보내어 데이터에 변화를 줄 수 있게 한다. 
먼저 CommentForm 객체를 

// tutorial16.js
var CommentForm = React.createClass({
  getInitialState: function() { // 초기 상태를 받아오는 함수
    return {author: '', text: ''};
  },
  handleAuthorChange: function(e) { // input의 onChange가 일어날 때 마다 실행될 함수 
    this.setState({author: e.target.value});
  },
  handleTextChange: function(e) { // input의 onChange가 일어날 때 마다 실행될 함수 
    this.setState({text: e.target.value});
  },
  handleSubmit: function(e) { // form을 제출할 때 실행될 함수
    e.preventDefault();
    var author = this.state.author.trim();
    var text = this.state.text.trim();
    if (!text || !author) {
      return;
    }
    this.props.onCommentSubmit({author: author, text: text}); // 아래 CommentBox에서 정의된 함수의 인자로 author, text받은 값을 넣어준다. 
    														  // * 여기서 this는 commentForm이다. 
    this.setState({author: '', text: ''});
  },
  render: function() {
    return (
      <form className="commentForm" onSubmit={this.handleSubmit}> // onSubmit으로 handleSubmit함수를 걸어준다. 
        <input
          type="text"
          placeholder="Your name"
          value={this.state.author}
          onChange={this.handleAuthorChange} // input의 onChange속성으로 함수를 걸어준다. 
        />
        <input
          type="text"
          placeholder="Say something..."
          value={this.state.text}
          onChange={this.handleTextChange} // input의 onChange속성으로 함수를 걸어준다. 
        />
        <input type="submit" value="Post" /> 
      </form>
    );
  }
});

그럼 다시 commetBox에서 commetForm으로부터 onCommentSubmit이 일어났을때, 실행될 함수를 정의한다. 
var CommentBox = React.createClass({
  loadCommentsFromServer: function() {
    $.ajax({
      url: this.props.url,
      dataType: 'json',
      cache: false,
      success: function(data) {
        this.setState({data: data});
      }.bind(this),
      error: function(xhr, status, err) {
        console.error(this.props.url, status, err.toString());
      }.bind(this)
    });
  },
  handleCommentSubmit: function(comment) { // 실행될 함수 
  	 var comments = this.state.data; 
  	 comment.id = Date.now(); // data의 아이디로 현재 시각을 넣어준다. 
  	 var newComments = comments.concat([comment]);
  	 this.setState({data: newComments});
     $.ajax({
      url: this.props.url,
      dataType: 'json',
      type: 'POST',
      data: comment,
      success: function(data) {
        this.setState({data: data});
      }.bind(this),
      error: function(xhr, status, err) {
      	this.setState({data: comments}); // 에러가 나거나 느려서 서버로부터 응답이 오지 ㅇ낳더라도, 화면에는 새로운 comments를 넣어준다. 
        console.error(this.props.url, status, err.toString());
      }.bind(this)
    });
  },
  getInitialState: function() {
    return {data: []};
  },
  componentDidMount: function() {
    this.loadCommentsFromServer();
    setInterval(this.loadCommentsFromServer, this.props.pollInterval);
  },
  render: function() {
    return (
      <div className="commentBox">
        <h1>Comments</h1>
        <CommentList data={this.state.data} />
        <CommentForm onCommentSubmit={this.handleCommentSubmit} /> // onCommentSubmit함수에 CommentForm.handleCommentSubmit을 걸어준다. 
      </div>
    );
  }
});