# Claude Code 공식문서 업데이트 — 2026-12-19 · Claude Code v2.1.352 릴리스(Added 16·Changed 17·개선 6·버그픽스 73) · 문서 목록에 Self-hosted Agent Proxy 8개 문서 신설

### 앤트로픽 〈Claude Code 체인지로그 · 공식문서 목록(llms.txt)〉 2026-12-19 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **체인지로그에 v2.1.352(2026-12-17) 릴리스 1건**이 통째로 올라오고, **문서 목록(llms.txt)에 `Self-hosted Agent Proxy` 새 섹션과 문서 8개**가 추가되었습니다. 2.1.352는 **Added 16건 · Changed 17건(파괴적 변경 2건 — 모두 self-hosted runner) · 개선 6건 · 버그픽스 73건**이며, 실무에서 먼저 볼 것은 **① `/code-review --stack`(스택 브랜치 한 번에 리뷰, `--comment`는 브랜치별 PR에 각각)**, **② MCP 도구의 파라미터 하나에만 deny/ask 규칙(`mcp__github__create_pull_request(repo:acme*)`)**, **③ 조직이 검증된 플러그인으로 사용자를 옮기는 `pluginRedirects` 관리 설정**, **④ 프록시 경로 변경(`/v1/messages/` 프리픽스에 맞추라는 안내 — 2027-01-05 이후 전 유료 구독으로 확대)**, **⑤ `sandbox.network.allowLocalPorts`(macOS 샌드박스의 localhost 특정 포트 허용)**, **⑥ Artifact 도구 게시 한도 23→32 MiB**입니다. 새 문서 섹션 **Self-hosted Agent Proxy**는 self-hosted 러너 세션이 자사 내부 API에 접근할 때 Anthropic **Claude Tag 접근 번들**을 쓰도록 러너와 외부 서비스 사이에 두는 **고객 네트워크 내 프록시(공개 베타)** 입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | ① Claude Code changelog ② Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/llms.txt |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-19 09:08 KST 조회 (감지 2026-12-19 00:05 UTC) |
| 원문 분량(체인지로그) | **1,710,878바이트 · 16,952줄 · SHA-256 `58ffdbdc9870f953fce3740f766d2c042622c75e2ea292e3d6944034f86a9613`** |
| 직전 비교 기준(체인지로그) | 2026-12-18 스냅샷 — **1,693,495바이트 · 16,824줄 · SHA-256 `b139b655d664e1ea138b06d53a94738540ea868aba3b541b7a0a766ca425488b`** |
| 원문 분량(문서 목록) | **57,472바이트 · 467줄 · SHA-256 `f7a9ac959df3e86f0b27ce0f7c256931124d11742e5f97124350787d9f33c428`** |
| 직전 비교 기준(문서 목록) | 2026-12-18 스냅샷 — **55,474바이트 · 456줄 · SHA-256 `c95ae4d0fc8b9832522e6020db5661bca352a29f3cd4cdbb218ca8848901d3e8`** |
| diff(체인지로그) | **+17,383바이트 · +128줄, 삭제 0줄.** 문서 최상단에 **`**2.1.352**` 블록 1개**(December 17, 2026)가 추가되고 나머지는 그대로 |
| diff(문서 목록) | **+1,998바이트 · +11줄.** `##### Self-hosted Agent Proxy` 섹션(제목·빈 줄·문서 8줄) 삽입 + `pr-steward-troubleshooting` 설명 1줄 교체 |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 체크포인트"** 로 구분해 적었습니다. 신기능의 상세 조건은 원문 링크 문서에서 확인한 내용을 **"확인한 상세"** 로 표시했고, 조회 시점(12/19) 문서 페이지에 아직 반영되지 않은 항목은 그 사실을 함께 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① v2.1.352 릴리스(12/17)** | **Added 16 · Changed 17(파괴적 2) · 개선 6 · 버그픽스 73.** 2.1.349~2.1.351(12/16) 다음 날 나온 **기능 추가 + 정책 조정 + 회귀 수정 릴리스**입니다. | Claude Code 사용자 전체 |
| **② `/code-review --stack`** | **스택으로 쌓인 브랜치와 그 아래 브랜치를 한 번에 리뷰**하고, 결과를 **브랜치별로 묶어** 보여줍니다. `--comment`를 붙이면 **각 결과가 그 브랜치의 PR에** 각각 코멘트됩니다. | 스택 브랜치로 PR을 올리는 개발자 |
| **③ MCP 파라미터별 deny/ask 규칙** | 설정 파일에서 **MCP 도구의 파라미터 하나**를 지정한 deny·ask 규칙을 지원합니다. 예: `mcp__github__create_pull_request(repo:acme*)`. | MCP 도구 권한을 촘촘히 제한하는 팀 |
| **④ `pluginRedirects` 관리 설정** | 조직이 사용자를 **자기가 관리하는 마켓플레이스의 검증된 사본**으로 옮길 수 있습니다. **켜 둔 상태와 비밀이 아닌 옵션은 유지**됩니다. | 플러그인을 중앙 관리하는 조직 관리자 |
| **⑤ `/diff` 다중 리포 탭** | 세션에 있는 여러 저장소(예: `/add-dir`로 추가한 저장소)용 **탭**이 생기고, **저장소 여러 개가 들어 있는 폴더에서 시작한 세션**도 `/diff`를 씁니다. | 멀티 리포 세션 사용자 |
| **⑥ `/v1/messages/` 프록시 경로** | 커스텀 인증서·TLS 설정이 있는 **Pro·Max·Ultra 세션의 일부 모델 요청이 `/v1/messages/` 아래 경로**로 갑니다. 프록시 규칙은 **`/v1/messages` 프리픽스**에 맞춥니다. **2027-01-05 이후에는 프록시·커스텀 CA 뒤의 모든 유료 구독**으로 확대됩니다. | 기업 프록시·커스텀 CA·게이트웨이 운영자 |
| **⑦ `sandbox.network.allowLocalPorts`** | macOS 샌드박스 명령이 **localhost의 특정 포트**에만 연결하도록 허용하는 설정이 추가되었습니다. | macOS에서 샌드박스로 로컬 서비스(개발 서버 등)를 쓰는 사용자 |
| **⑧ Artifact 도구 한도 상향** | 게시할 수 있는 페이지·파일 크기가 **23 MiB → 32 MiB**로 올랐습니다. | Artifact를 쓰는 사용자 |
| **⑨ MCP 서버 이벤트 구독 지속** | MCP 서버 이벤트 구독이 **Remote Control·VS Code·Claude Desktop 세션에서 30분 뒤 끝나지 않게** 바뀌었습니다. | MCP 이벤트 구독 사용자 |
| **⑩ 파괴적 변경 2건(self-hosted runner)** | ① **로그 문구 변경**(`may be severed`·`NOT reaching the child` 없어짐 → `WARNING` 줄의 `NOT delivered`·`never acked`를 찾도록 알림 갱신), ② **`EnterWorktree`**(작업 공간 신뢰 시)가 **서브모듈이나 세션이 시작한 저장소가 아닌 저장소를 거부**합니다. | **self-hosted runner 운영자** |
| **⑪ 문서 목록(llms.txt)** | **`Self-hosted Agent Proxy` 섹션과 문서 8개**가 새로 추가됐고, `pr-steward-troubleshooting` 설명의 "an Owner sees"가 "you see"로 바뀌었습니다. | 문서 목록으로 Claude Code 문서를 탐색하는 도구 |
| **⑫ Google Cloud fast mode** | **Claude Models on Google Cloud(Anthropic 관리형)** 에서 Opus 5.5와 최신 Fable에 **`/fast`**가 추가됐습니다(Claude Desktop 제외). 거부되면 표준 속도로 되돌아갑니다. | Google Cloud Anthropic 관리형으로 Claude Code를 쓰는 사용자 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **프록시·게이트웨이·커스텀 CA로 Claude Code를 쓰는 팀** | 일부 모델 요청이 **`/v1/messages/` 아래 경로**로 가므로, 업무 프록시 규칙을 **`/v1/messages` 프리픽스**에 맞춥니다. **2027-01-05 이후**에는 프록시·커스텀 CA 뒤의 모든 유료 구독에 적용됩니다. 지금 규칙을 점검해 둡니다. |
| **self-hosted runner 운영자** | ① **알림·로그 파서**에서 `may be severed`·`NOT reaching the child`를 `WARNING` 줄의 `NOT delivered`·`never acked`로 바꿉니다(파괴적). ② 작업 공간을 신뢰한 세션에서 **`EnterWorktree`가 서브모듈·다른 저장소를 거부**하므로, 그런 경로는 `cd`나 래퍼의 `--add-dir <path>`를 씁니다(파괴적). ③ 저장소에 새 **Self-hosted Agent Proxy** 관련 경고 로그(`managed-mcp.json` 깨짐, 잘못된 관리 설정, `settings.json`의 `mcpServers`, 호스트 MCP 서버 실패·로그인 필요)가 나오면 확인합니다. |
| **MCP 도구를 붙여 쓰는 팀** | 설정 파일에서 **`mcp__<서버>__<도구>(파라미터:값)`** 형식의 deny·ask 규칙을 쓸 수 있습니다(예: `mcp__github__create_pull_request(repo:acme*)`). 참고: 12/19 조회 시 `permissions` 문서에는 "설정 파일에서 괄호가 있는 `mcp__` 규칙은 건너뛴다"는 이전 설명이 남아 있어, 실제 동작은 설치 버전에서 확인합니다. |
| **오래된 MCP 인증(`CLAUDE_CODE_ENABLE_XAA`)을 쓰던 사용자** | 실험적 **XAA 로그인(`claude mcp xaa`, `--xaa`, `oauth.xaa`, `xaaIdp`)이 제거**되었습니다. 해당 서버는 **`/mcp`의 일반 OAuth 로그인**으로 다시 연결합니다. |
| **플러그인을 조직 차원에서 관리하는 관리자** | **`pluginRedirects` 관리 설정**으로 사용자를 관리 마켓플레이스의 검증된 사본으로 옮길 수 있습니다. 켜 둔 상태와 비밀 아닌 옵션은 유지됩니다. |
| **자동화에서 `/code-review`를 쓰는 팀** | `claude -p`·VS Code에서 **Opus 5.5와 Fable(최대 effort 미만)** 의 `/code-review`가 **놓친 버그를 찾고 사소한 항목(nit)을 숨기는** 쪽으로 바뀌었습니다. 보이게 하려면 **`--include-nits`** 또는 **`--include-pre-existing`** 를 붙입니다. |
| **auto mode에서 재귀 삭제를 허용 규칙으로 통과시키던 팀** | auto mode가 **안전 검사에 걸린 재귀 삭제를 ask 규칙이 있어도 막습니다.** 막힌 명령을 허용하면 **그때 규칙의 프롬프트**가 열립니다. |
| **터미널 휠 스크롤 가속을 쓰던 사용자** | **Terminal.app·Ghostty·Rex**에서 전체화면 스크롤 가속이 **기본 꺼짐**이 됐습니다. 다시 켜려면 **`wheelScrollAccelerationEnabled`를 `true`** 로 둡니다. |
| **Claude Desktop과 터미널/VS Code를 같은 PC에서 같이 쓰는 사용자** | Claude Desktop 세션이 `~/.claude.json`의 로그인 계정을 덮어써 **같은 컴퓨터의 터미널·VS Code 세션이 다른 계정·조직으로 바뀌던 문제**가 고쳐졌습니다. |
| **2.1.333~2.1.349 사용자** | 이번에 **2.1.349 회귀 3건**(Claude in Chrome 페이지 덮어쓰기, 홈 하위 저장소에서 `git` 명령이 매번 묻기, VS Code 방향 표시 문자의 "string not found") · **2.1.348 회귀 1건**(`CLAUDE_CODE_SHELL` 래퍼 스크립트에서 `builtin: not found`) · **2.1.333 회귀 1건**(세션 초반 `X=1; ls` 같은 셸 변수 설정 명령이 잠깐 권한을 묻기)이 해소됩니다. **2.1.352 이상으로 올립니다.** |
| **한글 명령·스킬 이름을 입력하는 사용자** | 악센트 문자·일본어·중국어·**한국어**·키릴 문자로 명령·스킬 이름을 칠 때 `/` 메뉴가 닫히던 문제가 고쳐졌습니다. |

