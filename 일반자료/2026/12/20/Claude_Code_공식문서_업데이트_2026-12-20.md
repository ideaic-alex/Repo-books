# Claude Code 공식문서 업데이트 — 2026-12-20 · Claude Code v2.1.353 릴리스(Added 14·Changed 25·개선 8·버그픽스 90) · 다국어 문서 인덱스 11종 230→238페이지

### 앤트로픽 〈Claude Code 체인지로그 · 공식문서 목록(llms.txt)〉 2026-12-20 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **체인지로그에 v2.1.353(2026-12-18) 릴리스 1건**이 통째로 올라오고, **문서 목록(llms.txt)의 다국어 인덱스 11종 표시 페이지 수가 230→238로 갱신**되었습니다. 2.1.353은 **Added 14건 · Changed 25건(파괴적 변경 1건 — self-hosted runner) · 개선 8건 · 버그픽스 90건**이며, 실무에서 먼저 볼 것은 **① MCP 서버가 제공하는 스킬(`<server>:<skill>`) 정식 출시(GA)**, **② `ANTHROPIC_AUTH_TOKEN`+커스텀 `ANTHROPIC_BASE_URL` 요청의 `x-api-key` 동작 변경(프록시 401이면 키·`apiKeyHelper`·커스텀 헤더 설정)**, **③ macOS 샌드박스가 `sandbox: false` 관리 설정 때문에 모든 사이트를 막던 2.1.352 회귀 수정**, **④ auto mode가 설정의 차단 규칙(`permissions.deny`·`autoMode.soft_deny`·`autoMode.hard_deny`)을 Claude에게 보여 주도록 변경**, **⑤ Opus 4.1 퇴역 경고(Bedrock 2027-01-08 퇴역·Vertex 2026-09-14 퇴역)**, **⑥ self-hosted runner의 Claude Tag 구성 지원(공개 베타, Linux)과 `--hide-token-from-sandbox`**, **⑦ `claude -p --output-format json`의 `earlier_results` 추가**, **⑧ 2027-01-06부터 네이티브 설치는 채널이 2.1.353 이전으로 되돌아가도 버전을 유지**입니다. 새 문서·삭제된 문서는 없고, 남은 diff는 다국어 인덱스 페이지 수 표기뿐입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | ① Claude Code changelog ② Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/llms.txt |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-20 09:07 KST 조회 (감지 2026-12-20 00:05 UTC) |
| 원문 분량(체인지로그) | **1,731,730바이트 · 17,105줄 · SHA-256 `e0a8e3b8cd8630f891609270c95b843722ad1e3c996f36be43cd2f5d1ae45d22`** |
| 직전 비교 기준(체인지로그) | 2026-12-19 스냅샷 — **1,710,878바이트 · 16,952줄 · SHA-256 `58ffdbdc9870f953fce3740f766d2c042622c75e2ea292e3d6944034f86a9613`** |
| 원문 분량(문서 목록) | **57,472바이트 · 467줄 · SHA-256 `e6ef5a487bd5ec0fd75522f47dce7d3cd81a278a28452660a8086ca0a5278801`** |
| 직전 비교 기준(문서 목록) | 2026-12-19 스냅샷 — **57,472바이트 · 467줄 · SHA-256 `f7a9ac959df3e86f0b27ce0f7c256931124d11742e5f97124350787d9f33c428`** |
| diff(체인지로그) | **+20,852바이트 · +153줄, 삭제 0줄.** 문서 최상단에 **`**2.1.353**` 블록 1개**(December 18, 2026)가 추가되고 나머지는 그대로 |
| diff(문서 목록) | **11줄 교체(추가·삭제 0줄).** `## Indexes` 아래 다국어 인덱스 11종의 `(230 pages)`가 `(238 pages)`로 바뀜(영문 본문 목록 238개와 동일하게 맞춰짐) |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 체크포인트"** 로 구분해 적었습니다. 링크 문서에서 확인한 내용은 **"확인한 상세"** 로 표시했습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① v2.1.353 릴리스(12/18)** | **Added 14 · Changed 25(파괴적 1) · 개선 8 · 버그픽스 90.** 2.1.352(12/17) 다음 날 나온 **MCP 스킬 정식 출시 + UI·샌드박스 정리 + 회귀 수정 릴리스**입니다. | Claude Code 사용자 전체 |
| **② Skills from MCP servers GA** | **MCP 서버가 제공하는 스킬이 정식 출시(generally available)** 되었습니다. 스킬 이름은 **`<server>:<skill>`**(예: `/docs:pdf report.pdf`). | MCP 서버·커넥터로 스킬을 배포·사용하는 팀 |
| **③ `x-api-key` 동작 변경** | **`ANTHROPIC_AUTH_TOKEN`과 커스텀 `ANTHROPIC_BASE_URL`** 을 함께 쓰는 요청에서는 **`ANTHROPIC_API_KEY`·`apiKeyHelper`·커스텀 헤더**만 `x-api-key`를 설정합니다. **프록시가 401을 내면 이 중 하나를 설정**합니다. | 커스텀 게이트웨이·프록시로 Claude Code를 쓰는 팀 |
| **④ macOS 샌드박스 회귀 수정(2.1.352)** | **관리 설정의 `sandbox` 값이 잘못돼(예: `false`) 샌드박스가 켜지고 macOS에서 모든 사이트가 차단되던 2.1.352 회귀**가 수정되었습니다. | macOS에서 관리 설정·샌드박스를 쓰는 사용자 |
| **⑤ auto mode에 차단 규칙 노출** | auto mode가 설정의 **차단 규칙(`permissions.deny`·`autoMode.soft_deny`·`autoMode.hard_deny`)** 을 **모든 공급자에서 Claude에게 보여** 차단 규칙에 덜 부딪히도록 바뀌었습니다. | auto mode 사용자·관리자 |
| **⑥ Opus 4.1 퇴역 경고** | **Claude Opus 4.1 퇴역 경고**가 추가되었습니다. **Bedrock에서는 2027-01-08 퇴역**, **Vertex에서는 2026-09-14 퇴역**되었습니다. `/model`로 모델을 바꿉니다. | Opus 4.1 ID(`claude-opus-4-1` 등)를 쓰는 사용자 |
| **⑦ self-hosted runner — Claude Tag 구성** | self-hosted 환경에서 **Claude Tag 구성을 `claude self-hosted-agent-proxy`로 지원**(공개 베타, Linux)합니다. **`--hide-token-from-sandbox`**(Windows 제외)로 Bash 샌드박스 명령에 세션 토큰 대체값을 줍니다. | self-hosted runner 운영자 |
| **⑧ `claude -p` JSON `earlier_results`** | `claude -p --output-format json`에 **이전 턴의 답(`earlier_results`)** 이 추가됩니다(백그라운드 작업이 다음 턴을 시작할 때). | headless·SDK 자동화 |
| **⑨ 네이티브 설치 버전 고정(2027-01-06부터)** | **2027-01-06부터 네이티브 설치는 릴리스 채널이 2.1.353 이전 버전으로 되돌아가도 현재 버전을 유지**합니다. 특정 버전 설치는 `claude install <version>`. | 네이티브 설치 사용자 |
| **⑩ MCP 로그인 확인 절차** | Claude가 주는 **MCP 로그인 링크**는 브라우저에서 끝난 뒤 **Claude Code가 확인을 묻고 기본 선택이 "No"** 입니다. 물을 수 없는 세션은 `/mcp`로 보내집니다. | MCP OAuth 로그인 사용자 |
| **⑪ 파괴적 변경 1건(self-hosted runner)** | 작업 공간을 신뢰하지 않은 상태의 **git 읽기**가 **split index에서 실패**(`git update-index --no-split-index`로 해제)하고, **서브모듈 검색을 거부**합니다. | **self-hosted runner 운영자** |
| **⑫ 문서 목록(llms.txt)** | 새 문서·삭제 없음. **다국어 인덱스 11종의 페이지 수 표기가 230→238**로 갱신되었습니다. | 문서 목록으로 Claude Code 문서를 탐색하는 도구 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **커스텀 `ANTHROPIC_BASE_URL` 게이트웨이·프록시로 `ANTHROPIC_AUTH_TOKEN`을 쓰는 팀** | 요청의 **`x-api-key`가 더 이상 자동으로 붙지 않습니다.** 프록시가 401을 내면 **`ANTHROPIC_API_KEY`·`apiKeyHelper`·커스텀 헤더** 중 하나로 `x-api-key`를 설정합니다. |
| **macOS에서 관리 설정으로 샌드박스를 쓰는 사용자** | 2.1.352에서 **잘못된 관리 `sandbox` 값(예: `false`)이 샌드박스를 켜고 모든 사이트를 차단**하던 회귀가 있었습니다. **2.1.353 이상으로 올립니다.** |
| **Opus 4.1 모델 ID를 지정해 쓰는 팀** | **Bedrock 2027-01-08 퇴역, Vertex 2026-09-14 퇴역**입니다. 경고가 나오면 **`/model`로 다른 모델**로 바꿉니다. |
| **self-hosted runner 운영자** | ① 작업 공간을 신뢰하지 않은 git 읽기가 **split index에서 실패**하고 **서브모듈 검색을 거부**합니다(파괴적). `git update-index --no-split-index`로 해제하거나 신뢰 설정을 갖춥니다. ② **Claude Tag 구성**(`claude self-hosted-agent-proxy`, 공개 베타, Linux)과 **`--hide-token-from-sandbox`**(Windows 제외)를 검토합니다. ③ 2.1.352 회귀(게이트웨이 403 시 auto mode 세션이 구모델로 이동)가 해소됩니다. |
| **MCP 서버의 스킬을 쓰는 팀** | **MCP 스킬이 정식 출시**되었습니다. 팀·엔터프라이즈 `/login`은 조직에서 켜기 전까지 꺼져 있고 **2027-01-21에는 기본 켜짐**이 됩니다(끄는 방법은 `mcp` 문서). 스킬 이름은 **`<server>:<skill>`**, 권한 규칙은 **`Skill(mcp__<서버>__*)`** 형식입니다. |
| **MCP 로그인을 링크로 하던 사용자** | 브라우저 로그인 뒤 **Claude Code가 확인을 묻고 기본값이 "No"** 입니다. 이제 링크만 클릭하면 끝나지 않으니 **터미널의 확인 프롬프트**를 봅니다. 물을 수 없는 세션은 `/mcp`. |
| **네이티브 설치 사용자** | **2027-01-06부터** 채널이 2.1.353 이전으로 되돌아가도 **설치가 그 버전에 머뭅니다.** 이전 버전을 강제로 설치하려면 `claude install <version>`. |
| **2.1.352를 쓰는 사용자(특히 macOS 샌드박스·VSCode)** | **2.1.352 회귀 2건**(관리 `sandbox: false`로 사이트 전면 차단, self-hosted runner auto mode 구모델 이동)과 **2.1.348 회귀 3건**(서브에이전트 빈 폴더 시작, `--teleport` 브랜치 전환, Windows 느린 git 저장소 파일 이동) · **2.1.337 회귀 1건**(VSCode Opus 4.8 이전 모델 편집 반복)이 해소됩니다. **2.1.353 이상으로 올립니다.** |
| **MCP 서버를 쓰는 사용자** | **MCP 호출 실패("transport dropped mid-call"·"connection closed")**, 재시작 뒤 **HTTP MCP 재연결 실패("Invalid session ID")**, 도구 목록 변경 누락, Stop으로 MCP 호출이 끝나지 않던 문제, 중복 실행 등 **MCP 버그픽스 6건**이 들어 있습니다. |
| **플러그인을 쓰는 팀** | **플러그인 `pluginRedirects` 이동 전 삭제**, Git LFS 환경 설치 실패, `/plugin` 뒤 Enter 연타로 잘못 설치, `claude plugin validate --strict` 통과 오류 등 **플러그인 버그픽스 5건**(+ Mods 2건)이 수정되었습니다. |
| **한국어·CJK 입력 사용자** | **`http://localhost:3000` 뒤에 한·중·일 문자가 오면 링크가 깨지던 문제**, Claude Desktop에서 비영어 텍스트를 `pbcopy`로 복사할 때 깨지던 문제, **vim 모드가 라틴 단어와 인접 한·중·일 문자를 한 단어로 보던 문제**가 고쳐졌습니다. |
| **의존성 `-prune`과 `-delete`를 함께 쓰는 `find`** | Bash 도구의 `find` 명령이 **prune된 폴더의 파일을 삭제**하던 문제(macOS·Linux)가 수정되었고, **그런 명령은 이제 거부**됩니다. |

