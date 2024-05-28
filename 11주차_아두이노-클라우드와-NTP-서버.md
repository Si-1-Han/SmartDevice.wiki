# 목차

+ AWS
+ NTP
+ 아두이노 클라우드 활용
+ OLED 디스플레이 문자 출력
+ NTP 정보를 활용한 디지털 시계 구현

---

# AWS


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/65bcc335-6f90-4bd2-87b2-0f1470aaa4b3)



AWS(Amazon Web Services)는 아마존 웹 서비스의 약자로, 아마존 웹 서비스는 다른 웹 사이트나 클라이언트 측 응용 프로그램에 대해 온라인 서비스를 제공하고 있다. 이러한 서비스의 상당수는 최종 사용자에 직접 공개되는 것이 아니고, 다른 개발자가 사용 가능한 기능을 제공하는 클라우드 컴퓨팅 플랫폼을 제공하는 서비스형 플랫폼이다.

클라우드 컴퓨팅은 사용자가 자체 인프라를 관리하고 유지하는 대신 인터넷을 통해 공유 컴퓨팅 리소스에 액세스할 수 있는 IT 서비스 제공 모델이다. 클라우드 컴퓨팅은 스토리지, 컴퓨팅 성능 및 소프트웨어 애플리케이션과 같은 확장 가능한 리소스에 대한 온디맨드 액세스를 가능하게 하여 비용 절감, 민첩성 향상 및 IT 복잡성 감소와 같은 이점을 제공한다.

아마존 웹 서비스의 각종 서비스는 REST 프로토콜 및 SOAP 프로토콜을 통해 접근, 이용 및 관리가 가능하다. 비용은 실제 사용량에 따라 결정되며, 일부 서비스의 경우 미리 고정된 금액을 지불하는 형태도 있다. 아마존 웹 서비스는 세계 각지에 독립된 데이터 센터를 구축해 놓았는데, 한국의 경우에는 유일하게 서울에 데이터 센터가 존재한다.

---

# NTP

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/4551a199-cc83-46f3-b56a-ff5146b93314)

NTP(Network Time Protocole)은 패킷 교환, 가변 레이턴시 데이터 네트워크를 통해 컴퓨터 시스템 간 시간 동기화를 위한 네트워크 프로토콜이다.

1985년 이전부터 작동해 온 NTP는 현재까지 쓰여온 가장 오래된 인터넷 프로토콜 가운데 하나이다. NTP는 델라웨어 대학교의 데이비드 L. 밀스가 설계하였다.

OSI 7계층에서는 HTTPS, MQTT와 같은 응용 계층에 속한다.

NTP는 계층적인 구조를 가지는데, 각각의 계층은 상위 계층으로 부터 시간을 동기화 한다. 계층은 지역을 기반으로 구성되는데, 네트워크 지연을 최소화하기 위함이다. 

이 계층 구조의 최상위는 0부터 시작하며, 계층의 깊이는 15까지 총 16개의 계층으로 이루어진다. 0 레벨은 stratum 0이며, Primary reference clock이다.

비록 15계층까지를 구성하지만, 보통 Stratum 3,4,5 정도의 ntp 서버를 사용한다.

아래는 AWS에서 제공하는 NTP 서버 목록이다.

**server 0.amazon.pool.ntp.org**

**server 1.amazon.pool.ntp.org**

**server 2.amazon.pool.ntp.org**

**server 3.amazon.pool.ntp.org**


---

# 아두이노 클라우드 활용

## 홈페이지 접속하기

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/cf21283f-7740-4afe-850b-00e47322f125)

[아두이노 클라우드](https://cloud.arduino.cc) 에 접속하여 Sign-in 한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/66ae8c9c-024e-4136-a519-bc94eebdc196)

Sign-in 에 성공하면 프로필 왼쪽에 있는 구름 아이콘을 클릭하여 Arduino Cloud 사이트로 이동한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/27469516-0e7a-4948-b368-9dfcefd77ddd)

## 아두이노 클라우드 설정

**Things** 탭을 누르고 한가운데에 있는 **CREATE THING**을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/30fca0cc-4ff7-4fb4-b78f-6bc4cf8754b6)

**Rename**을 눌러 프로젝트의 이름을 변경해준 뒤, **Cloud Variables** 옆에 있는 **ADD**버튼을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/82d99b3e-53cc-4dee-952c-64c82b94b745)

LED 상태를 제어하기 위해 led_state 변수를 생성해 준다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/45c2d6bd-d108-43a5-96a8-fc785e13a59a)

온습도 센서를 제어하기 위한 temperature 변수를 생성해 준다.

## 장치 설정

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/69ccbe47-478d-4f34-9265-3a50729e7b8b)

**Associate Device** 섹션에서 **Select Device** 버튼을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/fb1d08c9-035b-44d4-a237-b23278598f65)

