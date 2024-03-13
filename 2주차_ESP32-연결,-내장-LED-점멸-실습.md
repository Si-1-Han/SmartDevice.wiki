# 목차
+ ESP32 연결하기
+ 내장 LED 점멸 실습
+ 에러 발생 및 문제 해결
+ 후기

---

# ESP32 연결하기

ESP32는 기본적으로 개인 노트북이나 컴퓨터에는 인식할 수 있는 드라이버가 설치되어 있지 않으므로 따로 설치를 해주어야 인식이 가능하다. 

ESP32를 인식할 수 있는 드라이버는 이곳에서 다운로드가 가능하다. 

https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/bb70e879-bccb-4427-9203-71195adea96f)

이중에서 CP210x Universal Windows Driver를 받으면 된다.

설치가 완료된 후에는 제어판의 장치 관리자에 들어가 ESP32가 정상적으로 인식되는지 확인하면 된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/038f2e3a-a058-49a1-9248-fc9204265f3a)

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