루비는 기본적으로 객체지향 언어이다. 

새로운 객체를 생성하는 예는 

     item1 = LineItem.new

로 정의한다. 

해당 객체에 값을 설정하는 것은
     line1.quantity = 1
     line1.state = "good"

## 루비의 변수 명명 규칙
지역변수, 메서드 매개변수, 메서드 이름은 모두 소문자나 밑줄(_)로 시작해야한다. 
인스턴스 변수는 @기호로 시작한다. 
즉, 카멜 표기법보다는 line_item으로 쓴다. 

레일즈에는 심벌이라는 개념이 있다. 
심벌은 변수명처럼 보이지만 이름 앞에 :(콜론)이 붙는다. 
이는 문자열 리터럴(string literal)을 상수(constant)로 바꾸는 것이다. 
다른 말로 하면, 콜론을 '~라고 불리는 것'이라고 했을때, :id는 'id라고 불리는 것'이다. 
즉, 일종의 id역할을 한다. 대상을 식별하기 위해 심벌을 사용하는 것이고 특히 해시함수 관련해서 많이 사용한다. 

     redirect_to :action => "edit", :id => params[:id]


## 메서드
메서드의 기본 구조는 다음과 같이 정의한다.

     def say_goodnight(name)
       result = "Good night, " + name
       return result
     end

메서드 호출은 다음과 같다.

     puts say_goodngiht("Marray") // 여기서 puts은 console.log와 같다. 

왜 puts은 괄호가 없는가? 레일스 애플리케이션에서는 보통 복잡한 식과 관련한 대부분의 메서드 호출은 소괄호를 쓰고, 명령이나 선언처럼 보이는 메서드 호출은 소괄호를 생략한다. 

위의 메서드에서 name을 ""안으로 포함시키면 다음과 같이 바꾸어 줄 수 있다. 

     result = "Good night, " + name
     result = "Good night. #{name}"

* #{}안에는 복잡한 식도 허용한다. 

     result = "Good night. #{name.capitalize}" // name객체에 메서드를 실행한후 행당 반환값으로 치환할 수 있다. 

또한 return문도 생략할 수 있는데, 루비 메서드가 돌려주는 값은 마지막 식이 평가된 값이다. 따라서 간단한 메서드의 경우 

     def say_goodnight(name)
        "Good ngith, #{name.capitalize}"
     end

로 정의할 수 있다. 

## 클래스 

     class Order < ActiveRecord::Base // O는 대문자로 써야한다. 
       has_many :line_items // han_many는 메서드인데, 호출되면서 ActiveRecord에 의해 정의된다. 

       def self.find_all_unpaid // 클래스 메서드 (메서드 명 앞에 self가 붙는다.)
       // 이 클래스 메서드는 클래스 내부 어디에서든지 스콥과 관련없이 호출할 수 있다. 
       // ex)to_collect = Order.find_all_unpaid
         find(:all, 'paid = 0')
       end

       def total // 인스턴스 메서드
       // 이 메서드는 클래스의 객체에서 호출할 수 있다. 즉, 클래스 객체가 new로 생성된 이후에 주로 사용하는 메서드일 경우에 많이 쓴다. 
       // ex)puts "The total is #{order.total}" 
         sum = 0
         line_items.each {|li| sum += li.total}
       end
     end

클래스는 인스턴스 변수를 가지고 있는데, 이 변수들은 클래스 바깥에서 직접 접근할 수 없다. 일종의 private 변수와 비슷하다. 
이들을 돌려주려면 클래스 내부에 값을 돌려주는 메서드를 작성해야한다. 
     class Greeter
       def initialize(name)
         @name = name
       end

       def name 
         @name // 인스턴스 변수를 이 메서드가 외부에 리턴해준다.
       end

       def name = (new_name)
         @name = new_name // (일종의 setter 메소드)
       end
     end

     사용예)
     g = Greeter.new("Barney")
     puts g.name // Barney를 출력
     g.name = "Betty" // g.name의 값 변경 
     puts g.name // Betty를 출력 

이러한 메서드를 일일이 생성하는 것은 비효율적이기 때문에 클래스 정의 앞단에 인스턴스 변수를 아래와 같이 정의한다.

     class Greeter
       attr_accessor :name // 읽기, 쓰기 메서드 생성
       attr_reader : greeting // 읽기 메서드 생성
       attr_writer : age // 쓰기 메서드 생성 

## private, protected 메서드

     class MyClass
       // public
       def m1
       end

       // protected
       def m2
       end

       // private
       def m3
       end
     end

private 지시자는 같은 인스턴스에서만 호출할 수 있다. protected는 같은 클래스와 하위 클래스(해당 클래스를 상속한)에서 생성된 다른 인스턴스에서 호출할 수 있다. 

##모듈
모듈은 메서드, 상수, 다른 모듈, 클래스 정의의 집합을 보관한다는 점에서 클래스와 유사하다. 그러나 클래스와는 달리 모듈을 기초로 객체를 생성할 수는 없다. 모듈은 namespace와 같은 개념이라고 볼 수 있고, 따라서 메서드명이 다른곳에서 정의한 메서드와 충돌하지 않도록 해준다. 두번째 역할은 클래스 사이의 기능을 공유할 수 있도록 하게 해준다. (mix in을 통해서)
(자세한 내용은 추후 추가할 것)

##배열과 해시
둘 대 객체의 컬렉션을 저장하고 키(key)를 사용해 접근 가능하다. 배열은 키가 정수이고, 해시는 키가 어떠한 객체라도 상관없다. 
요소에 접근할 때는 배열이 더 효율적이지만, 해시는 유연하다.

배열을 정의하는 방법은 다음과 같다. 

     a = [ 1, 'cat', 3.14] // 배열 정의 및 초기화 
     a[0] // 값 조회
     a[2] = nil // 값 할당, 여기서 nil은 다른 것처럼 객체이지만 단지 '없음'을 나타내주는 것이다. 

배열 객체에서 일반적으로 사용한는 메서느는 <<인데, 이 메서드는 수진자에 값을 할당한다. 

     ages = []
     for person in @people
       ages << person.age
     end

루비 해시는 배열과 유사하다. 해시 리터럴은 {}를 사용한다. 
    
     inst_section = {
       :cello => 'string', // cello가 키, string이 값. 
       :clarinet => "woodwind',
       :drum => 'brass'
     }

해시는 배열처럼 같은 대괄호를 사용해서 값에 접근한다. 

     inst_section[:oboe] // 'woodwind' 리턴 

만약에 값이 없으면 nil을 리턴하는데, 조건식에서 nil은 false로 동작하기 때문에 사용하기 편하다. 

## 제어구조

if문

     if count > 10
       puts " > 10"
     elseif tries == 3
       puts " 3 "
     else 
       puts 'Endter a number"
     end // 끝날때 괄호대신 end 구문을 쓴다. 

while문

     while weight < 100 and num_pallets <= 30
       pallet = next_pallet()
       weight += pallet.weight
       num_pallets += 1
     end 

짧게 쓰는 경우 한줄로 줄여 쓸 수도 있다. 

     puts "Danger, Will Robinson" if radiation > 30000

     distance = distance * 1.2 while distance < 100

## 코드블록과 반복자 
코드 블록은 중괄호나 do~end 사이의 코드집합이다. 한줄일 경우 중괄호, 아닌경우 do/end를 쓴다. 
블록은 반드시 메서드 호출 다음에 나와야 한다. 

     { puts "Hello" }

     do
       club.enroll(person)
       person.socialize
     end 