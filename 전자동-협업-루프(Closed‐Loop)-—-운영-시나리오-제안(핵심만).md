좋아. **첨부 파일 기준**으로 현재 3개 워크플로우의 “기능/운용 포인트”를 다시 압축 정리하고, 핵심만 건드리는 **전자동 협업 루프(Closed-Loop)** 제안까지 한 번에 묶었어. 코드 대신 기능 관점만 정리했으며, 오류 재발을 막는 최소 가드도 포함했어.  

---

# 한 장 요약

* **`ak-commands.yml`**: PR 코멘트(`/ak …`)·수동 실행으로 **단일 단계**를 즉시 돌리는 ChatOps 엔진. 실행 스크립트는 항상 안전한 기준(main)에서 보장.
* **`ak-auto.yml`**: PR **라벨**(`ak:auto`, `ak:auto-apply`, `ak:auto-loop`)을 게이트로 **표준 시퀀스**(Help/Overview → Test → Scan → Fixloop Preview → (조건) Apply)를 자동 수행.
* **`protect-manual.yml`**: 메뉴얼·핵심 워크플로 경로에 대한 **변경 차단**. OWNER 또는 허용 라벨만 예외.

---

## 1) `ak-commands.yml` — ChatOps(수동) 실행기

**역할**
PR 단위로 **원하는 단계만 즉시 실행**하고, 결과를 PR 코멘트·Artifacts로 회신.

**입력 방식**

* PR 코멘트:
  `/ak help` · `/ak test` · `/ak scan --all` · `/ak fixloop --preview|--apply`
* Actions → Run workflow(입력: `pr`, `command`, `args`)

**핵심 동작**

1. 코멘트/입력 파싱 → 2) **PR 헤드 코드** 체크아웃 →
2. 실행용 `scripts/g5/*`는 **항상 main에서 강제 하이드레이트(보안)** →
3. 디스패처 `ak-dispatch.ps1 -Command <cmd> -Pr <pr> [-Args ...]` 호출 →
4. `logs/**` 업로드, **PR 코멘트**로 시작/요약 회신.

**아티팩트/결과 위치**

* Artifacts: `logs/**` (예: `ak7.jsonl`)
* PR 코멘트: 실행 시작·요약·런 링크

**운용 팁(오류 예방 관련)**

* **checkout.ref**는 **단 한 번만** 지정(중복 금지).
* **동시성 그룹**에 `리포+PR+명령` 포함 → 다른 PR과 상호 차단 방지.
* 실패하면 단계만 골라 **부분 재시도**(/ak …)로 복구.

---

## 2) `ak-auto.yml` — 라벨 기반 자동 파일럿

**역할**
라벨 신호로 **표준 시퀀스**를 자동 수행하여, 사람 개입 없이 일관된 품질 체크.

**게이트/라벨**

* **필수**: `ak:auto` → 없으면 안내 코멘트 후 종료.
* **선택**:

  * `ak:auto-apply` + **OWNER 실행자** → `fixloop --apply` 허용
  * `ak:auto-loop` → 마지막에 `/ak fixloop …` 코멘트 **자동 전송**(ChatOps 재기동)

**기본 시퀀스**

1. Help/Overview(변경 요약 가이드)
2. Test
3. Scan(`--all` 권장)
4. Fixloop Preview(미적용, diff 확인)
5. (조건) Apply

**아티팩트/결과 위치**

* Artifacts: `logs/**`, (있으면) 개요/플랜 텍스트
* PR 코멘트: 단계별 진행, 최종 요약(런·체크·KB 링크)

**운용 팁(오류 예방 관련)**

* `pull_request_target` 컨텍스트에서 **기준 저장소 권한**으로 수행 → 토큰 안전.
* 라벨만 붙여도 **자동 반복**. Apply는 라벨+권한 **이중 가드**.

---

## 3) `protect-manual.yml` — 중요 경로 보호(미병합 상태)

