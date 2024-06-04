목차
===========
1. api
* 정의
2. 실습
* 미세먼지 공공데이터를 활용한 oled디스플레이에 아이콘 표시





# api
* 정의:  API는 Application Programming Interface(애플리케이션 프로그램 인터페이스)의 줄임말입니다. API의 맥락에서 애플리케이션이라는 단어는 고유한 기능을 가진 모든 소프트웨어를 나타냅니다. 인터페이스는 두 애플리케이션 간의 서비스 계약이라고 할 수 있습니다. 이 계약은 요청과 응답을 사용하여 두 애플리케이션이 서로 통신하는 방법을 정의합니다. API 문서에는 개발자가 이러한 요청과 응답을 구성하는 방법에 대한 정보가 들어 있습니다.

# 실습
* 미세먼지 공공데이터를 활용한 oled 디스플레이에 아이콘 표시
* 먼저 공공데이터포털 데이터를 사용하려면 로그인을해준다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/0c035320-6fef-40e9-b012-17b5d4bf434b)  
<br/>  
* 로그인후 미세먼지를 검색하고 알맞는 오픈api정보를 다운로드해준다.  

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/0d234c98-9e42-4848-a7d7-be92f4a3944a)
<br/>
<br/>
<br/>
* 활용신청을 누르면 어떤 목적으로 쓸것인지 체크박스가 나오는데 연구를 체크해준다.  

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/d489bfc1-63a9-49a6-84cd-6ec877e80dca)  
<br/>
<br/>
* 신청이 완료되면 활용신청 현황에서 다음과 같은 페이지를 볼수 있는데 거기서 인증키를 복사한다.   

![스크린샷 스마디](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/fb570dbb-5f83-4974-9b05-b5fce7b6a857)  
<br/>
<br/>

 
* 데이터미리보기  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/ad4dd780-23a0-4f75-b337-3e9566912c9d)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/4e14ab8b-758a-4c1a-b8f0-a2b11d99efe4)

* 아이콘 저장하기(좋음,보통,나쁨,매우나쁨)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/3f9c9ef3-5adf-40b1-8e87-d24e7710133a)

* images.h파일 만들기

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/807d0d23-9eed-49fb-8822-165805dc02f4)
* 10-1과 images.h파일을 한데 저장한다.
<br/> 
* 코드
```
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#include "images.h"  // 이미지 파일을 포함하는 헤더 파일

#define SCREEN_WIDTH 128  // OLED 디스플레이의 너비 (픽셀 단위)
#define SCREEN_HEIGHT 32  // OLED 디스플레이의 높이 (픽셀 단위)

#define OLED_RESET -1        // 리셋 핀 번호 # (아두이노 리셋 핀을 공유하는 경우 -1)
#define SCREEN_ADDRESS 0x3C  //128x64의 경우 0x3D, 128x32의 경우 0x3C
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(115200);

  // SSD1306_SWITCHCAPVCC = 내부적으로 3.3V에서 디스플레이 전압 생성
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;)
      ;  // OLED초기화 실패시, 더 이상 진행하지 않음
  }

  // 초기 디스플레이 버퍼 내용을 화면에 표시합니다.
  // 라이브러리는 이를 Adafruit 스플래시 화면으로 초기화합니다.
  display.display();
  delay(2000);  // 2초간 대기

  display.clearDisplay();       // 디스플레이 지우기

  display.drawBitmap(
    0,
    0,
    VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

  display.drawBitmap(
    32,
    0,
    Good, 32, 32, 1);  // Good 이미지를 디스플레이에 그리기

  display.drawBitmap(
    64,
    0,
    Bad, 32, 32, 1);  // Bad 이미지를 디스플레이에 그리기

  display.drawBitmap(
    96,
    0,
    VeryBad, 32, 32, 1);  // VeryBad 이미지를 디스플레이에 그리기

  display.display();
}

void loop() {
}
```


* 실행결과
![0604수ㅡ마디실행결과](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/3ff9fd7e-a3b2-4790-8759-01e303d07fea)
