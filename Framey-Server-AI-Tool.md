## AI 기반 개발 및 엔지니어링 자동화 체계

### Overview
> AI를 단순한 코드 생성 도구로 사용하는 것을 넘어, 개발 지원, 코드 리뷰, 아키텍처 검증 및 프로젝트 지식 축적에 활용하고 있습니다. <br>
> 각 AI 도구의 역할과 실행 시점을 분리하여 중복 검토를 줄이고, 개발 과정에서 발견한 문제와 해결 방법을 이후 개발 및 리뷰에 재사용할 수 있도록 구성되어 있습니다.

- 프로젝트 아키텍처 및 코드 작성 규칙의 일관성 유지
- PR 단계에서 코드 및 설정 오류 조기 발견
- 정적 분석만으로 검증하기 어려운 아키텍처 문제 발견
- 반복적으로 발생하는 문제의 추적 및 관리
- 문제 해결 경험을 프로젝트 지식으로 축적

#### 전체 도구 구성
| 도구 | 주요 역할 | 실행 시점 | 실행 방식 |
| --- | --- | --- | --- |
| Claude Code | 기능 개발 및 프로젝트 규칙 기반 구현 지원 | 로컬 개발 중 | 작업 담당자 호출 |
| CodeRabbit | 코드 및 설정 변경 사항 검토 | PR 생성 및 갱신 | 자동 |
| Claude Architecture Review | 아키텍처 및 설계 검토 | `dev` PR 병합 이후 | 자동 |
| Claude Compound | 문제 해결 경험 문서화 | 개선 PR 작성 이후 | 작업 담당자 호출 |
| Compound Badge | 문제 해결 기록 및 지식 축적 여부 검증 | PR 생성 및 갱신 | 자동 |

Compound Engineering은 개별 AI 모델이나 코드 리뷰 도구가 아니라, 개발 과정에서 얻은 지식을 축적하고 이후 작업에 재사용하는 개발 방법론입니다. <br>
FRAMEY에서는 Claude Code, 프로젝트 지침, GitHub Actions 및 문서 검증 스크립트를 통해 이를 구현합니다.

#### 코드 품질 검증 도구
| 도구 | 역할 | 검증 방식 |
| --- | --- | --- |
| Checkstyle | 코드 컨벤션 검증 | 정적 규칙 검사 |
| ArchUnit | 아키텍처 및 의존성 규칙 검증 | 구조적 규칙 검사 |
| JUnit | 기능 및 비즈니스 로직 검증 | 테스트 실행 |
| JaCoCo | 테스트 커버리지 측정 | 실행 코드 범위 분석 |
| SonarCloud | 코드 품질, 버그, 보안 및 커버리지 분석 | 정적 분석 및 Quality Gate |
| Docker 이미지 빌드 | 배포용 이미지 빌드 가능 여부 검증 | 서비스별 `docker build` |
| 인프라 회귀 테스트 | 배포 스크립트 및 워크플로우 검증 | Python 테스트 및 Shell 문법 검사 |

- PR CI의 `CI Required` 체크가 애플리케이션 검증, Docker 이미지 빌드, 인프라 검증 결과를 집계
- SonarCloud Quality Gate가 실패하면 PR CI도 실패
- 기계적으로 검증할 수 있는 규칙은 코드 품질 검증 도구가 담당
- 설계 의도나 도메인 책임처럼 의미적 판단이 필요한 영역은 AI 리뷰와 작업 담당자 및 팀원 검토가 필요

#### Git Hooks
| Hook | 검증 내용 |
| --- | --- |
| `pre-commit` | staged Java 파일이 속한 모듈의 Checkstyle (설정 파일 변경 시 전체 모듈) |
| `pre-push` | 작업 트리 확인, 테스트 인프라(PostgreSQL, RabbitMQ, Redis) 기동, `check` (`dev`/`main`은 `clean check`) |

### Claude Code
- Claude Code는 로컬 개발 과정에서 프로젝트의 아키텍처, 코드 작성 규칙 및 기존 구현 방식을 참고하여 개발을 지원
- 일반적인 코드 생성뿐만 아니라 FRAMEY의 프로젝트 규칙에 맞는 코드 작성, 설계 검토, 리팩터링 및 테스트 작성에 활용

#### 프로젝트 설정 구조
```text
├── CLAUDE.md
├── COMPOUND_ENGINEERING.md
├── .claude/
│   ├── commands/
│   │   ├── new-api.md
│   │   ├── add-error-code.md
│   │   ├── deploy-check.md
│   │   └── pr-verify.md
│   ├── skills/
│   │   ├── api-design/
│   │   │   └── SKILL.md
│   │   ├── domain-design/
│   │   │   └── SKILL.md
│   │   ├── persistence/
│   │   │   └── SKILL.md
│   │   ├── inter-service-communication/
│   │   │   └── SKILL.md
│   │   └── compound-knowledge/
│   │       └── SKILL.md
│   └── reports/
└── docs/
    ├── claude-review-docs/
    │   ├── plans/
    │   └── solutions/
    └── guide-docs/
        ├── common-docs/
        └── infrastructure-docs/
```

