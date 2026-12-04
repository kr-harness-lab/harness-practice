# projects/trip — 일정을 짜고, 검사하고, 내가 고르는 여행 계획

프로젝트 3 여행 계획의 일정을 짜는 상태입니다. 조사 subagent 넷이 남긴 `research/*.json` 과 `trip.yaml` 을 일정 subagent(planner)가 읽어 날짜별 일정 안을 두세 개 `plans/<번호>.json` 에 짭니다. `constraints.py` 가 안마다 날짜 · 운영 시간 · 하루 이동 한도 · 출처를 코드로 확인하고, 거부된 안은 이유와 함께 exit code 1 로 돌려보냅니다. 거부가 없으면 안마다의 판정을 고를 칸 `choices.md` 에 쓰고, 그중 하나를 골라 `choose.py <번호>` 로 `plan.json` 을 확정합니다.
작업은 저장소 안의 `projects/trip` 한 폴더에서 이어 합니다. `reference/15` · `reference/16` 는 차시마다의 시작 상태라 보기만 합니다. 차시를 넘길 때는 `tools/advance.py` 가 그 차시에 더해지거나 바뀐 실습 파일만 가져오고, 내가 고친 파일은 덮어쓰지 않습니다.

| 파일 | 하는 일 |
|---|---|
| `trip.yaml` | 내 여행 — 도시 · 나라 · 첫날 · 마지막 날 · 숙소 출발 기준 시각 · 마지막 장소 출발 한도 · 하루 이동 시간 합계 한도(분) |
| `examples/agents/weather.md` · `culture.md` · `news.md` · `sights.md` | 조사 subagent 넷 — 각자 `research/<이름>.json` 에 결과를 남긴다 |
| `examples/agents/planner.md` | 일정 subagent — `research/*.json` 과 `trip.yaml` 을 읽어 `plans/<번호>.json` 에 일정 안을 짠다. 웹은 조사하지 않는다 |
| `constraints.py` | constraint check — 안마다 모양(여행 날짜마다 한 번 · `HH:MM` · 0 이상의 정수 분 · 출발이 도착보다 이르지 않음)을 먼저 보고, 날짜 · 운영 시간 · 하루 이동 한도 · 출처를 확인한다. 모두 통과 exit code 0, 거부가 있으면 이유와 1, 거부는 없지만 확인 못 한 정보가 남았으면 3. 거부가 없으면 `choices.md` 를 쓴다 |
| `choose.py` | `uv run python choose.py <번호>` — 고른 안을 같은 검사로 한 번 더 확인하고 `plan.json` 으로 확정한다. 거부된 안은 확정하지 않는다(exit code 1) |
| `examples/settings.json` | 경로 hook 을 거는 설정 — `.claude/settings.json` 으로 복사한다 |
| `.claude/hooks/protect.py` | PreToolUse hook — planner 는 `plans/<번호>.json` 에만, 조사 subagent · 본 세션은 `research/` 안의 `.json` 에만 쓰게 한다(허용 exit code 0, 막음 2). 조사 subagent 와 자기 파일의 짝은 보지 않는다. `plan.json` 은 어느 subagent 도 쓰지 못한다 |
| `fixtures/hook/` | Claude 없이 hook 을 시험하는 입력 — planner 의 일정 안 쓰기(`write-plan.json`) · planner 의 `plan.json` 쓰기(`write-final.json`)와 조사 결과 쓰기 · 막는 경우 넷 |
| `fixtures/ok/` · `fixtures/bad/` | Claude 없이 constraint check 를 시험하는 여행 폴더 — 가능한 일정 하나(`ok`)와 불가능한 일정 하나(`bad`) |
| `research/` · `plans/` | 조사 결과와 일정 안이 모이는 폴더 |

일정 안의 모양은 이렇습니다. 장소마다 `ref` 에 조사 결과 항목의 id 를 적고, `source` · `checked` 는 그 항목의 값을 그대로 옮깁니다.

```json
{"option": 1, "title": "",
 "days": [{"date": "YYYY-MM-DD",
           "stops": [{"ref": "sights-1", "name": "", "arrive": "09:30", "depart": "11:00", "stay_minutes": 90, "move_minutes": 30, "source": "", "checked": "확인"}]}]}
```

여행 날짜는 `days`에 하루 한 번씩 모두 적고, 들르는 곳이 없는 날은 `stops`를 빈 목록 `[]`으로 둡니다. `move_minutes`는 앞 장소에서 그 장소까지의 이동 시간을 planner가 추정한 값입니다. 첫 장소까지는 숙소에서 `day_start`에 출발하는 것으로 계산합니다. 검사는 구간마다 도착 시각이 가능한지와 하루 이동 합계가 한도 안인지 확인합니다.

