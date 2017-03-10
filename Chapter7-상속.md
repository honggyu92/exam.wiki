1. 자바의 상속에 대한 설명 중 틀린 것은?
  - 자바는 다중 상속을 허용한다. (X)
  - 부모의 메소드를 자식 클래스에서 재정의(오버라이딩)할 수 있다. (O)
  - 부모의 private 접근 제한을 갖는 필드와 메소드는 상속의 대상이 아니다. (O)
  - final 클래스는 상속할 수 없고, final 메소드는 오버라이딩할 수 없다. (O)

2. 클래스 타입 변환에 대한 설명 중 틀린 것은?
  - 자식 객체는 부모 타입으로 자동 타입 변환된다. (O)
  - 부모 객체는 항상 자식 타입으로 강제 타입 변환된다. (X) <br>
    -> 자식 타입이 부모 타입으로 자동 변환한 후, 다시 자식 타입으로 변환할 때 강제 타입 변환 사용
  - 자동 타입 변환을 이용해서 필드와 매개 변수의 다형성을 구현한다. (O)
  - 강제 타입 변환 전에 insteadof 연산자로 변환 가능한지 검사하는 것이 좋다. (O)

3. final 키워드에 대한 설명으로 틀린 것은?
  - final 클래스는 부모 클래스로 사용할 수 있다. (X)
  - final 필드는 값이 저장된 후에는 변경할 수 없다. (O)
  - final 메소드는 재정의(오버라이딩)할 수 없다. (O)
  - static final 필드는 상수를 말한다. (O)

4. 오버라이딩(Overriding)에 대한 설명으로 틀린 것은?
  - 부모 메소드의 시그니처(리턴 타입, 메소드명, 매개 변수)와 동일해야 한다. (O)
  - 부모 메소드보다 좁은 접근 제한자를 붙일 수 있다.( ex) public(부모) -> private(자식) ) (O)
  - @Override 어노테이션을 사용하면 재정의가 확실한지 컴파일러가 검증한다. (O)
  - protected 접근 제한을 갖는 메소드는 다른 패키지의 자식 클래스에서 재정의할 수 없다. (X)

5. Parent 클래스를 상속해서 Child 클래스를 다음과 같이 작성했는데, Child 클래스의 생성자에서 컴파일 에러가 발생, 이유가 무엇인가?
  - Parent.java
    ```
    public class Parent {
      public String name;

      public Parent(String name) {
        this.name = name;
      }
    }
    ```
  - Child.java
    ```
    public class child extends Parent {
      private int studentNo;

      public Child(String name, int studentNo) {
        this.name = name;
        this.studentNo = studentNo;
      }
    }
    ````
  - 답 : this.name = name; 을 지우고 super(name);으로 고친다.

6. Parent 클래스를 상속받아 Child 클래스를 다음과 같이 작성했다. ChildExample 클래스를 실행했을 때 호출되는 각 클래스의 생성자의 순서를 생각하면서 출력 결과를 작성하시오.
  - Parent.java
    ```
    public class Parent {
      public String nation;

      public Parent() {
        this("대한민국");
        System.out.println("Parent() call");
      }
    
      public Parent(String nation) {
        this.nation = nation;
        System.out.println("Parent(String nation) call");
      }
    }
    ```
 
 - Child.java
    ```
    public class Child extends Parent {
      private String name;

      public Child() {
        this("홍길동");
        System.out.println("Child() call");
      }
    
      public Child(String name) {
        this.name = name;
        System.out.println("Child(String name) call");
      }
    }
    ```

  - ChildExample.java
    ```
    public class ChildExample {
      public static void main(String[] args) {
        Child child = new Child();
      }
    }
    ```

  - 답 : Parent(String nation) call -> Parent() call -> Child(String name) call -> Child() call
    