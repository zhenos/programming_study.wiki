### 파일 '가장 원초적인' 데이터베이스. DB없이 간단히 프로토타입 만들 때 좋다. 

### require('노드모듈'); // 이 require함수가 node_modules 폴더안에 들어있는 모듈을 리턴한다. 리턴된 값은 보통 변수에 담아 활용한다.
ex) var express = require('express');
var app = new express();

### 사용자 정의 모듈 만들기(nodejs)
그럼 남이 만든거 말고, 내가 만들어서 외부모듈처럼 끌어쓸 수도 있다. 이는 코드 가독성을 높여준다. 
만약 아래와 같은 코드가 있고, sum이라는 함수가 1000줄 정도 된다고 생각하면
```javascript
var sum = function(a, b){
    return a + b;
}
console.log(sum(1, 2)); // 실행부 
```

sum관련한 부분만 모듈화 시킬 수 있다. 
lib이라는 디렉토리를 만들고, sum.js를 생성한 후, 원 코드는 

```javascript
var sum = require('./lib/sum'); 
```
sum.js에서는
```javascript
module.exports = function(a, b){ // module.exports의 값에 넣어지면, 경로에 맞는 require구문과 맞물려 원코드와 같은 역할을 하게됨
    return a + b;
}
```

그럼 반대로 끌어쓰는 쪽에서는 보이지 않지만 모듈 내부에서만 작동하는 함수를 선언하려면 아래와 같이 쓰면된다. 
```javascript
function inner_sum(a,b){ // 이 함수는 모듈 밖에서 접근할 수 없다. 
    return a + b;
}
module.exports = function(a, b){ // 끌어다 쓰는 쪽에서 제공하고 싶은 함수를 여기에 return값으로 최종적으로 제공한다. 
    return _sum(a, b);
}
```
그럼 모듈이 여러개의 함수로 이루어진 경우에는 어떻게 해야하나? 
```javascript 
var cal = require('./lib/calculator');
console.log(cal.sum(1,2)); // 하위 객체로 접근하게 만들고, 
```

