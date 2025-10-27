좋지요! 아래 내용을 그대로 복사해 **GitHub Wiki** 새 페이지로 올리면 됩니다. (제목 예시: `운영 시작 가이드 (Orchestrator-Monitoring)`)

---

# 운영 시작 가이드 (Orchestrator-Monitoring)

> **목표**: 초보도 “복붙”만으로 **기동 → 점검 → UI 오픈**까지 바로 됩니다.
> **포트 표준**: ORCHMON `DEV=5183`, `MOCK=5193` (SSE/WS/REST 동일 스키마). 

---

## 0) 한눈에 보기 (TL;DR)

```powershell
# 1) 충돌 포트(5183/5193) 정리
Get-NetTCPConnection -ErrorAction SilentlyContinue |
  ? { $_.LocalPort -in 5183,5193 } |
  Select-Object -Expand OwningProcess -Unique |
  % { try{ Stop-Process -Id $_ -Force -ErrorAction Stop; "killed PID=$_" }catch{} }

# 2) MOCK(5193)·DEV(5183) 기동 (Node는 PATH 또는 Program Files 기준)
$NODE = (Get-Command node).Source
$SRV  = 'D:\ChatGPT5_AI_Link\dosc\Kobong-Orchestrator-VIP\containers\orch-shells\server.js'
$env:PORT='5193'; $env:MODE='MOCK'; Start-Process -WindowStyle Hidden $NODE $SRV
$env:PORT='5183'; $env:MODE='DEV' ; Start-Process -WindowStyle Hidden $NODE $SRV

# 3) 헬스·API·로컬 UI 열기
Start-Process "http://localhost:5193/health"
Start-Process "http://localhost:5193/api/orchmon"
$HTML='D:\ChatGPT5_AI_Link\dosc\Kobong-Orchestrator-VIP\Orchestrator-Monitoring\webui\Orchestrator-Monitoring-Su.html'
Start-Process $HTML
```

위 스니펫은 프로젝트 문서의 “부팅 기동” 절차를 깔끔히 요약한 것입니다.  

---

## 1) 폴더 구조 & 역할

```
D:\ChatGPT5_AI_Link\dosc\Kobong-Orchestrator-VIP\
└─ Orchestrator-Monitoring\
                         │  ├─ webui\
                         │  ├─ Orchestrator-Monitoring-Su.html               # 메인 UI (고정/불변)
                         │  └─ public\
                         │     ├─ xterm\xterm.js, xterm.css                  # 터미널 자산(고정/불변)
                         │     ├─ img\STS_LOGO-크림색.png, STS_LOGO-광택.png  # 브랜드 로고
                         │     └─ booster\*.js                               # 기능 확장 모듈(추가만)
                         ├─ scripts\g5\                                      # PowerShell7 운영 스크립트
                         │  ├─ Install-OrchMon-AutoStart.ps1                 # 자동 기동/자동 오픈
                         │  ├─ 01_Freeze-OrchMonSnapshot.ps1                 # 스냅샷(zip) 생성
                         │  ├─ 03_Smoke-OrchMon.ps1                          # 헬스/API/SSE 스모크
                         │  └─ Lock-OrchUI.ps1                               # 디자인 고정(ACL+R/O)
                         ├─ containers\orch-shells\                          # 서버(MOCK/DEV) 자산
                         │  ├─ server.js                                     # 헬스/API/SSE/WS
                         │  ├─ package.json,
                         │  ├─ Dockerfile.windows 
                         │  └─ package-lock.json
                         ├─ logs\                                            # 서버/자동시작 로그
                         └─ release\                                         # 스냅샷 ZIP 보관
```

  

---

## 2) 엔드포인트·채널

* **헬스**: `GET /health`
* **베이스 정보**: `GET /api/orchmon`
* **타임라인**: `SSE /api/orchmon/timeline`
* **셸(WS)**: `WS /api/orchmon/shell?role=`
  엔드포인트 표와 단축 스크립트는 운영 문서 부록을 따릅니다.  

---

## 3) 시작 절차 (권장 순서)

