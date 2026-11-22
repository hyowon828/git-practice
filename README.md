# GitHub Actions 실습 기록

> 2026년 11월 6일 · 11월 13일 | GitHub Actions 기초 및 심화 실습

GitHub Actions의 워크플로 구성부터 이벤트 트리거, Context와 환경변수, 표현식, 조건부 실행, Job 간 데이터 전달, GitHub API 자동화까지 단계별로 실습한 저장소입니다. 단순히 YAML 파일을 작성하는 데 그치지 않고, 실행 결과와 의도적인 오류를 통해 워크플로의 동작을 확인했습니다.

## 1. 실습 개요

| 날짜 | 주제 | 주요 학습 내용 |
| --- | --- | --- |
| 11/06 | GitHub Actions 기초 | Workflow 구조, Push·수동 실행, Runner, Context, 환경변수, Secrets, 오류 확인 |
| 11/13 | GitHub Actions 심화 | 표현식과 함수, 파일 해시, 조건부 실행, Job 의존성·상태, 출력값 전달, GitHub API |
| 별도 과제 | Issue 자동 생성 | `main` 브랜치 Push 시 GitHub API로 Issue 생성 |

## 2. 11월 6일 — GitHub Actions 기초 실습

### Workflow 작성과 실행
- `hello.yml`: Push 이벤트를 통해 Workflow를 자동 실행하고 Hello World 메시지 출력
- `shell-command.yml`: `pwd`, `ls` 등 Shell 명령 실행과 환경변수 활용
- `manual.yaml`: `workflow_dispatch`를 통한 수동 실행
- `context.yaml`: `github` 및 `runner` Context를 사용하여 저장소·실행 환경 정보 확인

### 환경변수 및 Secrets
- `env.yaml`, `env_ref.yaml`, `inter_env_ref.yaml`, `val_ref.yaml`: 환경변수 선언, 범위 및 값 참조 방식 비교
- `secret_ref.yaml`: GitHub Actions Secrets 참조 방식 실습

### 오류 재현
- `workflow-error.yml`: Workflow 구조 및 키 작성 오류 확인
- `yaml-error.yml`: YAML 문법 오류 확인
- `run_time_error.yaml`: Workflow 실행 중 발생하는 오류 확인

실습 과정에서 설정·문법·실행 단계의 오류를 구분하고, Actions 로그를 통해 실패 원인을 확인하는 과정을 연습했습니다.

## 3. 11월 13일 — GitHub Actions 심화 실습

### 표현식과 데이터 처리
- `run-name.yaml`: 실행 이름 동적 지정
- `literal.yaml`, `operator.yaml`: 리터럴과 비교·논리 연산자 사용
- `object-filter.yaml`: 객체 필터 표현식 활용
- `string-function.yaml`, `string-create.yaml`: 문자열 함수 및 값 생성
- `json-function.yaml`: JSON 변환 함수 활용

### 파일 해시 추가 실험
- `hash.yaml`: `hashFiles()`를 이용한 파일 해시 계산
- `hash-experiment.yaml`: 파일 생성 전·후, 내용 변경 후, 파일이 없는 경우의 해시값 비교

### 조건부 실행과 Job 간 의존성
- `condition.yaml`: Step의 `if` 조건에 따른 실행 제어
- `condition-workflow.yaml`: Job의 `if` 조건과 `needs` 의존 관계 확인
- `status-check.yaml`, `job-status.yaml`: 성공·실패·항상 실행 등 상태 조건 비교

### 환경변수와 출력값 전달
- `var.yaml`: `GITHUB_ENV`와 `GITHUB_OUTPUT` 활용
- `job-output.yaml`: Step 출력값을 Job 출력값으로 정의하고 `needs`를 통해 다른 Job에 전달

### GitHub API 활용
- `issue-comment.yaml`: Issue 생성 이벤트에 반응하여 GitHub CLI 및 `curl`로 댓글 작성

## 4. 별도 과제 — Push 시 Issue 자동 생성

`assignment-issue.yaml`에 다음 흐름을 구현했습니다.

1. `main` 브랜치 Push 이벤트 감지
2. `issues: write` 권한 설정
3. `GITHUB_TOKEN`을 이용한 인증
4. GitHub CLI의 `gh api` 명령으로 Issue 생성 요청
5. 생성된 Issue URL 출력

이 과제는 단순한 로그 출력이 아닌 GitHub 저장소의 Issue를 생성하는 자동화 작업입니다.

## 5. 디렉터리 구조

```text
.github/
└── workflows/
    ├── Nov06_Practice/           # 11/06 기초 실습 파일 12개
    │   ├── hello.yml
    │   ├── shell-command.yml
    │   ├── workflow-error.yml
    │   ├── yaml-error.yml
    │   ├── context.yaml
    │   ├── env.yaml
    │   ├── env_ref.yaml
    │   ├── inter_env_ref.yaml
    │   ├── val_ref.yaml
    │   ├── secret_ref.yaml
    │   ├── manual.yaml
    │   └── run_time_error.yaml
    │
    ├── Nov13_Practice/           # 11/13 심화 실습 파일 16개
    │   ├── run-name.yaml
    │   ├── literal.yaml
    │   ├── operator.yaml
    │   ├── object-filter.yaml
    │   ├── string-function.yaml
    │   ├── string-create.yaml
    │   ├── json-function.yaml
    │   ├── hash.yaml
    │   ├── hash-experiment.yaml
    │   ├── condition.yaml
    │   ├── condition-workflow.yaml
    │   ├── status-check.yaml
    │   ├── job-status.yaml
    │   ├── var.yaml
    │   ├── job-output.yaml
    │   └── issue-comment.yaml
    │
    ├── assignment-issue.yaml     # Push 이벤트 기반 Issue 생성 과제
    └── ...                       # 실제 실행용 Workflow 파일
```

> `Nov06_Practice/`와 `Nov13_Practice/`는 날짜별 실습 코드를 보관하기 위한 디렉터리입니다. GitHub Actions가 인식하여 실행하는 Workflow는 `.github/workflows/` 최상위에 별도로 배치했습니다.

## 6. 실행 및 결과 확인

- [GitHub 저장소](https://github.com/hyowon828/git-practice)
- [GitHub Actions 실행 기록](https://github.com/hyowon828/git-practice/actions)
- [Issue 목록](https://github.com/hyowon828/git-practice/issues)

일부 Workflow는 문법 오류·실행 실패·조건부 건너뛰기를 관찰하기 위한 실습용 예제이므로, 모든 실행이 성공하도록 작성된 것은 아닙니다.