함수를 제공하는 모듈쪽 코드에서는
```javascript
module.exports.sum = function(a, b){ // exports의 하위 프로퍼티로 추가한다. 
    return a + b;
}

### app.set('views', '템플릿 엔진의 경로'); // 템플릿 엔진 파일 위치를 설정 

### body parser
클라에서 POST 방식으로 넘어온 데이터를 서버에서 파싱할 수 있게 해주는 것. 
ex)
```javascript
var bodyParser = require('body-parser');
app.use(bodyParser.urlencoded({extended:false}));
```
이렇게 설정해두면 
app.post 콜백함수 안에서 req.body.name(input태그의 name값으로 접근가능하다.)

### fs 기본 파일 쓰기
fs.writeFile(파일 위치, 데이터, 콜백함수(err){});

### 서버상 오류를 res값으로 주기
res.status(500).send('Internal Server Error'); // status(500은 서버쪽에 알려주는 것)

### 가변 라우터로 값반기(get)
```javascript
app.get('/root/:id', function(req, res){
    var id = req.params.id; // 위의 :id와 변수명이 일치해야함.
});
```

### node js  중복커드 제거하는 기본 방법
app.get에서 여러개의 패스를 넣을 수 있는 점을 착안해
```javascript
app.get(['topics', 'topics/:id'], function(req,res){
    if(req.param.id){//존재하면 js에서는 true로 인식
       // 다시 이 안에 if나 switch로 해당 아이디에 해당하는 코드로 분기처리 가능
    } else { // 없을 때 실행
    }
});
```

### 서버사이드 redirect
res.send 대신에 res.redirect('보내고 싶은 경로');

### 라우터 분리하기
보통 app.js에 각종 라우터들을 계속 추가하면 점점 겉잡을 수 없이 많아져서 유지관리가 어려워진다. 이를 분리하려면 먼저 Router라는 express내장 미들웨어를 사용해야한다. 
```javascript
var p1 = express.Router(); 
app.use('/p1', p1); // p1이하의 라우터는 p1객체에게 위임하여 처리하겠다는 뜻
router.get('/r1', function(req, res){
    res.send('p1/r1');
});
```
하지만 여기까지라면 오히려 코드의 복잡도는 늘어난 상태, 궁극적으로는 파일을 분리해줘야한다.
먼저 routes라는 디렉토리를 생성하고 p1.js를 생성한다. 그럼 app.js에서는 
```javascript
require('./routes/p1.js');
app.use('p1', p1); 
```
그리고 조심해야할 것은 이제 부터 새로 만들 p1.js에 다시 express객체를 생성해 줘야한다는 것이다. 해당 스콥안에는 express객체가 없으므로-
```javascript
var express = require('express');
var route = express.Router();
route.get('/r1', function(req, res){
    res.send('p1/r1');
});
module.exports = route;
```

그러나 이렇게 분리가 되면 p1.js는 완전히 고립되어 버린다. 즉, app.js에서 선언한 db객체 같은 걸 공유하지 못하는 상황, 이거나 app.js에서 로드한 다른 라이브러리 모듈에도 접근이 어려워진다. 이를 극복하기 위해 app객체를 해당 모듈에 인자로 보내준다. 
```javascript
var p1 = require('./routes/p1')(app); // 이런식으로 인자를 넘겨줄 수 있다. 
```
그럼 받는 쪽에서는,
```javasript
module.exports = function(app){ // 매개변수를 받는 무명함수를 하나 선언해주어 원 코드를 해당 함수 안쪽으로 집어넣고 route객체를 리턴
    var express = require('express');
    var route = express.Router();
    route.get('/r1', function(req, res){
        res.send('p1/r1');
    });
    return route;
}; 
```

### HTTP의 request header는 웹브라우져가 만들어서 보내주는 것. 반대로 responser header는 서버쪽에서 만들어서 웹브라우져에게 보낸다.

### COOKIE란 client쪽에 심겨지는(웹브라우져를 통해 메모리나 하드 어디엔가) 정적 데이터. 구글 크롬 secret페이지로 접속하거나, 개발자 모드에서 Resources 탭으로 들어간뒤 cookies 자원을 지워버리면 쿠키가 없어지는 걸 확인 가능(개발 테스트할 때 참고)

### 웹서버의 responser header에 Set-Cookie 프로퍼티 값을 보면 브라우져가 어떤 쿠키값을 저장하는지 명시되어 있다. 반대로 클라에서 넘어온 requset header의 Cookie프로퍼티를 보면 클라이언트가 보내온 쿠키값을 확인할 수 있다. 

### Node js 에서 COOKIE 구현

우선 쿠키를 구현하는 모듈인 cookie-parser라는 모듈을 npm으로 설치.

```javascript
var cookieParser = require('cookie-parser');
app.use(cookieParser); // app에서 쿠키 정보를 가진 요청이 들어오면 이제 해당 모듈이 미리 파싱해줌 

