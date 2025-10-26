# DB 및 USB 카메라 설치 및 연동

## 
MariaDB란?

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
MariaDB를 시작하고 정상으로 실행 중인지 확인한다.

```
sudo mysql –u root –p
```
root 사용자로 접속한다.

```
SET PASSWORD FOR 'root'@'localhost' = PASSWORD('1228');
```
공백으로 넘어갔던 계정의 비밀번호를 설정하고

```
CREATE user ‘raspi_user’@’%’ IDENTIFIED BY ‘123’;
```

새 사용자 raspi_user를 생성하고 비밀번호를 설정한다.

```
CREATE DATABASE raspi_dht11 CHARACTER SET utf8 collate utf8_general_ci;

GRANT ALL PRIVILEGES ON *.* TO 'raspi_user'@'%'; 
```
데이터베이스를 생성하고 모든 권한을 부여해 준다.

```
FLUSH PRIVILEGES;
```
변경사항을 즉시 반영하게 한다.

```
show databases;

use raspi_dht11;
```
데이터베이스 목록을 출력한 뒤 raspi_dht11 데이터베이스를 실행하도록 변경한다.

```
CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float,temp_f float, humidity float);

INSERT INTO collect_data VALUES('dht11','2020-10-09 14:15:14',27.4,77,50);
```
테이블을 생성하고 임시 데이터를 삽입 해본다.

```
SELECT * FROM collect_data;
```
위 코드로 잘 들어갔는지 확인 후

```
ALTER TABLE collect_data CHANGE COLUMN collect_time time DATETIME;

ALTER TABLE collect_data CHANGE COLUMN sensor sensor_id VARCHAR(30);
```
collect_time 칼럼명을 time 으로 sensor 컬럼명을 sensor_id 로 수정하는 코드를 입력한다.

```
ALTER TABLE collect_data MODIFY COLUMN time datetime AFTER humidity;
```
time 칼럼을 제일 뒤로 이동시킨뒤 확인하고

```
truncate collect_data;
```
실습을 위해 테이블을 비워준다.

## Node-Red와 MariaDB 연동

먼저 Node-Red에 mysql을 설치한다.

## 노드 구성

### inject 노드

### rpi-dht22 노드

### function 노드

### mysql 노드

## USB 카메라 설정