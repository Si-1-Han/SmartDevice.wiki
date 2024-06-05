# 목차
+ Arduino IDE 2.0 설치하기
+ ESP32 연결하기
+ 내장 LED 점멸 실습
+ 에러 발생 및 문제 해결
+ 후기

---

# Arduino IDE 2.0 설치하기

Arduino IDE 2.0은 성능 향상, 사용자 인터페이스 개선, 자동 완성, 내장 디버거, Arduino Cloud와의 스케치 동기화와 같이 기능이 추가되고 향상되었다.

Arduino IDE 2.0은 

https://www.arduino.cc/en/software

에서 다운로드가 가능하다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/6a768cce-7668-4b4e-a713-da892fd3db20)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/993fa214-de6d-4b44-a0c5-bdffc00ce6f8)

나는 64bits 이상의 윈도우 10을 사용중이니 DOWNLOAD OPTIONS에서 **Windows** Win 10 and newer, 64 bits를 다운로드 했다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/cc0ce4ec-693f-4cab-90b2-95c46b47d8bd)

나는 돈이 없으니 후원 대신 Just Download를 2번 눌러서 파일을 받을 수 있었다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/3e7c4fcd-26d0-4807-b472-35f2d7013530)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/b745697c-e6fd-472a-a99b-fe00a7722a7a)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a3f1603a-dcbd-4fed-914c-1195734adfea)

그리고 설치 폴더를 재량껏 지정해주고 나면 다운로드가 드디어 완료된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/dcc0c25d-58b5-4a7d-bbda-7ee8ae9e835c)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/2fffee9e-636c-450f-b80c-b2fabd6247d6)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/5eb845d4-b59b-4a53-a416-a8344852449a)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/afc2a5ae-53dc-42c4-87a2-a214d474f160)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/1027c03f-b2c5-463f-a7b0-83045dca50e4)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/cc8fb6df-e814-464b-933f-8be6eaa55250)

수많은 설치의 향연 끝에 드디어 아두이노의 기본 화면에 진입했다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/0a175902-15eb-4472-97e2-cb8724193b29)

일단은 기본적인 설정을 해야 한다.

강의에서 사용할 ESP32를 사용할 준비를 해보겠다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/ed8b2648-56aa-4c97-8487-fdf8f0d71472)

https://raw.githubusercontent.com/espressif/arduino esp32/gh pages/package_esp32_index.json 을 파일 > 기본 설정 > 추가 보드 관리자 URL에 입력해준다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/902443ae-b404-489c-b13d-44b60ad835e4)

좌측의 보드 매니저를 클릭하고 'esp32'를 입력하면 이렇게 2개의 결과가 나오는데, 나는 위의 버전을 받았다가 30분동안 에러를 붙잡고 있었으니 아래의 파일을 받자.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/bf5c4dc8-b4dd-47f5-bf72-5ad395e18f98)

이렇게 다운로드가 완료되었다면 '이제 시작할 수 있는건가?' 라고 생각할 수도 있다. 하지만 이제 시작이다.

상단 툴바에서 **보드 및 포트 선택** 을 눌러주고 

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/854d948a-b48e-441e-828b-8e45ddff44cf)

doit이라고 치면 아래에 **DOIT ESP32 DEVKIT V1** 이 나올텐데 이것을 선택해주자.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/c7245649-4cd5-4250-b49a-51e9f7b4e8ee)

제어판에 가서 '장치 관리자'를 실행해주면 다음과 같이 평소에 본 적 없던 장치가 은근슬쩍 존재감을 드러내고 있을 것이다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/21da8719-b5fd-4449-ae55-638c5e4f24dc)

컴퓨터에 드라이버가 설치되어 있지 않아서 ?를 띄우고 있는 컴퓨터를 볼 수 있다.

컴퓨터는 우리가 시킨 것만 하는 기계이기 때문에 지금부터 ESP32를 사용할 수 있도록 컴퓨터에게 일을 시켜 보도록 하겠다.

