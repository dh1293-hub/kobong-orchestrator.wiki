# Workflow Header Comments

> Generated @ 2025-10-31 19:38:35+00:00 ($Workflows only, exclude=inventory-ci.yml)

## `.github/workflows/ak-apply.yml`

ak-apply.yml — 주석판(가시 영역 기준)  / by GPT‑5
파일: .github/workflows/ak-apply.yml
제목: AK Apply (manual & merge)
목적:
- 수동(workflow_dispatch) 실행으로 AK 계열 작업(rewrite|fix|test)을 돌리고 산출물(로그)을 남김
- PR이 main에 "머지되어 닫힘(closed & merged==true)"일 때 자동 실행
- (선택) workflow_dispatch 실행 시 지정한 PR 번호에 결과 요약 Tail(80줄)을 코멘트로 회신
근거(우리 운영 표준):
- PS7 우선, StrictMode + -ErrorAction Stop (PowerShell7_Guidelines_Kobong_v1.1.md)
- Dry-Run → Apply 2단계 / GOOD 슬롯 롤백(ROLLBACK_POLICY.md, ROLLBACK_POLICY_MANUAL.md)
- KLC 1행 로그( traceId, durationMs, exitCode, anchorHash ) 기본
- 아티팩트/요약 보존, 브랜치 보호·필수 체크와 함께 운용
사용법:
- Actions > AK Apply (manual & merge) > Run workflow
· cmd: rewrite|fix|test (기본 fix)
· ref: 실행 기준 git ref (기본 main)
· pr:  회신할 PR 번호(선택)
· apply: 수동 실행 시 실제 적용(Apply)까지 수행할지 여부 (기본 false=Dry-Run만)
연관 파일/스크립트(예):
- scripts/g5/apply-patches.ps1  # 저장소 스크립트 경로에 맞게 조정 필수
산출물:
- artifacts: ak-apply-logs → .ak-out.txt, logs/ak7.jsonl
- (옵션) PR 코멘트: 마지막 80줄 Tail

## `.github/workflows/ak-auto.yml`

=========================================================
파일 용도 : PR 라벨 기반 자동 파일럿
Help → Test → Scan(--all) → Fixloop preview → (조건) Apply
동작 방식 : pull_request_target(labeled/opened/reopened/synchronize),
또는 workflow_dispatch(pr 입력)
연관 파일 : scripts/g5/ak-dispatch.ps1
안전 가드 : - PR 코드는 zipball로 받고, 실행 스크립트는 항상 main에서 하이드레이트
- Apply는 ak:auto-apply 라벨 + OWNER일 때만
산출물    : PR 코멘트(요약), Artifact: ak7-logs (logs/ak7.jsonl)
상태 라벨 : ak:stage:test-ok / ak:stage:scan-ok / ak:stage:preview-ok
=========================================================

## `.github/workflows/ak-commands.yml`

=========================================================
파일 용도 : ChatOps 수동 실행기 (/ak ...)
트리거   : PR 코멘트(issue_comment) 또는 Actions 수동(workflow_dispatch)
동작 흐름 : 입력 파싱 → PR 헤드 체크아웃 → scripts/g5 하이드레이트(main) → 디스패치 실행
산출물   : PR 코멘트(시작/요약) + Artifact: logs/ak7.jsonl
주의     : checkout.ref는 1회만 지정, 콜론이 있는 step name은 모두 인용(따옴표)
=========================================================

## `.github/workflows/ak-dispatch.yml`

===========================================
파일: .github/workflows/ak-dispatch.yml
목적: 수동(workflow_dispatch)으로 "AK" 명령들을 실행하는 디스패처.
- git 없이(zipball) 로컬 커스텀 액션(.github/actions) 부트스트랩
- zip-fetch 로 원하는 ref(sha) 소스 전개
- scripts/g5/ak-dispatch.ps1 실행(/ak scan|test|rewrite|fix|help)
- 로그 아티팩트 업로드 + (선택) PR 코멘트
운영 강화(축소 없음):
* concurrency 취소, timeout, Job Summary, PR 코멘트 실패 무해화, 전역 pwsh 고정
===========================================

## `.github/workflows/ak-exec.yml`

=========================================================
파일 용도 : PR 코멘트의 /ak 명령(또는 수동 입력)으로 단일 단계 실행
동작 방식 : issue_comment(created), 또는 workflow_dispatch(pr/command/rawargs)
연관 파일 : scripts/g5/ak-dispatch.ps1
안전 가드 : - PR 코드는 zipball로 받고, 실행 스크립트는 main에서 하이드레이트
- 명령 파싱은 /ak <cmd> [raw args] 형태
산출물    : PR 코멘트(시작/요약), Artifact: ak7-logs
=========================================================

## `.github/workflows/ak-loop.yml`

=========================================================
파일 용도 : 전자동 협업 루프(Closed-Loop) 보강
- PR 라벨 신호를 감지해 다음 단계 ChatOps 명령(/ak ...) 코멘트 자동 발사
동작 방식 : pull_request.labeled 트리거
- PR에 ak:auto-loop 라벨이 있어야 작동
- 추가된 라벨에 따라 다음 명령을 코멘트로 전송
연관 파일 : .github/workflows/ak-commands.yml, ak-auto.yml, ak-apply-gate.yml
안전 가드 : 숨은 토큰으로 중복 방지, OWNER+ak:auto-apply 조합에서만 apply 시도
산출물    : PR 코멘트(자동 발사된 /ak 명령)
=========================================================

