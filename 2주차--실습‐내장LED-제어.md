목차
=====
### 1.아두이노 IDE및 CP2102드라이버 설치  
#### 1.아래링크에 접속하여 Arduino IDE설치  
[https://www.arduino.cc/en/software](https://www.arduino.cc/en/software).   
  
![223021248-17441d33-53a8-461a-97a2-d528fc809069](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/05eac640-53dc-4732-b006-953464adff46)  
#### 2.링크에 접속하여 cp2102설치  

[https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  

![230758166-80705eb5-6eaf-486f-b90f-62167e5d8452](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/03df489a-05b6-452a-ae23-1eff7546ad3b)  

### 2.아두이노 IDE에서 ESP32설정    
  #### 1.아두이노 IDE열기  
  #### 2.왼쪽 상단 파일 > 환경설정 > 추가적인 보드 매니저 URLs > 우측 버튼 클릭  
  
![223050088-ce9e3ce4-b1c4-4ae6-967a-f8320445745c](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/3fd8115d-62b4-4d8c-ac11-ac195d57956e)  

 #### 3.아래 URL 붙여넣기 후 확인  
##### https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json  


![223050093-a236922c-8385-4bba-80ec-df46f53ad6a8](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/6424544a-e27f-4222-9428-409b11743843)  
  
#### 4. 툴 > 보드 > 보드매니저 클릭  
![223050098-b0c9a4f6-189d-4c3d-ae66-1dc9ddc318a5](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1baef8ce-a522-4218-9aa5-5fb5854a357a)  

#### 5. esp32 검색 후 install  
  
![223050082-b726529e-364b-4b54-b97f-c740cee37292](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/7fbebbf7-29f8-4261-8137-69aae2cf75a3)  
 
### 3.ESP32  
#### 1. 툴 > 보드 > ESP32 > 해당 esp32 종류 확인 후 설정  
  
![223051835-105d1043-d271-4aa3-89d4-670d91351a2e](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/3c59c66c-e226-4b3f-9fe7-959ca4b0f4cf)  

#### 2. esp32 노트북과 연결  
![223051944-66b8d24c-0246-4728-b688-ca75904658a3](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/ac14b832-21f5-4066-ba16-f3874298b455)  
#### 3. 툴 > Port > Port 연결 확인  

### 4.내부 LED 점멸  
  #### 1. 1. IDE에 코드 입력  
![224239018-c12cffb7-55bb-4cb3-b957-c6ba2c9f042d](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/bead090d-cf6c-47bc-b0a4-688737e64911)  
#### 2. Upload ( 왼쪽 상단에 ‘ -> ‘ 표시 클릭)  

![224239408-14da4d79-f19a-497c-b3f2-5867b645c18f](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/102427cd-519e-4452-82eb-dae8b912736d)  
  
##### Connecting…이 뜰 때 esp32에 BOOT 버튼 2초 이상 Press  


![224239868-d5cbe1d4-ec2a-4e2c-b2af-0c961f2a4139](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f9c3bdc2-c5e5-46f7-a7c8-dd8e084c8684)  

#### 3. 점멸확인  
![224239162-e68f6337-40ad-4bcd-9ebc-0185696d4b66](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/d6ac9b03-3e25-4eca-a7fe-afb61d18fe7b)  

### 4.LED점멸 영상  

https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/9651e56b-ca78-4d48-87db-bbfb51bb6ce4



### 후기  
 아두이노를 접해본적은 있었으나 아두이노 전용보드를 사용했었던것과 달리 
esp32라는 다양한기능을 가진 보드로는 처음 해봤기때문에 새로운 경험이었고 
무엇보다 깃허브를 조금이나마 더 이해할수있는 좋은 경험이었습니다.
  