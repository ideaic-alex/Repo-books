# Claude Code 공식문서 업데이트 — 2026-12-18 · Claude Code v2.1.349 릴리스(Added 6·Changed 18·개선 5·버그픽스 58) + 후속 2.1.350·2.1.351 · 문서 목록 설명 1건 정리

### 앤트로픽 〈Claude Code 체인지로그 · 공식문서 목록(llms.txt)〉 2026-12-18 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **체인지로그에 v2.1.349(2026-12-16) 릴리스 1건과 같은 날 나온 후속 2.1.350·2.1.351 2건**이 올라오고, **문서 목록(llms.txt)에서 설명 1줄이 다듬어졌습니다.** 2.1.349는 **Added 6건 · Changed 18건(파괴적 변경 1건은 self-hosted runner) · 개선 5건 · 버그픽스 58건**이며, 2.1.350·2.1.351은 각각 "Bug fixes and reliability improvements" 한 줄입니다. 실무에서 먼저 볼 것은 **① MCP 서버 이벤트 구독(Pro·Max·Ultra 옵트인 베타, `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`)**, **② 세션당 동시 서브에이전트 기본 한도 20→64(메모리 4GB 이하 32)**, **③ 샌드박스 네트워크 프롬프트 변경(허용하지 않은 사이트 명령은 즉시 실패하고 턴 뒤 카드로 물음 — `Ctrl+X O` 이번 세션 허용·`Ctrl+X Y` 항상 허용)**, **④ 2.1.347·2.1.348 회귀 수정 5건**입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | ① Claude Code changelog ② Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/llms.txt |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-18 09:02 KST 조회 (감지 2026-12-18 00:01 UTC) |
| 원문 분량(체인지로그) | **1,693,495바이트 · 16,824줄 · SHA-256 `b139b655d664e1ea138b06d53a94738540ea868aba3b541b7a0a766ca425488b`** |
| 직전 비교 기준(체인지로그) | 2026-12-17 스냅샷 — **1,679,941바이트 · 16,709줄 · SHA-256 `a993d9537275921bdd820d99d030d58ef88e633d37c3fb04d32cf55973db59e8`** |
| 원문 분량(문서 목록) | **55,474바이트 · 456줄 · SHA-256 `c95ae4d0fc8b9832522e6020db5661bca352a29f3cd4cdbb218ca8848901d3e8`** |
| 직전 비교 기준(문서 목록) | 2026-12-17 스냅샷 — **55,494바이트 · 456줄 · SHA-256 `0da3ea61aadd031e1bddd610d0ab8003b7d4230d03ab93c9728a0b8669ff59c1`** |
| diff(체인지로그) | **+13,554바이트 · +115줄, 삭제 0줄.** 문서 최상단에 **`**2.1.351**`·`**2.1.350**`·`**2.1.349**` 블록 3개**가 추가되고 나머지는 그대로 |
| diff(문서 목록) | **-20바이트 · 456줄 그대로(1줄 교체).** `claude-apps-gateway-spend-limits` 설명 한 줄만 변경. **새 문서 추가·삭제 없음** |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 포인트"** 로 구분해 적었습니다. 신기능의 상세 조건은 원문 링크 문서(`mcp.md`·`env-vars.md`)에서 확인한 내용을 **"확인한 상세"** 로 표시했습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① v2.1.349 릴리스(12/16)** | **Added 6 · Changed 18(파괴적 1) · 개선 5 · 버그픽스 58.** 2.1.348(12/15) 다음 날 나온 **기능 추가 + 정책·샌드박스 조정 + 마무리 수정 릴리스**입니다. | Claude Code 사용자 전체 |
| **② 후속 2.1.350·2.1.351(12/16)** | 같은 날 올라온 **2건**. 각각 "Bug fixes and reliability improvements" 한 줄로, **개별 항목은 공개되지 않았습니다.** | 2.1.349 사용자·자동 업데이트 | 
| **③ MCP 서버 이벤트 구독(베타)** | MCP 서버가 보내는 **이벤트(예: 빌드 완료)를 구독**해 두면, 이벤트가 오면 Claude가 **그때 작업을 시작**합니다. Pro·Max·Ultra **옵트인 베타**이며 `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`로 켭니다. | MCP 서버를 붙여 쓰는 Pro·Max·Ultra 터미널 사용자 |
| **④ 동시 서브에이전트 한도 상향** | 세션당 동시에 도는 서브에이전트 기본 한도가 **20 → 64**(메모리 **4GB 이하 32**). `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`로 조정합니다. | 서브에이전트·동적 워크플로를 병렬로 돌리는 사용자 |
| **⑤ 샌드박스 네트워크 프롬프트 변경** | 허용하지 않은 사이트로 보내는 명령은 **이제 즉시 실패**하고, **턴이 끝난 뒤 카드로 허용 여부**를 묻습니다. `Ctrl+X O` 이번 세션 허용, `Ctrl+X Y` 항상 허용 → Claude가 재시도합니다. | 샌드박스(네트워크 제한)로 Claude Code를 쓰는 macOS·Linux 사용자 |
| **⑥ 2.1.347·2.1.348 회귀 수정 5건** | **2.1.347 회귀 3건**(긴 Bash 명령의 heredoc 오탐 차단, 붙여넣은 메일 뒤 요청 무시, macOS `rm` 권한 대화상자 반복) + **2.1.348 회귀 2건**(Bedrock·Google Cloud Agent Platform에서 `deniedModels` 시 메시지 실패, 샌드박스에서 큰따옴표 별칭 `$PWD`가 `/`로 확장). | 해당 버전 사용자 |
| **⑦ 파괴적 변경 1건(self-hosted runner)** | 작업 공간 미신뢰 세션에서 저장소가 **기본 제공 에이전트와 같은 이름(`Explore` 등)으로 만든 에이전트를 무시**하고 그 도구·턴 한도도 무시합니다(이름을 바꾸거나 신뢰). | **self-hosted runner 운영자** |
| **⑧ 문서 목록(llms.txt)** | `claude-apps-gateway-spend-limits` 설명의 "…and the gateway enforces them live on every request"가 "…; the gateway enforces them live"로 다듬어졌습니다. **새 문서는 없습니다.** | 문서 목록으로 Claude Code 문서를 탐색하는 도구 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **MCP 서버의 이벤트로 자동 작업(빌드 완료 후 등)을 돌리고 싶은 Pro·Max·Ultra 터미널 사용자** | `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude`로 켭니다. 조건 — **claude.ai 로그인(Pro·Max·Ultra)**, **로컬 대화형 터미널 + Code Mode 끔**, **LLM 게이트웨이 없음 + 기능 플래그 조회 켜짐**, **auto mode 지원 모델**, **MCP 프로토콜 리비전 `2026-07-28`의 HTTP·stdio 서버**(claude.ai 커넥터는 아직 미지원). `bypassPermissions`·`dontAsk` 모드에서는 구독할 수 없고, Remote Control이 켜져 있으면 구독은 **최대 30분** 뒤 끝납니다. **신뢰하는 서버의 이벤트만 구독**합니다(프롬프트 인젝션 위험, 사용자가 없는 동안 현재 권한으로 동작 가능). |
| **샌드박스에서 외부 사이트 접근을 쓰는 팀** | 허용하지 않은 사이트로 보내는 명령이 **즉시 실패**하고 **턴 뒤 카드로** 물어옵니다. `Ctrl+X O`(이번 세션 허용) · `Ctrl+X Y`(항상 허용) 키를 사용자에게 안내합니다. |
| **서브에이전트를 많이 병렬로 돌리는 팀** | 기본 한도가 **64**(메모리 4GB 이하 **32**)로 올랐습니다. 예전 20에 맞춘 운영이었다면 **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** 로 명시하거나, 메모리 사용량을 다시 봅니다. |
| **`sleep`을 길게 쓰는 명령·`PostToolUse` 훅을 쓰는 팀** | 긴 `sleep` 명령이 **막히지 않고 실행**되어 타임아웃 또는 다음 메시지에서 백그라운드로 넘어갑니다. `PostToolUse` 훅은 이때 **출력이 거의·전혀 없을 수 있습니다.** `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`이면 피할 수 있지만 **모든 백그라운드 작업이 꺼집니다.** |
| **샌드박스에서 셸 시작 파일(`.zshenv` 등)로 변수를 세팅하는 macOS·Linux 사용자** | 샌드박스 세션의 셸 시작 파일은 **빈 폴더에서 실행**되어 프로젝트 전용 별칭·함수와 Claude Desktop 변수가 로드되지 않습니다(설정 `env`로 넣음). 변수를 세팅하는 Bash 명령은 **샌드박스 밖 실행 전에 물어보거나**(`claude -p`에서는 거부) 합니다. |
| **`allowRead`·`allowWrite` 경로 끝에 공백이 들어간 사용자(맥·Linux·WSL)** | 경로 끝 공백이 있는 항목은 **그 이름 전체와만 일치**하게 바뀌었습니다. 경로의 **불필요한 공백을 지웁니다**. |
| **저장소 안 폴더만 신뢰한 상태로 `git status`·`diff`·`log`를 쓰는 사용자** | auto mode가 아니면 Claude의 `git status`·`diff`·`log`가 **먼저 묻습니다.** 저장소 **최상위 폴더를 신뢰**하거나, 홈이 저장소라면 `--add-dir ~`를 씁니다. |
| **Windows에서 Cygwin·MSYS2의 `git`을 쓰는 사용자** | auto mode가 **커밋 안 한 작업이 있다고 가정**합니다. 검사를 받으려면 **Git for Windows를 `PATH` 앞에** 둡니다. |
| **독립 실행 Claude Design을 쓰던 사용자** | `/design-login`·`/design consent`·`/design revoke`가 **제거**되었고, `/design-sync`는 **Design System 아티팩트에만 게시**합니다. |
| **self-hosted runner 운영자** | ① 미신뢰 세션에서 **기본 제공 에이전트와 같은 이름의 저장소 에이전트를 무시**(파괴적 — 이름 변경 또는 작업 공간 신뢰), ② `--release-idle-session-min`이 **중첩 서브에이전트의 권한 프롬프트에서 기다리는 세션도 해제**하므로 커밋 안 한 변경은 **`post-session` 훅에서 저장**합니다. |
| **VS Code 사용자** | 새 룩에서 **`claudeCode.transcriptWidth: "full"`**(채팅이 패널을 채움)·**플랜 탭도 이 설정을 따름**. 기본 활성화된 Claude in Chrome은 **세션 권한 모드를 따르며**, auto·bypass에서는 브라우저 동작 전에 묻지 않습니다. `CLAUDE_CONFIG_DIR`이 설정돼 `~/.claude/CLAUDE.md`가 로드되지 않으면 **1회성 안내**가 나옵니다. |