app.get('/count', function(req, res){
    if(req.cookies.count){ // 처음 접속시 쿠키값이 없으므로- 
        var count = parseInt(req.cookies.count); // 해당 쿠키값은 모두 string으로 오기 때문에 숫자의 경우 파싱해준다. 
    } else {
        var count = 0;
    }
    count = count++;
    res.cookie('count' , count); // response 헤더에 Set-Cookie프로퍼티 값을 지정(key-value형식) 
    res.send('count : ' + count); 
});
```

참고 : 쿠키의 갑은 같은 도메인 명 내에서만 작동한다. 

### 쿠키에 보안 설정하기

일단, 로그인과 관련된 정보는 쿠키를 사용하지 않는게 좋다. 그리고 암호화를 좀 더 완벽하게 하려면 결국 https 스펙으로 주고 받아야한다.

적용코드 
```javascript
app.use(cookieParser('next1234')); // 'next1234'라는 키값을 설정
```
나중에 서버쪽에서 이 값을 활용해 복호화한다. 
그리고 라우터에서 res, req의 헤더값들을 접근하거나 설정할 때 
res.cookie('count', count, {signed: true}); // 3번째 옵션 인자로 암호화가 참임을 알려준다.  
그리고 req.cookies.count와 같은 구문은 
req.signedCookies.count 프로퍼티로 접근하도록 바꾼다. 클라이언트에서 암호화되어 쿠키값을 넘길 것이기 때문에 이제 req헤더의 쿠키값을 읽을 때도 signedCookies프로퍼티로 접근하지 않으면 읽을 수 없다. 


### Cookie Vs. Session

기본적으로는 쿠키를 깔고, 더 많은 데이터(id, password 같은)를 캐싱하기 위해 존재하는 것이지 서로 경쟁구도가 아니다. 
일종의 server side 쿠키라고 볼 수도 있다.

우선 접속한 사용자의 session id만 cookie로 클라이언트쪽에 set-cookie하도록 하고 
나머지 실제 id, 비밀번호와 같은 데이터들은 서버측에 저장한뒤, 
session id만 서로 키값으로 공유해 실제 로그인 정보들을 해싱하는 방식이다. 

참고로 브라우져 개발자 도구의 네트워크 탭에서 
response header(서버측에서 보낸)의 set_cookie 프로퍼티의 값을 보면
cookie의 경우는 내가 보낸 count와 같은 
변수명이 그대로 노출되어 있는 반면(value는 암호화되어 있다고 할지라도 찜찜.),
session의 경우에는 set-cookie: connect.sid = ~lkfjklaQ#@$@ ~만 보내진다. 즉, session_id만 보낸 것. 

즉 세션방식에서는 같은 sid를 가진 브라우져라면 서버를 해당 클라이언트를 동일인이라고 간주한다. 

### Session을  node js에 적용하기

먼저 'express-session' 이라는 모듈을 npm 으로 설치.

```javascript
var session = require('express-session'); 
app.use(session({
    secret: '랜덤값 부여' // cookie 암호화 키값과 일치하도록 보통 설정 
    resave : false // 접속할 때마다 새로운 세션을 발급하지 않음(권장)
    saveUninitialized: true // 세션을 실제로 사용하기 전까지는 발급하지 않음(권장)
}));
app.get('count', function(req, res){
    req.session.count = 1; // 이 데이터는 connected.sid와 연결된다.
    res.send('hi session');
});
//그리고 다른 페이지에서 접속하더라도 sid만 있으면 해당 session 객체의 모든 하위 프로퍼티 데이터에 접근이 가능
app.get('temp', function(req, res){
    res.send('result: ' + req.session.count); 
});
//이렇게 /temp라우터로 접속하면 req.session.count값에 접근이 가능하다. 단 먼저 /count로 접속한 브라우져이여서 sid를 가지고 있다고 전제하였을 때.
```

count가 session에 의해 증가하도록 설정한 코드
```javascript
app.get('/count', function(req, res){
    if(req.session.count){
        req.session.count++;
    } else {
        req.session.count = 1;
    }
    res.send('cont = ' + req.session.count);
});
```

한편 session내 정보는 기본적으로 메모리에 저장된다. 그렇기 때문에 웹서버가 꺼지만, 저장되어 있던 세션정보들도 날라간다. 그런 이유로 redis와 같은 메모리 베이스드 데이터베이스를 사용하는 것. 


### Session을 이용한 간단한 로그인 어플리케이션 구현(실사용 하면 안되고 개념 이해만)

위에서 구현한 코드를 기본으로하여 '/auth/login' 페이지를 구현한다.
```javascript
app.get('/auth/login', function(req, res){
    var output = `
        <form action = "auth/login" method = "POST">
            <p>
                <input type = "text" name = "username" placeholder = "user-name">
            </p>
            <p>
                <input type = "password" name= "password" placeholder = "password">
            </p>
            <p>
                <input type = "submit">
            </p>
        </form>`;
    res.send(output);
}); 

그럼 받아줄 POST 라우터를 생성
그러나 POST 요청을 받아주려면 npm으로 body-parser를 설치한 후, 

```javascript
var bodyParser = require('body-parser');
app.use(bodyParser.urlencoded({extended:false});
```
그다음

```javascript
app.post('/auth/login', function(req, res){
    var username = req.body.username;
    var password = req.body.password;
    //원래는 여기서 데이터베이스가 들어와야 하지만 프로토타입이기 때문에 user객체를 하나 데이터로 박아둔다.
    var user = { 
        username = 'egoing',
        password = '111',
        displayName = 'nick name'
    };
    if(username === user.username && password === user.password){
        req.session.displayName = user.displayName; // 로그인에 성공하면 해당 세션값에 추가로 user객체의 displayName을 넣었다.
        redirect('/welcome'); //welcome 페이지로 리다이렉트
    }else{
        res.send('incorrect login info');
    }
});
```

