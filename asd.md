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
sudo python setup.py install 
```
- libgpiod 설치
```
sudo apt-get install -y libgpiod-dev
```
![image](https://github.com/user-attachments/assets/302a3145-cfe0-4198-9666-c72d5b5f1630)

1-4 하드웨어 연결
![image](https://github.com/user-attachments/assets/637871a2-a4af-4f10-8ddb-127e53373788)
