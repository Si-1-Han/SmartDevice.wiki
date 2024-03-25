# 목차

+ PWM
+ 디지털 출력을 활용한 회로 구성
+ 아날로그 출력을 활용한 회로 구성
+ 디지털 입력을 활용한 회로 구성
+ 아날로그 입력을 활용한 회로 구성
+ 후기

---

# PWM, 디지털, 아날로그 입출력


## PWM이란?

PWM(Pulse Width Modulation)은 펄스 변조의 일종으로 신호의 크기에 따라 펄스의 폭을 변조하는 방식이다.

마이크로프로세서의 디지털 출력을 통해 아날로그 회로를 제어하는 ​​방식으로 측정, 통신, 전력 제어 및 여러 분야의 변환에 널리 사용되는 매우 효과적인 기술이다.

전자 기술의 발전으로 위상 전압 제어 PWM, 펄스 폭 PWM 방식, 랜덤 PWM, SPWM 방식, 라인 전압 제어 PWM 등 다양한 PWM 기술이 등장했으며 니켈 수소 배터리 스마트 충전기는 PWM을 사용한다. PWM 파형과 동일한 펄스 폭을 갖는 각 펄스 열을 간주하는 펄스 폭 방법. 그리고 FM은 펄스 트레인의 주기를 변경함으로써 실현될 수 있으며, 펄스 폭 또는 듀티 사이클을 변경하여 전압을 조절할 수 있다. 적절한 제어 방법을 사용하여 전압 및 주파수 조정을 실현할 수 있다. PWM 주기와 PWM 듀티 사이클을 조정하여 충전 전류를 얻을 수 있다.

아날로그 전압 및 전류는 자동차 라디오 볼륨 제어와 같은 제어에 직접 사용할 수 있다. 간단한 아날로그 라디오에서 노브는 가변 저항에 연결된다. 노브를 돌리면 저항 값이 커지거나 작아진다. 저항을 통해 흐르는 전류도 증가하거나 감소하여 스피커를 구동하는 전류를 변경하여 그에 따라 볼륨이 커지거나 작아진다. 라디오와 마찬가지로 아날로그 회로의 출력과 입력은 비례한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a3324914-de04-4648-9d9b-37f104bb04fd)

아날로그 제어가 직관적이고 단순해 보이지만 항상 경제적이거나 실현 가능한 것은 아니다. 아날로그 회로는 시간이 지남에 따라 드리프트하는 경향이 있어 조정하기 어려우며, 이 문제를 해결할 수 있는 정밀 아날로그 회로는 때때로 매우 크고 무겁고 비싸다.


---

## 디지털, 아날로그 입출력

디지털 입.출력, 아날로그 입.출력은 각각 DI(Digital Input), DO(Digital Output, AI(Analog Input), AO(Analog Output)라고 일반적으로 통용된다. 이 개념들은 PLC나 MCU 등의 제어기를 기준으로 한 개념이다. 

 PLC는 프로그래머블 로직 컨트롤러(Programmable Logic Controller, PLC)를 줄인 것이며, 산업 플랜트의 유지관리 및 자동 제어 및 모니터링에 사용하는 제어 장치이다. 이 장치는 입력을 프로그램에 의해 순차적으로 논리 처리하고 그 출력 결과를 이용해 연결된 외부장치를 제어한다.

 MCU는 마이크로 컨트롤러 유닛(Micro Controller Unit, MCU)을 줄인 것이며, 집적 회로 안에 프로세서와 메모, 입출력 버스 등의 최소한의 컴퓨팅 요소를 내장한 초소형 컨트롤러. 보통 임베디드 애플리케이션용으로 설계된 연산 장치를 뜻한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/c6662598-54d8-448b-b80d-58f35a37c904)

---
### DI(Digital Input)
 디지털 입력신호를 의미한다. 보통 스위치와 같이 on/off로 표현되는 신호이다. 전기가 통하면 1, 통하지 않으면 0으로 인식하여 신호를 제어기가 받아서 구별한다.

---
### DO(Digital Output)
 디지털 출력신호를 의미한다. 제어기가 어떤 장치를 켜려면 장치를 켜라고 명령을 하는 신호가  필요할 것이다. DO는 제어기에서 나가는 신호로, on/off 형식의 신호가 나가므로 전기를 통하게 하거나(1) 끊거나(0)의 2가지 신호를 받을 수 있다.

---
### AI(Analog Input)
 아날로그 입력신호를 의미한다. 아날로그는 가변적인 숫자로 이루어진 신호이다. 현재 온도, 압력 등의 수치를 제어기로 보내는 장비가 있다면 제어기에선 아날로그 입력신호가 되는 것이다. 

---
### AO(Analog Output)
 아날로그 출력신호를 의미한다. 보통 전등을 켜기 위해서는 전원을 끄거나 켜는 2가지 제어를 할 수 있다. 모터를 돌리는 장비가 있다면 모터의 속도를 빠르게 하거나 느리게 할 수도 있다. 무언가를 제어할때 0과 1의 두가지 상태가 아닌 연속적인 상태를 반영하고 싶다면 아날로그 출력을 사용하는 것이 적합하다.

---

# 디지털 출력을 활용한 회로 구성


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/58e9ab67-3c1e-4b02-bdd7-11db6c56cff6)


ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용 가능하다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/6c8bac14-380c-458c-bfb7-a3b87199ce50)



예제에서는 핀을 4로 설정했지만 나는 LED 핀을 16으로 설정하고 1000ms, 즉 1초를 간격으로 LED를 on/off 할 수 있게 코드를 짜 보았다.

