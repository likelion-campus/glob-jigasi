
커스텀 수정 사항
=====================

이 포크에는 여러 기능 추가, 버그 수정 및 최적화가 포함되어 있습니다:

## 기능 추가

### Vosk STT 서비스 유저 정보 전달
- VoskTranscriptionService에서 STT 서버로 사용자 정보를 전달하도록 수정
- 전달되는 정보: `debug_name`, `room_id`, `participant_id`, `language`
- Docker 빌드 스크립트 및 관련 설정 파일 추가
- `.dockerignore`, `Dockerfile`, `build_likelion_jigasi.sh` 등 빌드 인프라 구축

### 모더레이터 정보 전달
- Participant 및 Transcriber에서 모더레이터 여부(`is_moderator`) 정보를 Vosk로 전달
- 로컬에서 빌드한 클래스 파일만 Docker 이미지에서 교체하도록 Dockerfile 최적화
- 기존 `jitsi/jigasi:stable-10431` 베이스 이미지 기반으로 수정된 클래스만 교체

### ChatRoomMember stats_id 추가
- ChatRoomMember 초기화 시 `stats_id` 필드 추가
- Participant 클래스에 `getStatsId()`, `getChatMemberRole()` 메서드 추가
- VoskTranscriptionService에서 참가자의 `stats_id` 정보를 전달

### Vosk 전달 데이터 구조 개선
- Vosk STT 서버에 전달되는 데이터 구조 최적화
- 참가자 역할(`role`) 정보 추가
- JSON 설정 구조 개선으로 더 많은 메타데이터 전달 가능

## 버그 수정

### VoskTranscriptionService NPE 방지
- 오디오 포맷을 사용할 수 없을 때 NPE를 방지하기 위해 `Participant.sendRequest()`에 `audioFormat` null 체크 추가
- 연결 해제된 WebSocket 세션을 처리하기 위해 `VoskWebsocketStreamingSession.sendRequest()`에 `session` null 체크 추가

### 리소스 누수 수정
- `VoskWebsocketStreamingSession`의 WebSocketClient 리소스 누수 수정
- WebSocketClient가 이제 `end()` 및 `onClose()` 메서드에서 적절하게 저장되고 중지됨
- 시간이 지남에 따라 스레드 누적 및 메모리 누수 방지

## 사용법

최적화된 빌드 스크립트:
```bash
# 빠른 증분 빌드
./build_likelion_jigasi.sh

# 클린 빌드 강제
./build_likelion_jigasi.sh --clean

# 커스텀 태그로 빌드
./build_likelion_jigasi.sh -p 1.0.0
```

아래는 원본 README.md의 내용입니다:

Jigasi
======

Jitsi Gateway to SIP: Jitsi Videobridge가 호스팅하는 Jitsi Meet 회의에 일반 SIP 클라이언트가 참여할 수 있도록 하는 서버측 애플리케이션입니다.

설치 및 실행
============

[빠른 설치 가이드]를 사용하여 Jitsi Meet과 함께 Jigasi를 설치하거나, 아래 소스 설치 방법을 따를 수 있습니다.

[빠른 설치 가이드]: https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md

1. 최신 소스 체크아웃:

 ```
 git clone https://github.com/jitsi/jigasi.git
 ```
2. 빌드:

 ```
 cd jigasi
 mvn install -Dassembly.skipAssembly=false
 ```

3. 압축 해제 - 시스템에 따라 `jigasi-linux-x64-{version}.zip`, `jigasi-linux-x86-{version}.zip` 또는 `jigasi-macosx-{version}.zip` 중 선택:

 ```
 cd target/
 unzip jigasi-{os-version}-{version}.zip
 ```

4. brewery 룸에 사용할 XMPP 서버의 muc 컴포넌트 설정. Prosody 서버인 경우: /etc/prosody/prosody.cfg.lua 또는 /etc/prosody/conf.d의 적절한 파일을 편집하고 다음 라인을 추가 (도메인이 'meet.example.com'이라고 가정):

 ```
Component "internal.auth.meet.example.com" "muc"
    storage = "memory"
    modules_enabled = {
      "ping";
    }
    admins = { "focus@auth.meet.example.com", "jigasi@auth.meet.example.com" }
    muc_room_locking = false
    muc_room_default_public_jids = true
 ```

