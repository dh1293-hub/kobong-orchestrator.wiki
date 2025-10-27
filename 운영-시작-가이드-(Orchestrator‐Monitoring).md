# 운영 시작 가이드 (Orchestrator‑Monitoring) — v1.0 고정판

> 목적: 초보 운영자도 **복붙만**으로 Orchestrator‑Monitoring을 기동/점검/중지할 수 있게 한다. 디자인/레이아웃 **절대 불변**(Orchestrator‑Monitoring‑Su.html/htm 고정). 서버는 MOCK(5193)·DEV(5183) 기준.

---

## 0) 지금 당장 쓰는 3줄 (ORCH 전용)
```pwsh
# ORCH만 DEV+MOCK 동시에 켜기
pwsh -NoProfile -File .\scripts\g5\Start-ORCH.ps1 -Dev -Mock
# ORCH만 상태 확인
pwsh -NoProfile -File .\scripts\g5\Check-ORCH.ps1
# ORCH만 상태 끄기
pwsh -NoProfile -File .\scripts\g5\Stop-ORCH.ps1
```
> 위 인터페이스는 현재 운용 중인 명령을 기준으로 표기. 스크립트 본문은 레포의 최신 것을 따름.

---

## 1) 폴더 구조 & 역할 (운영 루트)
```
D:\ChatGPT5_AI_Link\dosc\Kobong-Orchestrator-VIP\
└─ Orchestrator-Monitoring\
   ├─ webui\
   │  ├─ Orchestrator-Monitoring-Su.html (또는 .htm)   # 메인 UI (고정/불변)
   │  └─ public\
   │     ├─ xterm\xterm.js, xterm.css                  # 터미널 자산(고정)
   │     ├─ img\STS_LOGO-크림색.png, STS_LOGO-광택.png  # 브랜드 로고
   │     ├─ css\orchmon.css                             # 공용 스타일(필요 시만)
   │     └─ booster\*.js                                # 기능 추가(메시지/타임라인/설정 등)
   ├─ scripts\g5\                                      # PowerShell7 운영 스크립트
   │  ├─ Start-ORCH.ps1 / Check-ORCH.ps1 / Stop-ORCH.ps1 # ORCH 전용 3종
   │  ├─ Install-OrchMon-AutoStart.ps1                  # 자동기동/자동오픈 설치/운영
   │  ├─ Run-OrchMon-5183-5193.ps1                      # 5183·5193 일괄 점검/청소/기동/오픈
   │  ├─ 01_Freeze-OrchMonSnapshot.ps1                  # 스냅샷(zip) 생성
   │  ├─ 03_Smoke-OrchMon.ps1                           # 헬스/API/SSE 스모크
   │  └─ Lock-OrchUI.ps1                                # 디자인 고정/해제(ACL+ReadOnly)
   ├─ containers\orch-shells\                          # 서버(MOCK/DEV) 자산 루트
   │  ├─ server.js                                      # 헬스/API/WS/SSE 모의 서버
   │  ├─ package.json, package-lock.json                # ws, node-pty 등 선언(필수)
   │  ├─ Dockerfile.windows                             # Windows 컨테이너용(선택)
   │  └─ scripts\*                                      # 컨테이너 실행 유틸(선택)
   ├─ logs\                                            # 운영/자동시작/서버 로그
   │  ├─ autostart.log
   │  ├─ orchmon_YYYYMMDD.log
   │  └─ orchmon-host.pid                               # (구버전) 호스트 PID 기록
   ├─ release\                                         # 스냅샷 ZIP 보관
   │  └─ orchmon_v1_freeze_*.zip
   └─ INTEGRITY_BASELINE.json                           # 무결성 베이스라인(선택)
```
> **주의**: `webui/Orchestrator‑Monitoring‑Su.html(.htm)`·`public/xterm/*`는 **절대 수정 금지**. 기능 보강은 `public/booster/*.js`로만 추가.

---

## 2) 주소/포트 & 엔드포인트 표준
- MOCK 서버: `http://localhost:5193`
  - `GET /health` → `{ ok:true, service:"orchmon", ... }`
  - `GET /api/orchmon` → 버전/엔드포인트 목록
  - `SSE /api/orchmon/timeline` (또는 `/timeline` compat)
  - `WS  /api/orchmon/shell?role=` (입력/서버/보조)
- DEV 서버(선택): `http://localhost:5183` (동일 스키마)
- UI 로컬 파일: `file:///.../webui/Orchestrator-Monitoring-Su.html` (또는 .htm)
- UI 기본 API_BASE: `http://localhost:5193/api/orchmon`

