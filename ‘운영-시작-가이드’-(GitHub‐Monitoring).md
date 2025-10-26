Welcome to the kobong-orchestrator wiki!
# 운영 시작 가이드 (GitHub-Monitoring) — 1페이지 요약

> 목적: 팀원이 누구든 **5분 내**에 `GitHub-Monitoring`을 기동/점검/운영하도록 표준 절차를 한 장으로 제공합니다.  
> 상태: 운영 중 (DEV=5182, MOCK=5199). KST(Asia/Seoul) 기준.

## 1. API Base 연결
- 브라우저로 `GitHub-Monitoring-Min.html` 열기  
- **Settings → API Base**: `http://localhost:5182/api/ghmon` 입력 → **적용**  
- 상단 헬스 인디케이터가 **GREEN**이면 정상

## 2. 포트/역할 표
| 포트 | 역할  | 비고 |
|-----:|:-----|:-----|
| 5182 | DEV  | 기본 운영, UI API Base로 연결 |
| 5199 | MOCK | 격리/리허설/디버그용, 동일 UI로 스위칭 가능 |

## 3. 헬스 & 스모크 체크
- REST: `GET http://localhost:5182/api/ghmon/health` → `{ "ok": true }`  
- UI: 상단 상태 표시, 또는 **Overview** 카드의 헬스 버튼  
- (옵션) 스케줄: 매일 **09:00 KST** 헬스 스모크 실행하도록 워크플로 cron 활성화

## 4. Slash 명령 (AK Dispatch)
> GitHub Actions → **AK Dispatch (slash commands)** → *Run workflow* → 입력 예시
