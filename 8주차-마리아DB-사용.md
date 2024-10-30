#목차
1. 마리아DB 사용

---
1-1 마리아 DB 설치하기
```
sudo apt-get install mariadb-server
```

1-2 마리아DB 접속하기
```
sudo service mysql start
sudo service mysql status
```

1-3 로그인
```
sudo mysql -u root -p
pw 입력하라고 할 때 엔터를 누르면 root로 로그인 
```

1-4 유저 생성
```
create user '이름'@'%' identified by '비밀번호';
```
![image](https://github.com/user-attachments/assets/d8b1f093-ee22-40c4-8e06-a424cc9d8412)
<br/>

1-5 DB생성
```
create database raspi_dht11
character set utf8 collate utf8_general_ci;
```

1-6 DB확인
```
show databases;
```
![image](https://github.com/user-attachments/assets/909e762b-27d3-4ed5-be55-bc99fac515f6)
<br/>
확인된 모습
<br/>

1-7 DB사용
```
use raspi_dht11
create table collect_data(  테이블 생성
    -> sensor varchar(30) not null,
    -> collect_time datetime not null,
    -> temp_c float,
    -> temp_f float,
    -> humidity float);

```
![image](https://github.com/user-attachments/assets/a9cc3f32-c15f-419e-91ea-63febff3fc7e)
<br/>

1-8 테이블 생성 확인
```
show tables;
```
![image](https://github.com/user-attachments/assets/de168e38-e54a-41db-8aa4-2fbcf58989bb)
<br/>

1-9 유저에게 DB의 모든 권한 부여
```
grant all privileges on DB이름. * to '유저이름'@'%'; 
```
![image](https://github.com/user-attachments/assets/4511c983-ff26-44ca-b694-5a4acedcd540)
<br/>

1-10 생성한 유저로 로그인
```
sudo mysql -u 유저이름 -p
```
![image](https://github.com/user-attachments/assets/613732e1-68b8-4f09-b284-872f8ce9fec0)
<br/>

1-11 생성한 DB로 변경 후 데이터 읽어오기
```
use raspi_dht11
show tables;
select * from collect_data;
```

1-12 dht11_readings 테이블을 생성하고 만든 전체적인 플로우
![image](https://github.com/user-attachments/assets/2b0372a8-3e6f-4037-8650-e37a47d9af00)
<br/>
![image](https://github.com/user-attachments/assets/9dae1c71-fbc6-42dd-90c8-10d0a52392e2)
<br/> Node-Red에서는 Debug가 잘찍히지만 커맨드에서는 값이 NULL로 나왔습니다. 추후에 수정하겠습니다.
