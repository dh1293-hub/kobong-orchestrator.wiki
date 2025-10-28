# 실 운영 시작 가이드 (GitHub Actions · Workflows)

> 이 문서는 우리가 **함께 만들고 검증해둔 워크플로우**를 “운영” 관점에서 한자리로 정리한 위키 초안입니다.
> 목적: **어떻게 돌리고, 무엇을 봐야 하고, 문제가 나면 어디를 고칠지**를 빠르게 찾을 수 있게 합니다.

---

## 0) 공통 운영 규칙

### 필수 권한·비밀값

* 기본적으로 `GITHUB_TOKEN` 자동 주입(별도 설정 없이 OK).
* **커밋 상태(Commit Status) 표시**가 필요한 잡은 `jobs.<name>.permissions.statuses: write` 포함.
* 릴리스/태그를 다루는 잡은 `permissions: contents: write` 필요.

### 로그 디렉터리 정책 (중요)

* 반드시 `.gitignore`에 아래 2줄이 있어야 합니다:

  ```
  logs/*
  !logs/.gitkeep
  ```
* 이미 추적된 로그가 있으면 제거:

  ```bash
  git rm --cached -f -- logs/* ":!logs/.gitkeep"
  git commit -m "guard: remove tracked logs"
  git push
  ```
* **no-tracked-logs 게이트**가 모든 주요 워크플로 시작 전에 `logs/` 하위 추적 파일을 검사합니다.
  실패 시 커밋 상태에 `guard-logs-ignored/no-tracked-logs`로 실패가 찍히며, 다음 잡은 실행되지 않습니다.

### 러너/체크아웃 모드

* 대부분 `actions/checkout@v4` + `fetch-depth: 0`, `submodules: false` 사용.
* **경고: `/usr/bin/git failed with exit code 128`**

  * 보통 *포스트 체크아웃(cleanup)* 단계에서 발생하는 **무해 경고**입니다(실패가 아닌 *warning*로 구성).
  * 잡이 **실패**로 끝났다면, 로그에서 root cause 스텝을 먼저 확인하세요(대개 다른 스텝).

### 수동 재실행 & 수동 트리거

* UI: Actions → 워크플로 선택 → **Run workflow** 또는 **Re-run jobs**.
* CLI(옵션):

  ```bash
  gh workflow run "<workflow_file.yml>" -f key=value
  gh run watch
  ```

---

## 1) 워크플로우 카탈로그 (운영자용)

### A. **ak-auto.yml — 자동 운영 파이프라인**

* **하는 일**: 자동화 작업(빌드/검증/배포 전 단계 등) 실행.
* **트리거**: `push(main)` + `workflow_dispatch`(입력: `dry_run`).
* **게이트**: `no-tracked-logs`(logs/에 추적 파일 있으면 **바로 실패** 및 커밋 상태 표기).
* **운영 포인트**

  * 실제 작업은 `run-auto` 잡의 “실행 예시(자동화 동작)” 아래 스텝에 추가.
  * `dry_run=="true"`일 때는 주요 동작 스킵하도록 샘플 포함.
* **자주 나는 이슈**

  * `guard-logs-ignored/no-tracked-logs` 실패 → 위 “로그 디렉터리 정책”대로 처리.
  * `git 128` 경고 → 무해 경고. 실패 원인을 다른 스텝에서 찾을 것.

### B. **ak-commands.yml — ChatOps 커맨드 실행**

* **하는 일**: 운영자가 **임시 커맨드**를 러너에서 실행.
* **트리거**: `workflow_dispatch`(입력: `cmd`, `args`).
* **게이트**: `no-tracked-logs` 동일 적용.
* **사용법(예)**좋아요. 지금 실패 원인부터 딱 집어 말할게요.

## 왜 실패했나?

Run Command 단계는 내부에서 이렇게 실행돼요:

```bash
$CMD $ARGS
```

여기서 `$CMD`와 `$ARGS`는 “입력 폼”의 두 칸(커맨드 / 인수)로부터 옵니다.
그런데 입력 칸에 `cmd="bash"` 라고 **`cmd=`까지** 적으셨죠. 그래서 러너가 실제로 실행하려고 시도한 프로그램 이름이 `cmd="bash"`가 되어 “command not found(127)”가 난 거예요. (로그 3행: `cmd="bash": command not found`)

## 올바른 사용법 (입력 예시)

아래처럼 **커맨드에는 실행할 바이너리 이름만**, **인수는 공백으로 구분**해서 넣어 주세요.

### 1) 간단 테스트

* 실행할 커맨드(필수): `bash`
* 인수: `-lc 'echo hello && uname -a'`

### 2) PowerShell 한 줄 실행

* 커맨드: `pwsh`
* 인수: `-NoProfile -Command "Get-ChildItem -Name"`

### 3) 레포의 PowerShell 스크립트 실행

* 커맨드: `pwsh`
* 인수: `-NoProfile -File scripts/g5/apply-patches.ps1 -Root .`

### 4) GH CLI 사용

* 커맨드: `gh`
* 인수: `release list --limit 3`

