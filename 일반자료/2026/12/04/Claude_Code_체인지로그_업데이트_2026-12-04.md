# Claude Code 체인지로그 업데이트 — 2.1.336 · 2.1.335

### 앤트로픽 〈Claude Code changelog〉 신규 릴리스 한국어 정리 (2026-12-04 기준)

> **한 줄 요약:** 2026년 12월 3일 하루에 **2.1.335**와 **2.1.336** 두 버전이 연속 배포되었습니다. 기능 추가는 **2.1.335**에 몰려 있고(`claude mcp add --web`, 인자 Tab 완성, 응답의 파일 경로를 클릭해 옆에서 보기, `/claude-api harness-audit`, `Interrupt` 훅, Linux `/desktop`), **2.1.336**은 **Anthropic Enterprise Admin Console에서 관리하는 조직** 지원을 넓히고(관리형 hooks·status line, Bedrock·Mantle·Agent Platform·Foundry base URL, Bedrock 프록시 IdP 로그인, `/status` 행, `allowedAdminConsoleOrgUUIDs`) 안정성을 다지는 릴리스입니다. 두 버전을 합쳐 **추가 34 · 변경 46 · 개선 37 · 버그 픽스 190건, 총 307건**이며, 그중 **`[VSCode]` 태그 항목이 119건(39%)** 입니다. 매일 쓰는 사람이 먼저 체감하는 것은 ① 터미널에서 **파일 경로를 클릭하면 옆 패널에서 해당 줄**이 열리는 점, ② `/model`·`/mcp`·`/effort` 같은 인자에 **Tab 완성**이 붙은 점, ③ 자동 압축이 **포기할 때 그 사실을 한 줄로 알려 주는** 점, ④ `/status`의 `used_percentage`가 **auto-compact 창 기준**으로 바뀐 점입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Code changelog |
| 원문 URL | https://code.claude.com/docs/en/changelog.md |
| 원문 출처 | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (이 페이지는 이 파일에서 생성됨) |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-04 조회 · 원문 1,565,805바이트 · SHA-256 `9b8463e8c853817c52df0ac3c913894658bca0482d0ac4d931b4367d60ff334f` |
| 새로 추가된 릴리스 | **2.1.336 — 2026년 12월 3일**, **2.1.335 — 2026년 12월 3일** |
| 직전 비교 기준 | 2.1.334 — 2026년 12월 1일 (이전 스냅샷 상단, 1,522,687바이트 · SHA-256 `521d803a72453698…`) |
| 이번 버전 구성 | **2.1.336**: 추가 18 · 변경 20 · 개선 30 · 픽스 114 = **182건**<br>**2.1.335**: 추가 16 · 변경 26 · 개선 7 · 픽스 76 = **125건** |
| 이전 스냅샷 대비 diff | **추가 339줄 · 삭제 0줄** — 2.1.334 블록 위에 2.1.336·2.1.335 두 블록이 통째로 삽입되었고, 2.1.334 이하 본문은 바뀌지 않았습니다(+43,118바이트). |
| 확인 명령 | `claude --version` |

> **왜 두 버전인가:** 직전 스냅샷(2026-12-03 오전 수집)의 최상단은 2.1.334였고, 그 뒤 같은 날 2.1.335와 2.1.336이 차례로 올라왔습니다. 두 버전 모두 이전 문서(`Claude_Code_체인지로그_업데이트_2026-12-02.md`)에 없는 내용이므로 한 파일에 함께 정리했습니다. 아래 2장이 2.1.336, 3장이 2.1.335입니다.

---

## 0. 30초 요약

| 흐름 | 내용 | 분량 |
|---|---|---|
| **① Enterprise Admin Console 조직 관리** | 관리형 조직에서 hooks·status line·base URL·IdP 로그인·`/status` 행·`allowedAdminConsoleOrgUUIDs`까지 콘솔에서 배포할 수 있게 넓힘. 반대로 관리 hooks·MCP·credential helper는 조직의 `ANTHROPIC_BASE_URL`을 더 이상 받지 않음 | 2.1.336 중심 |
| **② 터미널 작업 흐름** | 응답·도구 행의 파일 경로를 클릭해 옆에서 해당 줄 보기(전체화면·git 저장소·110열 이상), `/help` 명령 검색, `/model`·`/mcp`·`/effort`·`/tui`·`/color` 인자 Tab 완성, `claude mcp add --web` | 2.1.335 중심 |
| **③ 안정성·성능** | `git status`가 느린 폴더에서 서브에이전트·`/clear`가 30초 멈추던 문제, 긴 diff에서의 프리즈, macOS 업데이트 후 백그라운드 세션 폴더 접근 상실 등 | 버그 픽스 190건(전체의 62%) |
| **④ VS Code 확장** | 새 모양(new look)의 도구 행·권한 카드·대화상자 문구와 속도를 다듬고, 한국어·일본어·중국어 IME 입력 오류, 음성 받아쓰기 유실, 탭 응답 없음 등 굵직한 픽스가 들어옴 | `[VSCode]` 태그 119건 |
| **⑤ 클라우드(웹)·Remote Control** | Outputs의 "Show earlier files", 누락 메시지 자동 재로드, 예약 작업 GitHub 트리거 저장소 순서, 업로드 거부 시 분할 재전송 | `[Claude Code on the web]` 태그 5건 + Remote Control 항목 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| Anthropic Enterprise Admin Console로 조직을 관리하는 관리자 | 콘솔에서 관리형 hooks·status line을 배포할 수 있게 되었고, `allowedAdminConsoleOrgUUIDs`로 로그인 후 조직을 고정할 수 있습니다(API 키·토큰은 계속 허용). 반면 관리형 hooks·MCP 서버·credential helper는 조직의 `ANTHROPIC_BASE_URL`을 받지 않으므로, 그 값을 상속받아 동작하던 사내 프록시 구성은 다시 확인해야 합니다. |
| Bedrock·Mantle·Google Cloud Agent Platform·Foundry 사용자 | 연결에 base URL을 지정할 수 있고, GovCloud에서 base URL이 없으면 FIPS 엔드포인트를 씁니다. Bedrock 프록시는 `/gateway-sign-in/callback`을 IdP에 등록하면 `/login`으로 사내 IdP 로그인이 됩니다. |
| 상태 표시줄·비용 모니터링을 만드는 사람 | `used_percentage`·`remaining_percentage`가 이제 **auto-compact 창** 기준입니다(전체 창 기준이 필요하면 `total_input_tokens / context_window_size`). 2.1.334의 400K 기본값과 맞물려 표시 숫자가 달라집니다. |
| Windows + Bash 도구 사용자 | 2.1.335의 긴 명령·경로 힌트 수정이 2.1.336에서 Team·Enterprise·API 키에도 적용됩니다. 필요하면 `disableWindowsBashCommandSplit`로 명령 분할을 끕니다. |
| VS Code 사용자 | 2.1.335에서 모드 이름이 "Edit automatically" → **"Accept edits"** 로 바뀌었고, Windows 단축키가 **Alt+Y / Shift+Alt+Y**로 바뀌었습니다. 한국어 IME 첫 단어 깨짐, 받아쓰기 마지막 단어 유실 같은 오래된 불편이 함께 고쳐졌습니다. |
| 플러그인·스킬 배포자 | `claude plugin validate`가 `bin/` 폴더가 있는 플러그인(claude.ai가 거부)에 경고하고 `--strict`는 실패합니다. 관리 설정이 요구하는 플러그인도 `claude plugin eval`이 실제로 로드해 평가합니다. |

---

## 1. 이번 릴리스 개요

**2.1.336** (2026년 12월 3일)

- 구성(원문 제목 그대로): `Added` 18건, `Changed` 20건, `30 improvements`, `114 bug fixes` — 합계 182건
- 태그 집계: 코어(CLI·게이트웨이·SDK·Desktop) 94 · `[VSCode]` 83 · `[Claude Code on the web]` 5
- 성격: Enterprise Admin Console 조직 지원 확대 + VS Code 새 모양 안정화 + 대규모 픽스

**2.1.335** (2026년 12월 3일)

- 구성: `Added` 16건, `Changed` 26건, `7 improvements`, `76 bug fixes` — 합계 125건
- 태그 집계: 코어 89 · `[VSCode]` 36
- 성격: 신기능(원격 MCP 추가, Tab 완성, 클릭으로 파일 보기, harness-audit, `Interrupt` 훅) + VS Code 새 모양 문구·단축키 정리

