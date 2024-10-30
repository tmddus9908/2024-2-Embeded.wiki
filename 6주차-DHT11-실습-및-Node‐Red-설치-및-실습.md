# 목차
1. DHT11실습
2. Node-Red 설치 및 실습

---
1-1 라즈베리파이 운영체제 업데이트 및 업그레이드
```
sudo apt-get update
sudo apt-get upgrade 
```

1-2 python3, pip 설치 -> 라즈비안OS를 풀버전으로 설치하게 되면 node.js, python, node-red 전부 깔려있다.

```
파이썬 버전 확인
python -V
```

1-3 DHT11 실습 파이썬 코드 라이브러리 설치
- Adafruit DHT 라이브러리 설치
```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
cd Adafruit_Python_DHT
sudo python setup.py install 설치가 안된다면 뒤에 --force-pi 붙일 것
```
![image](https://github.com/user-attachments/assets/302a3145-cfe0-4198-9666-c72d5b5f1630)

오류로인해 가상 환경을 만들고 다시 시도
```
가상환경 만들고 activate 하는 법
python3 -m venv ~/[venv 이름]
source ~/[venv 이름]/bin/activate
```
라이브러리 설치
```
pip3 install adafruit-circuitpython-dht
```
- libgpiod 설치
```
sudo apt-get install -y libgpiod-dev
```
파일 생성
```
sudo nano simpletest.py 
```
파일 생성 후 코드 작성 하기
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
![image](https://github.com/user-attachments/assets/637871a2-a4af-4f10-8ddb-127e53373788)


1-4 하드웨어 연결
![image](https://github.com/user-attachments/assets/be3401f3-cde2-4ed6-b7dc-0022949aaa8a)
온습도 센서 VCC : 1번 핀 (3.3v)
온습도 센서 GND : 6번 핀 (Ground)
온습도 센서 DAT : GPIO 4 (7번핀)

1-5 결과 화면
raise RuntimeError("DHT sensor not found, check wiring") 오류로인해 결과 값을 보지 못했습니다.

추후에 수정하겠습니다.(7주차에 수정하였습니다)


---
2. Node-Red 실습

2-1 패키지 목록 업데이트
```
sudo apt-get update
```

2-2 최신 Node.js와 Node-RED 설치
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)"
```
![image](https://github.com/user-attachments/assets/3ad19523-e9ef-4cf2-94d0-dc7bdce9c9f5)

2-3 Node-Red 실행
```
node-red
```
2-4 node-pi-gpio 설치
```
npm install node-red-node-pi-gpio
```
![image](https://github.com/user-attachments/assets/b82d0979-4f63-433d-9d1d-f0a0dd3b8160)

2-5 pallete에서  iiot2k/node-red-gpiox 설치
![image](https://github.com/user-attachments/assets/b5f83357-891d-4656-9d50-d3041bd5831c)

2-6 전체적인 플로우
![image](https://github.com/user-attachments/assets/3cf2bc2f-f658-4298-9879-2ff9afe84099)

2-7 실습 사진
![image](https://github.com/user-attachments/assets/941cf030-b5d8-4cea-8e2d-38d39ec3b07e)
LED를 제어하는데 실패하여서 추후에 수정하겠습니다. (7주차에서 수정하였습니다)


