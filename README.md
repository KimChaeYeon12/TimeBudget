# 일정·가용시간 기반 자동 일정 관리 프로그램 | TimeBudget

고정 일정과 제외 날짜를 반영해 사용 가능한 시간을 계산하고 마감일과 우선순위에 따라 할 일을 자동으로 배치합니다.

- **개발 기간** 2026.08.10 ~ 2026.08.21
- **참여 형태** 5인 팀 프로젝트
- **사용 기술** C# · .NET 8 · WinForms · MySQL

**담당 역할**　카테고리 관리와 오늘 일정 팝업을 맡았습니다. 일정이 없는 날의 안내와 마감일이 지난 작업의 경고도 구현했습니다.

[**오늘 일정과 카테고리 · 30초**](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4)　·　[전체 영상 · 4분 34초](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.pptx)　·　[소스 코드](src/)

[![오늘 일정과 카테고리 · 30초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4)

전체 영상 00:00~00:30에서 오늘 일정과 카테고리 편집을 확인할 수 있습니다. 일정이 등록된 팝업 두 장은 예시 데이터를 넣어 실제 폼에서 캡처했습니다.

## 기능별 화면

### 1. 카테고리 관리

카테고리를 추가하고 색상을 변경하거나 더 이상 쓰지 않는 항목을 비활성화하는 화면을 구현했습니다. 이름의 앞뒤 공백을 제거하고 빈 이름과 30자를 넘는 이름을 거릅니다. 선택한 색상은 `#RRGGBB` 형식으로 확인한 뒤 저장합니다.

| 카테고리 목록과 추가 입력란 | 색상 선택 |
| :---: | :---: |
| ![카테고리 목록과 추가 입력란](docs/demo/category.jpg) | ![색상 선택](docs/demo/palette.jpg) |

| 추가한 항목 확인 | 카테고리별 색상 변경 결과 |
| :---: | :---: |
| ![추가한 항목 확인](docs/demo/changed.jpg) | ![카테고리별 색상 변경 결과](docs/demo/add.jpg) |

### 2. 달력과 오늘 일정

카테고리 설정을 일정 화면과 연결했습니다. 오늘 일정 팝업은 고정 일정과 자동 일정을 시작 시각순으로 합치고 두 유형의 건수와 시간을 따로 집계합니다. 일정 행에는 카테고리와 진행 상태를 표시합니다.

| 달력과 날짜별 일정 | 자동 일정 1개와 고정 일정 1개 |
| :---: | :---: |
| ![달력과 날짜별 일정](docs/demo/calendar.jpg) | ![자동 일정 1개와 고정 일정 1개](docs/demo/clean.png) |

### 3. 일정이 없는 날과 마감 경고

표시할 일정이 없을 때는 안내 문구를 보여 줍니다. 마감일이 지난 미완료 일정이 있으면 건수와 남은 작업 시간을 하단에 표시합니다. 예시에서는 2건에 총 90분이 남았습니다.

| 오늘 일정이 없는 경우 | 마감 경고 및 남은 시간 |
| :---: | :---: |
| ![오늘 일정이 없는 경우](preview.png) | ![마감 경고 및 남은 시간](docs/demo/today.png) |

## 화면과 데이터 연결

[카테고리 저장소](src/TimeBudget/Repositories/CategoryRepository.cs)에서 활성 상태를 관리합니다. [오늘 일정 데이터](src/TimeBudget/Dtos/TodayScheduleViewData.cs)에 가용 시간과 일정 목록, 마감을 넘긴 건수와 남은 시간을 담아 팝업에 전달합니다.

## 코드 살펴보기

| 관심 기능 | 관련 파일 | 확인할 내용 |
| --- | --- | --- |
| 카테고리 편집 | [CategoryColorForm.cs](src/TimeBudget/Forms/CategoryColorForm.cs) | 항목 추가와 색상 변경을 처리하는 화면입니다. |
| 상태 관리 | [CategoryService.cs](src/TimeBudget/Service/CategoryService.cs) | 카테고리 설정을 저장하는 서비스입니다. |
| 하루 일정 | [TodayScheduleForm.cs](src/TimeBudget/Forms/TodayScheduleForm.cs) | 시간표와 일정 요약, 빈 목록 안내를 표시합니다. |

## 실행과 확인

1. Windows에 .NET 8 SDK와 MySQL 8을 준비합니다.
2. 새 개발용 DB에서 [데이터베이스 생성](src/SQL/01_create_database.sql)과 [테이블 생성](src/SQL/02_create_tables.sql) 스크립트를 순서대로 실행합니다.
3. [설정 예시](src/TimeBudget/dbsettings.example.json)를 참고해 로컬 환경 변수 `TIMEBUDGET_DB_CONNECTION_STRING`에 연결 문자열을 설정합니다.
4. [TimeBudget.sln](src/TimeBudget.sln)을 열어 실행합니다. 기존 DB를 사용하는 경우 [팀 실행 안내](src/README.md)에서 마이그레이션 순서를 먼저 확인합니다.

카테고리를 만든 뒤 색상을 바꾸고 오늘 일정 팝업을 엽니다. 변경한 색상이 반영되는지 확인하고 일정이 없는 날의 안내와 기한이 지난 미완료 일정의 경고를 비교할 수 있습니다.

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/tree/Release)