#### CLAUDE.md
`CLAUDE.md`는 Claude Code가 프로젝트를 이해하고 개발 규칙을 참고하기 위한 핵심 지침 파일입니다.

| 관리 영역 | 주요 내용 |
| --- | --- |
| 프로젝트 구조 | Gradle 멀티모듈 및 서비스별 책임 |
| 아키텍처 | 계층별 책임 및 의존 방향 |
| 도메인 설계 | Entity 작성 방식 및 도메인 규칙 |
| 서비스 간 통신 | 이벤트 계약 및 의존성 관리 |
| 인증 및 보안 | 토큰 발급과 검증의 책임 분리, 세션 확인 |
| 데이터베이스 | JPA 및 Flyway 관리 규칙 |
| 예외 처리 | 공통 응답, ErrorCode, ErrorType 작성 기준 |
| 로깅 | traceId 및 로그 작성 규칙 |
| 테스트 | 단위, 통합, 아키텍처 테스트 기준 |
| CI/CD | 코드 검증 및 배포 정책 |
| Compound Engineering | 문제 해결 경험 및 개발 규칙 축적 |

- 로컬 Claude Code뿐만 아니라 병합 이후 실행되는 Claude Architecture Review에서도 해당 파일을 검토 기준으로 활용
- `CLAUDE.md`를 변경하는 것은 단순한 문서 수정이 아니라, 이후 AI 개발 및 리뷰의 판단 기준을 변경하는 작업
- Architecture Review는 병합 직전 base 커밋의 지침을 사용하므로, 변경한 지침은 다음 PR 리뷰부터 적용

#### Skills
- Skills는 특정 개발 영역에 필요한 세부 규칙과 검토 기준을 관리
- `CLAUDE.md`가 프로젝트 전반의 공통 지침을 제공한다면, Skills는 작업 유형에 따른 구체적인 개발 기준을 제공

| Skill | 역할 |
| --- | --- |
| `api-design` | Controller, Service, DTO, 예외 처리 및 API 규칙 검토 |
| `domain-design` | Entity와 도메인 모델, 패키지 규칙, 아키텍처 위반 검토 |
| `persistence` | Repository Port, Persistence Adapter, 트랜잭션 경계 검토 |
| `inter-service-communication` | HTTP 통신, RabbitMQ 메시징, 서비스 경계 및 신뢰성 검토 |
| `compound-knowledge` | 문제 해결 경험의 문서화 및 재사용 규칙 관리 |

각 Skill은 다음 경로에서 관리합니다.

```text
.claude/skills/{skill-name}/SKILL.md
```

#### Commands

| 명령어 | 역할 | 설정 파일 |
| --- | --- | --- |
| `/new-api` | 아키텍처 규칙에 맞춘 신규 API 구현 (테스트 및 검증 포함) | `new-api.md` |
| `/add-error-code` | 서비스별 ErrorCode 추가 | `add-error-code.md` |
| `/deploy-check` | 변경 파일 기준 `dev` 재배포 대상 분석 | `deploy-check.md` |
| `/pr-verify` | PR 영향 분석, 아키텍처 검증, 보고서 및 Issue 후보 생성 | `pr-verify.md` |

- Commands는 반복적으로 수행하는 개발 작업의 절차를 정의
- 명령별로 작업 절차와 필요한 도구 사용 범위를 정의

### CodeRabbit
- CodeRabbit은 PR 단계에서 변경된 코드와 설정 파일을 검토하는 AI 기반 코드 리뷰 도구
- 주요 역할은 코드 및 설정의 정확성을 검토하고, 병합 이전에 잠재적인 문제를 발견할 수 있도록 지원

#### 실행 설정

| 항목 | 설정 |
| --- | --- |
| 실행 방식 | GitHub App |
| 대상 브랜치 | `dev`, `main` |
| 자동 리뷰 | 활성화 |
| 증분 리뷰 | 활성화 |
| 리뷰 프로필 | `chill` |
| 리뷰 언어 | 한국어 |
| 변경 요청 기능 | 비활성화 |
| PR 종료 시 리뷰 중단 | 활성화 |

**증분 리뷰는 PR에 새로운 커밋이 추가되었을 때 변경된 내용을 중심으로 추가 검토하는 방식입니다.**

- 변경 파일 수가 플랜 한도(무료 한도 100개)를 넘으면 리뷰를 건너뛰므로 PR을 작게 나눠 작성
- 문서(`docs/`), 환경변수 예시(`framey-env/`), 인프라 테스트, Swagger 설정, 리뷰 보고서, 빌드 산출물 등은 리뷰 대상에서 제외

**관련 파일**

```text
.coderabbit.yaml
.github/pull_request_template.md
```

#### 연동 분석 도구