### 5) Node / npm 버전 확인

* 커맨드: `node`
* 인수: `-v`

또는

* 커맨드: `npm`
* 인수: `-v`

> 인수에 공백/파이프 등이 많다면 전체를 하나의 인수로 넘기기 위해 `-lc '…'`처럼 **작은따옴표**로 감싸주세요. (폼에서 입력한 문자열이 `$ARGS`로 그대로 들어가 bash에서 워드 분할됩니다.)

## 지금 바로 재시도용 예시(복붙)

* 커맨드: `bash`
* 인수: `-lc 'echo ✅ OK && ls -1 .github/workflows | head -5'`

## 참고 메모

* 하단의 `The process '/usr/bin/git' failed with exit code 128` 경고는 `checkout`의 post-cleanup에서 흔히 보이는 것이라, 이 워크플로 목적(명령 실행)에는 영향 없습니다.
* 러너는 `ubuntu-latest` 기준 bash 환경입니다. 윈도우 명령을 쓰려면 `pwsh`를 커맨드로 쓰세요.

필요하면 입력 폼 라벨도 더 오해 없게 바꾸는 미니 패치(예: “Command (binary only)”, “Arguments”) 바로 드릴게요.


  * UI: Run workflow → `cmd="pwsh"` / `args="-NoProfile -Command Get-ChildItem"`
  * Bash 예: `cmd="bash"` / `args="-lc 'echo hello'"`.
* **자주 나는 이슈**

  * `createCommitStatus` 관련 에러 → 이미 **github-script**로 표준화(해결됨).
  * `no-tracked-logs` 실패 시 상동.

### C. **lint-actions.yml — GitHub Actions Lint (actionlint)**

* **하는 일**: `.github/workflows/*.yml`을 **정적 분석**해서 문법/오타를 조기 탐지.
* **트리거**: `push` / `pull_request`.
* **읽는 법**: 실패 시 “Annotations → actionlint”에서 구체 라인 확인.
* **비고**: 포스트 단계의 `git 128`은 무해 경고. **lint 결과만** 보세요.

### D. **psanalyze.yml — PSScriptAnalyzer 코드 검사**

* **하는 일**: PowerShell 스크립트 정적 분석 + SARIF 업로드(코드 스캐닝 탭에 표기).
* **트리거**: `pull_request`(PR 베이스 히스토리 포함 체크아웃), 필요시 `workflow_dispatch`.
* **설정 파일**: `settings.psd1`(리포지토리 루트) 자동 적용.
* **게이트 모드**

  * `soft`: 에러만 fail / 경고는 요약.
  * `hard`: **경고 임계치(예: 10)** 초과해도 실패.
* **라벨 면제(선택적 운영 규칙)**

  * PR에 특정 라벨(예: `psa-exempt`)이 있으면 게이트 생략하도록 확장 가능(운영 정책에 따라 추가).
* **자주 나는 이슈**

  * `PSAvoidAssignmentToAutomaticVariable` 등 룰 위반 → **파일/라인**이 로그에 출력.
    예시 패턴: `$matches = ...` 같은 자동 변수 대입 금지 등.
  * SARIF 업로드 실패(Invalid SARIF JSON) → 중간 생성물 손상. 작업 재실행 또는 해당 파일 제외.

### E. **weekly-auto-release-smoke.yml — 릴리스 스모크 테스트**

* **하는 일**: 지정 태그(`vX.Y.Z`) 기준으로 **릴리스가 생성되는지** 짧게 검증.
* **흐름(요약)**: 태그 작성 → 일정 시간 대기하며 `gh release view`로 릴리스 존재 확인.
* **트리거**: `workflow_dispatch`.
* **실패 원인**:

  * `release not detected for tag v…` → 자동 생성/별도 릴리스가 아직 만들어지지 않음.
    릴리스 파이프라인과 순서/대기시간을 점검.
  * `git 128` 경고 → 무해.

### F. **klc-append-release.yml / release-docs.yml — 릴리스 본문 자동 편집**

* **하는 일**: 릴리스 페이지의 **릴리스 노트(body)**에 텍스트(요약/링크/체인지로그) 안전하게 **추가**.
* **안전장치(멱등 가드)**

  * 본문에 **센티넬 마커**(예: `<!-- __GS_SENTINEL:KLC_SUMMARY_V1 -->`)가 있으면 **SKIP**.
  * 워크플로 요약(Summary)에도 “SKIP/OK” + 태그 표기.
* **입력**

  * `TAG_INPUT` 또는 이벤트에서 유추(`TAG_FROM_EVENT`).
* **권한**: `permissions: contents: write` 필요.
* **자주 나는 이슈**

  * `not a git repository` → zipball/특정 모드에서 발생 가능. 지금은 checkout 사용으로 해결.
  * 잘못된 YAML 들여쓰기/구문 → 액션lint가 같이 잡아줌.

### G. **weekly-housekeeping.yml — 주간 하우스키핑**