**원문 분량 변화**: 1,522,687바이트 → 1,565,805바이트(+43,118), 줄 수 기준 추가 339줄·삭제 0줄. 2.1.334 이하 과거 버전의 문구는 수정되지 않았습니다.

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 순서와 표현을 최대한 유지해 옮겼습니다.

---

## 2. 2.1.336 (2026-12-03) — 182건

### 2.1 추가(Added) 18건 — 코어 14 · VS Code 4

**Enterprise Admin Console 조직 (4건)**

- **관리형 설정**: Anthropic Enterprise Admin Console에서 관리하는 조직의 설정에 **hooks와 status line**을 적용합니다. 콘솔에 이미 저장된 hooks도 포함됩니다.
- **base URL**: 관리 조직의 Amazon Bedrock, Mantle, Google Cloud의 Agent Platform, Microsoft Foundry 연결에서 **base URL**을 지정할 수 있습니다.
- **Bedrock 프록시 IdP 로그인**: 관리 조직에서 Amazon Bedrock 프록시용 **identity provider 로그인**을 지원합니다. 관리자가 `/gateway-sign-in/callback` 주소를 등록한 뒤 `/login`을 실행합니다.
- **`/status` 행**: 관리 조직용으로 **선택한 AWS 프로필**과 **조직 로그인과 자신의 `ANTHROPIC_BASE_URL`의 관계**를 보여 주는 행이 추가되었습니다.

**터미널·세션 운영 (4건)**

- **Remote Control**: in-process 에이전트 팀원(teammate)의 **권한 요청에 Remote Control에서 응답**할 수 있습니다.
- **`/help`**: 명령 목록에 **검색**이 붙고, 검색 필드가 박스에서 한 줄로 바뀌었습니다(같은 검색이 명령 목록 전반에 적용).
- **Desktop 터미널**: Claude Code Desktop 터미널(macOS·Linux)에서 **파일 이름 클릭**과 **라벨 있는 링크**가 동작합니다.
- **자동 압축**: 자동 compaction이 **포기할 때 그 사실을 알려 주는 줄**이 표시됩니다.

**모드(mods)·플러그인·SDK·아티팩트 (6건)**

- **mods**: `$.process.open`으로 **장기 실행 자식 프로세스**를 붙잡아 둘 수 있고, `view.isScrolledBack`으로 전체화면 트랜스크립트가 바닥에서 벗어났는지 알 수 있습니다.
- **플러그인 검증**: `claude plugin validate`가 `bin/` 폴더에 파일이 있는 플러그인(claude.ai가 거부하는 형태)에 **경고**를 냅니다. `--strict`는 이런 플러그인에서 실패합니다.
- **Artifact 도구**: 아티팩트 목록에 **각 아티팩트를 마지막으로 연 시각**이 붙어, Claude가 최근에 연 것을 찾을 수 있습니다.
- **재시도**: `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` — 무인(unattended) 재시도 모드에서 사용량 한도에 걸린 서브에이전트가 리셋까지 잠들지 않고 대기를 끝낼 수 있습니다.
- **백그라운드 셸**: `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` — Agent SDK·클라우드 세션에서 **백그라운드 셸 명령의 기본 시간 제한**을 늘립니다(포그라운드 시간 제한은 그대로).
- **`allowedAdminConsoleOrgUUIDs`**: 로그인 후 **Enterprise Admin Console 조직의 설정을 적용**하는 관리 설정입니다. `forceLoginOrgUUID`와 달리 **API 키와 토큰을 계속 허용**합니다.

**`[VSCode]` (4건)**

- 로그인 화면의 오류 상자에 **Try again** 버튼이 생겼습니다. Claude Code가 시작되는지, 누가 로그인되어 있는지 다시 확인합니다.
- 새 모양: MCP 도구 행에 **Request** 컨트롤이 생겨 **Claude가 서버에 요청한 내용**을 볼 수 있습니다.
- 새 모양: 이미지 미리보기에 **Open in editor** 버튼이 생겨 스크린샷을 전체 크기로 편집기 탭에서 봅니다.
- 조직 로그인이 만료된 뒤 표시되는 오류에 **Sign in again** 링크가 붙었습니다.

### 2.2 변경(Changed) 20건 — 코어 9 · VS Code 11

**코어 (9건)**

- **dataviz 스킬**: 꾸며낸 값으로 그린 차트를 **차트 자체에 "시뮬레이션"으로 표시**하고, 막대 끝 라벨은 숫자 하나로 유지하도록 번들 스킬이 갱신되었습니다.
- **컴퓨터 사용(macOS)**: 안전 규칙이 새로워져 **더 많은 클릭이 거부**되고 일부 앱은 **보기 전용**이 되었습니다.
- **AWS GovCloud**: 관리 조직의 Bedrock 연결에 base URL이 없으면 **FIPS 엔드포인트**를 사용합니다.
- **관리 자격증명**: 관리형 hooks, 관리 MCP 서버, credential helper가 **Enterprise Admin Console 조직이 설정한 `ANTHROPIC_BASE_URL`을 더 이상 받지 않습니다**.
- **피드백 빈도**: 비용이 들지 않는 실수에 대해서는 Claude가 고쳐 쓴 피드백 초안을 **덜 자주** 제안합니다.
- **`--add-dir` 신뢰 프롬프트**: 시작 시 No를 고르면 대부분 **종료 대신 그 디렉터리 없이 세션을 시작**합니다(Esc는 계속 종료).
- **auto 모드**: 더 많은 **Bash·PowerShell 명령**을 검토합니다.
- **`/model`**: 은퇴한 모델을 목록에서 빼되, **현재 사용 중인 모델은 남깁니다**.
- **Windows**: 2.1.335의 긴 명령·경로 힌트·작업 폴더 Bash 수정을 **Team·Enterprise·API 키에도 적용**합니다. `disableWindowsBashCommandSplit`로 명령 분할을 끕니다.

**`[VSCode]` (11건)**