리다이렉션된 welcome 페이지 구현
```javascript
app.get('/welcome', function(req, res){
    if(req.session.displayName){ //만약 로그인에 성공했다면 이 값이 들어있을 것이므로
        res.send(req.session + `<a href="/auth/logout'>logout</a>`); //실제 세션 객체를 확인해보면 displayname이 추가된 것을 볼 수 있다. 
    } else {
        res.send(`
            <a href="/auth/login">Login</a>
        `);
    }
});
```

로그아웃 라우터 구현
```javascript
app.get('auth/logout', function(req, res){//기본적으로 페이지 렌더해 주는 라우터가 아니라 서버로직만 실행 후 바로 리다이렉션 시킴
    //세션 정보를 먼저 지운다.
    delete req.session.displayName // delete라는 자바스크립트 명령어 
    //그 후 리다이렉션 
    res.redirect('/welcome');
});
```

### 세션정보를 파일로 저장하기
먼저 세션데이터를 파일로 저장해주는 npm모듈을 설치한다.
npm install session-file-store --save

그후,
```javascript 
var FileStore = require('session-file-store')(session); // 반드시 express-session 모듈 로드 후 사용, 종속 관계이다. 
```

그리고 세션 초기화 코드에 store프로퍼티를 추가한다.
```javascript
app.use(session({
    secret: 'next123',
    resave: false,
    saveUnintialized: true,
    store: new FileStore() // 이 때 웹서버의 root디렉토리에 session이라는 디렉토리가 생기고 거기에 ~~.json파일들로 세션정보들이 저장
    // *괄호안에 옵션객체를 넣을 수 있는데 자센한건 해당 모듈 홈페이지 메뉴얼 참조 
}));
```

### Mysql을 session데이터 베이스로 사용하기 

마찬가지로 'express-mysql-session'이라는 npm모듈이 필요하다. 
설치 후,
```javascript
var MySQLStore = require('express-mysql-session')(session);
app.use(session{
    secret: 'next123',
    resave: false,
    saveUninitialized: true,
    store = new MySQLStore({
        host:'localhost',
        port: 3306,
        user: 'root',
        password: '111',
        database: 'oz' // table은 해당 모듈이 'seesions'라는 테이블을 자동으로 생성해준다. 
    });
}));
```

그런데 이렇게 되면 DB입출력하는 시간동안 로그인이나 로그아웃후에 실행되어야할 코드들의 실행순서가 꼬일 수 있는 위험이 있다. 따라서 해당 구문들을
콜백함수를 이용해서 안전하게 바꿔준다.
```javascript
delete req.session.displayName //이렇게 되면 지우느라 시간이 걸리고 있으므로 
req.session.save(function(){ // mysql저장이 끝나면 실행될 콜백함수를 등록해주는 함수 session.save
    res.redirect('/welcome');
});
//마찬가지로 session객체에 어떤 값을 추가할 떄도
req.session.displayName = user.displayName;
req.session.save(function(){
    res.redirect('/welcome');
});
```

redis와 관련한 사용법은 구글에 'redis exrpess session store'정도의 키워드로 검색해서 알아낸 후 정리해볼 것.   


### 다중 사용자 자체 로그인 시스템 구현(세션사용)

먼저 최초 등록 페이지와 사용자를 받아줄 전역 배열 객체를 하나 만든다.
```javascript
var users = [
    {
        username : 'kim',
        password : '111',
        displayName : 'kim joong il'
    }
];

// 입력을 받을 페이지를 출력한 GET라우터를 생성
app.get('/auth/register', function(req, res){
    var output = `
        <h1> Register </h1>
        <form action = "/auth/register" method = "POST">
            <p>
                <input type = "text" name = "username" placeholder = "username">
            </p>
            <p>
                <input type = "text" name = "password" placeholder = "password">
            </p>
            <p>
                <input type = "text" name = "displayName" placeholder = "displayName">
            </p>
            <p>
                <input type = "submit">
            </p>
        </form>
    `;
    res.send(output);
});
```

그다음 받아줄 들어오는 정보를 받아서 users배열에 등록해줄 POST 라우터를 생성
```javascript
app.post('/auth/register', function(req,res){
    var uesr = {
        username = req.body.username,
        password = req.body.password,
        displayName = req.body.displayName
    };
    users.push(user); // 원래는 바로 추가하는게 아니라 이미 등록된 사용자인지 체크하는 로직도 필요
    req.session.displayName = req.body.displayName; // 로그인 상태로 만듦
    req.session.save(function(){
        res.redirect('/welcome');
    });
});