| 도구 | 검증 대상 | 사용 여부 |
| --- | --- | --- |
| ShellCheck | Shell Script 오류 | 사용 |
| Hadolint | Dockerfile 작성 규칙 | 사용 |
| Gitleaks | 민감 정보 노출 | 사용 |
| GitHub Checks | GitHub 검증 결과 확인 | 사용 |
| Yamllint | YAML 문법 및 작성 규칙 | 비활성화 |
| Checkov | 인프라 설정 및 보안 | 비활성화 |
| Markdownlint | Markdown 작성 규칙 | 비활성화 |

#### 주요 검토 영역

| 대상 | 검토 내용 |
| --- | --- |
| Java | 런타임 오류, 예외 및 리소스 처리, 동시성, 인증·인가, 핵심 테스트 누락 |
| SQL | Flyway 마이그레이션의 데이터 안전성 |
| GitHub Actions | 권한, 시크릿 노출, 실패 처리, 검증 우회 가능성 |
| 자동화 스크립트 | 종료 코드, 입력 검증, 동시 실행, 시크릿 노출 |
| 인프라 설정 | Compose 의존성, 포트, Health Check, 외부 공개 범위 |
| AI 지침 문서 | 경로 및 명령어의 사실 정확성 |

CodeRabbit은 구현의 정확성에 중점을 둡니다. 스타일은 Checkstyle, 미사용 선언은 SonarCloud, 설계 및 아키텍처의 의미적 판단은 Claude Architecture Review가 담당합니다.

#### 리뷰 결과 활용
| 결과물 | 활용 방법 |
| --- | --- |
| PR 인라인 코멘트 | 특정 코드의 문제 확인 및 수정 |
| PR 리뷰 | 변경 사항에 대한 종합 검토 |
| PR 요약 | 작업 내용 및 변경 범위 파악 |
| 리뷰 코멘트 이력 | 병합 이후 Claude Architecture Review의 분석 자료 |

- CodeRabbit의 리뷰 결과는 PR 단계에서만 사용하고 끝나는 것이 아니라, 병합 이후 Claude의 아키텍처 분석에도 활용
- 변경 요청(Request Changes)을 사용하지 않으며, 병합 조건은 GitHub Ruleset 및 브랜치 보호 설정에 따라 결정

### Claude Architecture Review
- Claude Architecture Review는 정적 분석 도구만으로 판단하기 어려운 설계 및 아키텍처 문제를 발견하기 위한 사후 검토 체계
- 단순한 코드 스타일보다 다음과 같은 영역을 중점적으로 검토

| 검토 영역 | 주요 내용 |
| --- | --- |
| 도메인 경계 | 서비스 및 도메인의 책임 분리 |
| 도메인 모델 | 도메인 객체의 책임 및 상태 관리 |
| 의존성 | 계층 및 서비스 간 의존 방향 |
| 트랜잭션 | 트랜잭션 경계와 데이터 변경 일관성 |
| API 계약 | 요청 및 응답 구조의 호환성 |
| 이벤트 계약 | 이벤트 구조 및 서비스 간 호환성 |
| 예외 처리 | 프로젝트 예외 처리 정책 준수 |
| 데이터 일관성 | 서비스 간 데이터 정합성 |
| 테스트 | 주요 비즈니스 시나리오의 테스트 누락 |
| 변경 영향 | 다른 모듈 및 기능에 미치는 영향 |

#### 실행 조건

| 항목 | 설정 |
| --- | --- |
| 워크플로우 | `Claude Review` |
| 대상 브랜치 | `dev` |
| 실행 이벤트 | PR `closed` |
| 추가 조건 | `merged == true` |
| 제외 대상 | Dependabot PR, 문서 전용 PR |
| 실행 모델 | 기본 `claude-haiku-4-5` (`CLAUDE_REVIEW_MODEL`로 변경) |
| 최대 실행 턴 | 기본 40 (`CLAUDE_REVIEW_MAX_TURNS`로 변경) |
| 실행 환경 | GitHub Actions |
| 배포 차단 | 하지 않음 |

- Claude Architecture Review는 PR 병합 이후 자동으로 실행
- DEV 배포와는 독립적으로 실행되며, 배포는 리뷰 완료를 기다리지 않음
- 따라서 리뷰 결과에 따라 이미 병합되었거나 배포 중인 코드에서 개선 사항이 발견될 수 있음

**관련 파일**

```text
.github/workflows/ai-architecture-review.yml
.claude/commands/pr-verify.md
.github/scripts/ai/review/prepare-analysis.py
.github/scripts/ai/review/validate-issues.py
.github/scripts/ai/review/publish-issues.sh
```

#### 분석에 사용하는 정보
Claude는 PR 변경 코드뿐만 아니라 기존 프로젝트 규칙과 다른 검증 도구의 결과를 함께 참고합니다.