---

## 1. 이번 변경 개요

- **감지 방식**: 체인지로그·문서 목록 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교.
- **변경 성격**: **① 체인지로그 릴리스 1건 추가(v2.1.353, 2026-12-18)**, **② 문서 목록 다국어 인덱스 11종의 페이지 수 표기 갱신(230→238)**.
- **분량 변화**: 체인지로그 1,710,878 → **1,731,730바이트(+20,852)**, 16,952 → **17,105줄(+153)**. 문서 목록 57,472 → **57,472바이트(동일)**, 467 → **467줄(동일)**.
- **직전과의 관계**: 직전 정리(12/19)는 **2.1.352(12/17, Added 16·Changed 17·개선 6·버그픽스 73)** 와 llms.txt **Self-hosted Agent Proxy 문서 8개 신설**이었습니다. 이번 2.1.353은 그 다음 날 릴리스로 **2.1.352 회귀 2건을 포함한 회귀 6건**을 고치고, **MCP 스킬 GA·MCP 로그인 확인·`x-api-key` 동작·auto mode 차단 규칙 노출** 같은 정책·기능 변경을 담았습니다.
- **문서 목록**: 추가·삭제된 문서 없음. **`## Indexes` 아래 11개 언어 인덱스의 페이지 수만 230→238로 교체**(영문 목록 238개와 같은 수).

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| 체인지로그 최상단 | `**2.1.353**`(December 18, 2026, Added 14 · Changed 25 · 8 improvements · 90 bug fixes) 블록 **1개 삽입**(153줄) |
| 문서 목록 `## Indexes` | French·German·Italian·Japanese·Spanish·Korean·Simplified Chinese·Traditional Chinese·Russian·Indonesian·Brazilian Portuguese 11줄의 `(230 pages)` → `(238 pages)` |