## `.github/workflows/ak-run.yml`

===========================================
파일: .github/workflows/ak-run.yml
목적: 이슈/PR 댓글에서 "/ak ..." 명령을 감지하여
디스패처 워크플로(ak-dispatch.yml)를 안전하게 호출하는 게이트웨이.
핵심:
- issue_comment(created) 트리거
- 작성자 권한 가드(OWNER/MEMBER/COLLABORATOR만 허용)
- PR인 경우 헤드 SHA/브랜치 추출 → 디스패처에 정확히 전달
- 동시성/취소/타임아웃/권한 최소화/요약/아티팩트
참고:
- 실제 /ak 명령 실행(스캔/수정 등)은 ak-dispatch.yml + scripts/g5/ak-dispatch.ps1에서 수행
===========================================

## `.github/workflows/ak-selftest.yml`

=========================================================
파일 용도 : scripts/g5/* 변경 시
1) PowerShell 정적 점검(PSScriptAnalyzer)
2) 스모크 실행(ak-dispatch.ps1 -Command help)
동작 방식 : push/pull_request 경로 필터(워크플로 변경 포함) + 수동 실행
연관 파일 : .github/workflows/ak-commands.yml, ak-auto.yml, scripts/g5/ak-dispatch.ps1
안전 가드 : PSGallery 장애 시에도 "문법 분석 폴백"으로 진행(의미있는 실패만 fail)
산출물    : Job Summary/콘솔 로그, artifacts/pssa-findings.txt
=========================================================

## `.github/workflows/ak-workflow-headers.yml`

_(no header comment)_

## `.github/workflows/ak-workflow-inventory.yml`

AK • Workflow Inventory (frozen rules)
- 목적: 루트 ".github/workflows"의 YML을 스캔해, "주석 제외 + 단일 파일 경로만"을 _inventory/workflows.txt 로 산출
- 규칙: inventory-ci.yml 제외, 파일명 토큰도 해석, 반복 루프 -ScanDepth 지원(기본 1)
- 러너: ubuntu-latest (pwsh 사용) — 로컬과 동일 로직 유지

## `.github/workflows/auto-github-release.yml`

_(no header comment)_

## `.github/workflows/ci.yml`

_(no header comment)_

## `.github/workflows/contracts-ci.yml`

_(no header comment)_

## `.github/workflows/dispatch-on-release.yml`

_(no header comment)_

## `.github/workflows/guard-flush-queue.yml`

NO-SHELL

## `.github/workflows/guard-logs-ignored.yml`

_(no header comment)_

## `.github/workflows/guard-readme-badge.yml`

_(no header comment)_

## `.github/workflows/guard-sentinel.yml`

_(no header comment)_

## `.github/workflows/health-smoke.yml`

_(no header comment)_

## `.github/workflows/housekeeping-smoke.yml`

.github/workflows/housekeeping-smoke.yml
목적: 주간/수동/PR 트리거로 하우스키핑 스모크 실행 → 요약을 PR(또는 고정 이슈)에 코멘트, 아티팩트/Job Summary로도 보존.

## `.github/workflows/klc-append-release.yml`

_(no header comment)_

## `.github/workflows/klc-nightly-aggregate.yml`

_(no header comment)_

## `.github/workflows/klc-validate.yml`

_(no header comment)_

## `.github/workflows/klc-verify.yml`

_(no header comment)_

## `.github/workflows/lint-actions.yml`

_(no header comment)_

## `.github/workflows/post-release-canary.yml`

파일: .github/workflows/post-release-canary.yml
목적: 릴리즈(Publish) 직후 또는 외부 배포 신호(repository_dispatch: deploy) 이후
프로덕트 헬스(/health 등)를 빠르게 확인하는 "포스트 릴리즈 카나리".
실패 시 자동으로 Incident 이슈를 생성하여 신속 대응을 유도.

## `.github/workflows/protect-manual.yml`

_(no header comment)_

## `.github/workflows/psanalyze.yml`

=========================================================
파일 용도 : PowerShell 스크립트 정적 점검(PSScriptAnalyzer) + 폴백(문법 전용)
동작 방식 : PR/수동 실행 시 레포 소스를 Zipball로 받고 scripts/g5 하위 검사
연관 파일 : scripts/g5/*  (ak-selftest.yml의 보조 분석기로 병행 운용)
안전 가드 : Git 미사용(Zipball), PSGallery(v3→v2) 다중 재시도, 갤러리 장애 시 문법 분석 폴백
산출물    : artifacts/pssa-findings.txt
=========================================================

## `.github/workflows/release-docs.yml`

_(no header comment)_

## `.github/workflows/release-one.yml`

_(no header comment)_

## `.github/workflows/weekly-auto-release-smoke.yml`

_(no header comment)_

## `.github/workflows/weekly-housekeeping.yml`

_(no header comment)_

## `.github/workflows/xp-summary-artifact.yml`

NO-SHELL

