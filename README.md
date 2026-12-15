# ManufacturingInspection

[프로젝트 목록](https://github.com/woozz-517)

**AI 비전 기반 제조 품질검사·분류 및 공정 점검 알림 시스템**

컨베이어 위 전자 부품(MCP3008, 라즈베리파이 카메라 모듈)을 상단 YOLO와 측면 OpenCV로 검사해 분류하고, 검사 결과와 사진을 서버에 저장해 현장 HMI와 사무실 웹에서 같은 이력을 조회하는 시스템입니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.10.16 ~ 2026.10.28 |
| 인원 | 6명 (MCU 공정 제어, MFC HMI, 분류 기구, YOLO 학습, OpenCV·서버 API, Flask·DB) |
| 내 역할 | OpenCV 측면 핀 누락 검사, C# ASP.NET Core 검사 결과 API, Raspberry Pi 서버 이전 |
| 언어 | C++, C#, Python |
| 기술 | OpenCV, YOLO(ONNX), MFC, ASP.NET Core 8, Flask, MySQL 8, Arduino |
| 하드웨어 | Windows 검사 PC, USB 카메라 3대(상단·좌·우), Arduino Mega 2560, Raspberry Pi 5, IR 센서·컨베이어·서보 |

![장비 구성](docs/images/hardware.jpg)

## 시스템 구성

```text
 USB 카메라 (TOP / LEFT / RIGHT)
          │
 ┌────────┴──────────── Windows 검사 PC ────────────┐      USB Serial      ┌──────────────┐
 │ MFC HMI  ─ 운전 요청 · 결과 표시 · 이력 조회     │ ◀──────────────────▶ │ Arduino Mega │── 센서 · 컨베이어 · 서보
 │ 상단 YOLO ─ 제품 종류 · 라벨/렌즈 누락            │                      └──────────────┘
 │ 측면 OpenCV ─ MCP3008 핀 누락 (담당)              │
 └────────┬─────────────────────────────────────────┘
          │ HTTP (JSON + PNG)
 ┌────────┴──────────── Raspberry Pi 5 ─────────────┐
 │ C# ASP.NET Core API (담당) ─ 검증 · 저장 · 조회    │ ◀── HTTP ── Flask 사무실 웹
 │ MySQL · 이미지 폴더                               │
 └──────────────────────────────────────────────────┘
```

- 공정 상태 전이와 모터·서보 출력은 Arduino Mega만 결정합니다. PC와 웹은 장치를 직접 구동하지 않습니다.
- MFC와 Flask는 DB에 직접 접근하지 않고 API를 거쳐 같은 검사 회차의 결과와 사진을 조회합니다.

### 검사와 분류

| 제품 | 상단 YOLO | 측면 OpenCV |
| --- | --- | --- |
| MCP3008 | 제품 종류, 라벨 누락 | 좌·우 핀 누락 (1~8번, 9~16번) |
| 카메라 모듈 | 제품 종류, 렌즈 누락 | 검사 대상 아님 |

최종 판정은 불량 → 보류 → 정상 순으로 우선하며, 정상 2경로·보류 1경로·불량 3경로로 분류합니다.

![MFC 운전 화면 - 핀 누락 검출](docs/images/mfc-pin-defect.png)

*우측 카메라에서 11·14번 핀 누락을 검출한 화면 (유효 핀 초록, 누락 빨강)*

## 담당 부분

### 1. OpenCV 측면 핀 누락 검사 (`vision/runtime/side_inspection`)

- 핀 밝기 하나로 판정하지 않고 주변 배경과의 대비, 핀 시작점의 형태, 줄기를 함께 확인해 어두운 정상 핀과 반사점 오인식을 줄였습니다.
- 일정한 핀 간격 패턴으로 핀 줄을 찾고, 회전과 가로·세로 배율을 따로 맞춰 카메라 각도와 제품 위치 차이에 대응했습니다.
- 끝 핀이 비어 번호가 한 칸 밀릴 수 있는 경우 몸통 양끝 경계로 번호 기준을 다시 확인했습니다.
- 근거가 부족하면 누락 번호를 단정하지 않고 **보류**로 판정합니다.
- 결과 사진에 핀 번호와 유효/누락 표시를 그려 MFC와 서버가 같은 PNG를 사용합니다.

### 2. 검사 결과·사진 저장 API (`server/api`)

- ASP.NET Core 8, `Controller → Service → Repository` 구조, MySqlConnector 사용
- 검사 PC가 보낸 JSON과 TOP·LEFT·RIGHT PNG를 받아 필수 항목, 카메라 채널·제품·판정 관계, 진행 중인 작업과의 연결을 검증합니다.
- 사진은 서버 이미지 폴더에, 검사 회차·채널별 결과·불량 상세·이미지 경로는 MySQL에 하나의 트랜잭션으로 저장합니다.
- **동일 요청 중복 저장 방지**: 검사 ID·요청 ID와 JSON·이미지 내용의 SHA-256 지문을 비교해 같은 요청이 다시 오면 기존 저장 결과(`ALREADY_SAVED`)를 돌려주고, 같은 ID인데 내용이 다르면 `409 Conflict`로 거부합니다.
- 미인식 제품과 보류 상태를 정상으로 바꾸지 않고 원래 채널 결과와 사진을 그대로 조회할 수 있게 했습니다.
- MFC 요청에 맞춘 최근 50건 목록, Flask 요청에 맞춘 기간·조건 검색과 CSV 내보내기를 추가했습니다.

| 기능 | 엔드포인트 |
| --- | --- |
| 검사 결과·사진 저장 | `POST /api/v1/inspection-submissions` |
| 저장 전 검증 | `POST /api/v1/inspection-submissions/validate` |
| MFC 최근·최신·회차 상세·사진 | `GET /api/v1/mfc/inspections/recent`, `/latest`, `/{passageId}`, `GET /api/v1/mfc/images/{resultId}` |
| 기간·조건 검색, CSV | `GET /api/v1/passages`, `GET /api/v1/passages/export.csv` |
| 기간 통계 | `GET /api/v1/statistics/inspections` |
| 품질 알림 | `GET /api/v1/quality/summary`, `/alerts` |
| 작업 지시 | `POST /api/v1/work-orders/start`, `/{id}/finish` |
| 상태 확인 | `GET /api/v1/health`, `GET /api/v1/database/health` |

### 3. Raspberry Pi 서버 이전 (`server/pi_migration`)

- API를 `linux-arm64` self-contained로 빌드하고 Flask 의존성과 함께 USB 설치 묶음을 만듭니다. (`build_usb_bundle.ps1`)
- Pi에서는 `pi_setup.py`로 설치 경로·DB 접속·이미지 경로를 설정하고 API·웹을 systemd 서비스로 등록합니다.
- 검사 프로그램은 PC에, API·DB·웹은 Pi에 두고 PC와 Pi의 설정·이미지 경로를 분리했습니다.

| 사무실 웹 (Flask) | 정상 판정 화면 |
| --- | --- |
| ![Flask 검사 현황](docs/images/flask-history.png) | ![MFC 정상 판정](docs/images/mfc-pass.png) |

## 폴더 구조

```text
ManufacturingInspection/
├── arduino/                  # Arduino Mega 공정 제어 (메인·보조 컨베이어, 비상정지, 온습도)
├── sorting/                  # 보조 분류 기구 시험 코드
├── vision/
│   ├── runtime/side_inspection/   # OpenCV 측면 핀 검사 (담당)
│   ├── runtime/automatic/         # 자동 검사 흐름, YOLO 상단 검사, 결과 전송
│   └── top_yolo/                  # YOLO 학습 스크립트, 클래스 정의
├── integration/pc/           # 검사 PC 파이프라인 (촬영 → 검사 → 업로드, 미전송 보관·재전송)
├── mfc/                      # MFC 현장 HMI
├── server/
│   ├── api/                  # C# ASP.NET Core 검사 결과 API (담당)
│   ├── database/             # MySQL 스키마
│   ├── flask_app/            # 사무실 조회 웹
│   └── pi_migration/         # Raspberry Pi 이전 도구 (담당)
├── tests/                    # Arduino 로직 호스트 테스트
└── docs/images/
```

## 실행 방법

### 검사 결과 API

1. MySQL 8에서 `server/database/schema.sql`을 실행해 `component_inspection` DB를 만듭니다.
2. `server/api/src/Manufacturing.Server/appsettings.Local.example.json`을 같은 폴더에 `appsettings.Local.json`으로 복사하고 DB 접속 정보와 이미지 저장 경로를 입력합니다. (저장소에는 올리지 않습니다.)
3. .NET 8 SDK로 실행합니다.

```powershell
cd server/api
dotnet run --project src/Manufacturing.Server/Manufacturing.Server.csproj
# 상태 확인: http://127.0.0.1:5000/api/v1/health
```

`server/api/examples/*.http` 파일로 각 API를 호출해 볼 수 있습니다.

### 사무실 웹 (Flask)

```powershell
cd server/flask_app
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env     # API_BASE_URL 설정
.venv\Scripts\python run.py
```

### 검사 PC · HMI

- `integration/pc/build.ps1`로 CMake·OpenCV 기반 검사 프로그램을 빌드합니다.
- 상단 YOLO 검사를 실행하려면 [클래스 정의](vision/top_yolo/dataset/data.yaml)와 호환되는 ONNX 모델을 `integration/pc/assets/`에 두고, [YOLO 설정](integration/pc/config/yolo.yml)의 `model` 경로를 지정합니다. API와 Flask 조회 웹은 별도로 실행할 수 있습니다.
- `mfc/ManufacturingHMI.sln`은 Visual Studio 2022(MFC)로 빌드합니다.
- Arduino 코드는 Arduino IDE에서 Mega 2560을 선택해 업로드합니다. (`arduino/integration/main_aux_sorting`)
