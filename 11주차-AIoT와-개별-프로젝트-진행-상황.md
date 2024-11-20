# 목차
1. AIoT 영상 시청 후 정리
2. 개별 프로젝트 진행 상황

---
## AIoT 영상 시청 후 정리
### AIoT: Artificial Intelligence of Things -> AI + IoT
* 2015년, 일본의 가전기업인 샤프가 처음 만든 용어
* 차별화된 고객 가치를 제공함으로써 침체하는 가전 시장에서의 경쟁력을 확보
* 단순히 물건이 인터넷에 연결되어 데이터를 주고받는 것이 아니라 인공지능에 의해 학습하고 성장하는 시스템을 목표로 함
* 원래 가전제품이나 모바일 기기를 위해 탄생 -> 다양한 비즈니스에 확대 적용하고 있는 중 

### 주요 적용 분야 4가지
* Wearables
* Smart Home
* Smart City
* Smart Industry

### AIoT는 집, 사무실, 도시와 인터페이스 하는 방식을 완전히 바꿀 것
* Edge Computing, Voice AI, Vision AI를 AIoT를 위한 핵심 기술로 언급
* Voice AI -> 음성인식
* Vision AI -> 상황인식, 사람인식

### 스마트 라이프를 달성하기 위한 3가지 방법
* 장비의 AIoT화 (Make Devices AIoT Ready)
* AIoT 서비스의 확장 (Expand AIoT Services)
* AIoT 플랫폼의 제공 (Provide AIoT Platforms)

### 센서 및 디바이스, 사용자 인터페이스, 서비스 플랫폼의 지능화
* 디바이스 자체에 AI가 탑재 -> Connected Device가 진정한 Smart Connected Device가 됨
* 사용자가 디바이스를 이용하는 방법(Interface)을 사용자 친화적으로 변경 -> 손쉬운 사용
* 사용자 맞춤형 및 예지 기반의 지능화된 고부가 서비스 제공




## 개별 프로젝트 진행 상황
* 현재 토양 수분센서와 ADC가 도착하지 않아 이번주 진행 상황은 개별 프로젝트를 진행하는 방법에 대해서 쓰려고 합니다.

### 준비물
* 라즈베리파이
* MCP3008(ADC) - 아날로그-디지털 변환기
* YL69 + YL38 - 토양 수분 센서 세트
* 미니 브레드보드
* 점퍼 케이블
* 토양

### MCP3008을 사용하는 이유
* 라즈베리파이는 아두이노와 다르게 자체적으로 아날로그 센서값을 읽어오지 못한다. ADC(Analog-Digital COnverter)를 가지지 않기 때문이다.
* MCP3008은 아날로그 값을 디지털 값으로 변환하여 라즈베리파이에 넣어주는 역할을 도와준다.

### 회로도
![image](https://github.com/user-attachments/assets/33865bbd-df74-4f03-a549-57b513cb89e7)
<br/>

### 소프트웨어 설정
* 라즈베리파이에서 SPI 인터페이스를 활성화해야 한다.
* Python 라이브러리 설치
```
pip install spidev
```
---
* 코드 부분과 실행 부분은 센서를 수령한 후 다음주 보고서에 쓰겠습니다.
