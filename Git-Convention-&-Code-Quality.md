## Git Convention

### 브랜치명 규칙
**브랜치명 형식**
```text
라벨명/Jira번호-기능명
```

**예시**

- `chore/FBE-1-deploy`
- `feat/FBE-12-social-login`
- `fix/FBE-25-image-upload`
- `refactor/FBE-31-image-service`

**번호 규칙**
- Jira 티켓이 있으면 Jira 번호(`FBE-숫자`)를 사용합니다.
- Claude 아키텍처 리뷰 Issue(`claude-review` 라벨)를 해결하는 브랜치는 GitHub 이슈 번호를 사용합니다. (예: `fix/12-member-event-exception-handling`)
- 연결할 티켓이 없는 작업은 `NO-ISSUE`를 사용합니다. (예: `fix/NO-ISSUE-dockerignore-port-out`)
- 기능명은 영문 소문자와 하이픈(`-`)으로 작성합니다.

#### Branch Label

| Label | 설명 | 예시 |
| --- | --- | --- |
| `feat` | 새로운 기능 구현 | `feat/FBE-12-social-login` |
| `fix` | 버그 및 오류 수정 | `fix/FBE-25-image-upload` |
| `refactor` | 기능 변경 없는 코드 구조 개선 | `refactor/FBE-31-image-service` |
| `test` | 테스트 코드 추가·수정 | `test/FBE-40-member-service-test` |
| `build` | 빌드 설정, 의존성, Gradle 관련 작업 | `build/FBE-41-jacoco-aggregate` |
| `ci` | CI/CD 파이프라인, 배포 스크립트 | `ci/FBE-42-docker-build-check` |
| `chore` | 설정, 환경 구성 및 기타 작업 | `chore/FBE-1-deploy` |
| `docs` | 문서작업 | `docs/FBE-1-docs` |


#### Branch Flow
```text
    작업 브랜치 → dev → main
```
- 기능 개발은 작업 목적에 맞는 별도 브랜치에서 진행합니다.
- 개발이 완료되면 `dev` 브랜치를 대상으로 Pull Request를 생성합니다.
- `dev`에서 검증된 변경 사항은 Pull Request를 통해 `main`으로 병합합니다.
- `main`, `dev` 브랜치에는 직접 Push하지 않고 Pull Request를 통해 변경 사항을 반영합니다.
  - 예외: 병합 후 아키텍처 검증 보고서(`.claude/reports/**`)는 `framey-report-bot`이 `dev`에 직접 커밋합니다. (ruleset bypass 등록 계정, 커밋 메시지 `docs(review): PR #N architecture review`)
- `dev` 브랜치에 push(병합)되면 dev 서버에 자동 배포됩니다.

### 커밋 메시지 규칙

**커밋 메시지 형식**

```text
라벨명: 구현 내용`
```
**예시**

- `chore: 개발 환경 세팅`
- `feat: 소셜 로그인 구현`
- `fix: 이미지 업로드 오류 수정`
- `refactor: 이미지 처리 로직 분리`
- `test: MemberTest 단위 테스트 추가`
- `ci: PR CI에 Docker 이미지 빌드 검증 추가`

#### Commit Label

| Label | 설명 |
| --- | --- |
| `feat` | 새로운 기능 구현 |
| `fix` | 버그 및 오류 수정 |
| `refactor` | 기능 변경 없는 코드 리팩토링 |
| `test` | 테스트 코드 추가·수정 |
| `build` | 빌드 설정, 의존성, Gradle 관련 작업 |
| `ci` | CI/CD 파이프라인, 배포 스크립트 |
| `chore` | 설정, 개발 환경 등 기타 작업 |
| `docs` | 문서작업 |

- 제목은 `라벨: 내용` 한 줄로 작성합니다.
- 자동 생성 커밋은 예외입니다. Claude 워크플로우가 만드는 `docs(review): ...`, `docs(compound): ...` 형식은 그대로 둡니다.
- 커밋 본문에는 해당 커밋에서 구현하거나 변경한 내용을 구체적으로 작성합니다.

**예시**
```text
    chore: 개발 환경 세팅

    * 멀티 모듈 구조 구성
    * 공통 설정 추가
    * 개발 환경 관련 설정 적용
