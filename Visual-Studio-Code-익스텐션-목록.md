## Visual Studio Code 익스텐션 목록

이 목록 중에 필수를 꼭 설치해서 팀원 간 환경이랑 코드가 통일됩니다. 작업 시작 전 설치해주세요. 선택은 그냥 추천입니다.

---

### 필수 익스텐션

*   **Salesforce Extension Pack**
    *   설명: Salesforce 개발의 핵심입니다. LWC, Apex, Aura, SOQL 등 Salesforce 개발에 필요한 모든 기본 기능을 통합 제공합니다. Salesforce CLI와 연동되어 배포, 가져오기, 디버깅 등 기본적인 개발 작업에 필수적입니다.
    *   포함 내역: `Salesforce CLI Integration`, `Apex`, `Apex Replay Debugger`, `Aura Components`, `Lightning Web Components`, `SOQL`
*   **Prettier - Code formatter**
    *   설명: **코드 일관성을 위한 필수 도구입니다.** JavaScript, HTML, CSS, Apex 등 다양한 파일 형식을 자동으로 지정된 규칙에 따라 포맷팅(들여쓰기 2칸, 따옴표 스타일, 줄바꿈 등) 해줍니다. 이 익스텐션을 사용하면 팀원 간 코드 스타일 통일에 대한 신경을 덜 수 있습니다.
*   **ESLint**
    *   설명: JavaScript 코드의 잠재적 오류, 비권장 패턴, 문법적 문제를 실시간으로 잡아줍니다. LWC 개발 시 LWC 프레임워크의 베스트 프랙티스(예: `no-async-operation`, `no-new` 등)를 준수하는 데 큰 도움을 줍니다.
*   **EditorConfig for VS Code**
    *   설명: 프로젝트 `.editorconfig` 파일에 정의된 코딩 스타일 규칙(들여쓰기 크기, 스페이스/탭 사용 등)을 자동으로 VS Code에 적용하여, 모든 팀원이 동일한 에디터 설정으로 작업할 수 있게 합니다.

---

### 선택 익스텐션

*   **GitLens — Git supercharged**
    *   설명: VS Code에 Git 기능을 강력하게 확장합니다. 코드 라인별 변경 이력(blame), 커밋 상세 정보, 브랜치 및 태그 관리 등을 시각적으로 쉽게 확인할 수 있어 팀 프로젝트 협업에 매우 유용합니다.
*   **vscode-icons**
    *   설명: 파일 탐색기에서 파일 타입별로 아이콘을 표시하여 프로젝트 구조를 시각적으로 빠르게 인지하고 파일을 찾는 데 도움을 줍니다.
*   **Path Intellisense**
    *   설명: 파일 경로 자동 완성을 제공하여 `import` 문이나 이미지 경로 등을 입력할 때 오타를 줄이고 작업 속도를 향상시킵니다.
*   **Code Spell Checker**
    *   설명: 코드, 주석, 문자열 리터럴 등에서 영어 철자 오류를 검사하고 하이라이트 해줍니다. 코드 가독성과 문서화 품질 유지에 도움이 됩니다.
*   **TODO Highlight**
    *   설명: 코드 내에 `TODO`, `FIXME` 등 특정 키워드를 강조하여 표시해 줍니다. 개발 중 처리해야 할 부분이나 수정이 필요한 부분을 쉽게 찾고 관리하는 데 유용합니다.

---