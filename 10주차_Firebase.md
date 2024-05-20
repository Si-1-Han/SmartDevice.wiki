# 목차

+ Firebase
+ Firebase 프로젝트 만들기
+ Firebase 라이브러리 설치하기
+ 내부 LED 점등
+ 빛 감지 센서
+ 빛 센서값 데이터 로깅
+ 빛 센서의 변화량을 실시간으로 표시해 주는 앱
+ Firebase 웹 앱 호스팅

---

# Firebase 란?

![1-4-1](https://github.com/Si-1-Han/SmartDevice/assets/80450515/eb043ef2-2867-411e-a0cd-5a339ebb42fc)

Firebase는 구글의 모바일 앱 개발 플랫폼이다. 여기에는 엔드투엔드 개발 환경, 앱 개발 시간 단축, 확장 가능한 인프라가 포함된다. Firebase는 웹 및 모바일 애플리케이션 구축을 위한 백엔드 플랫폼이다.

[원래 채팅 도구](https://en.wikipedia.org/wiki/Firebase)는 Google이 2014년에 인수하기 전에 인증 및 호스팅을 통해 실시간 데이터베이스가 되었습니다. Google이 Twitter에서 Fabric을 인수하기 전에 클라우드 메시징, 서버리스 컴퓨팅, 광고 및 분석으로 확장되어 Cloud Firestore를 출시하여 이러한 기술을 "서비스형 백엔드"(BaaS) 오퍼링에 통합했다. Firebase는 Apple, Android, JavaScript, C++ 등을 위한 SDK를 제공하여 프론트엔드 개발에 집중하면서 백엔드에서 인프라를 쉽게 확장할 수 있는 플랫폼이다.

Firebase는 전통적인 방법론보다 개발자에게 세 가지 주요 이점을 제공한다.

* **보다 간편한 애플리케이션 구축**
* **보다 간편한 애플리케이션 릴리스 및 모니터링**
* **사용자 참여 및 애플리케이션 프로모션을 쉽게 추적**

이 플랫폼에 의존하는 개발자는 직접 개발해야 하는 서비스에 액세스할 수 있으며 이를 통해 강력한 애플리케이션 경험을 제공하는 데 집중할 수 있다.

---

## Firebase의 핵심 기능

Firebase의 핵심 기능에는 데이터베이스 관리, 파일 스토리지, 클라우드 코드, 분석, 확장 가능한 호스팅 및 머신 러닝이 포함된다. 클라우드 호스팅 서비스이므로 개발자는 백엔드 코딩 없이 거의 전적으로 온디맨드 확장을 수행할 수 있다.

Firebase는 Google Cloud에 기반한 NoSQL 실시간 데이터베이스를 사용한다. 위에 나열된 이러한 서비스는 클라우드에서 호스팅되며, 많은 서비스가 앱이 직접 액세스할 수 있는 백엔드 기술에 의존한다. API 끝점 및 미들웨어가 데이터베이스를 질의할 필요가 없으므로 구별이 중요한다. 대신 Firebase 콘솔은 관리 액세스를 제공하며 개발자는 프론트엔드의 애플리케이션 개발에 중점을 둔다.


Firebase는 개발자가 네이티브 모바일 애플리케이션과 달리 일반적으로 크로스 플랫폼으로 알려진 iOS, Android 및 Web용 애플리케이션을 구축할 수 있도록 지원한다. 개발자는 React Native, Flutter 및 JavaScript와 같은 인기 있는 모바일 언어용 SDK를 사용하여 iOS 및 Android 장치에서 한 번 실행된 니어 네이티브 모바일 애플리케이션을 구축한다. 웹 지향적이지만 모바일 장치에서도 렌더링되지만 플랫폼 간 개발 SDK의 모든 기능이 아닌 PWA(Progressive Web Applications)와 이와 대조된다.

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

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/41ed14c7-4e77-4512-8b0b-94d18845cf97)

앱 닉네임은 Light-Sensor-Web-App 로 설정한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/555d405b-07dd-4dfe-85bb-13b5e1463f11)

**<script> 태그 사용**을 체크하고 우측 하단의 클립보드로 복사 버튼을 눌러 스크립트를 복사해 놓는다. 이 스크립트는 html파일 작성시에 사용된다.