| 입력 정보 | 활용 목적 |
| --- | --- |
| PR Diff | 변경된 코드 및 설정 분석 |
| 변경 파일 목록 | 영향 범위 파악 |
| 병합 커밋의 소스 코드 | 기존 구현과 변경 사항 비교 |
| CodeRabbit 코멘트 | 기존 리뷰에서 발견된 문제 확인 |
| SonarCloud PR 이슈 | 정적 분석 결과 참고 |
| CI 검사 결과 | Checkstyle, JUnit, ArchUnit 등의 검사 범위 확인 |
| 기존 `claude-review` Issue | 반복 문제 및 중복 Issue 확인 |
| `CLAUDE.md` | 프로젝트 공통 규칙 확인 |
| `SKILL.md` | 작업 영역별 세부 검토 기준 확인 |
| `pr-verify.md` | 아키텍처 리뷰 수행 절차 |

- 분석에 필요한 자료는 `.analysis/` 경로에 수집
- 지침 파일은 PR이 아닌 병합 직전 base 커밋의 것을 사용하며, 변경 파일과 관련된 지침만 포함
- Diff는 크기 상한 안에서 운영 코드, 설정, 테스트 순으로 포함

#### 워크플로우 실행 과정
Claude Architecture Review는 대상 판정, 분석, 보고서 발행, Issue 발행의 네 가지 Job으로 구성됩니다.

| 단계 | Job | 작업 내용 |
| --- | --- | --- |
| 1 | `gate` | 분석 대상 PR 판정 |
| 2 | `analyze` | PR 병합 커밋 Checkout |
| 3 | `analyze` | PR Diff 및 기존 리뷰 정보 수집 |
| 4 | `analyze` | 프로젝트 규칙 및 아키텍처 분석 |
| 5 | `analyze` | 리뷰 보고서 및 Issue 후보 생성 |
| 6 | `analyze` | Issue 근거, 결과 스키마 및 파일 변경 검증 |
| 7 | `analyze` | 분석 결과 Artifact 저장 |
| 8-A | `publish-report` | 리뷰 보고서를 `dev` 브랜치에 반영 |
| 8-B | `publish-issues` | 개선 Issue 생성 또는 기존 Issue 갱신 |

**보고서 발행과 Issue 발행은 분석 결과를 기반으로 각각 수행합니다.**

#### 리뷰 보고서 관리

PR 단위의 아키텍처 분석 결과는 다음 경로에 저장합니다.

```text
.claude/reports/pr-{PR번호}-review.md
```

**보고서 활용 목적**
- PR 변경 사항의 아키텍처 영향 기록
- 주요 설계 및 구현 문제 확인
- 개선 사항 및 검토 근거 보존
- 이후 개발 및 리팩터링 시 참고

- 보고서는 GitHub App(Framey Report Bot) 토큰을 사용해 `dev` 브랜치에 직접 반영
- 보고서만 변경된 커밋은 DEV 배포 대상에서 제외

#### 개선 Issue 관리
Claude가 발견한 개선 사항은 GitHub Issue로 등록합니다.

| 항목 | 관리 방식 |
| --- | --- |
| Issue 제목 | `[CLAUDE-REVIEW]` 접두사 |
| 주요 라벨 | `FIX`, `claude-review` |
| 중복 식별 | `claude-dedup` 마커 |
| 재발 기록 | `claude-occurrence` 마커 |

동일한 문제가 반복적으로 발견되더라도 무조건 새로운 Issue를 생성하지 않습니다.

| 기존 Issue 상태 | 처리 방식 |
| --- | --- |
| 동일한 Issue 없음 | 신규 Issue 생성 |
| 동일한 Issue가 열려 있음 | 재발견 코멘트 추가 |
| 동일한 Issue가 닫혀 있음 | `critical`, `major` 문제인 경우 재오픈 |
| 동일한 재발 기록 존재 | 중복 코멘트 방지 |

이러한 방식으로 PR 단위의 리뷰를 넘어 반복적으로 발생하는 문제를 지속적으로 추적합니다. <br>
AI가 생성한 Issue는 개선 후보이며, 실제 문제 여부와 해결 우선순위는 작업 담당자가 검토해야 합니다.

#### 분석 권한 및 결과 검증
Claude의 분석 작업과 GitHub에 결과를 반영하는 작업을 분리합니다.

| 구분 | 허용 범위 |
| --- | --- |
| 코드 분석 | `Read`, `Grep`, `Glob` |
| 분석 결과 작성 | `.analysis/` 내부 파일 |
| Shell 실행 | 허용하지 않음 |
| 직접적인 네트워크 도구 사용 | 허용하지 않음 |
| 소스 코드 수정 | 허용하지 않음 |
| CI/CD 설정 수정 | 허용하지 않음 |
| 보고서 반영 | 별도의 Publish Job |
| Issue 생성 | 별도의 Publish Job |

분석 완료 후 다음 항목을 검증합니다.

- 필수 결과 파일 생성 여부
- `issues.json`의 필수 필드 및 스키마
- Issue가 가리키는 파일과 근거 라인이 병합 커밋의 코드와 일치하는지
- `dedup_key` 중복 여부
- Git 추적 파일 변경 여부
- 허용 경로 외 신규 파일 생성 여부