```

그리고 이전에 짰던 login POST 라우터를 users객체를 돌면서 각각의 유저의 정보와 대조해 처리하는 구문으로 아래와 같이 바꿔준다. 
```javascript
app.post('/auth/login', function(req, res){
    var username = req.body.username;
    var password = req.body.password;
    // 사용자가 있는지 확인하고, 그 사용자의 비밀번호가 맞는지 확인 
    for(var i = 0; i < users.length; i++){
        var user = user[i];
        if(username === user.username && password === user.password){
            req.session.displayName = user.displayName; // 로그인이 정상이면 가지고 있던 user의 displayName을 세션정보에 추가하여 로그인된 상태로 만든다. 
            return req.session.save(function(){ // 여기서 왜 return이 들어오는지 이해불가, 빼고 코드실행 해볼 것.
                res.redirect('/welcome');
            });
        }
    }
    res.send('wrong input');
});
```


### 자체로그인 구현한 코드에 비밀번호 보안 기능 추가하기(단방향 암호화 방식)
먼저 'md5' npm모듈을 설치
```javascript
var md5 = require('md5');
var encryptedPassword = md5('평문 비밀번호'); // 이렇게 하면 암호화된 텍스트가 리턴
var user = {
   password: encryptedPassword // 이런식으로 암호화된 비밀번호를 입력해서 저장함으로써 암호가 평문으로 저장되는 것을 방지
}
```

그럼 다시 로그인시 암호가 맞는지 비교하는 코드의 구문에 대한 변경이 필요한데
```javascript 
md5(password) === user.password 
``` 
이런식으로 변경

문제는 이 정도 암호화의 경우 웹에서 검색해봐도 간단히 해킹당할 수 있는 방법이 나온다는 것. 그럼 어떻게 해야하나
그래서 salt라는 값을 이용해서 암호화 하는 방식을 비꼰다. 

```javascript 
var salt = "lejflakjdfsl!@#!@$"; // 뭔가 본잡한 텍스트를 정의해두고
md5(password + salt); // 이런식으로 문자열끼리 더해서 암호화
```
이건 해킹이 어렵다 이렇게 출력된 값을 db등에 저장하고 로그인시 비교구문을
```javascript
md5(password + salt) === user.password 
```
으로 바꾼다. 그러나 이런 방식에도 한 가지 문제가 있는데 다른 사용자간 같은 비밀번호를 사용할 경우, 한 명이 해킹당했을 때,
같은 비밀번호를 사용한 다른 사용자도 해킹당할 수 있는 문제가 있다. 그래서 user객체에 아예 salt프로퍼티를 추가하고, 매번 다른 salt값을
랜덤으로 발급하여 저장해준다. 
```javacript
md5(password + user.salt) === user.password
```

그러나 요새는 md5를 암호화로 사용하지 않는다. (내부 로직에 보안에 취약한 부분이 있기 때문)
그래서 실무적으로는 sha방식을 사용한다. 적용하기 위해 npm 'sha256'이라는 모듈을 인스톨.
```javascript
var sha256 = require('sha256');
function ecn(password, salt){ // 함수로 만들어서 재사용
    return sha256(password + salt);
}
```

참고 : 키스트렛칭? salt를 이용하여 암호화한 텍스트를 또 다른 salt값을 이용해 재귀적으로 몇천번 돌려버리는 방식


그러나, 실무적으로는 이런 일련의 로직을 해주는 모듈이 있다. 
npm으로 pbkdf2-password 설치 
```javascript
var bkfd2Password = require("pbkdf2-password");
var hasher = bkfd2Password(); // 사용하는 해셔객체가 pbkdf2로 정의되었음을 알려줌
var opts = {
    password: "평문암호문" // 실제로 사용할 때는 register단에 등록할때 바로 암호화해버린 후 저장
};
hasher(opts, function(err, pass, salt, hash){
    console.log(err,pass,salt,hash); // 이렇게 찍어보면 ,pass는 내가 입력했던 평문의 password, salt는 자동생성, hash값은 그 salt를 이용해 자동생성된 문자열을 출력해준다. 
});
```

여기서 결과로 나온 해쉬값을 user객체의 password 프로퍼티 값으로,
salt는 user객체의 salt값으로 register로직에서 저장해준다. 

실제로 레지스터 라우터 로직 코드는 아래와 같이 변경하면 된다. 
```javascript
app.post('/auth/register', function(req, res){
    hasher({password:req.body.password}, function(err, pass, salt, hash){
        var user = {
            username : req.body.username,
            password : hash,
            salt : salt,
            displayName : req.body.displayName
        };
        users.push(user);
        req.session.displayName = req.body.displayName;
        req.session.save(function(){
            res.redirect('/welcome');
        });
    });
});
```

그 다음 로그인 체크 로직을 위한 라우터 코드는 아래와 같이 변경
```javascript
app.post('/auth/login', function(req, res){
    var username = req.body.username;
    var password = req.body.password;
    for(var i = 0; i < users.length; i++){
        var user = users[i];
        if(username === user.username){
            return hasher({password:password, salt:user.salt}, function(err, pass, salt, hash){ //콜백함수의 실행순서를 보장받기 위해 return을 앞에 붙임
                if(hash === user.password){
                    req.session.displayName = user.displayName;
                    req.session.save(function(){
                        res.redirect('/welcome');
                    });
                } else {
                    res.send('wrong input');
                }
            });
        }
    }
});