5. SIP 계정 설정

 jigasi/jigasi-home로 이동하여 sip-communicator.properties 파일을 편집합니다. ```<<JIGASI_SIPUSER>>``` 태그를 SIP 사용자명으로 교체 (예: "user1232@sipserver.net"). 그런 다음 ```<<JIGASI_SIPPWD>>``` 위치에 Base64로 인코딩된 비밀번호를 입력합니다.

6. jigasi 제어 룸(brewery)을 위한 xmpp 계정 설정:
    prosodyctl register jigasi auth.meet.example.com topsecret
    sip-communicator.properties 파일에서 ```<<JIGASI_XMPP_PASSWORD_BASE64>>``` 태그를 Base64로 인코딩된 비밀번호(topsecret)로 교체합니다.

6. Jigasi 시작

 ```
 cd jigasi/target/jigasi-{os-version}-{version}/
 ./jigasi.sh
 ```
Jigasi가 시작되면 XMPP 서버에 등록하고 brewery 룸에 연결합니다.

작동 방식
============

Jigasi는 SIP 클라이언트로 등록되며 전화를 받거나 Jitsi Meet에서 발신 전화를 걸 수 있습니다. Jigasi는 SIP 서버가 아닙니다. SIP 서버와 B2BUA가 Jitsi Meet에 연결할 수 있도록 하는 커넥터일 뿐입니다. XMPP 시그널링, ICE, DTLS/SRTP 종료 및 다중 SSRC 처리를 담당합니다.

발신 전화
==============

Jitsi Meet 애플리케이션에서 전화를 걸려면 '설치 및 실행' 섹션에 설명된 대로 Jigasi를 구성하고 시작해야 합니다. 참가자 패널의 초대 대화 상자에서 전화 참가자를 초대(다이얼 아웃)할 수 있습니다.

수신 전화
==============

Jigasi는 특정 ID로 SIP 서버에 등록되며 전화를 받습니다. Jigasi가 호출을 받으면 초대 헤더에서 전화가 연결될 Jitsi Meet 회의 이름이 포함된 'Jitsi-Conference-Room' 헤더를 찾습니다. 헤더가 없으면 'org.jitsi.jigasi.DEFAULT_JVB_ROOM_NAME' 설정 속성에 지정된 룸에 참여합니다. 변경하려면 'jigasi-home/sipcommunciator.properties' 파일을 편집하세요.

예시:

'Jitsi-Conference-Room': 'room1234@conference.meet.example.com"' 헤더가 포함된 SIP INVITE를 받으면 Jigasi는 'https://meet.example.com/room1234' 회의에 참여합니다 (도메인이 'meet.example.com'이라고 가정).

SIP 및 전사 설정
=======================================

SIP 및 전사 기능을 활성화하거나 비활성화할 수 있습니다. 기본적으로
`jigasi-home/sip-communicator.properties`의
`org.jitsi.jigasi.ENABLE_TRANSCRIPTION=false` 및
`org.jitsi.jigasi.ENABLE_SIP=true` 속성은
SIP을 활성화하고 전사를 비활성화합니다. 변경하려면 원하는 속성을 `true` 또는 `false`로 설정하세요.


Jigasi를 사용하여 Jitsi Meet 회의 전사하기
==================================================

Jigasi를 거의 실시간 전사 및 번역 제공자로 사용할 수 있으며, 회의 종료 후 완전한 전사본도 제공합니다. jitsi-meet 메뉴의 `자막` 버튼을 사용하여 수행할 수 있습니다.

현재 Jigasi는 음성-텍스트 결과를 jitsi-meet에 일반 텍스트 또는 JSON으로 보낼 수 있습니다. JSON으로 보내면 Jitsi Meet가 비디오에 자막을 제공하고, 일반 텍스트는 채팅에 게시됩니다. Jigasi는 룸에 입장할 때 최종 완전한 전사본이 제공될 위치의 링크도 제공합니다(구성된 경우).

회의에서 jigasi를 전사기로 구성하려면 jitsi-meet 설정에서 숨김으로 설정된 특정 도메인으로 로그인해야 합니다.
prosody 설정(/etc/prosody/conf.d/meet.example.com.cfg.lua)에 다음이 필요합니다:

