# 김승연 개발자 포트폴리오

> **Android · Backend · IoT 개발자 / 총 경력 9년 9개월**

## 이력 정보

- **이름:** 김승연 · 1990년생
- **현재 업무:** 스마트홈 월패드 Android 애플리케이션 개발
- **경력:** 2017.01 — 현재
- **주요 직무:** Android · Backend · Full-Stack · IoT/장비 연동
- **주요 분야:** 스마트홈 · 공공기관 · 교통정보 · AI 채용추천 · 제조 ERP · 커머스
- **학력·교육:** 경복고등학교 졸업 · 안드로이드 앱 개발 NCS 과정 이수
- **근무 지역:** 서울
- **연락처:** [010-8072-7500](tel:+821080727500)
- **지원 형태:** 정규직 · 계약직 · 프리랜서
- **이메일:** [sw.agent.1990@gmail.com](mailto:sw.agent.1990@gmail.com)

**앱 화면만 구현하는 데 그치지 않고 API, 데이터, 통신 프로토콜과 현장 장비까지 연결하며 장애 원인을 끝까지 추적하는 개발자입니다.**

[포트폴리오 웹사이트](https://swagent1990.github.io/) · [경력서 PDF](./Kim-Seungyeon-Resume.pdf)

---

## 핵심 기술

- **Android:** Kotlin, Coroutines, Flow, Hilt, Room, DataStore, Retrofit, OkHttp
- **Backend:** Java/Spring, 전자정부프레임워크, Django, PHP/Laravel, REST API
- **IoT·통신:** MQTT, SIP, WebRTC, TCP Socket, RS-485, RS-232, GPIO, BLE
- **데이터·인프라:** PostgreSQL, MySQL, Oracle, Redis, AWS, Docker
- **현장 대응:** ADB, Logcat, 패킷 분석, 통신·인증·오디오 장애 진단

---

## 1. 스마트홈 월패드 통합 제어 시스템

![스마트홈 월패드 실제 구동 화면](assets/previews/wallpad.gif)

![스마트홈 월패드 실기기 화면](assets/images/wallpad.jpeg)

### 수행 업무

- Kotlin/Android 기반 월패드 애플리케이션 개발
- 조명, 난방, 환기, 에어컨, 가스, 커튼, 루버, 도어락과 엘리베이터 제어
- 현관 카메라 영상 표시와 공동현관·관리사무소·경비실 SIP 통화 구현
- MQTT 실시간 이벤트 및 REST API 기반 인증·설정·생활정보 처리
- 호출어 감지 → 음성 인식 → 명령 해석 → 기기 제어 → 음성 응답 연동
- 통신 재연결, 토큰 갱신, 인증서 교체와 장애 복구 처리
- ADB, Logcat과 패킷 분석을 통한 현장 통신·인증·오디오 장애 진단

### 사용 기술

**Kotlin · Android · Coroutines · Flow · Hilt · Room · DataStore · Retrofit · OkHttp · MQTT · SIP · TLS/mTLS · JNI/C++ · RS-485 · GPIO · BLE**

▶ [월패드 전체 구동 영상 보기](./assets/videos/wallpad.mp4)

### 주요 기능별 구현 영상

| 기능 | 구현 내용 | 영상 |
|---|---|---|
| 조명 통합 제어 | 공간별 조명 조회, 개별·전체 제어 및 상태 동기화 | [재생](./assets/videos/wallpad-features/lighting-control.mp4) |
| 난방 제어 | 방별 난방 조회, 희망 온도 설정과 전체 제어 | [재생](./assets/videos/wallpad-features/heating-control.mp4) |
| 환기 제어 | 운전·정지, 모드·풍량 변경과 장치 상태 반영 | [재생](./assets/videos/wallpad-features/ventilation-control.mp4) |
| 가스 밸브 | 현재 상태 조회와 안전 차단 명령 처리 | [재생](./assets/videos/wallpad-features/gas-valve.mp4) |
| 에너지 사용량 | 전기·수도·가스 사용량 및 기간별 추이 시각화 | [재생](./assets/videos/wallpad-features/energy-usage.mp4) |
| 택배·우편 | 보관함 수신 이력과 수령 상태 서버 연동 | [재생](./assets/videos/wallpad-features/parcel-mail.mp4) |
| 경비실 통화 | SIP 기반 호출, 통화 상태와 종료 흐름 처리 | [재생](./assets/videos/wallpad-features/guard-call.mp4) |
| 엘리베이터 호출 | 호출 요청 전송, 처리 결과와 도착 상태 안내 | [재생](./assets/videos/wallpad-features/elevator-call.mp4) |

---

## 2. 스마트홈 통합 관리자

![스마트홈 관리자 화면](assets/images/top-manager.png)

### 수행 업무

- 단지, 세대, 사용자와 월패드 장치 정보 통합 관리
- 출입·차량·에너지·장치 상태와 운영 이력 조회 화면 구성
- 운영 데이터를 한 화면에서 확인할 수 있는 관리자 흐름 구현
- PC와 모바일 환경을 고려한 반응형 화면 구성

### 사용 기술

**관리자 시스템 · REST API · 데이터 관리 · 권한 관리 · 반응형 UI · 운영 관제**

▶ [스마트홈 관리자 구동 영상 보기](./assets/videos/smart-home-admin.mp4)

---

## 3. 경기도농수산진흥원 농산물 재배 현황 조사

![농산물 조사 앱 구동 화면](assets/previews/agri.gif)

![농산물 조사 앱 시작 화면](assets/images/agri-splash.png)

![현장 태블릿 조사 화면](assets/images/agri-tablet.webp)

![농산물 조사 관리자 화면](assets/images/agri-admin.webp)

### 수행 업무

- 현장 조사원이 사용하는 태블릿 앱과 PC 관리자 시스템 개발
- 지도 기반 필지 확인, 농산물 재배 정보 입력과 현장 사진·위치 기록
- 큰 글씨와 단순한 입력 동선을 적용한 현장 중심 UI 구성
- 통신 불안정 환경에서도 조사할 수 있도록 오프라인 저장 구현
- 연결 복구 시 서버 동기화 및 관리자 결과·통계 확인 기능 구현

### 사용 기술

**Mobile · Tablet · 관리자 시스템 · 지도·위치 · 오프라인 저장 · 데이터 동기화 · 공공기관 시스템**

▶ [농산물 조사 앱 영상 보기](./assets/videos/agri-survey.mp4)

---

## 4. 안동시·예천 버스 교통정보 시스템

![안동시 버스 교통정보 시스템 대표 이미지](assets/images/andong.png)

![버스 교통정보 장비 연동 영상](assets/previews/andong.gif)

### 수행 업무

- 안동 130대·예천 60대 버스의 차량용 승객안내단말기 개발
- 티머니 운행정보와 GNSS 위치 데이터를 모뎀 통신으로 실시간 연동
- 차량 PCB 5V 제어, 안내 사운드와 다국어 TTS 출력 처리
- 정류장 BIT의 실시간 버스 노선·도착정보 및 유선통신 연동
- FTP 업데이트, RS-232 장비 통신과 현장 단말 장애 대응

### 사용 기술

**Kotlin · Android · C# · GNSS · 티머니 연동 · 모뎀 통신 · RS-232 · FTP · TCP/IP · PCB 제어 · TTS**

### 실제 영상 1 — 정류장 버스안내시스템

[![정류장 버스안내시스템](assets/images/andong-bit-kiosk.jpg)](./assets/videos/andong-bit-kiosk.mp4)

▶ [MP4 직접 재생](./assets/videos/andong-bit-kiosk.mp4)

### 실제 영상 2 — 실시간 도착정보 LED 전광판

[![실시간 도착정보 LED 전광판](assets/images/andong-led-display.jpg)](./assets/videos/andong-led-display.mp4)

▶ [MP4 직접 재생](./assets/videos/andong-led-display.mp4)

### 실제 영상 3 — LCD 안내화면·LED 공지 연동

[![LCD 안내화면과 LED 공지 연동](assets/images/andong-integrated-display.jpg)](./assets/videos/andong-integrated-display.mp4)

▶ [MP4 직접 재생](./assets/videos/andong-integrated-display.mp4)

---

## 5. 쇼피파이 운영 자동화

![쇼피파이 통합 운영 대시보드](assets/images/jhshopi-dashboard.png)

![쇼피파이 운영 자동화 시스템 구성도](assets/images/jhshopi-architecture.png)

### 수행 업무

- 다중 쇼피파이 스토어의 상품·재고·가격·주문 통합 관리
- 상품 수집·등록과 대량 작업을 위한 비동기 작업 구조 구현
- 작업 상태, 주문, 매출과 운영 지표를 확인하는 관리자 대시보드 구성
- WebSocket 기반 실시간 상태 확인과 실패 작업 재처리 흐름 구현
- AWS 환경의 서버, 데이터베이스, 캐시와 작업 큐 구조 설계

### 사용 기술

**Python · Django · Celery · PostgreSQL · Redis · WebSocket · AWS · Docker · Shopify API**

▶ [쇼피파이 운영 자동화 영상 보기](./assets/videos/jhshopi.mp4)

---

## 주요 경력

- **2026.03 — 현재:** 스마트홈 월패드 Android, 영상통화, 기기 제어, 음성 AI 및 통신 연동
- **2025.07 — 2025.12:** AI 채용추천 신규 개발 및 경기도일자리재단 잡아바 운영
- **2025.01 — 2025.06:** PCB 장비 오류검출 ERP, PHP·결제·앱 개발
- **2023.11 — 2025.01:** 행정·교육·문화·교통 분야 공공기관 Java/Spring 시스템 개발
- **2023.02 — 2023.11:** 안동·예천 버스 승객안내기, BIS/BIT 및 현장 장비 연동
- **2021.05 — 2023.02:** 플랫폼, 키오스크, 대학, 커머스와 모바일 앱 개발
- **2017.01 — 2021.05:** 홈페이지, 여행 플랫폼, Android 앱과 IoT 장비 연동 개발

## 전체 기술 스택

**Kotlin · Java · Spring · Django · PHP · Laravel · C# · JavaScript · React · Vue · PostgreSQL · MySQL · Oracle · Redis · AWS · Docker · MQTT · SIP · WebSocket · RS-485 · RS-232 · GPIO · BLE**

> 모든 콘텐츠는 모바일에서 한 열로 표시되도록 구성했습니다. 공개 가능한 화면과 업무 범위만 기재했으며 계정, 내부 서버 주소, 인증정보와 고객 개인정보는 제외했습니다.
