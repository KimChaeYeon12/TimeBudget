<div align="center">

# TimeBudget

### 가용 시간 기반 자동 일정 관리 프로그램

<img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square"> <img alt="Windows Forms" src="https://img.shields.io/badge/UI-Windows%20Forms-0078D4?style=flat-square"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square">

[**오늘 일정과 카테고리 · 30초**](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4) · [전체 영상 · 4분 34초](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.mp4) · [발표 자료](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget.pptx) · [소스 코드](TimeBudget/src/)

</div>

## 프로젝트 개요

수업이나 회의처럼 시간이 정해진 일정을 먼저 등록합니다. 프로그램은 요일별 가용 시간에서 고정 일정과 제외 날짜를 빼고 남은 시간에 할 일을 나눠 배치합니다.

제가 맡은 부분은 카테고리 설정과 ‘오늘 일정’ 팝업입니다. 오늘 할 일이 없어도 마감일을 넘긴 작업이 남아 있으면 팝업 아래에 미완료 건수와 남은 시간을 표시했습니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | 가용 시간 기반 자동 일정 관리 프로그램 |
| 개발 기간 | 2026.08.10 ~ 2026.08.21 |
| 개발 인원 | 5명 |
| 배치 기준 | 요일별 가용 시간, 고정 일정, 제외 날짜, 마감일, 우선순위 |
| 담당 업무 | 카테고리 편집, 오늘 일정 시간표, 미완료 일정 마감 경고 |

## 개발 환경 / 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 개발 언어 | C#, SQL |
| 개발 환경 | Windows, Visual Studio, .NET 8 |
| 화면 구성 | Windows Forms |
| 데이터베이스 | MySQL 8, MySQL Workbench |
| 데이터베이스 연결 | MySqlConnector 2.6.1 |

## 시연 영상

