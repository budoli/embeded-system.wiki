# DHT11

> 온도와 습도를 측정할 수 있는 센서이다. 디지털 신호를 통해 온도와 습도 값을 제공하며 마이크로 컨트롤러와 쉽게 연동할 수 있어 많이 사용된다.

![19a06ad198436ddf18239a10b74617e7](https://github.com/user-attachments/assets/3844e964-f940-48d2-a29f-f74c381dc938)

## DHT11 특징

* 온도 측정 범위: 0 ~ 50°C
* 습도 측정 범위: 20% ~ 90% RH
* 정확도: 온도 ±2°C, 습도 ±5% RH
* 측정 주기: 1초(1Hz)

## DHT11 장●단점
장점:
* 가격이 저렴하고 쉽게 구할 수 있다.
* 디지털 신호 출력이라 데이터를 읽어오기 쉽다.
* 단순한 핀 구조로 설치가 간편하다.

단점:
* 정확도가 상대적으로 낮고, 온도/습도 범위가 제한적이다.
* 반응 속도가 빠르지 않아 실시간 모니터링에 적합하지 않을 수 있다.

## DHT11 핀 구성

DHT11 센서는 보통 3핀이나 4핀 형태로 제공된다.

1. VCC: 전원(3.3V 또는 5V)
2. Data: 데이터 신호 핀 (디지털 출력)
3. GND: 접지

# Node-RED
> Node-RED는 시각적인 프로그래밍 도구로, 사물인터넷(IoT), 자동화, 데이터 수집 및 분석 등 다양한 작업을 손쉽게 구현할 수 있도록 설계된 툴이다. <br> 
웹 기반의 플로우(flow) 기반 인터페이스를 통해 블록처럼 노드를 연결해 로직을 설계할 수 있어 초보자도 쉽게 다룰 수 있다.

![Node-red-icon](https://github.com/user-attachments/assets/a8e9f498-fba9-40a6-98a2-6faaaaeda1aa)

## Node-RED 특징

1. **비주얼 프로그래밍**

    * 노드 기반의 시각적 프로그래밍 환경을 제공하여 코드 작성 없이 기능을 구현할 수 있다.
    * 각 노드에는 특정 기능(HTTP 요청, 데이터 처리, MQTT 통신 등)이 할당되어 있어 필요한 노드를 선택하고 연결해 작업 흐름을 만든다.

2. **다양한 노드 지원**

    * 기본 제공되는 노드 외에도 많은 사용자 정의 노드를 추가할 수 있다.
    * 예를 들어 데이터베이스 연동(MySQL, MongoDB 등), IoT 프로토콜(MQTT), 클라우드 서비스(AWS, IBM Watson 등), 하드웨어 센서와의 연동(DHT11, 아두이노 등)도 지원한다.

3. **확장성과 커뮤니티**

    * Node-RED는 오픈소스 프로젝트로, 활발한 커뮤니티가 존재하며 사용자들이 직접 만든 노드를 NPM(Node Package Manager)을 통해 배포하여 기능을 확장할 수 있다.

4. **플랫폼 독립적**

    * Node-RED는 라즈베리 파이, 클라우드 서버, 데스크톱 등 다양한 플랫폼에서 구동된다.
    * Node.js 기반으로 개발되어 윈도우, 리눅스, MacOS 등에서도 동작한다.

5. **웹 기반 인터페이스**

    * 설치 후 웹 브라우저에서 로컬 서버 또는 원격 서버로 접속해 작업할 수 있어 편리하다.
    * URL은 기본적으로 `http://<서버 IP>:1880`이며, 여기서 플로우 작성과 배포, 디버깅 등이 가능하다.

## Node-RED 구성 요소

1. **노드(Node)**

    * **Node**는 Node-RED의 기본 작업 단위로, 각 노드는 특정 기능을 수행합니다. 예를 들어, `HTTP 요청`을 보내거나 `데이터베이스에 쿼리`를 보내거나 `장치를 제어`하는 등의 작업을 한다.
    * 노드는 **입력 노드**, **출력 노드**, **처리 노드**로 구분할 수 있다.
        * **입력 노드**: 데이터를 수집하는 역할을 합니다. 예를 들어, HTTP 요청을 받거나 MQTT 메시지를 구독하여 데이터를 가져온다.
        * **출력 노드**: 외부로 데이터를 내보내는 역할을 합니다. 데이터베이스에 저장하거나 다른 서버로 전송할 때 사용된다.
        * **처리 노드**: 데이터 처리 및 변환을 수행하며, 필터링이나 포맷 변환 등을 담당한다.

2. **플로우(Flow)**

    * **Flow**는 노드를 연결해 구성한 전체 작업 흐름으로, 여러 노드가 연결되어 다양한 작업을 순차적 또는 병렬로 수행한다.
    * Node-RED에서는 여러 플로우를 동시에 구성할 수 있으며, 각 플로우는 독립적으로 실행될 수도 있고 다른 플로우와 상호작용할 수도 있다.

3. **메시지(msg)**

    * **메시지**는 노드 간에 전달되는 데이터의 단위로, Node-RED에서 `msg` 객체 형태로 사용된다.
    * `msg.payload`에 주요 데이터가 저장되며, 필요한 경우 `msg.topic`, `msg.headers`와 같은 추가 정보도 포함할 수 있다.
    * 노드 간 메시지가 전달되면서 데이터가 처리되고 변환되며, 각 노드에서 `msg` 객체를 수정하여 다음 노드로 전달한다.

4. **대시보드**

    * Node-RED는 `node-red-dashboard` 플러그인을 통해 대시보드를 제공할 수 있다.
    * 대시보드를 사용하면 데이터 시각화, 모니터링, 사용자 인터페이스 구성 등을 쉽게 할 수 있습니다. 그래프, 차트, 버튼, 슬라이더 등을 사용해 실시간으로 데이터를 확인하거나 컨트롤할 수 있다.

5. **설정 및 환경 변수(Context)**
    * **Context**는 노드 내부 또는 플로우 전체에서 사용할 수 있는 데이터 저장소이다.
        * 노드 스코프: 특정 노드에서만 접근할 수 있는 데이터.
        * 플로우 스코프: 같은 플로우 내의 모든 노드가 공유할 수 있는 데이터.
        * 글로벌 스코프: Node-RED 인스턴스 전체에서 공유되는 데이터로 모든 플로우에서 접근할 수 있다.
    * 환경 변수는 플로우에서 전역적으로 사용할 수 있어, API 키나 디바이스 ID와 같은 값을 설정할 때 유용하다.

6. **편집기(Editor)**
    * 편집기는 Node-RED의 웹 기반 인터페이스로, 노드를 추가하거나 연결하고, 메시지 흐름을 확인하고 디버깅하는 등 모든 플로우를 설계하는 작업을 할 수 있다.
    * 기본적으로 `http://<라즈베리파이 IP>:1880`와 같은 URL로 접속할 수 있다.
    * 편집기에서는 노드를 구성하고 배포(deploy)하며 실시간으로 플로우를 확인할 수 있다.

## Node-RED 사용 예시

* **IoT 프로젝트**: 온도/습도 센서(DHT11 등)로 측정된 데이터를 MQTT로 클라우드에 보내거나 실시간으로 모니터링.
* **자동화 시스템**: 특정 조건에 따라 조명, 히터 등 장치를 자동으로 제어.
* **데이터 수집 및 분석**: 센서 데이터, API 응답 데이터를 수집하고, 시각화하거나 DB에 저장하여 분석.

# DHT11 온습도 센서 제어

### 1. 회로연결
* VCC - 1번 핀
* GND - 6번 핀
* DATA - 7번 핀 (GPIO4)

### 2. 라즈베리파이 운영체제 업데이트 및 업그레이드
```bash
sudo apt-get upgate
sudo apt-get upgrade
```

### 3. Python3, pip 설치
```bash
sudo apt-get install python3.8 python3-pip
```
이 안된다면 

```bash
sudo apt install build-essential python-dev python-openssl
```
### 4. DHT11 실습 라이브러리 설치 및 파이썬 코드

1. `git clone https://github.com/adafruit/Adafruit_Python_DHT.git`으로 라이브러리 설치
2. 설치한 라이브러리 폴더로 이동 `sudo python setup.py install` 명령어를 실행한다
3. 다시 home으로 이동하여 `sudo apt-get install -y libgpiod-dev` 명령어로 libgpiod설치
4. `sudo pip3 install adafruit-circuitpython-dht` 명령어로 라이브러리 설치
5. `sudo nano simpletest.py` 파일을 생성 후 코드를 넣는다
```python
﻿import time
import board
import adafruit_dht
dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```
![image](https://github.com/user-attachments/assets/98d73b9b-f2f0-45bc-9d46-540f33cac079)

### 1. node.js 설치
```bash
# Node.js 설치 스크립트 다운로드 및 실행
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 2. node-red 설치
```bash
sudo npm install -g --unsafe-perm node-red
```
### 3. dht11 제어를 위한 패키지 다운
```bash
sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor
```
### 4. node-red 실행
```bash
node-red-start
```

![image](https://github.com/user-attachments/assets/7f285995-c66d-4046-a014-d74ac82f36de)

![image](https://github.com/user-attachments/assets/f0f3674c-6446-42d9-837d-ae82ab6eb874)
