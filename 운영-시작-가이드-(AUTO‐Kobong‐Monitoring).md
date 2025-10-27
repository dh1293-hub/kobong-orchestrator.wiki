좋아요. “지금 쓰는 **기동 파일( Start-AK7.ps1 / Stop-AK7.ps1 / Check-AK7.ps1 )**” 기준으로, 그리고 **`webui/AUTO-Kobong-Monitoring.html`**을 **메인 진입 파일**로 하여 **운영 시작 가이드(AUTO-Kobong-Monitoring)**를 깔끔하게 재정리했습니다. 폴더 구조는 공개 GitHub 리포를 확인해 작성했습니다(리포 루트에 `AUTO-Kobong-Monitoring/`, `webui/`, `scripts/`가 있는 것을 확인). ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])

---

# 운영 시작 가이드 (AUTO-Kobong-Monitoring)

> 이 문서는 **AUTO-Kobong-Monitoring.html(브라우저 진입점)** + **PS7 스크립트 3종(기동/중지/점검)**로 **5181(DEV) / 5191(MOCK)** 서버를 안정적으로 기동·운영하는 절차를 정리합니다.
> 확인 레포: `dh1293-hub/kobong-orchestrator` (루트에 `AUTO-Kobong-Monitoring/`, `webui/`, `scripts/`가 존재). ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])

---

## 0) TL;DR (3단계)

```powershell
# 1) 점검
pwsh -NoProfile -File .\scripts\g5\Check-AK7.ps1

# 2) (필요 시) 청소/중지
pwsh -NoProfile -File .\scripts\g5\Stop-AK7.ps1

# 3) 기동(+ UI 자동 오픈 가능)
pwsh -NoProfile -File .\scripts\g5\Start-AK7.ps1
```

* 헬스 확인: `http://localhost:5181/health` · `http://localhost:5191/health` → `{ ok: true }`면 정상.

---

## 1) 폴더 구조 & 역할 (요약판)

> 아래 구조는 **AUTO-Kobong-Monitoring 모듈**이 **kobong-orchestrator** 리포 안에서 동작하는 전형 구조입니다. (리포 루트에 `AUTO-Kobong-Monitoring` 및 `webui`, `scripts` 폴더가 존재함) ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])

```
AUTO-Kobong-Monitoring/
├─ webui/
│  ├─ AUTO-Kobong-Monitoring.html   # ★ 브라우저 진입 파일(기준 파일)
│  ├─ public/
│  │  ├─ xterm/*                    # 터미널 UI 자산(수정 금지)
│  │  └─ booster/*                  # 기능 보강(필요 시 JS만 추가)
│  └─ assets/*                      # (아이콘·CSS 등, 있을 경우)
│
├─ containers/
│  └─ ak7-shells/
│     ├─ server.js                  # ★ 5181/5191용 API/WS/SSE 서버
│     └─ (package.json, 설정 등)    # 모듈 의존성/환경
│
├─ scripts/
│  └─ g5/
│     ├─ Start-AK7.ps1              # ★ 5181/5191 기동 + 헬스 확인 + (선택)UI 오픈
│     ├─ Stop-AK7.ps1               # ★ 포트/프로세스 정리(안전한 중지)
│     └─ Check-AK7.ps1              # ★ 현재 상태 점검(리스너/헬스)
│
└─ logs/                            # 기동 로그(스크립트에서 생성)
```

* 상단 리포에 **`AUTO-Kobong-Monitoring/`**, **`webui/`**, **`scripts/`** 폴더 존재 확인. ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])
* **UI는 `webui/AUTO-Kobong-Monitoring.html` 고정**, 공용 자산(xterm 등)은 **수정 금지**, 필요 보강은 `public/booster/`에 JS로 추가만 권장.

---

## 2) 포트·엔드포인트 기준

* 포트: **DEV=5181**, **MOCK=5191** (고정).
* 헬스: `GET /health` → `200 OK` + `{ ok: true }`.
* 타임라인(SSE): `/api/ak7/timeline`(일반적으로 이벤트 스트림).
* 셸(WS): `/api/ak7/shell?role=<role>` (xterm 연동).

*(엔드포인트 경로는 현재 서버 구현(server.js)에 맞춰 사용하세요. 위 표기는 일반적 패턴입니다.)*

---

## 3) 스크립트 사용법 (지금 “사용 중” 파일 기준)

> 업로드된 **Start-AK7.ps1 / Stop-AK7.ps1 / Check-AK7.ps1** 이름과 역할을 그대로 따릅니다. (옵션 유무는 파일 구현에 따라 다를 수 있으므로, **기본 호출**을 기준으로 기재합니다.)

### 3.1 점검 — `Check-AK7.ps1`

```powershell
# 5181/5191 리스너와 /health 점검
pwsh -NoProfile -File .\scripts\g5\Check-AK7.ps1
```

* 출력 예시:
  `[PORT 5181] LISTEN ...` 와 `→ /health OK`가 각각 보이면 정상.

### 3.2 중지/청소 — `Stop-AK7.ps1`

