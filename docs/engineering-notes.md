# engineering notes

실제로 겪은 함정과 비직관적인 동작. 항목마다 "무엇이 틀렸나 → 무엇이 맞나 → 근거"를 적는다.
같은 실수가 두 번 나오면 이 문서가 아니라 훅·테스트·`jig.json` 으로 옮길 수 있는지 먼저 본다.

## 알려진 실패

### 저장소 폴더를 옮기면 새 프로세스를 띄우는 테스트 38건이 실패한다 (2026-12-31 확인)
- 증상: `ModuleNotFoundError: No module named 'workflow'` — `test_worker.py` 의 `test_server_module_imports_first_in_a_fresh_process` 36건과 `test_worker_module_loads_like_python_dash_m`, `connector/test_cli.py::test_module_help_runs`. `runloom` 명령도 같은 오류로 죽는다.
- 원인: editable 설치(`pip install -e`)의 `.pth` 가 옮기기 전 경로를 가리킨다. pytest 안에서는 `pythonpath = ["src"]` 덕에 import 되므로 나머지 테스트는 통과한다. 코드 결함이 아니고 CI 는 통과한다.
- 해결: 저장소 루트에서 `python3 -m pip install -e ".[dev]"`. 셀프호스트 러너(launchd)의 작업 폴더도 옛 경로이므로 `deploy/selfhost/install-runner.sh` 를 다시 돌려야 한다.

## 2026-10-22 서버 모듈의 순환 import 가 테스트에서 보이지 않았다
- 틀린 것: pytest 가 통과하니 worker 도 뜬다고 봤다. 테스트 안의 import 순서가 순환을 가려, 셀프호스트 worker 는 시작하자마자 죽고 재시작만 반복했다.
- 맞는 것: `python3 -m` 과 같은 조건(새 프로세스에서 그 모듈을 먼저 import)으로 확인한다. 지금은 `test_worker.py` 가 서버 모듈마다 검사한다.
- 근거: `aeb67a1` (#9)

## 2026-09-20 · 2026-10-09 고정 시각을 쓴 테스트가 날짜가 지나자 실패했다 (두 번)
- 틀린 것: 러너의 마지막 확인 시각을 고정 `NOW` 로 넣었다. 웹 요청은 실제 시계를 쓰므로, 실제 시각이 `NOW` + 90초를 넘기자 러너가 꺼진 것으로 판정됐다.
- 맞는 것: 실제 시계와 비교되는 값은 실제 시각 기준(`utc_now()`, `max(NOW, 실제 시각)`)으로 넣는다. 꺼짐을 시험할 때만 고정 시각을 쓴다.
- 근거: `d01773b`, `e5b3783`

## 2026-10-22 동시 실행 테스트가 sqlite 연결을 나눠 써 CI 에서 간헐 실패했다
- 틀린 것: 두 스레드 안에서 테스트의 sqlite 연결로 업무 주소를 읽었다 (`sqlite3.InterfaceError`).
- 맞는 것: DB 에서 읽을 값은 스레드 밖에서 미리 만든다.
- 근거: `aeb67a1` (#9)