이 검증은 결과물의 형식, 근거 위치, 변경 범위를 확인하기 위한 것입니다. AI가 작성한 분석 내용의 판단까지 보장하는 것은 아닙니다.

### Compound Engineering
- Compound Engineering은 개발 과정에서 얻은 경험과 지식을 축적하여 이후 개발 작업에 재사용하는 개발 방식
- 문제를 해결하는 것에서 작업을 종료하지 않고, 발생 원인과 해결 방법을 기록하여 동일한 문제가 반복되지 않도록 함
- FRAMEY에서는 Claude Architecture Review에서 발견된 문제를 해결하는 과정에 Compound Engineering을 적용

#### 문제 해결 및 지식 축적 과정

| 단계 | 작업 | 결과 |
| --- | --- | --- |
| 1. Identify | Claude Architecture Review에서 문제 발견 | 개선 Issue 생성 |
| 2. Plan | 문제 원인 분석 및 해결 계획 작성 | Plan 문서 |
| 3. Work | 코드 수정 및 테스트 작성 | 개선 코드 |
| 4. Review | PR CI 및 코드 리뷰 수행 | 해결 내용 검증 |
| 5. Compound | 해결 방법과 재사용 가능한 지식 기록 | Solution 문서 |
| 6. Apply | 재사용 가능한 규칙을 프로젝트 지침에 반영 | `CLAUDE.md`, `SKILL.md` |
| 7. Reuse | 이후 개발 및 리뷰에서 축적된 지식 활용 | 반복 문제 예방 |

**위 단계는 프로젝트의 문제 해결 및 지식 축적 흐름을 설명한 것이며, 모든 단계가 개별 자동화 워크플로우로 강제되는 것은 아닙니다.**

#### 지식 관리 구조

```text
docs/claude-review-docs/
├── plans/
│   └── {slug}.md
└── solutions/
    └── {category}/
        └── {slug}.md
```

| 구분 | 역할 |
| --- | --- |
| `plans/` | 문제 분석 및 해결 계획 기록 |
| `solutions/` | 실제 해결 방법 및 재사용 가능한 지식 기록 |
| `CLAUDE.md` | 프로젝트 전반에 적용되는 공통 규칙 |
| `SKILL.md` | 특정 개발 영역에 적용되는 세부 규칙 |

- `category`: `architecture`, `domain`, `api`, `persistence`, `event`, `test`, `security`, `infrastructure`
- 모든 해결 경험을 프로젝트 공통 규칙으로 등록하지는 않음
- 다른 기능이나 서비스에서도 반복적으로 적용할 가치가 있는 지식을 선별하여 공통 규칙으로 승격

#### 지식 승격 기준

| 지식 유형 | 관리 위치 |
| --- | --- |
| 특정 Issue의 발생 원인 및 해결 방법 | `solutions/` |
| 특정 작업의 구현 계획 | `plans/` |
| API 설계에 반복적으로 적용되는 규칙 | `api-design/SKILL.md` |
| Entity 및 도메인 설계 규칙 | `domain-design/SKILL.md` |
| 데이터베이스 및 JPA 관련 규칙 | `persistence/SKILL.md` |
| 서비스 간 통신 관련 규칙 | `inter-service-communication/SKILL.md` |
| 프로젝트 전체에 적용되는 규칙 | `CLAUDE.md` |

공통 규칙을 변경하는 경우에는 기존 아키텍처와의 일관성을 확인하고 팀원의 검토를 받아야 합니다.

**관련 파일**

```text
COMPOUND_ENGINEERING.md
.claude/skills/compound-knowledge/SKILL.md
```

### Claude Compound
- Claude Compound는 Compound Engineering의 지식 축적 과정을 지원하는 GitHub Actions 워크플로우
- 작업 담당자가 개선 Issue를 해결하는 PR을 작성하면, 해당 작업의 해결 과정과 결과를 문서화할 수 있도록 지원

#### 실행 방법
1. Claude Architecture Review에서 생성된 Issue를 해결하는 PR을 작성하고 PR 본문에 해당 Issue를 연결합니다.

```text
Closes #14
```

2. 이후 PR 코멘트에 다음 명령어를 입력합니다.

```text
@claude compound
```

(Claude Compound는 자동으로 실행되지 않으며, 필요에 따라 호출)

#### 실행 조건

| 항목 | 조건 |
| --- | --- |
| 호출자 | `OWNER`, `MEMBER`, `COLLABORATOR` |
| PR 저장소 | 동일한 저장소 |
| 대상 브랜치 | `dev` |
| PR 상태 | Open |
| 연결 Issue | `claude-review` 라벨이 지정된 Issue |
| Issue 연결 방식 | `Closes`, `Fixes`, `Resolves` |
| 필수 시크릿 | `ANTHROPIC_API_KEY`, `COMPOUND_PUSH_TOKEN` |
| 실행 모델 | 기본 `claude-haiku-4-5` (`CLAUDE_COMPOUND_MODEL`로 변경) |
| 최대 실행 턴 | 기본 25 (`CLAUDE_COMPOUND_MAX_TURNS`로 변경) |
| 실행 제한 시간 | 생성 20분, 게시 15분 |