- Enterprise Admin Console 조직 로그인 후 열려 있던 채팅이 **백그라운드 작업을 기다리지 않고 재시작**되며, 중단된 작업 이름을 알려 줍니다.
- 패널이 Claude Code의 로그인 확인을 기다립니다. **API 키**면 로그인 화면이 먼저 뜨지 않고, **로그아웃 상태**면 확인이 끝날 때까지 채팅 뷰를 보여 줍니다.
- 보관(archived)된 로컬 세션에 메시지를 보내면 **세션 목록으로 돌아옵니다**.
- 권한 프롬프트의 "allow all edits" 답변이 **삭제도 허용한다는 점**을 문구로 밝힙니다.
- 채팅 탭: diff를 한 번 클릭한 뒤 **Accept·Reject 아이콘과 명령**이 동작하고, 채팅에서 **Ctrl/Cmd+W**가 채팅을 닫습니다.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`이 설정된 동안 **음성 받아쓰기를 쓸 수 없습니다**.
- 같은 변수가 설정되어 있으면 **클라우드 세션이 채팅 시작 후 거부될 수 있어**, 그런 세션은 claude.ai/code에서 엽니다.
- 제안 diff의 각 변경에 있던 휴지통 아이콘이 **바를 접는 chevron**으로 바뀌었고, 거터 아이콘으로 다시 펼칩니다.
- 새 모양에서 thinking 블록을 클릭하면 **그 블록만** 열립니다. **Ctrl+O**는 전체를 열고 닫습니다.
- Claude 버튼과 상태 표시줄 항목이 빈 탭을 여는 대신 **마지막 세션 탭으로 돌아갑니다**. Claude 탭 위의 버튼은 새 세션을 시작합니다.
- 새 모양의 plan 제목이 **plan 탭을 다시 열고**, 승인을 기다리는 동안 댓글을 볼 수 있게 합니다.

### 2.3 개선(improvements) 30건 — 코어 4 · VS Code 23 · 웹 3

**코어 (4건)**

- **메모리**: 재개된 터미널 세션, MCP 서버가 많은 세션, Remote Control을 켠 세션, 긴 `claude -p`·Agent SDK 세션, 압축된 대화, `/usage`에서 메모리 사용이 개선되었습니다.
- **Glob 속도**: 폴더를 지정하는 패턴(예: `src/**/*.ts`)은 **그 폴더만 검색**해 큰 저장소에서 빨라졌습니다.
- **`/plugin`**: 선택지가 이미 기본값인 플러그인 옵션에는 Configure 제안을 하지 않습니다(명령 훅이 있는 플러그인은 예외).
- **WebFetch**: 데이터가 없는 사이트에서 1분 이상 기다리지 않고 **30초 후 포기**합니다. `CLAUDE_CODE_WEBFETCH_SILENCE_MS`로 제한을 바꾸고(0은 끔), 스트리밍 응답이 오면 그대로 이어집니다.

**`[VSCode]` (23건)**

- 도구 행: Chrome·GitHub 호출이 **무엇에 작용하는지** 표시하고, 리뷰 결과는 목록으로, 긴 실패 실행은 **첫 실패**를, 편집은 변경 수를 더 보여 줍니다.
- 새 모양: 권한 카드가 **평문으로 묻고**, 질문 카드는 답변 수를 세며, 대화상자는 **핵심을 먼저** 보여 주고, 필터 때문에 비어 보이는 세션 목록에 **Clear filter**를 제공합니다.
- 에이전트: 에이전트 맵이 플러그인이 도구 행을 그릴 때도 **워크플로·MCP 작업 이름**을 유지하고, 시계는 시간 단위로 세며, 카드가 더 평이해지고 권한 프롬프트에 **에이전트 이름**이 붙습니다.
- 응답 표시: 첫 문단이 도착할 때 **굵게·코드 표시가 덜 깜빡**이고, 서버 오류 재시도는 그 사실을 밝히며, 다이어그램 화살표가 그룹 이름을 덜 가립니다.
- Manage plugins: 마켓플레이스 추가 실패 시 **출처**를 보여 주고, 로드 오류는 **어디를 볼지** 알려 주며, 설치된 플러그인은 스위치와 메뉴 하나로 다루고 서버 실패도 표시합니다.
- 메시지 상자 메뉴: `@browser` 목록이 **탭을 찾는 중**임을 표시하고 `/chrome`을 안내하며, 새 모양 메뉴는 힌트·일치한 이름·탭 제목을 보여 줍니다.
- MCP 대화상자: Command에 붙여넣은 **명령줄을 분할**하고, claude.ai 커넥터의 로그인이 **어떻게 끝나는지** 알려 주며, 서버 페이지에 **scope와 주소**를 표시합니다.
- 시작 실패 오류 배너: 실패가 더 쌓여야 Try again이 뜨고, **누락된 프로그램·래퍼의 해결책**을 문구로 알려 주며, 키보드 포커스가 메시지 상자로 돌아옵니다.
- 새 모양 대화상자: Rewind 목록이 줄바꿈되고, Memory는 스위치가 하는 일을 설명하며, Add server·Add hook과 훅 폼 버튼이 **화면 안에 남습니다**.
- Learn Claude Code 체크리스트: 오래된 그림을 없애고 좁은 패널에서 행을 줄였으며, CLAUDE.md를 편집한 뒤 **맞는 메시지**를 보여 줍니다.
- 알림·오류 배너: **원인을 먼저** 말하고, 도움이 될 때만 Try again을 내며, 시작 중 Stop은 **일반 경고**로 다룹니다.
- Slash commands 대화상자: 명령마다 **설명**이 붙고, `/skills`는 스킬을 먼저 나열하며, `/help`로 이 대화상자가 열립니다.
- 스크린리더: "Ready for your input."이 **마지막 응답을 자르지 않고**, 새 모양이 에이전트 상태를 **두 번 말하지 않습니다**.
- 세션 목록에서 연 채팅: 채팅 옆에 공간이 있으면 편집이 **diff 탭으로** 다시 열립니다.
- 매우 긴 턴이 있는 채팅의 **열림 속도**, 매우 긴 명령의 **권한 프롬프트 표시 속도**가 개선되었습니다.
- **바쁜 Windows 머신**과 느린·네트워크 폴더에서 채팅 시작과 첫 응답이 빨라지고, 모델 이름·명령 목록이 Claude Code 시작을 덜 기다립니다.
- 긴 세션에서 패널의 **CPU 사용**이 줄고, 구 모양에서 권한·질문 카드가 답을 기다리는 동안의 CPU도 줄었습니다.
- 느린 기기 시작: 두 번째 Claude 프로세스를 덜 띄우고, 다음 업데이트부터 macOS 14 이상에서 **확장 업데이트 후 첫 시작**도 빨라집니다.
- Grep·Glob 행: 찾은 파일이 **행 아래 링크**로 열리고, 개수가 **무엇을 세는지** 표시합니다.
- 권한 프롬프트: **worktree 제거가 작업을 버리기 전에 경고**합니다.
- Open diff: 완료된 편집을 **전체 파일과 함께** diff 편집기로 보여 줍니다.
- 스트리밍: 긴 목록이 도착하는 동안 완료된 항목을 **먼저** 표시합니다(한꺼번에 그리지 않음).
- 좁은 패널: 긴 표 셀이 **행 아래**에 표시되고, 권한 프롬프트가 깜빡이지 않습니다.

**`[Claude Code on the web]` (3건)**

- Outputs: 긴 클라우드·Remote Control 세션에서 오래된 파일을 찾는 **Show earlier files** 버튼이 생겼고, 게시한 아티팩트가 파일 **위에** 표시됩니다.
- "Some messages may be missing"가 뜨는 클라우드·Remote Control 세션에서 **클릭 없이 계속 로드**를 시도합니다.
- 예약 작업의 GitHub 트리거 편집: 저장소 메뉴가 **작업 자신의 저장소를 먼저** 나열하고, 그 아래에 따로 뜨던 두 번째 메뉴를 없앴습니다.

### 2.4 버그 픽스(bug fixes) 114건 — 코어 67 · VS Code 45 · 웹 2

**코어 (67건, 원문 순서)**

- **긴 diff 프리즈**: 편집·덮어쓰기가 수천 줄을 바꿀 때 멈추던 문제를 고쳤습니다. 아주 긴 diff는 줄 수를 표시하고 ctrl+o로 전체를 봅니다.
- **worktree 종료 지연**: git이 느리거나 멈췄을 때 worktree 세션 종료가 빈 프롬프트에서 최대 10분 걸리던 문제.
- **`git status` 지연**: `git status`가 아주 느린 폴더에서 서브에이전트와 `/clear`가 첫 요청 전에 각각 30초 기다리던 문제.
- **MCP 지연**: 변경 알림 스트림을 끝내 승인하지 않는 HTTP MCP 서버에서 도구가 최대 25초 늦게 나타나던 문제 (`#91414`).
- **백그라운드 세션**: 재시작 후 같은 작업을 반복하던 문제 — Esc로 멈춘 턴, Esc로 되돌린 프롬프트, `/goal`의 Stop-hook 한도처럼 의도적으로 끝난 턴.
- **Windows 셸**: Bash 명령을 멈춘 뒤에도 스크립트와 그 스크립트가 띄운 프로그램(실행 중인 `rm` 등)이 계속 돌던 문제.
- **Remote Control 대용량**: 느린 연결에서 사진이 든 큰 메시지나 그 뒤에 보낸 메시지를 **영영 받지 못하던** 문제.
- **WebFetch**: 프록시가 도메인 안전 검사에 자기 페이지로 답했을 때 **도메인이 차단된 것으로 오판**하던 문제.
- **아티팩트 저장**: 수백 건의 아티팩트 DB 문서를 파일로 저장할 때 몇 초 멈추던 문제.
- **`/plugin` 오류 표시**: 플러그인의 MCP 서버 파일을 읽지 못하거나(예: BOM으로 저장) 서버 항목 하나가 잘못됐을 때 **아무 오류도 보이지 않던** 문제.
- **`claude plugin update`**: SSH가 설정되지 않은 곳에서 GitHub 플러그인 업데이트가 실패하던 문제 — 이제 HTTPS로 폴백합니다 (`#103638`).
- **세션 목록 정렬**: Claude Code가 종료될 때 idle 상태의 Remote Control 세션이 방금 쓴 것처럼 목록 맨 위로 올라가던 문제.
- **메시지 유실**: 보낸 직후 멈춘 메시지가 클라우드·SDK 세션에서 가끔 사라지던 문제.
- **RC 훅 제목**: 새 `claude remote-control` 세션에서 `SessionStart` 훅 제목이 claude.ai·모바일에 표시되지 않던 문제.
- **잘못된 `/login` 안내**: Enterprise Admin Console 조직에서 오류·`/voice`·프롬프트 옆 알림·`claude agents`가 `/login`을 권하던 문제.
- **`/setup-bedrock`**: `AWS_BEARER_TOKEN_BEDROCK`가 빈 값으로 설정됐을 때 프로파일·키 쌍 검증에 실패하던 문제.
- **메모리 잔존**: `/clear` 후, 그리고 전체화면이 아닌 압축 후에도 오래된 도구 결과가 메모리에 남던 문제.
- **첫 실행 로그인**: Enterprise Admin Console 조직으로 `claude auth login`을 한 뒤 첫 실행 설정이 로그인을 다시 요구하던 문제.
- **OpenTelemetry**: Enterprise Admin Console이 텔레메트리 수집기를 설정했을 때 관리 설정의 **metric temporality가 무시**되던 문제.
- **권한 프롬프트 잔존**: in-process 팀원이 중단된 뒤 그 팀원의 권한 프롬프트가 열린 채 남던 문제.
- **첨부 파일 덮어쓰기**: Remote Control·클라우드 세션에서 같은 파일을 다시 첨부하면 **Claude가 편집해 둔 사본을 덮어쓰던** 문제.
- **재개 유실**: 기능 플래그를 로드하지 않은 Anthropic API 세션(텔레메트리 끔 등)에서 크래시·강제 종료 후 재개한 대화가 마지막 메시지를 놓치던 문제.
- **Windows Desktop 무한 루프**: `%LOCALAPPDATA%\Temp\claude`가 junction·심볼릭 링크일 때 Desktop의 Code 세션이 메모리를 몇 시간 만에 채우던 무한 루프 (`#95489`).
- **RC `/btw`**: 연결된 앱에서 보낸 `/btw` 질문이 `--resume`·`/clear` 후 턴이 끝날 때까지 답을 받지 못하던 문제.
- **로그인 오류 분류**: 조직 IdP 로그인 중 인증서 오류가 **네트워크 문제로 보고**되던 문제.
- **`claude plugin eval`**: 관리 설정이 요구하는 플러그인을 **로드하지 않고** 평가하던 문제 — 이제 로드하거나 오류로 실패합니다.
- **macOS 배경 세션**: 업데이트 후 macOS 백그라운드 세션이 폴더 접근을 잃는 원인 하나를 고쳤습니다.
- **포크 서브에이전트**: 포크된 서브에이전트가 `claude-api` 스킬을 로드한 뒤 웹 페이지를 읽지 못하던 문제.
- **지출 한도 경고**: Team·Enterprise 구성원이 월 지출 한도에 근접해도 **터미널에서 경고를 받지 못하던** 문제.
- **한도 메시지 반복**: 사용량 한도에 걸린 세션에서 백그라운드 에이전트·워크플로가 끝날 때마다 한도 메시지가 반복되던 문제.
- **DST 예약 작업**: `/schedule`로 만든 새 클라우드 예약 작업이 일광절약시간 전환 때 **한 시간씩 밀리던** 문제.
- **긴 클라우드 세션**: 기록이 아주 긴 클라우드 세션이 재개 중 반복적으로 재시작되던 문제.
- **scratchpad 유실**: macOS에서 재개한 세션이 scratchpad 파일을 잃는 경우.
- **색상 코드 잘림**: 줄인 명령 출력이 `[38;2;105;120` 같은 **색상 코드 일부로 끝나** 텍스트로 보이던 문제.
- **vim 모드**: 빈 프롬프트에서 `ciw`·`ciW`가 아무 일도 하지 않아 다음에 친 텍스트가 vim 명령으로 실행되던 문제.
- **터미널 제목**: `CLAUDE_CODE_DISABLE_TERMINAL_TITLE`이 설정됐는데 agents 뷰에서 세션을 열면 터미널 제목이 바뀌던 문제.
- **응답 정지**: 오류 표시 없이 세션이 프롬프트에 답하지 않게 되는 드문 경우(2.1.335의 회귀).
- **상태 표시줄 비율**: `used_percentage`·`remaining_percentage`가 `/context`처럼 **auto-compact 창 기준**으로 계산되도록 고쳤습니다. 전체 창 기준은 `total_input_tokens / context_window_size`입니다.
- **`/install-github-app`**: 커밋 메시지에 **따옴표를 붙이던** 문제.
- **Windows 경로**: 드라이브 문자 없는 볼륨으로 향하는 junction 폴더에서 셸 명령이 거부되던 문제.
- **Stop 무시**: 내장 스킬을 로드하는 동안 Stop이 턴을 끝내지 못하던 문제.
- **큰 worktree 삭제**: Windows에서 큰 worktree, macOS에서 폴더가 아주 큰 worktree를 지울 때 Claude Code가 멈추던 문제.
- **mods 짧은 호출**: mod의 도구가 짧은 호출을 연달아 많이 할 때 클라우드 세션이 턴 중간에 멈추던 대부분의 경우.
- **`/passes`**: 사용·잔여 pass 수를 잘못 표시하고, 남은 것이 없는데도 알림을 띄우던 문제.
- **마켓플레이스 갱신**: 마켓플레이스를 갱신하지 못했는데 `claude plugin update`가 "최신 버전"이라고 하던 문제.
- **`-p` 종료 지연**: Desktop·클라우드·Remote Control 세션 안에서 시작한 일회성 `claude -p`가 백그라운드 상태 요청을 기다리며 끝나지 않던 문제.
- **mods 로딩**: 쿼리가 붙은 마켓플레이스 URL의 자체 mod가 **신뢰하지 않은 VS Code 폴더**에서 로드되지 않던 문제.
- **npm 레지스트리**: 플러그인의 npm 레지스트리가 연결을 거부하거나 해석되지 않을 때 `claude -p`가 종료 시 최대 30초 기다리던 문제.
- **OTel 환경변수**: Desktop 앱이 시작한 일부 세션에서 `OTEL_RESOURCE_INCLUDE_HOST=0`이 무시되던 문제.
- **1회성 auto-compact 안내**: `~/.claude.json`이 읽기 전용이거나 실행마다 초기화될 때 매번 다시 뜨고, 터미널을 여러 개 동시에 열면 **모두에서 답을 요구**하던 문제.
- **컴퓨터 사용**: Desktop 앱에서 앱 사용 허가를 묻기 전에 불필요한 단계를 한 번 더 거치던 문제.
- **`-p --resume`**: 세션 파일에 저장된 이름이 텍스트가 아닐 때 `--resume`·`--continue`가 실패하던 문제.
- **도구 재실행**: 전사(transcript)가 5MB를 넘는 세션에서 권한 답변이 반복되면 끝난 도구 호출이 **다시 실행**되던 문제.
- **느린 드라이브**: Claude가 편집한 파일이 느린·네트워크 드라이브에 있거나 크고 외부에서 바뀌었을 때 메시지 시작이 몇 초 늦던 문제.
- **업로드 거부**: 업로드가 거부되면 claude.ai·모바일의 Remote Control·클라우드 세션에서 메시지·도구 결과가 빠지던 문제 — 이제 **잘라서 나눠 다시 보냅니다**.
- **headless MCP 프롬프트**: 서버가 아직 연결 중일 때 입력한 `/mcp__server__prompt` 명령이 **평문으로 전송**되던 문제.
- **`/status`**: 관리 설정이 Enterprise Admin Console 조직 설정과 **일부만 함께 적용**될 때 skipped로 표시하던 문제.
- **컴퓨터 사용·Chrome**: Claude에게 다른 브라우저가 있는데도 웹사이트용 **Claude in Chrome 설치를 요구**하던 문제.
- **CLAUDE.md 편집 누락**: VS Code·Desktop에서 재개 직후 `/btw`를 쓰면 그다음 메시지가 **CLAUDE.md 편집을 놓치던** 문제.
- **플러그인 부분 로드**: 일부만 로드되지 않았는데 `/plugin install`·`/plugin list`·`claude plugin list`가 **플러그인 전체가 로드 불가**라고 하던 문제.
- **전체화면 클릭**: 전체화면에서 mod가 그린 버튼·링크를 두 번 눌러야 하던 경우.
- **`/claude-api` 스킬 문구**: 히스토리 편집 검사에 실패한 요청이 400을 반환할 수도, 아닐 수도 있다고 밝히도록 고쳤습니다(계정 생성일과 연결하지 않음).
- **Send now 직후 중단**: Send now 직후 Stop·Esc를 누르면 중단됐다고 보고한 명령이 백그라운드에서 계속 돌던 문제.
- **샌드박스 `claude -p`**: 설정이 명령을 실행하는 Enterprise Admin Console 조직에서 샌드박스 Bash 도구의 `claude -p`가 거부·지연되던 문제.
- **`disable-model-invocation` 스킬**: Claude가 작업 중일 때 보낸 메시지에서 요청한, `disable-model-invocation: true` 스킬이 거부되던 문제.
- **플러그인 훅 유실**: `/reload-plugins` 후 플러그인의 훅이 빠지던 경우.
- **샌드박스 네트워크**: 관리 설정이 샌드박스에 네트워크를 주지 않아 **어차피 실패할 `npm install` 같은 명령**의 승인을 Claude가 자주 요구하던 문제.

