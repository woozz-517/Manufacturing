<h1 align="center">🔍 ManufacturingInspection</h1>

<p align="center"><strong>전자 부품 영상 검사·자동 분류 시스템</strong></p>

<p align="center"><img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5150BA?style=flat&amp;logo=opencv&amp;logoColor=white"> <img alt="ASP.NET Core" src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"> <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&amp;logo=raspberrypi&amp;logoColor=white"> <img alt="Flask" src="https://img.shields.io/badge/Flask-303641?style=flat&amp;logo=flask&amp;logoColor=white"></p>

<p align="center">2026.10.16 – 10.28 · 6인 팀 · 측면 비전 검사, 결과 API, Raspberry Pi 배포</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">검증</a> · <a href="#run">실행</a></p>

칩과 카메라 모듈을 컨베이어로 이송하며 상단과 양쪽 측면을 촬영합니다. 부품을 분류한 뒤에도 **어느 핀이 누락됐고 어떤 사진을 근거로 판정했는지** 검사 이력에서 다시 확인할 수 있습니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=IWfzISdm600"><img src="docs/images/demo-preview.jpg" alt="ManufacturingInspection 시연 영상 재생 · 컨베이어 위 MCP3008과 MFC의 11번·14번 핀 누락 판정" width="640"></a><br>
  <a href="https://www.youtube.com/watch?v=IWfzISdm600"><strong>▶ YouTube에서 전체 시연 보기 · 06:25</strong></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=IWfzISdm600&amp;t=38s">00:38 정상 부품 검사</a> ·
  <a href="https://www.youtube.com/watch?v=IWfzISdm600&amp;t=81s">01:21 핀 누락 검출</a> ·
  <a href="https://www.youtube.com/watch?v=IWfzISdm600&amp;t=272s">04:32 검사 사진과 판정 조회</a> ·
  <a href="https://www.youtube.com/watch?v=IWfzISdm600&amp;t=300s">05:00 CSV 내보내기</a>
</p>

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/mfc-pass.png"><img src="docs/images/mfc-pass.png" alt="정상 판정 화면" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/mfc-pin-defect.png"><img src="docs/images/mfc-pin-defect.png" alt="MCP3008 우측 11번·14번 핀 누락" width="100%"></a></td>
</tr>
<tr><td align="center">정상 판정 화면</td><td align="center">MCP3008 우측 11번·14번 핀 누락</td></tr>
</table>

시연 화면의 빨간 상자는 누락으로 판단한 핀의 예상 위치입니다. 상단 영상은 부품 종류와 외관을 확인하고, 좌우 영상은 핀의 배열을 검사합니다.

<table>
<tr>
<td width="50%" align="center"><a href="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/manufacturing-line-overview.jpg"><img src="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/manufacturing-line-overview.jpg" alt="카메라·컨베이어·분류함의 전체 배치" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/flask-history.png"><img src="docs/images/flask-history.png" alt="Flask에서 조회한 검사 이력" width="100%"></a></td>
</tr>
<tr><td align="center">카메라·컨베이어·분류함의 전체 배치</td><td align="center">Flask에서 조회한 검사 이력</td></tr>
</table>

<a name="role"></a>

## 👨‍💻 담당 업무

| 영역 | 구현 내용 | 코드 |
| --- | --- | --- |
| 측면 영상 검사 | 기울기와 배율을 보정하고 핀 번호, 누락 위치, 판정 근거를 영상에 표시 | [OpenCV 검사](vision/runtime/side_inspection/inspection.cpp) |
| 결과 저장·조회 | 검사 회차에 카메라별 결과·불량 상세·사진 경로를 연결하고 MFC와 Flask에 목록 및 CSV 조회 API 제공 | [저장 서비스](server/api/src/Manufacturing.Server/Services/InspectionSubmissionSaveService.cs) · [조회 API](server/api/src/Manufacturing.Server/Controllers/) |
| Raspberry Pi 배포 | API·Flask·MySQL을 Pi로 이전하고 ARM64 설치 묶음, 환경 설정과 서비스 등록 자동화 | [배포 도구](server/pi_migration/) |

<a name="history"></a>

### 🔗 팀 저장소 개발 이력