---

## 1. 이번 변경 개요

- **감지 방식**: 체인지로그·문서 목록 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교.
- **변경 성격**: **① 체인지로그 릴리스 3건 추가(2.1.349·2.1.350·2.1.351, 모두 2026-12-16)**, **② 문서 목록의 기존 1줄 교체(새 문서 없음)**.
- **분량 변화**: 체인지로그 1,679,941 → **1,693,495바이트(+13,554)**, 16,709 → **16,824줄(+115)**. 문서 목록 55,494 → **55,474바이트(-20)**, 456줄 그대로.
- **직전과의 관계**: 직전 정리(12/17)는 **2.1.348(12/15, Added 10·Changed 15·개선 7·버그픽스 72)** 였습니다. 이번 2.1.349는 그 다음 날 나온 릴리스로 **MCP 이벤트 구독·내장 Claude Platform 플러그인 같은 신기능**, **샌드박스·플러그인 로딩·git 권한 정책 조정**, **58건의 버그픽스**를 담았습니다. 같은 날 2.1.350·2.1.351이 연달아 나왔습니다.
- **문서 목록**: 새 문서·삭제 없음. `claude-apps-gateway-spend-limits` 한 줄 설명만 줄임.

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| 체인지로그 최상단 | `**2.1.351**`(12/16, Bug fixes and reliability improvements) · `**2.1.350**`(12/16, Bug fixes and reliability improvements) · `**2.1.349**`(12/16, Added 6 · Changed 18 · 5 improvements · 58 bug fixes) 블록 **3개 삽입** |
| 문서 목록 `claude-apps-gateway-spend-limits` | "Set limits with an Admin API **and** the gateway enforces them live **on every request**." → "Set limits with an Admin API**;** the gateway enforces them live." |

