1. 입출력 스트림에 대한 설명 중 틀린 것은?
  - 하나의 스트림으로 입력과 출력이 동시에 가능하다. (X)
  - 프로그램을 기준으로 데이터가 들어오면 입력 스트림이다. (O)
  - 프로그램을 기준으로 데이터가 나가면 출력 스트림이다. (O)
  - 콘솔에 출력하거나, 파일에 저장하려면 출력 스트림을 사용해야 한다. (O)

2. ImputStream과 Reader에 대한 설명으로 틀린 것은?
  - 이미지 데이터는 InputStream 또는 Reader로 모두 읽을 수 있다. (X)
  - Reader의 read() 메소드는 1문자를 읽는다. (O)
  - InputStream의 read() 메소드는 1바이트를 읽는다. (O)
  - InputStreamReader를 이용하면 InputStream을 Reader로 변환시킬 수 있다. (O)

3. InputStream의 (byte[], b, int off, int len) 메소드에 대한 설명으로 틀린 것은?
  - 메소드의 리턴 값은 읽은 바이트 수이다. (O)
  - 첫 번째 매개값 b에는 읽은 데이터가 저장된다. (O)
  - 두 번째 매개값 off는 첫 번째 매개밧 b에서 데이터가 저장될 시작 인덱스이다. (O)
  - 세 번째 매개값 len은 첫 번째 매개값 b에서 데이터가 저장될 마지막 인덱스이다. (X)

4. 출력 스트림에서 데이터를 출력 후 flush() 메소드를 호출하는 이유는?
  - 출력 스트림의 버퍼에 있는 데이터를 모두 출력시키고 버퍼를 비운다. (O)
  - 출력 스트림을 메모리에서 제거한다. (X)
  - 출력 스트림의 버퍼에 있는 데이터를 모두 삭제한다. (X)
  - 출력 스트림을 닫는 역할을 한다. (X)

5. 보조 스트림에 대한 설명으로 틀린 것은?
  - InputStreamReader는 InputStream을 Reader로 변환시키는 보조 스트림이다. (O)
  - BufferedInputStream은 데이터 읽기 성능을 향상시키는 보조 스트림이다. (O)
  - DataInputStream은 객체를 입출력하는 보조 스트림이다. (X)
  - PrintStream은 print(), println() 메소드를 제공하는 보조 스트림이다. (O)

6. ObjectInputStream, ObjectOutputStream에 대한 설명으로 틀린 것은?
  - 객체를 직렬화해서 출력하고 역직렬화해서 복원시킨다. (O)
  - Serializable 인터페이스를 구현한 객체만 입출력할 수 있다. (O)
  - 클래스의 serialVersionUID는 입출력할 때 달라도 상관없다. (X)
  - transient 필드는 출력에서 제외된다. (O)

7. 소스 파일을 일고 라인 번호를 추가시켜 출력하는 프로그램을 작성하라.
  - AddLineNumberExample.java 라인 번호 출력
    ```
    import java.io.BufferedReader;
    import java.io.FileReader;
 
    public class AddLineNumberExample {
      public static void main(String[] args) throws Exception {
        String filePath = "C:/JavaProgramming/source/chap18/src/sec05/exam04_bufferedreader/BufferedReaderExample.java";
        
        FileReader fr = new FileReader(filePath);
        BufferedReader br = new BufferedReader(fr);
        
        int rowNumber = 0;
        String rowData;
        while( (rowData=br.readLine())!= null ) {
            System.out.println(++rowNumber + ": " + rowData);
        }
        
        br.close(); fr.close();
      }
    }
    ```

8. TCP와 UDP에 대한 설명으로 틀린 것은?
  - TCP는 데이터 입출력에 앞서 연결 요청과 수락 과정이 필요하다. (O)
  - UDP는 데이터가 순서대로 전달되며, 데이터 손실이 발생하지 않는다. (X)
  - TCP는 연결 수락을 위해 ServerSocket을 사용하고 통신은 Socket로 한다. (O)
  - UDP는 발신자와 수신자 모두 DatagramSocket을 사용한다. (O)

11. 클라이어트가 파일 이름과 데이터를 서버로 보내면, 서버는 받은 파일을 C:/Temp 폴더에 저장한다.
  - [클라이언트]
  - 클라이언트는 파일 이름이 저장된 길이 100바이트를 먼저 보낸다.
  - 이어서 파일 데이터를 보낸다.
  - ClientExample.java 클라이언트
    ```
    public class ClientExample {
      public static void main (String[] args) throws Exception {
        Socket socket = new Socket("localhost", 5001);
        OutputStream os = socket.getOutputStream();

        String filePath =
        "C:/JavaProgramming/source.chap18/src/sec04/exam03_fileoutputstream/house.jpg";
        File file = new File(filePath);

        String fileName = file.getName();
        byte[] fileNameBytes = fileName.getBytes("UTF-8");
        fileNameBytes = Arrays.copyOf(fileNameBytes, 100);
        os.write(fileNameBytes);

        System.out.println("[파일 보내기 시작] " + fileName);
        FileInputStream fis = new FileInputStream(file);    
        byte[] bytes = new byte[1000];
        int readByteCount = -1;
        while((readByteCount=fis.read(bytes))!=-1) {
            os.write(bytes, 0, readByteCount);
        }

        os.flush();
        System.out.println("[파일 보내기 완료]");        
        
        fis.close();
        os.close();
        socket.close();
      }
    }
    ```

  - [서버]
  - 클라이언트가 보낸 100바이트를 먼저 일고 파일 이름을 얻어 낸다.
  - 이어서 파일 데이터를 받고 C:/Temp 폴더에 저장한다.
  - ServerExample.java 서버
    ```
    public class Serverexample {
      public static void main (String[] args) throws Exception {
        ServerSocket = serverSocket = new ServerSocket();
        serverSocket.bind(new InetSocketAddress("loclahost", 5001));

        System.out.println("[서버 시작]");

        while (true) {
          try {
            Socket socket = serverSocket.accept();

            InputStream is = socket.getInputStream();

            byte[ ] bytes = new byte[1000];
            int readByteCount = -1;

            is.read(bytes, 0, 100);
            String fileName = new String(bytes, 0, 100, "UTF-8");
            fileName = fileName.trim();

            System.out.println("[파일 받기 시작]" + fileName);
            FileOutputStream fos = new FileOutputStream("C:/Temp/" + fileName);
            while((readByteCount=is.read(bytes))!=-1) {
              fos.write(bytes, 0, readByteCount);
            }
            fos.flush();
            System.out.println([파일 받기 완료]");

            fos.close();
            is.close();
            socket.close();
          } catch (Exception e) {
            break;
          }
        }

        serverSocket.close();
        System.out.println("[서버 종료]");
      }
    }
    ```