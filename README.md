# ManufacturingInspection

**전자 부품 영상 검사·분류 시스템**

6인 팀 · C++ OpenCV, C# ASP.NET Core, MySQL, Raspberry Pi

[프로젝트 목록](https://github.com/woozz-517) · [내 담당](#내-담당) · [설계와 검증](#설계와-검증)

## 시연

![우측 카메라에서 11번과 14번 핀의 누락을 검출한 MFC 운전 화면](docs/images/mfc-pin-defect.png)

상단·좌측·우측 카메라 결과를 한 화면에 표시합니다. 우측 영상의 빨간 상자는 MCP3008의 11번·14번 누락 핀을 가리킵니다.

[장비 사진](docs/images/hardware.jpg) · [정상 판정 화면](docs/images/mfc-pass.png) · [Flask 검사 이력](docs/images/flask-history.png)

## 내 담당

- **측면 핀 검사**를 구현했습니다. 좌우 영상에서 핀의 중심과 번호를 찾고, 판정 근거를 확인할 수 있도록 결과 영상에 번호와 누락 위치를 표시했습니다. [OpenCV 검사 코드](vision/runtime/side_inspection/inspection.cpp)
- **검사 결과 저장·조회 API**를 작성했습니다. 검사 회차와 카메라별 결과, 불량 상세, 이미지 경로를 연결하고 MFC와 Flask가 같은 결과를 조회하도록 구성했습니다. [저장 서비스](server/api/src/Manufacturing.Server/Services/InspectionSubmissionSaveService.cs)
- **Raspberry Pi 배포**를 맡았습니다. ARM64 API와 Flask 의존성을 USB 설치 묶음으로 구성하고, 설치·환경 설정과 systemd 서비스 등록을 자동화했습니다. [Pi 배포 도구](server/pi_migration/)

## 설계와 검증

### 핀 위치 보정과 보류 판정

핀 밝기, 주변 대비, 핀 시작점과 줄기 형태를 함께 확인합니다. 일정한 핀 간격과 부품 몸통 양 끝을 이용해 회전·배율 차이와 끝 핀 누락에 따른 번호 밀림을 보정합니다. 검출 근거가 부족한 경우 검사 결과를 보류합니다.

### 재전송에 따른 중복 저장 방지

API는 검사 ID와 요청 ID, JSON·이미지의 SHA-256 지문을 대조합니다. 동일 요청은 기존 결과인 `ALREADY_SAVED`로 응답하고, 같은 ID로 다른 내용이 들어오면 `409 Conflict`를 반환합니다. 사진은 파일로 저장하고, 회차·판정·이미지 경로는 MySQL 트랜잭션으로 기록합니다.

### 시스템 구성과 검증

- **Windows 검사 PC**에서 상단 YOLO와 측면 OpenCV 검사를 실행합니다. Arduino Mega가 센서와 컨베이어·서보를 제어하며, Pi의 ASP.NET Core API가 검사 결과를 저장하고 MFC 및 Flask 조회 요청을 처리합니다.
- **검사 경로**는 상단·측면 카메라 결과와 미인식·보류 처리를 확인합니다. [파이프라인 시험](integration/pc/tests/pipeline_checks.cpp)
- **저장 경로**는 요청 재전송과 중복 응답을 확인합니다. [API 연동 시험](integration/pc/tests/run_server_upload_checks.py)
- **Pi 설정**은 설정 파일 보존, DB 연결 문자열, 서비스 구성 등을 확인하는 단위 테스트 13건을 통과했습니다. [Pi 설정 테스트](server/pi_migration/tests/test_pi_setup.py)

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
