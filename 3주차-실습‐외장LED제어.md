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
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/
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

