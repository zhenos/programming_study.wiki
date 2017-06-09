### 객체 
객체는 배열과 기본적으로 같다고 생각하고, index에 정해진 숫자가 아니라 커스텀 문자열을 넣을 수 있는 배열이라고 생각하면 편하다.
즉 key, value 방식으로 map과 같은 자료구조이다. 

```javascript
var obj = {'kim':10, 'lee':15};
console.log(obj['kim'];//이는 console.log(obj.kim); 과 같다.
```

### 객체 + 반복문
코딩을 하다보면 객체에 반복문을 써서 모든 인자에 접근해야할 필요가 생긴다. 하지만 배열과 달리 객체는 인덱스가 없기 때문에 for in 구문으로 접근해야한다. 
```javascript
for(key in obj){
    console.log(obj[key]);
}
```

### 객체의 내포구조 (인셉션화)
이와 같은 객체의 특징을 이용해서 이중 삼중으로 된 객체 구조나, 함수를 포함한 객체를 선언할 수 있다. 
```javacsript
var obj = {
    'innerList' : {'kim':10, 'lee':15},
    'innerFunction' : function(){
        for(var name in this.innerList){ //여기서 this는 obj를 가리킨다.
            console.log(name, this.innerList[name]);
        }
    }
};

obj['innerList']['kim]; // 내장 객체의 키값 조회후 value값 리턴 
obj['innerFunction'](); // 내장함수 실행
```

### 모듈화
생각해보면 js파일 따로 만들어서 해당 파일에 전역변수로 함수를 하나만 할당한 후, html에서 로드하면 그게 일종의 모듈화다
너무 어렵게 생각하지 말자 - 비슷하게 노드js에서는 
```javascript
var a = require('/b.js');
```
와 같은 방식으로 로드할 수 있다. 그럼 라이브러리와 모듈의 차이는 무엇인가? 비슷한 개념이지만 모듈쪽이 좀 더 부품이라는 의미에 가깝다. 
물론 둘다 메인 로직과 분리시켜서 얻는 장단점을 똑같이 가지고 있다. 대표적인 라이브러리로는 jQuery

### 자바스크립트의 객체지향
자바스크립트의 객체지향은 다른 언어의 객체지향과 일단 다르다는 점을 알고 들어가야한다. 

먼저 객체를 좀 쉽게 다른 의미로 생각해보면 어떨까. 어감으로 들려오는 객체라는 느낌은 너무 추상적이고 코딩으로부터 먼 느낌이다. 
우선은 객체란 관련있는 변수와 메소드를 묶은 하나의 단위를 객체의 기본 단위로 생각하자. 그 편이 좀 더 현실적으로 와닿는다.
즉 일족의 묶어주는 껍데기, 상자라고 생각하는게 더 편할듯하다. 객체의 목적은 그럼 무엇일까? 바로 부품화다. 
부품화가 없다면 아이폰이 고장났을 때, 흔히 겪는 문제처럼 일부만 수정해도 될 일을 전체로 리퍼받아야 한다. 

또한, 제대로 된 부품이라면 그것이 어떻게 만들어졌는지는 몰라도 사용법만 알면 쓸 수 있어야 한다. 즉, 사용자가 알 필요가 없는 로직을
내부로 숨기고, 사용자에게 인터페이스만 노출시킨다. 인터페이스는 중요하다. 사용자에게 노출되는 인터페이스도 중요하지만 다른 부품과 연결되는
부분의 인터페이스 또한 중요하다. 

### 생성자와 new
객체의 가장 기본적인 예는 아래와 같다.
```javascript
var person = {
    'name' : 'kim', 
    'introduce' : function(){
        return 'My name is ' + this.name;
    }
}
console.log(person.introduce());
```

그런데 만약 사람을 추가하여 또 다른 사람을 담을 객체가 필요하게 된다. 그러면 코드복붙을 해야하는데 이래서는 객체화 시킨 의미가 없다.
이때 생성자를 이용한다. 생성자 역시 일종의 함수로서 그 역할이 객체를 만들어서 리턴해줄 뿐이다. 