---

## 2. 릴리스 2.1.349 (2026-12-16) — **Added 6건**

| # | 항목 | 내용 |
|---|---|---|
| 1 | **MCP 서버 이벤트 구독(옵트인 베타)** | MCP 서버가 보내는 **이벤트를 구독**할 수 있습니다. **Pro·Max·Ultra 옵트인 베타**. 참고: https://code.claude.com/docs/en/mcp · 피드백: https://github.com/anthropics/claude-code/issues |
| 2 | **내장 플러그인 `Claude Platform`** | 만들면서 **Claude API 문서를 검색해 주는 내장 플러그인**이 **Pro·Max·Ultra의 대화형 터미널 세션**에 추가되었습니다. `/plugin`에서 끌 수 있습니다. |
| 3 | **도구 호출 중 인증 프롬프트** | 도구 호출 중에 **MCP 서버나 claude.ai 커넥터가 인증을 요구하면 로그인 안내**가 뜹니다. |
| 4 | **`CLAUDE_CODE_WEB_SEARCH_MODEL`** | **웹 검색을 실행하고 결과를 요약하는 모델**을 고릅니다. |
| 5 | **[VS Code] `claudeCode.transcriptWidth: "full"`** | 새 룩에서 **채팅이 패널 전체 폭을 채우도록** 하는 `full` 옵션이 추가되었습니다. |
| 6 | **[VS Code] `CLAUDE_CONFIG_DIR` 안내** | `CLAUDE_CONFIG_DIR`이 설정돼 **`~/.claude/CLAUDE.md`가 더 이상 로드되지 않을 때** 1회성 안내를 보여줍니다. |

**확인한 상세 — MCP 서버 이벤트 구독** (`mcp.md`의 "Subscribe to events from an MCP server")

- **무엇**: 연결된 서버가 이벤트(예: 빌드 완료)를 제공하면, Claude가 **하나를 구독**해 두고 **이벤트가 도착했을 때 작업을 시작**합니다.
- **상태**: **public beta**이며 바뀔 수 있습니다. **Claude Code v2.1.345 이상** 필요.
- **조건**:
  - 계정: **claude.ai 로그인 + Pro·Max·Ultra 플랜**
  - 세션: **로컬 대화형 터미널 세션 + Code Mode 끔**
  - 연결: **LLM 게이트웨이 없음**, **기능 플래그 조회(feature-flag fetching) 켜짐**
  - 모델: **auto mode를 지원하는 모델**
  - 서버: **프로토콜 리비전 `2026-07-28`의 HTTP·stdio 서버** (`claude mcp add` 또는 `.mcp.json`으로 추가). **claude.ai 커넥터는 아직 지원되지 않습니다.**
- **켜기**: 셸에서 `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude` (PowerShell은 `$env:CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS = "1"`). Claude에게 어떤 이벤트를 구독할 수 있는지 물은 뒤, `Subscribe to build.finished for the main branch`처럼 이름을 대고 권한 프롬프트를 승인합니다. 이벤트 도구가 보이지 않으면 요구 조건을 확인하고, 충족하는데도 없으면 **`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=0`** 으로 Code Mode를 끄고 새 세션을 시작합니다.
- **제한**: `bypassPermissions`·`dontAsk` 같은 일부 권한 모드에서는 구독할 수 없습니다. **중지**는 Claude에게 요청하거나 **`/tasks`에서 구독을 골라 `x`**. Claude Code를 종료하거나 `/clear`해도 끝나고, **Remote Control이 켜져 있으면 최대 30분** 뒤 구독이 끝납니다.
- **경고(원문)**: **신뢰하는 서버의 이벤트만 구독**합니다. 이벤트에는 다른 사람이 쓴 텍스트(프롬프트 인젝션)가 들어갈 수 있고, Claude는 **사용자가 없는 동안 현재 권한으로 이벤트에 동작**할 수 있습니다.

