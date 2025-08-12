# 📅 Salesman's Calendar 프로젝트 소개 위키 페이지

## 프로젝트 소개
Salesman's Calendar 프로젝트는 세일즈맨의 개인 일정 및 영업 활동을 효율적으로 관리하기 위해 Salesforce Lightning Web Components(LWC) 기반으로 개발된 지능형 달력 애플리케이션입니다. 본 프로젝트는 FullCalendar 라이브러리와 Salesforce Platform의 강력한 기능을 결합하여, 사용자가 직관적인 드래그 앤 드롭 방식으로 일정을 관리하고, 각 활동에 따른 비용을 체계적으로 기록할 수 있도록 설계되었습니다.

## 프로젝트 특징 및 기능

*   **직관적인 달력 UI**: `FullCalendar` 라이브러리를 활용하여 월별, 주별, 일별 활동을 시각적으로 명확하게 파악할 수 있는 달력 인터페이스를 제공합니다.
*   **아이콘 기반 활동 관리**: 휴가, 병가, 교육, 출장 등 개인 활동 유형을 나타내는 아이콘을 좌측 패널에 배치하고, 해당 아이콘을 달력으로 드래그 앤 드롭하여 손쉽게 일정을 생성할 수 있습니다.
*   **유연한 일정 생성/수정 모달**:
    *   일정 생성 및 수정 시 사용되는 모달 팝업은 `SLDS` 가이드라인을 준수하며 사용자 친화적으로 설계되었습니다.
    *   이벤트명, 시작/종료 일시, 장소, WhatId(관련 대상 ID: 거래처, 기회 등), WhoId(담당자 ID: 연락처, 리드 등)를 입력할 수 있습니다.
    *   비용 종류(커스텀 Picklist) 및 비용 금액 입력 필드를 포함하며, 숫자 형식 유효성 검사를 지원합니다.
*   **Salesforce 데이터 연동**:
    *   `Apex` 컨트롤러를 통해 Salesforce의 `Event` SObject와 직접 연동하여 일정을 조회하고 저장합니다.
    *   기존 일정을 클릭, 드래그, 리사이즈하여 날짜나 기간을 수정하면 Salesforce에 즉시 반영됩니다.
    *   `WhatId`와 `WhoId` 필드에 대한 강력한 유효성 검사 로직이 LWC와 Apex 양쪽에서 구현되어 데이터 무결성을 보장합니다.
*   **비용 요약 및 보고서 기능 (계획)**:
    *   (추후 구현 예정) 월별 이벤트에 대한 비용 종류별 요약 패널 및 매트릭스 형태의 보고서 화면을 통해 세일즈 활동 비용을 분석할 수 있습니다.

## 기술 스택
본 프로젝트는 다음과 같은 기술 스택을 사용합니다:

*   **프론트엔드**: Salesforce Lightning Web Components (LWC), JavaScript, HTML5, CSS3, `FullCalendar.js` (Static Resource), Salesforce Lightning Design System (SLDS)
*   **백엔드**: Salesforce Apex
*   **데이터베이스**: Salesforce Standard Object (`Event`)

## 시스템 요구사항
본 프로젝트는 Salesforce Lightning Experience 환경에서 개발 및 실행되며, Salesforce Developer Edition 또는 Sandbox Org가 필요합니다. LWC 개발을 위해 Visual Studio Code (VS Code)와 Salesforce CLI가 설치되어 있어야 합니다.

## 팀 멤버 및 역할
*(이 섹션에는 프로젝트 팀 멤버의 이름과 각자의 역할을 기입해 주세요.)*

## 설치 및 실행 방법
프로젝트의 설치 및 실행에 대한 상세한 지침은 본 위키 페이지의 "설치 및 실행" 섹션을 참조하시기 바랍니다. 이 섹션에는 Salesforce DX 프로젝트 설정, 종속성 배포 (Static Resource 포함), 컴포넌트 배포, 그리고 Salesforce Org 및 브라우저 캐시 클리어링에 대한 지침이 포함됩니다.

## 프로젝트 구조 및 ERD
프로젝트의 폴더 구조 및 ERD(Entity Relationship Diagram)는 위키 페이지의 해당 섹션에서 자세히 설명합니다. 이는 프로젝트의 구조적 이해를 돕고, 데이터 모델 간의 관계를 명확히 파악할 수 있도록 합니다.

## 기타 정보
위키 페이지의 각 섹션은 프로젝트 참여자들에게 유용한 리소스를 제공하기 위해 설계되었습니다. 프로젝트에 대한 보다 깊은 이해를 원하시는 분은 각 섹션을 참조하여 추가 정보를 얻으시기 바랍니다.