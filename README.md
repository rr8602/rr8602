# C# / .NET 기반 산업 시스템 개발자

현장 설비와 상위 시스템을 잇는 프로그램을 만듭니다. PLC·검사 장비·센서에서 올라온 데이터를 상위 시스템(MES/ERP)까지 흘려보내고, 그 위에서 사람이 쓰는 운영 화면을 붙이는 일을 6년째 하고 있습니다.

## 대표 프로젝트 — [KI-HLADAS](https://github.com/rr8602/KI-HLADAS) : 헤드램프 · ADAS 검사 시스템

자동차 부품 검사 라인에서 **헤드램프와 ADAS 정렬·보정을 검사**하는 WinForms 데스크톱 프로그램입니다. (C# / .NET Framework 4.7.2, WinForms, OpenCvSharp, HslCommunication)

| 구성 | 내용 |
|---|---|
| 검사 시퀀스 | 검사 절차를 Sequence 단위로 정의하고 PLC 신호와 동기화해 스텝별로 진행·대기·판정 |
| 측정 판정 | 카메라 영상에서 중심·기울기·광량을 계산해 규격 판정 (`MeasurementJudge`) |
| 설비 제어 | LS XGT PLC 읽기/쓰기, 안전 신호 처리, 서보 축 제어 (`PLCRead`/`PLCWrite`/`PLCSafety`, `ServoService`) |
| 결과·리포팅 | 검사 결과를 Access DB에 적재하고 결과 조회·리포트 화면으로 제공 (`ResultService`, `*ResultRepository`) |
| 캘리브레이션 | 카메라·설비 기준값 보정과 차종별 검사 조건 관리 (`CalibrationRepository`, `ModelService`) |
| 통신 | TCP 소켓 서버/클라이언트로 외부 설비·상위 프로그램과 데이터 교환 (`SocketServer`/`SocketClient`) |
| 구조 | `Microsoft.Extensions.DependencyInjection` 기반 **DI 컨테이너**로 시작 시 서비스 등록. **Forms(UI) / Services(업무 로직) / Repositories(데이터) / PLC / Messaging(통신)** 계층 분리, 설정은 ini 기반으로 현장에서 교체 |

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
| 산업 · 장비 | PLC(Siemens, LS XGT, Modbus), OPC UA, CAN/UDS/KWP2000, OpenCV, ONVIF |
| 기타 | Python/FastAPI, Docker, Linux, Fly.io |

## 공개 프로젝트

| 저장소 | 내용 |
|---|---|
| [modbus](https://github.com/rr8602/modbus) | Modbus 통신 테스트 (C#) — NModbus4 기반 시리얼 RTU 리더와 TCP 클라이언트·서버 예제 |
| [OnvifCapture1](https://github.com/rr8602/OnvifCapture1) | ONVIF IP 카메라 연동·RTSP 영상 수신·캡처 (C#) — Onvif.Core로 카메라 연결, LibVLC/OpenCV로 스트림 처리 |

> 현장에 납품한 다른 검사·MES 프로그램은 고객사 자료와 함께 비공개로 관리하고 있습니다. 위 저장소는 그중 산업용 통신 계층을 떼어내 정리한 예제입니다.

## 연락

협업이나 문의는 GitHub 이슈로 남겨 주세요.