**`[VSCode]` (45건, 원문 순서)**

- Windows에서 응답 중 reload·확장 재시작·종료·탭 닫기가 일어나면 명령이 계속 돌거나 **두 번 실행**되던 문제.
- 자체 `ANTHROPIC_BASE_URL`을 쓰는 Enterprise Admin Console 조직에서 자격증명이 없거나 거부됐을 때 대부분 **로그인 화면이 열리던** 문제.
- plan 미리보기의 긴 URL·경로 잘림, 새 모양 Rewind의 Cancel 버튼, "Folder trusted" 알림이 **홈 폴더까지 영구 신뢰를 약속**하던 문제.
- 노트북 코드 실행 전 확인창에서 다른 곳을 클릭하면 창이 닫히고 실행이 **거부되던** 문제.
- reload 후 첫 메시지가 `/clear`였을 때 이전 대화의 **저장된 권한 모드가 사라지던** 문제.
- 폴더를 여러 개 열었을 때 **Alt+K와 포커스 단축키가 파일을 첨부하지 못하던** 문제.
- Manage plugins가 플러그인 업데이트 후 새로 추가한 MCP 서버를 **미로드로 표시**하던 문제.
- 대기 중인 에이전트가 **엉뚱한 권한 요청**을 가리키던 문제(모두 하나의 요청, 에이전트 맵 카드가 다른 요청).
- Sandbox 대화상자가 꺼져 있는데도 **모든 명령이 샌드박스에서 실행된다고** 표시하고, Hooks 대화상자는 훅을 지운 뒤에도 "Saved"라고 하던 문제.
- plan이 거절된 뒤에도 plan 탭이 **"Ready for review"** 로 남고 댓글을 제안하던 문제.
- Focus view가 Claude가 그린 **차트를 숨기던** 문제.
- 대화상자: `/feedback`에 친 텍스트가 Escape·X 후 되살아나고, Export가 **압축된 턴을 뺀다**고 알리지 않으며, Status가 확장 **자신의 MCP 서버**까지 세던 문제.
- 전송되지 않은 메시지(신뢰하지 않은 폴더, 시작 실패) 뒤 다음 메시지에 **열린 파일·선택이 빠지던** 문제.
- 클라우드 세션 오류가 다른 세션 위에 남고, 클라우드 세션이 **오류 없이 빈 탭**을 열던 문제.
- 새 모양에서 실행 중인 명령을 멈추면 그 출력이 대부분 **사라지던** 문제.
- usage credits가 꺼진 상태에서 닫았던 **5시간·주간 한도 경고가 새 세션마다 다시** 뜨던 문제.
- Rewind가 명령·에이전트가 바꾼 코드를 **"변경 없음"** 이라고 하던 문제 — 이제 경고가 파일이 삭제될 수 있음을 밝히고 선택지 문구가 평이해졌습니다.
- Consumer Terms 알림이 닫힌 뒤 **스스로 다시** 뜨고, 약관 선택 대화상자 위에 겹쳐 뜨던 문제.
- 폴더 신뢰가 거부된 세션에서 대기 메시지가 **보낸 것처럼** 보이고 상태 메시지가 빠지던 문제.
- 알 수 없는 세션을 가리키는 `vscode://anthropic.claude-code/open` 링크가 **빈 세션을 말없이** 열던 문제.
- `/model`이 목록에 없는 모델 ID로 바꾼 뒤 모델 버튼·메뉴가 **이전 모델을 표시**하던 문제.
- 받아쓰기: Send 후 1초 안에 탭이 닫히면 메시지가 사라지고, 마지막 단어를 기다리는 동안 **다음 편집기 선택을 가져가며** Escape로 멈추지 않던 문제.
- 권한·답변을 기다리는 세션으로 돌아갈 때 새 모양 패널이 크래시하던 문제.
- 확장 재시작 뒤 Claude 탭: 고른 뒤 몇 초간 메시지·답변이 사라지고, 다시 열면 파일·터미널 입력이 끊기던 문제.
- 워크스페이스에 폴더를 추가하거나 저장한 뒤 Claude 탭이 응답하지 않던 문제(미전송 텍스트·대기 메시지·side questions가 있으면 reload 필요).
- 채팅이 탭일 때 **diff 탭이 키보드를 가로채던** 문제 — Quick Open·터미널 토글 뒤 키가 제안 편집으로 가고, typing 중인 파일 위에 diff가 열리던 경우.
- 새 모양에서 모드·모델 메뉴를 닫은 직후 **입력기(IME)로 친 단어**가 모드·모델을 바꾸거나 권한 요청에 답하던 문제.
- 두 번째 채팅의 같은 파일 편집이 첫 채팅의 요청을 **거절**하고, reload 뒤 새 편집이 이전 텍스트를 보여 주던 문제.
- 옵션이 없는 질문으로 끝나는 세션을 다시 열거나 Claude가 잘못된 to-do 목록을 보낼 때 패널이 크래시하던 문제.
- 유니코드 방향(direction) 문자가 있는 줄에서 **그대로 승인한 편집**을 Claude에게 "바꿨다"고 알리던 문제.
- 음성 받아쓰기: 중지 전에 음성 서비스에 닿지 못한 일부 계정에서 **오류가 보이지 않던** 문제.
- 편집이 선택 텍스트를 대체한 뒤 편집기 탭의 채팅이 **선택을 계속 유지**하던 문제.
- 브라우저의 VS Code: Safari 복사가 숨은 텍스트를 포함하고, 새 모양에서 테마 변경 시 Safari가 멈추며, 카드 명령 편집이 잘못되던 문제.
- `/code-review` 등 **서브에이전트에서 도는 스킬**의 결과가 reload 후 사라지던 문제(새 모양에서는 다른 입력 명령의 답변도).
- 탭 history로 나간 세션이 **"still open somewhere else"** 로 막혀 열리지 않던 문제 — idle 탭이 아직 실행 중이면 그 탭으로 전환합니다.
- 시작에 실패한 채팅이 **재로그인 후에도 오류를 유지**하던 문제.
- VS Code의 AI 기능이 꺼져 있을 때 새 프로필 첫 창에서 Claude Code 사이드바가 **비어 있던** 문제.
- 재개한 세션이 아직 로드 중일 때 보낸 메시지의 답변이 채팅에서 사라지던 문제.
- resume 뒤 동의하기 전에 `/btw`가 **usage credits를 쓰던** 문제.
- auto-compact 알림을 한 세션에서 닫거나 답해도 **다른 세션에 남던** 문제 — 무시한 알림은 3세션으로 제한했습니다.
- 편집 diff가 **plan 탭 위로** 열리며 입력한 텍스트가 사라지던 문제.
- 로그인 갱신 중 창·탭을 reload·닫으면 macOS·Linux에서 **로그아웃**되던 대부분의 경우.
- 샌드박스가 꺼져 있는데도 권한 카드가 **"Run outside sandbox?"** 를 묻던 문제.
- 자체 게이트웨이로 연결하는 Enterprise Admin Console 조직 구성원의 패널이 **로그인 화면에 머물던** 문제.
- 새 모양에서 편집에서 연 diff, 그리고 Quote·Side question이 나타난 직후의 클릭을 **무시**하던 문제.

