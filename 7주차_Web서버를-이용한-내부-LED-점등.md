# 목차

+ 강의 요약
+ Web서버를 활용한 내부 LED 점등
+ web서버를 활용한 내부 LED 점등2
+ 후기

---

# 강의 요약

## 공유기란?

공유기는 간단하게 스위치와 라우터를 합쳐놓은 장비라고 생각하면 쉽다. 공유기를 통해 하나의 공인 ip를 이용해 여러 개의 내부 사설 ip들로 변환해 사용할 수 있고, 여러 공유기들이 연결되어 WAN을 형성해 다른 LAN들과도 통신이 가능하게 된다. 이때 공유기가 하나의 공인 ip를 이용해 여러 내부 사설 ip로 변환하는 기능은 NAT라고 한다.

## 포트 포워딩이란?

포트포워딩(port forwarding)은 컴퓨터 네트워크 상에서 패킷이 방화벽이나 라우터 같은 네트워크 게이트를 지날 때 IP 주소와 포트 번호 결합의 통신 요청을 다른 곳으로 넘겨주는 네트워크 주소 변환의 응용이라고 볼 수 있다. 이러한 포트포워딩은 라우터에서 새로운 기능을 이용할 수 있는 강력한 툴이 될 수 있으면서도 심각한 온라인 취약성에 노출시킬 수도 있다.

포트포워딩을 이용하면 속도가 빨라지는 것은 사실이다. 포트포워딩은 정렬 단계에서 걸리는 시간을 줄여준다. 라우터를 프로그래밍하여 특정 포트에서 네트워크에 사전 지정된 기기로 데이터를 포워딩하면, 인터넷 속도를 개선하고 다운로드 시간을 상당히 줄일 수 있다. 하지만, 포트가 항상 열려 있다는 것은 오히려 해커의 공격의 대상이 될 수 있다. 포트포워딩 기능을 통해 원격 데스크톱 소프트웨어를 이용하여 가정용 컴퓨터에 접속하는 경우, 해커가 PC로 직접 연결된 포트를 이용하여 컴퓨터를 감염시킬 수 있다.

## 포트(port)

포트(port)는 "논리적인 접속장소", 특히 인터넷 프로토콜인 TCP/IP를 사용할 때에는 클라이언트 프로그램이 네트워크 상의 특정 서버 프로그램을 지정하는 방법으로 사용된다.
네트워크 상에서 통신을 할 때 IP를 토대로 해당 서버가 있는 컴퓨터에 접근한다.

인터넷 주소는 IP 이다.
123.123.134.124 과 같은 32비트 숫자이다.
한 개의 호스트, 즉 아이피를 가지고 있는 컴퓨터(또는 서버)에서 여러가지 인터넷 서비스를 할 수 있다.
대표적으로 인터넷 웹 서비스 , 메일 서비스, DNS서비스 , FTP 서비스 등이 있다.
한 개의 호스트로 오는 패킷이 어떤 서비스에 대한 요청인지 파악하기 위해서 포트번호라는 것을 사용한다.

인터넷 웹 서비스, 즉 HTTP 서버는 80 포트를 이용한다. 따라서 웹 서버를 이용한 실습에서는 모두 80포트를 사용하게 될 것이다.
만일 ip 주소가 123.123.123.123이라면, '80 포트를 이용하여 웹 서버를 사용하고 싶습니다' 라는 요청을 보내기 위해서
https://123.123.123.123:80 이라는 URL을 사용한다.




---

# Web서버를 활용한 내부 LED 점등

이 코드는 웹 페이지 내부에 html 형식으로 버튼을 생성하여 누를 때마다 Wifi로 연결되어 있는 ESP32 보드 내부의 LED가 점등되게 만든다.

## 코드

```C++
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "Among US";
const char* password = "q1w2e3r4t5y6u7i8o9p";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```

---
## 실습 결과

https://github.com/Si-1-Han/SmartDevice/assets/80450515/52cbb861-1dd2-4390-b76e-118cbf502421

시리얼 모니터에 출력되는 IP 주소를 받아서 접속 해 보면 가운데 만들어 놓은 버튼을 클릭 할 때 마다 ESP32 내부 LED가 점등되는 것을 확인 가능하다.

---

# web서버를 활용한 내부 LED 점등2

이 코드는 위의 코드와는 다르게 웹페이지 내부에 생성한 버튼을 클릭하는 것이 아닌 웹 서버의 주소 뒤에 명령어를 직접 입력하여 내부 LED를 점등하는 방식이다.

## 코드

```C
#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "iptime";          // WiFi 네트워크 이름
const char* password = "T5tang2b8-";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void handleRoot(AsyncWebServerRequest *request) {
  String message = "GPIO 2 state: " + output2State;
  request->send(200, "text/plain", message);
}

void handleGpioOn(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 ON");
  output2State = "on";
  digitalWrite(output2, HIGH);
  String message = "GPIO 2 changed: ON";
  request->send(200, "text/plain", message);
}

void handleGpioOff(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 OFF");
  output2State = "off";
  digitalWrite(output2, LOW);
  String message = "GPIO 2 changed: OFF";
  request->send(200, "text/plain", message);
}

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW);

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("연결된 WiFi 네트워크: " + String(ssid));
  Serial.println("IP 주소: " + WiFi.localIP().toString());

  // 루트 경로 설정
  server.on("/", HTTP_GET, handleRoot);

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```

---
## 실습 결과

코드를 실행한 후 시리얼 모니터에 출력된 IP 주소를 통해 웹서버에 접속해 보면 기본적으로 이 화면이 출력된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/40023e55-3e69-42f2-9f99-43e1cdadc40d)

```C
  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);
```
위의 코드에서와 같이 /2/on, /2/off 를 주소 뒤에 입력하면 연동된 handleGpioOn, handleGpioOff 함수가 실행되어 보드 내부의 LED가 점등된다.


https://github.com/Si-1-Han/SmartDevice/assets/80450515/42dd15be-be00-4a00-83b9-f6faa745ff3f


---
# 후기

이제 직관적인 버튼 등을 활용한 보드 제어에서 한 걸음 더 나아가 웹 서버를 활용한 보드 제어 실습을 해 보았다. 이번 실습에서는 ESPAsyncWebServer.h 를 활용하여 서버를 구성하고, 서버와 통신하며 실시간으로 내부 LED를 제어했다. 이전 선배들의 작품인 '원격으로 장치를 제어하여 사료 주기'같은 것들을 어떻게 만들 수 있는지 슬슬 감이 오는 것 같다.