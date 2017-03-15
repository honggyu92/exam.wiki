1. 예외에 대한 설명으로 틀린 것은?
  - 예외는 사용자의 잘못된 조작, 개발자의 잘못된 코딩으로 인한 프로그램 오류를 말한다. (O)
  - RuntimeException의 하위 예외는 컴파일러가 예외 처리 코드를 체크하지 않는다. (O)
  - 예외는 try-catch 블록을 사용해서 처리된다. (O)
  - 자바 표준 예외만 프로그램에서 처리할 수 있다. (X)

2. try-catch-finally 블록에 대한 설명 중 틀린 것은?
 - try {} 블록에는 예외가 발생할 수 있는 코드를 작성한다. (O)
 - catch {} 블록은 try {} 블록에서 발생한 예외를 처리하는 블록이다. (O)
 - try {} 블록에서 return문을 사용하면 finally {} 블록은 실행되지 않는다. (X)
 - catch {} 블록은 예외의 종류별로 여러 개를 작성할 수 있다. (O)

3.Throws에 대한 설명으로 틀린 것은?
  - 생성자나 메소드의 선언 끝 부분에 사용되어 내부에서 발생된 예외를 떠넘긴다. (O)
  - throws 뒤에는 떠넘겨야 할 예외를 ,로 구분해서 기술한다. (O)
  - 모든 예외를 떠넘기기 위해 간단하게 throws Exception으로 작성할 수 있다. (O)
  - 새로운 예외를 발생시키기 위해 사용된다. (X)

4. throw에 대한 설명으로 틀린 것은?
  - 예외를 최초로 발생시키는 코드이다. (O)
  - 예외를 호출한 곳으로 떠넘기기 위해 메소드 선언부에 작성된다. (X)
  - throw로 발생한 예외는 일반적으로 생성자나 메소드 선언부에 throws로 떠넘겨진다. (O)
  - throw 키워드 뒤에는 예외 객체 생성 코드가 온다. (O)

5. 다음과 같은 메소드가 있을 때 예외를 잘못 처리한 것은?
  ```
  public void method1() throws NumberFormatException, ClassNotFoundException { }
  ```
  - try { method1(); } catch (Exception e) {} (O)
  - void method2() throws Exception { method1(); } (O)
  - try { method()1; } catch (Exception e) {} catch (ClassNotFoundException e) {} (X)
  - try { method()1; } catch (ClassNotFoundException e) {} catch (NumberFormatException e) {} (O)

6. 다음 코드가 실행되었을 때 출력 결과는 무엇인가?
  - TryCatchFinallyExample.java
    ```
    public class TryCatchFinallyExample {
      public static void main (String[] args) {
        String[] strArray = { "10", "2a" };
        int value = 0;
        for ( int i = 0; i <=2; i++ ) {
          try {
            value = Integer.parseInt(strArray[i]);
          } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("인덱스를 초과했음");
          } catch (NumberFormatException e) {
            System.out.println("숫자로 변환할 수 없음");
          } finally {
            System.out.println(value);
          }
        }
      }
    }
    ```
  - 답 : 10, 숫자로 변환할 수 없음, 10, 인덱스를 초과했음, 10

7. 로그인 기능을 Member 클래스의 login() 메소드에서 구현하려고 한다. 존재하지 않느 ID를 입력했을 경우 NotExistIDException을 발생시키고, 잘못된 패스워드를 입력했을 경우 WrongPasswordException을 발생시키려고 합니다. LoginExample의 실행 결과를 보고 코드를 작성하라.
  - NotExistIDExeption.java 사용자 정의 예외 클래스
    ```
    public class NotExistIDExeption extends Exception {
      public NotExistIDExeption () {}
      public NotExistIDExeption (String message) {
        super(message);
      }
    }
    ```

  - WrongPasswordException.java 사용자 정의 예외 클래스
    ```
    public class WrongPasswordException extends Exception {
      public WrongPasswordException () {}
      public WrongPasswordException (String message) {
        super(message);
      }
    }
    ```

  - LoginExample.java 예외 발생 및 떠넘기기
    ```
    public class LoginExample {
      public static void main (String[] args) {
        try {
          login("white", "12345");
        } catch (Exception e) {
          System.out.println(e.getMessage());
        }

        try {
          login("blue", "54321");
        } catch (Exception e) {
          System.out.println(e.getMessage());
        }
      }

      public static void login (String id, String password) throws NotExistIDException, WrongPasswordException {

        if(!id.equals("blue")) {
          throws new NotExistIDException("아이디가 존재하지 않습니다.");
        }

        if(!password.equals("12345")) {
          throws new WrongPasswordException ("패스워드가 틀립니다.");
        }
      }
    }
    ```





