1. IO와 NIO의 차이점에 대한 설명으로 틀린 것은?
  - IO는 입력과 출력 스트림이 분리되어 있다. (O)
  - NIO는 입력과 출력 채널이 분리되어 있다. (X)
  - NIO는 넌블로킹 및 비동기 채널을 제공한다. (O)
  - NIO는 버퍼를 기본적으로 사용한다. (O)

2. NIO 버퍼에 대한 설명으로 틀린 것은?
  - 버퍼는 JVM이 관리하는 힙 또는 운영체제의 메모리에 생성할 수 있다. (O)
  - 채널이 입출력할 때 사용하는 버퍼는 ByteBuffer이다. (O)
  - 다이렉트 버퍼는 ByteBuffer만 생성 가능하다. (O)
  - allocate()는 JVM이 관리하지 않는 운영체제의 메모리에 버퍼를 생성한다. (X)

3. 버퍼의 위치 속성에 대한 설명 중 틀린 것은?
  - position은 현재 데이터를 일고 쓰는 위치 인덱스를 말한다. (O)
  - limit은 읽거나 쓸 수 있는 위치의 한계이다. 한 번 지정되면 절대 변하지 않는다. (X)
  - 데이터를 버퍼에 저장하면 position은 저장한 바이트 수만큼 이동한다. (O)
  - 저장할 수 있는 최대 바이트 수는 버퍼의 capacity 속성값과 동일하다. (O)

4. 버퍼의 위치 속성값을 변경하는 메소드에 대한 설명 중 틀린 것은?
  - 인덱스를 이용하는 (절대적) get()과 put() 메소드는 position 값을 변경하지 않는다. (O)
  - flip() 메소드는 limit을 position으로, position은 0으로 변경된다. (O)
  - rewind() 메소드는  position만 0으로 변경한다. (O)
  - clear() 메소드는 버퍼의 모든 데이터를 삭제한다. (X)
 
5. TCP 블로킹, 넌블로킹, 비동기 방식에 대한 설명 중 틀린 것은? 
  - 블로킹은 read(), write() 메소드가 블로킹된다. (O)
  - 넌블로킹은 입출력 작업 준비가 끝난 채널을 셀렉터가 선택해서 처리한다. (O)
  - 비동기는 read(), write() 메소드 호출 시 즉시 리턴되지 않는다. (X)
  - 비동기는 스레드풀을 반드시 사용해야 한다. (O)

7. TCP 넌블로킹에서 사용되는 셀렉터 (Selector)에 대한 설명으로 틀린 것은?
  - 넌블로킹으로 설정된 채널만 등록할 수 있다. (O)
  - 관심키셋에는 채널과 작업 유형 정보를 가지고 있는 SelectionKey가 저장된다. (O)
  - select() 메소드는 블로킹된다. (O)
  - 채널의 작업 유형이 변경되면 다시 Selector를 등록해야 한다. (X)

8. TCP 비동기에서 반복적으로 accept() 메소드를 호출하는 코드이다.
  ```
  asynchronousServerSocketChannel.accep (null, new CompletionHandler<Asynchronous SocketChannel, Void> ()
    @Override
    public void completed (AsynchronousSocketChannel asynchronousSocketChannel, Void attachment) {
      //연결 수락 후 실행할 코드
      asynchronousServerSockerChannel.accept(null, this);
    }

    @Override
    public void failed (Throwable exc, Void attachment) {
      //연결 수락 실패 시 수행할 코드
    }
  });