**역할**
운영 메뉴얼·핵심 워크플로 경로 변경 시 **자동 차단** → OWNER 또는 허용 라벨(`doc:allow-edit`/`ops:allow-workflow-edit`)에서만 통과.

**운용 포인트**

* 병합 후 브랜치 보호의 **Required status check**로 등록 → 머지 단계에서 보안 완성.

---

# 전자동 협업 루프(Closed-Loop) — 운영 시나리오 제안(핵심만)

**목표**: “Auto ↔ ChatOps”가 **PR 하나**를 중심으로 *끊김 없이* 순환하며, 실패 시 자동 복구 경로가 열려 있는 구조.

```
[개발자 PR/푸시]
   │
   ├─ 라벨: ak:auto ──► (AUTO) Help→Test→Scan→Preview
   │                          │
   │                          ├─ 조건: ak:auto-apply + OWNER → Apply
   │                          │
   │                          └─ 라벨: ak:auto-loop → PR에 '/ak fixloop --auto' 코멘트
   │                                                 │
   └───────────────────────────────◄──────────────────┘
                       (ChatOps가 후속/부분 재시도 수행)
```

### 루프 안정 장치(최소 추가로 충분)

1. **상태 신호 = 라벨**

   * `ak:stage:test-ok`, `ak:stage:scan-ok`, `ak:stage:preview-ok` 같은 *얇은* 라벨 3종만 도입 → 중간 상태를 사람이 한눈에 확인.
   * 재시작 시 현재 라벨을 보고 **건너뛰기/재개** 결정(불필요한 재실행 최소화).
2. **Idempotent 코멘트 키**

   * 워크플로가 남기는 자동 코멘트에 **숨은 토큰**(예: `<!-- ak-auto:runId=... -->`)을 붙여 **중복 트리거 방지**.
3. **빠른 Lint 단계(워크플로 전용)**

   * 머지 전 **YAML Lint(actionlint)** 1스텝만 추가(코드 변경 없이).
   * 목적: “워크플로는 오류 없이 올라온다”는 **운영 품질 목표**를 실질적으로 담보.
4. **Fail-Safe 타임아웃·재시도**

   * ChatOps 디스패처 호출 스텝은 기본 **재시도(예: 2~3회)** + **소프트 타임아웃**으로 묶어 일시적 네트워크/권한 흔들림에 견고.

> 위 1~4는 **핵심 기능 축소 없이** 루프를 견고하게 만드는 **최소 변경**이야.

---

## 운영 체크리스트(바로 쓰는 항목)

* **ChatOps 명령어**:
  `/ak help` · `/ak test` · `/ak scan --all` · `/ak fixloop --preview|--apply`
* **자동 트리거 라벨**:
  `ak:auto`(필수) · `ak:auto-apply`(옵션, OWNER) · `ak:auto-loop`(옵션)
* **결과 확인 위치**:
  PR 코멘트(진행/요약), Actions Run, Artifacts(`logs/**`)
* **문제 발생 시**:

  1. `logs/**` 먼저 확인 → 2) 실패 단계만 **/ak**로 재시도 →
  2. 필요시 **라벨 재부여**로 Auto 재가동

---

## 지금 바로 제안하는 “오류 제로” 운영 보강(코드 변경 최소)

* **(필수)** `protect-manual.yml` 병합 후 **Required check 등록**
* **(권장)** 액션 워크플로 전용 **actionlint 1스텝** 추가(구조 변경 無)
* **(권장)** `ak-commands.yml`의 checkout에서 **`ref` 중복 정의 금지** 재확인
* **(선택)** 라벨 3종(`ak:stage:*`)로 **중간 상태 가시화** 및 재개 로직 간소화

---

원하면 위 제안(라벨 3종·actionlint 1스텝·idempotent 코멘트 토큰)만 반영한 **아주 작은 Patch**를, 지금 사용 중인 원본 파일에 **부분 수정(diff)** 형태로 맞춰서 만들어 줄게.
