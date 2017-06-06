문자끼리 더할 때 '+'대신 '.'을 쓴다. 

문자열 안에 ''를 쓰고 싶을 때는 ""을 섞어쓴다. (또는 \를 붙인다.)

콘솔 출력명령 : echo or print

변수선은은 $표시를 쓴다. ex) $a = 1;

주석은 '#'으로 표현한다. //, /* */ 도 물론 가능.

비교연산자 ==, !=

var_dump(값) : 해당 값의 타입체크 


###입력과 출력

클라이언트 입력
http://주소/파일명.php?id=k8805&pw=1234
이라고 접속한 후, 

<?php
  echo $_GET['id']; // 사용자가 입력한 id값을 받는 서버쪽 구문, app.get이랑 유사
  echo $_GET['pw'];
>?

그러나 key와 val값을 url에 직접 적지 않는다. 이때 사용하는 것이 form태그 

<form method="post" action="타겟.php"> 
  <input type="text" name="id" />
  <input type="text" name="password" />
  <input type="submit" />
</form>

그럼 서버측코드
<?php 
  echo $_POST['id'].','.$_POST['password'] // id인 값중에서 'post'방식으로 보내는 것을 받는다. 
/>

post는 주소줄에 url이 추가로 붙지 않는다. 보안성이 좋다. 
*user-agent는 웹브라우져의 다른말.

그럼 언제 GET을 쓰고 언제 POST를 쓰면 좋을까?
GET // 세부페이지 요청시, 이런 주소를 post방식으로 처리한다면 SNS공유할떄 존재하지 않는 url로 공유되어버려서 오히려 문제. 
POST // 로그인, 감추어져야할 정보


### 조건문 
<?php
  if(true){
    echo 'result : true';
  } else {
    echo '1';
  }
?>

php에서의 &&연산자 'and', || 연산자는 'or'를 쓴다. 
그리고 자바스크립트와 마찬가지로 정확한 타입을 포함한 비교로는 '==='을 사용

### php boolean의 대체제
false 대신 '0' , true 대신 '0'아니 아닌 다른 숫자를 넣으면 php가 자동으로 형변환하여 값을 맞게 넣어준다. 

### 반복문
while(조건){
  코드
}

### 함수 

ex)
<?php
  function numbering(){
    $i = 0;
    while($i < 10){
      echo $i;
      $i++;
    }
  }
  numbering();
?>

retrun문 포함
function get_member(){
  return 'egoing';
}

echo get_mumber(); // 하면 echo에 리턴값이 대입된다. 

인자포함
function get_argument($arg){
  return $arg;
}

echo get_argument(1);

php함수에는 인자에 기본값을 넣어줄 수 있다.
ex)
function get_arguments($arg1 = 100){
  return $arg1;
}
echo get_arguments(1);
echo ',';
echo get_arguments();


### 배열
$ArraySample = Array("1", "2"); // []를 쓸수도 잇는데 php 5.4버전 이후부터 가능
$ArraySample[0] // 1이 출력

함수를 통해 배열을 리턴할 수도 있다. 

배열의 크기를 알아내는 함수 ex) count(ArraySample); //2
배열에 원소추가 ex) array_push($ArraySample, '3');
배열에 여러개의 원소 추가 ex) $ArraySample = array_merge($ArraySample, ['4', '5']);
배열 시작점에 원소 추가 ex) array_unshift($ArraySample, '6');
배열의 첫번째 원소 삭제 ex) array_shift($ArraySample);
배열의 마지막 요소 제거 ex) array_pop($ArraySample); 
알파벳이나 1,2,3순으로 배열 정렬 ex) sort($ArraySample);
역순으로 정렬 ex) rsort($ArraySample); 

### PHP hash구조(연관) 배열(key, val 값으로 이루어짐)
ex)
$arr = array('A' => 10, 'B' => 20, 'c' => 30);

값을 가져올 때
ex) echo $arr['A'];

해당 배열 구조를 이용한 반복작업
foreach($grades as $key => $value){
  echo "key : {$key} value : {$value} <br/>";
}

### 다른 php를 해당 php파일에 로드하기(include)

include 'other.php';
welcome(); // 이 녀석은 other.php안에 있음

그런데 이럴 경우 2개 이상의 php파일을 로드했을 때 네이밍이 겹치는 경우가 생길 수 있다. 이 경우 '네임스페이스'를 부여한다. 
a.php 파일안에
namespace language\en;
function welcome(){
  return 'hello world';
}

b.php 파일안에는
namespace language\ko;
function welcome(){
  return '안녕하세요';
}

사용하는 쪽 에서는
require_once 'a.php';
require_once 'b.php';

echo language\en\welcome();
echo language\ko\welcome();


혹은 하나의 파일에 복수의 네임 스페이스를 지정할 수 있다. 
ex)
namespace language\en;
function welcome(){
  return 'hello';
}
namespace language\ko;
function welcome(){
  return '안녕';
}


