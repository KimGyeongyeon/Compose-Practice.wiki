## RecordService 생명 주기에 따른 동작

### onCreate

### onBind

### onStart

### onDestroy
강제종료시 실행안됨

## RecordService를 사용하는 다른 클래스들
<img width="559" alt="스크린샷 2023-06-04 오전 12 07 15" src="https://github.com/KimGyeongyeon/listen-poc-android/assets/67995865/ff6f9284-b022-46fa-b934-060fdaac8beb">

RecordService는 Intent에 세가지 Extra data를 필요로 한다.

1. 파일을 저장할 루트 저장소

> key: INTENT_ROOTPATH_KEY (모든 키들은 Constant.kt에 있음)

> type: String

오디오 파일은 클라우드 전송 전에 디바이스의 특정 디렉토리에 저장된다. 이 디렉토리의 절대 경로값이 필요하다.

2. 저장할 오디오 길이

> key: INTENT_SLICETIME_KEY

> type: Int

오디오를 몇분단위로 자를것인지에 대한 정보이다.

3. 모니터링 시간
> key: INTENT_STATUS_CHECK_PERIOD_KEY

> type: Long

몇 분 간격으로 디바이스 상태(온도, wifi 연결, 충전 상태 등)를 서버로 전송할지에 대한 정보이다.

## 관련 이슈
