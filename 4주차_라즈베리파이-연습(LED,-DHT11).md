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

### GPIO
![alt](https://cdn.sparkfun.com/assets/learn_tutorials/4/2/4/header_pinout.jpg)

### 실습1 GPIO 라이브러리 사용

```
from gpiozero import LED

led = LED(12)

while True:
   number_input = int(input("Enter 0 or 1: "))
   if number_input ==1:
       led.on()
       print('P1 on -> led1 on')
   elif number_input == 0:
       led.off()
       print('P1 off -> led1 off')
```