```

하나의 커밋에는 가능한 한 하나의 목적을 가진 변경 사항을 포함합니다.

#### 로컬 검증 (Git Hooks)

- 커밋/푸시 시 `.githooks/`의 훅이 자동으로 실행됩니다. (Gradle 빌드 시 `core.hooksPath`가 자동 설정되며, 수동 설정은 `./gradlew installGitHooks`)
  - `pre-commit`: staged `.java` 파일이 속한 모듈의 Checkstyle 검사
  - `pre-push`: `dev`/`main` push는 `./gradlew clean check`, 그 외 브랜치는 `./gradlew check` (테스트용 DB·RabbitMQ를 Docker로 자동 기동하므로 Docker 실행 필요)
- PR 생성 전에 `./gradlew check`가 로컬에서 통과해야 합니다. (Checkstyle violation 0건)
- `--no-verify` 우회는 긴급한 경우에만 사용합니다.

### Pull Request & Review Convention

`dev`, `main` 브랜치에 병합되기 전에 다른 팀원의 검토를 거쳐야 합니다.

#### PR 작성

- PR 본문은 `.github/pull_request_template.md`를 따릅니다. (Jira 번호/링크, 작업 내용, Test Plan, Follow-up Tasks, 리뷰 요구사항)
- Claude Issue(`claude-review`)를 해결하는 PR은 본문에 `Closes #이슈번호`를 포함하고, 같은 PR에서 `claude-review-docs/plans/*.md`와 `claude-review-docs/solutions/**/*.md` 기록을 함께 커밋합니다. (누락 시 Compound Engineering 검증 실패)

#### Merge 조건

| Rule | 적용 내용 |
| --- | --- |
| Pull Request | `dev`, `main` 변경 사항은 PR을 통해 병합 |
| Required Approvals | **2명 이상의 Approve 필요** |
| Stale Approval | 승인 이후 새로운 Commit이 Push되면 기존 승인 무효화 |
| Conversation Resolution | Review Conversation이 모두 Resolve되어야 Merge 가능 |
| Force Push | 보호 브랜치의 Force Push 제한 |
| Branch Delete | `main`, `dev` 브랜치 임의 삭제 제한 |

#### 자동 검증 (PR CI)

`dev` 대상 PR에서 아래 검증이 자동 실행되며, 실패하면 병합할 수 없습니다.

| 검증 | 내용 |
| --- | --- |
| Build & Test | `./gradlew clean build` (Checkstyle + JUnit + ArchUnit) |
| Docker Build | member / collage / archive 이미지 빌드 검증 |
| SonarCloud | Quality Gate 통과 필수 |
| CodeRabbit | 코드 정확성 자동 리뷰 (Approve 2명 규칙의 인원에는 포함하지 않음) |

- 현재 PR CI는 `dev` 대상 PR에서만 실행됩니다. `main` 대상 PR은 `dev`에서 검증된 변경을 병합하는 용도입니다.

#### 병합 후 자동 처리

- `dev` 병합 시 dev 서버에 자동 배포되고, Claude가 해당 PR의 아키텍처를 사후 검증해 `.claude/reports/pr-{N}-review.md` 보고서와 Issue를 생성합니다. (배포를 차단하지 않음)

## Code Qualit

### Checkstyle

> 팀원마다 코드 스타일이 달라지는 것을 방지하고 일관된 Java 코드 스타일을 유지하기 위해 **Checkstyle**을 적용하고있습니다
**Naver Java Coding Convention**을 기반으로 하며, 멀티 모듈 전체에 동일한 규칙을 적용합니다.

#### Checkstyle 주요 검사 항목

| Category | 적용 규칙 |
| --- | --- |
| File | UTF-8, LF 개행, 파일 마지막 개행 필수 |
| Line | 최대 120자, 줄 끝 불필요한 공백 금지 |
| Naming | 클래스 PascalCase, 메서드/변수 camelCase, 패키지 소문자 |
| Import | `*` Import 금지, Import 순서 및 그룹 통일 |
| Declaration | 파일당 Top-Level Class 1개, 변수 개별 선언 |
| Indentation | Tab 기반 들여쓰기, Tab Width 4 |
| Braces | K&R Style, `if` / `for` / `while` 중괄호 필수 |
| Line Wrapping | 콤마, 연산자, Method Chaining 등의 줄바꿈 위치 통일 |
| Whitespace | 연산자, 키워드, 콤마, 콜론 등의 공백 규칙 통일 |
| Method | 메서드 사이 빈 줄 적용 |
