# 목차
    - 모바일 핫스팟 설정
    - Putty 설정
    - VNC 설정
---
## 모바일 핫스팟 설정
![image](https://github.com/user-attachments/assets/6ff05798-ce0d-4a49-a9bd-23af8027c1a3)
1. 모바일 핫스팟을 킨다.
2. 하단에 편집 버튼을 누른다.
3. 네트워크 이름을 키트 이름과 같게 바꾼다.
4. 네트워크 암호를 123456789로 설정한다.
5. 네트워크 대역을 2.4로 맞춘다.

![image](https://github.com/user-attachments/assets/566ec6ee-47f1-44c4-90ae-c3d590864c0a)

연결이 된 모습

---
## Putty 설정
1. Putty를 다운로드 받는다.

![image](https://github.com/user-attachments/assets/ec812de3-8a4f-4856-bbbf-c23f5843e776)


Putty를 실행한 모습
2. HostName에 모바일 핫스팟에 연결된 라즈베리파이의 IP 주소를 입력한다.

![image](https://github.com/user-attachments/assets/d519dba0-cde5-4f9f-9cda-95333e90dcc3)

입력 후 모습

3. ID에 pi, PW에 raspberry를 입력한다.

![image](https://github.com/user-attachments/assets/595286dc-1098-4131-8ab9-78bf446f7ab3)

입력 후 모습

4. sudo raspi-config를 입력한다.

![image](https://github.com/user-attachments/assets/9fcc8b52-b113-4ebd-819e-de566d55f3c8)

입력 후 모습

5. 6번의 Advanced Option을 선택한다.
6. A6의 Wayland를 선택한 후 X11을 선택해서 X11 설정을 한다. (원격 화면 전송하는 방식을 기존 방식을 사용하기 위해)

---
## VNC 설정
![image](https://github.com/user-attachments/assets/9fcc8b52-b113-4ebd-819e-de566d55f3c8)

1. 3번의 Interface Options를 선택한다.
2. VNC를 선택하고 Yes 버튼을 누른다. (VNC 기능을 킨 것)
3. 돌아와서 2번 Display Options를 선택한다.
4. VNC Resolution을 선택하여 원하는 화면비를 설정한다.
5. Finish 버튼을 눌러서 설정을 완료하고 리부팅 후 Putty를 끈다.
6. RealVNC Viewer를 다운로드 후 킨다.

![image](https://github.com/user-attachments/assets/4673f67d-7893-4b8c-8bc8-a6df0e528ef6)

RealVNC Viewer를 킨 모습

7. File의 New Connection을 누른다.

![image](https://github.com/user-attachments/assets/abb311a1-d1c4-4d6e-816c-c3960d6b9785)

누른 후 모습

8. VNC Server에 모바일 핫스팟에 연결된 라즈베리파이의 IP 주소를 입력한다.
9. Name에 원하는 이름을 입력하고, OK 버튼을 누른다.

![image](https://github.com/user-attachments/assets/97e03d25-ebd0-4907-843a-287caa25a5ea)

설정이 완료된 모습

10. 라즈베리파이5라는 이름을 갖고 있는 아이콘을 클릭한다.

![image](https://github.com/user-attachments/assets/8fffb826-75f7-4532-9591-5405c9e26112)

11. ID와 PW를 입력한다.

![image](https://github.com/user-attachments/assets/f7d74bce-9772-4118-9ab6-dece520b6ae3)

접속이 된 모습

다음에 접속할 때는 RealVNC Viewer앱을 실행시켜 라즈베리파이에 접속이 가능하다.