실행 조건을 충족하지 않는 PR은 Compound 작업을 진행하지 않습니다.

#### 실행 과정

| 단계 | Job | 작업 | 결과 |
| --- | --- | --- | --- |
| 1 | - | `@claude compound` 호출 | 워크플로우 실행 |
| 2 | `generate` | 호출자 및 PR 상태 검증 | 실행 가능 여부 확인 |
| 3 | `generate` | 연결된 Issue 및 PR 변경 사항 수집 | 문제 해결 컨텍스트 확보 |
| 4 | `generate` | 해결 과정 분석 | 문제 원인 및 해결 방법 정리 |
| 5 | `generate` | Plan 및 Solution 작성 | 지식 축적 문서 생성 |
| 6 | `generate` | 필요한 경우 개발 규칙 갱신 | `CLAUDE.md`, `SKILL.md` 변경 |
| 7 | `publish` | 변경 경로 재검증 | 허용되지 않은 변경 확인 |
| 8 | `publish` | PR 브랜치에 Commit 및 Push | 문서 변경 사항 반영 |
| 9 | Compound Badge | Compound 검증 및 배지 갱신 | 지식 축적 여부 표시 |

- `generate`는 저장소 읽기 권한으로만 실행하고, 쓰기 권한은 `publish`에서만 사용

#### 수정 허용 범위
**Claude Compound는 다음 경로의 파일만 변경할 수 있도록 최종 커밋 범위를 제한합니다.**

```text
docs/claude-review-docs/plans/**/*.md
docs/claude-review-docs/solutions/{category}/**/*.md
CLAUDE.md
.claude/skills/*/SKILL.md
.claude/commands/*.md
```

- 허용 범위 외의 변경이 발견되면 전체 변경 사항을 커밋하지 않음
- Claude Compound의 목적은 기능 코드를 자동으로 수정하는 것이 아니라, 수행한 문제 해결 경험을 프로젝트 지식으로 정리하는 것

#### 검토 사항
**Claude Compound 실행 이후 확인 사항**

- 문제 발생 원인이 정확하게 기록되었는지
- 실제 구현과 해결 방법이 일치하는지
- 테스트 및 검증 결과가 올바르게 설명되었는지
- 불필요한 공통 규칙이 추가되지 않았는지
- 기존 프로젝트 규칙과 충돌하지 않는지
- 민감 정보가 문서에 포함되지 않았는지

**관련 파일**

```text
.github/workflows/ai-compound.yml
COMPOUND_ENGINEERING.md
```

### Compound Badge
- Compound Badge는 문제 해결 경험이 프로젝트 지식으로 적절하게 기록되었는지 확인하는 검증 체계
- AI 모델을 호출하는 코드 리뷰 도구가 아니라, 문서 및 관련 변경 사항을 확인하는 자동화된 검증 기능

#### 검증 대상
`claude-review` 라벨이 지정된 Issue를 종료하도록 연결한 PR을 대상으로 검증합니다. (Fork PR 제외)

| 항목 | 검증 내용 |
| --- | --- |
| Issue 연결 | 대상 Issue가 PR에 연결되어 있는지 |
| Plan | 문제 해결 계획이 작성되었는지 |
| Solution | 해결 방법이 문서화되었는지 |
| Frontmatter | `title`, `category`, `tags`, `issue`, `pr`, `applied_to`가 올바르게 작성되었는지 |
| `applied_to` | 지정한 `CLAUDE.md` 또는 `SKILL.md`가 같은 PR에서 변경되었는지 |

- 검증 조건을 충족하면 PR 본문에 Compound Badge가 자동으로 표시
- 검증 스크립트는 PR이 아닌 base 브랜치의 것을 실행

#### 병합 정책
- 대상 PR의 검증이 실패하면 워크플로우가 실패하고 배지를 제거
- 병합 차단은 GitHub Ruleset에서 해당 체크를 필수로 지정한 경우에만 적용
- 대상이 아닌 PR은 통과

**관련 파일**

```text
.github/workflows/ai-compound-badge.yml
.github/scripts/ai/compound/verify-compound.sh
.github/scripts/ai/compound/update-compound-badge.sh
```

### AI 도구 간 역할 분담

#### CodeRabbit과 Claude Architecture Review 비교

