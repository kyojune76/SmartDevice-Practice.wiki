목차
=====
*프로세서의 기본 부품과 개념  
*ESP핀맵 설명  
*외부LED점멸 실습   
## 프로세서의 기본 부품과 개념 
----------------------------
> **ESP32의 ADC및 DAC**

> adc=아날로그를 디지탈로 바꿔주는 아날로그 투 디지탈 컨버터  
> dac=디지털을 아날로그로 바꿔주는 디지털 투 아날로그 컨버터     
  


<br />
<br />



  
  
> **GPIO**   
- GPIO란것은 General Purpose Input Output으로 개발자의 의도대로    
    핀을 사용할수 있다는 의미이다. ESP32의 일부 핀들은 GPIO 핀이다.  
  
  
  
  
<br />
<br />




> >**UART**
- UART란 병렬 데이터의 형태를 직렬 방식으로 전환하여 데이터를 전송하는 컴퓨터 하드웨어의 일종   
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/7819ac40-e719-495e-a3b8-d6d0930f7e71)  
  
  

<br />
<br />





  
  
### **PWM**  
#### 직선부분 <->곡선부분(pwm)    
#### PWM이란 Pulse width modulation==>출력 디지탈==>dac를 안쓰고도 조명의 밝기를 바꿔줄수있음  
#### pwm과 dac의 차이점은 알아두자  

 


<br />
<br />





## ESP핀맵 설명
![image](https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/bcf5c78d-959c-44d8-b47c-bb605bbfeff7)
<br />
#### 1.GND -극 <br />
#### 2.VCC +극 <br />
<br/>

## 외부 LED점멸 실습<br />
### 1.디지털 출력을 사용한 LED점멸
#### 코드작성 <br />
`const int ledPin=4;`<br />
`void setup(){`<br />
`pinMode(ledPin,OUTPUT);`<br />
`}`<br />
`void loop(){`<br />
`digitalWrite(ledPin,HIGH);`<br />
`delay(1000);`<br />
`digitalWrite(ledPin,LOW);`<br />
`delay(1000);`<br />

https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/3be4eb47-65ae-4d0b-8c5a-5ac0b766ecbd

### 2.아날로그 출력을 사용한 LED점멸
#### 코드작성 <br />
`const int ledPin=4;`<br />
`void setup(){`<br />
`pinMode(ledPin,OUTPUT);`<br />
`}`<br />
`void loop(){`<br />
`for(int i=0;i<=255;i++){`
`analogWrite(ledPin,i);`<br />
`delay(15);`<br />
`for(int i=255;i>=0;i--){`
`analogWrite(ledPin,i);`<br />
`delay(15);`<br />

https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/b373b913-68be-4111-8c8e-58771665e25b



###  3.디지털 입력을 사용한 LED점멸
####  코드작성 <br />


`const int buttonPin=33;`  

`const int LedPin=4;  `

`int buttonState= 0;`  
`void setup() {`
 `pinMode(LedPin, OUTPUT);`
  `pinMode(buttonPin, INPUT);`
`}`

`void loop() {`
` buttonState=digitalRead(buttonPin);`

` if(buttonState == LOW){`
`digitalWrite(LedPin,HIGH);`
 `}`

  `else{`
`digitalWrite(LedPin,LOW);`
 `}`
`}` 
 

https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/1088ba17-dc5d-42c2-a737-e4049598e87e


### 4.아날로그 입력을 사용한 LED점멸
#### 코드작성 <br />
`const int potPin=34;`<br/>
`const int LedPin=4;`<br/>
`int potValue= 0;`<br/>
`void setup() {`<br/>
 ` pinMode(potPin, INPUT);`<br/>
  `pinMode(LedPin, OUTPUT);`<br/>
`}`<br/>

`void loop() {`<br/>
`potValue=analogRead(potPin);`<br/>
`analogWrite(LedPin,map(potValue,0,4095,0,255));`<br/>
 `delay(500);`<br/>
`}`<br/>

https://github.com/kyojune76/SmartDevice-Practice/assets/154435744/e1264ca7-16d0-4d4d-9506-77212e09957a

<br/>  
 


후기  
======  

#### 디지털 입출력과 아날로그 입출력에 대한 차이를 직접 esp32로 실습하면서 알수있었으며<br/>
훗날 다시 사용해보고싶고 스마트 디바이스 이해에 직접적인 도움이 되는 실습이었다. 