팀 개발 계정 [woozz517](https://github.com/woozz517) · [커밋 전체 보기](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commits/main/?author=woozz517)

| 변경 내용 | 작성한 커밋 |
| --- | --- |
| C++ 측면 핀 검사와 ASP.NET Core 조회 API 구현 | [`68e40c3`](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/68e40c32b26dcdee795cbf2113fde49e25284c7c) |
| 검사 결과와 사진 저장, 요청 재전송 처리 | [`fefa284`](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/fefa284c7b5f2ea8bd394c860a30786d16a3c367) |
| Raspberry Pi 설치 도구와 설정 시험 추가 | [`ad11797`](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/ad11797349af51f372f5e67d8c83930572d7ef68) |

측면 검사와 조회 API는 팀원 `smlee11-hash`가 작성한 [통합 PR #6](https://github.com/smlee11-hash/Moble-2nd-Team-Project/pull/6)을 통해 팀 저장소의 `main` 브랜치에 병합됐습니다.

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 검사와 이력 조회를 연결하는 구조

```mermaid
flowchart TD
    A["상단 카메라 · YOLO"] --> C["Windows 검사 PC"]
    B["좌우 카메라 · OpenCV"] --> C
    C --> D["Arduino Mega · 컨베이어와 분류 장치"]
    C -->|"검사 결과와 사진"| E["Raspberry Pi · ASP.NET Core"]
    E --> F["MySQL · 판정과 파일 경로"]
    E --> G["이미지 파일"]
    H["MFC 현장 화면"] <-->|API| E
    I["Flask 조회 웹"] <-->|API| E
```

현장에서는 세 카메라의 판정을 함께 보고, 사무실에서는 같은 검사 ID로 사진과 이력을 조회합니다. 누적된 검사 결과는 불량률에 따른 공정 점검 알림에도 사용합니다.

### 끝 핀이 빠지면 번호가 밀리는 문제

첫 번째로 보이는 핀을 기준으로 번호를 붙이면 맨 끝 핀이 빠졌을 때 나머지 번호도 한 칸씩 어긋날 수 있습니다. 칩 몸통 양 끝과 핀 간격을 기준으로 예상 위치를 잡고, 주변 대비와 핀 시작점·줄기 형태를 함께 확인합니다. 반사광 때문에 밝게 보이는 부분을 걸러내고, 위치를 확정할 근거가 부족하면 판정을 보류합니다.

### 저장 응답이 끊긴 뒤 같은 결과가 다시 들어오면

사진은 파일로 보관하고 회차·판정·경로는 MySQL 트랜잭션으로 기록합니다. 재전송 시 검사 ID, 요청 ID와 JSON·이미지의 SHA-256 지문을 대조합니다.

| 요청 | 처리 | 확인 기준 |
| --- | --- | --- |
| 같은 ID와 같은 내용 | `ALREADY_SAVED` 반환 | 기존 검사 1건 유지 |
| 같은 ID와 다른 내용 | `409 Conflict` 반환 | 원본 보존, 충돌 자료를 검토 대상으로 분리 |

<a name="checks"></a>

## 🧪 검증과 한계

### MCP3008 측면 핀 검사

2026년 10월 19일 촬영한 **정상 24장과 핀 누락 40장**을 같은 조건에서 다시 검사했습니다. 촬영 순서와 원본 사진을 육안으로 대조해 기준을 정하고, [측면 검사](vision/runtime/side_inspection/inspection.cpp)에서 가로·세로 배율을 따로 맞춘 뒤 핀의 형태와 주변 대비를 함께 확인하도록 바꿨습니다.

| 개발 사진 64장 재검사 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| 부품 위치를 찾지 못하거나 검사할 수 없었던 사진 | 30/64 | 0/64 |
| 정상 사진을 핀 누락으로 잘못 표시 | 8/24 | 0/24 |
| 정상 여부와 누락 위치가 참고 판정과 모두 일치 | 26/64 | 64/64 |

같은 사진으로 기준을 조정하고 재검사한 결과입니다. 추가로 촬영한 **58장**에서는 정상 후보 22장, 누락 의심 35장, 위치 탐색 실패 1장이 나왔습니다. 추가 사진은 부품별 실제 누락 위치가 기록돼 있지 않아 정확도를 계산하지 않았습니다.

**끝 핀 번호가 밀리는 문제**는 정상 사진 2장을 편집해 끝 핀을 지운 10가지 조건으로 확인했습니다. 누락 위치를 정확히 찾은 경우는 7건이었고, 연속된 끝 핀의 위치를 확정하기 어려운 3건은 판정을 보류했습니다. 잘못된 핀 번호를 확정한 경우는 없었습니다.

### 검사 결과 저장과 배포

| 시험 환경 | 확인한 결과 |
| --- | --- |
| 개발 당시 MySQL 8.2와 HTTP API를 연결한 시험 | [검사 저장·조회](server/api/), 이력, CSV, 기간별 통계 등 192건 통과 |
| [Pi 설치·설정 단위 시험](server/pi_migration/tests/test_pi_setup.py) | 공개 코드에서 설치 파일 손상, 기존 설정 보존, DB 연결 설정과 서비스 의존성 등 13건 통과 |

[검사 파이프라인 시험](integration/pc/tests/pipeline_checks.cpp)에서는 상단·측면 판정과 보류 조건을, [API 재전송 시험](integration/pc/tests/run_server_upload_checks.py#L190-L199)에서는 같은 요청을 다시 보내도 검사 기록이 1건만 남는지 확인합니다.

### 🗂️ 코드 구성

| 경로 | 기술과 용도 |
| --- | --- |
| [vision](vision/) · [integration/pc](integration/pc/) | C++·OpenCV 측면 검사, YOLO 상단 검사 및 결과 통합 |
| [mfc](mfc/) · [arduino](arduino/) | Windows 운전 화면과 센서·분류 장치 제어 |
| [server/api](server/api/) · [server/database](server/database/) · [server/flask_app](server/flask_app/) | ASP.NET Core API, MySQL 스키마, Flask 이력 조회 |

<a name="run"></a>

## 🚀 실행 방법

각 항목은 저장소 루트에서 시작합니다. 카메라 없이 설정 시험만 실행하려면 다음 명령을 사용합니다.

```powershell
python -m unittest discover -s server/pi_migration/tests
```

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