---

##  DigitalOutput코드

`const int ledPin = 16; // led핀 번호 설정`

`//setup함수는 리셋을 누르거나 보드에 전원을 공급할 때 한 번 실행`

`void setup() {`

`pinMode(ledPin, OUTPUT); // ledPin을 출력으로 설정`


`}`

`//loop함수는 전원이 꺼질 때까지 계속해서 실행`

`void loop() {`

  `digitalWrite(ledPin, HIGH);`

  `delay(1000);`

  `digitalWrite(ledPin, LOW);`

  `delay(1000);`


`}`


https://github.com/Si-1-Han/SmartDevice/assets/80450515/0ab2d263-2b1a-4cf2-a028-501200365df2

---

# 아날로그 출력을 활용한 회로 구성


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/273381ec-a430-41b2-9a88-8a23f223468e)


ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한
모든 핀을 아날로그 출력으로 사용할 수 있다. (디지털 출력 핀과 동일함)
아두이노와 동일하게 PWM출력을 지원하며, 추가로 DAC(Digital-to-Analog Converter)를 지원한다.


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f96f0307-d5f9-400a-9d67-74e92a48d2d8)

위처럼 회로를 구성하고 코드를 작성해 보았다.


## Analog Output 코드

`const int ledPin = 4; // 4는 GPIO4에 해당`

`void setup()`

`{`

  `pinMode(ledPin, OUTPUT);`

`}`

`void loop()`

`{`

  `//LED밝기 증가`

  `for (int i = 0; i <= 255; i++)`

  `{`

    `analogWrite(ledPin, i);`

    `delay(15);`

  `}`

  `//LED 밝기 감소`

  `for (int i = 255; i >= 0; i--)`

  `{`

    `analogWrite(ledPin, i);`

    `delay(15);`

  `}`

`}`

아날로그 입출력은 디지털 방식과는 상이하게 HIGH와 LOW를 활용한 방식이 아닌 0~255까지의 값을 넣어 직접 출력을 조작하는 큰 차별점을 가진다.


https://github.com/Si-1-Han/SmartDevice/assets/80450515/0e646d72-a462-41d6-a727-2a5e8fad3abb


---

# 디지털 입력을 활용한 회로 구성


ESP32 Devkit은 EN, VIN, 3V3, GND 핀을 제외한 모든 핀을 디지털 입력으로 사용할 수 있다.


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/672ca41e-e73a-48d0-93c3-881bb4cbea0f)

---

## Digital Input 코드


`const int buttonPin = 33; // 버튼 핀의 번호`

`const int ledPin = 4; // LED 핀 번호`

`int buttonState = 0; // 버튼 상태를 읽기 위한 변수`

`void setup()`

`{`

  `// LED 핀을 출력으로 초기화`

  `pinMode(ledPin, OUTPUT);`

  `// 푸시버튼 핀을 입력으로 초기화`

  `pinMode(buttonPin, INPUT);`

`}`

`void loop()`
`{`

  `// 버튼의 상태를 읽습니다.`

  `buttonState = digitalRead(buttonPin);`

  `// 버튼이 눌렸는지 확인합니다. 그렇다면 buttonState LOW입니다.`

  `if (buttonState == LOW)`

  `{`

    `// LED 켜기`

    `digitalWrite(ledPin, HIGH);`

  `} else {`

    `// LED 끄기`

    `digitalWrite(ledPin, LOW);`

  `}`

`}`



https://github.com/Si-1-Han/SmartDevice/assets/80450515/42e3d6fb-f021-4a4c-90b7-cc83e4502d52

---

# 아날로그 입력을 활용한 회로 구성

ESP32 Devkit에서 아날로그 입력으로 사용할 수 있는 핀은 다음과 같다. Wi-Fi 사용 중일 경우에는 ADC2 채널은 사용할 수 없다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a2ba43e4-3d4a-4ab4-99b2-e1b8e0045e62)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/626554e7-959b-46b0-a3ba-9c33bfdc8f8a)


다음은 아날로그 입력을 위한 회로 구성이다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/8d27f134-b382-421b-92b5-d48392fef0d9)

---

## Analog Input 코드

`//가변저항 모듈은 GPIO 34(아날로그 ADC1_CH6)연결`

`const int potPin = 34;`

`//LED 모듈은 GPIO 4에 연결`

`const int ledPin = 4;`

`//가변저항 값을 저장하기 위한 변수`

`int potValue = 0;`


`void setup()`

`{`

  `pinMode(potPin, INPUT);`

  `pinMode(ledPin, OUTPUT);`

`}`


`void loop()`

`{`

  `//가변저항 값을 읽음`

  `potValue = analogRead(potPin);`

  `analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));`

  `delay(10);`

`}`


https://github.com/Si-1-Han/SmartDevice/assets/80450515/16050377-c49a-4037-af29-18b2decd8c24


---

# 후기

이번 강의에서는 아날로그, 디지털 2가지의 입출력 형식을 활용한 4가지의 실습을 해보았다. 이전 시간의 실습과는 달리 이번에는 그저 코드를 입력하고 실행되는 것을 보는 입장이 아닌 코드를 실행하고 내가 버튼을 누르거나(아날로그) 스크롤을 돌리는(디지털) 입력을 하면 입력받은 값을 LED의 변화를 통해 출력하는 실시간 응답을 체험해 보는 시간을 가질 수 있었다. 다음 시간엔 블루투스 기능을 활용한 코드를 짜고 회로를 구성한다고 하는데, 그땐 어떤 방식으로 ESP32와 상호작용 할 수 있을지 기대된다.