**확인한 상세 — 환경 변수** (`env-vars.md`)

| 변수 | 원문 설명 |
|---|---|
| `CLAUDE_CODE_WEB_SEARCH_MODEL` | **로컬 세션**에서 `WebSearch` 검색을 실행하고 결과를 요약하는 모델. `sonnet` 같은 별칭, 전체 모델 ID, 또는 검색을 요청한 모델을 쓰는 `inherit`. **`availableModels`가 막은 모델은 무시**됩니다. **v2.1.349 이상** 필요. |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | 한 세션에서 동시에 실행할 수 있는 서브에이전트 수(Agent 도구가 다음 하나를 거부하기 전까지). 기본값은 **최소 20**(체인지로그 기준 변경 후 **64, 메모리 4GB 이하 32**). **양의 정수(숫자만)** 를 받고 그 밖의 값은 무시 — **한도는 조정할 수 있지만 끌 수는 없습니다.** v2.1.217 이상 필요. |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | `1`로 설정하면 Bash·PowerShell·서브에이전트 도구에서 **`run_in_background` 파라미터**를 없애고 **Ctrl+B**와 **forked 스킬의 백그라운드 실행**을 끕니다. 서브에이전트·긴 MCP 도구 호출·타임아웃된 셸 명령의 **자동 백그라운드 이동도 멈춥니다.** |

---

## 3. Changed 18건 — **파괴적 변경 1건 포함**

### 3.1 파괴적 변경(breaking) 1건 — self-hosted runner

| # | 변경 | 무엇이 달라지나 | 조치 |
|---|---|---|---|
| B1 | **미신뢰 세션에서 저장소의 내장 이름 에이전트 무시** | **작업 공간 신뢰가 없는 세션**은 저장소가 **기본 제공 에이전트와 같은 이름으로 만든 에이전트**(예: `Explore`)와 그 **도구·턴 한도를 무시**합니다. | 저장소 에이전트의 **이름을 바꿉니다.** (또는 작업 공간을 신뢰) |

### 3.2 그 밖의 Changed 17건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **샌드박스 네트워크 프롬프트** | 허용하지 않은 사이트로 보내는 명령은 **이제 즉시 실패**하고, **턴이 끝난 뒤 카드가 물어봅니다.** **`Ctrl+X O`** 이번 세션 허용, **`Ctrl+X Y`** 항상 허용 → Claude가 재시도합니다. |
| 2 | **동시 서브에이전트 기본 한도** | 세션당 동시 실행 서브에이전트 기본 한도 **20 → 64**, **메모리 4GB 이하에서는 32**. `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`로 다른 값을 고릅니다. |
| 3 | **긴 `sleep` 명령 허용** | 긴 `sleep`이 들어간 명령이 **막히지 않고 실행**됩니다. 이제 **모든 제공자**에서 그렇고, 명령은 **타임아웃 또는 사용자가 메시지를 보낼 때** 백그라운드로 넘어갑니다. |
| 4 | **`PostToolUse` 훅과 백그라운드 `sleep`** | 백그라운드로 넘어간 `sleep` 명령은 **`PostToolUse` 훅에 출력이 거의 또는 전혀 없습니다.** `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`이면 피할 수 있지만 **모든 백그라운드 작업이 꺼집니다.** |
| 5 | **프로젝트 `enabledPlugins`의 미설치 플러그인** | 프로젝트의 `extraKnownMarketplaces`가 설정되어 있으면, 대화형 세션은 프로젝트 `enabledPlugins`에 있는 **설치되지 않은 플러그인을 더 이상 로드하지 않습니다.** 설치하거나 `/reload-plugins`를 실행합니다. |
| 6 | **시작 시 플러그인 다운로드** | **프로젝트만 마켓플레이스를 선언**했거나 **프로젝트가 커스텀 환경 변수를 설정**한 경우, 시작 시 본인 `enabledPlugins`의 플러그인을 **더 이상 내려받지 않습니다.** `claude plugin install`을 실행합니다. |
| 7 | **샌드박스 셸 시작 파일 위치** | macOS·Linux의 샌드박스 세션은 **빈 폴더에서 셸 시작 파일을 실행**합니다. **프로젝트 전용 별칭·함수와 Claude Desktop의 변수**가 로드되지 않습니다(설정의 `env`로 넣음). |
| 8 | **샌드박스 — 변수를 세팅하는 Bash 명령** | 셸이 `.zshenv`처럼 **모든 명령에서 시작 파일을 읽는 경우**, 변수를 세팅하는 Bash 명령이 샌드박스 밖에서 실행되기 전에 **물어보거나**(`claude -p`에서는 **거부**) 합니다. |
| 9 | **끝에 공백이 있는 샌드박스 경로** | macOS·Linux·WSL에서 **경로 끝에 공백**이 있으면 `allowRead`·`allowWrite`는 **그 정확한 이름만** 엽니다. **불필요한 공백을 제거**합니다. |
| 10 | **프롬프트 제안 빈도** | 클라우드 세션·데스크톱 앱·VS Code에서 **백그라운드 작업으로 시작한 턴이 8번 연속**이면 프롬프트 제안이 덜 나옵니다. 돌아올 때까지 사용량을 아낍니다. |
| 11 | **`/design-sync` 게시 대상** | 독립 실행 **Claude Design이 종료**되어 `/design-sync`는 **Design System 아티팩트에만 게시**합니다. |
| 12 | **`git status`·`diff`·`log` 권한** | Claude의 `git status`·`diff`·`log`가 **먼저 물어봅니다.** 단 **auto mode**에서는 **저장소 안의 폴더만 신뢰**한 상태이므로, 저장소 **최상위 폴더를 신뢰**하거나 **홈이 저장소면 `--add-dir ~`** 를 씁니다. |
| 13 | **Windows — Cygwin·MSYS2의 `git`** | `git`이 **Cygwin·MSYS2**에서 온 경우 auto mode는 **커밋 안 한 작업이 있다고 가정**합니다. 검사하게 하려면 **Git for Windows를 `PATH`의 앞**에 둡니다. |
| 14 | **`/design-login`·`/design consent`·`/design revoke` 제거** | 독립 실행 **Claude Design 종료**에 따라 세 명령이 제거되었습니다. |
| 15 | **self-hosted runner — `--release-idle-session-min`** | **중첩 서브에이전트의 권한 프롬프트에서 기다리는 세션**도 해제합니다. 커밋하지 않은 변경은 **`post-session` 훅에서 저장**합니다. |
| 16 | **[VS Code] Claude in Chrome 권한 모드** | Claude in Chrome이 **기본 활성화**된 경우 **세션의 권한 모드를 따릅니다.** **auto·bypass 모드**에서는 브라우저 동작 전에 더 이상 묻지 않습니다. |
| 17 | **[VS Code] 플랜 탭 폭** | 새 룩에서 **플랜 탭이 `claudeCode.transcriptWidth` 설정을 따르므로**, 플랜이 전보다 **넓게** 표시될 수 있습니다. |