### PASSPORT(내외부 인증 통합관리 모듈)을 이용하여 로그인 시스템구현하기

이걸 쓰는 이유는, 구글, 페이스북과 같은 외부회사의 로그인 위임 시스템을 이용할 경우, 코드가 제각각이 되어버린다. 
passport는 이걸 통합시켜 주는 라이브러리이지만, 대신 초기 도입할 때 복잡도가 높아진다. 

먼저 설정하는 코드는
```javascript
var passport = require('passport');
var LocalStrategy = require('passport-local'), Strategy); // 자체 로그인 시스템을 사용할 경우에 passport 하위 라이브러리 모듈인 passport-local을 npm으로 설치해주고 만찬가지로 로드시켜야한다. 쓰지 않는 로그인 시스템까지 한꺼번에 로드할 필요없이 하기위해 분리시켜 놓은 흔적. facebook로그인을 쓰고 싶다면 passport-facebook을 설치하고 로드해준다. 

// 그리고 미들웨어 설정을 해주는데, 여기서 미들웨어란 요청이 라우터에 가기전에 거치는 일종의 필터역할이라고 이해하면 편하다. 요청객체 자체를 npm 모듈중에 미들웨어가 필요한 경우 해당 필터를 끼워 그 모듈이 사용할 수 있는 요청객체로 바꿔주는 역할인 것이다. 
app.use(passport.initialize());
app.use(passport.session()); // 이구문은 반드시 app.use(session({})); 구문보다 앞서야한다. 그래야 해당 passport 미들웨어를 거쳐 알맞게 가공된 session객체에 passport로직이 접근할 수 있을테니-
```

그 후 입력을 받는 view 페이지의 form하위 input 태그 name을 반드시 id의 경우 'username'으로, password는 'password'로 설정해야 passport라이브러리가 이를 찾아서 접근할 수 있다. 

