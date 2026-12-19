# REST · SSE · WebSocket

| 요구 | 기본 선택 |
|---|---|
| 요청마다 조회·변경 결과를 받음 | REST |
| 서버가 진행률·알림·상태 변경을 연속 전달 | SSE |
| 연결을 유지한 채 양쪽이 실시간 메시지를 보냄 | WebSocket |

REST 컨트롤러, 스트림 연결과 소켓 세션은 입력 어댑터가 관리한다. 업무 요청은 유스케이스에 전달하고, 서버 발행은 출력 포트와 발행 어댑터로 분리한다. Application 모델에는 HTTP 응답, SSE emitter, 소켓 세션 타입을 넣지 않는다.

## REST

- 기존 [REST 공통 응답](../../domains/adapter/input/rest/common/common.md), [DTO](../../domains/adapter/input/rest/common/dto.md), [OpenAPI 규약](../../domains/adapter/input/rest/common/swagger.md)을 따른다. 상태 코드, 오류 코드, 페이지네이션과 정렬 기준을 계약으로 문서화한다.
- 재시도 가능한 쓰기는 멱등성 키 범위와 유효 기간을 정의한다. 동일 키와 다른 요청 본문이 들어오는 경우의 응답도 정한다.
- 기존 호출자와의 호환성을 확인한다. REST 테스트에서 인증·리소스 권한, 요청 검증, 상태·오류 응답을 검증한다.

## SSE

- Spring MVC에서는 `text/event-stream`과 `SseEmitter`를 사용한다. 이벤트 이름, JSON 데이터 형식, 스트림별 이벤트 ID와 전달 순서를 계약에 담는다.
- 재연결 시 `Last-Event-ID`로 재생을 지원할지 정한다. 지원한다면 보관 기간과 커서 만료 시 스냅샷을 다시 가져오는 절차를 정의한다. 현재 연결에만 전달하는 스트림도 재연결 후 상태 복원 방법을 정의한다.
- 프록시의 버퍼링, 유휴 연결 제한, heartbeat 주기를 함께 확인한다. 완료·타임아웃·오류에서 구독을 정리하고 느린 소비자의 버퍼를 제한한다. 사용자별 스트림 권한을 확인한다. [Spring MVC 비동기 요청](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
- 테스트는 이벤트 형식, 연결 종료 시 구독 해제, 재연결·재생 정책을 검증한다.

## WebSocket

- STOMP 또는 자체 메시지 프로토콜 중 프로젝트 표준을 고른다. 연결 경로, 메시지 타입·스키마, 토픽과 사용자 목적지, 오류 규약을 정의한다.
- 핸드셰이크 인증에 더해 구독과 발신에서도 대상 리소스에 대한 권한을 확인한다. 읽기·쓰기 메시지 경로, 메시지 크기와 세션별 처리량 한도를 정한다.
- heartbeat, 연결 종료와 재구독, 느린 소비자에 대한 대기열 한도를 정의한다. 여러 인스턴스에서 발행·구독한다면 노드 간 브로드캐스트 경로를 설계한다.
- 테스트는 권한 없는 구독과 발신 거부, 중복·재연결 처리, 세션 정리를 검증한다. 기존 브로드캐스트는 [WebSocket 발행 어댑터](../../domains/adapter/output/publisher/socket/socket.md)를 따른다. [Spring WebSocket STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