---

## 2. 릴리스 2.1.353 (2026-12-18) — **Added 14건**

| # | 항목 | 내용 |
|---|---|---|
| 1 | **`earlier_results`(`claude -p --output-format json`)** | **백그라운드 작업이 다음 턴을 시작**할 때, JSON 출력에 **이전 턴들의 답**을 담는 `earlier_results`가 추가되었습니다. |
| 2 | **`ctrl+x d` — 막힌 사이트·명령 거부** | 샌드박스가 막은 사이트나 명령을 **거부하고 다음 프롬프트로** 넘어가는 단축키 `ctrl+x d`가 추가되었습니다. |
| 3 | **전체화면 이미지 썸네일(Ghostty·kitty)** | 전체화면 트랜스크립트에 **이미지 썸네일**이 표시됩니다(**제3자 공급자 제외**). 클릭하면 확대, 끄려면 `CLAUDE_CODE_IMAGE_THUMBNAILS=0`. |
| 4 | **전체화면 링툴팁** | 전체화면에서 링크에 **마우스를 올리면 주소를 보여 주는 툴팁**이 표시됩니다(**제3자 공급자 제외**). |
| 5 | **버튼·링크 손가락 포인터** | **Ghostty·kitty·foot** 전체화면에서 버튼·링크 위에 **손가락 포인터**가 표시됩니다(**제3자 공급자 제외**). |
| 6 | **Opus 4.1 퇴역 경고** | **Claude Opus 4.1 퇴역 경고**가 추가되었습니다. **Bedrock은 2027-01-08 퇴역**, **Vertex는 2026-09-14 퇴역**되었습니다. **`/model`로 전환**합니다. |
| 7 | **`claude doctor` — Claude in Chrome 섹션** | 조직 정책이 **Claude in Chrome을 비활성화**하면 `claude doctor`가 그 사실과 **정책 키 이름**을 보여 주는 섹션을 표시합니다. |
| 8 | **`claude doctor` — 샌드박스 설정 경고(macOS·Linux)** | ① 사용자 설정에 **Windows 스타일 샌드박스 경로**가 있으면 경고합니다. ② 관리 설정의 **`sandbox.enabled: false`** 가 사용자 자신의 샌드박스 설정을 끄고 있으면 경고합니다. |
| 9 | **Mods — `$.mcp.call`의 `{ asApp: true }`** | **앱 전용(`_meta.ui.visibility: ["app"]`) MCP 도구**(모델에는 숨겨진 도구)를 호출하는 `{ asApp: true }` 옵션이 추가되었습니다. |
| 10 | **[self-hosted runner] Claude Tag 구성** | `claude self-hosted-agent-proxy`를 통해 self-hosted 환경에서 **Claude Tag 구성**을 지원합니다(**공개 베타, Linux**). |
| 11 | **[self-hosted runner] `--hide-token-from-sandbox`** | Bash 샌드박스 명령에 **세션 토큰의 대체값(stand-in)** 을 주는 플래그입니다(**Windows 미지원**). |
| 12 | **[VS Code] `/plugin install` 단축 구문** | `/plugin install <plugin>@<marketplace>` 와 `/plugin install <plugin> --marketplace <source>` 가 해당 플러그인의 **설치 단계를 열어** 줍니다. |
| 13 | **[Claude Code on the web] `with-network-secrets`** | 클라우드 환경 **설정 스크립트**에서 명령 앞에 `with-network-secrets`를 붙여 **환경의 네트워크 시크릿**(예: 사내 레지스트리용)을 씁니다. |
| 14 | **[Code Review] 비용 CSV "Pull request" 선택** | Code Review 관리 설정의 비용 CSV에 **"Pull request"** 선택이 추가되었습니다. 선택한 기간에 리뷰한 **PR마다 한 행**으로 **리뷰 횟수와 비용**을 보여 줍니다. |

**확인한 상세 — Skills from MCP servers(정식 출시)** (`mcp`·`skills` 문서 12/20 조회)

| 항목 | 내용 |
|---|---|
| 한 문장 | **Skills over MCP**: MCP 서버가 도구와 함께 **스킬**을 제공합니다(claude.ai 커넥터, 직접 추가한 서버, 플러그인 서버 모두). 직접 만드는 서버는 **MCP의 Skills 확장**(`modelcontextprotocol.io/extensions/skills/overview`)을 구현합니다. |
| 이름·호출 | 스킬 이름은 **`<server>:<skill>`**(예: `docs` 서버의 `pdf`는 `/docs:pdf report.pdf`). 커넥터·플러그인 서버는 `claude_ai_Docs:pdf`, `plugin_my-plugin_docs:pdf`처럼 **접두사**가 붙습니다. 서버 이름의 공백·문장부호(- 제외)는 `_`로 바뀝니다. |
| 버전 요건 | MCP 스킬은 **Claude Code v2.1.331 이상**, claude.ai 커넥터 스킬은 **v2.1.347 이상**이 필요합니다. 모델은 **Fable 또는 Opus 4.8·Sonnet 5·Haiku 5.5 이상**이 필요합니다. |
| 승인·권한 규칙 | Manual·`acceptEdits` 모드에서는 프롬프트가 뜨고, 터미널에서 **Allow this version**을 고르면 스킬 파일이 바뀔 때까지 승인이 유지됩니다. auto mode에서는 분류기가 스킬을 읽지 않고 대부분의 프롬프트를 대신 판단합니다. 규칙은 **`Skill(mcp__docs__*)`**(서버 스킬 전체), **`Skill(docs:pdf)`**(개별 스킬) 형식이며 `deny`·`ask`·`allow`로 씁니다. `allow` 규칙은 사용자·관리 설정에서 직접 추가한 서버와 관리 서버에만 작동하고 **커넥터·`.mcp.json`·플러그인 서버에는 작동하지 않습니다.** |
| 로그인별 기본 상태 | Pro·Max·Ultra `/login`은 **켜짐**. Team·Enterprise `/login`은 조직이 켤 때까지 **꺼짐**(**2027-01-21 기본 켜짐** 예정). Bedrock 등 클라우드 공급자는 관리자가 켤 때까지 꺼짐. API 키·Console 로그인·장기 토큰은 커넥터를 제외한 서버 스킬이 켜집니다. |
| 지원 범위(제외) | `claude -p`·GitHub Actions·Agent SDK, Remote Control 서버 모드(Team·Enterprise 등), `claude --cloud`·Slack·예약 작업·claude.ai 프로젝트 스레드·self-hosted 환경의 클라우드 세션, 커스텀 `ANTHROPIC_BASE_URL`·`apiKeyHelper`·`ANTHROPIC_AUTH_TOKEN` 연결, HIPAA 조직, 일부 ZDR·CMEK 조직에서는 지원되지 않습니다. |
| 로컬 스킬과의 차이 | 서버가 내용을 주므로 **MCP 스킬에서는 `allowed-tools`·`hooks`·`model`·`effort`·`context` 등 frontmatter 필드, `!` 명령, `@` 파일 참조, `${CLAUDE_PROJECT_DIR}`·`${CLAUDE_SESSION_ID}` 치환이 무시**됩니다. 서버당 스킬 최대 100개, 스캔 대상 스킬은 16 MiB·512파일 한도입니다. |