그 후 이걸 받아줄 '/auth/login' POST라우터를 passport.js에 맞게 아래와 같이 수정한다.
```app.post('/auth/login', passport.authenticate(//passport.authenticat는 일종의 미들웨어로 콜백함수를 리턴하여 해당 함수가 이 라우터의 콜백함수가 된다. 
    'local', // passport가 가진 로그인 전략중에 loacl이라는 인증전략을 실행하라는 인자를 전달 
    {
        successRedirect : '/welcome',
        failureRedirect : '/auth/login',
        failureFlash : false // 인증에 실패했습니다라는 메시지를 클라이언트에 줄지 말지에 대한 여부 
    }
));

// 그럼 해당 authenticate의 인자로 넣어준 local strategy로직에 대한 설정을 아래와 같이 해준다.
passport.use(new LocalStrategy( // 이게 위에서 passport.authenticate 하위 'local'인자가 바라보는 인증함수
    function(username, password, done){
        var username = username;
        var password = password;
        for(var i = 0; i < users.length; i++){
            var user = users[i];
            if(username === user.username){
                return hasher({password:password, salt:user.salt},
                    function(err, pass, salt, hash){
                        if(hash === user.password){
                            done(null, user); // 성공할 경우 성공값(user객체)을 리턴하는 done이라는 콜백함수를 실행
                        } else {
                            done(null, false);
                        }
                    }
                );
            }
        }
        done(null, false);
    }
});

// 이렇게 되었을 때 로그인이 성공,즉 done함수의 두번째 인자가 user객체 였다면 serializerUser의 콜백함수가 실행된다. 
passport.serializeUser(function(user, done){ // 이리로 user객체가 들어옴
    done(null, user.username); // 해당 유저 객체의 식별자를 2번째 인자로 넣어준다. 만약 변수명을 id로 설정했다면 user.id 그럼 그 값을 passport가 내부적으로 session에 저장한다. 
}); 

// 그리고 클라이언트측에서 받아온 세션정보를 재인증하는 역할은 아래의 deserializerUser 함수가 맡는다.
passport.deserializerUser(function(id, done){ 
    for(var i = 0; i < users.length; i++){
        var user = users[i],
        if(user.username === id){ // 해당 아이디가 존재한다면
            return done(null, user); // user 객체를 반환하고 이 객체를 passport가 내부적으로 req 객체의 하위 프로퍼티로 추가시켜준다. 
        }
    }
});
```

이렇게 해두면 나중에 올바른 session정보를 가지고 접속(또는 새로고침)을 했을 때 deserializerUser함수만 실행된다. 
그럼 get 요청으로 구성된 /welcome 라우터를 passport에 맞게 변경해보자

```javascript
app.get('/welcome', function(req, res){
    if(req.user && req.user.displayName){ // deserializerUser함수가 제대로 인증되었다면 request에 user객체가 추가되었있을 것이므로 
        res.send(`
            <h1>Hello, ${req.user.displayName}</h1>
            <a href:"/auth/logout">logout</a>
        `);
    }
    // 이하 이전 코드와 동일 
});
```

마찬가지로 회원가입즉시 로그인 되는 부분도 변경해보자

```javascript
//'/auth/register' POST 라우터 코드로 간 후 
users.push(user) 밑에 
req.login(user, function(err){ // login함수는 passport가 제공한 함수 마찬가지로 serializerUser함수에서 반환될때 req객체에 추가됨
    req.session.save(function(){ // 해당 user객체를 로그인 세션정보에 추가함으로서 로그인 시켜버림 
        res.redirect('/welcome');
    });
});
```

그럼 마지막으로 로그아웃 로직도 passport에 맞게 변경
```javacript
app.get('/auth/logout', function(req, res){
    req.logout(); //passport가 제공하는 logout함수 세션에서 user 객체를 지우는 동작이 포함되어 있다. 
    req.session.save(function(){ // 현제의 상태를 req객체의 세션정보에 저장 
        res.redirect('/welcome');
    });
});
```

### Passport.js를 활용해서 Facebook Login구현
Federation Authentication이란 외부 서비스에서 인증을 해주는 방식을 말한다. 이것의 이점은 로그인과 관련한 사용자 정보를 가지고 있을 필요가 없이, 사용자에 대한 간단한 식별정보만 데이터베이스에 가지고 있으면 되기 때문에 해킹으로부터 그만큼 자유롭다. 