```powershell
# 5181/5191 선점 프로세스 정리 및 안정 중지
pwsh -NoProfile -File .\scripts\g5\Stop-AK7.ps1
```

* 쉘/크리티컬 프로세스는 **보호**하도록 구현되어 있어야 하며, 실패 시 메시지로만 안내(쉘 종료 금지).
* 중지 후에는 `Check-AK7.ps1`로 “(no listener)” 상태인지 확인하세요.

### 3.3 기동 — `Start-AK7.ps1`

```powershell
# 5181/5191 서버 기동 → /health 반복 검사 → UI 오픈
pwsh -NoProfile -File .\scripts\g5\Start-AK7.ps1
```

* 보통 **로그**를 `logs/` 하위에 남기며, 기동 후 자동으로
  **`webui/AUTO-Kobong-Monitoring.html`** 을 **기본 브라우저로 열도록** 되어 있습니다.
* `/health` 확인이 오래 걸리면, 방화벽/포트 충돌을 점검하세요.

> (참고) 레포 루트에 `scripts/` 폴더가 존재함. 실제 경로는 위 예시와 동일 구조를 따릅니다. ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])

---

## 4) 운영 절차 (권장 흐름)

1. **점검**: `Check-AK7.ps1`로 리스너/헬스 확인
2. **중지/청소**(필요 시): `Stop-AK7.ps1` 실행 → 포트 정리
3. **기동**: `Start-AK7.ps1` 실행 → `/health` OK 확인 → 브라우저 자동 오픈

> 스크립트는 **PS7(pwsh.exe)**에서 실행하세요. WinPS 5.1 대신 **PowerShell 7**을 권장.

---

## 5) 트러블슈팅(현장 Top 6)

1. **포트 점유(EADDRINUSE)**

   * `Stop-AK7.ps1`로 정리 → `Check-AK7.ps1` 재확인 → `Start-AK7.ps1` 재기동.
2. **/health 타임아웃**

   * 기동 로그(`logs/*.log`) 확인. 방화벽/바인딩 실패/의존 모듈 미설치 점검.
3. **브라우저 자동 오픈 안 됨**

   * `webui/AUTO-Kobong-Monitoring.html` 경로 존재/권한 확인 후 수동 오픈.
4. **WS 셸 연결 불가**

   * 주소가 `ws://localhost:5181`(또는 5191)인지, 경로가 `/api/ak7/shell`인지 확인.
5. **SSE 타임라인 무응답**

   * `GET /api/ak7/timeline` curl 테스트 → 네트워크·CORS·리버스 프록시 점검.
6. **Node 미설치/경로 문제**

   * `node -v` 확인. 서비스 계정 PATH에 Node가 노출돼야 함.

---

## 6) 검증 체크리스트

* [ ] `pwsh -NoProfile`에서 3종 스크립트 실행 OK
* [ ] `http://localhost:5181/health` ⇒ OK
* [ ] `http://localhost:5191/health` ⇒ OK
* [ ] 브라우저에서 `webui/AUTO-Kobong-Monitoring.html` 자동/수동 열기 OK
* [ ] Overview에서 Health, Timeline, Shells가 초록/정상 표시

---

## 7) 참고(리포지토리)

* **리포 루트**에서 `AUTO-Kobong-Monitoring/`, `webui/`, `scripts/` 폴더 존재 확인(파일 트리 헤더). ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])
* 릴리스 페이지(지속 업데이트 중)도 확인 가능. ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator/releases?utm_source=chatgpt.com)][2])

---

## 8) 부록 — 수동 점검/도구

```powershell
# 포트 청취 현황(관리자 권장)
Get-NetTCPConnection -LocalPort 5181,5191 | Select LocalPort,State,OwningProcess

# 프로세스→포트 소유자
Get-Process -Id (Get-NetTCPConnection -LocalPort 5181,5191 | Select -Expand OwningProcess -Unique)

# 브라우저 수동 오픈
Start-Process .\webui\AUTO-Kobong-Monitoring.html
```

---

### 마무리

* 위 가이드는 **현재 사용 중인 스크립트 파일명/역할**과 **`AUTO-Kobong-Monitoring.html` 기준 진입**에 맞춰 재정리한 버전입니다.
* 폴더 구조는 공개 리포에서 **모듈 폴더 및 webui/scripts 존재**를 확인해 기술했습니다(세부 파일은 레이아웃 상 일부 페이지가 로딩 불안정하나, 트리 상단과 릴리스 페이지로 존재를 확인). ([[GitHub](https://github.com/dh1293-hub/kobong-orchestrator)][1])

필요하면 이 문서를 **Wiki 페이지**로 바로 올릴 수 있게 md 파일도 만들어 드릴게요. 원하는 페이지 제목만 알려주시면 됩니다.

[1]: https://github.com/dh1293-hub/kobong-orchestrator "GitHub - dh1293-hub/kobong-orchestrator"
[2]: https://github.com/dh1293-hub/kobong-orchestrator/releases?utm_source=chatgpt.com "Releases · dh1293-hub/kobong-orchestrator · GitHub"