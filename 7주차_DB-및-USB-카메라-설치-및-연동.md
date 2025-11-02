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
![alt](https://i.ifh.cc/MBQJAz.png)

전체 노드 구성이다.

### inject노드
![alt](https://i.ifh.cc/tm98Ko.png)

### chart 노드
![alt](https://i.ifh.cc/VBxV5x.png)

### usbcamera 노드
![alt](https://i.ifh.cc/yklHQ0.png)

### base64 노드
![alt](https://i.ifh.cc/kQqHHJ.png)

### template 노드
![alt](https://i.ifh.cc/1koxml.png)

![alt](https://i.ifh.cc/1koxml.png)

### image 노드
![alt](https://i.ifh.cc/OHR0cp.png)

# 개별 프로젝트 계획서

## 주제 1: 환기 알림 시스템

실내 공기 상태와 사람의 혼잡도를 카메라로 모니터링 하여 환기가 필요할 때 알림을 주는 시스템

### 배경 및 필요성

+ 교실·스터디룸·회의실·도서관·카페 등에서는 사람이 많아지면 CO₂·온·습도·미세먼지 수준이 악화되고 환기·냉난방 제어가 필요해진다.

+ 수동 확인 대신 자동 모니터링·알림이 있으면 환기 시점 판단, 시설 이용 최적화, 에너지 절감, 안전·보건 대응이 가능하다.

+ 카메라로 사람 수를 추정하고 DHT11으로 온·습도를 같이 보면 “혼잡 → 공기악화” 관계를 실시간으로 포착해 자동화 제어에도 활용할 수 있다.

### 전체 시스템 개요

USB 카메라(사람 수 추정) + DHT11(온·습도)+ Node-RED(데이터 수집·처리·알림·대시보드)로 실시간 혼잡, 공기질 모니터링과 알림

### 전체 시스템 구성

![alt](https://i.ifh.cc/nLW4WZ.jpg)

### 파급 효과

+ 공기질 개선: 실시간 환기 타이밍 판단

+ 감염병 관리: 사람 밀집도를 수치로 관리

+ 에너지 절감: 사람이 없을 때 냉난방 자동 절전

+ 시설 운영 효율화: 시간대별 이용량 데이터 확보

## 주제 2: 반려동물 급수/급식 시스템

### 배경 및 필요성

최근 1인 가구 및 반려동물 양육 인구가 증가하면서, 반려동물은 단순한 애완 존재가 아닌 가족 구성원으로 인식되고 있다.
하지만 직장, 학교, 외출 등의 이유로 보호자가 집을 비우는 시간이 길어지며, 다음과 같은 문제가 발생할 수 있다.

+ 물과 사료의 양이 부족해져도 보호자가 즉시 인지하지 못함
+ 외출 중 급식기 잔여량 확인이 어려워 과식 또는 급식 부족 발생
+ 반려동물의 건강 관리를 수동적으로 대응하게 되어 실시간 케어가 불가능

이에 따라, 카메라 기반 상태 확인 + 원격 제어가 가능한 지능형 급식/급수 자동화 시스템의 필요성이 커지고 있다.
이 시스템은 보호자가 언제 어디서든 스마트폰으로 반려동물 상태를 확인하고 물 또는 사료를 공급할 수 있다.

### 전체 시스템 개요

USB 카메라(물/사료 용기 실시간 촬영 및 상태 관측) + Node-RED로 스마트폰에서 영상 확인 + 급수/급식 제어 UI 제공 + 서브모터(물 또는 사료 공급 장치 제어)

### 전체 시스템 구성

![alt](https://i.ifh.cc/z6Zdny.jpg)

### 파급 효과

+ 반려동물 관리: 사료·수분 공급의 지속적인 안정성 확보, 건강 악화 예방

+ 보호자 편의성: 외출/출장 중에도 실시간 확인 + 원격 제어 가능

+ 스마트홈 확장: 조명, 온도 제어 등 다른 IoT 기기와 연동 확장 용이

+ 제품화 가능성: 소형 IoT 자동급식기 형태로 상용화 가능