1. 먼저 사전에 페이스북 개발자 페이지에서 만들고자 사이트 url주소를 활용해 app을 하나 생성한다. 
2. 생성된 appId, appSecret정보를 잘 적어둔다.(App secret은 절대 노출하면 안됨)
3. passport 모듈을 설치한다 (npm install passport-facebook --save) 
설치 후, 서버에서 로드
```javascript
var FacebookStrategy = require('passport-facebook');
```
4. clinet 페이지 html에다가 
```html
<a href = "/auth/facebook">Facebook</a>
```
그리고 이걸 받아줄 서버족 라우터를 생성
```javascript
app.get('/auth/facebook', // 자체로그인과는 달리 post방식도 필요없이 get방식으로 받음
    passport.authenticate(
        'facebook'
    )
);
```
그리고 FacebookStrategy를 Passport객체에 미들웨어로 등록한다. 
```javascript
passport.use(new FacebookStrategy({
        clientID: 'appid',
        clientSecret: 'app secret',
        callbackURL: '/auth/facebook/callback' // 로그인 절차 후 결과를 보낼 url
    },
    function(accessToken, refreshToken, profile, done){ // profile, done에서 주로 페이스북 사용자 정보를 추출
        // 여기에 페이스북이 넘겨준 정보를 가지고 자체 서버에 저장할 로직을 구현 
    }
});
```
그럼 해당 앱아이디 등을 받아서 페이스북이 로그인에 대한 결과를 보내주는데, 해당 인증을 완료한 결과를 받아줄 callbackURL라우터를 생성한다.
```javascript
app.get(
    '/auth/facebook/callback', // 이 라우터가 실제로 사용자에 대한 구체적인 정보를 받을 수 있다. 
    passport.authenticatie(
        'facebook',
        {
            successRedirect: '/',
            failureRedirect: '/login',
        }
    )
);
```

5. passport 미들웨어 설정의 콜백함수를 커스터마이징 하여 페이스북으로 받아온 유저정보를 서비스데이터 베이스에 저장하는 로직을 추가
```javascript
passport.use(new FacebookStrategy({
        clientID: 'appid',
        clientSecret: 'app secret',
        callbackURL: '/auth/facebook/callback' // 로그인 절차 후 결과를 보낼 url
    },
    function(accessToken, refreshToken, profile, done){ // 여기서 profile의 id값이 facebook계정의 고유 식별자이다. 
        var authId = 'facebook:'+ profile.id;
        //이미 존재하는 사용자인지 체크
        for(var i = 0; i < users.length; i++){
            var user = users[i],
            if(user.authId === authId){
                return done(null, user); // 코드가 뒷줄이 더 실행되지 않게 return 해버림
            }
        }
        var newUser = {
            'authId' : authId,
            'displayName' : profile.displayName
        };
        users.push(newUser);
        done(null, newUser);
    }
});
```
근데 local login에서는 username으로 식별했는데, 여기서는 authId를 쓰고 있으니, 기존의 유저객체에도 authId를 추가하고, 관련코드들을 변경한다.
ex) authId : 'local:' + req.body.username;
그리고 passport.serializeUser함수에 들어가는 식별자 값을 user.authId로 변경
```javascript
passport.serializeUser(function(user, done){
    console.log('serializeUser', user);
    done(null, user.authId);
});
```
deserializeUser함수도 마찬가지로 변경
이렇게 되면 일단 facebook을 이용해 로그인 및 회원가입되는 기본 로직은 돌아가는 것.
그 외에 다른 정보들을 유저객체에 넣고 싶으면, 페이스북으로부터 (그리고 가입하는 유저로부터) 해당 정보를 사용하는 것을 허가 받아야한다. 
/auth/facebook 라우터에 받고 싶은 프로퍼티들을 설정한다.
```javascript
app.get(
    "/auth/facebook",
    passport.authenticate(
        'facebook',
        {scope:'email'} // 이런식으로 추가한다. 자세한 프로퍼티 리스트는 https://developers.facebook.com/docs/facebook-login/permissions를 참고할 것 
    )
);
```
근데 이렇게 해도 이상하게 profile에 email값이 넘어오지 않는다. 이건 미들웨어설정에 따로 해주어야 돌아간다.
```javascript
passport.use(new FacebookStrategy({ // 여기에 profileFields값 설정을 추가
    clientId:'',
    clientSecret:'',
    callbackURL:'/auth/facebook/callback',
    profileFields:['id', 'email', 'gender', 'name', 'displayName']
    },
```
참고로 넘어오는 email값은 해당 메일이 다수일지도 모른다는 페이스북의 정책탓에 profile.emails[0].value 이런 식으로 접근해한다. 
이상 끝. 