```
VirtualHost "recorder.meet.example.com"
  modules_enabled = {
    "ping";
  }
  authentication = "internal_hashed"
```

가상 호스트 설정을 추가했다면 prosody를 재시작한 다음 전사기 계정을 생성합니다:

```
prosodyctl register transcriber recorder.yourdomain.com jigasirecorderexamplepass
```

`/etc/jitsi/meet/meet.example.com-config.js` 파일을 편집하고 다음을 추가/설정:

```
config.hiddenDomain = "recorder.meet.example.com";
config.transcription = { enabled: true };
```

그리고 jigasi 설정(`/etc/jitsi/jigasi/sip-communicator.properties`)에서:

```
org.jitsi.jigasi.ENABLE_SIP=false
org.jitsi.jigasi.ENABLE_TRANSCRIPTION=true
org.jitsi.jigasi.xmpp.acc.USER_ID=transcriber@recorder.meet.example.com
org.jitsi.jigasi.xmpp.acc.PASS=jigasirecorderexamplepass
org.jitsi.jigasi.xmpp.acc.ANONYMOUS_AUTH=false
org.jitsi.jigasi.xmpp.acc.ALLOW_NON_SECURE=true
```

전사 제공자(Google, Vosk 등)를 구성하고 jigasi를 재시작합니다.


Jigasi는 Google Cloud 음성-텍스트 API, Vosk 음성 인식 서버, 커스텀 Whisper, Oracle Cloud AI Speech를 포함한 여러 전사 서비스를 지원합니다.

Google 전사 설정
====================