```javascript
var obj = new Person(); // 이때 Person()이라는 함수는 new를 만나게 되면 빈 객체를 리턴해서 보내준다. 
```
java에서는 생성자가 클래스 내부에 존재하지만 자바스크립트의 생성자는 클래스라는 개념이 없기 때문에 전역에 선언된 것처럼 어디에도 존재한다.
그래서 이를 응용하여 위 코드를 개선해 보면
```javascript
function Person(name){ // 일종의 클래스 역할을 하게될 함수를 먼저 정의.
    this.name = name;
    this.introduce.function(){
        return 'My name is' + this.name;
    }
} 

var p1 = new Person('kim');
var p2 = new Person('lee'); 
```
즉 생성자를 이용하면 객체의 초기화를 시켜 각 상황에 알맞은 인스턴스 객체를 받을 수 있다. 
(참고)자바스크립트에서의 객체는 사실 전역객체(브라우져는 window, 노드에서는 global객체)의 하위 프로퍼티로 추가되는 것이다. 

### this
this는 결국 함수 호출 맥락이다. 이는 함수와 객체의 관계가 느슨한 자바스크립트에서 이 둘을 연결시켜주는 역할을 한다. 
```
function func(){
    if(window === this){
        console.log("this is window");
    }
}
// 라고 정의하고 실행시키면 함수 안에서의 this가 window객체를 가리키고 있음을 확인할 수 있다. 
```
반대로 객체 내부에 정의된 함수(메서드)에서의 this는 어떻게 될까? 거기서는 this가 부모 객체를 가르킨다. 
즉 어떤 함수가 어느 객체에도 소속되어 있지 않다면 최상위 객체인 window객체를 가리키고, 소속되어 있다면 해당 객체를 가리키게된다. 
아래 코드를 보면 좀 더 분명히 이해가 가능하다.
```
var funcThis = null;
function Func(){
    funcThis = this;
}

var obj1 = Func(); // 전역(window)에 들어있던 함수 Func가 obj1 객체로 복사됨. 이때 this는 당연히 window
if(funcThis === window){ 
    console.log("window"); 
} 
var obj2 = new Func(); // 생성자 함수를 통해 새로운 객체인 obj2가 만들어졌고, 여기서 this는 obj2
if(funcThis === obj2){
    console.log('object2');
}
```

좀 더 깔끔하게 this를 정리하면
this는 아래의 3가지 경우를 제외하고 언제나 전역 객체를 가리키는 것이 기본이다. 
1. window가 아닌 어떤 특정한 객체의 자식함수 내의 this는 그 객체의 자식으로 실행되었을 때에만 해당 객체를 this로 갖는다. 
```
var counter = {
    val : 0,
    increment : function(){
        this.val++;
    }
}; 
counter.increment(); // 이러면 counter객체의 val값이 증가한다. 
var inc = counter.increment
inc(); // 이렇게 실행하면 this가 window객체가 되기 때문에, 현재 window객체 아래 val이라는 변수는 선언되지 않았으므로 counter객체안의 val값은 아무런 영향이 없다. 
```

2. new 연산자로 생성된 function의 영역에서의 this는 새로 생성된 객체 바로 그 자신이 된다. 
```javascript
function F(v){
    this.val = v;
}
var f = new F("this is value"); 
console.log(f.val); // 여기서 this는 자기자신이므로 this.val은 곧 f.val, 여기에 v값으로 받은 인자로 'this is value'가 f.val값으로 들어가고, 해당 값이 출력된다.
console.log(val) // 현재 전역에 val은 선언되지 않은 상태이므로 Reference error
```

3. call이나 apply의 첫번째 인자로 명시된 객체가 this가 되는 경우 
```
function add(x, y) {
    this.val = x + y;
};

var obj = {
    val: 0
};

add.apply(obj, [2, 8]); // obj.val은 10
add.call(obj, 2, 8); // obj.val은 10
```

apply의 개념에 대해 좀더 알기 쉬운 코드의 예는 아래와 같다. 
```javascript
var o = {}
var p = {}
function func(){
    switch(this){
        case o :
            console.log('this is o');
            break;
        case p :
            console.log('this is p');
            break;
        case window :
            console.log('this is window');
            break;
    }
}
func(); // window
func.apply(o); // o
func.apply(p); // p
```

보통 객체지향에서 메서드는 객체가 주인이고 메서드는 slave 개념인데 반해 함수가 1급 객체인 자바스크립트에서는 객체에 종속되지 않은 함수가 
객체 밖에 거의 대등한 객체로서 존재하고, 해당 함수를 apply나 기타 방법을 통해 해당 객체내의 메서드로 호출된 이후에만 기존의 객체-메서드
관계가 성립된다. 


