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

```
sudo nano simpletest.py 
```

1-4 하드웨어 연결
![image](https://github.com/user-attachments/assets/637871a2-a4af-4f10-8ddb-127e53373788)
