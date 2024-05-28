# 목차

+ AWS
+ NTP
+ 아두이노 클라우드 활용
+ OLED 디스플레이 문자 출력
+ NTP 정보를 활용한 디지털 시계 구현

---

# AWS


---

# NTP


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

## 대시보드 설정하기