---

## 1. 이번 변경 개요

- **감지 방식**: 체인지로그·문서 목록 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교.
- **변경 성격**: **① 체인지로그 릴리스 1건 추가(v2.1.352, 2026-12-17)**, **② 문서 목록에 새 섹션(Self-hosted Agent Proxy)과 문서 8개 추가 + 설명 1줄 수정**.
- **분량 변화**: 체인지로그 1,693,495 → **1,710,878바이트(+17,383)**, 16,824 → **16,952줄(+128)**. 문서 목록 55,474 → **57,472바이트(+1,998)**, 456 → **467줄(+11)**.
- **직전과의 관계**: 직전 정리(12/18)는 **2.1.349(12/16, Added 6·Changed 18·개선 5·버그픽스 58)** 와 후속 2.1.350·2.1.351, llms.txt 설명 1줄 수정이었습니다. 이번 2.1.352는 그 다음 날 릴리스로 **2.1.349 회귀 3건을 비롯한 회귀 5건**을 고치고, **MCP 파라미터 규칙·플러그인 리디렉션·스택 리뷰·프록시 경로** 같은 정책·기능 변경을 담았습니다.
- **문서 목록**: **새 문서 8개 추가**(Self-hosted Agent Proxy 하위 문서), 삭제 없음. `pr-steward-troubleshooting` 설명 1줄 교체.

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| 체인지로그 최상단 | `**2.1.352**`(December 17, 2026, Added 16 · Changed 17 · 6 improvements · 73 bug fixes) 블록 **1개 삽입**(128줄) |
| 문서 목록 `##### Self-hosted Agent Proxy` | `##### Self-hosted environments` 섹션 뒤에 **새 소제목과 문서 8줄** 삽입 |
| 문서 목록 `pr-steward-troubleshooting` | "…resolve the messages that **an Owner** sees while setting it up" → "…resolve the messages that **you** see while setting it up" |

