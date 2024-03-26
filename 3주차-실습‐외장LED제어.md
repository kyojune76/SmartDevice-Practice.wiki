목차
=====
ESP핀맵 설명
ESP32의 ADC및 DAC
인풋 아웃풋  esp32  
cpu Gpio란것은 general purpose  input output esp32의 일부 핀들은 gpio 핀이다.  
uart  
i'c  
analog input     
sensor는 종류에따라 붙은 곳이 다를수있다 
adc=아날로그를 디지탈로 바꿔주는 아날로그 투 디지탈 컨버터  
dac=반대
직선부분 <->곡선부분(pwm)  
PWM이란 Pulse width modulation==>출력 디지탈==>dac를 안쓰고도 조명의 밝기를 바꿔줄수있음  
pwm과 dac의 차이점은 알아두자  
해상도는 bit수가 클수록 좋다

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

