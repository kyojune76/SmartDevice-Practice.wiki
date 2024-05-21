목차
================
1.FIREBASE  
2.FIREBASE를 사용하여 LED제어실습  
3.조도센서


1. FIREBASE
----------------------------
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

*코드 입력
 