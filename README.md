# 일정·가용시간 기반 자동 일정 관리 프로그램 | TimeBudget

고정 일정과 제외 날짜를 반영해 사용 가능한 시간을 계산하고 마감일과 우선순위에 따라 할 일을 자동으로 배치합니다.

- **개발 기간** 2026.08.10 ~ 2026.08.21
- **참여 형태** 5인 팀 프로젝트
- **사용 기술** C# · .NET 8 · WinForms · MySQL

[소스 코드](src/)　·　[발표 자료 다운로드 ⤓](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.pptx)

오늘 비어 있는 시간과 오늘 해야 할 일을 한 화면에서 확인할 수 있습니다. 고정 일정과 자동 배치된 일정을 시간순으로 살펴보고 색상으로 카테고리를 구분합니다.

![오늘의 일정 팝업과 시간 요약](preview.png)

## 담당 기능

### 카테고리 관리

카테고리를 추가하거나 색상을 바꾸고 사용하지 않는 카테고리를 비활성화할 수 있도록 구현했습니다. 설정 화면과 서비스 계층을 연결해 색상과 활성 상태가 일정 화면에도 반영되도록 했습니다.

### 오늘 일정 팝업

고정 일정과 자동으로 배치된 일정을 한 화면에 모았습니다. 시간과 카테고리 색상으로 각 일정을 구분할 수 있습니다.

| 일정 상태 | 화면 표시 |
| --- | --- |
| 오늘 할 일이 있는 경우 | 시간과 카테고리별로 일정을 표시합니다. |
| 오늘 일정이 없는 경우 | 일정이 없다는 안내를 표시합니다. |
| 마감일이 지난 미완료 일정 | 사용자가 놓친 일을 확인할 수 있도록 경고를 표시합니다. |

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
