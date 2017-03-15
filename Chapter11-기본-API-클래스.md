1. Object 클래스에 대한 설명으로 틀린 것은?
  - 모든 자바 클래스의 최상위는 부모 클래스이다. (O) 
  - Object의 equals() 메소드는 == 연산자와 동일하게 번지를 비교한다. (O)
  - Object의 clone() 메소드는 챹은 복사를 한다. (O)
  - Object의 toString() 메소드는 객체의 필드값을 문자열로 리턴한다. (X)

2. 클래스를 동등 비교하는 컬렉션 객체인 HashSet, HashMap, HashTable을 사용하려 한다. Object의 equals()와 hashCode() 메소드를 오버라이딩했다고 가정할 경우 메소드 호출 순서는?
  - hashCode() 리턴값 -(같음)-> equals() 리턴값 -(true)-> 동등 객체
  - hashCode() 리턴값 -(다름)-> 다른 객체
  - equals() 리턴값 -(false)-> 다른 객체

3.Student 클래스를 작성하되, Object의 equals()와 hashCode()를 오버라이딩해서 Student의 학번(studentNum)이 같으면 동등 객체가 될 수 있도록 하여라. Student 클래스의 필드는 다음과 같다. hashCode()의 리턴값은 studentNum 필드값의 해시코드를 리턴하라.
  - Student.java
    ```
    public class Student {
      private String studentNum;

      public Student (String studentNum) {
        this.studentNum = studentNum;
      }

      public String getStudentNum() {
        return studentNum;
      }

      @Override
      public boolean equals (Object obj) {
        if (obj instanceof Student) {
          Student student = (student)obj;
          if (studentNum.equals(student.hetStudentNum())) {
            return true;
          }
        }
        return false;
      }

      @Override
      public int hashCode() {
        return studentNum.hashCode();
      }
    }
    ```

  - StudentExample.java
    ```
    public class StudentExample {
      public static void main (String[] args) {

        HashMap<Student, String> hashMap = new HashMap<Student, String>();

        hashmap.put(new Student("1"), "95");

        String score = hashMap.get(new Student("1"));
        System.out.println("1번 학생의 총점: " + score);
      }
    }
    ```

4. Member 클래스를 작성하되, Object의 toString() 메소드를 오버라이딩해서 MemberExample 클래스의 실행 결과처럼 나오도록 작성하라.
  - Member.java
    ```
    public class Member {
      private String id;
      private String name;

      public Member (String id, String name) {
        this.id = id;
        this.name = name;
      }

      @Override
      public String toString() {
        return id + ": " + name;
      }
    }
    ```

  - MemberExample.java
    ```
    public class MemberExample {
      public static void main (String[] args) {
        Member member = new Member("blud", "이파란");
        System.out.println(member);
      }
    }
    ```

5. Class 객체에 대한 설명 중 틀린 것은?
  - Class.forName() 메소드 또는 객체의 getClass() 메소드로 얻을 수 있다. (O)
  - 클래스의 생성자, 필드, 메소드에 대한 정보를 알아낼 수 있다. (O)
  - new Instance() 메소드는 기본 생성자를 이용해서 객체를 생성시킨다. (O)
  - new Instance()의 린턴 타입은 생성된 객체의 클래스 타입이다. (X)

6. 다음에 주어진 바이트 배열을 문자열로 변환시켜라.
  - {73, 32, 108, 111, 118, 101, 32, 121, 111, 117};
  - ByteToStringExample.java
    ```
    public class ByteToStringExample {
      public static void main (String[] args) {
        byte[] bytes = {73, 32, 108, 111, 118, 101, 32, 121, 111, 117};
        String str = new String(bytes);
        System.out.println(str);
      }
    }
    ```

7. 다음 문자열에서 "자바" 문자열이 포함되어 있는지 확인하고, "자바"를 Java로 대치한 새로운 문자열을 만들어라.
  - "모든 프로그램은 자바 언어로 개발될 수 있다";
  - FindAndReplaceExample.java
    ```
    public class FindAndReplaceExample {
      public static void main (String[] args) {
        String str = "모든 프로그램은 자바 언어로 개발될 수 있다";
        int index = str.indexOf("자바");
        if (index == -1) {
          System.out.println("자바 문자열이 포함되어 있지 않습니다.");
        } else {
          System.out.println("자바 문자열이 포함되어 있습니다.");
          str = str.replace("자바", "Java");
          System.out.println("->" + str);
        }
      }
    }
    ```

8. 다음 문자열에서 ,로 구분되어 있는 문자열을 String의 split() 메소드 또는 StringTokenizer를 이용해 분리해 보아라.
  - 아이디, 이름, 패스워드
    ```
    public class SplitExample {
      public static void main(String[] args) {
        String str = "아이디, 이름, 패스워드";

        // split() 이용
        String splitStr = str.split(",");
        for (String token : splitStr) {
          System.out.println(token);
        }

        System.out.println();

        // StringTokenizer() 이용
        StringTokenizer st = new StringTokenizer(str, ",");
        while (st.hasMoreToken()) {
          String token = st.nextToken();
          System.out.println(token);
        }
      }
    }
    ```

9. 다음 코드는 1부터 100까지의 숫자를 통 문자열로 만들기 위해서 += 연산자를 이용해서 100번 반복하고 있다. 이것은 곧 100개 이상의 String 객체를 생성하는 결과를 만들기 때문에 좋은 코드가 아니다. StringBuilder를 사용해서 효율적인 코드를 작성하라.
  - StringBuilderExample.java
    ```
    public class StringBuilderExample {
      public static void main (String[] args) {
        String str = "";
        for ( int i = 1; i <= 100; i++ ) {
          str += i;
        }
        System.out.println(str);

        StringBuilder sb = new StringBuilder();
        for (int i = 1; i <= 100; i++ ) {
          str = sb.toString();
          System.out.println(str);
        }
      }
    }
    ``` 