---

## 2. 릴리스 2.1.352 (2026-12-17) — **Added 16건**

| # | 항목 | 내용 |
|---|---|---|
| 1 | **`/code-review --stack`** | **브랜치와 그 위에 쌓인 브랜치(stack)를 한 번에 리뷰**하고 결과를 **브랜치별로 묶어** 보여줍니다. **`--comment`** 를 붙이면 결과가 **각 브랜치의 PR에** 각각 코멘트됩니다. |
| 2 | **MCP 도구 파라미터별 deny·ask 규칙** | 설정 파일에서 **MCP 도구의 파라미터 하나**에 대한 deny·ask 규칙을 지원합니다. 예: `mcp__github__create_pull_request(repo:acme*)` |
| 3 | **`pluginRedirects` 관리 설정** | 조직이 사용자를 **자기 관리 마켓플레이스의 검증된 사본**으로 옮길 수 있습니다. **켜 둔 상태와 비밀이 아닌 옵션**은 유지됩니다. |
| 4 | **`/diff` 다중 리포 탭** | 세션의 저장소들(예: `/add-dir`로 추가한 저장소)용 **탭**이 추가되고, **저장소 여러 개가 든 폴더에서 시작한 세션**도 `/diff`를 지원합니다. |
| 5 | **`sandbox.network.allowLocalPorts`** | macOS 샌드박스 명령이 **특정 localhost 포트**에 연결하도록 허용합니다. |
| 6 | **Google Cloud fast mode(`/fast`)** | **Claude Models on Google Cloud(Anthropic 관리형)** 에서 **Opus 5.5와 최신 Fable**에 fast mode가 추가되었습니다(**Claude Desktop 제외**). 거부당하면 표준 속도로 되돌아갑니다. |
| 7 | **`OTEL_LOG_TOOL_NAMES`** | OpenTelemetry의 도구·`skill_activated`·`plugin_loaded` 이벤트에 **MCP·스킬·플러그인 이름**을 로그합니다(**도구 입력은 제외**). |
| 8 | **`/claude-api` 스킬에 Rust 추가** | Rust 프로젝트에서 Claude가 cURL을 제안하는 대신 **Anthropic Rust SDK**를 사용합니다. |
| 9 | **`CLAUDE_CONFIG_DIR` `~` 경고** | `CLAUDE_CONFIG_DIR`이 **`~`로 시작하면** 시작 시 경고합니다. `~`가 확장되지 않아 **프로젝트마다 설정 폴더가 따로 생깁니다.** |
| 10 | **`/doctor`·`claude doctor` 경고** | macOS **파일 감시 서비스가 메모리를 너무 많이 쓰거나**, 시작 파일을 빼고도 **셸 기동이 느리면** 경고합니다. |
| 11 | **[self-hosted runner] 경고 로그** | **깨진 `managed-mcp.json`**, 잘못된 관리 설정, `settings.json`의 **`mcpServers`(그곳에서는 무시됨)**, 호스트의 **MCP 서버 실패·로그인 필요**에 대해 경고 로그를 남깁니다. |
| 12 | **[VS Code] 로그인 만료 경고** | 로그인 **만료 3일 전부터** 경고를 띄우고 **다시 로그인할 링크**를 줍니다. |
| 13 | **[Claude Code on the web] GitHub 저장소 경고** | 클라우드 세션용으로 고른 **GitHub 저장소에 접근·푸시 권한이 없을 수 있으면** 경고합니다. |
| 14 | **[Claude Code on the web] "Skip for now"** | 일부 **Team·Enterprise 멤버**가 GitHub을 연결하지 않고 넘어갈 수 있도록 클라우드 세션 설정의 GitHub 단계에 **"Skip for now"** 버튼이 추가되었습니다. |
| 15 | **[Claude Tag] Slack effort 제어** | Slack에서 Claude를 멘션할 때 **`!effort`와 레벨**(예: `!effort xhigh`)을 붙여 **그 스레드에서 얼마나 열심히 작업할지** 지정합니다. |
| 16 | **[Claude Tag] 접근 번들의 도메인 경로 패턴** | 접근 번들의 허용 도메인에 **경로 패턴**을 넣어, 관리자가 도메인의 **일부 경로만** 허용할 수 있습니다. |

**확인한 상세 — Google Cloud fast mode** (`fast-mode.md`)

- **Claude Models on Google Cloud(Anthropic 관리형)** 에서 fast mode는 **Opus 5.5와 Fable 5.2**에서 켤 수 있습니다. **Claude Code v2.1.352 이상** 필요.
- 이 공급자에서는 **Claude Desktop의 Code 탭**에서 fast mode를 쓸 수 없습니다.
- 요금은 **fast mode 요금제**(platform pricing의 fast mode pricing)를 따릅니다.

**확인한 상세 — 그 밖의 신규 키·플래그**

- `/code-review --stack`·`pluginRedirects`·`sandbox.network.allowLocalPorts`·`OTEL_LOG_TOOL_NAMES`는 **12/19 조회한 링크 문서(`code-review-local`·`settings-reference`·`env-vars`·`monitoring-usage`)에 아직 설명이 없어**, 위 내용은 **체인지로그 문장 그대로** 옮긴 것입니다. (예: `settings-reference`에는 기존 `sandbox.network.allowLocalBinding`만 있고 `allowLocalPorts`는 없음. `allowLocalBinding`은 macOS 샌드박스가 **포트에서 듣고 모든 localhost 포트에 연결**하게 하는 불리언 설정입니다.)
- MCP 파라미터 규칙에 대해 12/19 조회한 `permissions` 문서는 아직 "설정 파일을 불러올 때 **괄호가 있는 `mcp__` 규칙은 건너뛴다** — MCP 도구의 파라미터 매칭은 `--disallowedTools`로 넘긴다"고 적고 있습니다. 체인지로그의 "설정 파일에서 지원"과 다르므로, 쓰기 전에 **설치 버전에서 실제 적용 여부**를 확인합니다.

---

## 3. Changed 17건 — **파괴적 변경 2건 포함**

### 3.1 파괴적 변경(breaking) 2건 — 모두 self-hosted runner

| # | 변경 | 무엇이 달라지나 | 조치 |
|---|---|---|---|
| B1 | **로그 문구 변경** | 로그 텍스트가 바뀌었습니다. **`may be severed`** 와 **`NOT reaching the child`** 문구가 **없어졌습니다.** | **알림·로그 파서를 갱신**합니다. **`NOT delivered`** 또는 **`never acked`** 가 들어간 **`WARNING` 줄**을 찾도록 바꿉니다. |
| B2 | **`EnterWorktree`가 서브모듈·외부 저장소 거부** | **작업 공간을 신뢰한** 상태에서 `EnterWorktree`가 **서브모듈**이나 **세션이 시작한 저장소가 아닌 저장소**를 거부합니다. | 그런 경로는 **`cd`** 로 이동하거나, 래퍼에서 **`--add-dir <path>`** 를 추가합니다. |

