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
- 실행 결과는 Actions 로그/PR 코멘트로 확인
- 실패 시에도 워크플로는 notice로 남기고, 리틀롤백 가이드 참조

## 5. 릴리즈/보호 규칙
- `main` 브랜치 보호(필수 체크 통과 + 1인 이상 리뷰)  
- 태그: `vX.Y.Z`(릴리즈) / `stable`(이동 태그)  
- 릴리즈는 UI의 **Release Console** 또는 워크플로 입력으로만 생성

## 6. 트러블슈팅(초단기)
1) 헬스가 RED: `docker ps` → 컨테이너 재기동 → `.../health` 재시도  
2) UI가 비응답: API Base 주소 재확인(5182/5199 실수 잦음)  
3) 포트 충돌: 5182/5199 사용 프로세스 종료 후 재기동  
4) 로그 위치: 서버 표준 로그(`logs/*.jsonl`), Actions 콘솔

## 7. 변경 이력
- YYYY-MM-DD: 초기 페이지 등록, 5182/5199 운영 기준 확정


###명령어###

help # 사용 가능한 명령 목록

scan # 리포 스캔(워크플로/보안/중복)

test # 기본 테스트/스모크

rewrite <path> # 지정 경로 포맷/정리

fix <issue-id|path> # 자동 수정 루틴


