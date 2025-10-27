# GitHub‑Monitoring 운영 매뉴얼 (고정판 v1) — 업데이트안 2025‑10‑23

> 본 문서는 **UI 디자인/구성 변경 없이**, 서버/운영/보안/엔드포인트/스모크/장애대응 중심으로 최신 상태(앱 토큰 방식, 다중 포트 운영 5182·5199, 웹훅 수신 포함)로 정리한 업데이트안입니다.

---

## 1. 개요
- **서비스명**: ghmon-shells-plus (Windows 컨테이너, Node 20.x)
- **목적**: GitHub 저장소(비공개 포함) 모니터링 및 운영 액션을 **프론트 UI와 연결**
- **기본 포트**: 5182 (필요 시 5199 등 다중 인스턴스 병행)
- **API Base**: `http://<host>:<port>/api/ghmon`
- **디자인**: UI 고정(이벤트 제거), **기능만 연결**

---

## 2. 구성요소
- **컨테이너 이미지**: `ghmon-shells-win` (Windows LTSC 2019, Node 20.x)
- **서버 엔트리**: `server_plus.js`
- **주요 기능**:
  - GitHub App 기반 인증(설치 토큰 자동 발급/갱신)
  - 비공개 레포 포함 조회(`/user/repos` + owner 필터)
  - PR 상세(Checks/Timeline/Files)
  - Security(Dependabot/Code/Secret) 목록 + 쓰기 액션(이슈 생성/담당/라벨/해제)
  - Release 3종(생성/trigger‑deploy/backport)
  - Shell Ops(간단 PowerShell 실행)
  - Webhook 수신(HMAC 서명 검증, `X‑Hub‑Signature‑256`)
  - CORS/프리플라이트 공통 처리

---

## 3. 환경변수 (레포 외부 보관 권장)
> 운영에서는 **PAT 미사용(App 권장)**. 비상시 `GH_TOKEN`을 임시 주입하면 우선 적용.

| 키 | 필수 | 예시 | 설명 |
|---|---|---|---|
| `GH_REPO` | ✔ | `dh1293-hub/kobong-orchestrator` | 기본 타깃 레포(owner/repo) |
| `PORT` |  | `5182` | 컨테이너 내부 리슨 포트(기본 5182) |
| `GH_APP_ID` | App | `2133599` | GitHub App ID(숫자) |
| `GH_INSTALLATION_ID` | App | `91171118` | **설치 ID(숫자)** — Client ID(`Iv...`) 아님 |
| `GH_APP_PK_FILE` | App | `C:\run\secrets\private-key.pem` | 컨테이너 내부의 PEM 경로 |
| `GH_APP_PK` | App(선택) | PEM 내용 | 파일 마운트 대신 환경변수로 PEM 본문 주입 |
| `GH_WEBHOOK_SECRET` | Webhook | `your_shared_secret` | `X‑Hub‑Signature‑256` 검증용 공유 비밀 |
| `GH_TOKEN` | 비상 | `ghp_…` | 비상용 PAT(있으면 App 토큰보다 우선) |

> **보관 원칙**: PEM/ENV는 **레포 밖**(예: `%USERPROFILE%\secrets\ghmon`)에 보관, 컨테이너에는 **읽기 전용 마운트**.

---

## 4. 구축/기동 절차

### 4.1 이미지 빌드(최초/변경 시)
```powershell
cd D:\ChatGPT5_AI_Link\dosc\Kobong-Orchestrator-VIP\GitHub-Monitoring\containers\ghmon-shells
docker build -t ghmon-shells-win -f Dockerfile.windows .
```

### 4.2 키/비밀 준비
```powershell
$SEC = Join-Path $env:USERPROFILE 'secrets\ghmon'
New-Item -ItemType Directory -Force $SEC | Out-Null
Copy-Item 'D:\ChatGPT5_AI_Link\Han-Min-su-PEMkey\private-key.pem' "$SEC\app.pem" -Force
# 공유 드라이브: Docker Desktop → Settings → Resources → File sharing 에서 D: 허용
```

### 4.3 단일 인스턴스 기동(5182)
```powershell
docker rm -f ghmon-5182 2>$null
docker run --name ghmon-5182 -d --restart unless-stopped -p 5182:5182 `
  -v "$SEC:C:\run\secrets:ro" `
  -e GH_REPO=dh1293-hub/kobong-orchestrator `
  -e GH_APP_ID=2133599 -e GH_INSTALLATION_ID=91171118 `
  -e GH_APP_PK_FILE="C:\run\secrets\app.pem" `
  ghmon-shells-win
