목차
================
1.FIREBASE  
2.FIREBASE를 사용하여 LED제어실습  
3.조도센서 데이터 로깅  
4.FIREBASE 활용  
5. 후기  

1. FIREBASE
----------------------------
* firebase란? 
```
firebase는 Google의 모바일 앱 개발 플랫폼입니다. 여기에는 엔드투엔드 개발 환경, 앱 개발 시간 단축, 확장 가능한 인프라가 포함됩니다.  
 Firebase는 웹 및 모바일 애플리케이션 구축을 위한 백엔드 플랫폼입니다.  
 Google이 2014년에 인수하기 전에 인증 및 호스팅을 통해 실시간 데이터베이스가 되었습니다.   
하기 전에 클라우드 메시징, 서버리스 컴퓨팅, 광고 및 분석으로 확장되어 Cloud Firestore를 출시하여 이러한 기술을 "서비스형 백엔드"(BaaS) 오퍼링에 통합했습니다.  
 Firebase는 Apple, Android, JavaScript, C++ 등을 위한 SDK를 제공하여 프론트엔드 개발에 집중하면서 백엔드에서 인프라를 쉽게 확장할 수 있는 플랫폼입니다.
```
> 프로젝트 이름 입력  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f3f18d97-8ebf-4f4e-a630-8867cb132606)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/e75dd84e-98ff-4481-b1f6-8931752d6ce4)  
> > 프로젝트 생성을 눌러주고 REALTIME DATABASE에 들어간다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/921baaff-5ec4-407b-9a1f-235a84a4b478)    
 그리고 데이터베이스 만든다.    
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f22b98a0-462c-4f4d-a937-2380ad323ee3)
> > >실시간 데이터베이스의 위치는 미국으로 설정한 후 테스트모드로 사용 설정한다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/ccafc836-09dd-4dae-bc3c-caf3af2cceee)
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/c1a32b92-d42d-4ac6-81c3-b6ff4cface35)
> > > >그러면 데이터베이스의 URL이 나오는데 복사해준다.
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/f5772da5-d7ff-4dbd-9cfb-daa59b6c4fcb)  
다음에는 규칙에 들어가 화면과같이 바꾸어 준다.
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/6f58e3f4-ca9b-4423-b7a9-be70ba6ed66e)
> > > > >다음은 빌드에 들어가 AUTHENTICATION을 눌러준다. 누르고 시작하기를 눌러준다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1e570bed-fb69-416c-b32e-bb64671bf6b1)  
그리고 익명을 눌러준후 사용설정 ON  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/c6addfa1-1fbb-4959-922c-ec37e5939f41)
> > > > > 웹API키를 받기위해 프로젝트 설정에 들어가서 확인한다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1784fc22-63ad-4603-be1d-68cfb5e1d631)
 
2.FIREBASE를 사용하여 LED제어실습
-----------------------------------------------
* 아두이노를 켠후 FIREBASE ESP32 CLINET BY MOBIZT를 검색하고 설치한다.(4.3.10.VERSION)  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/df96799f-f5e3-4925-b075-26e8babe0ae0)

* 코드 입력
```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-e0c3e-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH ""
#define WIFI_SSID ""
#define WIFI_PASSWORD ""

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

* 실행결과 


https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/596a4197-5439-4d41-82fb-72359e91e929



3.조도센서 값 데이터 로깅
-----------------------------
* 코드  
```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-e0c3e-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH ""
#define WIFI_SSID ""
#define WIFI_PASSWORD ""


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org"; // 시간 정보 얻어옴 

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 60초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
delay(10);
// Wi-Fi 네트워크에 연결 시작
Serial.println();
Serial.print("연결 중인 Wi-Fi: ");
Serial.println(WIFI_SSID);

WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

while (WiFi.status() != WL_CONNECTED) {
delay(500);
Serial.print(".");
}

Serial.println("");
Serial.println("Wi-Fi 연결됨");
Serial.println("IP 주소: ");
Serial.println(WiFi.localIP());
 }
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
time_t now;
struct tm timeinfo;
if (!getLocalTime(&timeinfo)) {
//Serial.println("Failed to obtain time");
return (0);
}
time(&now);
return now;
}

void setup() {
Serial.begin(115200);

// WiFi 연결
setup_wifi();
configTime(0, 0, ntpServer);

// API 키 할당 (필수)
config.api_key = FIREBASE_AUTH;

// RTDB URL 할당 (필수)
config.database_url = FIREBASE_HOST;

Firebase.reconnectWiFi(true);
fbdo.setResponseSize(4096);

/* 회원 가입 */
if (Firebase.signUp(&config, &auth, "", "")) {
Serial.println("ok");
signupOK = true;
} else {
Serial.printf("%s\n", config.signer.signupError.message.c_str());
}

// 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
config.token_status_callback = tokenStatusCallback;

// 토큰 생성 최대 재시도 횟수 할당
config.max_token_generation_retry = 5;

// Firebase 인증 및 설정과 함께 라이브러리 초기화
Firebase.begin(&config, &auth);
}

