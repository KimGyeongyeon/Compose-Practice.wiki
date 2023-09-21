# Recording
### 생성
`RecordService`가 Start 상태에 들어가면 onStartCommand 콜백에서 `RecordingUseCase.startRecording()`로 녹음을 시작하고, `RecordingUseCase.handleRecordingBuffer()`에서 ShortArray 형태의 오디오를 가공하기 시작한다.

> 이때 만들어진 버퍼의 종료시간은 OS 시간 `(=Instant.now())` 으로 결정되고, startTime은 endTime에서 오디오 길이를 빼서 계산해낸다.

audioProcessingState의 isRecordingNeeded 속성이 true 라면 아래 메서드에게 오디오 조각을 넘긴다.

``` kotlin
RecordingRepositoryImpl.accumulateRecordings(
        recording: Recording,
        sliceTimeInMin: Int,
        config: RecordConfig
    ): Recording?
```

이는 내부에 지금까지 받은 오디오 조각을 하나의 큰 배열로 합쳐서 가지고 있다가, sliceTime에 맞는 길이가 되면 전체 오디오 배열을 시작시간, 종료시간과 함께 Recording 객체 형태로 반환한다.

### 전송
accumulateRecordings이 그동안 쌓아놓은 오디오를 Recording 형태로 변환하면 `RecordingUseCase.uploadAudio`에서 이 배열을 오디오로 변환하고 전송을 요청한다.
인코딩 조건은 인코딩 직전에 `settingRepository.getRecordConfig()`으로 요청하고,
오디오 인코딩이 완료되면 `AudioUploadWorker`를 예약하고, 이 Worker는 RecordingRepository를 통해서 AWS S3로 오디오를 업로드한다. 별도로 지정된 타임아웃은 없다.

### 재전송
ResendWorker가 RecordingRepository를 통해 수행한다.

# Inference
### 생성
Recording과 마찬가지로 `RecordService`가 Start 상태에 들어가면 onStartCommand 콜백에서 `RecordingUseCase.startRecording()`로 녹음을 시작하고, `RecordingUseCase.handleRecordingBuffer()`에서 ShortArray 형태의 오디오를 가공하기 시작한다.

### 전송

### 재전송

# Status
### 생성

### 전송

### 재전송