Jigasi가 전사기로 작동하려면 룸의 모든 참가자의 오디오를 외부 음성-텍스트 서비스로 보냅니다. [Google Cloud 음성-텍스트 API](https://cloud.google.com/speech/)를 사용하려면 Jigasi를 실행하는 머신에 [Google Cloud SDK](https://cloud.google.com/sdk/docs/)를 설치해야 합니다. 일반 debian/ubuntu 환경에 설치하려면:

```
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt-get update && sudo apt-get install google-cloud-cli

gcloud init
gcloud auth application-default login
```

Jigasi에서 Google cloud api 인증에 사용할 파일이 생성됩니다. 다음과 같은 결과가 표시됩니다:
`Credentials saved to file: [/root/.config/gcloud/application_default_credentials.json]`

파일을 Jigasi 설정으로 이동하고 권한을 변경합니다:

```
mv /root/.config/gcloud/application_default_credentials.json /etc/jitsi/jigasi
chown jigasi:jitsi /etc/jitsi/jigasi/application_default_credentials.json
```

`/etc/jitsi/jigasi/config` 파일의 끝에 다음을 추가:

```
# Credential for Google Cloud Speech API
GOOGLE_APPLICATION_CREDENTIALS=/etc/jitsi/jigasi/application_default_credentials.json
```

그리고 Jigasi를 재시작합니다.

Vosk 전사 설정
==================

[Vosk 음성 인식 서버](https://github.com/alphacep/vosk-server)를 사용하려면 docker로 서버를 시작합니다:

```
docker run -d -p 2700:2700 alphacep/kaldi-en:latest
```

그런 다음 `/etc/jitsi/jigasi/sip-communicator.properties`에서 다음 속성으로 전사 클래스를 구성합니다:

```
org.jitsi.jigasi.transcription.customService=org.jitsi.jigasi.transcription.VoskTranscriptionService
```

마지막으로 `/etc/jitsi/jigasi/sip-communicator.properties`에서 VOSK 서비스의 웹소켓 URL을 구성합니다:

VOSK 서버 인스턴스가 하나만 있는 경우:

```
org.jitsi.jigasi.transcription.vosk.websocket_url=ws://localhost:2700
```

다른 언어를 전사하기 위한 여러 VOSK 인스턴스가 있는 경우 JSON 형식으로 다른 VOSK 인스턴스의 URL을 구성합니다:
```
# org.jitsi.jigasi.transcription.vosk.websocket_url={"en": "ws://localhost:2700", "fr": "ws://localhost:2710"}
```

Whisper 전사 설정
==================

자체 Whisper 버전([jitsi/skynet](https://github.com/jitsi/skynet) 확인)을 사용하려면 `/etc/jitsi/jigasi/sip-communicator.properties`에서 다음 속성을 구성합니다:

```
org.jitsi.jigasi.transcription.customService=org.jitsi.jigasi.transcription.WhisperTranscriptionService
org.jitsi.jigasi.transcription.whisper.websocket_url=wss://<YOUR-DOMAIN>:<<PORT>>
```

ASAP 인증도 활성화하려면 [문서](https://github.com/jitsi/skynet/blob/master/docs/streaming_whisper_module.md) 및 이 README의 전사 옵션 섹션을 참조하세요.


Oracle Cloud AI Speech 전사 설정
==================

[Oracle Cloud AI Speech](https://docs.oracle.com/en-us/iaas/Content/speech/home.htm)를 사용하려면 `/etc/jitsi/jigasi/sip-communicator.properties`에서 다음 속성을 구성해야 합니다:

```
org.jitsi.jigasi.transcription.customService=org.jitsi.jigasi.transcription.OracleTranscriptionService
org.jitsi.jigasi.transcription.oci.websocketUrl=wss://realtime.aiservice-<<ENV>>.<<REGION>>.oci.oraclecloud.com
```

또한 `/usr/share/jigasi/.oci` 아래에 유효한 OCI 자격 증명을 배치해야 합니다. 또는 `OCI_CONFIG_FILE` 환경 변수를 설정하여 다른 위치를 가리킬 수 있습니다.


LibreTranslate 번역 설정
==================

번역을 위해 [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate)를 사용하려면 `/etc/jitsi/jigasi/sip-communicator.properties`에서 다음 속성을 구성합니다:

```
org.jitsi.jigasi.transcription.translationService=org.jitsi.jigasi.transcription.LibreTranslateTranslationService
org.jitsi.jigasi.transcription.libreTranslate.api_url=http://localhost:5000/translate
```

Jigasi와 함께 docker 컨테이너를 실행합니다:
```
docker run -d -p 5000:5000 libretranslate/libretranslate
```
기본적으로 LibreTranslate 서버는 요청 수신을 시작하기 전에 모든 언어 모델을 다운로드합니다. 볼륨 설정이나 사용 가능한 언어 설정으로 다운로드 시간을 줄이려면 [문서](https://github.com/LibreTranslate/LibreTranslate/blob/main/README.md)를 참조하세요.

전사 옵션
=====================

전사에 관한 여러 구성 옵션이 있습니다. 이들은 `/etc/jitsi/jigasi/sip-communicator.properties`에 배치해야 합니다. 속성 파일에 속성이 설정되지 않으면 기본값이 사용됩니다. Jigasi가 회의실에 참여할 수 있도록 유효한 XMPP 계정도 설정해야 합니다.

<table>
    <tr>
        <th>속성 이름</th>
        <th>기본값</th>
        <th>설명</th>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.DIRECTORY</td>
        <td>/var/lib/jigasi/transcripts</td>
        <td>최종 전사본을 저장하고 제공하는 데 사용할 폴더</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.BASE_URL</td>
        <td>http://localhost/</td>
        <td>최종 전사본을 제공하는 데 사용할 기본 URL. 전사본을 제공하는 데 사용되는 URL은 이 기본 URL에 전사본 파일 이름을 추가한 것</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.jetty.port</td>
        <td>-1</td>
        <td>최종 전사본을 제공하는 데 사용할 포트. 기본값은 -1이며, 이는 전사본 파일을 제공하는 Jetty 인스턴스가 꺼져 있음을 의미</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.ADVERTISE_URL</td>
        <td>false</td>
        <td>Jigasi가 룸에 참여할 때 최종 전사본을 제공할 URL을 알릴지 여부</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.SAVE_JSON</td>
        <td>false</td>
        <td>최종 전사본을 JSON으로 저장할지 여부. 이 형식은 사람이 읽기 어려움</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.SAVE_TXT</td>
        <td>true</td>
        <td>최종 전사본을 일반 텍스트로 저장할지 여부</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.SEND_JSON</td>
        <td>true</td>
        <td>결과가 들어오면 채팅방에 JSON으로 보낼지 여부. 이렇게 하면 자막이 표시됨</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.SEND_TXT</td>
        <td>false</td>
        <td>결과가 들어오면 채팅방에 일반 텍스트로 보낼지 여부. 이렇게 하면 채팅에 다소 스팸이 발생함</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.remoteTranscriptionConfigUrl</td>
        <td></td>
        <td>
            사용할 전사 서비스를 검색하기 위해 https://YOUR-URL/tenant에 GET 요청을 수행합니다.
            <code>transcriberType</code> 키가 다음 값 중 하나로 설정된 JSON 응답이 예상됩니다:
            <code>GOOGLE</code>, <code>EGHT_WHISPER</code> (<a href="github.com/jitsi/skynet">jitsi/skynet</a> 참조),
            <code>ORACLE_CLOUD_AI_SPEECH</code> 또는 <code>VOSK</code>. 응답이 유효하지 않거나 요청이 실패하면
            <code>org.jitsi.jigasi.transcription.customService</code>의 값을 사용하려고 시도합니다. 값이 설정되지 않은 경우
            요청을 하지 않습니다.
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.remoteTranscriptionConfigUrl.key</td>
        <td></td>
        <td>위 요청을 발행할 때 ASAP JWT에 서명하기 위한 Base64 RSA256 개인 키</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.remoteTranscriptionConfigUrl.kid</td>
        <td></td>
        <td>키의 ID</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.remoteTranscriptionConfigUrl.aud</td>
        <td></td>
        <td>JWT audience</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.customService</td>
        <td></td>
        <td>
            GoogleCloudTranscriptionService, WhisperTranscriptionService
            (<a href="github.com/jitsi/skynet">jitsi/skynet</a> 참조), OracleTranscriptionService 및
            VoskTranscriptionService 중 사용할 전사 서비스
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.google_model</td>
        <td>latest_long</td>
        <td>
            Google 음성-텍스트 API에서 사용하는 모델, 사용 가능한 모델은
            <a href="https://cloud.google.com/speech-to-text/docs/transcription-model">여기</a>에서 확인
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.whisper.private_key</td>
        <td></td>
        <td>
            <code>org.jitsi.jigasi.transcription.WhisperTranscriptionService</code>가 선택될 때
            ASAP JWT에 서명하기 위한 base64 RSA256 개인 키
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.whisper.private_key_name</td>
        <td></td>
        <td><code>org.jitsi.jigasi.transcription.WhisperTranscriptionService</code> JWT의 키 ID</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.whisper.jwt_audience</td>
        <td></td>
        <td><code>org.jitsi.jigasi.transcription.WhisperTranscriptionService</code> JWT의 audience</td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.whisper.websocket_url</td>
        <td>ws://localhost:8000/ws</td>
        <td>
            <code>org.jitsi.jigasi.transcription.WhisperTranscriptionService</code>
            전사 서비스의 웹소켓 URL
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.oci.websocketUrl</td>
        <td></td>
        <td>
            <code>org.jitsi.jigasi.transcription.OracleTranscriptionService</code>
            전사 서비스의 웹소켓 URL
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.oci.compartmentId</td>
        <td></td>
        <td>
            <code>org.jitsi.jigasi.transcription.OracleTranscriptionService</code>
            전사 서비스의 컴파트먼트 ID
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.oci.finalThresholdMs</td>
        <td>500</td>
        <td>
            최종 전사본이 전송될 시간(밀리초)
        </td>
    </tr>
    <tr>
        <td>org.jitsi.jigasi.transcription.oci.interimThresholdMs</td>
        <td>500</td>
        <td>
            중간 전사본이 전송될 시간(밀리초)
        </td>
    </tr>
</table>

제어 MUC 호출 (brewery)
=======================================

발신 전화의 경우 jigasi는 기본적으로 brewery(XMPP MUC)라는 제어 룸을 사용하여 구성합니다.
MUC를 사용하여 구성하려면 XMPP 서버에 연결하는 데 사용할 XMPP 계정을 추가하고
`org.jitsi.jigasi.BREWERY_ENABLED=true` 속성을 추가해야 합니다.
다음은 XMPP 계정 속성의 예입니다:
```
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1=acc-xmpp-1
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.ACCOUNT_UID=Jabber:jigasi@auth.meet.example.com
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.USER_ID=jigasi@auth.meet.example.com
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_SERVER_OVERRIDDEN=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.SERVER_ADDRESS=<xmpp_server_ip_address>
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.SERVER_PORT=5222
#net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.BOSH_URL=https://xmpp_server_ip_address/http-bind
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.ALLOW_NON_SECURE=true
#base64 AES keyLength:256 or 128
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.PASSWORD=<xmpp_account_password>
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.AUTO_GENERATE_RESOURCE=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.RESOURCE_PRIORITY=30
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.KEEP_ALIVE_METHOD=XEP-0199
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.KEEP_ALIVE_INTERVAL=30
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.CALLING_DISABLED=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.JINGLE_NODES_ENABLED=false
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_CARBON_DISABLED=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.DEFAULT_ENCRYPTION=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_USE_ICE=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_ACCOUNT_DISABLED=false
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_PREFERRED_PROTOCOL=false
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.AUTO_DISCOVER_JINGLE_NODES=false
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.PROTOCOL=Jabber
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_USE_UPNP=false
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IM_DISABLED=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.SERVER_STORED_INFO_DISABLED=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.IS_FILE_TRANSFER_DISABLED=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.USE_DEFAULT_STUN_SERVER=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.ENCRYPTION_PROTOCOL.DTLS-SRTP=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.ENCRYPTION_PROTOCOL_STATUS.DTLS-SRTP=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.OVERRIDE_ENCODINGS=true
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.G722/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.GSM/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.H263-1998/90000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.H264/90000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.PCMA/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.PCMU/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.SILK/12000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.SILK/16000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.SILK/24000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.SILK/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.VP8/90000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.iLBC/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.opus/48000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.speex/16000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.speex/32000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.Encodings.speex/8000=0
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.BOSH_URL_PATTERN=https://{host}{subdomain}/http-bind?room={roomName}
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.DOMAIN_BASE=meet.example.com
net.java.sip.communicator.impl.protocol.jabber.acc-xmpp-1.BREWERY=JigasiBrewery@internal.auth.meet.example.com

```
`BOSH_URL_PATTERN` 속성은 이 계정에서 전화를 받을 때 jigasi에서 사용할 bosh URL입니다.

`BREWERY`의 값은 jigasi가 연결할 brewery 룸의 이름입니다.
해당 룸은 다음 속성으로 jicofo에서 구성되어야 합니다:
`org.jitsi.jicofo.jigasi.BREWERY=JigasiBrewery@internal.auth.meet.example.com` 또는 새 jicofo 설정에서:
`hocon -f /etc/jitsi/jicofo/jicofo.conf set jicofo.jigasi.brewery-jid '"JigasiBrewery@internal.auth.meet.example.com"'`
여기서 prosody는 등록된 muc 컴포넌트가 있어야 합니다: `internal.auth.meet.example.com`.

jigasi가 사용하는 XMPP 제어 MUC의 구성은 `/configure/`에 대한 REST 호출을 사용하여 런타임에 수정할 수 있습니다.

# XMPP 제어 MUC 추가
구성이 포함된 JSON을 `/configure/call-control-muc/add`에 게시하여 새 XMPP 제어 MUC를 추가할 수 있습니다:
```
{
  "id": "acc-xmpp-1",
  "ACCOUNT_UID":"Jabber:jigasi@auth.meet.example.com@meet.example.com",
  "USER_ID":"jigasi@auth.meet.example.com",
  "IS_SERVER_OVERRIDDEN":"true",
  .....
}
```

지정된 ID의 구성이 이미 있으면 요청은 성공(200 반환)하지만 구성은 업데이트되지 않습니다. 기존 구성을 업데이트해야 하는 경우 먼저 제거한 다음 다시 추가해야 합니다.

# XMPP 제어 MUC 제거
ID가 포함된 JSON을 `/configure/call-control-muc/remove`에 게시하여 XMPP 제어 MUC를 제거할 수 있습니다:
```
{
  "id": "acc-xmpp-1"
}
```

JSON 형식이 예상대로이고 연결을 찾아 제거한 경우에만 요청이 성공(200 반환)합니다.
