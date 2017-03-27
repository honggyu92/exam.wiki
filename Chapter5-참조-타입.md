1. 참조 타입에 대한 설명으로 틀린 것은?
  - 참조 타입에는 배열, 열거, 클래스, 인터페이스가 있다. (O)
  - 참조 타입 변수에 메모리 생성 위치는 스택이다. (O)
  - 참조 타입에서 ==, != 연산자는 객체 번지를 비교한다. (O)
  - 참조 타입은 null 값으로 초기화할 수 없다. (X) <br>
    -> 참조 타입은 null 값으로 초기화할 수 있다.

2. 자바에서 메모리 사용에 대한 설명으로 틀린 것은?
  - 로컬 변수는 스택 영역에 생성되며 실행 블록이 끝나면 소멸된다. (O)
  - 메소드 코드나, 상수, 열거 상수는 정적(메소드) 영역에 생성된다. (O)
  - 참조되지 않는 객체는 프로그램에서 직접 소멸 코드를 작성하는 것이 좋다. (X) <br>
    -> 직접 소멸 코드를 작성하지 않아도 자동으로 소멸시켜 준다.
  - 배열 및 객체는 힙 영역에 생성된다. (O)

3. String에 대한 설명으로 틀린 것은?
  - String은 클래스이므로 참조 타입이다. (O)
  - String 타입의 문자열 비교는 ==를 사용해야 한다. (X)
    -> equals()
  - 동일한 문자열 리터럴을 저장하는 변수는 동일한 String 객체를 참조한다. (O)
  - new String("문자열")은 문자열이 동일하더라도 다른 String 객체를 생성한다. (O)

4. 배열을 생성하는 방법으로 틀린 것은?
  - int[] array = {1,2,3} (O)
  - int[] array; array = {1,2,3} (X)
  - int[] array = new int[3]; (O)
  - int[][] array = new int[3][2]; (O)

5. 배열의 기본 초기값에 대한 설명으로 틀린 것은?
  - 정수 타입 배열 항목의 기본 초기 값은 0이다. (O)
  - 실수 타입 배열 항목의 기본 초기 값은 0.0f 또는 0.0이다. (O)
  - boolean 타입 배열 항목의 기본 초기 값은 true이다. (X) <br>
    -> boolean의 초기 값은 false이다.
  - 참조 타입 배열 항목의 기본 초기 값은 null이다.

6. array.length의 값과 array[2].length의 값은?
  ```
  int[][] array = {
      {95, 86},
      {83, 92, 96},
      {78, 83, 93, 87, 88}
  };
  ```
  - array.length = 3 <br>
    -> 배열의 총 갯수
  - array[2].length = 5 <br>
    -> 마지막 배열의 갯수(0, 1, 2 순서)

7. 주어진 배열의 항목에서 최대값을 구하라.(for문 이용)
  ```
  public class Exercise07 {
    public static void main(String[] args) {
      int max = 0;
      int[] array = {1,5,3,8,2};

      for(int i = 0; i<array.length; i++) {
        if(max < array[i]) {
          max = array[i];
        }
      }

      System.out.println("max: " + max);
    }
  }
  ```

8. 주어진 배열의 전체 항목의 합과 평균을 구하라(중첩 for문 이용)
  ```
  public class Exercise8 {

	public static void main(String[] args) {
		int[][] array = {
				{95, 86},
				{83, 92, 96},
				{78, 83, 93, 87, 88}
		};
		
		int sum = 0;
		double avg = 0.0;
		
		int a = 0;
		for(int i = 0; i < array.length; i++) {
			for(int j = 0; j < array[i].length; j++) {
				sum += array[i][j];
				a++;
			}
		}
		avg = (double) sum / a;
		
		System.out.println("sum: " + sum);
		System.out.println("avg: " + avg);
		
	}

  }
  ```

9. 다음은 키보드로부터 학생 수와 각 학생들의 점수를 입력받아서, 최고 점수 및 평균 점수를 구하는 프로그램이다.
  ```
  import java.util.Scanner;

  public class Excercise09 {

    public static void main(String[] args) {
      boolean run = true;
      int studentNumber = 0;
      int[] scores = null;
      Scanner sc = new Scanner(System.in);
 
      while (run) {
        System.out.println("------------------------------------------------------------");
        System.out.println("1.학생수 | 2. 점수입력 | 3. 점수리스트 | 4. 분석 | 5. 종료 ");
        System.out.println("------------------------------------------------------------");
        System.out.println("선택> ");
 
        int selectNum = sc.nextInt();
 
        if (selectNum == 1) {
          System.out.print("학생수> ");
          studentNumber = sc.nextInt();
          scores = new int[studentNumber];
 
        } else if (selectNum == 2) {
          for ( int i = 0; i < scores.length; i++ ) {
            System.out.print("scores[" + i + "]>");
            scores[i] = sc.nextInt();
          }
 
        } else if (selectNum == 3) {
          for ( int i = 0; i < scores.length; i++ ) {
          System.out.println("scores[" + i + "]:" + scores[i]);
          }
        } else if (selectNum == 4) {
          int max = 0;
          int sum = 0;
          double avg = 0;
          for ( int i = 0; i < scores.length; i++ ) {
            max = (max < scores[i])? scores[i] : max;
            sum += scores[i];
          }
          avg = (double) sum / studentNumber;
          System.out.println("max: " + max);
          System.out.println("avg: " + avg);
 
        } else if (selectNum == 5) {
          run = false;
        }
 
      }
      System.out.println("Program Exit");

    }

  }
  ```
