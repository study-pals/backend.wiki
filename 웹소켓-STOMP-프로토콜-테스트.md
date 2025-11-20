`test/testSupport/WebsocketStompSupport.class` 는 테스트 시 stomp 프로토콜에 따른 연결, 구독 등을 도와주는 support utility class 입니다. 사용 방식은 다음과 같습니다.
```java
@SpirngBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ExampleStompTest extends WebsocketStompSupport {

    @Test
    void someTest() throws Exception {
        Long userId = 1L;
        verifyToken(userId, true);
        verifyRoom(room1, userId, true);
        
        connectSession();
        SubscribeRes<OutgoingMessage> res = subscribe("/example/uri", OutgoingMessage.class, 1);
        send("/example/send/uri", exampleMessage);
        
        res.await();

       //and verify response
    }
}
```
각 메서드의 역할은 다음과 같습니다.

### `connectSession()`
`WebsocketStompSupport` 의 필드 중 하나인 `StompSession` 의 값을 채워줍니다. 가상의 클라이언트가 실제 서버의 모킹된 필터 체인을 타고 이후 세션이 연결됩니다.

`verifyToken(Long userId, boolean isValid)` 은 내부 필터 체인에서 사용자의 인증 과정을 모킹합니다. 각 파라미터에 대해 userId 통과 여부를 isValid 로 반환하도록 합니다. 

`verifyRoom(String roomId, Long userId, boolean isValid)` 은 인가 과정을 모킹합니다. 각 사용자는 메시지를 브로드캐스팅 하기 전 자신이 해당 채팅방에 속해있는지에 대한 검증을 수행하며 이는 해당 사용자가, 해당 채팅방의 접근 권한을 isValid 로설정합니다.

### 'subscirbe(String url, Class type, int cnt)`
특정 토픽에 대해 구독을 합니다. 이후 해당 토픽으로 메시지가 오는 경우 클라이언트는 이에 대한 반환값인 `SubscribeRes` 로 받을 수 있습니다.
`SubscribeRes` 는 내부에 메시지에 대한 리스트 및 `CountDownLatch` 를 두어 전체 메시지를 수신하기를 기다리는 `.await()` 메서드가 존재합니다. 따라서, 구독 및 메시지 전송 이후, await 를 사용하여 파라미터로 주어진 `cnt` 만큼의 응답 개수가 도달할 때 까지 기다리도록 해야 합니다.

`SubscribeRes<T>` 는 T 타입에 대한 응답 리스트를 래핑한 클래스이며, 비동기 과정이 끝나길 기다리고, 정확한 응답의 개수를 기다리기 위한 클래스입니다. 
`getMessage` 는 저장된 메시지를 List<T> 타입으로 반환받을 수 있습니다. 
`await` 는 `subscribe` 시 cnt 값 만큼 도달할 때 까지 기다리는 메서드입니다.

### `send(String uri, Object payload)`
메시지를 보냅니다. 해당 메시지를 보내는 경로인 uri 는 `controller` 등에서 명시가 되어 있으며, 적절한 접두사가 필요합니다. 이는 `WebsocketConfig` 에 명시되어 있습니다. 
payload 는 `MappingJackson2MessageConverter` 를 통해 직렬화/역직렬화 됩니다. 구현 스펙 상 반환 값은 없으나 필요 시 수정 가능합니다.
`StomSession#send` 는 `Receiptable` 를 반환합니다.

### 내부 필드
- port : 현재 어플리케이션의 포트를 자동으로 가져와 할당합니다.
- room1 : 공통으로 사용할 채팅방 아이디를 생성하고 저장합니다.
- ACCESS_TOKEN : 임의의 모킹을 위한 토큰입니다. 모킹 시 사용됩니다.
- client : 가상의 클라이언트입니다. connect 를 하는 시점에서 새로운 클라이언트가 할당되며, connect 를 담당합니다.
- session : `StompSession` 이며 클라이언트와 서버 간의 연결입니다. connect 시 WebsocketStompClient client 와 서버 간의 정의된 연결이 생성됩니다. subscribe, disconnect, unsubscribe 등의 작업이 수행됩니다. 사실 상 connect 이후 가상 클라이언트라 생각할 수 있습니다.
  