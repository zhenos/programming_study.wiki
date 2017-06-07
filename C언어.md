*김종규 교수님 강의에서 발췌
### C언어의 변수와 데이터 타입
*pointer // 데이터 타입
포인터의 본질은 변수다. char, int, float와 똑같다. 하는 일이 pointing하는 일과 가장 관련이 깊을 뿐.
가리키고자하는 대상의 타입과 같이 명시해주어야 한다. 
int* p // 여기서 p는 무언가를 가리키면서 그 자체로 변수이다. 
char* c // 메모리에 들어가 있는 놈이 메모리에 들어있는 다른 놈을 가리키고 있다. 
.
.
.
int i = 3; 
int* p <- &i; // i의 주소값을 pointer변수 p에 넣어줌. 

c언어에서 switch 문을 쓸때 break; 문이 없으면 밑으로 죽 실행을 한다. 대신 'or'처럼 쓸 수 있다.

파일을 열 때
int open(const char* path, int oflag, ...); // ...으로 여러 개의 파라미터를 담을 수 있다. (운영체제마다 좀 다름) 
이러면 해당 함수의 리턴값으로 fd(파일 디스크립트)값이 넘어온다.
int read(int fd, voind* buf, size_t nbytes); // 여기서 void* buf는 원래 unsigned char의 포인터형이였다. 
*char와 byte는 같은데 char는 부호가 있고, byte는 없다(unsigned)

void* buf
unsigned char* buf // 이 타입으로 넘겨주지 않으면 warning이 뜨게 했는데, 언어개발자들이 너무 많이 떠서 void* 형이라는 것을 새로 만들었다. 

close(fd) // 파일 디스크립트를 인자로 주면 해당 파일을 닫음.

struct sockaddr_in // struct, 안에 내용
A_prefix ##family // 앞에 prefix라는 단어가 있으면 해당 단어를family로 바꾼다. 
typedef // type이름에 별명을 붙여주는 것
in_port_t // internet의 port type
sin_addr // socket의 internet address
char* p = malloc(100);  // 공간 잡아줄 때 100이라고 내부적으로 선언해줌. 
free(p);
