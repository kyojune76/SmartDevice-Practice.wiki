목차
=========
1. ipv4&ipv6
2. 유동ip
3. DDNS
4. 웹서버 운영방법 
5. 포트포워딩 설정하는법  
6. 웹서버 활용한 DH11온습도 제어
7. 외부에서 웹서버 접속

 
* # ipv4&ipv6


 > ## IPV4  
 IPV4는 32비트 길이의 식별자로 0.0.0.0~255.255.255.255까지의 숫자의 조합으로 이루어지며 총 네구간으로 나눠져있으며 최대 12자리의 번호로 이루어져 있습니다. IPv4를 통해 최대 약 43억개의 서로 다른 주소를 부여할 수 있습니다.  
> ## IPv6  
 IPv6주소는 기존 32비트의 IPv4 주소가 고갈되는 문제를 해결하기 위하여 개발된 새로운 128비트 체계의 무제한 인터넷 프로토콜 주소를 말한다.
IPv6 주소는 다음 그림과 같이 16비트 단위로 구분하며, 각 단위는 16진수로 변환되어 콜론(:)으로 구분하여 표기한다. 128비트의 IPv6 주소에서 앞의 64비트는 네트워크 주소를 의미하며, 뒤의 64비트는 네트워크에 연결된 통신장비 등에 할당되는 인터페이스 주소를 의미한다.
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/571fad25-5b6e-4d80-b0c3-f33271369f2d)

# 2.유동ip
-------------------
> ## 유동아이피란
>  유동아이피는 말 그대로 유동적으로 변하는 ip로 사용하지 않으면 다른 컴퓨터에서 사용할수 있게 하는  ip입니다. 
공유하는 ip 예를들어 가정용 인터넷등은 유동ip를 사용합니다. 

# 3.DDNS
-------------------
> ## DDNS란
> 동적 DNS(DDNS)는 IP 주소가 변경될 때 DNS 레코드를 자동으로 업데이트할 수 있는 서비스입니다. 도메인 이름은 사용 편의성과 더불어 인식이 용이하도록 네트워크 IP 주소를 사람이 판독 가능한 이름으로 변환합니다. 이름을 IP 주소에 매핑하는 정보는 DNS 서버에 표 형식으로 기록됩니다. 하지만 네트워크 관리자는 IP 주소를 동적으로 할당하고 자주 변경합니다. DDNS 서비스는 IP 주소가 변경될 때마다 DNS 서버 레코드를 업데이트합니다. DDNS를 사용하면 도메인 이름 관리가 더 쉽고 효율적입니다.  
# 4.웹서버 운영방법
-------------------
1.서버 소프트웨어 설치: Apache, Nginx, 또는 다른 웹 서버 소프트웨어를 설치합니다.
2.웹 서버 구성: 웹 서버를 구성하여 웹 페이지를 호스팅할 디렉토리를 설정하고, 필요한 모듈을 활성화합니다.
3.도메인 구매 및 설정: 도메인을 구매하고 DNS 설정을 통해 도메인을 서버 IP 주소에 연결합니다.
4.보안 구성: 방화벽 및 보안 설정을 구성하여 서버를 안전하게 유지합니다.
5.웹 페이지 작성: HTML, CSS, JavaScript 등을 사용하여 웹 페이지를 작성합니다.


# 5.포트포워드 설정방법
----------------------
 > 1.라우터 관리자 페이지에 로그인: 웹 브라우저를 열고 라우터의 관리자 페이지로 이동합니다. 일반적으로 브라우저 주소 표시줄에 192.168.0.1 또는 192.168.1.1을 입력하여 접속합니다. 라우터 제조사에 따라 주소가 다를 수 있습니다.   
lg유플러스사의 공유기를 사용하기 때문에 192.168.219.1 사용하였음.   
> >2.로그인: 관리자 페이지에 로그인합니다. 보통 기본적으로 아이디는 admin이고, 비밀번호는 라우터에 인쇄되어 있는 경우가 많습니다. 만약 변경했다면 해당 비밀번호를 입력합니다.  
> > >3.포트 포워딩 탭 찾기: 대개 "포트 포워딩", "가상 서버", "NAT 설정" 등의 이름으로 불립니다. 라우터의 모델과 인터페이스에 따라 다를 수 있습니다.  
 > > > >4.포트 포워딩 추가: 포트 포워딩을 추가하기 위해 다음과 같은 정보를 입력해야 합니다:  
 * 외부 포트: 외부에서 접속할 포트 번호입니다. 일반적으로 80(HTTP), 443(HTTPS) 등을 사용합니다.
* 내부 IP 주소: 포트를 포워딩할 컴퓨터의 로컬 IP 주소입니다.
* 내부 포트: 포트를 포워딩할 컴퓨터의 포트 번호입니다. 보통 웹 서버의 기본 포트는 80입니다.
* 프로토콜: 포트 포워딩할 프로토콜입니다. TCP 또는 UDP 중 하나를 선택할 수 있습니다.
* 저장: 포트 포워딩 설정을 완료하고 저장합니다.
* 완료: 설정을 저장한 후 라우터를 다시 시작하거나 적용을 클릭하여 변경 사항을 적용합니다.

# 6.웹서버를 사용한 DH11제어
--------------------------------
> 1. 라이브러리 설치
> * 라이브러리 매니저에서 DHT검색  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/de39a722-cf55-4cac-86f8-0c58c5911a87)

> 2.코드 입력
> 
```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "Kyojune";
const char* password = "123456a7";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```
> 3.실행결과 
>  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/7aaa88cc-eef8-4cda-ab73-1d52ce807575)  <br/>
이 ip주소를 브라우저에 치게되면 <br/>
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/8ca10c1a-7cea-451f-9458-6756b224ff1c)  <br/>
웹서버를 통해 온습도를 실시간으로 측정할 수 있게 된다.
<br/>
# 7. 외부에서 웹서버 접속
------------------------
1. ngrok 가입 및 다운로드  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f7a2fc6a-cd51-4b2c-add1-12f683da7294)  
2. your autotoken 복사  
 
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1d3370dd-eda9-4d0f-b8f9-c772ceb8f436)  
3. ngrock파일 열고 ngrock config add-autotoken 입력후 토큰 붙여넣기하여 인증키를 저장함  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/dcb3af77-0faf-4a44-a2f8-1aab11a3fd29)  
4. ngrok tcp 80을 명령프롬프트 창에 입력하면 이런 화면이 뜬다. <br/>
화면 의 forwarding 안의 주소를 입력하게 되면 언제 어디서나 웹서버의 정보를 확인가능하다.
![tcp](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/4aa6dd3d-0e88-4b45-b2eb-155d07022f3b)

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f4bc9b45-8e24-4c0b-a830-ef13c8ed0826)


