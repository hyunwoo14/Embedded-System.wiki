# 라즈베리파이 연습(LED, DHT11)

## 전기전자이론

### 전압과 전류

전압은 회로 내에서 전자의 흐름을 만들어 내는 "힘"이며, 단위는 볼트(V)이다. 두 지점 사이의 전기적 위치에너지 차이를 의미하며, 전자는 이 힘에 의해 이동하고, 그 흐름이 바로 전류이다. 전류는 단위 시간당 흐르는 전하의 양으로 정의하며, 단위는 암페어(A)이다. 전위차가 커질수록 전류의 흐름이 더 활발하게 일어난다.

### 옴의 법칙

옴의 법칙은 전기회로에서 전압(V), 전류(I), 저항(R)의 관계를 수식으로 표현한다.

V = I × R
+ V: 전압(볼트, V)
+ I: 전류(암페어, A)
+ R: 저항(옴, Ω)

![alt](https://techweb.rohm.co.kr/wp-content/uploads/2025/04/01_ohms_law_triangle.webp)

옴의 법칙에 따라 저항이 높아지면 같은 전압에서 흐르는 전류는 줄어들고, 저항이 낮으면 전류가 커진다. 이 법칙은 회로 설계와 해석의 기본 도구이다.

### 아날로그와 디지털 신호

![alt](https://d2u1z1lopyfwlx.cloudfront.net/thumbnails/ca904495-871a-5bfb-b854-4bea1978e23b/bdb0473e-2735-5f9e-9d8d-b9e75c1fca23.jpg)
+ 아날로그 신호는 시간에 따라 연속적으로 변화하는 신호이며, 소리나 온도 등 자연의 대부분이 아날로그 형태다.
+ 디지털 신호는 연속적이지 않고, 불연속적인 값(0과 1)만을 사용하며, 컴퓨터나 마이크로프로세서 등이 디지털 신호로 정보를 처리한다.

### 직류(DC)와 교류(AC)

![alt](https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/4391/11599.png)
+ 직류(Direct Current): 전류가 항상 한 방향으로만 흐르는 형태를 의미하며, 직류에서는 전압과 전류가 일정하게 유지된다.
+ 교류(Alternating Current): 전류가 일정한 주기로 방향과 크기가 변하는 형태를 의미하며, 전류와 전압이 정현파(사인파)형태로 변동한다.

## LED 실습

### GPIO 구조
![alt](https://mblogthumb-phinf.pstatic.net/MjAxODEwMDFfMTk4/MDAxNTM4MzI0MTU0ODk3.kw20vewOPPIvv0FSGxNfWpSL59HX--QzcdCBFZK4ttQg.ApQUm-4dA045KRV1Lbrz0_uB5V6k3IPZqYCaiHV9q_gg.JPEG.pk3152/%EB%9D%BC%EC%A6%88%EB%B2%A0%EB%A6%AC%ED%8C%8C%EC%9D%B4GPIO.jpg?type=w800)

## 실습1 GPIO 라이브러리 사용

### 실습 코드

![alt](https://i.ifh.cc/qTDpOq.png)

### 연결 구조

![alt](https://i.ifh.cc/wAoQdN.jpg)

### 실습 결과

![alt](https://i.ifh.cc/l8LNCB.jpg)

## LED 실습2 Pull-up 저항 실습

![alt](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FXcKVc%2Fbtrr9z9fI2K%2FAAAAAAAAAAAAAAAAAAAAADqRcqGSvFPjXk8Ok6HE_L5chVUvsIpA0ybYSXk411Ki%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3DuqMXXrTnU7ShPRZ3gkVEukoEq%252B4%253D)

+ Pull-up 저항은 입력 핀을 전원(VCC)에 연결하는 저항이다.
+ 스위치를 OFF(열림)하면 입력 핀은 저항을 통해 VCC에 연결되어 논리 ‘1’(HIGH) 값을 갖게 된다.
+ 스위치를 ON(닫힘)하면 입력 핀은 바로 GND에 연결되어 논리 ‘0’(LOW) 값이 된다.

### 실습 코드

![alt](https://i.ifh.cc/YYg7Ln.png)

### 연결 구조

![alt](https://i.ifh.cc/wH7hBV.jpg)

### 실습 결과

https://github.com/user-attachments/assets/cb4218af-645d-4bee-83a0-bd11f7d83c8e

## LED 실습3 Pull-down 저항 실습

![alt](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FboUb7K%2Fbtrr2SbktWT%2FAAAAAAAAAAAAAAAAAAAAANYt7LK22xBapn6kd9tGCQrHrxIwJKgNrg9qeyd67SKh%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3DX%252BDprNUH%252BqAcCsRyJCDO52q8Ja8%253D)

+ Pull-down 저항은 입력 핀을 GND에 연결하는 저항이다.
+ 스위치를 OFF(열림)하면 입력 핀은 저항을 통해 GND에 연결되어 논리 ‘0’(LOW) 값을 갖게 된다.
+ 스위치를 ON(닫힘)하면 입력 핀은 바로 VCC에 연결되어 논리 ‘1’(HIGH) 값이 된다.
+ 주로 입력이 평상시 0(LOW)이길 원할 때 사용한다.

### 실습 코드

![alt](https://i.ifh.cc/xXoH2w.png)

### 연결 구조

![alt](https://i.ifh.cc/am05lz.jpg)

### 실습 결과

https://github.com/user-attachments/assets/88c93151-902d-4c75-824d-3b950cb2ec80

## DHT11 실습

### 실습 환경 구성

먼저 운영체제를 업그레이드 해주고
```
sudo apt-get update
sudo apt-get upgrade
```

VNC Viewer에서 원격 접속을 한 뒤

```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
```
깃 파일을 클론해서 홈 디렉토리에 설치한다.

"cd Adafruit_Python_DHT"를 입력해서 해당 폴더로 이동한 뒤

```
sudo python setup.py install
```
위 명령어를 실행해준다.

다음 홈 디렉토리로 이동해서

```
sudo apt-get install –y libgpiod-dev
```
명령어로 libgpiod를 설치한다.

```
gpiodetect
```
위 명령어가 실행된다면 libgpiod가 설치가 완료 된 것이다.

```
sudo usermod -aG gpio pi
```
위 명령어로 gpio 그룹에 사용자가 추가되어 있는지 확인한 뒤 리붓한다.

다음으로
```
sudo pip3 install adafruit-circuitpython-dht
```
이 명령어로 dht11 실습을 위한 파이썬 라이브러리를 설치한다.

오류가 나지 않는다면 그대로 진행하면 되지만 
''error: externally-managed-environment''로 시작하는 오류 메세지가 나온다면 가상환경을 생성해서 파이썬 라이브러리를 설치한다.

```
python3 -m venv ~/dht11_env
```
위 명령어로 가상환경을 생성하고

```
source ~/dht11_env/bin/activate
```
가상환경을 활성화 해준다.

```
pip3 install adafruit-circuitpython-dht
```
다음으로 가상환경 내에서 파이썬 라이브러리를 설치했다.

geany에서 홈 디렉토리에 파일을 생성한 다음
```
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```
이 코드를 입력해준다.

### 연결 구조
![alt](https://i.ifh.cc/AM7ZLy.jpg)

### 결과 화면
![alt](https://i.ifh.cc/l2XrCs.jpg)

### 오류
실습 환경은 다 진행하고 파일도 읽었는데 계속 센서 인식이 안되어서 추후 수정하겠습니다.
연결 문제 혹은 선 자체 불량 센서 문제 실행 환경 문제가 있는데 연결과 선은 있는대로 다 해보았고 실행 환경도 파일 인식까지 문제가 없는 것으로 보아 잘 모르겠습니다. 