**`[Claude Code on the web]` (2건)**

- 브랜치 이름에 `#`이 들어 있으면 클라우드 세션의 Changes 패인이 Claude 편집만 또는 오류만 보여 주던 문제 — 이제 **브랜치에 푸시된 변경**을 보여 줍니다.
- Claude가 작업 중일 때 보낸 메시지를 되감은 뒤 클라우드 세션을 reload하면 **되감은 메시지가 되살아나던** 대부분의 경우.

---

## 3. 2.1.335 (2026-12-03) — 125건

### 3.1 추가(Added) 16건 — 코어 13 · VS Code 3

**MCP·로그인·클라우드 (4건)**

- **`claude mcp add --web`**: 원격 MCP 서버를 터미널에서 **claude.ai 커넥터로 추가**합니다(유료 플랜).
- **게이트웨이 로그인**: 조직 게이트웨이 로그인을 **IdP로 마무리**하는 방법이 `/login`에 생겼습니다. SSH 환경이나 디스플레이 없는 Linux에서 씁니다.
- **클라우드 세션 스킬**: 클라우드 세션이 저장소의 `.claude/skills`에 있는 **플러그인·mods를 로드**합니다. 단, 플러그인 폴더를 `../`로 벗어나는 훅은 실패하고 셸 명령을 막을 수 있습니다.
- **`/access`**: claude.ai 계정이 참여 중인 검증 프로그램(예: Cyber Verification Program)을 확인합니다.