**Set up new device**를 선택한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a0061f5c-bc6c-401c-88d0-6c0ab92ca848)

ESP32 보드를 사용하기 위해서 **Third party device**버튼을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/9b0028a1-3ee1-4c48-94ac-d5f79005b105)

ESP32, DOIT ESP32 DEVKIT V1을 선택하고 계속한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/48ac4257-b109-4651-b24a-36ae93171942)

디바이스의 이름을 정하고 넘어간다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/e01b24f6-56df-4ae0-8b67-91b1f3c0c5cc)

Security Key는 이 화면에서만 조회 가능하므로 반드시 PDF로 저장하여야 한다.

## 네트워크 설정

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/571bf250-9c2d-40c0-9654-42153ffc2e0c)

**Network** 섹션의 **Configure** 버튼을 누른다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/e62f70da-8e54-499c-a9dc-b9f59c490642)

사용할 Wi-Fi의 아이디와 비밀번호, 그리고 위에서 다운로드 했던 Security Key를 입력한다.

스케치 탭에 진입했을 때 **업로드** 버튼이 비활성화되고 Connected되지 않는다면, 하단의 메시지 박스를 확인하고

Learn more를 클릭해 Create Agent를 다운로드한다.

## 위젯 추가

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/0e5e802e-dd9b-4563-9954-8f7e90c66a01)

좌측의 Dashboard 메뉴를 클릭하고 CREATE DASHBOARD 버튼을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a688ad3c-5229-4848-8a66-730ac89f5388)

Dashboard의 이름을 재량껏 바꿔주고, ADD 버튼을 눌러 led_state 변수를 제어할 switch 위젯을 선택해준다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/e3691de6-a5bb-42c8-a520-8cbcee26bce4)

ESP32의 led_state 변수와 switch를 Link 해주면 끝이다.

위에서 했던 방식대로, ADD 버튼을 눌러 temperature 변수를 제어할 chart 위젯을 선택해준다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/531b7263-9851-4147-8a58-f62dc4779f75)

ESP32의 temperature 변수와 chart를 Link 해준다.

이제 모든 세팅이 끝났다.

---

## 회로 구성

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/dceb9efb-7f2a-48d6-8b97-06f1f32529a4)

---

## 코드

```C
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```

---

## 실습결과

**ESP32-LED**

https://github.com/Si-1-Han/SmartDevice/assets/80450515/8d60cccb-2c05-4686-89d8-bc3818924b1d

**temperature**

https://github.com/Si-1-Han/SmartDevice/assets/80450515/0c88918e-bdf7-4c9b-8410-29e7fb7a2330

연동된 대시보드에서 정상적으로 작동되는 것을 확인할 수 있다.

---
# OLED 디스플레이 문자 출력

## 회로 구성

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/3e940ed7-7a55-4d47-b376-bb975fd9d9ba)

---

## 코드

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/4092732d-1512-4526-98da-c3555cf5e0a7)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f006e34e-1afb-4ee3-8075-86a99b71cffc)

이번 실습에서는 Adafruit SSD1306 라이브러리와 Adafruit GFX 라이브러리를 설치해야 한다.

```C
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hansei");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("SMARTDEVICE");

  display.display();
  delay(2000);
}
```

---

## 실습 결과

![3](https://github.com/Si-1-Han/SmartDevice/assets/80450515/98da1645-cc55-4cf7-ad51-68e4fc48b2c5)

정상적으로 문자가 출력되는 것을 확인할 수 있다.

---

# NTP 정보를 활용한 디지털 시계 구현

NTP 정보를 실시간으로 활용하여 현재 시간을 스크린에 나타내는 디지털 시계를 구현해 볼 것이다.

---

## 회로 구성

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/3e940ed7-7a55-4d47-b376-bb975fd9d9ba)

---

## 코드

```C
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "iptime";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "T5tang2b8-";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

---

## 실습 결과

![4](https://github.com/Si-1-Han/SmartDevice/assets/80450515/50983868-5038-4554-9c05-08dcffb6a76f)

현재 시간이 날짜와 시간 형식에 맞춰 출력되는 것을 볼 수 있다.

---

# 후기

점점 내가 생각했던 '스마트'한 디바이스를 만들어 나가고 있는 것 같아 설렌다. 물론 블루투스를 이용해서 다른 사물과 연동되거나 와이파이를 사용해서 웹사이트를 컨트롤하는 것도 스마트하지만, 그와는 다른 맥락으로 전자시계의 화면 같은 비주얼의 LED창에 날짜와 시간이 실시간으로 전송되는 것을 보니 '스마트'함이 보다 직관적으로 느껴졌다. 비록 저번 수업을 건강때문에 참석하지 못했지만, 사전 조사에서 NTP를 공부하며 흥미롭다고 생각했던 것도 그 이유가 될 수 있겠다.