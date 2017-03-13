1. 인터페이스에 대한 설명으로 틀린 것은?
  - 인터페이스는 객체 사용 설명서 같은 역할을 한다. (O)
  - 구현 클래스가 인터페이스의 추상 메소드에 대한 실체 메소드를 가지고 있지 않으면 추상 클래스가 된다. (O)
  - 인터페이스는 인스턴스 필드를 가질 수 있다. (X)
  - 구현 객체는 인터페이스 타입으로 자동 변환된다. (O)

2. 인터페이스의 다형성과 거리가 먼 것은?
  - 필드가 인터페이스 타입일 경우 다양한 구현 객체를 대입할 수 있다. (O)
  - 매개 변수가 인터페이스 타입일 경우 다양한 구현 객체를 대입할 수 있다. (O)
  - 배열이 인터페이스 타입일 경우 다양한 구현 객체를 저장할 수 있다. (O)
  - 구현 객체를 인터페이스 타입으로 변환하려면 강제 타입 변환을 해야 한다. (X)

3. 다음은 Soundable 인터페이스이다. sound() 추상 메소드는 객체의 소리를 리턴한다.
  ```
  public interface Soundable {
    String sound();
  }
  ```
SoundableExample 클래스에서 printSound() 메소드는 Soundable 인터페이스 타입의 매개 변수를 가지고 있다. main() 메소드에서 printSound()를 호출할 때 Cat과 Dog 객체를 주고 실행하면 각각 "야옹"과 "멍멍"이 출력되도록 Cat과 Dog 클래스를 작성하라.
  ```
  public class SoundableExample {
       private static void printSound (Soundable soundable) {
         System.out.println(soundable.sound());
       }

       public static void main (String[] args) {
         printSound(new Cat());
         printSound(new Dog());
       }
  }
  ```
  - Cat.java
  ```
  public class Cat implements Soundable {

    @Override
    public String sound() {
      return "야옹";
    }
  }
  ```
  - Dog.java
  ```
  public class Dog implements Soundable {

    @Override
    public String sound() {
      return "멍멍";
    }
  }
  ```
  