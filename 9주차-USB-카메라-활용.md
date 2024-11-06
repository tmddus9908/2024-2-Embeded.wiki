# 목차
1. USB 카메라 Node-red 활용

---

1-1 라즈베리파이에 USB 카메라 연결
<br/>
![image](https://github.com/user-attachments/assets/041a0f12-c48e-4b92-a6b3-ab3efb57a9db)
<br/>

1-2 카메라 연결 확인
```
lsusb
```

![image](https://github.com/user-attachments/assets/3af66088-3442-4aa3-8510-857f3b5d1063)
<br/>
1-3 팔레트 매니저에서 node-red-contrib-usbcamera 설치

![image](https://github.com/user-attachments/assets/b4bad9d5-0717-4350-9041-31cd44693bdd)
<br/>

1-4 팔레트 매니저에서 node-red-contrib-image-output 설치
<br/>
![image](https://github.com/user-attachments/assets/e62863ac-0a74-402f-bf7c-6283c6594b71)
<br/>

1-5 카메라 노드 File Mode buffer로 변경
<br/>
![image](https://github.com/user-attachments/assets/9e020091-5cf3-4725-bd3b-1be1b01b8721)
<br/>

1-6 이미지 노드 설정
<br/>
![image](https://github.com/user-attachments/assets/852bd5a0-c396-49d0-8aba-0e5158f1d1af)
<br/>

1-7 base64 노드는 convert buffer <-> base64로 유지
<br/>
1-8 첫번째 템플릿 노드
```
syntax highlight HTML로 변경 및 스크립트 정의
<img src="data:image/jpeg;base64,{{payload}}" alt="Image" style="max-width: 100%;">
```
![image](https://github.com/user-attachments/assets/f1a34a4a-2894-4702-9cac-309fc6ad2302)
<br/>

1-9 두번째 템플릿 노드 그룹을 기존에 설정 해놓은 그룹으로 변경
<br/>
![image](https://github.com/user-attachments/assets/da6badb7-fe43-4854-890e-19428200e6c2)
<br/>

1-10 전체적인 플로우 및 성공 사진
<br/>
![image](https://github.com/user-attachments/assets/a040b7e1-9f49-497f-92dd-b9d3549ccb32)
![image](https://github.com/user-attachments/assets/da5ca155-75a9-40ed-9d7d-43d0d4100a3a)
<br/>