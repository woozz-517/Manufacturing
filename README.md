<h1 align="center">🔍 Manufacturing</h1>

<p align="center"><strong>전자 부품 영상 검사·자동 분류 시스템</strong></p>

<p align="center"><img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5150BA?style=flat&amp;logo=opencv&amp;logoColor=white"> <img alt="ASP.NET Core" src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"> <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&amp;logo=raspberrypi&amp;logoColor=white"> <img alt="Flask" src="https://img.shields.io/badge/Flask-303641?style=flat&amp;logo=flask&amp;logoColor=white"></p>

<p align="center">2026.10.16 – 10.28 · 6인 팀 · 측면 비전 검사, 결과 API, Raspberry Pi 배포</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">검사 결과 비교</a> · <a href="#run">실행</a></p>

컨베이어를 지나는 칩과 카메라 모듈을 위와 양옆에서 촬영해 분류합니다. 저는 **칩에서 어느 핀이 빠졌는지 찾는 측면 검사**와 그 판정에 사용한 사진을 나중에 다시 볼 수 있는 저장·조회 기능을 맡았습니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=IWfzISdm600"><img src="docs/images/demo-preview.jpg" alt="Manufacturing 시연 영상 재생 · 컨베이어 위 MCP3008과 MFC의 11번·14번 핀 누락 판정" width="640"></a><br>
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

화면의 핀 번호는 이 프로젝트에서 정한 [검사 위치 번호](vision/runtime/side_inspection/inspection.cpp#L16-L18)입니다. 좌측은 1번부터 8번까지, 우측은 9번부터 16번까지입니다. 오른쪽 화면의 빨간 상자 두 개는 11번과 14번 핀이 빠진 자리입니다. 검사 이력에서 해당 부품을 선택하면 번호와 원본 사진을 함께 확인할 수 있습니다.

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
| Raspberry Pi 배포 | API·Flask·MySQL을 Pi로 이전하고 ARM64 설치 묶음, 환경 설정과 서비스 등록 자동화 | [배포 도구](server/pi_migration/) · [구현 커밋](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/ad11797349af51f372f5e67d8c83930572d7ef68) |

<a name="history"></a>

### 🔗 주요 기능과 개발 이력

| 기능 | [woozz517](https://github.com/woozz517) 작성 커밋 |
| --- | --- |
| 측면 핀 검사 | [MCP3008의 누락 핀 검출과 검사 이력 조회 API 구현](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/68e40c32b26dcdee795cbf2113fde49e25284c7c) |
| 검사 결과 저장 | [검사 사진과 판정 저장, 중복 요청과 재전송 처리](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commit/fefa284c7b5f2ea8bd394c860a30786d16a3c367) |

측면 검사와 조회 API는 팀원 `smlee11-hash`가 연 [통합 PR #6](https://github.com/smlee11-hash/Moble-2nd-Team-Project/pull/6)으로 병합됐습니다. [작성 커밋 전체 보기](https://github.com/smlee11-hash/Moble-2nd-Team-Project/commits/main/?author=woozz517)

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

검사 PC에서 부품별로 상단·좌측·우측 사진과 판정을 묶어 서버로 보냅니다. 사진은 파일로, 판정과 파일 경로는 MySQL에 저장해 MFC 화면과 Flask 웹에서 같은 검사 이력을 조회할 수 있습니다.

### 끝 핀이 빠지면 나머지 핀 번호도 밀리는 문제

첫 번째로 보이는 핀부터 번호를 매기면 맨 끝 핀이 빠졌을 때 두 번째 핀을 첫 번째로 잘못 읽습니다. 이 경우 빠진 핀의 개수는 맞아도 표시된 위치는 틀립니다.

그래서 칩 몸통 양 끝과 핀 간격을 기준으로 각 핀이 있을 자리를 먼저 잡았습니다. 촬영 각도에 따라 가로·세로 배율을 따로 맞추고, 반사광을 핀으로 잘못 읽지 않도록 [핀의 시작점과 줄기, 주변과의 밝기 차이](vision/runtime/side_inspection/inspection.cpp#L104-L174)를 함께 확인했습니다. 끝 핀이 빠진 것으로 보이는데 몸통 양 끝이 불분명하면 [핀 번호 판정을 보류](vision/runtime/side_inspection/inspection.cpp#L373-L386)합니다.

측면 검사 결과가 보류(`HOLD`)이고 다른 불량이 없으면 [보조 컨베이어를 불량품 배출 방향과 반대로 돌려](sorting/bench/aux_sensorless_main_bridge_D11/aux_sensorless_main_bridge_D11.ino#L360-L382) 보류품을 분리합니다. 상단 검사에서 라벨 불량이 확인되면 라벨 불량 경로를 유지합니다. 라벨이 정상이고 한쪽은 핀 누락, 다른 쪽은 보류라면 [분류 경로를 선택할 때까지 대기합니다](arduino/bench/main_sorting_test/main_sorting_test.ino#L487-L503).

### 같은 부품의 결과가 두 번 전송되면

서버가 사진과 판정을 저장한 직후 연결이 끊기면 검사 PC는 저장 여부를 알 수 없습니다. 다시 전송된 검사 ID와 요청 ID, JSON과 사진의 SHA-256 값을 대조해 내용까지 같으면 기존 결과를 돌려줍니다. 같은 ID로 다른 내용이 오면 원본을 보존하고 `409 Conflict`를 반환합니다. [재전송·충돌 처리 시험](integration/pc/tests/run_server_upload_checks.py#L190-L199)

<a name="checks"></a>

## 🧪 MCP3008 측면 검사 전후 비교

촬영 순서와 원본 사진을 대조해 정상 24장과 핀 누락 40장으로 구분했습니다. 아래 수치는 검사 기준을 조정하는 데 쓴 **같은 사진 64장**을 변경 전후 코드로 처리한 결과입니다.

| 확인 항목 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| 부품 위치를 찾지 못하거나 검사할 수 없었던 사진 | 30/64 | 0/64 |
| 정상 사진을 핀 누락으로 잘못 표시 | 8/24 | 0/24 |
| 정상 여부와 누락 위치가 육안 확인 결과와 일치 | 26/64 | 64/64 |

추가로 촬영한 58장에서는 위치를 찾지 못한 사진이 1장 있었습니다. 이 사진들은 실제 누락 위치를 따로 기록하지 않아 정확도를 계산하지 않았습니다.

<details>
<summary>끝 핀이 연달아 빠진 경우와 판정 보류</summary>

정상 사진 2장을 편집해 끝 핀을 지운 10가지 조건 중 7건에서 누락 위치가 일치했습니다. 나머지 3건은 연속된 끝 핀을 지운 경우로, 번호를 확정할 근거가 부족해 판정을 보류했습니다.

</details>

[검사 결과 통합 시험](integration/pc/tests/pipeline_checks.cpp) · [Pi 설치·설정 시험](server/pi_migration/tests/test_pi_setup.py)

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
