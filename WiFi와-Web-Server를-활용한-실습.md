# 목차

+ Web(웹)이란?
+ 웹의 역사
+ WiFi와 Web Server 활용
+ 후기

---

# Web(웹)이란?

**월드 와이드 웹(World Wide Web)**이란 인터넷에 연결된 사용자들이 서로의 정보를 공유할 수 있는 공간을 의미한다.

간단히 줄여서 WWW라고 부르며, 간단히 웹(Web)이라고 가장 많이 불린다.

웹이라는 단어는인터넷과 같은 의미로 많이 사용되고 있지만, 정확히 말해 웹은 인터넷 상의 인기 있는 하나의 서비스일 뿐이다.

하지만 현재에는 인터넷과 웹이라는 단어가 서로 혼용되어 사용될 만큼 인터넷의 가장 큰 부분을 차지하고 있다.

웹은 인터넷 상에서 텍스트나 그림, 소리, 영상 등과 같은 멀티미디어 정보를 '**하이퍼텍스트(hypertext) 방식**' 으로 연결하여 제공한다.

**하이퍼텍스트(hypertext)**란 문서 내부에 또 다른 문서로 연결되는 참조를 집어 넣음으로써 웹 상에 존재하는 여러 문서끼리 서로 참조할 수 있는 기술을 의미한다.

이때 문서 내부에서 또 다른 문서로 연결되는 참조를 **하이퍼링크(hyperlink)**라고 부른다.

---

웹 서버는 하드웨어, 소프트웨어 혹은 두 개가 같이 동작하는 것을 의미할 수 있다.

하드웨어의 측면에서, 웹 서버는 자체의 소프트웨어와 컴포넌트 파일들(HTML, images, CSS, JavaScript..)을 저장하는 컴퓨터이다. 웹 서버는 인터넷에 연결되어 웹에 연결된 다른 기기들이 웹 서버의 데이터를 주고받을 수 있도록 한다.

소프트웨어 측면에서, 웹 서버는 기본적으로 웹 사용자가 어떻게 호스트 파일들에 접근하는지를 관리한다. 이 문서에서 웹 서버는 HTTP 서버로 국한한다. HTTP 서버는 URL과 HTTP의 소프트웨어의 일부이다. 

가장 기초적인 단계에서, 브라우저가 웹 서버에서 불려진 파일을 필요로 할 때, 브라우저는 HTTP를 통해 파일을 요청한다. 요청이 올바른 웹 서버(하드웨어)에 도달하면 HTTP서버, 즉 소프트웨어는 요청된 문서를 HTTP를 이용해 전달해준다.


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/5313c85c-1aa3-49cd-b383-82732882d5af)


웹 사이트의 공개를 위해서는 정적 웹 서버, 혹은 동적 웹 서버가 필요하다.
**정적 웹 서버**, 스택은 HTTP서버(소프트웨어)가 있는 컴퓨터(하드웨어)로 구성되어 있다. 서버가 호출된 파일을 클라이언트의 브라우저에 전송하기 때문에 정적 웹 서버라고 부른다.

**동적 웹 서버**는 정적 웹 서버, 그리고 애플리케이션 서버와 데이터베이스로 구성되어 있다. 애플리케이션 서버가 HTTP서버를 통해 클라이언트의 브라우저에게 불려진 파일들을 전송하기 전에 그 파일들을 업데이트하기 때문에 동적 웹 서버라고 부른다.

---

웹에 연결된 컴퓨터는 **클라이언트**와 **서버**라고 부르며,

클라이언트는 일반적인 웹 사용자의 인터넷이 연결된 장치들과 이런 장치들에서 이용가능한 웹, 서버에 접근하는 소프트웨어를 말한다.

서버는 클라이언트가 접근할 수 있는 웹페이지, 사이트, 또는 앱을 저장하는 컴퓨터이다. 서버는 클라이언트가 접근 요청을 보내면 클라이언트의 장치로 웹 브라우저에서 보여지기 위한 웹페이지의 사본이 다운로드된다.


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/47e8f268-6bef-4780-b73e-2bdb70f22bc4)


즉, 웹은 **클라이언트가 서버에게 접근을 요청하면 서버가 클라이언트에게 응답하는 방식으로 구동**한다고 볼 수 있다.


---

# 웹의 역사


---

# WiFi와 Web Server 활용


ESP32 Wi-Fi 네트워크 또는 인터넷에 연결한 다음, ESP32에서 웹 서버를 실행하여 Client에게 웹 페이지를 제공할 수 있다.

## ESP32의 Wi-fi API 제공 기능

1. Station 모드(STA 모드 또는 Wi-Fi Client 모드): 기존의 Wi-Fi 네트워크에 Client로서 연결

2. AP 모드(소프트-AP 모드 또는 액세스 포인트 모드): 다른 장치들이 ESP32의 Wi-Fi 네트워크에 연결되어 통신

3. 보안 모드: WPA2 및 WPA3와 같은 다양한 보안 모드를 지원

4. 액세스 포인트 스캔: 주변 네트워크에 대한 정보(SSID, 신호 강도, 보안 설정 등)를 수집

---

## 코드

```C

#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "iptime";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "T5tang2b8-";     // Wi-Fi의 비밀번호를 입력합니다.

const char index_html[] PROGMEM = R"rawliteral(
    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="UTF-8">
        <title>Hello from ESP32!</title>
      </head>
    <body>
      <p style="font-size:30px; font-style:italic; color:#FF0000; font-family:Serif;">Hello from ESP32!</p>
    </body>
    </html>
)rawliteral";

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/html", index_html);   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.


  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}

```

기존 5-1 에서의 단순히 표준 문장을 웹 상에 출력하는 코드에서, const char형식의 index_html을 선언해서 html 형식의 코드를 작성해서 출력되는 문장의 크기, 폰트, 색깔, 스타일을 변경했다.

``` <p style="font-size:30px; font-style:italic; color:#FF0000; font-family:Serif;">Hello from ESP32!</p>```



![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/9588d896-fff0-4f24-b6db-0e0afec4862c)


---

# 후기

나는 웹 프로그래밍을 공부해 본 적이 없지만, 이번 실습으로 html형식에 대해 약간이나마 알아갈 수 있었다. 기본적으로 WIfi 라이브러리와 WebServer 라이브러리를 포함하며 상수형 문자열로 2G대역의 Wifi의 아이디와 암호를 입력하면 그 ip 주소에 요청한 내용이 호출되는 것이 정말 신기했다. 이것을 응용하면 여러 다른 실습들을 유기적으로 할 수 있을 것 같아 기대가 된다.