void loop() {

// Send new readings to database
if (Firebase.ready() && signupOK
  && (millis() - sendDataPrevMillis > timerDelay
      || sendDataPrevMillis == 0)) {
sendDataPrevMillis = millis();

// 현재 타임스탬프 가져오기
timestamp = getTime();
Serial.print("time: ");
Serial.println(timestamp);

parentPath = databasePath + "/" + String(timestamp);

json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
json.set(timePath, String(timestamp));
Serial.println("Set json... ");
if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
  Serial.println("ok");
else
  Serial.println(fbdo.errorReason());
 }
}

 ```

* 실행결과  
>20초마다 타임스탬프가 찍히는것을 확인가능하다.

![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/46484ade-1104-4f1b-83e5-6aa2de445003)  

4.FIREBASE 활용  
--------------------------

* ESP32를 통해 실시간 빛겐서값의 변화를 보여주는 앱을 만들어 보자.      
* 앱이름 정해서 입력한다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/6b54fe11-17ab-4d0f-b7c9-7ccd45bf63d6)
* 등록하고 SCRIPT는 저장해둔다.  
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/8ec9bbc7-f111-48ed-ae3b-4e6face6e4b5)
* 프로젝트 코드  
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
<meta http-equiv="Pragma" content="no-cache" />
<meta http-equiv="Expires" content="0" />
<title>ESP 데이터 기록 Firebase 앱</title>
<style>
    #chart_div {
        width: 1200px;
        height: 500px;
    }

    #gauge_div {
        height: 300px;
    }

    div {
        display: table;
        margin-right: auto;
        margin-left: auto;
    }
</style>
<!-- Firebase SDK 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

<!-- 필요한 Firebase 기능만 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

<script>
// 웹 앱의 Firebase 구성 (자신의 Firebase 정보로 수정)
const firebaseConfig = {
      apiKey: " ",
      authDomain: "esp32-led-d38bd.firebaseapp.com",
      databaseURL: "https://esp32-led-d38bd-default-rtdb.firebaseio.com",
      projectId: "esp32-led-d38bd",
      storageBucket: "esp32-led-d38bd.appspot.com",
      messagingSenderId: "737386905157",
      appId: "1:737386905157:web:fc4e1ffd15a16d4c09ed2c"
    };

// Firebase 초기화
firebase.initializeApp(firebaseConfig);

// 인증과 데이터베이스 참조 생성
const auth = firebase.auth();
const db = firebase.database();
</script>
</head>
<body>
<!-- 차트를 위한 컨테이너 -->
<div>
    <div id="chart_div"></div>
</div>
<div>
    <div id="gauge_div"></div>
</div>
<script type="text/javascript"
        src="https://www.gstatic.com/charts/loader.js"></script>
<script>
    // 현재 차트 패키지 로드
    google.charts.load('current', {
    packages: ['corechart', 'line', 'gauge'],
    });
	    // API가 로드되었을 때 콜백 함수 설정
google.charts.setOnLoadCallback(drawChart);

function drawChart() {
// 기본 값으로 데이터 객체 생성
let data = google.visualization.arrayToDataTable([
['Time', 'Light Sensor'],
["00:00", 0],
]);

let gauge_data = google.visualization.arrayToDataTable([
['Light Sensor'],
[0],
]);

// 제목, 색상 등이 포함된 옵션 객체 생성
let options = {
max: 2048, //4096,
hAxis: {
//textPosition: 'none',
},
vAxis: {

},
};

// 차트 그리기
let chart = new google.visualization.LineChart(
document.getElementById('chart_div')
);
chart.draw(data, options);

let gauge_chart = new google.visualization.Gauge(
    document.getElementById('gauge_div')
);
gauge_chart.draw(gauge_data, options);

// 데이터베이스 경로
var dbPath = 'room1';

// 데이터베이스 참조
var dbRef = firebase.database().ref(dbPath);

// 표시할 최대 데이터 행 수
let maxDatas = 50;

// 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

// 값 저장
var lightsensor = Number(jsonData.lightsensor);
var timestamp = epochToDateTime(jsonData.timestamp);

// 차트에 값 표시
if (data.getNumberOfRows() > maxDatas) {
data.removeRows(0, data.getNumberOfRows() - maxDatas);
}
data.addRow([timestamp, lightsensor]);
chart.draw(data, options);

gauge_data.setValue(0, 0, lightsensor);
gauge_chart.draw(gauge_data, options);
});
}
// 에포크 Time을 JavaScript Date 객체로 변환
function epochToJsDate(epochTime){
return new Date(epochTime*1000);
}

// Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
function epochToDateTime(epochTime) {
var epochDate = new Date(epochToJsDate(epochTime));
var dateTime =
("00" + epochDate.getHours()).slice(-2) +
":" +
("00" + epochDate.getMinutes()).slice(-2);
return dateTime;
}
</script>
</body>
</html>
```   
* 실행결과 
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/7118d53b-960e-44b0-bee6-8466b92bbddd)


후기
===============
이번 11주차 실습은 firebase를 통해서 정말 많은것을했는데 앱으로 만들어서 조도센서 변화량을 볼수있다는것이 정말 흥미로웠다.