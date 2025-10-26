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
![alt](https://i.ifh.cc/HXAAT5.png)

## 실습1: 웹 API를 활용한 실시간 날씨 정보 표시기

### 노드 구성

![alt](https://i.ifh.cc/bhjVpF.png)
전체 노드 구성이다.

### text input 노드

![alt](https://i.ifh.cc/681lxY.png)

### function 노드

![alt](https://i.ifh.cc/ZqSxsM.png)

### http request 노드

![alt](https://i.ifh.cc/AQAZXa.png)

### function2 노드

![alt](https://i.ifh.cc/KB1waN.png)

### text 노드

![alt](https://i.ifh.cc/fR3hrY.png)

## 실습2: 사용자 지정 타이머 및 카운트다운 알림 시스템

### 노드 구성

![alt](https://i.ifh.cc/Ry6cGf.png)
전체 노드 구성이다.

### numeric 노드

![alt](https://i.ifh.cc/moHSqh.png)

### change 노드

![alt](https://i.ifh.cc/Vz17oD.png)

### button 노드

![alt](https://i.ifh.cc/rcjGJt.png)

### function 노드

![alt](https://i.ifh.cc/GMXRC4.png)

### delay 노드

![alt](https://i.ifh.cc/VjmtQm.png)

### change 노드


![alt](https://i.ifh.cc/mbSNRB.png)

### notification 노드

![alt](https://i.ifh.cc/1o5k4z.png)

## 실습3: 텍스트 문장 자동 대문자 변환 및 문자열 필터링

### 노드 구성

![alt](https://i.ifh.cc/qJQ9qx.png)
전체 노드 구성이다.

### text input 노드

![alt](https://i.ifh.cc/qsmRn4.png)

### function 노드

![alt](https://i.ifh.cc/59sBYo.png)

### functiom2 노드

![alt](https://i.ifh.cc/k7LCLJ.png)

### text 노드

![alt](https://i.ifh.cc/h7y6LP.png)