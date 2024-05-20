# 목차

+ Firebase
+ Firebase 프로젝트 만들기
+ Firebase 라이브러리 설치하기
+ 내부 LED 점등
+ 빛 감지 센서
+ 빛 센서값 데이터 로깅
+
+

---

# Firebase



---

# Firebase 프로젝트 만들기

https://console.firebase.google.com/u/0/?hl=ko 에 들어간 후 로그인 하고, **프로젝트 만들기** 를 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/acab6925-2392-4370-952c-4d444b695f35)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/0268c789-89cf-4b53-bf71-01dd348d48b7)

프로젝트명을 설정하고 **계속** 버튼을 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/5df03abb-272a-419b-bc1c-1b8f0f59e38e)

Google 애널리틱스 사용 설정은 꺼둔다.

프로젝트 생성을 완료한 후, 좌측 바의 **빌드**를 누르고, 펼쳐진 메뉴들 중 **Realtime Database**를 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/007e86aa-5d59-42db-a82e-2fcdd79a7931)

**데이터베이스 만들기** 를 클릭하고 들어가면 데이터베이스 기본 설정을 해야 하는데, 실시간 데이터베이스 위치는 무시하고 보안 규칙의 **테스트 모드에서 시작**을 설정한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/e15f2b06-a901-465c-b139-759a2e7fa3fa)

데이터베이스가 만들어졌다! 하지만, 그 내부는 공백 상태이므로, 기본적인 규칙들을 설정할 필요가 있다.

우선, 해당 데이터베이스의 URL을 복사해 두고, 규칙을 설정한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/07a7f972-3f98-4c75-b1b5-31f6fa4fb9c5)

위와 같은 간략한 코드를 입력한 후, **게시**를 누르면 새로운 규칙을 게시 가능하다.

그럼 이전과 같이 좌측 바에서 **빌드**를 찾고, **Authentication**섹션에 들어간 후 **시작하기**를 클릭한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/35a2dc6d-e9f9-4e7d-9517-6468a208f2f7)



![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/ac472e9d-8212-4ba8-a2fb-cbed884fa8f6)

**익명** 방식을 선택하고, 사용 설정을 체크하면 된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/02cdeae5-1089-460b-9d20-a60c6699aa52)

좌측 상단의 톱니바퀴를 클릭해 주고, **프로젝트 설정**에 들어간다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/d6f00137-b49b-4900-9b0f-4e746a27002c)

**웹 API 키**를 복사해 두면 모든 준비는 끝났다고 볼 수 있다.

---

# Firebase 라이브러리 설치

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f3ad1aee-27a1-4142-8166-eace85442001)

4.3.10 버전을 설치하는 것에 유의한다.

---

# Firebase를 활용한 내부 LED 점등

## 코드

```C
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-e6425-default-rtdb.firebaseio.com/" // 데이터베이스 경로를 입력한다.
#define FIREBASE_AUTH "AIzaSyClvclZt4U3OiJG9eKRECUfWRFQyVkEi8k" // 웹 API 키를 입력한다.
#define WIFI_SSID "iptime"
#define WIFI_PASSWORD "T5tang2b8-"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

---

## 실습결과

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/b1d82376-9cbb-4c4a-9959-1becf33f4ea6)

ledState:0 일때 ESP32의 내부 LED에는 변화가 없다.

![1](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f3c1a1df-3889-4a65-a0a6-eb1c8f75c75f)

ledState:1 로 바꾸면 시리얼 모니터에서 그 값을 받아 1을 출력하고 내부 LED를 점등한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/8f87504d-711a-418d-ac87-7242b126cec1)

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/3b24df29-3898-43e2-897d-da223ca3f4f2)

![2](https://github.com/Si-1-Han/SmartDevice/assets/80450515/88fb012e-1f46-4e05-b87b-f2858d524453)

---

# 빛 감지 센서값 읽기

## 회로 구성

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/36ea4025-57f9-4467-9cec-3f7b7b87c59d)

**ESP32 실드 -> 빛 감지 센서**

**S : D34 -> S**

**V -> V**

**G -> G**

로 연결한다.

---

## 코드

```C
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

---

## 실습결과

https://github.com/Si-1-Han/SmartDevice/assets/80450515/b61ab34c-0e8a-4c9b-8ab3-970bb0a85ea8

실습결과 빛 감지 센서가 빛에 반응하여 시리얼 모니터에 이를 수치로 변환하여 출력해 주는 것을 확인할 수 있었다.

---

# 빛 센서값 데이터 로깅

이전에 만들었던 ESP32-LED 처럼 새로운 프로젝트를 만들고, 프로젝트명을 **ESP32-LIGHT-SENSOR** 로 설정한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/b5f4172d-5db3-4616-981b-834939d338c3)

기타 설정들을 모두 같게 만들면 된다.

---

## 회로 구성

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/36ea4025-57f9-4467-9cec-3f7b7b87c59d)

**ESP32 실드 -> 빛 감지 센서**

**S : D34 -> S**

**V -> V**

**G -> G**

로 연결한다.

---

## 코드

```C
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-light-sensor-1dba9-default-rtdb.firebaseio.com/"  //Firebase URL을 입력한다.
#define FIREBASE_AUTH "AIzaSyDHkqJKPH2Bdd23cA65TVSJvoREmomBJ_U"  // 웹 API 키를 입력한다.
#define WIFI_SSID "iptime"
#define WIFI_PASSWORD "T5tang2b8-"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

---

## 실습결과

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/01e36d23-b6ce-4356-9432-7ed61a556b8d)

20초마다 Realtime Database의 **room1**에 새로운 노드가 생기는데, 이는 timestamp마다 받아온 빛의 양의 수치를 저장한 json 형식의 데이터이다.

---

# Firebase를 활용한 '빛 센서의 변화량을 실시간으로 표시해 주는 앱' 만들기


## 앱 등록하기

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/64235c3a-4ccd-4910-a871-0fc4a2c318ec)

위에서 실습했던 **ESP32-LIGHT-SENSOR** 프로젝트의 메인 화면에 있는 웹 아이콘 **</>**를 클릭한다.