### 3.2 그 밖의 Changed 15건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **Claude apps gateway 기본값** | 게이트웨이 기본 모델이 바뀌었습니다. **이전 Opus·Sonnet을 유지**하려면 **`ANTHROPIC_DEFAULT_OPUS_MODEL`** 또는 **`ANTHROPIC_DEFAULT_SONNET_MODEL`** 을 설정합니다. |
| 2 | **`/code-review` 기본 출력(`claude -p`·VS Code)** | **Opus 5.5와 Fable(최대 effort 미만)** 에서 `claude -p`·VS Code의 `/code-review`가 **놓친 버그를 찾고 사소한 항목(nit)을 숨깁니다.** 보이려면 **`--include-nits`** 또는 **`--include-pre-existing`**. |
| 3 | **auto mode의 재귀 삭제 차단** | **안전 검사에 걸린 재귀 삭제**는 **ask 규칙이 덮어도 auto mode가 막습니다.** 막힌 명령을 허용하면 **그제서야 규칙의 프롬프트**가 열립니다. |
| 4 | **전체화면 스크롤 가속 기본값** | **Terminal.app·Ghostty·Rex**에서 전체화면 스크롤 가속이 **기본 꺼짐**이 됐습니다. 다시 켜려면 **`wheelScrollAccelerationEnabled`를 `true`** 로. |
| 5 | **1분 넘은 명령의 백그라운드 전환** | **Bedrock·Vertex·Foundry**이거나 **텔레메트리가 꺼진** 환경에서, **서브에이전트에 메시지가 있을 때** 1분 넘은 명령이 백그라운드로 넘어갑니다(`claude -p`와 self-hosted runner 제외). |
| 6 | **`PostToolUse` 훅이 보는 출력** | 위처럼 백그라운드로 넘어간 명령은 `PostToolUse` 훅에 **출력 없는 성공(빈 출력)** 으로 보입니다. **`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`** 로 피할 수 있지만 **모든 백그라운드 작업이 꺼집니다.** |
| 7 | **프록시 경로 `/v1/messages/`(지금)** | **커스텀 인증서·TLS 설정이 있는 Pro·Max·Ultra 세션**은 이제 일부 모델 요청을 **`/v1/messages/` 아래 경로**로 보냅니다. **프록시 규칙이 `/v1/messages` 프리픽스와 일치**해야 합니다. |
| 8 | **프록시 경로 `/v1/messages/`(2027-01-05 이후)** | **2027년 1월 5일 이후**: **프록시·커스텀 CA 뒤의 유료 구독 전체**가 일부 요청을 `/v1/messages/` 아래 경로로 보냅니다. 프록시 규칙이 **`/v1/messages` 프리픽스**와 일치해야 합니다. |
| 9 | **MCP 서버 이벤트 구독 기간** | **Remote Control·VS Code·Claude Desktop** 세션에서 MCP 서버 이벤트 구독이 **30분 뒤 끝나지 않습니다.** (직전 2.1.349에서는 Remote Control이 켜져 있으면 최대 30분이었습니다.) |
| 10 | **폴더 신뢰 질문** | `claude remote-control`과 `claude ultrareview`의 폴더 신뢰 질문이 **기본 선택이 "No"인 메뉴**로 바뀌었습니다. |
| 11 | **`claude plugin list --json`** | 플러그인의 `.mcpb`·`.dxt` 서버에 대해 다른 플러그인 서버처럼 **`${user_config.*}` 플레이스홀더**를 보여줍니다. |
| 12 | **Artifact 도구 한도** | 게시할 수 있는 페이지·파일 크기가 **23 MiB → 32 MiB**로 올랐습니다. |
| 13 | **Claude Desktop 자동 압축 창** | 타사 공급자에서 Claude Desktop의 Claude 탭 auto-compact가 **Sonnet 5.5·Haiku 5.5에서 500K 창**(이전 1M)으로 바뀌었습니다. 관리자는 **`autoCompactWindow`** 로 바꿉니다. |
| 14 | **`CLAUDE_CODE_ENABLE_XAA` 제거** | MCP 서버의 실험적 XAA 로그인(**`claude mcp xaa`, `--xaa`, `oauth.xaa`, `xaaIdp`**)이 제거되었습니다. 이제 이런 서버는 **`/mcp`에서 일반 OAuth 로그인**을 씁니다. |
| 15 | **[Claude Code on the web] 예약 작업 모델** | 조직이 꺼 둔 모델을 쓰는 예약 작업(예: Sonnet 작업)은 이제 Opus로 전환하지 않고 **보통 조직이 허용하는 가장 새 Sonnet**으로 실행됩니다. |

---

## 4. 개선 6건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **최신 macOS 터미널 붙여넣기 안정성** | 최신 macOS에서 **터미널에 글을 붙여넣을 때 시스템이 세션을 종료**하던 문제의 안정성을 개선했습니다. |
| 2 | **Claude apps gateway 뒤 `/model`** | 게이트웨이가 제공하는 **Opus·Sonnet·Haiku 버전**을 보여줍니다. |
| 3 | **`/mcp` 승인 대기·거부 서버** | 프로젝트의 `.mcp.json` 서버 중 **승인 대기 중이거나 거부된 서버**를 **서버별 조치 방법**과 함께 나열합니다. |
| 4 | **auto mode 안전 검사(Bedrock·Vertex·Foundry·게이트웨이)** | 서브에이전트 동작의 **안전 검사가 최근 메시지**를 읽습니다. |
| 5 | **샌드박스 Node `fetch`·`https`(macOS·Linux)** | 허용된 호스트에 닿지 못하면 Claude에게 **`NODE_USE_ENV_PROXY=1`로 다시 시도**하라고 알려주고, 샌드박스 auto-allow가 그 재시도를 허용합니다. |
| 6 | **Windows Grep·Glob 속도** | 검색 프로세스 하나를 재사용해 빨라졌습니다(Bedrock·Vertex·Foundry 포함). 끄려면 `rg`를 `PATH`에 둔 상태에서 **`USE_BUILTIN_RIPGREP=0`**. |

---

## 5. 버그픽스 73건 — 영역별 정리