---

## 코드

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "AIzaSyDHkqJKPH2Bdd23cA65TVSJvoREmomBJ_U",
        authDomain: "esp32-light-sensor-1dba9.firebaseapp.com",
        databaseURL: "https://esp32-light-sensor-1dba9-default-rtdb.firebaseio.com/",
        projectId: "esp32-light-sensor-1dba9",
        storageBucket: "esp32-light-sensor-1dba9.appspot.com",
        messagingSenderId: "833883897042",
        appId: "1:833883897042:web:656e64c1bd6390bf13810b"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```

**<script>**부분을 위에서 앱 등록 시 복사한 스크립트의 내용에 맞게 변경해주면 된다.

---

## 실습결과

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/7e7e0337-00c4-4e4d-8cb7-d6b69a8884d5)

index.html 파일을 열어 보면, json파일 형식으로 출력되던 값이 시각적으로 변환되는 것을 확인할 수 있다.

---

# Firebase 웹 앱 호스팅

## Firebase CLI 설치하기

https://firebase.google.com/docs/cli?hl=ko 에서 cli 실행 파일을 다운로드 받을 수 있다. C:// 드라이브의 영문 폴더에 다운로드 받아야 한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/e19953b0-a390-4400-8eb5-a3a729f526cf)

**Windows용 Firebase CLI 바이너리**를 클릭하여 다운로드 받는다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/21a91150-c65c-4e45-abf3-6ada8773fdf5)

**추가 정보**를 클릭한 뒤 **실행** 버튼을 눌러 앱을 시작한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/6c29d4b1-5cdd-4c6e-8a79-fa8a9fb2688b)

Allow Firebase to collect CLI and Emulator Suite usage and error reporting information? 라는 질문에 y를 눌러 대답해주면 로그인 창으로 이동한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/ba05ff61-574b-47bb-94c7-194351f6a7a0)

브라우저 창에서 로그인을 완료하면 위와 같은 창이 뜨면서 Firebase 프롬프트가 활성화된다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/cddfab8e-8e46-4bcc-8434-ec2c190fc73d)

cd 를 입력하면 현재 폴더를 확인하거나 지정한 폴더로 이동 가능하다.

d: 를 입력하여 d:\ 드라이브로 이동한 뒤 미리 d:\ 드라이브에 만들어 둔 project 파일로 이동하여 mkdir project를 입력하면 해당 폴더에 project폴더를 만들 수 있다.

firebase projects:list 명령어를 실행하면 Firebase 프로젝트 리스트를 확인 할 수 있다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/4d43e816-9dfb-4276-986a-b2ebd7bcf68b)

firebase init 명령어를 입력하고, **Are you ready to proceed? ** 라는 질문에 y로 대답해주게 되면 6개의 인스턴스가 출력된다.

그 중에서 ( )Hosting: Configure files for Firebase Hosting and (optionally) set up GitHub Action deploys

이 인스턴스에 화살표 키를 눌러 이동한 뒤 스페이스를 눌러 체크하고 엔터를 누르면 다음과 같은 창이 뜬다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/b28b98de-ec69-4cbf-8016-46e85267f717)

여기서 **Use an existing project**를 선택한다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/8d79ce26-d68e-451f-a4bc-216ace2e4dd5)

화살표 키로 **ESP32-LIGHT-SENSOR**를 선택 후 엔터를 누른다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/0dd1a993-77ac-435b-8958-dbdded832472)

이후의 추가적인 질문 3개는 엔터를 3번 눌러 주면 기본값으로 설정되고 초기화가 완료된다.

이전 실습에서 작성했던 index.html을 해당 프로젝트의 폴더로 복사해주면 끝이다.

---

## Firebase 프로젝트에 배포하기

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/f7854c2f-b93a-4be8-b528-db227e8021c4)

**firebase deploy** 명령어를 입력해주면 웹 앱 호스팅이 시작된다.

Hosting URL에 적혀 있는 주소를 입력하고 들어가면 정상적으로 호스팅되고 있다는 것을 확인할 수 있다.

![image](https://github.com/Si-1-Han/SmartDevice/assets/80450515/18652bbf-5d8d-4314-a435-a12deb87e753)


