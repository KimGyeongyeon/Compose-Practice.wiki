## RecordService 생명 주기에 따른 동작

### onCreate
- 외부에서 기기 정보에 대한 stateFlow를 받아온다.
- state 변경에 따른 side effect를 정의한다.

### onBind
- RecorderBinder()를 제공해서 bind를 시도하는 객체에게 자신을 참조할 수 있게 한다.

### onStart
- 리턴값은 [START_STICKY](https://developer.android.com/reference/android/app/Service#START_STICKY)
- recorder를 초기화하고 이를 통해 받은 오디오를 처리한다.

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
- [Android 11](https://developer.android.com/about/versions/11/privacy/foreground-services?hl=ko) 이상부터 민감권한을 가지는 서비스의 백그라운드 -> 포그라운드 전환에 제한이 생겼다.