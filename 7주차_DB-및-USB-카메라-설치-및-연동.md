# DB 및 USB 카메라 설치 및 연동

## MariaDB란?

MariaDB는 오픈 소스 관계형 데이터베이스 관리 시스템(RDBMS)이며, MySQL의 창립자들이 MySQL이 오라클에 인수된 후 상용화 우려에 대응해 2009년에 개발한 시스템입니다. MariaDB는 MySQL과 높은 호환성을 유지하며 같은 API 및 명령 체계를 사용해 MySQL을 대체할 수 있고, 무료로 제공됩니다. C와 C++로 작성되었으며, 다양한 운영 체제(Windows, Linux, macOS)와 여러 프로그래밍 언어(C, C#, Java, Python)를 지원합니다.

### MariaDB의 특징

1. MySQL과의 호환성: MariaDB는 MySQL의 포크(fork)로 시작했기 때문에 MySQL에서 사용하던 데이터, 명령어, 클라이언트, 커넥터 등을 거의 그대로 사용할 수 있다.
2. 오픈소스 기반 및 커뮤니티 중심 개발: 전 세계 개발자 커뮤니티의 활발한 참여를 통해 새로운 기능과 보안 업데이트가 지속적으로 제공된다.
3. 고성능 쿼리 처리: 고급 쿼리 옵티마이저, 동적 SQL 실행 계획, 병렬 처리 기능 등을 통해 큰 데이터셋과 복잡한 트랜잭션을 빠르게 처리할 수 있다. MySQL 대비 최대 70%의 성능 향상이 보고되었다.
4. 보안 강화 기능 : 데이터 암호화, SSL/TLS 연결, 감사 로그 등을 제공해 기업 환경에서도 안전하게 데이터를 관리할 수 있습니다.

## mariaDB 설치
```
sudo apt-get install mariadb-server
```
먼저 MariaDB 서버를 설치한다.

```
sudo service mysql start

sudo service mysql status
```
![alt](https://i.ifh.cc/7agmtS.jpg)

MariaDB를 시작하고 정상으로 실행 중인지 확인한다.

```
sudo mysql –u root –p
```
![alt](https://i.ifh.cc/TcYBGR.png)

root 사용자로 접속한다.

```
SET PASSWORD FOR 'root'@'localhost' = PASSWORD('1228');
```
공백으로 넘어갔던 계정의 비밀번호를 설정하고

```
CREATE user ‘raspi_user’@’%’ IDENTIFIED BY ‘123’;
```
![alt](https://i.ifh.cc/pkptck.png)

새 사용자 raspi_user를 생성하고 비밀번호를 설정한다.

```
CREATE DATABASE raspi_dht11 CHARACTER SET utf8 collate utf8_general_ci;

GRANT ALL PRIVILEGES ON *.* TO 'raspi_user'@'%'; 
```
![alt](https://i.ifh.cc/21xAmr.png)

데이터베이스를 생성하고 모든 권한을 부여해 준다.

```
FLUSH PRIVILEGES;
```
변경사항을 즉시 반영하게 한다.

```
show databases;

use raspi_dht11;
```
![alt](https://i.ifh.cc/LY5l63.png)

데이터베이스 목록을 출력한 뒤 raspi_dht11 데이터베이스를 실행하도록 변경한다.

```
CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float,temp_f float, humidity float);

INSERT INTO collect_data VALUES('dht11','2020-10-09 14:15:14',27.4,77,50);
```
테이블을 생성하고 임시 데이터를 삽입 해본다.

```
SELECT * FROM collect_data;
```
![alt](https://i.ifh.cc/fGNrPY.png)

위 코드로 잘 들어갔는지 확인 후

```
ALTER TABLE collect_data CHANGE COLUMN collect_time time DATETIME;

ALTER TABLE collect_data CHANGE COLUMN sensor sensor_id VARCHAR(30);
```
![alt](https://i.ifh.cc/6bwY1M.png)

collect_time 칼럼명을 time 으로 sensor 컬럼명을 sensor_id 로 수정하는 코드를 입력한다.

```
ALTER TABLE collect_data MODIFY COLUMN time datetime AFTER humidity;
```
![alt](https://i.ifh.cc/AWfVt8.png)

time 칼럼을 제일 뒤로 이동시킨뒤 확인하고

```
truncate collect_data;
```
![alt](https://i.ifh.cc/HPOjb7.png)

실습을 위해 테이블을 비워준다.

## Node-Red와 MariaDB 연동

![alt](https://i.ifh.cc/XkV2ZF.png)

먼저 Node-Red에 mysql을 설치한다.

## 노드 구성

![alt](https://i.ifh.cc/XFH6jT.png)

전체 노드 구성이다.

### inject 노드

![alt](https://i.ifh.cc/d4cN2r.png)

### rpi-dht22 노드

![alt](https://i.ifh.cc/AVXMnt.png)

### function 노드

![alt](https://i.ifh.cc/dv8Z79.png)

```
var sensor = msg.topic;

var timezoneOffset = new Date().getTimezoneOffset() *60000;
var localDate = new Date(Date.now() - timezoneOffset);
var timeStr = localDate.toISOString().slice(0, 19).replace('T', ' ');

var temp_c = msg.payload;
var temp_f = temp_c * (9/5) + 32;
var humid = msg.humidity;

msg.payload = [sensor, temp_c, temp_f, humid, timeStr];

msg.topic = 
    "INSERT INTO collect_data (`sensor_id`,`temp_c`,`temp_f`,`humidity`,`time`)" +
    "VALUES (?,?,?,?,?)";
    
console.log(msg.payload);

return msg;
```

위는 function의 코드이다.

### mysql 노드

![alt](https://i.ifh.cc/AQJ9KS.png)

### DB 결과

```
mysql -u raspi_user -p
USE raspi_dht11;
SELECT * FROM collect_data ORDER BY time DESC;
```
위 코드를 입력하면 아래 결과 사진처럼 나온다.

![alt](https://i.ifh.cc/W96j4x.png)

dht11에 문제가 있는 것 같아 dht11 센서를 교체하고 한번 다시 시도해 보겠습니다.

## USB 카메라 설정
```
sudo apt-get install fswebcam
```
![alt](https://i.ifh.cc/fNAGX2.png)

위 소프트 웨어를 설치한다.

```
v4l2-ctl --list-devices
```
![alt](https://i.ifh.cc/wP7KtM.png)

카메라 연결을 확인한다.

```
fswebcam -d /dev/video0 test_image.jpg
```
![alt](https://i.ifh.cc/xLa2am.jpg)

카메라에서 사진을 찍어 test_image.jpg로 저장한다.

### 필수 노드 설치
![alt](https://i.ifh.cc/YV0QMf.png)

![alt](https://i.ifh.cc/1Y8SRl.png)

![alt](https://i.ifh.cc/C6Y5d8.png)

위 3개의 필수 노드를 설치해준다.

## 노드 구성

![alt](https://i.ifh.cc/0PntAc.png)

전체 노드 구성이다.

### inject노드

![alt](https://i.ifh.cc/tm98Ko.png)

### gauge 노드

![alt](https://i.ifh.cc/KZN758.png)

### chart 노드

![alt](https://i.ifh.cc/22sx5O.png)

### usbcamera 노드

![alt](https://i.ifh.cc/yklHQ0.png)

### base64 노드

![alt](https://i.ifh.cc/kQqHHJ.png)

### function 노드

![alt](https://i.ifh.cc/PAN4aC.png)

### template 노드

기능 temmplate 노드

![alt](https://i.ifh.cc/xlW1sl.png)

```
<div style="text-align:center;">
  <img src="data:image/jpeg;base64,{{msg.payload}}" style="width:100%; max-width:480px; border-radius:10px;" />
</div> 
```
UI template 노드

![alt](https://i.ifh.cc/oRAB2R.png)

```
<div style="text-align:center; padding:10px;">
  <h3>📷 현재 촬영된 이미지</h3>
  <img 
    src="data:image/jpeg;base64,{{msg.image}}" 
    alt="Camera Image"
    style="
      width:auto;
      max-width:90%;
      max-height:300px;
      border-radius:10px;
      box-shadow:0 0 10px rgba(0,0,0,0.3);
      object-fit:contain;
    " />
</div>
```
### image 노드
![alt](https://i.ifh.cc/OHR0cp.png)

##  결과

### 플로우 화면

![alt](https://i.ifh.cc/v0mcB6.png)

### 대시보드 화면

![alt](https://i.ifh.cc/NN477K.png)