---

## 4. 개선 5건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **auto mode — 서브에이전트가 막은 명령** | Anthropic에 **직접 연결**된 환경에서, 서브에이전트가 차단한 명령을 **서브에이전트가 끝난 뒤** 사용자에게도 물어봅니다. |
| 2 | **2시간 한도에 걸린 백그라운드 명령의 계속 대기** | 클라우드·`-p`·Agent SDK 세션에서 백그라운드 명령이 **2시간 한도**에 이르면, Claude가 **긴 작업을 계속 기다리거나 재개**할 수 있습니다. |
| 3 | **메모리 부족으로 멈춘 백그라운드 명령** | 메모리가 부족해 중지된 백그라운드 명령을 Claude가 **다시 시작**해 무언가를 계속 기다리거나 작업을 재개할 수 있습니다. |
| 4 | **Windows 시작 속도** | 컴퓨터 재시작 후 **Claude Code 시작 속도**를 개선했습니다(x64). |
| 5 | **[VS Code] Autosave 확장** | `cat`·`head` 같은 **간단한 셸 명령으로 Claude가 파일을 읽기 전**과 **일부 `sed` 편집 전**에도 파일을 저장합니다. |

---

## 5. 버그픽스 58건 — 영역별 정리

| 영역 | 건수 | 대표 수정 |
|---|---|---|
| **권한·auto mode·샌드박스** | 4 | **10,000자가 넘는 Bash 명령**이 커밋 메시지 같은 **인용 heredoc에 `deny`·`ask` 규칙의 명령이 언급**된다는 이유로 차단·질문되던 문제(2.1.347 회귀) · 샌드박스 ON 상태에서 **큰따옴표 셸 별칭의 `$PWD`가 `/`로 확장**되던 문제(2.1.348 회귀; 이제 빈 폴더 — 현재 폴더는 작은따옴표) · `permissions.blockReadsOutsideWorkingDirectories`가 켜져 있을 때 auto·plan mode가 **평범한 셸 명령까지 묻던** 문제(auto mode 분류기가 결정, `Read`는 계속 외부 파일 거부) · `sandbox.autoAllowBashIfSandboxed`가 켜져 있어도 **샌드박스 Monitor 도구 명령이 항상 권한을 묻던** 문제(이제 Bash의 권한 규칙을 따르고 일부 경우엔 질문 가능) |
| **대화·세션·resume·fork·압축** | 5 | 응답 도중 **Claude Code가 종료·크래시한 뒤 재개한 세션**이 같은 명령·편집을 다시 실행하던 문제(이제 이미 실행했을 수 있다고 알림) · **idle compaction을 꺼 두었는데도** 돌아왔을 때 긴 대화가 요약으로 바뀌던 문제(#108089) · VS Code·SDK `forkSession()`으로 **포크한 세션**이 **아주 긴 메시지 뒤의 이전 메시지를 잃던** 문제 · 서브에이전트가 **아주 큰 시작 프롬프트를 auto-compaction으로 잃던** 문제, 다른 계정으로 `/login`하면 **400K auto-compact 창이 1M로 초기화**되던 문제 · 원본이 열려 있는 동안 **`--fork-session` 사본이 원본의 `/goal`을 조작**하던 문제(이제 goal은 원본에 남고 사본에서 새로 설정) |
| **백그라운드·서브에이전트·스킬** | 7 | **idle 프롬프트에서 Ctrl+C**가 백그라운드 에이전트를 영구히 멈추던 문제(이제 요청하면 재개, `claude --resume` 뒤에도) · **서브에이전트가 자신이 시작한 백그라운드 에이전트를 멈추지 못하던** 문제 · **서브에이전트가 동시에 가져온 웹 페이지들의 사실을 뒤섞던** 문제 · **클라우드 세션 재시작** 후 백그라운드 에이전트가 멈춰 있거나 중첩 에이전트·포크된 스킬이 처음부터 다시 시작하던 문제 · `context: fork` 스킬이 `-p`·SDK·VS Code·데스크톱·클라우드에서 마지막 텍스트 대신 **"Skill execution completed"·"Command completed"** 를 반환하던 문제 · `.claude/settings.local.json`의 **`permissions.additionalDirectories`에 있는 신뢰 폴더**에서 스킬·에이전트가 로드되지 않던 문제 · 백그라운드 세션·에이전트 뷰가 **업데이트를 적용하지 않는 재시작**을 권하던 문제(이제 적용되는 `claude respawn` 명령 안내) |
| **훅** | 2 | **`PreToolUse` 훅이 한 응답에서 여러 도구 호출을 지연(defer)** 시켰을 때 `-p`·SDK 세션이 도구 호출을 잃던 문제(첫 호출은 지연 유지, 나머지는 Claude가 재시도) · `claude -p --resume`이 훅이 지연한 도구 호출을 실행해 놓고 **결과 대신 오류를 Claude에게 주던** 문제(같은 응답에 다른 도구 호출이 있을 때) |
| **편집·파일·IDE** | 4 | `\u00e9` 같은 **유니코드 이스케이프가 파일·편집·명령에서 문자로 바뀌던** 문제 · **작은 파일의 다른 줄을 @-멘션**했을 때 재개 세션·포매터 훅 뒤 **직접 저장한 편집을 덮어쓰던** 문제 · 백그라운드에서 **MCP 서버가 리로드**될 때 IDE의 열린 파일·선택 줄이 프롬프트에서 사라지던 문제 · 요청을 보낸 뒤 IDE에서 연 파일에 **대기 중인 요청이 적용**되던 문제 |
| **터미널·입력·표시** | 4 | 전체화면 밖에서 **API 오류 후 재시도**됐거나 `Ctrl+O`·`/status` 같은 높은 패널이 열려 있을 때 **화면 줄이 빠지던** 문제 · **되감기 메뉴가 열려 있을 때 입력한 텍스트**가 유실되거나 선택을 움직이던 문제(이제 메뉴를 닫고 프롬프트로 들어감) · Claude 질문에 **붙여넣은 여러 줄이 깨진 문자 기호(``)로 합쳐져 한 줄**로 보이던 문제 · **인용 줄로 끝나는 이메일을 붙여넣은 직후 입력한 요청**을 무시하던 문제(데스크톱·VS Code, 2.1.347 회귀) |
| **MCP·플러그인** | 5 | **도구 하나가 잘못된 MCP 서버**가 **모든 도구를 잃던** 문제(Bedrock·Vertex·Foundry, API 키, 최신 MCP 프로토콜 서버) · MCP 로그인이 **서버가 명시한 scope를 요청하지 않아** 서버가 거부하는 토큰을 주던 문제 · 플러그인의 **`.mcpb`·`.dxt` MCP 서버**가 매니페스트에 **`args`가 없으면 시작하지 못하던** 문제 · `claude plugin test`가 **긴 보고서의 끝을 잃어** 합계를 가리거나 통과 테스트를 실패로 보이던 문제(#103055, #109252) · `claude plugin validate`가 **`hooks`가 파일 경로·배열인 마켓플레이스 항목**(절대 로드되지 않음)을 경고하지 않던 문제 |
| **모델·클라우드·계정·명령** | 5 | **Opus 모델이 없고 `deniedModels`가 Sonnet을 막은** Amazon Bedrock·Google Cloud Agent Platform에서 메시지가 실패하던 문제(2.1.348 회귀) · `/web-setup`이 **갱신할 수 없는 만료성 GitHub CLI 토큰**을 클라우드 세션에 올리던 문제(이제 GitHub 연결 웹 페이지를 엶) · **취소한 예약 작업의 클라우드 실행**이 실패로 표시되던 문제 · **결제 연체·종료된 플랜·Claude Code 좌석 없음**인 Team·Enterprise 멤버에게 조직이 Claude Code를 껐다는 안내가 나가던 문제 · `/code-review`가 `--fixx` 같은 **오타 플래그**를 아무 말 없이 넘기던 문제(이제 이름과 유효한 플래그를 나열) |
| **OpenTelemetry** | 4 | 중단·재시도 응답, 과금되는 auto mode 검사, 백그라운드 요청, 시작 검사에서 **`api_request` 이벤트가 빠지던** 문제(`request_status`가 조기 종료 응답 표시) · `api_request`의 **`cost_usd`가 이전 시도까지 포함**하던 문제(이제 시도마다 별도 이벤트 — 합계는 전부 더함) · **백그라운드 요청과 Claude apps gateway에서 잘린 응답이 메트릭에서 빠지고**, `llm_request` 스팬이 재시도·실패·중단 응답의 토큰을 빠뜨리던 문제 · 일부 Claude Desktop 세션이 **관리 설정의 `OTEL_RESOURCE_ATTRIBUTES` 없이** 텔레메트리를 보내던 문제 |
| **macOS·Linux** | 4 | 관리형 Mac(홈 폴더 프로그램 차단)에서 **`rm` 권한 대화상자가 반복**되던 문제(2.1.347 회귀) · **덮개를 닫은 MacBook**이 짧게 깨어날 때마다 **같은 긴 요청을 다시 보내** 밤새 사용량을 쓰고 턴이 실패하던 문제 · Claude Code가 **시스템 file watch를 다 써** 개발 서버 등이 **"No space left on device"** 로 멈추던 문제 · `--ignore-ancestors`가 있는 시스템에서 `claude -p "Run X"`의 **`pgrep -f X` 루프가 끝나지 않거나 `kill $(pgrep -f X)`가 Claude Code를 종료**하던 문제 |
| **Remote Control** | 1 | Claude가 작업 중일 때 **웹·모바일 앱에서 보낸 슬래시 명령**이 턴이 끝난 뒤 실행되지 않고 **일반 텍스트로 읽히던** 문제 |
| **[VS Code]** | 12 | **권한 프롬프트가 실수로 승인**되던 문제(채팅 클릭 뒤 붙여넣은 텍스트가 프롬프트 뒤로 가고 Enter가 요청을 승인) · Remote Control 없이 **사이드바 채팅**이 창 리로드·확장 재시작(작업 10분 경과) 뒤 **빈 화면으로 돌아오고 작업이 멈추던** 문제 · 탭·사이드바가 **로드 중 숨겨지면** 세션이 다시 열리지 않고 **초안을 잃던** 문제 · 서브에이전트의 권한 요청에 **아니오**를 답하면 **서브에이전트 작업이 유실**되던 문제 · 사이드바에 채팅이 여러 개일 때 **Anthropic Console 로그인 뒤 매 메시지마다 로그인 화면이 돌아오던** 문제 · 로그인이 취소된 뒤 **회사가 특정 조직을 요구**하면 로그인 화면이 **브라우저를 열지 않던** 문제 · 로그인한 세션에서 **claude.ai 커넥터가 빠져 있던** 문제 · MCP 서버 대화상자가 **설정 오류(누락된 `type`·잘못된 JSON)** 로 로드되지 않았을 때 **이유를 알려주지 않던** 문제 · 새로 추가한 첫 스킬·명령이 **새 사이드바 세션의 슬래시 메뉴에 없던** 문제 · 상위 `lib`만 제외했는데 **`src/lib` 같은 중첩 폴더를 @-멘션 목록이 숨기고**, 멀티루트에서 폴더의 **`files.exclude`를 무시**하던 문제 · 로드 중이거나 열기에 실패한 **클라우드 세션을 다시 클릭**하면 **탭·사본이 중복**되던 문제 · 다른 프로젝트에만 설치된 플러그인에 **Plugins 대화상자가 Install 버튼을 안 주던** 문제 |
| **[Claude Code on the web]** | 1 | 실패한 명령이 **30KB 넘게 출력**했을 때 Claude가 **출력 끝부분을 놓치던** 문제 |

> 영역 구분과 건수는 원문 58개 항목을 하나씩 읽고 이 문서에서 분류한 것입니다. 원문은 영역 제목 없이 한 목록으로 나열하며, **합계는 58건**입니다.

---

## 6. 후속 릴리스 2.1.350 · 2.1.351 (2026-12-16)

| 버전 | 날짜 | 원문 내용 |
|---|---|---|
| **2.1.351** | December 16, 2026 | * Bug fixes and reliability improvements |
| **2.1.350** | December 16, 2026 | * Bug fixes and reliability improvements |

- 두 릴리스 모두 원문에 **개별 항목 없이 "버그 수정 및 안정성 개선" 한 줄**만 있습니다.
- 2.1.349와 **같은 날** 나온 연속 릴리스이며, 2.1.349에서 바뀐 샌드박스·git 권한·MCP 이벤트 관련 후속 수정이 있을 수 있으나 **원문에 적힌 항목은 없습니다**(추정하지 않음).
- `claude --version`으로 설치된 버전을 확인합니다.

---

## 7. 문서 목록(llms.txt) 변경 — 새 문서 없음, 설명 1줄 정리

| 위치 | 이전 | 이후 |
|---|---|---|
| `claude-apps-gateway-spend-limits` 설명 | "Cap each developer's spend through the Claude apps gateway by day, week, or month. Set limits with an Admin API **and** the gateway enforces them live **on every request**." | "Cap each developer's spend through the Claude apps gateway by day, week, or month. Set limits with an Admin API**;** the gateway enforces them live." |

- **새 문서 추가·삭제는 없습니다.** 영문 문서 목록 456줄 그대로, 항목 수도 그대로입니다.
- 설명 문구만 **의미 변화 없이 간결하게** 다듬어진 1줄 수정입니다.
- URL: https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md

---

## 8. 실무 포인트

- **MCP 이벤트 구독은 "자리 비운 사이의 자동 시작" 기능입니다.** 빌드 완료·CI 결과처럼 **MCP 서버가 밀어 주는 이벤트**에 Claude가 반응해 작업을 시작할 수 있습니다. 다만 **옵트인 베타**이고, **Pro·Max·Ultra + claude.ai 로그인 + 로컬 대화형 터미널(Code Mode 끔) + 게이트웨이 없음 + MCP 프로토콜 `2026-07-28` 서버**라는 조건이 모두 맞아야 합니다. **신뢰하는 서버만** 구독하고, Remote Control이 켜져 있으면 **30분 뒤 구독이 끝난다**는 점을 기억합니다. 이벤트 기반 자동화를 이미 `channels`(푸시 메시지)로 쓰고 있다면, **이벤트 구독은 반대로 Claude가 "구독을 걸어 두고 기다리는" 방식**입니다.
- **서브에이전트 병렬 한도가 64(4GB 이하 32)로 크게 올랐습니다.** 동적 워크플로·에이전트 팀을 쓰는 세션에서 **메모리 사용이 늘 수 있으므로**, 큰 작업은 메모리 4GB 경계를 확인하고 필요하면 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`로 낮춥니다.
- **샌드박스 네트워크 동작이 "즉시 실패 + 턴 뒤 카드"로 바뀌었습니다.** 자동화·대화형 모두에서 첫 요청은 실패하고 사용자가 `Ctrl+X O`/`Ctrl+X Y`로 허용한 뒤 Claude가 재시도하는 흐름입니다. **허용 사이트를 미리 `allowRead`·`allowWrite`·네트워크 허용 목록에 넣어 두는 쪽이** 반복 질문을 줄입니다.
- **셸 시작 파일에 기대는 샌드박스 설정은 깨집니다.** macOS·Linux 샌드박스는 **빈 폴더에서 시작 파일을 실행**하므로 프로젝트 전용 별칭·함수·Claude Desktop 변수가 사라집니다. 변수는 **설정 `env`** 로 옮기고, `.zshenv`가 모든 명령에서 변수를 세팅하면 그 Bash 명령이 **샌드박스 밖 실행 전에 질문·거부**된다는 점을 확인합니다.
- **`sleep` 기반 대기·`PostToolUse` 훅에 기대던 자동화를 점검합니다.** 긴 `sleep`이 백그라운드로 넘어가면 `PostToolUse` 훅이 받는 출력이 거의 없습니다. 훅이 `sleep` 명령의 출력을 읽는다면, `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`(전체 백그라운드 작업 끔)을 쓰거나 훅 로직을 조정합니다.
- **플러그인 자동 로드·다운로드가 더 보수적으로 바뀌었습니다.** 프로젝트 `enabledPlugins`의 **미설치 플러그인**은 로드되지 않고(`/reload-plugins` 또는 설치), 프로젝트만 마켓플레이스를 선언하거나 커스텀 환경 변수를 설정한 경우 **본인 플러그인 자동 다운로드가 멈춥니다**(`claude plugin install`). 팀 저장소의 `.claude/settings.json`으로 플러그인을 자동 배포하던 워크플로는 **설치 단계를 명시**해야 합니다.
- **git 읽기 권한이 더 엄격해졌습니다.** auto mode가 아니면 Claude의 `git status`·`diff`·`log`가 **먼저 묻습니다.** 저장소를 신뢰할 때는 **저장소 최상위 폴더**를 신뢰하거나 `--add-dir ~`를 씁니다. Windows에서 Cygwin·MSYS2의 `git`을 쓰면 auto mode가 **변경이 있다고 가정**하므로 Git for Windows를 `PATH` 앞에 둡니다.
- **2.1.347·2.1.348 회귀 5건은 이번 버전으로 해소됩니다.** 긴 Bash 명령의 heredoc 오탐(2.1.347), 붙여넣은 메일 뒤 요청 무시(2.1.347), macOS `rm` 대화상자 반복(2.1.347), Bedrock·Google Cloud에서 `deniedModels`로 실패(2.1.348), 샌드박스 큰따옴표 별칭 `$PWD`(2.1.348). **2.1.347·2.1.348 사용자는 2.1.349 이상으로 올립니다.**
- **OpenTelemetry 비용 지표 해석이 달라집니다.** `api_request` 이벤트의 `cost_usd`가 **이전 시도까지 포함하던 문제**가 고쳐져 **시도마다 별도 이벤트**가 생깁니다. 총비용을 구할 때는 **모든 이벤트를 더합니다.** `request_status`가 조기 종료 응답을 표시하므로 대시보드 쿼리를 확인합니다.
- **VS Code 사용자는 권한 프롬프트 오승인 수정분을 확인할 가치가 있습니다.** 채팅 클릭 뒤 붙여넣은 텍스트가 권한 프롬프트 뒤로 숨어 Enter가 승인하던 문제, 서브에이전트 권한 거부 시 작업 유실, 사이드바 채팅 빈 화면 문제 등 12건이 고쳐졌습니다.
- **self-hosted runner가 아니라면 파괴적 변경 1건은 직접 해당 없습니다.** 다만 self-hosted runner에서 **저장소에 `Explore` 같은 내장 에이전트 이름의 에이전트**가 있다면 이름을 바꿉니다.

---

## 9. 원문 링크

- 체인지로그(2.1.349·2.1.350·2.1.351): https://code.claude.com/docs/en/changelog.md · GitHub 원본: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt
- MCP 서버 이벤트 구독: https://code.claude.com/docs/en/mcp.md#mcp-events (https://code.claude.com/docs/en/mcp)
- Channels(이벤트 푸시): https://code.claude.com/docs/en/channels.md
- 환경 변수(`CLAUDE_CODE_WEB_SEARCH_MODEL`·`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`·`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`·`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS`): https://code.claude.com/docs/en/env-vars.md
- 샌드박스·권한 모드: https://code.claude.com/docs/en/permission-modes · https://code.claude.com/docs/en/sandboxing
- 서브에이전트: https://code.claude.com/docs/en/sub-agents.md
- 플러그인 설치·관리: https://code.claude.com/docs/en/plugins/install.md · `/plugin`·`/reload-plugins`
- VS Code 확장: https://code.claude.com/docs/en/vs-code-guide.md
- self-hosted environments(러너): https://code.claude.com/docs/en/self-hosted-environments.md · 레퍼런스: https://code.claude.com/docs/en/self-hosted-environments-reference.md
- Claude apps gateway spend limits: https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md
- 직전 정리: `일반자료/2026/12/17/Claude_Code_공식문서_업데이트_2026-12-17.md` (Claude Code v2.1.348 릴리스 · 문서 목록 다국어 인덱스 227→230페이지)