| 구분 | CodeRabbit | Claude Architecture Review |
| --- | --- | --- |
| 실행 시점 | PR 병합 이전 | PR 병합 이후 |
| 주요 목적 | 코드 및 설정 정확성 검토 | 설계 및 아키텍처 검토 |
| 분석 범위 | PR 변경 사항 중심 | 변경 사항 및 관련 프로젝트 코드 |
| 판단 기준 | AI 모델 및 연동 분석 도구 | 프로젝트 지침 및 기존 구현 |
| 주요 검토 영역 | 코드 오류, 설정 오류, 보안 | 도메인 경계, 트랜잭션, 이벤트 계약 |
| 결과물 | PR 코멘트 및 리뷰 | 리뷰 보고서 및 개선 Issue |
| 문제 추적 | PR 단위 | 여러 PR에 걸친 문제 추적 |
| 병합 영향 | 직접 차단하지 않음 | 병합 이후 실행되므로 차단하지 않음 |

- 두 도구는 일부 검토 영역이 겹치지만 서로 다른 목적을 가짐
- Claude는 CodeRabbit이 이미 지적한 문제라도 실제 코드를 다시 확인하여 해결되지 않았다면 개선 Issue로 등록할 수 있음

#### AI와 코드 품질 검증 도구의 역할 분담

| 검증 영역 | 주요 담당 도구 |
| --- | --- |
| 코드 스타일 및 컨벤션 | Checkstyle |
| 패키지 및 계층 의존 규칙 | ArchUnit |
| 비즈니스 로직 동작 | JUnit |
| 테스트 커버리지 | JaCoCo |
| 잠재적인 버그 및 보안 문제 | SonarCloud |
| 코드 및 설정 변경 검토 | CodeRabbit |
| 도메인 및 아키텍처 의미 판단 | Claude Architecture Review |
| 문제 해결 경험 축적 | Claude Compound |
| 지식 축적 여부 검증 | Compound Badge |

- 정적 규칙으로 검증할 수 있는 영역은 가능한 한 기계적 검증으로 관리
- AI 리뷰는 정적 규칙만으로 표현하기 어려운 설계 판단을 보완하는 역할

#### 검토 범위가 중복되는 영역

| 검토 영역 | 관련 도구 | 역할 차이 |
| --- | --- | --- |
| 코드 오류 | CodeRabbit, SonarCloud, Claude | 코드 패턴, 정적 분석, 변경 영향 |
| 인프라 설정 | CodeRabbit, Claude | 설정 정확성, 구조적 영향 |
| 테스트 | JUnit, JaCoCo, Claude | 동작 검증, 커버리지 측정, 시나리오 누락 |
| 아키텍처 | ArchUnit, Claude | 명시적 규칙, 의미적 설계 판단 |
| 코드 컨벤션 | Checkstyle, Claude Code | 규칙 위반 검증, 규칙 기반 코드 작성 |

- 중복 검토가 반드시 불필요한 것은 아님
- 동일한 변경 사항이라도 각 도구의 검증 관점과 목적이 다를 수 있음

### 전체 AI 기반 개발 자동화 흐름

#### 개발 단계별 자동화

| 단계 | 작업 | 사용 도구 | 실행 방식 |
| --- | --- | --- | --- |
| 1 | 기능 설계 및 구현 | Claude Code | 작업 담당자가 수행 |
| 2 | Commit | Pre-commit | 자동 |
| 3 | Push | Pre-push | 자동 |
| 4 | PR 생성 | GitHub | 작업 담당자가 수행 |
| 5-A | 코드 품질 검증 | PR CI, SonarCloud | 자동 |
| 5-B | 코드 및 설정 리뷰 | CodeRabbit | 자동 |
| 5-C | 지식 축적 검증 | Compound Badge | 자동 |
| 6 | 리뷰 반영 및 병합 | GitHub | 작업 담당자가 수행 |
| 7-A | DEV 환경 배포 | CI 검증 후 DEV Deploy | 자동 |
| 7-B | 사후 아키텍처 검토 | Claude Architecture Review | 자동 |
| 8 | 보고서 및 개선 Issue 생성 | Claude Review Workflow | 자동 |
| 9 | 개선 Issue 해결 | 작업 담당자, Claude Code | 작업 담당자가 수행 |
| 10 | 해결 경험 문서화 | Claude Compound | 작업 담당자 호출 |
| 11 | 지식 축적 검증 | Compound Badge | 자동 |
| 12 | 개선 PR 병합 | GitHub | 작업 담당자가 수행 |
| 13 | 축적된 지식 재사용 | Claude Code, Claude Architecture Review | 이후 작업에 반영 |

- PR CI, CodeRabbit, Compound Badge는 각각의 실행 조건에 따라 독립적으로 동작
- DEV 배포와 Claude Architecture Review 역시 PR 병합 이후 독립적으로 실행

#### 문제 해결 및 피드백 구조

| 과정 | 설명 |
| --- | --- |
| 문제 발견 | Claude Architecture Review가 구조적 문제를 분석 |
| 문제 등록 | 개선이 필요한 내용을 GitHub Issue로 관리 |
| 문제 해결 | 작업 담당자가 Issue를 검토하고 개선 PR을 작성 |
| 해결 검증 | PR CI와 CodeRabbit을 통해 변경 사항을 검토 |
| 지식 축적 | Claude Compound를 통해 문제 원인과 해결 방법을 기록 |
| 규칙 개선 | 재사용 가능한 지식을 프로젝트 규칙으로 승격 |
| 재사용 | 이후 Claude Code 및 아키텍처 리뷰에서 갱신된 규칙을 참고 |