---

## 3) 빠른 스타트(추천 루틴)
1. **의존성(최초 1회)**
   ```pwsh
   cd Orchestrator-Monitoring\containers\orch-shells
   npm ci --omit=dev
   # (lockfile 없으면) npm i --no-audit --no-fund ws
   ```
2. **포트 점검·청소·기동·오픈(일괄)**
   ```pwsh
   pwsh -File .\scripts\g5\Run-OrchMon-5183-5193.ps1 -All
   ```
   - 수동 절차가 필요할 때:
     ```pwsh
     # 5183/5193 점유 종료
     Get-NetTCPConnection -ErrorAction SilentlyContinue | ? { $_.LocalPort -in 5183,5193 } |
       Select-Object -Expand OwningProcess -Unique | % { try{ Stop-Process -Id $_ -Force }catch{} }

     # MOCK(5193) → DEV(5183) 순으로 시작
     $NODE = "$env:ProgramFiles\nodejs\node.exe"
     $SRV  = '...\containers\orch-shells\server.js'
     $env:PORT='5193'; $env:MODE='MOCK'; Start-Process -WindowStyle Hidden $NODE $SRV
     $env:PORT='5183'; $env:MODE='DEV' ; Start-Process -WindowStyle Hidden $NODE $SRV

     # 헬스/API/UI 열기
     Start-Process "http://localhost:5193/health"
     Start-Process "http://localhost:5193/api/orchmon"
     Start-Process '...\Orchestrator-Monitoring\webui\Orchestrator-Monitoring-Su.html'
     ```

---

## 4) 스모크 테스트(기초 확인)
```pwsh
pwsh -File .\scripts\g5\03_Smoke-OrchMon.ps1 -Port 5193
```
정상 기준: `/health` 200 + `{ok:true}`, `/api/orchmon` 200 + base/version, `/api/orchmon/timeline` SSE 수신.

---

## 5) 자동 기동(선택)
```pwsh
pwsh -File .\scripts\g5\Install-OrchMon-AutoStart.ps1 -Install -Now
# 재부팅 시 SYSTEM으로 서버 기동, 로그인 시 Health/API/UI 자동 오픈
```
로그: `logs/autostart.log`

---

## 6) UI 열기 & Settings 팁
- 로컬 파일로 바로 열기: `webui\Orchestrator-Monitoring-Su.html(.htm)` 더블클릭
- Settings 탭 → **/health 점검** → **적용+새로고침**으로 API_BASE 확정

---

## 7) 운영 규칙(LOCK/무결성/가드)
- 디자인 고정: `Lock-OrchUI.ps1 -Action Lock` (SYSTEM=Full, Admin=Modify, Users=R/X)
- 읽기전용 속성: `attrib +R webui\Orchestrator-Monitoring-Su.html(.htm)` 및 `public\xterm\*`
- 무결성: `INTEGRITY_BASELINE.json` 생성/검증 스크립트로 변경 추적
- Guard Prompt(다른 GPT‑5용): UI 변경 금지, booster/*.js로만 확장

---

## 8) Docker(선택, Windows Containers 전제)
- `run-orch-shells-win.ps1 -Port 5183` → `ws://localhost:5183/api/orchmon/shell`
- 정적 UI는 호스트 파일(Su.html/htm)을 그대로 사용 가능
- 중지: `shells/stop-orch-shells.ps1`

---

## 9) 트러블슈팅
- **EACCES/Port already in use**: 5183·5193 점유 프로세스 종료 → 재기동
- **/health는 OK인데 UI가 OFFLINE**: Settings에서 API_BASE 확인 후 적용+새로고침
- **node-gyp/빌드 실패**: VS C++ 빌드툴 설치 또는 컨테이너(MSI 방식) 사용
- **터미널 줄바꿈/캐럿 문제**: 최신 라인모드 고정판 사용, 그래도 발생 시 Ctrl+F5

---

## 부록 A) 엔드포인트 표(요약)
| 구분 | 메서드/채널 | 경로 | 설명 |
|---|---|---|---|
| Health | GET | `/health` | 서버 헬스 |
| Info | GET | `/api/orchmon` | 버전/엔드포인트 |
| Timeline | SSE | `/api/orchmon/timeline` | 이벤트 스트림 |
| Shell | WS | `/api/orchmon/shell?role=` | 원격 셸 |
| Action | GET/POST | `/api/orchmon/action/*` | 스텁 `{ok:true}` |

---

*본 가이드는 고정판입니다(append‑only). UI 수정 제안 금지.*