**터미널 작업 흐름·Windows (4건)**

- **Tab 완성**: `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, `/color` 인자에 Tab 완성이 붙었습니다. 이 메뉴들과 `/plugin`·`/config`에서 **Enter는 입력한 값으로 실행**하고, 행을 고르려면 화살표를 씁니다.
- **클릭으로 보기**: 전체화면(VS Code 제외)·git 저장소·폭 110열 이상 창에서 응답·도구 행의 **파일 경로를 클릭하면 지정된 줄에서 파일이 옆에 열립니다**.
- **Linux 데스크톱**: Linux 데스크톱에서도 `/desktop`과 `claude --desktop`을 씁니다(2.1.334에서 Windows Arm에 추가된 것의 확장).
- **Windows Bash 분할**: `disableWindowsBashCommandSplit` 관리 설정 — Pro·Max에서 `true`면 명령줄과 일치하는 도구에 Bash 명령을 **한 인자로 유지**합니다(긴 명령은 실패할 수 있음, v2.1.319 이상).

**모드·플러그인·훅·세션 (5건)**

- **`/claude-api harness-audit`**: 옛 모델용으로 작성된 에이전트 하네스 코드(루프 한도, 서브에이전트, 컨텍스트 관리, 주입 리마인더, 세션 시작 코드)를 찾아 **diff로 수정안을 제시**합니다.
- **mods `on()`**: `session.start` 훅 안에서 `on()`을 호출해, fetch·MCP 호출 결과에 따라 훅을 등록할 수 있습니다.
- **`session.stop` 이벤트**: 누가 Stop을 보냈고 어떻게 도착했는지 알려 주는 `source`·`via`가 붙었습니다.
- **`Interrupt` 훅**: 턴이 중단될 때 발생하고, 사람·다른 세션·시스템 중 누가 멈췄는지 알려 주는 이벤트가 추가되었습니다.
- **`claude plugin list --json`**: 조직이 요구하는 플러그인을 표시하는 `requiredByOrganization`이 추가되었습니다.

**`[VSCode]` (3건)**

- 새 모양: 모델을 쓸 수 없어 실패한 응답 아래에 **Switch model** 버튼이 생겼습니다.
- 세션 목록에서 연 세션을 새 그룹이 아니라 **활성 편집기 그룹**에서 열도록 하는 `claudeCode.openSessionsInActiveGroup` 설정.
- "Something went wrong" 페이지에 **Reload window** 버튼.

### 3.2 변경(Changed) 26건 — 코어 16 · VS Code 10

**코어 (16건)**

- **컴퓨터 사용(macOS)**: 안전 규칙이 강화되어 거부되는 동작이 늘고, 더 많은 앱이 접근을 덜 받습니다.
- **`/claude-api managed-agents-onboard`**: Bug hunter 템플릿이 Claude Console과 맞춰 **한 번에 에이전트 20개까지만** 돌립니다.
- **`/claude-api` 스킬**: SDK 오류 코드·스트림 오류를 반영하고 재시도 안내를 단순화했으며, rate limit 헤더 이름과 C# 예외 클래스 오류를 고쳤습니다.
- **관리 조직 MCP**: Enterprise Admin Console 조직에서 "Allow local MCP servers"가 꺼져 있으면 **로컬 MCP 서버를 중지**합니다(관리자 허용 목록에 있으면 예외).
- **관리 설정 승인 대화상자**: 조직이 **플러그인만 켜는 경우**에는 표시하지 않습니다.
- **컴퓨터 사용 승인**: 컴퓨터 사용이 없으면 2시간 후(클립보드·시스템 단축키는 30분), 승인 후 항상 24시간이 지나면 만료됩니다.
- **컴퓨터 사용 켜기(macOS)**: `/mcp`에서 켤 때 경고가 담긴 **대화상자로 먼저 묻습니다**(이미 켠 사람은 묻지 않음).
- **Bitbucket**: `ssh.bitbucket.org`를 **Bitbucket Cloud로 취급**합니다 — 세션 소스 이름이 bitbucket.org가 되고, `--teleport`가 매칭하며, OpenTelemetry 저장소 속성이 bitbucket.org로 보고됩니다.
- **self-hosted runner**: `--git-ssh-rewrite ssh.bitbucket.org`가 **bitbucket.org 소스도 포함**하게 바뀌었으므로, 그 저장소에 접근할 키가 필요합니다. 사용자 CLI가 업데이트되기 전에 runner를 갱신해야 합니다.
- **subagent 진행 요약**: Amazon Bedrock(Mantle)·Claude Platform on AWS에서 짧은 노트로 요약을 작성해 **토큰을 훨씬 적게** 씁니다.
- **Read의 PDF 페이지 이미지**: 훅·스크립트는 그 호출과 `PostToolUse` 훅이 도는 동안 읽어야 합니다(나중에 읽지 않음).
- **`/status`의 Telemetry 행**: 데이터가 도착했는지는 알 수 없으므로, 세션이 조직 수집기로 **무엇을 보내도록 설정됐는지** 표시합니다.
- **`ssh.bitbucket.org`·`altssh.bitbucket.org` 소스 전송 방식**이 바뀌어, 그 호스트만 `--git-ssh-rewrite`에 둔 self-hosted runner는 사용자보다 먼저 갱신하지 않으면 HTTPS로 clone합니다.
- **Bedrock·Mantle 지역**: 작은 고속 모델(fast model)과 같은 모델을 다른 표기로 지정한 경우, `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION`이 아니라 **주 모델의 AWS 리전**을 씁니다.
- **headless 첫 시작 플러그인**(`-p`, Agent SDK): 처음 시작할 때 가져온 플러그인은 **다음 시작이나 SDK reload 전까지 로드되지 않을 수 있습니다**.
- **`/mcp enable`·`/mcp disable`**: 터미널에서 서버 이름 없이 치면 **MCP 화면이 열리고**, `all`을 입력해 모든 서버를 바꿉니다.

**`[VSCode]` (10건)**

- "Remote Control is active" 메시지가 세션마다 시작 시 뜨지 않고, Claude in Chrome이 기본 켜진 세션의 "Browser connected" 배너도 매번 뜨지 않습니다.
- plan 모드로 둔 세션이 reload·재시작·세션 기록에서 **plan 모드로 다시 열립니다**.
- 새 모양에서 `.env` 같은 파일의 편집이 구 모양처럼 **Claude가 쓴 텍스트만** 보여 줍니다.
- 미완성 일본어·중국어 단어를 기다리는 권한 프롬프트가 최대 20초 대기 후 **다시 키를 받습니다**.
- `claudeCode.newLook` 설정이 **체크박스**로 바뀌었습니다.
- 모드 메뉴: "Edit automatically"가 Desktop·터미널과 같이 **"Accept edits"** 로 바뀌었고, 새 모양은 모드만 나열하며 Effort·Ultracode는 모델 메뉴와 `/` 메뉴로 옮겼습니다.
- 새 모양의 **프롬프트 캐시 시계**가 카운트다운 없이, 캐시가 만료됐을 때나 압축 후에만 표시됩니다.
- 로그아웃: Claude 뷰가 없을 때 실패하면 **오류를 표시**하고 로그인 상태로 남을 수 있으며, 프로세스 래퍼 뒤에서는 로그아웃이 어디서 돌았는지 알려 줍니다.
- Windows 단축키가 **Alt+Y(Claude 포커스)·Shift+Alt+Y(새 탭)** 로 바뀌었습니다(Windows가 Ctrl+Esc·Ctrl+Shift+Esc를 가져감).
- 작업 표시(indicator)와 진행 중 to-do 표시가 별에서 **점 세 개**로 바뀌었습니다.

### 3.3 개선(improvements) 7건 — 코어 5 · VS Code 2

- **`/claude-api prompt-audit`**: 넓은 ask-first 규칙, 항상 위임하라는 지시, "이전 답을 완료로 취급" 문구를 표시하고, 모델이 필요로 하는 **조기 종료 안내는 유지**합니다.
- **"Autocompact is thrashing" 오류**: CLAUDE.md 같은 지시 파일이 컨텍스트에서 차지하는 비중이 가장 클 때 **그 파일 이름을 짚어 줍니다**.
- **`/usage` 스크린리더**: 각 한도의 퍼센트를 두 번이 아니라 **한 번만** 읽습니다.
- **호스트 앱 연결 끊김**: Claude에게 **앱 도구를 쓸 수 없다고 알려**, 하나씩 재시도하지 않고 넘어갑니다.
- **Windows(Git Bash)**: 경로·실패한 명령에 대해 Claude에게 주는 설명과 **작업 폴더 추적**이 개선되었습니다(Pro·Max).
- **`[VSCode]` 세션 목록**: 세션을 그룹 헤더뿐 아니라 **그룹 어디에나** 떨어뜨릴 수 있고, View details가 채팅이 아니라 Account & usage를 엽니다.
- **`[VSCode]` 새 모양**: 세션 뷰가 세션을 먼저, 사용량 한도를 아래에 두고, `/` 메뉴·우클릭 메뉴·세션 기록·Account and usage가 읽기 쉬워졌습니다.

### 3.4 버그 픽스(bug fixes) 76건 — 코어 55 · VS Code 21

**코어 (55건, 원문 순서)**

- **모바일 모델 표시**: 클라우드 세션에서 `/model`을 바꾼 뒤 Claude 모바일 앱의 모델 버튼이 **옛 모델을 유지**하던 문제.
- **self-hosted runner 상태**: 서비스가 세션을 보관(archive)했거나 가져간 뒤 runner가 실패로 보고하던 문제 — 이제 세션 후 훅이 보통 `completed`·`interrupted`를 받습니다.
- **`/schedule`**: 조직의 self-hosted 환경을 나열하지 않고, 그중 하나를 쓸 수 있는데도 **클라우드 환경을 만들던** 문제.
- **차트 파싱**: `(7`을 음수로, `$1.2bn`을 배수 없이, `1e-400`과 잘못된 duration을 0으로 읽고, 헤더 없는 표의 첫 행을 잃던 문제.
- **`claude -p` SIGTERM**: SIGTERM으로 멈출 때 실행 중이던 명령의 결과가 세션 전사에서 빠지던 문제.
- **TaskUpdate**: 다른 작업이 없는데도 의존성이 **추가됐다고** 보고하던 문제.
- **worktree 에이전트**: worktree로 격리된 에이전트를 여러 개 동시에 시작하면 "failed to read commondir"로 실패하던 문제.
- **`forceLoginOrgUUID`**: 조직 ID를 **대문자**로 쓸 때 자기 조직을 거부하던 문제.
- **Artifact 도구**: 다른 조직에서 공유된 아티팩트의 저장 데이터에 닿지 못할 때 **소유자 조직을 탓하던** 문제.
- **Artifact 스타일**: 페이지의 빠진 소스를 복구한 뒤 다음 게시에서 **대부분 페이지의 내장 스타일·body 태그 편집을 버리던** 문제.
- **코드 표시**: 일부 CSS 템플릿 리터럴의 `${` 앞에서 줄이 끊기고, 백틱 앞 `~` 뒤의 인라인 코드가 서식·링크를 잃던 문제.
- **macOS 샌드박스**: zsh 명령의 백그라운드 작업마다 "nice(5) failed: operation not permitted"가 출력되던 문제.
- **클라우드 재시작**: 클라우드·self-hosted runner·Remote Control 세션이 재시작된 뒤 권한 프롬프트에서 멈춘 응답이 다시 돌던 문제.
- **`claude stop`·`claude rm`**: 백그라운드 서비스가 막 죽은 직후 **출력도 효과도 없이** 끝나던 문제.
- **Claude in Chrome**: Windows에서 Claude Code 경로에 비ASCII 문자가 있으면 연결되지 않던 문제.
- **`/insights`**: Windows이거나 경로에 공백이 있으면 보고서 URL이 열리지 않던 문제.
- **`/setup-vertex`**: Windows에서 `~\keys\key.json` 형태로 준 서비스 계정 키를 찾지 못하던 문제.
- **`/terminal-setup`**: trailing comma가 있는 VS Code `settings.json` 갱신을 거부하던 문제.
- **`/import`**: UTF-8이 아닌 **기존 CLAUDE.md를 파괴**하던 문제.
- **드래그 이미지**: 파일 이름에 아포스트로피가 있으면 경로를 붙여넣던 문제(경로를 인용하는 터미널).
- **`/keybindings`·`/plan open`**: 편집기가 설치돼 있지 않을 때 파일을 열었다고 보고하고 Ctrl+G가 아무 일도 안 하던 문제.
- **`~/.claude.json`**: 드라이브가 I/O 오류를 내거나 타임아웃할 때 시작 시 **기본 설정으로 덮어쓰던** 문제.
- **게이트웨이 모델**: 하나가 `"display_name": null`을 반환하면 `/model`이 게이트웨이 모델을 **하나도 나열하지 않던** 문제.
- **`--resume <이름>`**: 이름에 제로폭 문자가 있는 세션(페르시아어·힌디어 단어, 일부 이모지)을 찾지 못하던 문제.
- **MCP 폼**: 선택 텍스트 필드를 채웠다가 비운 뒤 폼을 **승인할 수 없던** 문제.
- **`/config`**: "Show tips"·"Reduce motion"을 저장하지 못했을 때 **아무 말도 없던** 문제.
- **플러그인 on/off**: 관리 설정이 결정하는 플러그인의 상태를 `claude plugin list`·VS Code Manage plugins가 **반대로 표시**하던 문제.
- **IDE·Desktop 대기**: 플러그인의 답 없는 질문이나 답을 기다리는 패널 때문에 IDE 확장·Desktop 메시지가 **최대 1분 늦게** 시작하던 문제.
- **재시도 메시지**: 실패한 요청과 재시작 후 재시도·편집한 메시지가 클라우드 세션 컨텍스트로 **되살아나던** 문제.
- **`/diff`**: git의 `diff.suppressBlankEmpty`가 켜져 있을 때 빈 줄을 빠뜨리고 줄 번호를 잘못 보여 주던 문제.
- **git status 색상**: `color.ui=always`일 때 대화 시작 시 Claude가 보는 git status에 **터미널 색상 코드가 섞이던** 문제.
- **줄 수 계산**: `++`·`--`로 시작하는 줄을 클라우드·Remote Control의 추가·삭제 줄 수에서 빠뜨리던 문제.
- **`/context`**: API 엔드포인트가 도구 검색을 거부한 뒤 MCP 도구를 **deferred로 나열**하던 문제.
- **`/code-review`**: 커밋된 변경이 건드리지 않은 폴더에만 REVIEW.md가 있는 저장소에서 대상 없이 실행하면 "REVIEW.md wasn't followed"를 출력하던 문제.
- **`/rewind`**: Esc를 누를 때 메시지가 큐에 들어가면 중단된 `context: fork` 스킬의 행이 빠져, 그 편집이 이전 프롬프트에 잡히던 문제.
- **서브에이전트 모델**: 프로젝트 설정에 지정한 Haiku·Sonnet·Opus 서브에이전트 모델이 Claude Desktop의 Code 탭에 적용되지 않던 문제.
- **Remote Control 상태**: Stop 후 MCP 폼이 열려 있거나 MCP 링크가 승인된 뒤 세션이 **입력 대기로 표시**되던 문제.
- **`/design-sync`**: 압축된 세션을 재개한 뒤 `/design-sync`·아티팩트 갱신이 **동료의 최신 편집을 덮어쓰던** 문제.
- **`claude plugin marketplace add --claudeai`**: 첫 로그인 직후 세션을 두 번 시작하기 전까지 거부되던 문제.
- **focus view**: 클라우드·Remote Control 세션이 깨어나거나 재시작할 때 focus view를 **잊던** 문제.
- **재개 세션**: 만료됐거나 스스로 끝난 Monitor에 대해 "Background shell command didn't finish"를 보여 주던 문제(VS Code 포함).
- **MCP OAuth**: 5분짜리 액세스 토큰을 쓰는 MCP 서버가 요청마다 토큰을 갱신하던 문제 — 이제 수명의 **절반**까지 씁니다.
- **macOS 샌드박스 git**: `NODE_EXTRA_CA_CERTS` 인증서에 빈 줄이 있으면 모든 HTTPS 호스트에서 git이 실패하던 문제.
- **worktree 종료 질문**: 아무것도 보여 주지 않은 상태에서 Remove를 고르면 **열려 있는 동안 만든 파일·커밋을 지우던** 문제.
- **컴퓨터 사용(macOS)**: Accessibility를 허용한 뒤 "Try again"이 Claude Code를 재시작할 때까지 거부되던 문제.
- **`gh api` PR**: `gh api`로 열거나 병합한 PR을 전사에서 **PR로 인식하지 못하던** 문제.
- **`/background`**: 백그라운드 세션이 이어 받는 대화에 **자기 명령이 남던** 문제.
- **백그라운드 에이전트**: 전사를 저장하지 않는 세션에서 깨어났을 때 작업을 잃던 문제.
- **mods 알림**: 전체화면 밖에서 토스트가 경고를 밀어내고, `placement: "full"` 패널이 오래 뒤에 도킹하며, ctrl+x ctrl+a가 패널 없이 "plugin panel hidden"을 말하던 문제.
- **`/design-sync`**: 조직 밖에서 편집할 수 있는 큰 디자인 시스템에서 "no design system"으로 멈추던 문제.
- **1회성 auto-compact 안내**: 기록 검색·메뉴 위에 겹쳐 열리던 문제.
- **컴퓨터 사용(macOS) 터미널**: Claude가 시작할 때 터미널이 앞에 있었으면 턴이 끝난 뒤 **앱 뒤에 터미널이 남던** 문제.
- **`/exit`(idle)**: 세션을 재개했을 때 다른 터미널에서 한 턴을 숨기던 문제.
- **`/exit`(새 세션)**: `--continue`가 열 빈 대화를 남기던 문제.
- **Windows 긴 Bash 명령**: Git Bash에 도착할 때 잘리던 문제 — 이제 온전히 도착하거나 메시지와 함께 거부됩니다(Pro·Max).
**`[VSCode]` (21건, 원문 순서)**

- **`[VSCode]` 설정 유실**: macOS·Windows에서 rename을 거부하는 폴더에서 저장이 중단되면 `~/.claude/settings.json`이 **빈 파일로 남던** 문제.
- **`[VSCode]` 플러그인 출처 오류**: 이름에 "network"가 들어가거나 npm이 없다고 하는 패키지에 **"소스에 닿을 수 없다"** 고 하던 문제.
- **`[VSCode]` 이모지 교체 거부**: 이모지를 다른 이모지로 바꾸는 변경을 거부하면 **깨진 문자**가 남던 문제.
- **`[VSCode]` Windows 로딩**: 패널 이동·Reload Webviews 후 Claude가 작업 중이면 약 7초간 "Loading…"만 보이던 문제.
- **`[VSCode]` 자주 다시 그리는 플러그인**: 버튼 클릭이 무시되고 긴 대화가 분마다 느려지던 문제.
- **`[VSCode]` 권한 카드**: 새 모양에서 Yes 클릭이 일부 경우 무시되던 문제.
- **`[VSCode]` 포커스 유실**: 에이전트 전사·백그라운드 명령 출력을 닫은 뒤 입력이 사라지고, plan 카드 힌트가 Escape가 댓글을 보낸다고 잘못 안내하던 문제.
- **`[VSCode]` 깊은 중첩**: 아주 깊게 중첩된 인용·목록이 있는 응답에서 패널이 크래시하던 문제.
- **`[VSCode]` 출력 추적**: 명령이 끝난 뒤 채팅이 새 출력을 **따라가지 않던** 문제.
- **`[VSCode]` Cloud 탭**: 열린 폴더가 세션의 첫 저장소가 아니면 여러 저장소가 빠지고, 보관된 세션이 **활성으로 보이던** 문제.
- **`[VSCode]` 컨텍스트 표시**: 세션이 400K auto-compact 창에서 1M으로 돌아간 뒤 컨텍스트 사용 표시가 **가득 찬 것으로** 보이던 문제.
- **`[VSCode]` 권한 모드**: 다른 탭·창에서 모드를 고르거나 Claude가 꺼져 있는 동안 고른 모드가 새 세션에 적용되던 문제.
- **`[VSCode]` 받아쓰기**: 중지·Send 직전 마지막 단어를 잃던 문제.
- **`[VSCode]` Windows 백그라운드 작업**: 채팅을 닫거나 턴 사이에 창을 reload하면 실행 중이던 백그라운드 작업(dev 서버 등)이 계속 돌던 문제.
- **`[VSCode]` `@t`·`@te`**: 메시지 상자에 칠 때 파일보다 **브라우저 탭이 위에** 나열되던 문제.
- **`[VSCode]` 설정 파일 경고**: 깨진 설정 파일 경고가 사용량·오류 배너에 가려지던 문제 — 이제 **Open file** 링크가 붙습니다.
- **`[VSCode]` `/memory`**: CLAUDE.md로 이어지지 않던 문제 — Memory 대화상자에 **Instructions 행**이 생기고, Context usage가 제거된 `/agents`를 가리키지 않습니다.
- **`[VSCode]` IME 첫 단어**: 모드·모델을 고른 직후 새 탭·reload마다 **한국어·일본어·중국어 첫 단어가 깨지던** 문제(이제 메시지 상자를 클릭해 입력).
- **`[VSCode]` Effort 라벨**: 좁은 패널에서 단어 중간에서 끊기던 문제.
- **`[VSCode]` Manage plugins**: 플러그인 자신의 이름과 마켓플레이스 이름이 다를 때 실행 중인 MCP 서버를 **미로드로 표시**하던 문제.
- **`[VSCode]` Account & usage**: 권한 요청이 도착하면 대화상자가 사라지던 문제.

---

## 4. 실무 체크리스트

1. **버전 확인·업데이트**: 두 릴리스 모두 2026-12-03자입니다. `claude --version`으로 2.1.336 이상인지 확인합니다.
2. **상태 표시줄·비용 대시보드**: `used_percentage` 기준이 **auto-compact 창**으로 바뀌었습니다(2.1.336). 전체 1M 기준 수치가 필요하면 `total_input_tokens / context_window_size`를 쓰도록 스크립트를 고칩니다.
3. **Enterprise Admin Console 조직**: 콘솔에서 관리형 hooks·status line 배포가 가능해졌으니, 기존에 별도 관리 설정으로 배포하던 훅을 콘솔로 옮길지 정합니다. `allowedAdminConsoleOrgUUIDs`로 로그인 후 조직 고정이 필요하면 관리 설정에 넣습니다(API 키·토큰도 계속 허용).
4. **사내 프록시·게이트웨이**: 관리형 hooks·MCP 서버·credential helper가 조직의 `ANTHROPIC_BASE_URL`을 더 이상 상속하지 않습니다. 프록시 설정을 그 값에 의존시켰다면 별도 지정으로 바꿉니다.
5. **Bedrock/GovCloud**: base URL이 없는 GovCloud 연결이 FIPS 엔드포인트로 바뀌었습니다. 엔드포인트 허용 목록·방화벽 규칙에 FIPS 주소를 추가합니다.
6. **VS Code 사용자**: 모드 이름이 **"Accept edits"** 로, Windows 단축키가 **Alt+Y / Shift+Alt+Y**로 바뀌었습니다. `.env` 계열 편집 표시가 구 모양과 같아졌고, IME로 친 첫 단어가 모드·모델을 바꾸던 문제가 고쳐졌으니 한국어 입력 환경에서 체감이 큽니다.
7. **플러그인 배포자**: `claude plugin validate --strict`를 CI에 넣으면 `bin/` 폴더가 있는 플러그인이 걸립니다(claude.ai가 거부하는 형태). 관리 설정이 요구하는 플러그인은 `claude plugin eval`이 실제 로드해 검증합니다.
8. **Windows + Bash**: 2.1.335의 긴 명령·경로 처리 수정이 2.1.336에서 Team·Enterprise·API 키에도 적용됩니다. 분할 동작이 문제면 `disableWindowsBashCommandSplit`을 씁니다.
9. **훅 확장**: `Interrupt` 이벤트(2.1.335)로 중단 사유를 잡고, `session.stop` mod 이벤트의 `source`·`via`로 누가 멈췄는지 구분할 수 있습니다.

---

## 5. 원문 링크

- 체인지로그 문서: https://code.claude.com/docs/en/changelog.md
- 원본 CHANGELOG.md: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 이번 두 릴리스에서 원문이 인용한 이슈: `anthropics/claude-code` #91414, #95489, #103638 (2.1.336) / 2.1.335는 별도 이슈 인용 없음
- 관련 문서: 자동 압축 임계값 https://code.claude.com/docs/en/model-config.md#default-auto-compact-thresholds · `/claude-api` 하네스 감사(harness-audit) · Terraform provider https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform
