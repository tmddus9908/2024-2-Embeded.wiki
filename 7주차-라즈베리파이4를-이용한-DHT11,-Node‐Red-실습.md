#목차
1. DHT11실습
2. Node-Red 실습

---

1-1 라즈베리파이 운영체제 업데이트 및 업그레이드

```
sudo apt-get update
sudo apt-get upgrade
```

1-2 설치 후 파이썬 버전을 확인해야합니다.

```
라즈베리파이4에서 파이썬 버전 확인하는법
python3 --version
```

1-3 DHT11 실습 파이썬 코드 라이브러리 설치

```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
cd Adafruit_Python_DHT
sudo python setup.py install --force-pi
```

1-4 adafruit-circuitpython-dht 패키지 설치

```
sudo pip3 install adafruit-circuitpython-dht 
```

![image](https://github.com/user-attachments/assets/8af5fea5-cefc-4aa3-93b3-73e8f5dff610)
<br/>
오류로 인해 가상환경에서 작업

1-5 가상환경 만드는법 

```
python3 -m venv ~/myenv
source ~/myenv/bin/activate
```

1-6 파이썬 파일 만들기

```
sudo nano simpletest.py
```
![image](https://github.com/user-attachments/assets/183482b0-809c-4cce-bb42-1ac0d0e1df78)
<br/>
simpletest.py 파일을 만들고 소스코드를 넣는다. 저장 후 컨트롤 X를 눌러서 빠져나온다.

1-7 하드웨어 연결
![image](https://github.com/user-attachments/assets/93f50087-dfe2-4766-a1c8-8b8d13c4b1df)
<br/>
온습도 센서 VCC : 2번 핀 (5v)
<br/>
온습도 센서 GND : 7번 핀 (GPIO 4)
<br/>
온습도 센서 DAT : GPIO 4 (GND)
<br/>

1-8 파이썬 파일 실행하기
```
sudo python3 simpletest.py
```
![image](https://github.com/user-attachments/assets/14711e9b-86fb-4aa2-af34-2d758c0fe830)
<br/>
오류가 나서 검색을 해보니 board 모듈이 설치되지 않았을 때 발생한다고 한다.
<br/>
board 모듈은 adafruit-circuitpython-dht 라이브러리에서 사용하는 필수 모듈로, adafruit-blinka 패키지에 포함되어 있다.

1-9 adafruit-blinka 설치
```
sudo pip3 install adafruit-blinka --break-system-packages
```

1-10 설치 후 재실행
<br/>
![image](https://github.com/user-attachments/assets/a3d8cbfd-c069-4ec6-8b59-dac283cb3647)
<br/>
ModuleNotFoundError: No module named 'adafruit_dht' 오류는 adafruit_dht 모듈이 설치되지 않았을 때 발생한다고한다. 
<br/>
이를 해결하기 위해서는 adafruit-circuitpython-dht 패키지를 설치해야 한다.

1-11 adafruit-circuitpython-dht 설치
```
sudo pip3 install adafruit-circuitpython-dht --break-system-packages
adafruit-circuitpython-dht 설치 후  libgpiod도 설치하였다.
sudo apt install libgpiod-dev
```

1-12 재실행
<br/>
![image](https://github.com/user-attachments/assets/588b5a51-6a04-4c9c-813d-ca093ca1aa1d)
<br/>
실행이 되는 모습

2-1 Node-Red 실행(지난주차에 설치를 다 하였음)
```
node-red
```
2-2 inject, out-GPIO, rpi-gpio out을 사용<br/>
![image](https://github.com/user-attachments/assets/b36dce50-3bef-43fb-ae67-c398d11d9ff5)
<br/>

2-3 LED 점등 사진<br/>
![image](https://github.com/user-attachments/assets/85563db9-949e-4953-be91-73e8f1a2e9ea)
<br/>

2-4 out-GPIO의 chip error로 인해 LED 점등 제어 불가
- 관리자 권한 실행
- GPIO 모듈 재설치
- Node.js 재설치
- Node-Red 재설치<br/>
4가지 방법을 시도해봤지만 제어하는데 실패하였음

2-5 DHT11과 Node-Red 연결
<br/> 전체적인 플로우<br/>
![image](https://github.com/user-attachments/assets/36230770-5c36-40d9-a649-891e413a2eed)
<br/>
결과<br/>
![image](https://github.com/user-attachments/assets/2cba7c85-300c-4da1-9e44-ca2dbd226698)

