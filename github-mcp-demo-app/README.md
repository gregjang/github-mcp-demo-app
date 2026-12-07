# github-mcp-demo-app

GitHub MCP(Model Context Protocol) 서버로 이슈 확인, 브랜치 생성, 변경 사항 반영 같은 GitHub 작업을 자동화하는 흐름을 연습하기 위한 최소 규모의 데모 저장소입니다.

애플리케이션 코드가 없는 단순한 저장소라서, 이슈 하나를 읽고 → 브랜치를 만들고 → 파일을 수정하는 과정을 부담 없이 시험해 볼 수 있습니다. 별도의 프레임워크, 빌드 도구, 외부 의존성은 사용하지 않습니다.

## 사용 방법

별도의 설치나 빌드 과정은 없습니다.

1. 저장소를 클론합니다.
   ```bash
   git clone https://github.com/gregjang/github-mcp-demo-app.git
   cd github-mcp-demo-app
   ```
2. 파일 내용을 확인합니다.
   ```bash
   cat file.txt
   ```
   `"Hello, World!"`가 출력되면 정상입니다.

### 작업 흐름 예시

이슈 하나를 처리하는 일반적인 순서는 다음과 같습니다.

1. GitHub MCP로 이슈 내용을 확인합니다.
2. `종류/이슈번호-설명` 형식으로 브랜치를 만듭니다. 예: `docs/3-add-readme-project-description`
3. 필요한 파일을 수정하고 커밋합니다.
4. 브랜치를 푸시하고 Pull Request를 엽니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `README.md` | 프로젝트 소개, 사용 방법, 파일 구성을 설명하는 이 문서입니다. |
| `file.txt` | `"Hello, World!"`가 들어 있는 샘플 텍스트 파일입니다. 수정과 커밋을 연습하는 대상으로 쓰입니다. |
