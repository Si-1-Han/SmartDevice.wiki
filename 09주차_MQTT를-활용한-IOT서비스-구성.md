# 목차

+ MQTT와 압전소자
+ HTTP와 MQTT의 차이점
+ 초음파 센서 거리 측정
+ 초음파센서값 Publish
+ 능동 부저 제어
+ 능동 부저 Subscriber
+ 후기

---

# MQTT

MQTT는 머신 대 머신 통신에 사용되는 표준 기반 메시징 프로토콜 또는 규칙 세트이다. 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스는 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신해야 한다. 이러한 IoT 디바이스는 MQTT를 데이터 전송에 사용하는데, 구현이 쉽고 IoT 데이터를 효율적으로 전달할 수 있기 때문이다. MQTT는 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메시징을 지원한다.

## MQTT 프로토콜의 장점

**가볍고 효율적임**

MQTT를 IoT 디바이스에 구현할 때는 최소한의 리소스가 필요하다. 따라서 작은 마이크로컨트롤러에도 사용될 수 있다. 예를 들어 가장 작은 MQTT 제어 메시지는 데이터 2바이트만큼 작다. MQTT 메시지 헤더도 작기 때문에 네트워크 대역폭을 최적화할 수 있다.

**확장성**

MQTT 구현에는 최소량의 코드가 필요하며 작업 시 아주 작은 전력만 소비된다. 이 프로토콜은 또한 많은 수의 IoT 디바이스와의 통신을 지원하기 위한 기본적인 기능을 갖추고 있다. 따라서 MQTT 프로토콜을 구현하여 수백만 개의 디바이스에 연결할 수 있다.

**신뢰성**

많은 IoT 디바이스는 대역폭은 낮고 지연 시간은 긴 신뢰할 수 없는 셀룰러 네트워크를 통해 연결한다. MQTT에는 IoT 디바이스에서 클라우드에 다시 연결하는 데 소요되는 시간을 줄여주는 기능이 기본적으로 탑재되어 있다. 또한 최대 1회(0), 최소 1회(1) 및 정확히 1회(2)라는 3가지 서비스 품질 수준을 정의하여 IoT 사용 사례에 필요한 신뢰성을 보장한다.

**보안**

개발자는 MQTT를 사용하면 메시지를 손쉽게 암호화하고 OAuth, TLS1.3, 고객 관리형 인증서 및 기타 최신 인증 프로토콜을 사용하여 디바이스와 사용자를 인증할 수 있다.

**우수한 지원**

Python과 같은 다수의 언어가 MQTT 프로토콜 구현을 광범위하게 지원한다. 따라서 개발자는 모든 유형의 애플리케이션에서 최소한의 코드 작업으로 빠르게 이 프로토콜을 구현할 수 있다.


# 압전소자

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/16c115c3-2806-46fe-a3c4-05852f3c89b3)


피에조전기소자라고도 한다. 수정, 전기석, 로셸염 등이 일찍부터 압전소자로서 이용되었으며, 근래에 개발된 타이타늄산바륨, 인산이수소암모늄, 타타르산에틸렌다이아민 등의 인공결정도 압전성이 뛰어나다.

압전기란 어떤 종류의 결정판에 일정한 방향에서 압력을 가하면 판의 양면에 외력에 비례하는 양·음의 전하가 나타나는 현상인데 1880년 프랑스의 자크 퀴리와 피에르 퀴리 형제가 처음 발견하였다. 이후 한 장의 결정판에 나타나는 압전기는 미약하지만 금속박을 삽입하면서 여러 장을 겹칠 경우 그 양이 크게 증대된다는 것이 알려졌다.

또 결정판에는 고유의 진동이 있고 탄성진동과 전기진동이 일치하면 압전기와 결합되어 더욱 강한 진동이 일어난다는 사실도 발견되었다. 그리고 이들 현상을 이용하는 여러 가지 발명이 뒤따랐다.

이에 따라 마이크로폰이나 전축의 픽업에는 로셸염, 전화기나 라디오의 스피커, 초음파 탐지기, 수정시계의 진동자, 방송기기, 원거리 통신회로 등에는 수정과 타이타늄산바륨 등이 압전소자로서 많이 사용되고 있다.

---

# HTTP와 MQTT의 차이점


![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/1828bd23-d90a-451c-8dcf-62a592ba5962)


기본적으로 HTTP와 MQTT 프로토콜은 같은 계층인 응용 계층에 속해 있다. 하지만, HTTP는 WWW상에서 정보를 주고받을 수 있는 프로토콜로 TCP, UDP를 사용하며 80번 포트를 사용하는데 반하여, MQTT는 TCP/IP 프로토콜 위에서 동작하며 "작은 코드 공간"이 필요하거나 네트워크 대역폭이 제한되는 원격 위치와의 연결을 위해 설계되어 있다. ISO 표준 발행-구독 기반의 메시징 프로토콜인 MQTT는 메시지 브로커가 필요하다. 메시지 브로커는 송신자의 메시지 프로토콜 형식으로부터의 메시지를 수신자의 메시지 프로토콜 형식으로 변환하는 중간 컴퓨터 프로그램 모듈이다. 메시지 브로커들은 응용 소프트웨어가 이전에 정의해둔 메시지를 교환할 수 있는 전기통신의 요소 또는 컴퓨터 네트워크이다.

---

# 초음파 센서 거리 측정 실습

## 회로 구성하기

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/4d9fa9be-fc39-4892-878c-30111be57d93)

