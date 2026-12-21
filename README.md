# 📅 TimeBudget — 가용 시간 기반 자동 일정 관리 프로그램

![C#](https://img.shields.io/badge/C%23-239120?style=flat) ![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat&logo=dotnet&logoColor=white) ![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D4?style=flat) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

고정 일정과 제외 날짜를 반영해 남은 시간에 할 일을 배치하는 Windows 일정 관리 프로그램입니다.

> **카테고리 관리와 오늘 일정 팝업**을 담당했습니다. 자동 배치와 캘린더를 포함한 팀 프로젝트 소스에서 직접 구현한 부분은 아래 표로 구분했습니다.

## 📌 프로젝트 개요

사용자가 가용 시간과 마감일, 우선순위를 입력하면 프로그램이 날짜별 작업량을 계산합니다. 아침에 오늘 일정 팝업을 열면 고정 일정과 자동으로 배치된 작업을 시간순으로 확인할 수 있습니다.

| 개발 기간 | 참여 형태 | 담당 범위 |
| --- | --- | --- |
| 2026.08.10 – 2026.08.21 | 5인 팀 프로젝트 | 카테고리 관리·오늘 일정 |

## 🎥 시연

[**오늘 일정과 카테고리 · 30초**](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4)　·　[전체 영상 · 4분 34초](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.pptx)　·　[소스 코드](src/)

[![오늘 일정과 카테고리 · 30초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4)

전체 영상 00:00~00:30에서 오늘 일정과 카테고리 편집을 확인할 수 있습니다. 일정이 등록된 팝업 두 장은 예시 데이터를 넣어 실제 폼에서 캡처했습니다.

## ⚙️ 주요 기능 — 전체 프로젝트

| 구분 | 기능 |
| --- | --- |
| 가용 시간 설정 | 요일별 작업 가능 시간, 고정 일정, 제외 날짜 관리 |
| 자동 배치 | 마감일과 우선순위를 반영한 작업 배치 및 미리보기 |
| 일정 관리 | 달력과 목록에서 일정 조회·수정 및 진행 상태 확인 |
| 카테고리 | 사용자 항목 추가, 표시 색상 변경, 비활성화 |
| 오늘 일정 | 가용 시간과 유형별 일정 요약, 미완료 작업 마감 경고 |

## 👩‍💻 담당 역할 — 카테고리 관리·오늘 일정

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 카테고리 편집 | 목록을 불러오고 추가·색상 변경·비활성화 동작을 서비스와 연결했습니다. | [CategoryColorForm.cs](src/TimeBudget/Forms/CategoryColorForm.cs#L298) |
| 입력값 확인 | 이름과 색상 형식을 검증하고 변경 요청을 저장소 계층에 전달했습니다. | [CategoryService.cs](src/TimeBudget/Service/CategoryService.cs#L54) |
| 오늘 일정 요약 | 시작 시각순으로 정렬하고 자동·고정 일정별 건수와 시간을 표시했습니다. | [TodayScheduleForm.cs](src/TimeBudget/Forms/TodayScheduleForm.cs#L29) |
| 시간표 구성 | 일정 유형, 카테고리, 제목, 배정 시간과 완료 상태를 각 행에 표시했습니다. | [TodayScheduleForm.cs](src/TimeBudget/Forms/TodayScheduleForm.cs#L112) |
| 안내와 경고 | 일정이 비어 있는 경우와 마감을 넘긴 작업이 있는 경우를 구분했습니다. | [TodayScheduleForm.cs](src/TimeBudget/Forms/TodayScheduleForm.cs#L255) |

## 🔄 화면과 데이터 연결

```text
카테고리 설정 화면 → CategoryService → CategoryRepository → MySQL

오늘 일정 데이터 → 시간순 정렬 → 유형별 집계 → 시간표와 마감 경고
```

## 💡 핵심 구현

### 카테고리 변경과 비활성화

사용자가 삭제를 누르면 `DeactivateAsync`로 해당 카테고리를 비활성화합니다. 화면을 갱신할 때 활성 카테고리만 다시 조회합니다. [CategoryRepository.cs](src/TimeBudget/Repositories/CategoryRepository.cs)에서 저장 방식을 확인할 수 있습니다.

### 마감 경고를 먼저 표시하는 이유

오늘 일정이 비어 있어도 어제까지 끝내지 못한 일이 남아 있을 수 있습니다. [TodayScheduleViewData.cs](src/TimeBudget/Dtos/TodayScheduleViewData.cs)의 미완료 건수와 남은 작업 시간을 먼저 확인합니다. 기한을 넘긴 작업이 없을 때만 오늘 일정 건수나 빈 목록 안내를 표시합니다.

## 🖥️ 기능별 화면

<details open>
<summary><strong>1. 카테고리 관리</strong></summary>

카테고리를 추가하고 색상을 변경하거나 더 이상 쓰지 않는 항목을 비활성화하는 화면을 구현했습니다. 이름의 앞뒤 공백을 제거하고 빈 이름과 30자를 넘는 이름을 거릅니다. 선택한 색상은 `#RRGGBB` 형식으로 확인한 뒤 저장합니다.

| 카테고리 목록과 추가 입력란 | 색상 선택 |
| :---: | :---: |
| ![카테고리 목록과 추가 입력란](docs/demo/category.jpg) | ![색상 선택](docs/demo/palette.jpg) |

| 추가한 항목 확인 | 카테고리별 색상 변경 결과 |
| :---: | :---: |
| ![추가한 항목 확인](docs/demo/changed.jpg) | ![카테고리별 색상 변경 결과](docs/demo/add.jpg) |

</details>

<details>
<summary><strong>2. 달력과 오늘 일정</strong></summary>

카테고리 설정을 일정 화면과 연결했습니다. 오늘 일정 팝업은 고정 일정과 자동 일정을 시작 시각순으로 합치고 두 유형의 건수와 시간을 따로 집계합니다. 일정 행에는 카테고리와 진행 상태를 표시합니다.

| 달력과 날짜별 일정 | 자동 일정 1개와 고정 일정 1개 |
| :---: | :---: |
| ![달력과 날짜별 일정](docs/demo/calendar.jpg) | ![자동 일정 1개와 고정 일정 1개](docs/demo/clean.png) |

</details>

<details>
<summary><strong>3. 일정이 없는 날과 마감 경고</strong></summary>

표시할 일정이 없을 때는 안내 문구를 보여 줍니다. 마감일이 지난 미완료 일정이 있으면 건수와 남은 작업 시간을 하단에 표시합니다. 예시에서는 2건에 총 90분이 남았습니다.

| 오늘 일정이 없는 경우 | 마감 경고 및 남은 시간 |
| :---: | :---: |
| ![오늘 일정이 없는 경우](preview.png) | ![마감 경고 및 남은 시간](docs/demo/today.png) |

</details>

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 데스크톱 | C# · .NET 8 · Windows Forms |
| 데이터베이스 | MySQL 8 · MySqlConnector |
| 개발 환경 | Visual Studio · MySQL Workbench |

## 📁 저장소 구조

```text
TimeBudget/
├── src/
│   ├── TimeBudget.sln
│   ├── SQL/                     DB 생성 및 변경 스크립트
│   └── TimeBudget/
│       ├── Forms/               카테고리 편집과 오늘 일정 화면
│       ├── Dtos/                화면에 전달할 일정 데이터
│       ├── Service/             입력 검증과 일정 배치
│       └── Repositories/        MySQL 조회와 저장
├── docs/demo/                  기능별 이미지와 시연 미리보기
└── README.md
```

## 🔧 빌드 및 실행

1. Windows에 .NET 8 SDK와 MySQL 8을 준비합니다.
2. 새 개발용 DB에서 [데이터베이스 생성](src/SQL/01_create_database.sql)과 [테이블 생성](src/SQL/02_create_tables.sql) 스크립트를 순서대로 실행합니다.
3. [설정 예시](src/TimeBudget/dbsettings.example.json)를 참고해 로컬 환경 변수 `TIMEBUDGET_DB_CONNECTION_STRING`에 연결 문자열을 설정합니다.
4. [TimeBudget.sln](src/TimeBudget.sln)을 열어 실행합니다. 기존 DB를 사용하는 경우 [팀 실행 안내](src/README.md)에서 마이그레이션 순서를 먼저 확인합니다.

카테고리를 만든 뒤 색상을 바꾸고 오늘 일정 팝업을 엽니다. 변경한 색상이 반영되는지 확인하고 일정이 없는 날의 안내와 기한이 지난 미완료 일정의 경고를 비교할 수 있습니다.

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/tree/Release)