---

## 3. Changed 25건 — **파괴적 변경 1건 포함**

### 3.1 파괴적 변경(breaking) 1건 — self-hosted runner

| # | 변경 | 무엇이 달라지나 | 조치 |
|---|---|---|---|
| B1 | **작업 공간을 신뢰하지 않은 git 읽기** | **split index** 저장소에서 git 읽기가 **실패**하고, **서브모듈 검색을 거부**합니다. | split index는 **`git update-index --no-split-index`** 로 해제합니다. 서브모듈을 읽어야 하면 작업 공간을 신뢰합니다. |

### 3.2 그 밖의 Changed 24건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **Skills from MCP servers GA** | **MCP 서버가 제공하는 스킬이 정식 출시(generally available)** 되었습니다. |
| 2 | **`x-api-key` 동작 변경** | **`ANTHROPIC_AUTH_TOKEN`과 커스텀 `ANTHROPIC_BASE_URL`** 요청에서는 **`ANTHROPIC_API_KEY`·`apiKeyHelper`·커스텀 헤더**만 `x-api-key`를 설정합니다. **프록시가 401을 내면 이 중 하나를 설정**합니다. |
| 3 | **auto mode가 차단 규칙을 봄** | auto mode가 설정의 **차단 규칙(`permissions.deny`·`autoMode.soft_deny`·`autoMode.hard_deny`)** 을 **모든 공급자에서** Claude에게 보여 차단 규칙에 덜 부딪히게 바뀌었습니다. |
| 4 | **MCP 로그인 확인 절차** | Claude가 주는 링크로 MCP 로그인을 마치면 Claude Code가 **확인을 묻고 기본 선택은 "No"** 입니다. 물을 수 없는 세션은 `/mcp`로 보내집니다. |
| 5 | **폴더 신뢰 대화상자 간소화** | 실행 시 폴더 신뢰 대화상자가 규칙·훅·설정 파일 목록 대신 **신뢰하는 폴더·저장소, 경고 1개, 문서 링크**만 보여 줍니다. |
| 6 | **샌드박스 차단 사이트 안내** | 차단된 호출 아래 **두 줄**로 짧게 표시되고, 허용한 사이트는 **초록색 줄**로 확인해 줍니다. |
| 7 | **샌드박스 "always allow" 해제** | 포그라운드 세션에서 **`/permissions`의 규칙을 지우면 그 사이트의 "always allow"가 재시작 없이** 끝납니다. |
| 8 | **`/background` 확인** | 실행 중인 샌드박스 명령이 **네트워크 접근을 잃게 될 경우** `/background`가 먼저 묻습니다. |
| 9 | **웹 페치 표시 단순화** | 웹 페치가 **하나의 도구 호출**로 표시됩니다(프롬프트 아래 서브에이전트 행과 "Message from @web-fetch" 줄 없음). |
| 10 | **Mac Reduce Motion 존중** | Mac의 **Reduce Motion 설정이 켜져 있으면 대부분의 애니메이션이 멈춥니다.** 다시 보려면 `/config`에서 "Reduce motion"을 끕니다. |
| 11 | **전체화면 대화상자 뒤 흐림** | `/model` 같은 대화상자가 열리면 전체화면에서 **트랜스크립트를 어둡게** 합니다(**제3자 공급자 제외**). 끄려면 `CLAUDE_CODE_DIM_BEHIND_DIALOGS=0`. |
| 12 | **보이지 않는 문자 표시** | 보이지 않는 문자가 **`U+` 코드로 표시**되고 **복사한 텍스트에도 포함**됩니다(**제3자 공급자 제외**). 끄려면 `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS=0`. |
| 13 | **데스크톱 알림 내용** | 대부분의 claude.ai 계정에서 데스크톱 알림이 **세션 이름과 Claude 답변의 시작 부분**을 보여 줍니다. 숨기려면 `/config`의 "Show previews in local notifications"를 끕니다. |
| 14 | **사용자 설정 우선순위** | 사용자 설정의 **`disableAllHooks`·`disableSkillShellExecution`·`"skipWebFetchPreflight": false`** 가 프로젝트 `.claude/settings.json`을 이깁니다(**`settings.local.json`은 이기지 못함**). |
| 15 | **`mcp_tool` 훅 실패 시 차단** | MCP 서버 연결·세션이 끊기면 `mcp_tool` 훅이 **그 훅이 지키는 동작을 막는 경우**가 있습니다. 통과시키려면 훅에 **`"onFailure": "continue"`**. |
| 16 | **게이트웨이 관리 설정 승인** | 게이트웨이 관리 설정이 **`sandbox.autoAllowBashIfSandboxed`를 켜면 승인을 묻습니다.** |
| 17 | **`claude plugin disable --all`** | **기본 켜짐인 내장 플러그인은 건드리지 않습니다.** 이전 실행에서 꺼졌으면 `claude plugin enable cc-plugin-<name>@builtin`. |
| 18 | **네이티브 설치 버전 고정(2027-01-06~)** | 릴리스 채널이 **2.1.353 이전 버전으로 되돌아가도 네이티브 설치는 설치된 버전을 유지**합니다. 특정 버전 설치는 `claude install <version>`. |
| 19 | **auto mode 첫 전환 안내 제거** | auto mode로 처음 전환할 때 터미널에 나오던 **긴 안내가 제거**되었습니다. |
| 20 | **[VS Code] 차단 사이트 질문 위치** | 샌드박스의 차단 사이트 질문이 메시지 상자 위 카드 대신 **차단된 명령 아래**에 짧은 답과 함께 표시됩니다. |
| 21 | **[VS Code] 탭·터미널 명령 도구** | 열린 탭 나열·최근 터미널 명령 읽기 도구가 **텔레메트리를 꺼도** 작동하고, 첫 번째는 **Bedrock·Vertex·Foundry에서도** 작동합니다. |
| 22 | **[VS Code] Anthropic Console 로그인** | "Anthropic Console" 로그인이 **대부분의 설정에서 더 이상 API 키를 만들지 않습니다.** 키 생성은 "Anthropic Console (API key)"를 고릅니다. |
| 23 | **[Claude Code on the web] DSA·DH 연결 폐기 예고** | **DSA나 원래 Diffie-Hellman만 지원하는 서버**로의 클라우드 세션 연결이 **2027-01-04 이후 종료**됩니다. 그때까지 서버를 갱신합니다. |
| 24 | **[Code Review] 컴파일러·타입체커 오류 탐색 중단** | Code Review가 **컴파일러·타입체커가 잡을 오류는 찾지 않게** 바뀌어, 코멘트가 **실행 시 드러나는 버그에 집중**합니다. |

