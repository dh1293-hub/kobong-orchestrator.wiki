아래 내용을 그대로 **위키 새 페이지**에 붙여 넣으면 됩니다.
제목 예시: `Self-Hosted 운영 가이드 (Windows · kobong-orchestrator)`

---

# Self-Hosted 운영 가이드 (Windows)

우리 레포의 GitHub Actions를 **자체 러너(KO-GHMON)** 로 안정적으로 돌리는 방법을 한 페이지로 정리했습니다.
대상: `health/smoke`, `ak-dispatch` (self-hosted), `ci/webui`(hosted).

---

## 1) 요약

* 러너 위치: GHMON 서버가 떠 있는 **Windows PC**
* 러너 라벨: `self-hosted, Windows, X64, ghmon-safe`
* 핵심 워크플로:

  * `health/smoke`: 매일 09:00 KST, `http://localhost:5182/5199` 헬스 체크
  * `ak-dispatch`: 수동 실행, self-hosted 고정
  * `ci/webui`: GitHub-hosted(보안상 권장), 로그 아티팩트 업로드

---

## 2) 설치 (Runner 등록 → 서비스 기동)

> PowerShell 7 **관리자**로 실행. 폴더는 예시: `C:\actions-runner\kobong-orchestrator`

### 2.1 러너 패키지 풀기

```powershell
Set-Location 'C:\actions-runner\kobong-orchestrator'
Expand-Archive -Path .\actions-runner-win-x64-*.zip -DestinationPath . -Force
```

### 2.2 러너 등록(레포 연결)

> 레포 화면: **Settings → Actions → Runners → New self-hosted runner → Windows** 에서 URL과 토큰 복사

```powershell
.\config.cmd --url https://github.com/<OWNER>/<REPO> `
             --token <RUNNER_TOKEN> `
             --unattended `
             --name "KO-GHMON" `
             --labels "self-hosted,ghmon-safe"
```

### 2.3 서비스로 실행(권장)

`svc.cmd`가 있으면:

```powershell
.\svc.cmd install
.\svc.cmd start
.\svc.cmd status  # Running이면 정상
```

`svc.cmd`가 없으면(패키지 레이아웃 차이) **RunnerService 직접 사용**:

```powershell
.\bin\RunnerService.exe install
.\bin\RunnerService.exe start
.\bin\RunnerService.exe status
```

### 2.4 자동 시작(재부팅 대비)

```powershell
$svc = (Get-Service -Name 'actions.runner*').Name
sc.exe config $svc start= auto
```

**확인:** 레포 → **Settings → Actions → Runners** 에서 `KO-GHMON`이 **Online / Idle**.

---

## 3) 워크플로 설정 표준

### 3.1 러너 고정 + 포크 PR 가드

```yaml
jobs:
  ping:
    runs-on: [self-hosted, ghmon-safe]
    if: ${{ github.event_name != 'pull_request' || github.event.pull_request.head.repo.fork == false }}
```

### 3.2 로컬 액션 부트스트랩(Checkout 없이 .github/actions 사용)

```yaml
- name: Bootstrap local actions (no git)
  shell: pwsh
  run: |
    $ErrorActionPreference='Stop'
    $repo='${{ github.repository }}'
    $ref ='${{ github.sha }}'
    $zip = Join-Path $env:RUNNER_TEMP 'repo.zip'
    $tmp = Join-Path $env:RUNNER_TEMP 'repo'
    if (Test-Path $tmp) { Remove-Item -Recurse -Force $tmp }
    New-Item -ItemType Directory -Force -Path $tmp | Out-Null
    $Headers=@{
      Authorization="Bearer $env:GH_TOKEN"
      "X-GitHub-Api-Version"="2022-11-28"
      "User-Agent"="bootstrap-actions"
      Accept="application/vnd.github+json"
    }
    $owner,$name = $repo.Split('/')
    $url = "https://api.github.com/repos/$owner/$name/zipball/$ref"
    Invoke-WebRequest -Uri $url -Headers $Headers -OutFile $zip
    Expand-Archive -Path $zip -DestinationPath $tmp -Force
    $root = Get-ChildItem -Directory $tmp | Select-Object -First 1
    $dst  = Join-Path $env:GITHUB_WORKSPACE '.github'
    New-Item -ItemType Directory -Force -Path $dst | Out-Null
    Copy-Item -Path (Join-Path $root.FullName '.github\actions') -Destination $dst -Recurse -Force
    Remove-Item $zip -Force
```

### 3.3 Git 미사용 전개(ZIP) + 로그 업로드(409 방지)

```yaml
- uses: ./.github/actions/zip-fetch
  with:
    ref: ${{ github.sha }}

- uses: ./.github/actions/publish-logs
  if: always()
  with:
    logdir: logs
    name: <workflow>-logs
```

---

## 4) health/smoke 최소 예시(Self-Hosted · localhost 기본값)

