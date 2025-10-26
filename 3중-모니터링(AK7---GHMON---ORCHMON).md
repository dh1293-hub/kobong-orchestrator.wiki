좋아요. 지금 상태(5182·5199·5193 헬스 OK, 포트 OK)에서 바로 **레포 위키 1페이지**에 붙일 **“운영 시작 가이드(3중 모니터링)”**를 완성해서 드립니다. 아래 본문을 그대로 복붙해 위키 페이지에 저장하세요.

---

# 운영 시작 가이드 — 3중 모니터링(AK7 / GHMON / ORCHMON)

> **목표:** 초보 운영자도 “복붙만으로” 3개 모니터링을 기동·점검·복구할 수 있게 한다.
> **규칙:** PS7-First(파워셸7), `/health` 게이트, **형상 고정(append-only·센티넬 멱등)**, **URS 롤백**, **KLC 1로그**.    

## 0) 한눈에 보기 (TL;DR)

* **포트/프리픽스(로컬 표준)**
  AK7: `:5181(DEV) / :5191(MOCK) / /api/ak7`
  GHMON: `:5182 / :5199 / /api/ghmon`
  ORCHMON: `:5183 / :5193 / /api/orchmon`
  모든 위험 버튼은 `/health ⇒ {ok:true}` 통과 시에만 활성화.  
* **브라우저 UI는 구조 고정, `</body>` 직전 2줄 주입(센티넬)만 허용.** 재주입해도 중복·훼손 없음. 
* **PS7-First**(StrictMode, UTF-8, 표준 종료코드), **DRY-RUN→APPLY** 2단계, **URS 롤백**(스냅샷/GOOD 슬롯).  
* **KLC v1.3** 로그 1행 이상(토스트 4요소: `traceId/durationMs/exitCode/anchorHash`). 

---

## 1) 사전 준비

* **필수:** PowerShell 7(PS7) 사용, WinPS 5.1 금지. 모든 스크립트는 PS7 안전 헤더·UTF-8/LF·StrictMode 권장. 
* **권장:** Windows Containers(Docker) 사용 시 Docker Desktop 실행, 포트 충돌 없음 확인. 

---

## 2) 빠른 기동 — 현재 추천 경로

### 2-A) GitHub-Monitoring(GHMON) — 5182 / 5199

**컨테이너 재시작(이미지 있음):**

```pwsh
# APPLY IN SHELL
docker start ghmon-dev
docker logs --tail 50 ghmon-dev
```

**처음부터(빌드→기동):**

```pwsh
# APPLY IN SHELL
cd D:\...\GitHub-Monitoring\containers\ghmon-shells
docker build -t ghmon-shells-win -f Dockerfile.windows .
docker rm -f ghmon-dev 2>$null
docker run --name ghmon-dev -d --restart unless-stopped -p 5182:5182 `
  --env-file ghmon-dev.env ghmon-shells-win
```

**헬스 체크:**

```pwsh
# APPLY IN SHELL
$B='http://localhost:5182/api/ghmon'
Invoke-RestMethod "$B/health" | ConvertTo-Json -Depth 4
```

MOCK(5199)도 동일 패턴으로 `-p 5199:5182` 구성 가능.  

> **UI**: `GitHub-Monitoring-Min.html` 열기 → Settings에서 `API Base = http://localhost:5182/api/ghmon` 확인. 버튼은 `/health` OK 후 활성. **HTML 주입은 2줄(센티넬)만 사용.**  

---

### 2-B) Orchestrator-Monitoring(ORCHMON) — 5183 / 5193

**(선호) MOCK 5193 즉시 기동:**

```pwsh
# APPLY IN SHELL
# 포트 점유 프로세스 종료 → MOCK/DEV 기동 → /health/UI 오픈까지 원샷
pwsh -File D:\...\scripts\g5\Run-OrchMon-5183-5193.ps1 -All
```

**단계별(핵심만):**

```pwsh
# APPLY IN SHELL
# 1) 5183/5193 점유 종료
Get-NetTCPConnection -ErrorAction SilentlyContinue |
  ? { $_.LocalPort -in 5183,5193 } |
  Select-Object -Expand OwningProcess -Unique |
  % { try{ Stop-Process -Id $_ -Force }catch{} }

# 2) MOCK 기동(5193) + DEV 기동(선택)
$NODE='D:\tools\node18\node.exe'
$SRV ='D:\...\Orchestrator-Monitoring\containers\orch-shells\server.js'
$env:PORT='5193'; $env:MODE='MOCK'; Start-Process -WindowStyle Hidden $NODE $SRV
```

