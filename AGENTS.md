# 프로젝트: workflow — 기존 에이전트 등록과 업무 자동 실행

> Claude Code(`CLAUDE.md` 가 이 파일을 import)와 Codex 가 함께 읽는 프로젝트 규칙의 정본. 자동으로 읽히는 것은 이 파일뿐이다 — 아래 문서는 필요할 때 직접 읽는다.
> 규칙 한 줄마다 실제로 겪은 실패나 명시적 결정이 근거여야 한다. 반복되는 실수는 여기보다 훅·테스트·`jig.json` 으로 옮긴다.

## 문서 (작업 전 읽을 것)

| 파일 | 언제 읽나 |
|---|---|
| `docs/README.md` | 문서 전체 목록과 읽는 순서 |
| `docs/PRD.md` | 기능 범위를 판단할 때 |
| `docs/ARCHITECTURE.md` | 구현할 때 — 4800줄이 넘으니 `grep '^## '` 로 필요한 절만 |
| `docs/CONTRACT.md` | 계약 v1 요청·응답을 만지거나 추가할 때 (계약 테스트 fixture) |
| `docs/adr/` | 설계 결정을 바꾸거나 추가할 때 |
| `docs/GLOSSARY.md` | 이름을 지을 때 — 코드 식별자는 여기 것을 그대로 |
| `docs/engineering-notes.md` | 처음 만지는 영역에 들어갈 때, 테스트가 이유 없이 실패할 때 — 겪은 함정과 알려진 실패 |
| `docs/specs/` | 진행 중인 변경의 명세 (`status: approved` 인 것만 구현 대상). 작업 티켓과 상태는 명세의 `issue:` 가 가리키는 GitHub Issues |
| `phases/` | 2026-12-31 이전 작업의 설계·결정 이력 (`phases/{task}/README.md`). 새 작업은 여기에 만들지 않는다 |

## 기술 스택
- Python 3.13 계열, 시스템 `python3` 사용 (가상환경 없음). [ADR-0002](docs/adr/0002-server-stack-python-fastapi-sqlite.md)
- FastAPI + Uvicorn (웹/API), Jinja2 + CSS + 소량 브라우저 JavaScript (화면), Pydantic v2 (계약 검증), 표준 `sqlite3` + 명시적 SQL (저장), HTTPX (HTTP 클라이언트)
- 로컬 에이전트 어댑터: Codex CLI(`connector/codex.py`, 첫 어댑터 [ADR-0001](docs/adr/0001-first-local-agent-codex.md))·Claude Code CLI(`connector/claude.py`) 2종
- pytest, ruff. 의존성은 `pyproject.toml`

## 아키텍처 규칙
- CRITICAL: 도메인 규칙(`src/workflow/domain/`)은 FastAPI·sqlite3·HTTPX·subprocess·Git 을 import 하지 않는다. DB·HTTP·프로세스·Git 은 `adapters/`·`server/`·`connector/` 경계 모듈에서만 다룬다.
- CRITICAL: `src/workflow/server/`·`src/workflow/connector/`·`src/workflow/cli/` 는 서로 import 하지 않고 `src/workflow/contracts/` 만 공유한다. `cli` 는 `domain`·`adapters` 도 import 하지 않는다 — `contracts`·HTTPX·표준 라이브러리만. [ADR-0034](docs/adr/0034-cli.md)
- CRITICAL: 외부 입력(요청 본문·산출물·근거 문서·모델 응답)에서 셸 명령이나 파일 경로를 받아 실행하지 않는다. 실행 파일과 인자 배열은 어댑터가 고정한다.
- CRITICAL: 비밀값(연결 토큰 `wfc_…`, 멤버 토큰 `wfm_…`(CLI 는 자격 파일 `~/.config/runloom/credentials.json`(0600)과 환경변수 `RUNLOOM_TOKEN` 에서도 읽는다), `OPERATOR_TOKEN`, `OPENAI_API_KEY`, `SESSION_SECRET`, `WORKFLOW_GITHUB_TOKEN`, GitHub App 개인 키·client secret·webhook secret·설치 토큰, 붙여 넣은 GitHub PAT)은 환경변수 또는 비밀 저장소(`adapters/secret_store.py`, 0600 파일)에서만 읽는다. DB·로그·응답·템플릿·백업·Codex 프로세스 환경에 넣지 않는다. 설치 토큰은 프로세스 메모리에만 둔다. [ADR-0017](docs/adr/0017-github-app-connection.md)
- 상태 전환·중복 방지·완료 판정은 `docs/ARCHITECTURE.md` 계약 v1 과 `docs/CONTRACT.md` 예시를 따른다. 모델의 "완료했다" 응답이나 프로세스 종료 코드만으로 완료 처리하지 않는다.
- 이름은 `docs/GLOSSARY.md` 의 코드 식별자를 그대로 쓴다 (`Execution` ≠ `run`, `Agent` ≠ `connector`, `outcome` ≠ 상태).
- 업무 종류·후속 규칙은 워크스페이스 등록 데이터다(ADR-0009). 새 단계를 붙일 때 `composition.py`·`worker.py` 에 종류 이름 분기를 늘리지 않는다 — 규칙 행으로 되는지가 설계 기준.
- 테스트 배치: `tests/` 가 `src/` 구조를 따라간다. `src/workflow/domain/selection.py` → `tests/workflow/domain/test_selection.py`. `jig.json` 의 `tdd` 가 이 배치를 강제한다.

