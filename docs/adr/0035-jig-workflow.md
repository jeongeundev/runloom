# ADR-0035: 새 작업은 jig 로 — 명세 승인·GitHub Issues 티켓, phase 하네스는 이력으로

결정일: 2026-12-31. 사용자 결정(jig 도입 때 선택지에서 고름).

## 배경

- 기능 개발은 `/harness` → `phases/{task}/` → `scripts/execute.py --pr` 로 해 왔다. jig 는 `/jig:spec` → `docs/specs/NNNN-slug/` 와 GitHub Issues → `/jig:build` 를 쓴다. 둘 다 공식으로 두면 설계 문서의 위치가 갈린다.
- `jig.json` 을 두면 jig 플러그인 훅이 켜져 `.claude/settings.json` 의 `tdd-guard.sh`·`verify.sh` 와 같은 검사를 두 번 한다.

## 결정

1. 새 작업은 jig 흐름으로 한다. `phases/` 는 이력으로 남기고, `scripts/execute.py`·`/harness` 는 파일을 지우지 않되 새 작업에 쓰지 않는다. [ADR-0030](0030-pr-ci-review-flow.md) 1항의 "phase 는 execute.py `--pr` 로" 를 대체한다. PR·필수 검사·squash 병합(2~5항)은 그대로다.
2. Claude Code 의 TDD·턴 종료 검증은 jig 훅이 맡고 `.claude/settings.json` 에서는 뺀다. Codex 는 `scripts/hooks/` 를 계속 쓴다.
3. `jig.json` 의 `commands.test` 는 전체 `pytest` 다. `/jig:build` 가 시작 전 기준 상태를 확인하는 데 쓴다.

## 결과

- 대응하는 테스트가 없는 파일만 바뀐 턴은 전체 테스트(약 7분)가 돈다. jig 훅의 제한은 10분이라, 전체 테스트가 그보다 길어지면 3항을 다시 본다.
- jig 플러그인이 없는 환경의 Claude Code 에는 TDD·검증 훅이 걸리지 않는다. PR 의 CI 가 남는 관문이다.
- TDD 배치 규칙이 `jig.json` 과 `tdd-guard.sh` 두 곳에 있다.