이러한 구조를 통해 코드 리뷰 결과가 일회성 코멘트로 끝나지 않고, 후속 개발 작업과 프로젝트 지식으로 연결됩니다.

### AI 사용 및 보안 정책
#### 현재 적용된 보호 장치

| 보호 장치 | 목적 |
| --- | --- |
| GitHub Actions SHA 고정 | 외부 Action 변경으로 인한 위험 감소 |
| Claude 분석 도구 제한 | 불필요한 명령 실행 방지 |
| 분석 결과 작성 경로 제한 | 소스 코드 및 설정 파일 변경 방지 |
| base 커밋 지침 사용 | PR이 리뷰 기준을 바꿔 통과하는 것 방지 |
| Issue 근거 검증 | 코드와 일치하지 않는 Issue 게시 방지 |
| 결과 파일 스키마 검증 | 잘못된 Issue 데이터 발행 방지 |
| 분석 및 Publish Job 분리 | 분석 단계의 쓰기 권한 최소화 |
| 병합 커밋 SHA 검증 | 분석 대상 코드의 일관성 유지 |
| Compound 변경 경로 검증 | 허용되지 않은 파일의 커밋 방지 |
| 심볼릭 링크 검증 | 경로 제한 우회 방지 |
| 호출자 권한 검증 | 권한 없는 사용자의 Compound 실행 방지 |
| base 브랜치 검증 스크립트 실행 | PR이 검증 로직을 바꿔 통과하는 것 방지 |
| Gitleaks | 민감 정보 노출 탐지 |
| Issue 중복 방지 | 동일 문제의 반복 등록 방지 |

#### AI 활용 및 검토 원칙

- AI가 생성한 코드는 충분한 검토를 거친 후 병합합니다.
- AI 리뷰에서 발견된 문제는 실제 코드와 구현 의도를 바탕으로 판단합니다.
- API Key, DB 비밀번호 및 운영 인증 정보는 AI 프롬프트나 문서에 직접 포함하지 않습니다.
- `CLAUDE.md`, `SKILL.md` 및 AI 명령어 변경 시 기존 프로젝트 규칙과의 일관성을 확인합니다.
- AI를 통해 작성한 해결 문서는 실제 구현 및 테스트 결과와 일치해야 합니다.
- AI 활용 여부와 관계없이 Checkstyle, 테스트, ArchUnit 등 기존 품질 검증 절차를 유지합니다.
- AI가 제안한 아키텍처 변경은 팀 내 검토 및 합의를 거쳐 반영합니다.

**AI는 개발 생산성과 코드 품질 향상을 지원하는 도구이며, 기존 품질 검증 절차와 기술적 의사결정 과정을 대체하지 않습니다.**

### 관련 설정 파일 (참고)

#### AI 개발 및 리뷰 설정

| 파일 및 경로 | 역할 |
| --- | --- |
| `CLAUDE.md` | 프로젝트 공통 개발 지침 |
| `COMPOUND_ENGINEERING.md` | 지식 축적 및 문제 해결 정책 |
| `.claude/skills/` | 영역별 개발 및 검토 규칙 |
| `.claude/commands/` | 반복 작업 및 리뷰 절차 |
| `.coderabbit.yaml` | CodeRabbit 리뷰 설정 |
| `.github/pull_request_template.md` | PR 작성 및 요약 템플릿 |
| `.githooks/` | 커밋 및 Push 전 로컬 검증 |

#### GitHub Actions

| 파일 | 역할 |
| --- | --- |
| `.github/workflows/ci.yml` | 코드 품질, 테스트, Docker 이미지, 인프라 검증 |
| `.github/workflows/cd-dev.yml` | DEV 환경 배포 |
| `.github/workflows/ai-architecture-review.yml` | 병합 이후 아키텍처 검토 |
| `.github/workflows/ai-compound.yml` | 해결 경험 문서화 |
| `.github/workflows/ai-compound-badge.yml` | 지식 축적 여부 검증 |
| `.github/workflows/repository-dependabot.yml` | Dependabot PR 제목 정리 |

#### 분석 결과 및 프로젝트 지식

| 경로 | 역할 |
| --- | --- |
| `.claude/reports/` | PR별 아키텍처 리뷰 보고서 |
| `docs/claude-review-docs/plans/` | 문제 해결 계획 |
| `docs/claude-review-docs/solutions/` | 문제 해결 경험 및 재사용 가능한 지식 |
| `docs/guide-docs/common-docs/` | 예외 처리, 엔티티, ArchUnit, Swagger, 로깅 가이드 |
| `docs/guide-docs/infrastructure-docs/` | DEV 인프라 구성 가이드 |
| `.github/scripts/ai/review/publish-issues.sh` | 개선 Issue 생성 및 중복 관리 |
