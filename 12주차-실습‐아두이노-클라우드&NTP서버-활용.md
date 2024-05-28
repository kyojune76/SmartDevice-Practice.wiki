목차
===============
1.아두이노 클라우드로 온습도 데이터 모니터링  
2. NTP서버를 활용한 디지털시계 
 





1.아두이노 클라우드로 온습도 데이터 모니터링
=======================================
> 준비물
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1f603424-fd8a-478e-ace4-2cf0e407ffb7)  

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/73d24608-65ed-41d5-84f7-37b86d0b03d3)  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/b52b9fd9-af6e-4aea-8fcf-f58e133c5be0)  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/e739da04-3682-4e7a-a4d4-403c8e8c7ea0)    
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/56f51fe5-257a-41b9-9367-732504cab661)
ADD 에서 led_state와 TEMPERATURE를 아래 사진과 같이 만들어준다.

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/e0147e12-8867-4f0e-b8ac-5e7c0fafaf3f)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/5986a54e-1c45-4a86-bdcd-bfa855fb9170)

그후 DEVICE를 설정해준다.
+ 'Associated Device'에서 Select Device 클릭  
+ Third party device 클릭  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/97c9e2e1-135f-48af-8849-a6bb0f141962)


* ESP32, DOIT ESP32 DEVKIT V1 선택    
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/7826a904-1c41-491b-ad4d-9e08dc8d1b5a)  

* 디바이스 이름 설정  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/d44efb94-8b7e-40bc-bc82-f1fbb1499a81)

* Security Key 복사해두기    
* 'Network'에서 Configure 클릭  
*  Wi-Fi 이름, 비밀번호, Secret Key 입력  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/65d6bbda-2776-4226-b7d1-fb1032c8a07a)

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/cc58e99f-b9bf-44d1-a704-7ad983959aa1)
* 코드
```
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23; // led 핀 번호
int dh11_pin = 13; // DHT11 센서 핀 번호

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT); // led 핀 출력 모드로 설정
  dht.begin(); // DHT 센서 초기화
  Serial.begin(9600);
  delay(1500);

  initProperties();

  // Arduino Cloud와 연결
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();

  temperature = dht.readTemperature(); // temperature 값을 클라우드에 업데이트

  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }

  Serial.print(F("Temperature: "));
  Serial.println(temperature);

  delay(1000);
}

void onLedStateChange()  { // 아두이노 클라우드의 대시보드에서 led_state 값을 변경하면 'onLedStateChange()' 호출

  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH); // led 켜기
  }
  else {
    digitalWrite(led_pin, LOW); // led 끄기
  }
}
```
* 코드를 입력하려고하나 업로드가 되지않는데 이때 밑에 Learn More라고 뜨는데 이를 눌러 Client Agent를 설치해야한다.
* Start를 누른다->윈도우 64용으로 다운 
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f2f65624-3b9f-4703-bf82-93c953b2e3bf)
* DASHBOARD설정(위젯 만들기위함)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/e13db351-1125-4a0e-8330-a71d8bd68b52)
* 스위치 위젯클릭 led_state 변수를 제어할 switch 위젯을 선택. 위젯의 이름을 정해 준 뒤 “Link Variable” 버튼을 클
릭 해준다. 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결해 준다.
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/02dc7195-22c6-4314-b866-7b4500343ab0)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/0df88a69-0d89-40c1-88d7-15b9327efc5b)

*차트도 TEMPERATURE과 연결해준다.
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/654084b5-a0d0-41af-9e03-de1b45f1e72a)
*실행결과   


https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/fac94449-e0e9-4dd8-9267-fc06dcd472ee

2. NTP서버를 활용한 디지털시계만들기
===============================

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/0d0a6bcb-6f33-463e-b480-d4c7ca3cbd4d)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/c2d2b6e1-59fd-482d-bf61-800d3d9c8491)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/d02c6a45-7c9f-4e6d-8e02-ecaa44067a86)