1. **포트 정리**: 5183/5193 점유 프로세스 종료(위 TL;DR ①). 
2. **서버 기동**: `server.js`를 MOCK→DEV 순서로 시작(위 TL;DR ②). 
3. **점검**: `http://localhost:5193/health`, `/api/orchmon` 확인(위 TL;DR ③). 
4. **UI 오픈**: 로컬 HTML(`…\webui\Orchestrator-Monitoring-Su.html`) 오픈. 
5. (선택) **자동 시작** 설치: `scripts/g5/Install-OrchMon-AutoStart.ps1 -Install -Now`

   * 부팅 시 서버, 로그인 시 **헬스/API/UI 자동 오픈**(운영 스크립트 표준). 

---

## 4) UI 가이드 (변경 금지 원칙)

* UI 정적 파일은 **불변**입니다. 기능 확장은 `public/booster/*.js`로만 추가합니다. 
* Settings 탭에서 **API Base 점검/적용** 후 새로고침(헬스 OK가 우선).
* 포트 정책 표는 다음과 같습니다. (UI/AK/ORCHMON 매트릭스) 

---

## 5) 스모크 테스트

```powershell
# 표준 스모크(헬스/엔드포인트/타임라인)
pwsh -File .\scripts\g5\03_Smoke-OrchMon.ps1 -Port 5193
```

정상 기준: `/health` 200 & `{ok:true}`, `/api/orchmon` 200, `/api/orchmon/timeline` SSE 수신. (운영 문서 기준) 

---

## 6) 문제 해결(트러블슈팅)

* **포트 충돌(EACCES, already in use)** → 5183/5193 **포트 정리** 후 재기동. 
* **Windows Containers 아님** → Docker Desktop에서 *Switch to Windows containers…*. 
* **node-gyp/빌드툴 오류** → VS 2019+ “Desktop development with C++” 설치 또는 컨테이너 MSI 방식. 
* **(UI) 엔터 두 줄/캐럿** → 라인모드 고정판 사용, 안 되면 Ctrl+F5. 

---

## 7) 운영 스크립트 모음

* **자동 기동 설치**: `scripts/g5/Install-OrchMon-AutoStart.ps1 -Install -Now`
* **스냅샷 ZIP**: `scripts/g5/01_Freeze-OrchMonSnapshot.ps1`
* **스모크**: `scripts/g5/03_Smoke-OrchMon.ps1 -Port 5193`
* **디자인 고정/해제**: `scripts/g5/Lock-OrchUI.ps1 -Action Lock|Unlock`
  (부록 링크를 그대로 사용하세요) 

---

## 8) 팀 가드라인 (다른 GPT-5에게도 동일 적용)

```
[PROJECT GUARD]
이 저장소는 Orchestrator-Monitoring(고정판) 운영입니다. UI 변경 금지.
허용: containers/orch-shells/server.js(MOCK/DEV), 로그/헬스/자동기동 스크립트 개선만.
항상 API_BASE는 현재 설정을 우선하며, 새 코드/패치는 UI 구조/디자인을 바꾸지 않습니다.
무결성 위반(Orchestrator-Monitoring-Su.html, public/xterm/*) 제안을 금지합니다.
[END]
```



---

## 9) 부록 — 컨테이너/CI 표준(선택 적용)

* 포트 매트릭스 및 수용 기준(AC) 체크리스트는 프로젝트 통합 운영 계획서 §10을 따릅니다.
  (예: DEV: 5181/5182/5183, MOCK: 5191/5199/5193, `/health` 통과 전 위험 버튼 비활성 등) 

---

### Wiki에 올리는 팁

* 페이지 이름: `운영 시작 가이드 (Orchestrator-Monitoring)`
* 사이드바에 **“시작하기”** 섹션 고정 → 본 문서 링크.
* 관련 문서(운영 매뉴얼/통합 계획서/부팅 기동) 링크를 하단에 **참고**로 추가.

필요하면 이 페이지를 **README용 축약판**이나 **PDF 출력판**으로도 바로 뽑아드릴게요.