---

## 4. 개선 8건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **Bash 권한 프롬프트(`rm -r`)** | 상대 경로로 **단독 실행**되는 `rm -r`(예: `rm -rf build`)은 **명령이 실행될 폴더**를 함께 보여 줍니다. |
| 2 | **auto mode 차단 뒤 프롬프트** | 차단된 명령에 대한 **Claude의 설명**을 보여 주고, **auto mode가 차단 이유를 준 경우에만** 뜹니다. |
| 3 | **워크플로(클라우드·Remote Control)** | 클라우드·Remote Control 세션의 워크플로가 **재시작 뒤 스스로 이어** 갑니다. 재개된 워크플로가 이미 끝난 에이전트를 **순서와 어긋나게 다시 실행하지 않습니다.** |
| 4 | **auto-compact(Bedrock·Vertex·Foundry·텔레메트리 꺼짐)** | **코드나 비영어 텍스트**가 있을 때 auto-compact가 너무 늦게 시작하지 않고, **압축 중 보낸 메시지를 Claude가 바로 읽습니다.** |
| 5 | **`claude --resume`(데스크톱 앱 세션)** | 데스크톱 앱이 Claude에게 남긴 메모가 **사용자 메시지처럼 보이지 않고 한 줄**로 표시됩니다. |
| 6 | **턴 중 CPU 사용량** | 턴 동안 CPU 사용량이 개선되었습니다(**권한 규칙이 많을 때 특히**). |
| 7 | **`/claude-api` 스킬** | **C#의 Managed Agents**, **Ruby·Rust의 배치·파일** 가이드가 추가되고, 코드가 **현재 Anthropic SDK와 내장 헬퍼**에 맞도록 개선되었습니다. |
| 8 | **[Claude Code on the web] 예약 작업 알림** | **실행이 시작됐다가 실패**한 경우에도 알림을 받습니다(사용량 한도 제외). 보통 한 번 알리고 **다시 성공할 때까지** 유지됩니다. |

---

## 5. 버그픽스 90건 — 영역별 정리