## 이 차시 파일 가져오기

작업은 앞 차시와 같은 `projects/trip` 에서 이어 합니다. 이번 차시에 더해지거나 바뀐 실습 파일만 `reference/16` 에서 가져옵니다.

```bash
cd ~/harness-practice/projects/trip
uv run python ../../tools/advance.py trip 16
uv sync
```

`advance.py`는 `+`(새 파일), `~`(배포본을 새 버전으로 교체), `=`(수정한 작업 파일 유지)를 표시합니다. 이 명령으로 조사 담당 넷과 `planner`의 정의가 `.claude/agents/`에, hook 설정은 `.claude/settings.json`에 배치됩니다. `uv sync`가 성공하면 실습을 계속합니다.

수정한 파일의 배포본도 바뀌었다면 `!`로 두 버전의 차이를 보여 주고 exit code 1로 멈춥니다. 필요한 변경을 작업 파일에 옮긴 뒤 그 파일을 유지하려면 `--keep <파일>`을 붙여 다시 실행합니다. `<파일>`은 `projects/trip` 기준 경로입니다.

가져온 배포 파일을 커밋할 때는 저장소 맨 위에서 `git status --short projects/trip`으로 커밋할 파일을 먼저 확인합니다.

조사 결과가 아직 없다면 `trip.yaml`에 여행 조건을 적고 아래 명령으로 조사부터 실행합니다. `ls .claude/agents`에서 정의 파일 다섯 개를, 조사 뒤에는 `ls research`에서 결과 JSON 네 개를 확인합니다.

```bash
claude -p "weather · culture · news · sights subagent 를 차례로 불러 각자 결과 파일을 남기게 하세요. 직접 조사하지 마세요. 넷이 끝나면 research/ 의 결과 파일 넷을 읽고, 파일마다 항목 수와 「모름」 인 항목 수를 알려 주세요." --allowedTools "Agent,WebSearch,WebFetch,Write"
ls research                                                                # culture.json  news.json  sights.json  weather.json
```

`claude -p` 는 Claude 를 부르고, subagent 넷이 웹을 조사합니다. 넷이 끝날 때까지 화면에는 아무것도 찍히지 않습니다. `ls research` 에 결과 파일 넷이 모두 보이면 아래 「실행」 으로 갑니다. 결과는 실행마다 다릅니다.

## 실행

```bash
uv run python .claude/hooks/protect.py < fixtures/hook/write-plan.json    # 허용 — exit code 0
uv run python .claude/hooks/protect.py < fixtures/hook/write-final.json   # 막음 — exit code 2
tail -n 2 hook-log.jsonl
uv run python constraints.py fixtures/ok                                  # 통과용 — exit code 0
uv run python constraints.py fixtures/bad                                 # 조건 위반 — 이유와 exit code 1
```

`hook-log.jsonl`에 이번 시험 기록만 들어 있다면 `rm hook-log.jsonl`로 지운 뒤 실제 후보를 만듭니다.

```bash
claude -p "uv run python constraints.py를 실행하세요.
exit code가 1이면 검사 출력을 그대로 planner에게 넘겨 일정을 짜게 하고 다시 검사하세요. 처음 짜기까지 세 번입니다. 세 번째로 짠 뒤 다시 검사했는데도 exit code가 1이면 마지막 검사 출력을 알려 주고 멈추세요.
exit code가 0이나 3이면 멈추고 choices.md에서 고르라고 알려 주세요. 일정은 직접 짜지 마세요." --allowedTools "Agent,Read,Write,Bash(uv run python constraints.py)"
uv run python constraints.py                                               # 내가 한 번 더 검사
cat choices.md                                                             # 고를 칸
uv run python choose.py 2                                                  # 고른 번호로 plan.json 확정
```

`claude -p`는 Claude를 부릅니다. 본 세션이 먼저 검사를 실행하고, 일정 안이 없거나 거부된 안이 있으면(exit code 1) 그 출력을 planner에 넘겨 후보를 받은 뒤 다시 검사합니다. `--allowedTools`로 지정한 도구 호출은 별도 승인 질문 없이 실행됩니다. `trip.yaml`의 조건을 바꾼 뒤 같은 명령을 다시 실행하면, 새 조건에서 거부된 안만 다시 짜도록 요청합니다. 일정 안과 검사 결과는 실행마다 다릅니다.