[![오늘 일정과 카테고리 · 30초 미리보기](TimeBudget/docs/demo/preview.gif)](https://github.com/KimChaeYeon12/TimeBudget/releases/download/presentation/TimeBudget-focus.mp4)

전체 영상 00:00~00:30에서 오늘 일정과 카테고리 편집을 확인할 수 있습니다. 일정이 등록된 팝업 두 장은 예시 데이터를 넣어 실제 폼에서 캡처했습니다.

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 가용 시간 설정 | 요일별 작업 가능 시간, 고정 일정, 제외 날짜 관리 |
| 자동 배치 | 마감일과 우선순위를 반영한 작업 배치 및 미리보기 |
| 일정 관리 | 달력과 목록에서 일정 조회·수정 및 진행 상태 확인 |
| 카테고리 | 사용자 항목 추가, 표시 색상 변경, 비활성화 |
| 오늘 일정 | 가용 시간과 유형별 일정 요약, 미완료 작업 마감 경고 |

## 담당 기능

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 카테고리 편집 | 목록을 불러오고 추가·색상 변경·비활성화 요청을 처리합니다. | [CategoryColorForm.cs](TimeBudget/src/TimeBudget/Forms/CategoryColorForm.cs#L298) |
| 입력값 확인 | 이름과 색상 형식을 검증하고 변경 요청을 저장소 계층에 전달합니다. | [CategoryService.cs](TimeBudget/src/TimeBudget/Service/CategoryService.cs#L54) |
| 오늘 일정 요약 | 시작 시각순으로 정렬하고 자동·고정 일정별 건수와 시간을 표시합니다. | [TodayScheduleForm.cs](TimeBudget/src/TimeBudget/Forms/TodayScheduleForm.cs#L29) |
| 시간표 구성 | 일정 유형, 카테고리, 제목, 배정 시간과 완료 상태를 각 행에 표시합니다. | [TodayScheduleForm.cs](TimeBudget/src/TimeBudget/Forms/TodayScheduleForm.cs#L112) |
| 안내와 경고 | 일정이 비어 있는 경우와 마감을 넘긴 작업이 있는 경우를 구분합니다. | [TodayScheduleForm.cs](TimeBudget/src/TimeBudget/Forms/TodayScheduleForm.cs#L255) |

## 기능별 화면

<details open>
<summary><strong>1. 카테고리 관리</strong></summary>

카테고리를 추가하고 색상을 바꾼 뒤 목록에 반영된 결과입니다.

| 카테고리 목록과 추가 입력란 | 색상 선택 |
| :---: | :---: |
| ![카테고리 목록과 추가 입력란](TimeBudget/docs/demo/category.jpg) | ![색상 선택](TimeBudget/docs/demo/palette.jpg) |

| 추가한 항목 확인 | 카테고리별 색상 변경 결과 |
| :---: | :---: |
| ![추가한 항목 확인](TimeBudget/docs/demo/changed.jpg) | ![카테고리별 색상 변경 결과](TimeBudget/docs/demo/add.jpg) |

</details>

<details>
<summary><strong>2. 달력과 오늘 일정</strong></summary>

달력에서 선택한 날의 고정 일정과 자동 배치 일정을 한 시간표에 표시합니다.

| 달력과 날짜별 일정 | 자동 일정 1개와 고정 일정 1개 |
| :---: | :---: |
| ![달력과 날짜별 일정](TimeBudget/docs/demo/calendar.jpg) | ![자동 일정 1개와 고정 일정 1개](TimeBudget/docs/demo/clean.png) |

</details>

<details>
<summary><strong>3. 일정이 없는 날과 마감 경고</strong></summary>

왼쪽은 오늘 일정이 없는 경우입니다. 오른쪽에는 기한이 지난 작업 2건과 남은 작업 시간 90분이 표시됩니다.

| 오늘 일정이 없는 경우 | 마감 경고 및 남은 시간 |
| :---: | :---: |
| ![오늘 일정이 없는 경우](TimeBudget/preview.png) | ![마감 경고 및 남은 시간](TimeBudget/docs/demo/today.png) |

</details>

## 프로젝트 구조

아래 경로는 [`TimeBudget/`](TimeBudget/) 폴더를 기준으로 합니다.

| 경로 | 설명 |
| --- | --- |
| [`src/TimeBudget.sln`](TimeBudget/src/TimeBudget.sln) | 일정 관리 프로그램 솔루션 |
| [`src/TimeBudget/Forms/`](TimeBudget/src/TimeBudget/Forms/) | 카테고리 편집, 오늘 일정, 달력 화면 |
| [`src/TimeBudget/Dtos/TodayScheduleViewData.cs`](TimeBudget/src/TimeBudget/Dtos/TodayScheduleViewData.cs) | 오늘 일정 목록, 가용 시간, 마감일을 넘긴 작업의 집계 값 |
| [`src/TimeBudget/Service/CategoryService.cs`](TimeBudget/src/TimeBudget/Service/CategoryService.cs) | 카테고리 이름과 색상 검사 |
| [`src/TimeBudget/Service/ScheduleAllocationCalculator.cs`](TimeBudget/src/TimeBudget/Service/ScheduleAllocationCalculator.cs) | 가용 시간에 따른 일정 배치 계산 |
| [`src/TimeBudget/Repositories/CategoryRepository.cs`](TimeBudget/src/TimeBudget/Repositories/CategoryRepository.cs) | 카테고리 조회, 저장, 색상 변경 및 비활성화 |
| [`src/SQL/`](TimeBudget/src/SQL/) | 데이터베이스 생성과 테이블 변경 스크립트 |
| [`src/README.md`](TimeBudget/src/README.md) | 팀 프로젝트 환경 설정 및 데이터베이스 안내 |
| [`docs/demo/`](TimeBudget/docs/demo/) | 기능별 화면과 시연 영상 미리보기 |

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/tree/Release)

## 주요 코드 구성

### 카테고리 추가와 삭제

[AddAsync](TimeBudget/src/TimeBudget/Service/CategoryService.cs#L54)에서 이름 앞뒤의 공백을 제거한 뒤 길이가 1~30자인지 검사합니다. 색상은 `#RRGGBB` 형식으로 저장합니다.

삭제를 누르면 [DeactivateAsync](TimeBudget/src/TimeBudget/Service/CategoryService.cs#L68)가 해당 항목을 비활성화합니다. 목록을 다시 불러올 때는 활성 상태인 항목만 표시합니다.

### 오늘 일정의 표시 순서

[Render](TimeBudget/src/TimeBudget/Forms/TodayScheduleForm.cs#L29)는 고정 일정과 자동으로 배치한 일정을 시작 시각순으로 정렬합니다. 시작 시각이 같으면 종료 시각을 비교하고, 두 시각이 모두 같으면 제목순으로 정렬합니다. 상단에는 두 유형의 건수와 소요 시간을 따로 표시합니다.

[GetFooterHint](TimeBudget/src/TimeBudget/Forms/TodayScheduleForm.cs#L255)는 아래 순서로 안내 문구를 결정합니다. 위에서부터 처음 만족하는 조건을 적용합니다.

| 순서 | 조건 | 하단에 표시하는 내용 |
| --- | --- | --- |
| 1 | 마감일을 넘긴 미완료 일정이 있음 | 미완료 건수와 남은 작업 시간 |
| 2 | 기한을 넘긴 작업이 없고 오늘 일정도 없음 | 오늘 등록된 일정이 없습니다. |
| 3 | 기한을 넘긴 작업이 없고 오늘 일정이 있음 | 오늘 일정의 개수 |