```

### 4.4 동시 2포트 운영(5182, 5199)
```powershell
# 5199 추가 인스턴스
docker rm -f ghmon-5199 2>$null
docker run --name ghmon-5199 -d --restart unless-stopped -p 5199:5182 `
  -v "$SEC:C:\run\secrets:ro" `
  -e GH_REPO=dh1293-hub/kobong-orchestrator `
  -e GH_APP_ID=2133599 -e GH_INSTALLATION_ID=91171118 `
  -e GH_APP_PK_FILE="C:\run\secrets\app.pem" `
  ghmon-shells-win
```

> **PowerShell 줄바꿈 주의**: 백틱(`) 뒤에는 공백/주석 금지. 공백이 있으면 옵션이 끊겨 오류가 납니다.

---

## 5. 점검/스모크
```powershell
$B1='http://localhost:5182/api/ghmon'
$B2='http://localhost:5199/api/ghmon'
Invoke-RestMethod "$B1/health" | ConvertTo-Json -Depth 4
Invoke-RestMethod "$B2/health" | ConvertTo-Json -Depth 4

Invoke-RestMethod "$B1/repos?owner=dh1293-hub" | ConvertTo-Json -Depth 6 > "$env:TEMP\repos-5182.json"
Invoke-RestMethod "$B2/repos?owner=dh1293-hub" | ConvertTo-Json -Depth 6 > "$env:TEMP\repos-5199.json"
ii "$env:TEMP\repos-5182.json"; ii "$env:TEMP\repos-5199.json"
```
- `/health` 기대값: `{ ok:true, code:0, repo:"owner/repo", env:{ GH_REPO:"set", GH_TOKEN_ASCII_LEN: 999|0 } }`
  - `999`은 **App 설치 토큰 사용 중**(길이 노출 방지 표식), `0`은 무인증(공개 API만)

---

## 6. Webhook 운영
- 엔드포인트: `POST /api/ghmon/webhook`
- HMAC 서명 검증: 헤더 `X‑Hub‑Signature‑256` + `GH_WEBHOOK_SECRET`
- GitHub 측 설정:
  1) **App 웹훅** 권장(웹훅 페이로드에 `installation.id` 포함)
  2) 로컬 개발 시 smee.io 사용
- smee 클라이언트 예시(버전에 따라 옵션 상이):
  - 신형: `npx smee-client -u https://smee.io/<CHANNEL> -t http://localhost:5182/api/ghmon/webhook`
  - 구형: `npx smee-client --url https://smee.io/<CHANNEL> --target http://localhost:5182/api/ghmon/webhook`

---

## 7. 엔드포인트 레퍼런스(요약)

### 7.1 공통
- `GET /health` 또는 `GET /api/ghmon/health` — 헬스
- `GET /api/ghmon/repos?owner=OWNER` — 접근 가능한 레포 목록(토큰 있으면 **비공개 포함**)
- `POST /api/ghmon/action/set-repo?owner=O&repo=R` — 런타임 레포 전환

### 7.2 개요/목록
- `GET /api/ghmon/overview` — PR/Issue/최근 워크플로우 요약
- `GET /api/ghmon/prs` — PR 목록
- `GET /api/ghmon/issues` — Issue 목록( PR 제외 필터 )
- `GET /api/ghmon/actions/runs` — 워크플로우 실행 목록
- `GET /api/ghmon/labels` / `GET /api/ghmon/hooks` / `GET /api/ghmon/alerts`
- `GET /api/ghmon/list/{overview|prs|issues|actions|hooks|labels|alerts}` — 축약 라우트

### 7.3 PR 상세(Checks/Timeline/Files)
- `GET /api/ghmon/pr/checks?number=N`
- `GET /api/ghmon/pr/timeline?number=N`
- `GET /api/ghmon/pr/files?number=N`

### 7.4 Security(읽기)
- `GET /api/ghmon/security/deps` — Dependabot Alerts
- `GET /api/ghmon/security/code` — Code Scanning Alerts
- `GET /api/ghmon/security/secret` — Secret Scanning Alerts

### 7.5 Security(쓰기 액션)
- `POST /api/ghmon/action/security@create_issues?type=T&number=N` — 추적 이슈 생성
- `POST /api/ghmon/action/security@assign?type=T&number=N` — 담당자 지정 `{ assignees:[] }`
- `POST /api/ghmon/action/security@label?type=T&number=N` — 라벨 부여 `{ labels:[] }`
- `POST /api/ghmon/action/security@dismiss_with_reason?type=T&number=N` — 해제 `{ reason, comment }`

### 7.6 Release
- `POST /api/ghmon/release/create` — `{ tag, target?, notes? }` (notes 없으면 자동 생성)
- `POST /api/ghmon/release/trigger-deploy` — repository dispatch(배포 트리거)
- `POST /api/ghmon/release/backport` — 백포트 추적 이슈 생성

### 7.7 Shell Ops
- `GET /api/ghmon/shell/health` — 연결 상태
- `POST /api/ghmon/shell/connect?id=1|2`
- `POST /api/ghmon/shell/stop?id=1|2`
- `POST /api/ghmon/shell/exec?id=1|2` — `{ cmd:"powershell" }`

---

## 8. 프론트(UI) 연결 체크
- API Base: `window.GHMON_BASE = 'http://localhost:5182/api/ghmon'`
- **조회/연결** 버튼 와이어링:
  - 조회 → `/repos?owner=…`
  - 연결 → `/action/set-repo?owner=…&repo=…`
- 탭별 데이터 로더 존재 여부 콘솔 확인: `[GHMON] loader <key> ok: N` / `no loader for key`
- 사이드바 로고: public/img 경로 고정(로고 파일 교체로 반영)

---

## 9. 재부팅 후 운영
```powershell
# 컨테이너 재시작
docker start ghmon-5182 ghmon-5199
# 상태
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
# 헬스
Invoke-RestMethod 'http://localhost:5182/api/ghmon/health' | ConvertTo-Json -Depth 3
```

---

## 10. 장애 대응(빠른 체크)
1) **포트 충돌**: `Get-NetTCPConnection -LocalPort 5182,5199` → 점유 프로세스 종료/포트 변경
2) **마운트 실패**: `bind source path does not exist` → 호스트 경로/드라이브 공유 확인
3) **백틱 문제**: 줄 끝 백틱 뒤 공백 제거(옵션 끊김 방지)
4) **컨테이너 Exited**: `docker logs ghmon-XXXX` → `server_plus.js` 구문/오탈자 확인
5) **401/403**: App ID/설치 ID/PEM 매칭 + App 권한(Repo/PR/Actions) 확인
6) **레포 목록 비어있음**: 인증 실패(공개 모드) 또는 owner 철자 확인

