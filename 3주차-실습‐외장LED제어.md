목차
=====
*프로세서의 기본 부품과 개념  
*ESP핀맵 설명  
*외부LED점멸 실습   
## 프로세서의 기본 부품과 개념 

### **ESP32의 ADC및 DAC**

#### adc=아날로그를 디지탈로 바꿔주는 아날로그 투 디지탈 컨버터  
#### dac=디지털을 아날로그로 바꿔주는 디지털 투 아날로그 컨버터     
  


<br />
<br />



  
  
### **GPIO**   
#### GPIO란것은 General Purpose Input Output으로 개발자의 의도대로    
   ####  핀을 사용할수 있다는 의미이다. ESP32의 일부 핀들은 GPIO 핀이다.  
  
  
  
  
<br />
<br />





### **UART**
#### UART란 병렬 데이터의 형태를 직렬 방식으로 전환하여 데이터를 전송하는 컴퓨터 하드웨어의 일종   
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
#### 코드작성 <br />

const int buttonPin=33;  

const int LedPin=4;  

int buttonState= 0;  
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LedPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

// the loop function runs over and over again forever
void loop() {
 buttonState=digitalRead(buttonPin);

 if(buttonState == LOW){
digitalWrite(LedPin,HIGH);
 }

  else{
digitalWrite(LedPin,LOW);
 }
                     // wait for a second
}  

const int potPin=34;
const int LedPin=4;
int potValue= 0;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(potPin, INPUT);
  pinMode(LedPin, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
potValue=analogRead(potPin);
analogWrite(LedPin,map(potValue,0,4095,0,255));
 delay(500);

                     // wait for a second
}