---

# ESP32 연결하기

ESP32는 기본적으로 개인 노트북이나 컴퓨터에는 인식할 수 있는 드라이버가 설치되어 있지 않으므로 따로 설치를 해주어야 인식이 가능하다. 

ESP32를 인식할 수 있는 드라이버는 이곳에서 다운로드가 가능하다. 

https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/bb70e879-bccb-4427-9203-71195adea96f)

이중에서 CP210x Universal Windows Driver를 받으면 된다.

드라이버를 받고 장치 관리자에서 ?를 띄웠던 장치를 **드라이버 업데이트** 를 눌러주면 끝!

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/6239c4ff-96e1-46bc-9bba-32a3901abb0b)


설치가 완료된 후에는 제어판의 장치 관리자에 들어가 ESP32가 정상적으로 인식되는지 확인하면 된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/d15fe473-c3a7-4800-a260-df75e768969d)

컴퓨터가 드디어 마음을 열었으니 드디어 모든 준비는 끝이 났다고도 볼 수 있다.

이제 기본적인 준비가 끝났으니 실습에 들어가 보도록 하자.

---

# 내장 LED 점멸 실습

//내장 LED 점멸

`int LED_BUILTIN = 2; // 내장 LED의 번호는 2번이다.`

`void setup() { // 초기에 한 번만 실행되는 코드이다.`

  `pinMode(LED_BUILTIN, OUTPUT);`

`}`

`void loop() { // 계속 반복하여 실행되는 코드이다.`

  `digitalWrite(LED_BUILTIN, HIGH); //LED 켬`



  `delay(1000); // 1000ms 딜레이`


  `digitalWrite(LED_BUILTIN, LOW); //LED끔`


  `delay(1000); // 1000ms 딜레이`


`}`

pinMode 함수를 선언해주고 내장 LED를 1초 간격으로 끄고 켜는 것을 반복하도록 했다.

-> 버튼을 눌러 업로드하고 connecting...이 나타난다면 내장 LED 오른쪽에 위치한 버튼을 2초 이상 누르면 정상적으로 작동한다.



https://github.com/Si-1-Han/SmartDevice/assets/80450515/e1f06c7e-adb2-4412-a2f8-4657020e0650



---

#에러 발생 및 문제 해결

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/89005c5e-7128-4aec-a81d-e10ff01c6b61)

코드를 정상적으로 입력했지만 Output에는 Compilation error: exit status 1 라는 ERROR MESSAGE가 출력된다.

exit status 1은 일반적으로 기본적으로 저장되는 경로의 라이브러리 버전과 따로 지정한 라이브러리의 버전이 달라서 생긴다.

나는 이 문제를 기본 지정 라이브러리에 생기는 파일을 '다른 이름으로 저장'으로 덮어씌워서 해결했다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/dcab8455-b9fc-4f1b-b0b1-195072faaa73)

컴파일 후 생겨난 다음과 같은 폴더에 

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/b31ea9e4-35b9-42e2-8dac-6244ab74ba08)

해당 파일을 저장하니 정상적으로 실행되는 모습을 보였다.

---

# 후기

내가 짠 코드가 내 컴퓨터 화면이 아닌 내장 LED라는 색다른 방식으로 출력되는 것을 보는 것은 신기한 경험이었다.

코딩을 한다는 것은 막연히 코드들을 프로그래밍해서 파일을 만드는 것이라고 생각했었는데, ESP32를 활용하니 

직접 컴퓨터와 상호작용한다는 느낌이 들었고 단순한 문장 몇 줄로 이뤄진 응답이 아닌 직접적인 방식으로의 출력이 

마음에 든다고 생각한다. 겨우 2주차의 간단한 입출력 코드를 짜 본 것이지만, 다음 주의 활동이 기대되는 좋은 동기가 되었다.