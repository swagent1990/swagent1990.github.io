# 김승연 개발자 포트폴리오

## 이력 정보

| 구분 | 내용 |
|---|---|
| 이름 | 김승연 · 1990년생 |
| 총 경력 | 9년 9개월 · 2017.01 — 현재 |
| 현재 업무 | 스마트홈 월패드 Android 애플리케이션 개발 |
| 주요 직무 | Android · Backend · Full-Stack · IoT/장비 연동 |
| 주요 경험 | 스마트홈 · 공공기관 · 버스 교통정보 · AI 채용추천 · 제조 ERP · 커머스 자동화 |
| 주요 기술 | Kotlin · Java/Spring · Django · PHP/Laravel · C# · AWS · MQTT · SIP · RS-485/232 |
| 학력·교육 | 경복고등학교 졸업 · 안드로이드 앱 개발 NCS 과정 이수 |
| 근무 지역 | 서울 |
| 지원 형태 | 정규직 · 계약직 · 프리랜서 |
| 이메일 | [sw.agent.1990@gmail.com](mailto:sw.agent.1990@gmail.com) |

> 앱 화면만 구현하는 데 그치지 않고 API, 데이터, 통신 프로토콜과 현장 장비까지 연결하며 장애 원인을 끝까지 추적하는 개발자입니다.

[포트폴리오 웹사이트](https://swagent1990.github.io/) · [경력서 PDF](./Kim-Seungyeon-Resume.pdf)

## 핵심 역량

- **Android:** Kotlin, Coroutines, Flow, Hilt, Room, DataStore, Retrofit, OkHttp
- **Backend:** Java/Spring, 전자정부프레임워크, Django, PHP/Laravel, REST API
- **IoT·통신:** MQTT, SIP, WebRTC, TCP Socket, RS-485, RS-232, GPIO, BLE
- **데이터·인프라:** PostgreSQL, MySQL, Oracle, Redis, AWS, Docker
- **현장 대응:** ADB, Logcat, 패킷 분석, 통신·인증·오디오 장애 진단

## 대표 프로젝트

### 1. 스마트홈 월패드 통합 제어 시스템

<img src="assets/previews/wallpad.gif" width="560" alt="스마트홈 월패드 실제 구동 화면">

- Kotlin/Android 기반 월패드 애플리케이션 개발
- 조명·난방·환기·에어컨·가스·커튼·도어락 등 세대 기기 제어
- SIP 영상통화, MQTT 이벤트, REST API, TLS/mTLS 및 장애 복구
- 음성 인식 → 명령 해석 → 기존 기기 제어 → 음성 응답 흐름 연동
- RS-485, GPIO, BLE 및 JNI/C++ 네이티브 통신 모듈 연동

[전체 구동 영상](./assets/videos/wallpad.mp4)

### 2. 경기도농수산진흥원 농산물 재배 현황 조사

<p>
  <img src="assets/previews/agri.gif" width="340" alt="농산물 조사 앱 구동 화면">
  <img src="assets/images/agri-tablet.webp" width="340" alt="현장 태블릿 조사 화면">
</p>

<p>
  <img src="assets/images/agri-splash.png" width="210" alt="농산물 조사 앱 시작 화면">
  <img src="assets/images/agri-admin.webp" width="470" alt="농산물 조사 관리자 화면">
</p>

- 현장 태블릿 조사 앱과 PC 관리자 시스템 개발
- 지도 기반 필지 확인, 사진·위치 기록과 조사 데이터 관리
- 통신 불안정 환경을 고려한 오프라인 저장 및 서버 동기화

[실제 앱 영상](./assets/videos/agri-survey.mp4)

### 3. 안동시·예천 버스 교통정보 시스템

<img src="assets/previews/andong.gif" width="640" alt="안동시 버스 교통정보 장비 연동 영상">

- 안동·예천 버스 190대의 티머니, GNSS와 모뎀 통신 연동
- 차량용 승객안내단말기 및 정류장 버스정보안내단말기 개발
- PCB 제어, 사운드 출력과 다국어 TTS 적용
- Kotlin/Android, C#, FTP, RS-232 및 유선 통신 적용

| 차량용 승객안내단말기 | 정류장 안내단말기(BIT) | 버스정보시스템(BIS) 연계 |
|---|---|---|
| [![차량용 안내기](https://img.youtube.com/vi/LVnrprXDh2w/hqdefault.jpg)](https://youtu.be/LVnrprXDh2w) | [![정류장 BIT](https://img.youtube.com/vi/nXhUuBQJ_f0/hqdefault.jpg)](https://youtu.be/nXhUuBQJ_f0) | [![BIS 연계](https://img.youtube.com/vi/0UD1BDS6aTU/hqdefault.jpg)](https://youtu.be/0UD1BDS6aTU) |

### 4. 쇼피파이 운영 자동화

<p>
  <img src="assets/images/jhshopi-dashboard.png" width="510" alt="쇼피파이 통합 운영 대시보드">
  <img src="assets/images/jhshopi-architecture.png" width="510" alt="쇼피파이 운영 자동화 구성도">
</p>

- Django, Celery, PostgreSQL, Redis, AWS 기반 운영 자동화
- 다중 스토어 상품·재고·가격·주문 통합 및 대량 작업 처리
- 실시간 작업 상태와 운영 지표 관제

[시스템 구동 영상](./assets/videos/jhshopi.mp4)

## 주요 경력

| 기간 | 담당 업무 |
|---|---|
| 2026.03 — 현재 | 스마트홈 월패드 Android, 영상통화, 기기 제어, 음성 AI 및 통신 연동 |
| 2025.07 — 2025.12 | AI 채용추천 신규 개발 및 경기도일자리재단 잡아바 운영 |
| 2025.01 — 2025.06 | PCB 장비 오류검출 ERP, PHP·결제·앱 개발 |
| 2023.11 — 2025.01 | 행정·교육·문화·교통 분야 공공기관 Java/Spring 시스템 개발 |
| 2023.02 — 2023.11 | 안동·예천 버스 승객안내기, BIS/BIT 및 현장 장비 연동 |
| 2021.05 — 2023.02 | 플랫폼, 키오스크, 대학, 커머스 및 모바일 앱 개발 |
| 2017.01 — 2021.05 | 홈페이지, 여행 플랫폼, Android 앱과 IoT 장비 연동 개발 |

## 기술 스택

`Kotlin` `Java` `Spring` `Django` `PHP` `Laravel` `C#` `JavaScript` `React` `Vue` `PostgreSQL` `MySQL` `Oracle` `Redis` `AWS` `Docker` `MQTT` `SIP` `WebSocket` `RS-485` `RS-232` `GPIO` `BLE`

> 공개 가능한 화면과 업무 범위만 기재했습니다. 계정, 내부 서버 주소, 인증정보와 고객 개인정보는 제외했습니다.
