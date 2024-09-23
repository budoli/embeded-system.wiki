# 핫스팟, PuTTY 설정

![image](https://github.com/user-attachments/assets/d51fc2b2-e4d9-4dab-9c3a-6a9051a5f579)
1. 핫스팟 설정에 들어가 핫스팟을 켠다.
2. 네트워크 속성에 이름, 암호, 밴드를 설정에 맞게 작성한다.
3. raspberrypi의 전원을 연결하고 핫스팟에 연결 되는 것을 확인한다.
4. PuTTY를 실행한다.
5. HOST NAME에 raspberrypi의 IP주소를 입력한다.
6. OPEN을 클릭한다.

![image](https://github.com/user-attachments/assets/5d766d94-57ad-4fb5-9127-9d98e9a37227)
1. login as 에 설정된 id를 입력한다.
2. password에 설정된 password를 입력한다.
3. 터미널에 sudo raspi-config를 입력한다.

![image](https://github.com/user-attachments/assets/414fedc8-593e-4e24-b8ae-3c5382832f92)

![image](https://github.com/user-attachments/assets/a8b3a51b-740c-4f0c-aa20-ad42f450e5a9)

![image](https://github.com/user-attachments/assets/d19959ef-9aec-4373-98ea-6febf24e7cc9)

1. Advanced Options를 선택한다.
2. Wayland를 선택한다.
3. X11을 선택한다.
4. 재부팅 한다.

# vnc 설정

![image](https://github.com/user-attachments/assets/d1964b4f-2b83-4730-92b0-0a2764bf042e)

![image](https://github.com/user-attachments/assets/75793f6d-a20c-4a4a-953d-dfc85a7d4b5f)

![image](https://github.com/user-attachments/assets/1ece9425-ad12-4bf8-8884-1552111ba74e)

![image](https://github.com/user-attachments/assets/b035abfc-d3fc-4898-82ff-9a7bf4f43ea0)

![image](https://github.com/user-attachments/assets/d6e9701a-114d-4574-9663-aee11c53f249)

![image](https://github.com/user-attachments/assets/c9600c8f-2dcf-4700-a602-8b9be36264cf)
1. Interface Options를 선택한다.
2. VNC를 선택한다.
3. YES를 선택한다.
4. 재부팅을한다.
5. VNC Viewer를 실행한다.
6. FILE에서 New connection을 선택한다.
7. VNC sever에 raspberrypi IP를 입력하고 name을 설정한다.
8. 생성된 화면을 실행후 ID 와 Password를 입력하고 실행한다.


# python 환경

![image](https://github.com/user-attachments/assets/dc1f6ee9-17a2-4987-aa74-f70737a7d746)

![image](https://github.com/user-attachments/assets/3c338926-2425-4670-8692-d76cdc853d94)

![image](https://github.com/user-attachments/assets/5a7aa8a8-7c8f-45bd-99c6-67d5f9f63e97)

![image](https://github.com/user-attachments/assets/86acd87d-f1e2-4113-b306-f15a80ef4f9d)

![image](https://github.com/user-attachments/assets/84376365-e34f-41e0-b7de-f14a98f0ba25)

![image](https://github.com/user-attachments/assets/966bf259-e9c7-4822-a7e8-357c5b0c5754)

![image](https://github.com/user-attachments/assets/3feb96dd-83b4-4d87-9ae3-d95fd01306b8)

![image](https://github.com/user-attachments/assets/ace8a66e-544b-401b-92e8-7f85f8e25c15)

![image](https://github.com/user-attachments/assets/dfbeb450-be0c-4548-b9d6-3bdb9441bbf1)

1. 파일탐색기를 실행한다.
2. 프로젝트 폴더를 생성한다.
3. 프로젝트 폴더에 env 폴더를 생성한다.
4. 프로젝트 폴더를 우클릭을 하여 터미널을 실행한다.
5. 터미널에 python -m venv --system-site-packages env 를 입력한다.
6. Programming 에 Thonny를 실행한다.
7. 우측 하단에  local python 3를 선택해 Configure Interpreter를 선택한다.
8. ...을 선택하여 env 폴더안 bin 폴더에 있는 python3를 선택한다.