```yaml
name: health/smoke
on:
  schedule: [ { cron: "0 0 * * *" } ]     # 09:00 KST
  workflow_dispatch:
    inputs:
      base5182: { description: "override (empty -> http://localhost:5182)", default: "" }
      base5199: { description: "override (empty -> http://localhost:5199)", default: "" }

jobs:
  ping:
    runs-on: [self-hosted, ghmon-safe]
    if: ${{ github.event_name != 'pull_request' || github.event.pull_request.head.repo.fork == false }}
    steps:
      - name: Bootstrap local actions (no git)
        shell: pwsh
        run: |  # ← 위 표준 블록 그대로
          <중략>

      - uses: ./.github/actions/zip-fetch

      - name: Resolve base URLs (self-hosted defaults)
        id: bases
        shell: pwsh
        run: |
          $b1 = if ('${{ github.event.inputs.base5182 }}' -eq '') { 'http://localhost:5182' } else { '${{ github.event.inputs.base5182 }}' }
          $b2 = if ('${{ github.event.inputs.base5199 }}' -eq '') { 'http://localhost:5199' } else { '${{ github.event.inputs.base5199 }}' }
          "B1=$b1" | Out-File -FilePath $env:GITHUB_OUTPUT -Append -Encoding utf8
          "B2=$b2" | Out-File -FilePath $env:GITHUB_OUTPUT -Append -Encoding utf8

      - name: Ping GHMON 5182 / 5199
        shell: pwsh
        run: |
          $B1='${{ steps.bases.outputs.B1 }}'
          $B2='${{ steps.bases.outputs.B2 }}'
          function Test-Health($base){ try { (Invoke-RestMethod "$base/api/ghmon/health" -TimeoutSec 8).ok } catch { $false } }
          $ok1 = Test-Health $B1; $ok2 = Test-Health $B2
          if (-not (Test-Path logs)) { New-Item -ItemType Directory -Force -Path logs | Out-Null }
          "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] 5182=$ok1  5199=$ok2  B1=$B1  B2=$B2" |
            Tee-Object -FilePath "logs/health-smoke.log" -Append
          if (-not ($ok1 -and $ok2)) { Write-Error "health failed"; exit 1 }

      - uses: ./.github/actions/publish-logs
        if: always()
        with: { logdir: logs, name: health-logs }
```

---

## 5) 운영 명령(서비스)

```powershell
# 상태
Get-Service 'actions.runner*'

# 시작/중지
sc.exe start  actions.runner.<owner>.<repo>.KO-GHMON
sc.exe stop   actions.runner.<owner>.<repo>.KO-GHMON

# 부팅 자동 시작
sc.exe config actions.runner.<owner>.<repo>.KO-GHMON start= auto
```

**로그 위치:** 러너 폴더의 `_diag` 디렉터리 / 각 워크플로의 아티팩트(zip).

---

## 6) 트러블슈팅 (실제 사례 중심)

* **`git.exe exit code 128` / 체크아웃 경고**
  → Git 미사용 전개로 해결: **zip-fetch**(GitHub API zipball) 사용.

* **`Can't find 'action.yml' ... Did you forget to run actions/checkout`**
  → **Bootstrap local actions** 스텝으로 `.github/actions`를 먼저 전개.

* **YAML 파서 오류: `Mapping values are not allowed`**
  → `description:`에 **콜론(:)** 이 있으면 값 전체를 따옴표로 감싸기.
  → composite `inputs.default`에 `${{ }}` 사용 금지(런타임에서 처리).

* **`Unrecognized named-value: 'secrets'` in `if:`**
  → 시크릿은 **스텝에서 먼저 `outputs`로 해석**하고, `if:`에는 `steps.<id>.outputs...`만 사용.

* **러너 서비스 오류**

  * `1060` (서비스 없음) → **먼저 설치** 후 시작.
  * “installutil.exe 먼저” 팝업 → `RunnerService.exe install → start` 순서.
  * “Waiting for a runner…” 지속 → 러너 **Online**인지, `runs-on` 라벨 일치 확인.

* **Artifacts 409 충돌**
  → 업로드 이름에 `${{ github.run_id }}-${{ github.run_attempt }}` 포함(우리 `publish-logs`가 처리).

* **호스티드에서 localhost 핑 실패**
  → 호스티드 VM은 내 PC의 localhost에 접근 불가.
  외부 주소(공인 IP/도메인/터널) 사용 또는 **self-hosted로 실행**.

---

## 7) 보안 수칙(퍼블릭 레포)

* **Settings → Actions → General**

  * “Require approval for all outside collaborators” **ON**
  * Workflow permissions: **Read** (기본)
* **잡 제한**: `runs-on: [self-hosted, ghmon-safe]` 로 특정 러너만 사용
* **fork PR 가드**: `if:` 한 줄로 차단(위 3.1)

---

## 8) 부록

* **README 배지**

  ```md
  [![health/smoke](https://github.com/<OWNER>/<REPO>/actions/workflows/health-smoke.yml/badge.svg)](https://github.com/<OWNER>/<REPO>/actions/workflows/health-smoke.yml)
  ```
* **러너 업데이트**

  1. 레포의 Runners 페이지에서 **New self-hosted runner** 안내 버전으로 새 zip 다운로드
  2. 서비스 중지 → 압축 덮어쓰기 → 서비스 시작

---

필요하면 이 페이지를 레포 위키에 **“운영 시작 가이드 → Self-Hosted(Windows)”**로 연결해 주세요. 다른 환경(리눅스/터널 구성) 버전도 원하면 바로 만들어 드릴게요.
