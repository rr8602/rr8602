# C# / .NET 기반 산업 시스템 개발자

현장 설비와 상위 시스템을 잇는 프로그램을 만듭니다. PLC·검사 장비·센서에서 올라온 데이터를 상위 시스템(MES/ERP)까지 흘려보내고, 그 위에서 사람이 쓰는 운영 화면을 붙이는 일을 6년째 하고 있습니다.

## 주로 하는 일

- **설비 제어 · 검사 자동화** — 자동차 부품 검사 라인(헤드램프, ADAS, 제동, 배기가스) 검사 시퀀스 제어와 측정값 판정, 결과 리포팅
- **ECU 진단 통신** — UDS / KWP2000 / CAN 기반 진단 요청·응답 모듈, 진단 데이터 파싱과 로깅
- **MES · 상위 시스템 연동** — 이차전지·전자부품 공장의 MES–PLC 인터페이스, 생산 실적·품질 데이터 연계, ERP 인터페이스 유지보수
- **산업용 프로토콜** — OPC UA 서버/클라이언트, Modbus TCP, Siemens PLC 연동
- **머신 비전** — OpenCV 기반 검사 파이프라인(형상·밝기·정렬 판정)
- **업무 시스템** — .NET 기반 사내 인사·전자결재 시스템, Vue.js 화면, Redis 캐싱
- **배포 · 운영** — Docker 이미지, Linux 배치/ETL, 사내망 배포 패키지

## 기술 스택

| 구분 | 사용하는 것 |
|---|---|
| 언어 | C#, Python, Java, JavaScript/TypeScript, SQL |
| 데스크톱 | WPF, WinForms |
| 웹 | ASP.NET Core, Blazor Server, Web API, Vue.js |
| 데이터 | MSSQL, Oracle, SQLite, EF Core, Redis |
| 산업 · 장비 | PLC(Siemens, Modbus), OPC UA, CAN/UDS/KWP2000, OpenCV, ONVIF |
| 기타 | Python/FastAPI, Docker, Linux, Fly.io |

## 공개 프로젝트

| 저장소 | 내용 |
|---|---|
| [Budget](https://github.com/rr8602/Budget) | 부부 공용 가계부 웹앱. ASP.NET Core 8 Blazor Server + MudBlazor + SQLite(EF Core), Docker 이미지로 Fly.io 배포 |
| [modbus](https://github.com/rr8602/modbus) | Modbus TCP 클라이언트/서버 통신 테스트 (C#) |
| [OnvifCapture1](https://github.com/rr8602/OnvifCapture1) | ONVIF IP 카메라 영상 수신·캡처 (C#) |
| [WishListApp](https://github.com/rr8602/WishListApp) | 위시리스트 앱 (Kotlin, Android) |
| [dailylog-privacy](https://github.com/rr8602/dailylog-privacy) | DailyLog 앱 개인정보 처리방침 |

## 연락

협업이나 문의는 GitHub 이슈로 남겨 주세요.