---

## 11. 설치 ID/키 관리 팁
- **설치 ID(숫자)**:
  - URL: `https://github.com/settings/installations/<숫자>` 의 마지막 숫자
  - API: `GET /repos/{owner}/{repo}/installation` 결과의 `id`
- **Client ID(`Iv...`)는 설치 ID가 아님**
- 키 교체: PEM 교체 후 `docker restart ghmon-5182` (여러 인스턴스면 모두)
- 비상용 PAT: 필요 시에만 `-e GH_TOKEN=…` 주입 후 원인 해결 시 제거

---

## 12. 변경 이력 (이번 업데이트 포인트)
- **App 토큰 자동 발급/갱신** 지원으로 장기 운영 모드 확정
- `GET /api/ghmon/repos`가 `/user/repos` + owner 필터로 **비공개 레포 포함** 조회
- Webhook 수신 + `X‑Hub‑Signature‑256` 검증 추가
- Release 3종/PR 상세 3종/Security 쓰기 액션 라우트 정리
- 동시 2포트(5182·5199) 운영 절차/스크립트 수록
- 트러블슈팅(백틱/포트/마운트/401/403) 케이스 보강

---

## 13. 부록 — 자주 쓰는 명령 모음
```powershell
# 정리
docker rm -f ghmon-5182 ghmon-5199 2>$null
# 기동(5182/5199)
# …(본문 4.3/4.4 참조)…
# 헬스/레포 확인
$B='http://localhost:5182/api/ghmon'; irm "$B/health" | ConvertTo-Json -Depth 4
$B='http://localhost:5199/api/ghmon'; irm "$B/health" | ConvertTo-Json -Depth 4
```


###명령어###

help # 사용 가능한 명령 목록

scan # 리포 스캔(워크플로/보안/중복)

test # 기본 테스트/스모크

rewrite <path> # 지정 경로 포맷/정리

fix <issue-id|path> # 자동 수정 루틴