## 공개 데모 (종료)
- 공모전 공개 데모(진단 데모·대본 에이전트·VM 배포)는 2026-10-09 종료했고 VM 도 내렸다. 코드는 태그 `contest-demo-2026` 에만 있다 ([ADR-0029](docs/adr/0029-demo-shutdown-main-single-branch.md)). 배포 형태는 셀프호스트 하나다.

## 작업 방식 (jig)
[ADR-0035](docs/adr/0035-jig-workflow.md) 부터 새 작업은 jig 로 한다.
- 새 기능, 사용자에게 보이는 동작 변경, 인터페이스·데이터 구조 변경은 `/jig:spec` → 사용자 승인 → `/jig:build` 순서로 한다. 승인된 명세 없이 이런 변경을 하지 않는다.
- 그 밖의 수정(명세와 다르게 동작하는 버그 수정, 오타, 동작이 그대로인 리팩터링, 의존성 갱신, 문서 수정)은 명세 없이 한다. 코드를 고치면 TDD 훅은 그대로 적용되고, 증거는 커밋 메시지에 남긴다.
- CRITICAL: 테스트를 먼저 쓰고 실패를 확인한 뒤 구현한다 (TDD). 훅이 `jig.json` 의 `tdd` 규칙으로 강제한다.
- 완료는 증거로 판단한다: 실행한 명령과 결과를 명세의 `log.md` 에 남긴다. "될 것이다"는 완료가 아니다.
- 명세·문서·코드가 서로 다르면 스스로 고르지 말고 사용자에게 묻는다.
- `jig.json` 은 검증 기준이다. 바꿔야 하면 이유를 대고 사용자 승인을 받는다.
- 브랜치는 `main` 하나다. 작업 브랜치에서 `main` 행 PR 을 열고, CI(`test`)·Claude 리뷰(`review`) 필수 검사가 통과한 뒤 사람이 GitHub 에서 squash 로 병합한다. `main` 에 직접 push 하지 않는다 — 문서 작업도 PR 이다([ADR-0030](docs/adr/0030-pr-ci-review-flow.md)). PR 본문은 `.github/pull_request_template.md` 를 채우고 명세 경로와 이슈를 적는다 — Claude 리뷰가 그것을 설계로 읽는다.
- 커밋은 conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).

