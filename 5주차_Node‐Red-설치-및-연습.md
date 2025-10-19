# Node‐Red 설치 및 연습
## Node‐Red란?
Node-RED는 웹 기반의 시각적 프로그래밍 도구로, 특히 사물 인터넷(IoT) 애플리케이션 개발에 최적화되어 있다. 다양한 하드웨어 장치, API, 온라인 서비스를 노드 단위로 연결해 데이터 흐름(플로우)을 설계할 수 있으며, 드래그 앤 드롭 방식의 그래픽 인터페이스를 제공한다.

### Node‐Red 특징
+ 오픈 소스 플랫폼으로, IBM에서 개발해 현재는 JS Foundation(오픈JS 재단)에 속해 있다.
+ Node.js 환경에서 동작하며, 윈도우, macOS, 리눅스 등 다양한 운영체제에서 사용할 수 있다.
+ 브라우저 기반 편집기로 플로우 작성 및 배포가 가능하며, 수많은 노드를 통해 데이터 수집, 처리, 변환, 시각화, 외부 서비스 연동 등을 손쉽게 구현할 수 있다.

### Node‐Red 활용분야
+ IoT 센서 데이터 수집, 제어 및 모니터링
+ 다양한 네트워크 프로토콜 및 장비 연동(MQTT, HTTP 등)
+ 데이터 전처리, 필터링, 배포 등 다양한 자동화 작업

## Node-Red 설치
라즈베리파이 터미널에 아래와 같은 코드를 입력하고 설치한다.
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