**UI:** `Orchestrator-Monitoring-Su.html`는 기본 `API_BASE=http://localhost:5193/api/orchmon`. 헬스 OK 후 버튼 활성.  

---

### 2-C) AUTO-Kobong-Monitoring(AK7) — 5181 / 5191

**원클릭 스크립트(권장):**

```pwsh
# APPLY IN SHELL
pwsh -File .\scripts\g5\Start-AK7.ps1             # 5181+5191
# 또는
pwsh -File .\scripts\g5\Start-AK7.ps1 -MockOnly   # 5191만
pwsh -File .\scripts\g5\Start-AK7.ps1 -DevOnly    # 5181만
```

**헬스/타임라인 스모크 & 자동기동·디자인 고정은 매뉴얼 참조.** UI 기본 베이스는 `http://localhost:5191/api/ak7`.  

---

## 3) 공통 점검(헬스 게이트 & 버튼 활성화)

1. 각 모듈 BASE 확인

   * GHMON: `http://localhost:5182/api/ghmon`(또는 5199)
   * ORCHMON: `http://localhost:5193/api/orchmon`(또는 5183)
   * AK7: `http://localhost:5191/api/ak7`(또는 5181)
2. `GET /health ⇒ 200 & {ok:true}` 이면 위험 버튼(`fix-apply | good | rollback` 등) **활성화**. 실패 시 토스트로 `traceId/durationMs/exitCode` 사유 확인.  

---

## 4) 정지·정리

* **컨테이너:** `docker stop <name>` / `docker rm -f <name>`
* **포트 청소(AK7/ORCHMON):** 제공 스크립트로 안전 종료/강제 종료 지원.  

---

## 5) 안전 규칙(필수)

* **PS7-First + StrictMode + UTF-8/LF + 표준 종료코드(0/10/11/12/13/1).** 콘솔 코드블록은 `pwsh`와 `# APPLY IN SHELL` 사용. 
* **URS 롤백:** 쓰기 전 `.bak-<ts>` 스냅샷 → 원자 교체 → 안정판은 `**good**` 슬롯 관리 → 문제 시 즉시 복구.  
* **형상 고정:** 정적 HTML은 직접 수정 금지. **`</body>` 직전 2줄 주입 + 센티넬**만 허용(멱등). 
* **KLC v1.3:** 모든 액션 최소 1행 로그, UI 토스트 4요소 고정. 

---

## 6) CI/CD 워크플로(리포 `health-smoke.yml / ak-dispatch.yml / ci.yml`)

* **health-smoke.yml**: `/health` 스모크 및 기본 규약 점검.
* **ak-dispatch.yml**: 수동/이벤트 디스패치로 AK7 작업 트리거(예: scan/rewrite/fixloop).
* **ci.yml(신규)**: 기본 빌드/검증 파이프라인.
  → 체크 통과 전 **머지 차단**을 권장(브랜치 보호 + 필수 체크). **KLC 검증**을 포함하면 로그 스키마/마스킹/체인을 PR 단계에서 자동 검증 가능. 

---

## 7) 트러블슈팅(Top 5)

1. **포트 충돌**: 포트 점유를 종료 후 재시작(AK7 `Clean-*`, ORCHMON `Run-OrchMon-5183-5193.ps1 -Clean`).  
2. **/health 실패**: 컨테이너/노드 프로세스 상태 확인 → BASE 재적용 → 새로고침(Ctrl+F5). 
3. **권한(401/403)**: GH 토큰/앱 자격 확인(GHMON 컨테이너 env). 
4. **UI 버튼 비활성**: 헬스 게이트 미통과 상태. API Base·포트·모드(DEV/MOCK) 점검. 
5. **롤백 필요**: 최신 `good[-1]` 또는 `.bak-<ts>`로 복원(URS 매뉴얼 절차). 

---

### 부록) 운영 철학(Why)

* **3중 분리(네임스페이스·포트·data-*)**로 충돌 0 설계. UI는 텍스트/ID 매칭이 아닌 `data-*`만 사용. 
* **2줄 주입**으로 빠른 OFFLINE↔MOCK↔DEV 전환, 재적용 안전. 
* **FixLoop × Error-KB**와 **KLC 로그**로 반복 오류를 지식화. 

---

복붙 후 저장하면 끝! 페이지 반영이 끝났으면 **“완료”**라고 알려 주세요. 필요하면 README에 배지/링크 패치도 **센티넬 패턴**으로 안전하게 넣어 드릴게요. 