* **하는 일**: 리포지토리 정리 작업(임시 파일/캐시/보조 메타) 등 **간단 청소**.
* **트리거**: `workflow_dispatch`(수동) 또는 주간 스케줄(있다면).
* **알려진 현상**: 마지막 정리 단계에서 `git 128` 경고가 나올 수 있으나, **실패 원인이 아님**.

### H. **klc-nightly-aggregate.yml — 야간 KLC 집계**

* **하는 일**: 스크립트 `scripts/g5/klc-aggregate.ps1 -Mode nightly` 실행(Windows 러너).
* **트리거**: 스케줄/수동(운영 정책에 맞춰 구성).
* **로그**: 워크플로 요약(Summary)에 결과/오류를 남기도록 구성.
* **자주 나는 이슈**

  * 파워셸 스크립트의 경로/인코딩/줄바꿈 문제 → 윈도우 러너 + UTF-8(without BOM) 권장.
  * 스크립트 파라미터 누락/문자열 타입 변환 오류 → 실행 라인에서 강제 캐스팅/검사 추가 권장.

---

## 2) 브랜치 보호 & 필수 체크(권장 설정)

**Settings → Branches → main 보호 규칙**에 아래 체크를 “필수”로 추가 권장:

* `guard-logs-ignored/no-tracked-logs` (ak-auto, ak-commands)
* `Code scanning results / PSScriptAnalyzer`
* `CI · KLC validate / klc (pull_request)` 등 프로젝트 CI
* `actionlint` (lint-actions)

> 이렇게 해두면, **로그 추적 파일이 잘못 커밋**되거나 **워크플로 YAML이 깨졌을 때** 자동으로 머지가 차단됩니다.

---

## 3) 운영자 빠른 실행표

### 수동 실행(예)

* **AK Auto**: Actions → AK Auto → Run workflow → (`dry_run=true/false`)
* **AK Commands**: Actions → AK Commands → Run workflow →
  `cmd="pwsh"` / `args="-NoProfile -Command Get-ChildItem scripts/g5"`

### PR에서 실패했을 때

1. **어떤 체크가 빨간지** 먼저 본다(게이트? 린트? 분석?).
2. **no-tracked-logs**면: 위 로그 정책 절차로 추적 로그 제거 후 푸시.
3. **actionlint / YAML**이면: 해당 yml 라인 수정 → 푸시.
4. **PSScriptAnalyzer**면: 룰/라인 확인 → 수정 또는 설정/라벨로 면제.
5. **릴리스 관련**이면: 태그/릴리스 파이프라인 순서, 대기 시간, 권한 점검.

---

## 4) 트러블슈팅 메모

* **YAML 문법 오류**:
  오류 메시지의 `(Line: X, Col: Y)` 기준으로 **해당 파일**을 바로 고치세요.
  흔한 실수: 같은 스텝에 `run`과 `uses`를 동시에 배치, 들여쓰기 혼동, `if/with` 위치 오기.

* **createCommitStatus 에러**:
  `actions/github-script@v7`의 `github.rest.repos.createCommitStatus()` 호출로 표준화되어 있음.
  잡의 `permissions.statuses: write` 누락 시 실패.

* **git 128**:
  포스트 단계에서 흔함. 경고로만 표기되면 무시해도 무방.
  진짜 실패면, 실패한 **이전 스텝**의 에러 로그를 확인.

* **PowerShell 스크립트가 Windows 러너에서 실패**:
  줄바꿈/인코딩/경로(백슬래시) 확인. `$ErrorActionPreference='Stop'`와 상세 에러 출력 추가 추천.

---

## 5) 빠른 레시피(복붙용)

### `.gitignore` 보강

```bash
# 반드시 포함
echo -e "logs/*\n!logs/.gitkeep" >> .gitignore
git add .gitignore
git commit -m "guard: ignore logs directory"
git push
```

### 기존에 추적된 로그 제거

```bash
git rm --cached -f -- logs/* ":!logs/.gitkeep"
git commit -m "guard: remove tracked logs"
git push
```

### 수동 트리거(gh-cli)

```bash
# AK Auto (dry run)
gh workflow run ak-auto.yml -f dry_run=true

# AK Commands (예: bash로 버전 확인)
gh workflow run ak-commands.yml -f cmd="bash" -f args="-lc 'uname -a'"
```

---

## 6) 운영 체계 마무리 체크리스트

* [ ] `.gitignore` 로그 정책 반영, **추적 로그 제거** 완료
* [ ] 브랜치 보호 규칙에 **필수 체크** 등록
* [ ] `settings.psd1` 루트 배치(PSA 설정 자동 적용)
* [ ] **액션lint** 통과(워크플로 문법 건강)
* [ ] 주요 워크플로(ak-auto/ak-commands/psanalyze) 수동 1회 검증
* [ ] 릴리스·태그 관련 잡은 **테스트 태그**로 스모크 수행

---

필요하시면 이 문서를 바로 위키에 붙여넣을 수 있도록 **섹션 구분/목차/내부 링크**까지 맞춰 드릴게요.
또, 각 워크플로(yml)별 **최신 스니펫**과 **실무 스텝(배포/빌드) 예시**도 이어서 확장 가능합니다.