| 영역 | 건수 | 대표 수정 |
|---|---|---|
| **Claude in Chrome** | 1 | `/compact` 뒤 다른 웹사이트를 요청했을 때 **입력 중이던 페이지를 전보다 자주 덮어쓰던** 문제(2.1.349 회귀) |
| **권한·git·auto mode·샌드박스** | 4 | **git 저장소인 홈 폴더 아래**에서 `git` 명령이 매번 묻게 하던 문제 — 이제 **그 저장소를 신뢰하게 하는 명령**을 프롬프트에 알려줍니다(2.1.349 회귀) · 세션 초반 `X=1; ls`처럼 **셸 변수를 세팅하는 Bash 명령**이 잠깐 권한을 묻거나 `-p`에서 거부되던 문제(2.1.333 회귀) · 위험한 `rm`을 거절하거나 반복 차단 뒤 auto mode 프롬프트에 "아니오"를 답했을 때 **Opus 5.5 이상이 명령이 왜 표시됐는지 못 보던** 문제 · `--settings`로 샌드박스를 켰을 때 **`/sandbox exclude`가 거부**되던 문제(#98592), macOS 샌드박스가 Keychain을 막을 때 **`claude doctor`가 아무것도 출력하지 않던** 문제 |
| **셸·Bash** | 2 | `CLAUDE_CODE_SHELL`이 **일반 `sh`를 띄우는 래퍼 스크립트**일 때 Bash 출력에 `builtin: not found`가 찍히던 문제(2.1.348 회귀) · mise가 설정된 환경에서 `source ~/.zshrc`·`source ~/.bashrc` 뒤 **알 수 없는 명령 오류가 무한 반복**되던 문제 |
| **설치·업데이트** | 1 | npm 업데이트 중 **다운로드가 끊기면** 멀쩡한 Claude Code가 **시작되지 않는 버전**으로 바뀌던 문제 |
| **세션·resume·압축·백그라운드** | 6 | headless·SDK·클라우드 세션이 **resume 시 이전 대화를 잃던** 문제(빈 메시지·백그라운드 작업 보고 뒤 등) · Claude가 작업 중일 때 `/clear` 뒤 보낸 메시지가 유실되던 문제 · 명령·편집이 **시작된 뒤 Esc를 눌러도 Claude가 거부됐다고 듣고 두 번 작업**하던 문제 · `←`·`/background`·종료 대화상자로 **세션을 백그라운드로 옮길 때 저장 안 된 대화가 유실**되던 문제(이제 세션이 열린 채 이유를 표시) · `claude --bg --resume <id>`로 만든 백그라운드 사본이 **첫 턴 전에 재시작되면 대화를 잃던** 문제 · **매 압축마다 전체 도구 호출 목록을 다시 저장**해 아주 긴 세션 트랜스크립트가 **GB 단위로 커지고 resume이 느려지던** 문제 |
| **서브에이전트·워크플로·팀** | 6 | **워크플로 에이전트가 사용량 한도 초기화·워크플로 재개 뒤 처음부터 다시** 시작하던 문제(이제 멈춘 곳에서 이어감) · 데스크톱 앱·VS Code·`claude -p`·SDK의 **백그라운드 서브에이전트가 명령·Monitor가 끝난 뒤 메인 대화의 첫 턴이 끝날 때까지 재개되지 않던** 문제 · Claude가 서브에이전트를 멈춘 뒤 **사용자가 명령을 거부했다는 말을 듣고 계속하기를 거부하던** 문제 · Bedrock·Vertex·Foundry·텔레메트리 꺼짐 환경에서 **멈춘 서브에이전트가 띄운 프로그램이 계속 살아남고**, 다른 에이전트가 메시지를 보내면 결과가 유실되던 문제 · **멈춘 teammate가 대기 중이던 도구 호출을 계속 실행**하던 문제 · 백그라운드 에이전트 실행 중 질문에 답한 뒤에도 **입력 필요로 표시되던** 문제 |
| **headless·SDK(`-p`)** | 2 | `claude -p` 결과가 **답의 마지막 일부만** 담거나 **thinking으로 끝나면 아무것도** 담지 않던 문제(#117290, #117229) · `claude -p --input-format stream-json`에서 빈 `content` 사용자 메시지가 답 뒤에 오면 **"This model does not support assistant message prefill"** 로 실패하던 문제 |
| **파일·워크트리·검색** | 2 | 워크트리를 제거할 때 **그 안에 마운트된 디스크·폴더의 파일까지 삭제**하던 문제(Linux·WSL) · macOS Grep이 **온라인 전용 파일**이 있는 폴더에서 끝난 검색을 반복하거나 결과를 잃던 문제 |
| **데이터 정리** | 1 | `claude purge`가 **비슷한 경로의 다른 프로젝트 세션**을 삭제하던 문제(예: `my-app`을 지우는데 `my_app` 세션까지; 둘이 공유하는 메모리는 여전히 삭제됨) |
| **모델·게이트웨이·프로바이더** | 6 | **아주 긴 메시지 하나** 때문에 Bedrock·Vertex·Foundry·게이트웨이(및 텔레메트리 꺼짐)에서 **이후 모든 메시지가 "Prompt is too long"** 로 실패하던 문제 · Claude apps gateway 세션이 게이트웨이의 최신이 아닌 **Opus 4.7·Sonnet 4.6**을 기본으로 쓰던 문제 · `ANTHROPIC_BASE_URL` 게이트웨이가 **최신 모델을 거부하면** Default·`opus`·`sonnet`이 매 턴 실패하던 문제(이제 이전 모델로 이동) · `claude --agent`가 에이전트의 `model: opus`(등) 미제공 시 Claude API·Bedrock·Vertex·Foundry에서 실패하던 문제(이제 이전 모델로 단계적 하향) · 호출 입력을 나눠 보내지 않고 **한 번에 보내는 게이트웨이** 뒤에서 **파라미터 누락으로 도구 호출이 실패**하던 문제(#117301) · `CLAUDE_CODE_EXTRA_BODY`가 thinking을 허용하는 모델에서 끄거나 thinking을 거부하는 모델에서 WebFetch·프롬프트 훅에 쓰일 때 모든 프롬프트가 실패하던 문제(#99832) |
| **인증·계정·구독** | 6 | Claude Desktop 세션이 `~/.claude.json`의 **로그인 계정을 덮어써** 같은 PC의 터미널·VS Code 세션이 다른 계정·조직으로 바뀌던 문제 · 다른 프로그램이 Claude Code를 시작해 첫 답 직후 멈추면 **로그인 갱신 중에 로그아웃**되던 문제 · claude.ai 로그인이 만료됐을 때 Console 키나 `ant auth login` 프로필이 함께 있으면 **"This session belongs to another account"** 가 나오던 문제 · **끝난 구독**이 "Your organization has disabled Claude subscription access"로 보고되거나 `/model`에 **"OAuth authentication is currently not allowed"** 원문 오류로 나오던 문제 · 일부 구독 로그인이 **"Claude API"** 로 표시되고, 본인 계정의 지출 한도·사용 크레딧 설정을 **조직 탓으로 돌리는** 메시지가 나오던 문제 · 좁은 터미널에서 `claude setup-token`이 토큰을 **줄바꿈과 함께 출력**해 복사한 토큰으로 로그인이 안 되던 문제 |
| **플러그인·스킬·커넥터** | 5 | 다른 세션이 로그인을 갱신한 뒤 **claude.ai에서 동기화한 스킬이 "Unknown skill"** 로 실패하고, **두 계정·조직에 로그인한 PC에서 동기화 플러그인이 사라지던** 문제 · claude.ai에서 다시 로그인했는데도 새 세션에서 **커넥터가 인증 필요로 표시**되던 문제 · **캐시되지 않은 서버 관리 설정**으로 켠 플러그인이 VS Code·데스크톱 앱에서 **MCP 서버·스킬·에이전트 없이 로드**되던 문제 · `/reload-plugins`가 **실패했던 플러그인 로컬 MCP 서버를 재시작하지 못하고**, 플러그인 입력 필드에서 **마우스 클릭이 커서를 옮기지 못하던** 문제(#116701) · 새 메시지가 끊었을 때 Claude가 **커넥터 동작(예: 메일 발송)을 반복**하던 문제 |
| **Remote Control·클라우드** | 2 | `/remote-control` 대화상자가 열려 있는 동안 **Remote Control 메시지에 답하지 않던** 문제, Claude가 하위 폴더로 옮긴 뒤 **답의 파일 링크가 Remote Control에서 열리지 않던** 문제 · **Stop을 누른 직후** 대기 중이던 알림 때문에 클라우드 세션이 **스스로 턴을 시작**하던 문제(이제 다음 턴 뒤에 읽음) |
| **루프·goal·플랜 모드** | 5 | Claude가 스스로 잡은 **깨우기가 아무도 시작하지 않은 `/loop`처럼 실행**되던 문제 · `/goal`이 "or stop after 20 turns" 같은 **턴 한도를 넘기거나 못 미치고 멈추던** 문제 · 플랜을 파일에 저장하지 않았을 때 **플랜 모드가 빈 플랜 승인을 요구**하고, 승인 프롬프트에 붙여넣은 그림을 잃던 문제 · **"clear context"로 승인한 플랜**이 작업 디렉터리·모델·도구·에이전트·스킬을 Claude에게 알리지 않고 시작하던 문제 · `/goal`·`!` 명령·MCP 프롬프트 뒤의 **첫 턴이 플랜 모드 지침 없이** 시작하던 문제 |
| **터미널·표시** | 4 | 클래식 렌더러에서 `/compact`·자동 압축이 **화면의 메시지를 지우던** 문제(이제 스크린 리더 모드를 제외하고 scrollback에 남음) · macOS·Linux 전체화면에서 파일 편집 뒤 또는 스크롤했다 돌아오면 **스피너·경과 시간이 멈추던** 문제 · 악센트 문자·일본어·중국어·**한국어**·키릴 문자로 명령·스킬 이름을 칠 때 **`/` 메뉴가 닫히던** 문제 · 일부 이모지 뒤 **글자가 빠지고**, tmux 3.7에서 백그라운드 세션이 사소한 변경마다 **화면 전체를 다시 그리던** 문제 |
| **훅** | 1 | 관리 설정의 `PreToolUse` 훅이 **도구에 없는 필드를 포함한 `updatedInput`** 을 반환하면 내장 도구 호출이 거부되던 문제 |
| **설정·관리** | 1 | **캐시 없이 시작한 세션**에서 서버 관리 `autoCompactWindow`가 무시되던 문제(이제 실행 중인 세션도 관리 창 변경을 따름) |
| **메모리** | 1 | `CLAUDE_CODE_DISABLE_AUTO_MEMORY`나 `--safe-mode`로 **auto-memory를 끄고 재개한 대화에서도 Claude가 계속 메모리를 저장**하던 문제 |
| **Windows** | 4 | 백신·백업·동기화 프로그램이 트랜스크립트 파일을 잠깐 잠글 때 **대화 기록이 메시지를 잃던** 문제 · Monitor·`npm run`을 멈춘 뒤에도 **`tail`·`grep`·개발 서버 같은 프로그램이 계속 실행**되던 문제 · 작업 디렉터리 아래 폴더를 `src/*.ts` 같은 패턴으로 검색할 때 **Glob·Grep이 아무것도 찾지 못하던** 문제 · 백그라운드 세션을 연 뒤 **창 크기를 바꿀 때까지 줄마다 한 열씩 더 왼쪽으로 밀리던** 문제 |
| **[VS Code]** | 8 | 방향 표시 문자(히브리어·아랍어 등)가 든 제안 편집을 고친 뒤 **"string not found"** 가 나던 문제(2.1.349 회귀) · 다른 세션에서 다른 모드를 고른 뒤 **다시 불러오거나 다시 열면 세션이 Manual 모드를 벗어나던** 문제 · 마지막 제안 편집 탭(Search에서 연 탭 등)에 **입력한 코드가 저장 시 유실**되던 문제(이제 그 탭은 읽기 전용) · Claude Code 터미널 탭을 눌렀다가 diff 탭을 닫고 Save를 고르면 **제안 편집이 거부되고 내 변경이 유실**되던 문제 · Claude Code 시작 중 창을 다시 불러오면 **일부 프롬프트가 유실**되고 **"stopped responding" 안내가 보내지 않은 글을 가리던** 문제 · **사용량 한도에서 멈춘 채팅**이 창을 다시 불러온 뒤 스스로 턴을 시작하던 문제 · 다른 확장이 설치돼 있을 때 **"toUpperCase is not a function"** 으로 채팅이 시작되지 않던 문제(#116393) · 원격 창을 최소화한 뒤 **거짓 "Diffs didn't load" 경고**와 툴 호출의 거짓 플러그인 경고가 나오던 문제 |
| **[Claude Code on the web]** | 4 | **유휴 상태에서 멈춘 클라우드 세션**에서 메시지 편집·Rewind·사이드 채팅이 자주 실패하던 문제(이제 보통 세션을 다시 시작) · **첫 클론이 끊겼을 때 저장소가 빠진 채 시작**하던 클라우드 세션(이제 보통 다시 클론) · 클라우드 세션 페이지를 다시 불러오면 **입력을 묻는 MCP 서버 양식이 사라지거나**, 대기 중에 세션을 열면 **양식이 안 보이던** 문제 · Claude가 백그라운드로 시작한 빌드·테스트를 기다리는 동안 **사이드바에서 멈춘 것처럼 보이던** 문제 |
| **[Code Review]** | 1 | **PR이 열렸다는 알림을 Claude가 받지 못해** 일부 새 PR이 리뷰를 받지 못하던 문제(이제 라벨·리뷰어 지정·수정이 곧바로 리뷰를 시작할 수 있음) |

> 영역 구분과 건수는 원문 73개 항목을 하나씩 읽고 이 문서에서 분류한 것입니다. 원문은 영역 제목 없이 한 목록으로 나열하며, **합계는 73건**입니다. **회귀(regression) 표시가 붙은 항목은 5건**(2.1.349 3건 · 2.1.348 1건 · 2.1.333 1건)입니다.

---

## 6. 문서 목록(llms.txt) 변경 — Self-hosted Agent Proxy 8개 문서 신설

| 위치 | 이전 | 이후 |
|---|---|---|
| `pr-steward-troubleshooting` 설명 | "Fix a PR Steward that didn't start, stopped, or paused on a GitHub pull request, and resolve the messages that **an Owner** sees while setting it up" | "…and resolve the messages that **you** see while setting it up" |

**새 섹션 `##### Self-hosted Agent Proxy` — 문서 8개** (`##### Self-hosted environments` 섹션 뒤, `#### Model and responses` 앞)

| # | 문서 제목 | URL | 문서 목록 설명(원문) |
|---|---|---|---|
| 1 | **Self-hosted Agent Proxy** | https://code.claude.com/docs/en/self-hosted-agent-proxy.md | Understand the self-hosted Agent Proxy for self-hosted sessions: how requests flow through it, where credentials come from, and its main limits. |
| 2 | **Set up the self-hosted Agent Proxy** | https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md | Set up a self-hosted Agent Proxy on a Linux VM, place its key, and point your self-hosted runners at it. |
| 3 | **Deploy the self-hosted Agent Proxy to production** | https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md | Check how runners register through the self-hosted Agent Proxy, plan for open paths and GitHub limits, and run the proxy in a Kubernetes pod. |
| 4 | **Credentials for the self-hosted Agent Proxy** | https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md | Keep credential values on the self-hosted Agent Proxy's side with secret references, and give the proxy its own AWS or Google Cloud identity. |
| 5 | **Request hooks and redaction for the self-hosted Agent Proxy** | https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md | Write a request hook for the self-hosted Agent Proxy, redact header and query values in the proxy's checks, or strip headers from requests. |
| 6 | **What the self-hosted Agent Proxy sends to Anthropic** | https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md | See what a self-hosted Agent Proxy sends to Anthropic: request checks, API calls, and relayed GitHub traffic, and how to keep values out. |
| 7 | **Update and troubleshoot the self-hosted Agent Proxy** | https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md | Update or roll back the self-hosted Agent Proxy, respond to a leaked key or exposed machine, and look up the errors the proxy shows. |
| 8 | **Self-hosted Agent Proxy reference** | https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md | Reference for the self-hosted Agent Proxy: settings, files, service setup, ports, and network. |

**확인한 상세 — Self-hosted Agent Proxy란** (문서 8개를 12/19 조회해 요약)

| 항목 | 내용 |
|---|---|
| 한 문장 | **고객 네트워크 안에서** self-hosted 환경의 Claude Code 세션과 세션이 호출하는 서비스 사이에 두는 **직접 운영하는 프록시.** self-hosted 러너의 세션이 claude.ai의 **Claude Tag 접근 번들(connectors·allowed domains 같은 접근 묶음)** 을 쓸 수 있게 합니다. |
| 상태·전제 | **공개 베타(public beta).** **Claude Tag가 설정돼 있어야** 하고, **HIPAA·CMEK·FERPA 같은 제한된 컴플라이언스 설정**이 있는 조직은 쓸 수 없습니다(ZDR·BAA·CMEK 계약이 이 프록시를 보장하지 않음). self-hosted 환경의 가용성 제한도 적용됩니다. **Anthropic이 운영하는 환경용 Agent Proxy와는 별개**입니다. |
| 동작 방식 | self-hosted 환경의 **러너·세션에 더해 네 번째 구성요소**로, **러너와 별도인 머신(고객 네트워크 안의 별도 Linux VM 또는 Kubernetes 파드)** 에 둡니다. 기본적으로 러너는 프록시를 통해 등록·폴링하고, 세션 요청(Anthropic API 포함)은 프록시로 갑니다. 프록시는 **① 자체 가로채기 CA로 요청 복호화 → ② (설치했다면) 요청 훅이 차단·응답 가능 → ③ Anthropic에 요청 설명을 보내 판단 요청 → ④ 허용되면 그 호스트용 자격 증명을 붙여 포워드**합니다. 세션은 자사 서비스의 자격 증명 없이 내부 API를 쓰게 됩니다. |
| 자격 증명 출처 | ① 프록시의 **시크릿 파일(YAML)** + claude.ai의 **시크릿 레퍼런스**, ② 프록시의 **자체 클라우드 신원**(AWS·Google Cloud), ③ 조직 설정(**Claude Tag 번들**)의 저장 자격 증명. GitHub에는 **관리 권한이 없는** 토큰을 씁니다. **`api.anthropic.com`은 번들의 허용 도메인·자격 증명에서 빼야** 합니다(와일드카드 `*.anthropic.com` 포함 — 넣으면 401 반복). |
| 주요 제한 | 프록시를 통한 **SSH git과 GitHub GraphQL은 동작하지 않음**, Anthropic API 외 호스트로의 **WebSocket 불가**, **gRPC 불가**(클라이언트 라이브러리의 REST 전송 사용; 텔레메트리는 `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`), API 트레이싱이 프록시 뒤 세션의 모델 호출을 놓칠 수 있음, **`HTTPS_PROXY` 무시**(프록시 머신은 대상 호스트·Anthropic API로 직접 경로 필요), IPv6 전용 네트워크에서 NAT64 너머 IPv4 호스트 접속 불가, 컨텍스트 없이 다른 환경에서 세션을 시작하는 도구 호출은 Anthropic이 거부. |
| 설정·포트 | 프록시는 **환경 변수**로 설정합니다. 주요 값: `SELF_HOSTED_AGENT_PROXY_KEY_FILE`(기본 `/etc/agent-proxy/agent-proxy-key`) · `SELF_HOSTED_AGENT_PROXY_CA_FILE`(필수) · `SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR`(기본 `:8080`) · `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR`(기본 `:8081`) · `SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE`/`..._TLS_KEY_FILE`(리스너 TLS) · `SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT` · `SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` · `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` · `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS`/`..._REDACT_HEADERS`/`..._REDACT_QUERY_KEYS` · `SELF_HOSTED_AGENT_PROXY_EXTRA_ALLOWED_ORG_IDS` · `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS`. 헬스 리스너는 `GET /healthz`(200), `GET /readyz`(Anthropic이 하트비트를 받아들이면 200). **셋업 예시의 리스너 포트는 8443**, 헬스 포트는 8081입니다. 프록시가 멈춰 있으면 세션은 시작되지 않습니다(러너가 `SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1`을 두지 않는 한). |
| Anthropic에 보내는 것 | 매 요청 전 **체크**에 메서드·스킴·호스트·포트·경로·content length·임의 request ID·프록시가 지원하는 기능, **지우지 않은 모든 헤더 값과 쿼리 문자열**(Authorization 외 헤더의 쿠키·API 키 포함), 지운 헤더의 **이름**, 세션 자격 증명을 보냅니다. **현재 체크에는 요청·응답 본문이 들어가지 않습니다**(GitHub 트래픽은 예외). `STRIP`·`REDACT` 설정으로 값을 가리거나 뺄 수 있습니다. |
| 설정 준비물 | 조직 전체 관리 권한(프록시 키 발급: **Organization settings > Cloud environments**), **self-hosted 환경**, **Claude Tag** 설정, 러너와 별도인 **Linux VM(x86-64 또는 64비트 Arm)**, 프록시 주소·포트, 러너 주소 범위 등. 설정 순서는 **VM 준비 → 키 배치 → 러너를 프록시로 연결 → 러너 송신(egress) 규칙 적용 → 동작 확인**. |

---

## 7. 실무 체크포인트

- **프록시 경로 변경을 미리 맞춰 둡니다.** 커스텀 인증서·TLS 설정이 있는 Pro·Max·Ultra 세션은 이제 일부 모델 요청이 **`/v1/messages/` 아래 경로**로 가고, **2027-01-05 이후에는 프록시·커스텀 CA 뒤의 모든 유료 구독**으로 확대됩니다. 업무 프록시·게이트웨이 규칙이 **정확히 `/v1/messages`가 아니라 `/v1/messages` 프리픽스로 매칭**되는지 확인합니다.
- **MCP 도구 권한을 파라미터 단위로 좁힐 수 있습니다.** 설정 파일에서 `mcp__github__create_pull_request(repo:acme*)`처럼 **도구+파라미터 한 개**를 지정한 deny·ask 규칙을 씁니다. 단, 12/19 조회 시 `permissions` 문서에는 "설정 파일에서 괄호 있는 `mcp__` 규칙은 건너뛴다"는 이전 설명이 남아 있으니, **설치 버전에서 먼저 시험**합니다.
- **스택 브랜치 리뷰는 `--stack`으로 한 번에.** `--comment`를 붙이면 각 결과가 **자기 브랜치의 PR**에 들어가므로, 스택 PR을 여러 개 올리는 팀은 PR별 리뷰 코멘트가 어느 브랜치에 붙는지 확인합니다.
- **`/code-review` 기본 출력이 더 엄격해졌습니다.** `claude -p`·VS Code에서 Opus 5.5·Fable(최대 effort 미만)의 `/code-review`는 놓친 버그를 찾고 nit를 숨깁니다. CI에서 nit·기존 버그까지 보려면 `--include-nits`·`--include-pre-existing`를 명시합니다.
- **auto mode의 재귀 삭제 차단은 ask 규칙보다 우선합니다.** 안전 검사에 걸린 재귀 삭제는 ask 규칙이 있어도 먼저 막힙니다. 허용하면 그때 규칙 프롬프트가 열리므로, 자동화가 `rm -rf`를 호출하는 흐름을 점검합니다.
- **`pluginRedirects`로 플러그인 사본을 중앙 배포합니다.** 조직 관리 마켓플레이스의 검증된 사본으로 사용자를 옮겨도 **켜 둔 상태와 비밀 아닌 옵션**은 유지됩니다. (12/19 조회한 `settings-reference`에는 아직 키 설명이 없어 체인지로그 문장 기준입니다.)
- **macOS 샌드박스에서 로컬 서비스를 쓸 때는 포트를 좁힙니다.** 새 `sandbox.network.allowLocalPorts`는 **특정 localhost 포트**만 허용합니다. 기존 `sandbox.network.allowLocalBinding`(모든 localhost 포트 + 듣기 허용)은 범위가 넓으니 용도에 맞게 고릅니다. 둘 다 macOS 전용입니다(Linux·WSL2는 샌드박스 명령마다 별도 루프백을 가짐).
- **self-hosted runner는 파괴적 변경 2건을 먼저 반영합니다.** 로그 알림 문구(`NOT delivered`·`never acked`의 `WARNING`)와 `EnterWorktree`의 서브모듈·외부 저장소 거부(`cd` 또는 `--add-dir <path>`)입니다.
- **새 Self-hosted Agent Proxy는 "공개 베타 + Claude Tag 필수"입니다.** HIPAA·CMEK·FERPA가 있는 조직은 지금 쓸 수 없고, ZDR·BAA 계약도 이 프록시를 보장하지 않습니다. 셀프 호스팅 세션에서 사내 API 자격 증명을 세션에 주지 않으려는 팀이 검토할 만하며, 시작 전에 **제한 목록**(SSH git·GitHub GraphQL·WebSocket·gRPC·`HTTPS_PROXY`)과 **Anthropic에 넘어가는 체크 데이터**를 확인합니다.
- **`CLAUDE_CODE_ENABLE_XAA`를 쓰던 스크립트를 정리합니다.** `claude mcp xaa`·`--xaa`·`oauth.xaa`·`xaaIdp`가 제거되었고 `/mcp`의 일반 OAuth로 돌아갑니다.
- **MCP 이벤트 구독이 Remote Control·VS Code·Desktop에서도 30분에 끊기지 않습니다.** 직전 버전에서 Remote Control 때문에 구독이 30분 뒤 끝나던 운용은 이제 그 제약이 없어졌습니다.
- **2.1.349 회귀 3건을 포함한 회귀 5건이 해소됩니다.** Claude in Chrome의 페이지 덮어쓰기, 홈 하위 저장소에서 `git` 명령이 매번 묻기, VS Code 방향 표시 문자 오류(이상 2.1.349), `CLAUDE_CODE_SHELL` 래퍼의 `builtin: not found`(2.1.348), 셸 변수 설정 명령의 잦은 권한 질문(2.1.333). 해당 버전을 쓰면 **2.1.352 이상으로 올립니다.**
- **같은 PC에서 Claude Desktop과 터미널·VS Code를 함께 쓰면 계정 덮어쓰기 수정이 중요합니다.** Claude Desktop이 `~/.claude.json`의 로그인 계정을 덮어써 다른 계정·조직으로 바뀌던 문제가 고쳐졌습니다.
- **한글 입력 관련 수정이 들어 있습니다.** 명령·스킬 이름에 한글(일본어·중국어·키릴·악센트 문자 포함)을 칠 때 `/` 메뉴가 닫히던 문제가 해소됩니다.
- **Windows 사용자는 Grep·Glob 속도 개선과 Windows 버그픽스 4건을 확인합니다.** 띄운 뒤 계속 실행되던 `tail`·`grep`·개발 서버, 백그라운드 세션의 열 밀림, 온라인 전용 파일 폴더의 Grep 문제 등입니다. (속도 개선을 끄려면 `rg`를 `PATH`에 두고 `USE_BUILTIN_RIPGREP=0`.)
- **Artifact 게시 한도가 32 MiB로 올랐습니다.** 23~32 MiB 파일을 올리던 워크플로가 이제 통과합니다.

---

## 8. 원문 링크

- 체인지로그(2.1.352): https://code.claude.com/docs/en/changelog.md · GitHub 원본: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt
- Self-hosted Agent Proxy: https://code.claude.com/docs/en/self-hosted-agent-proxy.md · 설정: https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md · 배포: https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md · 자격 증명: https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md · 요청 훅·가림: https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md · Anthropic으로 보내는 데이터: https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md · 업데이트·문제 해결: https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md · 레퍼런스: https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md
- Self-hosted environments: https://code.claude.com/docs/en/self-hosted-environments.md
- `/code-review`(로컬 리뷰): https://code.claude.com/docs/en/code-review-local.md · Code Review: https://code.claude.com/docs/en/code-review.md
- 권한 규칙: https://code.claude.com/docs/en/permissions.md
- 설정 레퍼런스(`sandbox.network.*`): https://code.claude.com/docs/en/settings-reference.md
- fast mode: https://code.claude.com/docs/en/fast-mode.md
- 환경 변수: https://code.claude.com/docs/en/env-vars.md · 모니터링(OpenTelemetry): https://code.claude.com/docs/en/monitoring-usage.md
- VS Code 확장: https://code.claude.com/docs/en/vs-code-guide.md
- 직전 정리: `일반자료/2026/12/18/Claude_Code_공식문서_업데이트_2026-12-18.md` (Claude Code v2.1.349·2.1.350·2.1.351 릴리스 · 문서 목록 설명 1건 정리)