초음파 센서에서 ESP32 보드에 연결할때,

Trig -> S : D12, Echo -> S : D14, Vcc -> 5V, Gnd -> G : D27에 연결한다.

## 코드

```C
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

## 실행 결과

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/705560b8-7368-4de2-9c74-8d6609e76d8d)

위와 같이 물체가 초음파 센서에서 떨어진 거리를 1초 간격으로 표시해 주는 것을 확인 가능하다.


---

# 초음파 센서값 Publish 실습

회로는 위의 실습과 동일한 것을 사용한다.

## 코드

```C
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "iptime";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "T5tang2b8-";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```

## 라이브러리 설치

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/0ce14227-f011-4ec4-bdf2-c04f2f506524)

위와 같이 PubSubClient를 검색하고 맨 위에 있는 라이브러리를 다운로드한다.

## IoT MQTT Panel

Play 스토어에서 다운로드 가능한 MQTT프로토콜 실습용 어플리케이션이다.

![KakaoTalk_20240514_185903412](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f9b4cedb-f373-4193-bc7e-ca745f4ff745)

앱에 들어가서 Add Connection을 눌러 주면 여러 가지 변수들을 설정 가능한데, Connection name을 겹치지 않게 설정해주고 Broker Web을 test.mosquitto.org로 설정해 준 뒤, Add Dashboard에서 새로운 이름을 설정한다.

![2](https://github.com/Si-1-Han/SmartDevice/assets/80450515/babfb104-9e75-4c13-a942-fb42c1db1859)


![2 5](https://github.com/Si-1-Han/SmartDevice/assets/80450515/c7603ecd-fc2a-4075-bdfd-389e5add23e9)


![3](https://github.com/Si-1-Han/SmartDevice/assets/80450515/7f96f44d-bdb5-4fe5-862f-64b98846a74b)

**Select panel type to add**에서 **Text Log**를 선택한다면 초음파 센서에서 감지한 값을 Text Log 형식으로 출력 가능하다.

## 실행 결과


https://github.com/Si-1-Han/SmartDevice/assets/80450515/15139ade-75f1-495d-bdff-e0979ee8496b

위와 같이 감지하는 거리가 달라질 때 마다 지속적으로 값이 변화하는 것을 확인할 수 있다.

---

# 능동 부저 제어 실습

## 회로

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a56cb3e2-ca96-404e-95f4-2158f679c675)

부저에서 ESP32보드로 연결할 때는 

S -> S : D2

V -> V

G -> G 

순서로 시행한다.

## 코드

```C
const int buzzerPin = 2; //led 핀 번호 설정
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

## 실행 결과

https://github.com/Si-1-Han/SmartDevice/assets/80450515/d37adc99-a63e-4d7e-8f4d-f172e1886fa1


---

# 능동 부저 Subscriber

위에서 사용했던 IoT MQTT Panel을 사용하여 유사한 실습을 진행할 것이다.

![1](https://github.com/Si-1-Han/SmartDevice/assets/80450515/98976859-b1dc-4827-b38d-a0684ca2a058)

앞서 진행했던 실습에서 사용한 Connections에 들어가면 위와 같은 화면이 뜰 것인데, 우측 상단의 점 3개를 누르면 **Add a new dashboard**가 보일 것이다.

![4](https://github.com/Si-1-Han/SmartDevice/assets/80450515/d0689978-389f-475a-b7b6-7b8bca85b424)

그것을 클릭하고 들어간 후 이름을 '부저'로 설정하고 생성하면 부저 dashboard가 생성된다.

![3](https://github.com/Si-1-Han/SmartDevice/assets/80450515/6abfeba2-4c04-45a2-a23e-51936ae8e3e4)

ADD PANEL을 클릭한 후, Panel name에는 부저 토글, Topic에는 **user1/esp32/buzzer**, Payload on에는 1, Payload off에는 0을 각각 입력한 후 하단의 Retain 체크박스를 체크한 후 새로운 패널을 생성한다.

![2](https://github.com/Si-1-Han/SmartDevice/assets/80450515/16b49ff9-6a71-4492-b42b-34711ba081f1)

![5](https://github.com/Si-1-Han/SmartDevice/assets/80450515/4cde5961-1fc3-419b-adf4-9323cc88b218)

그러면 위와 같은 새로운 부저 토글이 생성된다.

## 회로

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/a56cb3e2-ca96-404e-95f4-2158f679c675)

부저에서 ESP32보드로 연결할 때는 

S -> S : D2

V -> V

G -> G 

순서로 시행한다.

## 코드

```C
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "iptime";
const char* password = "T5tang2b8-";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

## 실행 결과

https://github.com/Si-1-Han/SmartDevice/assets/80450515/e2d986f8-92e2-45d6-a8f8-6cdc6209e775

부저 토글을 눌러서 0, 1이 입력될 때마다 ESP32 보드에서 소리가 출력되며 내부 LED가 점등되는 것을 확인할 수 있다.

---
# 후기
이전에는 Wi-Fi를 활용한 웹서버 실습으로 단순히 서버를 통한 입출력 실습을 해 보았다면, 이번 실습에서는 직접 초음파 센서와 부저같은 직접적인 장치들로 구성된 회로를 이용하여 강의 제목인 '스마트 디바이스 실습'에 걸맞는 IOT 기기의 단편을 볼 수 있었다. 저번에 안내해주신 선배님들의 작품들이 어떻게 구성되었는지 약간이나마 이해할 수 있는 실습이었다.