###상속
어떤 객체(변수, 메서드 포함)의 특성을 그대로 물려받은 새로운 객체를 만들 수 있다. 그럼 그 어떤 객체는 부모객체가 되고 물려받은 아이는 자식객체라고 볼 수 잇따. 근데 부모가 자식이 똑같을 뿐이라면 상속받을 이유가 없다. 맥락에 맞게 상속받거나, 상속받지 않을 수 있어야 한다. 

```javascript
function Person(name){
    this.name = name;
}
Person.prototype.name = null;
Person.prototype.introduce = function(){
    return 'My name is ' + this.name;
}

function Programmer(name){ // 자식 생성자 함수
    this.name = name;
}
Programmer.prototype = new Person(); // 상속을 받음 
var p1 = new Programmer('egoing');
console.log(p1.introduce()); // Programmer 객체에는 introduce 메서드가 없지만 Person객체를 상속받았기 때문에 작동한다.
```

new로 어떤 객체를 생성해서 다른 값에 넣으면 그 객체의 prototype 프로퍼티에 들어있는 변수나 메서드가 해당 값으로 들어간다. 
그럼 어떤 객체를 상속받은 후, 새로운 기능을 추가하려면 어떻게 해야하나?
Programmer.prototype = new Person(); 으로 초기화한 후, 추가하고자 하는 기능을 해당 객체의 prototype 프로퍼티에 집어넣으면 된다.
```javascript
Programmer.prototype.coding = function(){
    return "hello world";
}
```
그럼 인스턴스 객체에서 p1.coding()으로 접근 가능.

###Prototype 이란?
자바스크립트라는 언어와 일반적인 객체지향 언어의 주된 차이가 이 prototype이다. 
다중상속 관계를 나타내는 아래의 간단한 코드를 먼저 보자.
```javascript
function Ultra(){}
Ultra.prototype.ultraProp = true;

function Super(){}
Super.prototype = new Ultra();

function Sub(){}
Sub.prototype = new Super();

var o = new Sub();
console.log(o.ultraProp); // true
```
그럼 이 관계들은 prototype 프로퍼티들로 연결되어 있다고 볼 수 있는 그런 걸 prototype chain이라고 한다.
만약에 해당 값을 하위 객체들에서 재정의 할 경우,
ex) sub.prototype.ultraProp = 2;
라고 넣으면 가장 하위에서 재정의한 값이 해당 객체의 값으로 지정된다. 

참고) Sub.prototype = Super.prototype 이런 식으로 new를 이용하지 않고 넣어버리면, 자식 부모가 같으 메모리 공간을 바라보게 되어
로직이 꼬일 수 있다.(자식값을 바꾸는 데 부모가 영향을 받는 현상이 일어난다.)


###표준내장객체(Standard Built-in Object)
자바스크립트가 기본적으로 가지고 있는 객체들을 의미한다. (일종의 API)
Object, Function, Array, String, Boolean, Number, Math, Date, RegExp 
이 외에 브라우져단이나 nodejs같이 실행환경에서 제공하는 객체가 있다. 

이 내장 객체를 조금 변경해서 다른 객체로 만들어 쓸 수 있다. 
```javascript
var arr = new Array('seoul', 'new york', 'pusan');
//그럼 이 배열에서 임의의 하나를 랜덤하게 뱉는 함수가 필요하다고 가정해보자.
function getRandomValueFromArray(arr){
    var index = Math.flooer(arr.length * ( Math.random());
    return arr[index];
}

```
이 기능을 배열의 기본 기능으로 추가하고 싶다면 아래와 같이 변경한다.
```javascript
Array.prototype.random = function(){
    var index = Math.floor(this.length * Math.random()); // 여기서 this는 new로 생성된 array
    return this[index];
}

var arr = new Array('seoul', 'new york'); //이렇게 하면 prototype 프로퍼티와 new 생성자 키워드 로직 덕분에 이렇게 생성된 배열은 random이라는 메서드를 가지게 된다. 

```

### 배열에서 push vs concat
push는 일반적으로 해당 배열을 직접건드리는 것이라 위험하다. concat이 원래 배열의 복사본을 이용해 대체하는 방식이라서 안전하다. (by ray)

###