| 영역 | 건수 | 대표 수정 |
|---|---|---|
| **샌드박스** | 5 | **잘못된 관리 `sandbox` 값(예: `false`)이 샌드박스를 켜고 macOS 모든 사이트를 차단**하던 문제(2.1.352 회귀) · 샌드박스 명령이 **HTTPS 다운로드 끝부분을 잃던** 문제(서버가 먼저 연결을 닫는 Python `urllib` 패턴, #99650) · 대기 중인 명령·메시지·teammate 보고 뒤 **네트워크 프롬프트가 사라지던** 문제 · 샌드박스 프롬프트 중 차단 명령 클릭·창 크기 변경·백그라운드 세션 열기 시 **전체화면 충돌** · 차단된 네트워크 명령 출력에 **Claude용 지침이 표시되던** 문제(Claude 앱에서 중첩 서브에이전트 보고 대신 표시) |
| **권한·auto mode·훅** | 8 | 큐에 있는 도구 호출 **하나**를 거부했는데 Claude가 **모든 큐 호출을 거부했다고 듣던** 문제(데스크톱 앱·VS Code) · **Opus 5에서 안전 검사 실패로 auto mode가 일부 동작을 거부**하던 문제 · 설정이 내장 `WebSearch`·`WebFetch`를 막을 때 auto mode가 **MCP 웹 검색·페치 도구를 쓰지 않던** 문제 · auto mode로 전환해도 앞서 **줄 세워 둔 파일 읽기·검색이 승인을 묻던** 문제 · 훅이 도구 호출을 바꾼 뒤 **auto mode가 한 번 거부해 재전송**하게 하던 문제 · 권한 프롬프트가 **auto mode가 묻는 이유**(파일·Chrome·워크플로)를 표시하지 않던 문제 · `SubagentStop` 훅이 `SubagentHandback` 보고 서브에이전트를 막지 못하던 문제(`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`회, `last_assistant_message`에 보고) · Bash 명령이 프로젝트 밖 폴더에서 끝난 뒤 **`FileChanged` 훅이 매처 파일에 안 울리던** 문제 |
| **Bash·파일·검색·웹** | 12 | **`find`의 `-prune`+`-delete`가 prune 폴더 파일을 삭제**하던 문제(macOS·Linux, 이제 거부) · 작은 파일의 **저장된 편집을 덮어쓰던** 문제(@-mention 뒤, 읽는 중 저장한 Jupyter 노트북) · **`~/.bash_profile`이 `exec`로 다른 셸을 여는** 곳에서 Bash 명령이 안 돌던 문제(`module load`·`spack load`의 "command not found") · 데스크톱 앱 Code 탭의 모든 Bash 명령이 **느린 `~/.zprofile`을 기다리던** 문제 · 세션 폴더·`path`(네트워크·WSL 폴더)가 없을 때 **Grep·Glob이 "No files found"** 를 내던 문제 · 웹 검색이 허용·차단 사이트를 **URL이나 `*.example.com` 같은 선행 와일드카드**로 쓸 때 실패하던 문제 · WebFetch가 사이트가 연결을 거부해 **`http://`→HTTPS로 바꿨다는 사실을 알리지 않던** 문제(#100990) · 큰 저장소 인덱싱 중 `/clear` 뒤 또는 `.claude` 폴더 I/O 오류 시 **`@`가 파일을 못 찾던** 문제 · 커밋이 없는 git 저장소에서 **백그라운드 세션이 파일을 편집하지 못하던** 문제(첫 커밋까지 직접 편집) · 프롬프트가 파일 경로로 시작하면 **`ultrathink`가 무시되던** 문제 · `claude install`이 Ctrl+C를 무시하고 **성공으로 보고**하던 문제(종료 코드 130)·번들 ripgrep 실패를 `claude doctor`가 OK로 보고하던 문제 · **"bash output unavailable" 안내가 매 실패 읽기를 다른 Claude Code 프로세스 탓**으로 하던 문제(#89161) |
| **세션·resume·rewind·압축·백그라운드** | 13 | 시작 폴더 이름 변경·삭제 뒤 **서브에이전트가 빈 폴더에서 시작**하던 문제(2.1.348 회귀) · 외부에서 push 뒤 **`--teleport`가 클라우드 세션 브랜치로 전환을 거부**하던 문제(이제 세션의 마지막 커밋 사용, 2.1.348 회귀) · 체크포인트 없는 대화로 `/resume` 뒤 **`/rewind`가 이전 대화만 편집한 파일을 덮어쓰거나 삭제**하던 문제 · 압축된 세션을 재시작 없이 재개한 뒤 **`/rewind`가 macOS·Windows에서 틀린 텍스트를 복원**하고, 되돌린 프롬프트가 바꾼 파일을 건너뛰던 문제 · Bedrock·Vertex·Foundry·텔레메트리 꺼짐에서 **큐 메시지·백그라운드 보고·`/goal`이 멈춘 작업을 다시 시작**하던 문제 · 세션이 백그라운드로 넘어가는 중 **터미널을 닫으면 백그라운드 명령이 멈추던** 문제 · Ctrl+X Ctrl+K로 백그라운드 에이전트를 멈출 때 **끝난 명령·에이전트 결과를 놓치던** 문제 · 짧은 `sleep`·Playwright `browser_wait_for` 뒤의 도구 호출이 **대기 종료 전에 실행**되어 오래된 화면·파일을 보던 문제 · 긴 세션(Bedrock·Vertex·Foundry·게이트웨이)에서 새 도구 스크린샷보다 **첨부 이미지·파일이 먼저 버려지고** Claude가 첨부하지 않았다고 말하던 문제 · 도구가 많거나 지침 파일이 클 때 **유휴 압축이 거의 비우지도 못한 채 매번 반복**되던 문제 · 자동 압축이 계속 실패할 때 **Claude Desktop Code 탭·클라우드 세션이 아무 말도 안 하던** 문제 · 클라우드 예약 작업이 **처음 20개를 넘으면 누락**되던 문제 · `claude agents`가 긴 질문을 한 줄로 자르고 **첫 질문에 답한 뒤 두 번째 질문이 사라지던** 문제 |
| **서브에이전트·팀** | 2 | `memory`와 `isolation: worktree`를 가진 서브에이전트가 **부모 세션 폴더에 빈 메모리 폴더를 남기던** 문제(#103308) · Agent teams: 에이전트가 **아직 막힌 작업을 맡을 때 `TaskUpdate`가 경고하지 않던** 문제(#101029) |
| **headless·SDK(`-p`)** | 5 | 응답이 도중에 **폴백 모델로 바뀌면 `claude -p`·SDK가 빈 결과**를 내던 문제 · 백그라운드 작업·다른 세션 메시지가 뒤 턴을 시작하면 **`--output-format json --json-schema`에서 `structured_output`이 빠지던** 문제 · **매우 깊게 중첩된 입력**의 도구 호출 뒤 대화의 이후 모든 메시지가 API 오류로 실패하던 문제 · **시스템 프롬프트가 공백만 있을 때** 매 턴 400 오류가 나던 문제 · `--tools ""`로 모든 도구를 껐을 때 **Claude가 없는 도구 호출·테스트 결과를 지어내던** 문제 |
| **MCP** | 6 | HTTP 서버의 **알림 스트림만 끊겼거나 질문 답변을 기다리는 동안** "transport dropped mid-call"·"connection closed"로 MCP 호출이 실패하던 문제 · 재시작 뒤 **"Invalid session ID" 같은 오류를 내는 HTTP MCP 서버에 재연결하지 못하던** 문제 · HTTP 서버가 다른 요청 인증을 거부한 뒤 **MCP 도구 호출이 두 번 실행**될 수 있던 문제 · 디버그 로그에 **로컬(stdio) MCP 서버의 stderr가 빠지던** 문제 · 연결 직후 시작한 호출 중 **MCP 도구 목록 변경을 놓치고** 늦게 온 옛 목록이 새 도구를 지우던 문제 · Stop으로 **서버 재시작을 기다리는 MCP 호출**이, 클라우드·SDK·Remote Control에서는 메시지가 턴을 끊은 뒤 Bash 명령이 끝나지 않던 문제 |
| **플러그인·마켓플레이스·Mods** | 7 | 옛 마켓플레이스가 목록에서 플러그인을 뺐고 `forceRemoveDeletedPlugins`가 켜져 있을 때 **관리 `pluginRedirects`가 옮기기 전에 설정·시크릿·데이터가 삭제**되던 문제 · git이 **Git LFS인데 `git-lfs`가 없을 때** 마켓플레이스·플러그인 설치·업데이트가 실패하던 문제(이제 LFS 포인터로 온 파일을 알림) · **`/plugin`·`/plugin enable`·`/plugin disable`·Uninstall 뒤 Enter를 누르고 있으면** 실수로 설치하거나 잘못 켜고 끄던 문제 · `claude plugin install --config`가 새 옵션 값을 저장한 뒤 **"already installed"만 말하던** 문제(#102304) · `claude plugin validate --strict`가 **확장자 때문에 절대 로드되지 않을 `commands`·`outputStyles`·`workflows` 파일을 통과**시키던 문제(#114158) · Mods: `$.config.set`로 지정한 테마가 **재시작 전까지 적용되지 않고 `$.config.list()`에 안 나오던** 문제(#102379) · Mods: 훅이 가릴 게 없을 때 `$.mcp.call`이 **`structuredContent`·`_meta`·긴 결과를 잃던** 문제(#115958) |
| **인증·계정·관리 설정** | 4 | **시작 중 Ctrl+C(또는 macOS에서 길게 눌러 종료)** 시 로그인 갱신 중 **로그아웃**되던 문제 · 사용자 설정에 `CLAUDE_CONFIG_DIR`을 둔 macOS에서 **저장된 로그인을 시작 시 집어오지 못하던** 문제 · 조직이 Enterprise로 옮긴 뒤 **다음 `/login` 전까지 Team 플랜에 머물던** 문제 · **`Proxy-Connection: close`를 보내거나 ALPN이 없는 연결을 리셋하는 프록시** 뒤에서 조직 정책·관리 설정이 로드되지 않던 문제 |
| **데이터 정리·스킬 생성** | 2 | `claude purge`가 **비슷한 이름의 다른 프로젝트와 공유하는 메모리·파일을 삭제**하던 문제(이제 남기고 목록으로 보여 줌)와 **일부 하위 폴더 세션을 건너뛰던** 문제 · 모노레포 루트에서 시작하면 **`/run-skill-generator`가 앱의 기존 실행 스킬을 찾지 못하던** 문제(#81842) |
| **터미널·표시·접근성·입력** | 10 | Windows Terminal에서 시작한 **WSL 세션 색이 바래 보이던** 문제(#96982) · **`http://localhost:3000` 뒤에 한·중·일 문자가 오면 링크가 깨지던** 문제와 **Claude Desktop에서 비영어 텍스트를 `pbcopy`로 복사하면 깨지던** 문제 · **vim 모드가 라틴 단어와 인접 한·중·일 문자를 한 단어로 보던** 문제(#103206) · `/diff`가 Claude가 만든 파일마다 **빈 줄을 하나 더 세고** 긴 저장소 이름을 탭에서 잘라 구분이 안 되던 문제(#93710) · urxvt 전체화면에서 휠 뒤 **마우스 움직임에 스크롤되던** 문제(#110876)·전각 도구 요약 아래 빈 행(#105395) · `/stats` 점 색이 차트 색과 다르고(#85473) 응답 인라인 코드가 테마의 `permission` 색을 무시하던 문제(#73837) · macOS Terminal 스크린 리더 모드에서 VoiceOver가 **짧은 답을 건너뛰던 문제**(3건: 첫 `/`·`@` 제안 일부만 읽음, Shift+Tab·플랜 승인 뒤 새 권한 모드를 말하지 않음) · Windows 스크린 리더 모드에서 **NVDA가 예/아니오 질문 일부를 건너뛰던** 문제 |
| **Remote Control** | 3 | Claude가 작업 중일 때 터미널 세션에 보낸 **`/usage`·`/goal`·`/rename` 등 명령의 답이 턴이 끝난 뒤에야** 표시되던 문제 · 텔레메트리가 꺼져 있으면(`DISABLE_TELEMETRY`·`DO_NOT_TRACK`) Remote Control 답변이 **다 쓰인 대로가 아니라 완료된 뒤 한꺼번에** 보이던 문제 · Remote Control이 늦게 연결되면 **차단 사이트·명령 프롬프트가 다른 기기로 전달되지 않거나**, 세션을 종료·재개해도 남아 있던 문제 |
| **Windows** | 1 | **느린 Git 저장소에서 명령을 멈춘 직후 스크립트가 파일 이동에 실패**하던 대부분의 경우(2.1.348 회귀) |
| **Self-hosted runner** | 1 | 게이트웨이가 안전 검사에 **403으로 답할 때 auto mode 세션이 구버전 모델로 옮겨 가던** 문제(2.1.352 회귀) |
| **[VS Code]** | 10 | 로그인 만료 뒤 열린 창이 **MCP 서버를 시작하고 SessionStart 훅을 최대 1분에 한 번씩** 실행하던 문제 · Opus 4.8 이전 모델에서 편집기가 이미 고친 오류 때문에 **편집을 반복**하던 문제(2.1.337 회귀) · 편집기 바쁠 때 제안 편집의 **거부한 변경이 나머지 수락 직후 파일에 쓰이던** 문제 · 느린 원격 연결에서 방금 수락한 편집을 **제안 diff가 되돌리는 것처럼 보이고**, 체크로 각 변경을 수락해도 권한 프롬프트가 남던 문제 · 권한 프롬프트에서 **`rm` 명령에서 빼낸 파일을 Claude가 다시 삭제하려 하던** 문제 · 저장이 안 됐거나 자동 저장이 꺼진 파일의 **저장 안 된 변경을 Claude가 모르던** 문제 · Manual 세션이 계획 중 또는 슬래시 명령만 있을 때 **다른 모드로 다시 열리고**, Shift+Tab을 빨리 누르면 **새 세션 시작 모드가 바뀌던** 문제 · 메시지 상자에서 지운 선택 줄이 **새로 고침 뒤 돌아오고**, 훅이 다른 프롬프트를 막았을 때 이미 받은 프롬프트가 돌아오던 문제 · 다른 탭·터미널에서 로그인한 뒤 **받아쓰기가 다시 로그인을 요구**하고, 터미널에서 같은 계정으로 다시 로그인해도 **로그인 화면이 남던** 문제 · 새 디자인이 `workbench.colorCustomizations`의 **`foreground`·`textPreformat.foreground`를 무시**하던 문제(#118110) |
| **[Claude Code on the web]** | 1 | 서브에이전트가 아직 작업 중인데 기다리는 동안 **자동 점검이 Claude에게 커밋·푸시하라고 알리던** 문제 |

> 영역 구분과 건수는 원문 90개 항목을 하나씩 읽고 이 문서에서 분류한 것입니다. 원문은 영역 제목 없이 한 목록으로 나열하며, **합계는 90건**입니다. **회귀(regression) 표시가 붙은 항목은 6건**(2.1.352 2건 · 2.1.348 3건 · 2.1.337 1건)입니다.

---

## 6. 문서 목록(llms.txt) 변경 — 다국어 인덱스 11종 230→238페이지

| 위치 | 이전 | 이후 |
|---|---|---|
| `## Indexes` — French | `French (230 pages)` | `French (238 pages)` |
| `## Indexes` — German | `German (230 pages)` | `German (238 pages)` |
| `## Indexes` — Italian | `Italian (230 pages)` | `Italian (238 pages)` |
| `## Indexes` — Japanese | `Japanese (230 pages)` | `Japanese (238 pages)` |
| `## Indexes` — Spanish | `Spanish (230 pages)` | `Spanish (238 pages)` |
| `## Indexes` — Korean | `Korean (230 pages)` | `Korean (238 pages)` |
| `## Indexes` — Simplified Chinese | `Simplified Chinese (230 pages)` | `Simplified Chinese (238 pages)` |
| `## Indexes` — Traditional Chinese | `Traditional Chinese (230 pages)` | `Traditional Chinese (238 pages)` |
| `## Indexes` — Russian | `Russian (230 pages)` | `Russian (238 pages)` |
| `## Indexes` — Indonesian | `Indonesian (230 pages)` | `Indonesian (238 pages)` |
| `## Indexes` — Brazilian Portuguese | `Brazilian Portuguese (230 pages)` | `Brazilian Portuguese (238 pages)` |

- **영문 문서 목록**(`## Getting started` 이하 실제 문서 링크)은 변경 없음(238개). 문서 목록에는 문서 추가·삭제가 없고, **다국어 인덱스의 페이지 수 표기만 영문과 같은 238로 맞춰졌습니다.**
- 링크 자체(`/_llms/fr.txt`, `/_llms/ko.txt` 등)와 섹션 설명은 바뀌지 않았습니다.

---

## 7. 실무 체크포인트

- **커스텀 게이트웨이에서 `x-api-key` 변경을 먼저 확인합니다.** `ANTHROPIC_AUTH_TOKEN`과 커스텀 `ANTHROPIC_BASE_URL`을 함께 쓰면 이제 `ANTHROPIC_API_KEY`·`apiKeyHelper`·커스텀 헤더만 `x-api-key`를 설정합니다. 2.1.353으로 올린 뒤 **401이 나면** 이 중 하나를 설정합니다.
- **MCP 로그인은 확인 프롬프트가 기본 "No"입니다.** 링크를 열고 브라우저에서 끝낸 뒤 **터미널로 돌아와 확인**해야 합니다. 확인을 물을 수 없는 세션은 `/mcp`에서 로그인합니다.
- **MCP 스킬(GA)을 쓸 때는 이름과 권한 규칙을 기억합니다.** 스킬 이름은 **`<server>:<skill>`**, 차단·질문 규칙은 **`Skill(mcp__<서버>__*)`**(서버 전체) 또는 **`Skill(<서버>:<스킬>)`**(개별)입니다. Team·Enterprise `/login`은 조직에서 켜기 전까지 꺼져 있고 **2027-01-21 기본 켜짐**입니다. 스킬은 서버가 언제든 바꿀 수 있으므로 **신뢰하는 서버만** 연결합니다(문서의 경고).
- **auto mode의 차단 규칙이 이제 Claude에게 보입니다.** `permissions.deny`·`autoMode.soft_deny`·`autoMode.hard_deny`에 적어 둔 규칙을 Claude가 알고 피해 가므로, 규칙이 곧 동작 힌트가 됩니다. 비밀스러운 규칙은 넣지 않는 편이 좋습니다.
- **사용자 설정이 프로젝트 설정을 이기는 키 3개를 기억합니다.** `disableAllHooks`·`disableSkillShellExecution`·`"skipWebFetchPreflight": false` 는 **프로젝트 `.claude/settings.json`을 이기지만 `settings.local.json`은 이기지 못합니다.**
- **`mcp_tool` 훅을 쓰면 실패 시 동작을 정합니다.** 서버 연결이 끊기면 훅이 동작을 막을 수 있으니, 통과시키려면 **`"onFailure": "continue"`** 를 붙입니다.
- **폴더 신뢰 대화상자가 짧아졌습니다.** 폴더·저장소, 경고 1개, 문서 링크만 보여 주므로 규칙·훅·설정 파일 목록을 훑던 습관은 `/permissions`·`/config`에서 확인합니다.
- **샌드박스를 쓰면 "always allow" 관리가 쉬워집니다.** `/permissions`에서 사이트 규칙을 지우면 포그라운드 세션에서 **재시작 없이** always allow가 끝나고, `/background`는 네트워크 접근을 잃게 될 때 먼저 묻습니다.
- **self-hosted runner는 파괴적 변경 1건을 먼저 반영합니다.** 작업 공간을 신뢰하지 않은 git 읽기의 **split index 실패**(`git update-index --no-split-index`)와 **서브모듈 검색 거부**입니다. 새 **Claude Tag 구성**(`claude self-hosted-agent-proxy`, 공개 베타, Linux)과 **`--hide-token-from-sandbox`**(Windows 제외)를 검토합니다.
- **Opus 4.1을 쓰면 지금 바꿉니다.** Vertex에서는 **2026-09-14 이미 퇴역**했고, Bedrock은 **2027-01-08 퇴역**입니다. `/model`로 전환합니다.
- **2027-01-06부터 네이티브 설치는 되돌아가지 않습니다.** 릴리스 채널이 2.1.353 이전 버전으로 되돌아가도 설치가 유지되므로, 특정 버전을 강제로 설치하려면 `claude install <version>`을 씁니다.
- **2027-01-04에는 DSA·DH 전용 서버 연결이 끊깁니다(클라우드 세션).** 해당 서버를 쓰면 그 전에 갱신합니다.
- **2.1.352 회귀를 쓰는 사용자는 2.1.353 이상으로 올립니다.** macOS 관리 `sandbox: false`로 사이트 전면 차단, self-hosted runner auto mode 구모델 이동(이상 2.1.352), 서브에이전트 빈 폴더 시작·`--teleport` 브랜치 전환·Windows 느린 git 파일 이동(이상 2.1.348), VSCode 구모델 편집 반복(2.1.337).
- **한국어 입력 관련 수정이 또 들어 있습니다.** `http://localhost:3000` 뒤 한·중·일 문자로 링크가 깨지던 문제, Claude Desktop `pbcopy` 한글 깨짐, vim 모드 한·중·일 문자 단어 처리(#103206)입니다.
- **`find -prune -delete` 조합은 이제 거부됩니다.** Bash 도구에서 그런 명령이 prune 폴더 파일을 지우던 문제가 수정되었고, 명령 자체가 거부되도록 바뀌었습니다. 그런 정리를 하던 스크립트가 있으면 `find`를 나눠 씁니다.
- **`claude plugin disable --all`은 내장 기본 플러그인을 켜 둔 채 둡니다.** 이전에 꺼 버린 내장 플러그인이 있으면 `claude plugin enable cc-plugin-<name>@builtin`으로 되돌립니다.
- **VS Code에서 Anthropic Console 로그인을 쓰면 확인합니다.** 이제 대부분의 설정에서 **API 키를 만들지 않으니**, 키가 필요하면 "Anthropic Console (API key)"를 고릅니다.

---

## 8. 원문 링크

- 체인지로그(2.1.353): https://code.claude.com/docs/en/changelog.md · GitHub 원본: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt · 다국어 인덱스(예: 한국어): https://code.claude.com/docs/_llms/ko.txt
- MCP 스킬(Skills over MCP): https://code.claude.com/docs/en/mcp.md#use-skills-from-mcp-servers · 스킬 개요: https://code.claude.com/docs/en/skills.md#skills-from-mcp-servers
- Skills 확장(MCP): https://modelcontextprotocol.io/extensions/skills/overview
- Self-hosted Agent Proxy: https://code.claude.com/docs/en/self-hosted-agent-proxy.md · Self-hosted environments: https://code.claude.com/docs/en/self-hosted-environments.md
- 권한 규칙: https://code.claude.com/docs/en/permissions.md · 설정 레퍼런스: https://code.claude.com/docs/en/settings-reference.md
- 환경 변수: https://code.claude.com/docs/en/env-vars.md · model config: https://code.claude.com/docs/en/model-config.md
- VS Code 확장: https://code.claude.com/docs/en/vs-code-guide.md
- 직전 정리: `일반자료/2026/12/19/Claude_Code_공식문서_업데이트_2026-12-19.md` (Claude Code v2.1.352 릴리스 · Self-hosted Agent Proxy 문서 8개 신설)