## 명령어
```bash
python3 -m pip install -e ".[dev]"                               # 의존성 설치 — src/workflow 패키지가 있어야 함
python3 -m uvicorn workflow.server.app:app --reload --port 8000  # 개발 서버: 중앙 웹/API
python3 -m workflow.server.worker                                 # 중앙 워커
python3 -m workflow.connector                                     # 로컬 연결 프로그램 (운영자 Mac)
runloom --help                                                    # 사람용 CLI (docs/CLI.md)
                                                                  # 빌드: 없음
python3 -m ruff check .                                           # 린트
python3 -m pytest -q                                              # 테스트 — scripts/ + tests/ (pyproject testpaths)
python3 -m pytest scripts/ -q                                     # 하네스 테스트만
deploy/selfhost/install.sh                                        # 셀프호스트 설치·업그레이드 (Docker compose central·worker, docs/SELFHOST.md)
deploy/selfhost/install-runner.sh                                 # 셀프호스트 러너 launchd 설치 (호스트 Mac)
docker compose -p runloom -f deploy/selfhost/compose.yaml exec central python3 -m workflow.server.backup create  # 셀프호스트 백업 (list · restore <이름> 은 SELFHOST.md)
```

## 하네스 (scripts/) — 이전 방식
> 2026-12-31 까지의 방식이다. 새 작업에는 쓰지 않는다. `phases/` 이력을 읽거나 다시 돌릴 때만 참고한다.

`scripts/execute.py` 는 `phases/{task-name}/` 의 step 을 순차 실행하는 자가 교정 하네스다. 각 step 을 독립된 codex 세션에 위임한다:

```
codex exec --json --dangerously-bypass-approvals-and-sandbox <prompt>
```

- `python3 scripts/execute.py {task-name} --pr [--engine codex|claude]` 로 실행한다. 워크플로우 전체는 `.claude/commands/harness.md` 참고. 2026-09-20 기준 Codex 사용량이 거의 남지 않아 `--engine claude` 로 실행한다.
- `--dangerously-bypass-approvals-and-sandbox` 는 승인 프롬프트·샌드박스를 건너뛴다 (자동화 전용). 외부에서 통제된 환경에서만 쓴다.
- codex 가 사용량 한도로 실패하면 같은 step 을 `claude -p --dangerously-skip-permissions --strict-mcp-config` 로 재실행하고, 그 실행의 남은 step 도 claude 로 돌린다. `--strict-mcp-config` 는 전역 MCP 를 물지 않게 한다 (step 세션은 내장 도구만 쓴다). 어느 엔진이 돌았는지는 `step{N}-output.json` 의 `engine` 에 남는다.
- step 산출물은 `phases/{task-name}/step{N}-output.json`, 진행 상태는 `index.json` 에 기록된다.
- 하네스 스크립트 자체를 수정할 때는 `python3 -m pytest scripts/` 를 green 으로 유지한다.

## 훅
- Claude Code: jig 플러그인 훅이 `jig.json` 을 읽어 테스트 없는 소스 작성을 막고, 턴이 끝날 때 바뀐 파일의 테스트와 ruff 를 돌린다. jig 플러그인이 없으면 이 두 검사는 걸리지 않는다. 위험 명령 차단은 `.claude/settings.json` 에도 있다.
- 대응하는 테스트가 없는 파일(템플릿·CSS·셸 스크립트 등)만 바뀐 턴은 전체 테스트가 돈다(약 7분). [ADR-0030](docs/adr/0030-pr-ci-review-flow.md) 의 "턴마다 관련 테스트만" 에 대한 의도된 예외다.
- Codex: `scripts/hooks/codex-block-dangerous.sh` / `codex-tdd-guard.sh` / `codex-verify-gate.sh` 가 codex 입출력 형식(apply_patch 패치 텍스트, `decision: block`)을 같은 디렉터리의 `tdd-guard.sh`·`verify.sh` 로 변환한다. 이 파일들은 `~/.codex/hooks.json`(전역)이 저장소 루트에서 찾아 실행하므로 프로젝트에 `.codex/hooks.json` 을 두지 않는다 — 두면 이중 실행된다. 실행 권한(`chmod +x`)이 없으면 전역 훅이 건너뛴다. jig 의 `codex/install-hooks.py` 를 설치하면 이것과 겹친다.
- TDD 배치 규칙은 `jig.json`(Claude Code)과 `tdd-guard.sh`(Codex) 두 곳에 있다. 하나를 바꾸면 다른 쪽도 맞춘다.
