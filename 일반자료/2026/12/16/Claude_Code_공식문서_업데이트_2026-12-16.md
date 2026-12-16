# Claude Code 공식문서 업데이트 — 2026-12-16 · Claude Code v2.1.347 대규모 릴리스(Added 20·Changed 20·개선 7·버그픽스 62) · Claude Desktop SSH 세션 문서 3종 신규

### 앤트로픽 〈Claude Code 체인지로그 · 공식문서 목차(llms.txt)〉 2026-12-16 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **문서 목록에 새 문서 3종**이 들어오고, **체인지로그에 v2.1.347(2026-12-14) 대규모 릴리스 1건**이 올라왔습니다. ① 새 문서는 **Claude Desktop에서 SSH로 원격 머신의 Claude Code를 돌리는 "SSH 세션"** 3부작(사용 안내 · 문제 해결 · 조직 관리)이고, ② 릴리스는 **`/eval-builder` 베타, auto mode 차단 해제 프롬프트, `/desktop` 명령, 회사 IdP(OIDC) 로그인, MCP skills·MCP tasks 확장, VS Code·웹 UI 개선** 등 **Added 20건**과 **Changed 20건(그중 파괴적 변경 5건)**, **개선 7건**, **버그픽스 62건**입니다. 실무에서 먼저 볼 것은 **파괴적 변경 5건** — ① `CLAUDE_CONFIG_DIR` 설정 시 `~/.claude` 지침이 더 이상 로드되지 않음, ② TLS가 CA(인증기관) 표식 없는 루트·중간 인증서를 거부, ③ `Bash(rm *)`·`Bash(sed *)` 허용 규칙이 **`xargs` 경유 실행을 더 이상 덮지 않음**, ④ Agent SDK 앱·GitHub Actions에서 **셸 문법이 들어간 읽기 전용 Bash 명령에 권한 필요**, ⑤ self-hosted runner에서 `--nested-model-access` 세션 안의 구버전 Claude Code 거부입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | ① Claude Code changelog ② Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/llms.txt |
| 함께 확인한 문서 | https://code.claude.com/docs/en/desktop-ssh.md · https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md · https://code.claude.com/docs/en/desktop-ssh-admin.md |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-16 09:0x 조회 (감지 2026-12-16 00:03 UTC) |
| 원문 분량(체인지로그) | **1,664,621바이트 · 16,589줄 · SHA-256 `234077cc57d7833e044af413985c555c4e4b0e44d61b84094567973bcc1a23f4`** |
| 직전 비교 기준(체인지로그) | 2026-12-13 스냅샷 — **1,648,050바이트 · 16,464줄 · SHA-256 `0daccd5cfeb2d7e6897549adc835f3fa4f570daaeaf76000359e9a41e99e8f03`** |
| 원문 분량(문서 목록) | **55,501바이트 · 456줄 · SHA-256 `965ad74c573d1a024837363f749e1662c120ac0076bf02271709f573516d2d28`** |
| 직전 비교 기준(문서 목록) | 2026-12-15 스냅샷 — **54,803바이트 · 453줄 · SHA-256 `384348ff0096aedee23186d798052f2f70032838f05e79f4050ab81e7ec10a0d`** |
| diff(체인지로그) | **+16,571바이트 · +125줄, 삭제 0줄.** 문서 최상단(`**2.1.347**` 블록)에 **릴리스 1건 전체**가 추가되고 나머지는 그대로 |
| diff(문서 목록) | **+698바이트 · +3줄, 삭제 0줄.** `Claude Code on desktop` 섹션에 **SSH 관련 항목 3줄 추가**. 다국어 인덱스 11종의 `227 pages` 표기는 **변동 없음** |
| 새 문서 분량 | `desktop-ssh.md` **19,792바이트 · 216줄** · `desktop-ssh-troubleshooting.md` **30,428바이트 · 424줄** · `desktop-ssh-admin.md` **41,678바이트 · 549줄** |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 포인트"** 로 구분해 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① v2.1.347 릴리스(12/14)** | **Added 20 · Changed 20(파괴적 5) · 개선 7 · 버그픽스 62.** 한 번에 **기능·정책·내부 동작**이 크게 바뀐 릴리스입니다. | Claude Code 사용자 전체, 특히 **팀 관리 설정·CI/CD·자체 러너 운영자** |
| **② 파괴적 변경 5건** | `CLAUDE_CONFIG_DIR`의 `~/.claude` 지침 로딩 중단 · TLS 인증서 검증 강화 · `Bash(rm *)`/`Bash(sed *)` 허용 규칙의 **`xargs` 예외 사라짐** · Agent SDK/GitHub Actions의 **셸 문법 포함 읽기 전용 Bash 명령에 권한 필요** · self-hosted runner의 **구버전 Claude Code 거부** | **사내 관리 설정을 배포하는 관리자, GitHub Actions·SDK 앱 운영자, 자체 러너 운영자** |
| **③ Desktop SSH 세션 문서 3종 신규** | Claude Desktop **Code 탭에서 SSH로 원격 머신(개발 서버·클라우드 VM)에 붙어** Claude Code를 실행하고, **노트북을 닫아도 작업을 계속** 돌리는 기능의 정식 문서입니다. 사용 안내 · 오류 메시지별 문제 해결 · 조직 관리(호스트 허용목록·훅 강제·세션 길이)로 나뉩니다. | **원격 개발 환경을 쓰는 개발자**, **Desktop 도입을 관리하는 IT·보안 관리자** |
| **④ 관리자가 먼저 볼 키 3개** | `sshHostAllowlist`(허용 호스트 제한·`[]`이면 SSH 세션 전면 차단) · `sshConfigs`(공용 SSH 연결 배포) · `disableDesktopLocalSessions`(로컬 세션 끄기) — 모두 **사용자 컴퓨터의 관리 설정**에 넣습니다. | Desktop을 쓰는 조직의 IT 관리자 |
| **⑤ 새 기본값·자동화** | `/eval-builder`(유료 플랜 베타) · auto mode 차단 해제 프롬프트(`ctrl+x y` / `ctrl+x o`) · `/desktop` · 회사 IdP OIDC 로그인 · MCP skills·MCP tasks · Claude Code on the web의 **Owner 설정(개인 클라우드 환경 끄기)** | 기능을 켜서 쓰는 팀 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **관리 설정에 `CLAUDE_CONFIG_DIR`를 쓰는 팀** | 설정을 켜 두면 **`~/.claude`의 지침(CLAUDE.md·rules)이 로드되지 않습니다.** 유지하려면 그 디렉터리의 `CLAUDE.md`에 **`@~/.claude/CLAUDE.md`를 추가**하고, `rules`를 **`~/.claude/rules`로 연결**합니다. |
| **사내 TLS 검사 프록시·자체 서명 인증서를 쓰는 조직** | 새 버전은 **CA로 표시되지 않았거나 다른 용도로 제한된 루트·중간 인증서를 거부**합니다. 해당 인증서를 **재발급**하고 **구 사본을 제거**합니다. |
| **`Bash(rm *)`·`Bash(sed *)` 같은 허용 규칙으로 자동화를 돌리는 팀** | 이 규칙이 **`xargs`로 실행되는 명령을 더 이상 덮지 않습니다.** 이제 **물어보거나**(대화형) **`claude -p`에서는 거부**됩니다. `xargs` 호출을 명시적 허용 규칙으로 바꾸거나 스크립트를 정리합니다. |
| **Agent SDK 앱·Claude Code GitHub Actions 운영자** | `$`·대괄호 같은 **셸 문법이 들어간 읽기 전용 Bash 명령**에 **앱 권한 또는 `Bash` 허용 규칙**이 필요해졌습니다. 워크플로가 조용히 멈추지 않도록 **권한 설정을 먼저 점검**합니다. |
| **self-hosted runner 운영자** | `--nested-model-access`와 서버 관리 설정을 쓰는 세션 안에서 **구버전 Claude Code 실행이 거부**됩니다. **런너 안의 Claude Code를 업데이트**하거나 옵션을 끕니다. |
| **Claude Desktop 원격 개발을 검토하는 조직** | ① **SSH 서버에 SFTP 활성화**(없으면 이미지·문서 미리보기, 파일 첨부, diff 보기, 데스크톱 플러그인 사용 불가), ② **원격 홈디렉터리 약 1GB 여유 + `noexec` 아닌 파일시스템**(`~/.claude/remote/`에 Claude Code·헬퍼 설치), ③ **허용 호스트 목록**(`sshHostAllowlist`)을 **서버 관리 설정과 각 컴퓨터 양쪽에** 배포, ④ **`/status`·환경 선택기로 실제 적용 확인**. |
| **원격 머신에 시크릿이 있는 팀** | Desktop은 **복사하는 플러그인·스킬을 마스킹하지 않고**, `claude_desktop_config.json`의 **MCP 서버 인자와 `MCP_` 접두 환경변수를 그대로** 원격 머신에 보냅니다. **신뢰하는 머신에만 연결**하고, 시크릿은 밖으로 뺍니다. |

---

## 1. 이번 변경 개요

- **감지 방식**: 체인지로그·문서 목록 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교. **새로 추가된 SSH 문서 3종의 본문을 직접 받아 확인**했습니다.
- **변경 성격**: **① 체인지로그 릴리스 1건 추가(2.1.347)**, **② 문서 목록에 새 문서 3건 추가**. 기존 문서의 수정·삭제는 **없습니다.**
- **분량 변화**: 체인지로그 1,648,050 → **1,664,621바이트(+16,571)**, 16,464 → **16,589줄(+125)**. 문서 목록 54,803 → **55,501바이트(+698)**, 453 → **456줄(+3)**.
- **릴리스 성격**: 2.1.346(12/12 감지분)이 소규모 수정 중심이었던 것과 달리, **2.1.347은 기능 추가 20건·변경 20건·버그픽스 62건의 대형 릴리스**입니다. 같은 날 **Claude Platform 쪽도 관측성(tracing) 확장과 Terraform provider 파괴적 변경**을 냈으므로, **엔터프라이즈 운영 기능을 한꺼번에 정리하는 흐름**으로 읽힙니다.

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| 체인지로그 최상단 | `**2.1.347**` / `December 14, 2026` 블록 **1개 삽입**(Added 20 · Changed 20 · 7 improvements · 62 bug fixes) |
| 문서 목록 `##### Claude Code on desktop` | `SSH sessions in Claude Desktop` · `Troubleshoot SSH sessions in Claude Desktop` · `Manage SSH sessions for your organization` **3줄 삽입** |
| 문서 목록 말미 다국어 인덱스 | `227 pages` 표기 **변동 없음**(영문 항목만 3건 증가) |

---

## 2. 릴리스 2.1.347 (2026-12-14) — **Added 20건**

| # | 항목 | 내용 |
|---|---|---|
| 1 | **`/eval-builder`** | **유료 Claude 플랜의 베타**. **지난 풀 리퀘스트들로 `/code-review`를 시험**해, **`REVIEW.md` 변경이 리뷰 품질을 개선하는지** 확인합니다. |
| 2 | **auto mode 차단 해제 프롬프트** | auto mode가 차단한 동작을 **허용할지 묻는 프롬프트**가, Claude가 그 동작 없이 멈췄을 때 표시됩니다. 터미널 명령이면 **`ctrl+x y` = 항상 허용**, **`ctrl+x o` = 이번 한 번 허용**. |
| 3 | **계정·조직 전환 확인(VS Code·백그라운드 세션)** | 대화가 **시작할 때와 다른 계정·조직**에서 이어지기 전에 **확인 프롬프트**를 띄웁니다(순차 배포 중). |
| 4 | **위험한 `rm` 차단 검사** | macOS·Linux·WSL에서 **홈 폴더 전체, 디스크 전체, 최상위 시스템 폴더**를 `rm`하는 것을 **거부**합니다. **스크립트 안에서도** 적용되며, **self-hosted runner**와 **임시 설정 폴더** 사용 시에는 적용되지 않습니다. |
| 5 | **`/desktop` · `claude --desktop`** | **API 키·Console 계정으로 로그인한 사용자**가 세션을 **Claude Desktop으로 복사**할 수 있습니다. `/desktop`은 **복사 전에 확인**을 받습니다. |
| 6 | **회사 로그인(디바이스 관리)** | 관리 설정에 **`inferenceIdpOidc`** 와 **`ANTHROPIC_BASE_URL`** 을 넣으면, **`apiKeyHelper` 스크립트 없이** 사용자가 **회사 IdP로 로그인**합니다. |
| 7 | **MCP 서버의 skills(베타)** | **Bedrock·Vertex·Foundry 등 클라우드**에서 MCP 서버가 제공하는 스킬을 쓸 수 있습니다. **`claude -p`에서는 불가**이며, 관리자가 관리 설정에서 **`disableDirectMcpSkills`를 `false`** 로 두어야 합니다. |
| 8 | **MCP tasks(장기 실행 도구 호출) 확대** | **포크(fork)**, **VS Code·Claude Desktop의 서브에이전트**, **Bedrock·Vertex·Foundry의 두 앱**에서 사용 가능. **`CLAUDE_CODE_DISABLE_MCP_TASKS=1`** 로 끕니다. |
| 9 | **Enterprise 로그인 만료 경고** | **Enterprise Admin Console 로그인이 만료되기 7일 전**부터 경고합니다 — **시작 시**, **`claude -p`에서는 stderr**, **`claude auth status`에서는 날짜**로. |
| 10 | **OpenTelemetry export 개선** | **HTTP export에 재시도**를 추가(콜렉터 접속 불가 시)하고, 엔드포인트에서 **IPv6 주소**와 **`user:password@`** 표기를 지원합니다. |
| 11 | **Artifact 검색** | Claude의 **Artifact 도구에 검색**이 생겨, **제목으로 artifact를 찾습니다.** |
| 12 | **플러그인 정리 경고** | **마켓플레이스 제거**나 **`claude plugin prune`** 이 플러그인의 **저장된 옵션·시크릿을 삭제하지 못할 때 경고**합니다. |
| 13 | **`/logout` 경고** | `/logout`·`claude auth logout`이 **해지하지 못한 MCP 서버 로그인 이름**을 알려 줍니다. |
| 14 | **self-hosted runner: 시크릿 로테이션** | **재시작 없이** 시크릿 교체 — 오케스트레이터가 **`--environment-secret-file`** 에서 새 시크릿을 읽습니다. |
| 15 | **self-hosted runner: 상태 진단** | Linux **저메모리** 시 로그 경고 + **`/metrics` 게이지 2개**, **`GET /healthz`** 에 **`connected`·`last_error`** 추가(러너가 폴링하지 않는 이유 표시). |
| 16 | **[VS Code] 이전 메시지 보기** | **"Show older messages"** 버튼 — **재개한 압축 세션**과 **아주 긴 세션**에서 이전 메시지를 되살립니다. |
| 17 | **[VS Code] `claudeCode.transcriptWidth`** | 새 룩의 **대화 폭 설정**(narrow·medium·wide). 기본값이 **넓은 탭을 더 활용**하도록 바뀌었습니다. |
| 18 | **[VS Code] 새 룩 세부** | 세션 히스토리에 **Delete 버튼**, **프롬프트 캐시 남은 시간(분)** 표시. |
| 19 | **[웹] Owner 설정: 개인 클라우드 환경 끄기** | **Team·Enterprise 플랜**에서 Owner가 **개인 클라우드 환경을 끄면**, 멤버는 **조직과 공유된 환경에서만** 새 세션을 시작합니다. |
| 20 | **[웹] 파일 일괄 다운로드** | 클라우드 세션에서 Claude가 **여러 파일을 한 번에** 보낼 때 **"Download all"** 버튼. |

---

## 3. Changed 20건 — **파괴적 변경 5건 포함**

### 3.1 파괴적 변경(breaking) 5건 — 배포 전에 확인해야 하는 것

| # | 변경 | 무엇이 깨지나 | 조치 |
|---|---|---|---|
| B1 | **`CLAUDE_CONFIG_DIR`** | 이 변수가 설정되어 있으면 **`~/.claude`의 지침이 더 이상 로드되지 않습니다.** | 그 디렉터리의 `CLAUDE.md`에 **`@~/.claude/CLAUDE.md`** 를 추가하고, **`rules`를 `~/.claude/rules`로 링크**합니다. |
| B2 | **TLS 인증서 검증** | **CA(인증기관)로 표시되지 않은** 신뢰 루트·중간 인증서, 또는 **다른 용도로 제한된** 인증서를 **거부**합니다. | 해당 인증서를 **재발급**하고 **구 사본을 제거**합니다. TLS 검사 프록시를 쓰는 조직은 **프록시의 루트 CA가 CA 플래그를 갖는지** 확인해야 합니다. |
| B3 | **`Bash(rm *)`·`Bash(sed *)` 허용 규칙 + `xargs`** | 이 규칙들이 **`xargs`로 실행되는 `rm`·`sed`를 더 이상 덮지 않습니다.** 이제 **물어보거나**, **`claude -p`에서는 거부**됩니다. | `xargs` 경유 실행을 **별도 허용 규칙**으로 명시하거나, 자동화 스크립트에서 `xargs` 사용을 정리합니다. |
| B4 | **Agent SDK 앱 · Claude Code GitHub Actions** | **`$`·대괄호 등 셸 문법이 들어간 읽기 전용 Bash 명령**에도 **앱의 권한 또는 `Bash` 허용 규칙**이 필요해졌습니다. | SDK 앱의 권한 설정과 **Actions 워크플로의 허용 규칙**을 갱신합니다. 실패는 **권한 거부**로 나타납니다. |
| B5 | **self-hosted runner: `--nested-model-access` + 서버 관리 설정** | 그 세션 안에서 시작된 **구버전 Claude Code가 거부**됩니다. | **안쪽 Claude Code를 업데이트**하거나, **해당 옵션을 끕니다.** |

### 3.2 나머지 변경 15건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **plan mode** | **무엇을 원하는지 불명확할 때** 계획을 세우기 전에 **더 자주 물어봅니다.** |
| 2 | **`/remote-control <message>`** | 이제 **Remote Control을 켜고 메시지를 Claude에 전송**합니다. 세션 이름을 붙이려면 **`/rename`** 을 쓰고, **`/remote-control off`** 로 끕니다. |
| 3 | **`claude remote-control --only-plugins claude-science`** | root가 **`--dangerously-skip-sandbox`** 와 함께 쓸 수 있고, **잡 스케줄러가 있는 환경에서는 GPU를 묻고**, 대부분의 업데이트에서 묻지 않습니다. |
| 4 | **`$N` 인자 표기** | 대문자 1~2개 뒤의 `$N`(예: `ID$1`)은 **스킬·명령에서 적힌 그대로 유지**됩니다. 인자를 쓰려면 **`$ARGUMENTS[1]`** 형식을 씁니다. |
| 5 | **`/logout`·`claude auth logout`** | 가능하면 **MCP 서버에 최근 로그인 해지를 요청**하고, 일부 서버는 **다른 컴퓨터의 로그인까지 끊습니다.** |
| 6 | **`/code-review`(대상 없음)** | **Graphite·git-town 스택의 현재 브랜치만** 리뷰합니다. 전체를 보려면 **`/code-review origin/main...HEAD plus uncommitted changes`**. |
| 7 | **`/code-review` 결과 표기** | **보안·`REVIEW.md` 관련 발견에 라벨**이 붙고, **"Important" 표기는 사라졌습니다**(라벨 없는 발견이 곧 중요). |
| 8 | **게이트웨이 뒤 400 오류 복구** | 원인 불명 400 오류에서 **한 번 재시도**한 뒤, **`/clear` 전까지 선택적 API 기능을 끄고** 동작합니다(Bedrock·Vertex·Foundry 포함). |
| 9 | **Bedrock·Google Cloud·Claude apps gateway 베타 헤더** | 요청에 **베타 헤더가 하나 더** 실립니다. 프록시가 거부하면 **통과시키거나**, **`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`** 로 모두 끕니다. |
| 10 | **첫 응답 대기 시간** | 커스텀 base URL·게이트웨이·Bedrock·Vertex·Foundry에서 **5~6분 → 5분**으로 줄었습니다. 더 기다리려면 **`CLAUDE_STREAM_IDLE_TIMEOUT_MS`** 를 올립니다. |
| 11 | **커넥터·웹에서 저장한 파일 권한** | Claude 로그인 상태에서 **macOS·Linux는 본인만 읽을 수 있게**, **macOS·Windows는 다운로드 표시**가 붙습니다. |
| 12 | **`rm` 검사와 `PATH`(Bazel)** | Bazel 8 이하가 사용자와 번갈아 빌드하면, 그 설정에 **`--action_env=PATH=<본인 PATH>`** 와 **`--host_action_env=PATH=<본인 PATH>`** 를 넣습니다. |
| 13 | **OpenTelemetry `claude_code.llm_request` 스팬** | **`gen_ai.request.model`에서 `[1m]` 태그 제거**, **`gen_ai.response.id`가 메시지 ID**로 변경(실패 요청에는 없음). |
| 14 | **게이트웨이 힌트 헤더** | tmux·iTerm2 페인의 팀메이트가 **`x-claude-code-request-class: subagent`** 를 보냅니다(이전 `main`). |
| 15 | **mods 트랜스크립트** | 로드·리로드 같은 **일상적인 줄은 트랜스크립트에서 제외**하고, **실패는 계속 표시**합니다. |

---

## 4. 개선 7건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **`/effort`·`ultrathink`(Bedrock·Google Cloud·Claude apps gateway)** | 최신 모델에서 **effort를 바꿔도 프롬프트 캐시가 유지**되고, **`ultrathink`는 xhigh로** 실행됩니다. |
| 2 | **읽기(Bedrock·Vertex·Foundry, 텔레메트리 꺼짐)** | **짧은 PDF는 @멘션하면 열고**, 긴 PDF는 **앞 10페이지**를 읽으며, **한 번에 최대 500개 파일**을 찾습니다. |
| 3 | **압축(compaction)** | **어떤 스킬이 잘렸는지** Claude에게 알려, **다시 로드**할 수 있게 했습니다. |
| 4 | **전체화면 마우스** | 스크롤바·패널 닫기 버튼·슬라이더 화살표를 **누르기 쉽게** 했습니다. |
| 5 | **스크린 리더 모드** | 제목·인용이 **자기 역할을 읽고**, `/`·`@`가 **제안 개수**를 말하며, macOS Terminal의 **VoiceOver가 응답이 끝나면 한 번씩** 읽습니다. |
| 6 | **Windows** | **매핑된 네트워크 드라이브**의 프로젝트 **시작 시간** 개선. |
| 7 | **[VS Code] 새 룩 속도** | 긴 세션 열기·전환, Find, **`@` 파일 목록이 입력과 동시에 갱신**됩니다. |

---

## 5. 버그픽스 62건 — 영역별 정리

| 영역 | 건수 | 대표 수정 |
|---|---|---|
| **대화·압축·메모리·노트북·되감기** | 4 | `/compact` 직후(또는 새 프롬프트 직전 압축 시) **"이전 작업을 계속하라"는 지시가 들어가 묻지 않고 진행**하던 문제 · **읽지 않은 저장 메모리·다른 세션이 `MEMORY.md`에 추가한 줄을 덮어쓰던** 문제 · **ID 없는 Jupyter 셀의 잘못된 셀을 지우던** 문제 · `/rewind`가 **되돌린 메시지가 시작한 에이전트를 남기던** 문제 |
| **auto mode·권한·WebFetch** | 3 | auto mode가 **서브에이전트·터미널 거부·게이트웨이 뒤 질문 응답에서 사용자 의사를 무시**하던 문제 · **`WebFetch` 허용 규칙이 서브에이전트 경유 페이지를 덮지 못하던** 문제 · 403(방화벽·프록시·조직 정책)에서 **`/login` 하라고 잘못 안내**하던 문제 |
| **MCP·훅·채널·플러그인** | 8 | `/mcp`의 **Re-authenticate가 다른 서버까지 로그아웃**시키던 문제 · **HTTP 서버의 첫 도구 목록이 잘리면 세션 전체에서 도구가 없거나 낡던** 문제 · **`SessionStart` 훅이 재개·압축마다 같은 줄을 추가**해 Bash가 전부 실패하던 문제 · **`watchPaths`가 거대 폴더를 가리키면 입력이 수 초 멈추던** 문제 · **`enabledPlugins`의 플러그인이 아직 내 컴퓨터에 없으면 로드되지 않던** 문제 |
| **세션·resume·worktree** | 2 | `claude --continue`가 **worktree에서 오래된 Desktop 대화**를 열던 문제 · **`core.hooksPath`가 `~`로 시작하면 worktree 생성 후 git 훅이 안 돌던** 문제 |
| **서브에이전트·이미지·인자** | 4 | 이름이 **report·summary·findings·analysis로 시작하는 `.md` 파일을 서브에이전트가 못 쓰던** 문제 · **작업 중 받은 이미지를 서브에이전트·도구가 못 열던** 문제 · **`$20` 같은 가격이 인자로 덮어써지던** 문제 · **늦게 온 메시지로 서브에이전트가 되살아나던** 문제 |
| **게이트웨이·effort·인증서** | 2 | **effort 설정을 버리거나 다시 쓰는 게이트웨이 뒤**에서 `/effort`·압축 후 모든 턴이 실패하던 문제 · **회사 인증서의 IP 제한** 뒤 연결 실패 |
| **명령·메시지·비용 표시 정확성** | 7 | `/cost`·상태줄이 **advisor 호출 뒤 없던 프롬프트 캐시 미스**를 보고하던 문제 · **"Auto-update failed" 빨간 줄이 성공 후에도 남던** 문제 · **`claude purge`가 실제로 남기는 것을 삭제한다고 말하던** 문제 · **`/design-sync`가 일부 폰트·컴포넌트·문서를 빠뜨리던** 문제 · **디스크가 inode 수를 보고하지 않는데 부족으로 원인을 돌리던** 문제 · `/ultrareview` 시작 중 **Esc가 "취소됨"으로 잘못 표시**되던 문제 · **`claude -p` plan mode가 없는 도구를 찾느라 턴을 낭비**하던 문제 |
| **터미널·전체화면·입력·스크린리더** | 6 | 시작 시 **Enter가 "전체화면 시도"를 눌러 재시작되고 메시지가 사라지던** 문제 · **경로 목록(`@./`)이 Windows에서 Tab으로 닫히거나 다른 단어를 덮어쓰던** 문제 · **좁은 창에서 `/memory`·`/model` 파일명이 잘리던** 문제 · tmux·iTerm2에서 **`←`·`/background`로 팀을 떠나던** 문제 · **전체화면 복사 텍스트에 메뉴 뒤 줄이 섞이던** 문제 · **스크린 리더 모드에서 프롬프트가 Esc로만 닫히던** 문제 |
| **macOS·Linux·Windows·자체 러너** | 5 | **세션 출력 하나를 못 읽으면 러너가 종료되고 모든 세션이 멈추던** 문제 · macOS **와일드카드 `Read` deny 규칙에서 샌드박스 명령이 수 분 걸리던**(2.1.346 회귀) · seccomp이 `personality`를 막는 환경의 **시작 크래시** · **Astrill VPN 설치 시 Windows 시작 크래시** · **탐색기 창이 보이지 않는 위치에서 열리던** 문제 |
| **mods** | 1 | 압축 훅이 지운 메시지가 재개 시 되살아나고, **일부 서드파티 모델의 도구 호출이 유실**되고, claude.ai 커넥터가 **두 번 로그인**을 요구하던 문제 |
| **[VS Code]** | 15 | **@멘션한 파일의 저장 안 된 변경을 놓치던** 문제 · **되감기가 저장 안 한 입력을 삭제**하던 문제 · **diff 저장 직후 편집 유실** · **재개한 대화에서 이후 턴이 사라지던** 문제 · **`/model`이 전환했다고 잘못 표시**하던 문제 · **포크·되감기 후 서브에이전트가 "No transcript found"** · **`@browser` 탭을 못 쓰던** 문제 · **마이크 버튼이 녹음 전에 준비된 것처럼 보여 첫말이 잘리던** 문제 등 |
| **[Claude Code on the web]** | 3 | MCP 서버의 **폼·링크 요청이 self-hosted runner 세션에 나타나지 않아** 타임아웃까지 대기하던 문제 · **저장할 수 없는 환경 설정 편집을 제안**하던 문제 · **질문으로 끝난 예약 작업이 "완료"로 표시**되던 문제 |
| **[Remote Control]** | 2 | **Stop을 눌렀는데 메시지가 실행되던** 문제 · **끊긴 터미널 세션이 Claude가 답하는 것처럼 보이던** 문제(재연결까지 대기한다고 표시) |

> 영역 구분과 건수는 원문 62개 항목을 하나씩 읽고 이 문서에서 분류한 것입니다. 원문은 영역 제목 없이 한 목록으로 나열하며, **합계는 62건**입니다.

---

## 6. 새 문서 ① — `SSH sessions in Claude Desktop` (desktop-ssh.md)

**무엇인가**: **원격 머신(개발 서버·클라우드 VM)에서 Claude Code를 돌리고**, 사용자는 **내 컴퓨터의 Claude Desktop**에서 작업합니다. 노트북을 닫거나 오프라인이 되어도 **원격에서 작업이 계속**됩니다.

> ⚠️ 원문 경고: **신뢰하는 머신에만 연결**하십시오. 연결 중에는 **원격 머신을 장악한 사람이 그 연결로 사용자 본인인 것처럼 Claude를 조작**할 수 있고, 세션이 **Auto·Bypass 권한 모드**면 **내 컴퓨터의 Claude 도구 일부까지** 쓸 수 있습니다.

**원격 머신 요구사항**

| 항목 | 요구사항 |
|---|---|
| 플랫폼 | Linux·macOS·Windows(x86_64·arm64), Claude Code 시스템 요구사항 충족 |
| SSH 서버 | **SFTP 활성화 필수**(일부 기능·연결에 필요). 없으면 **이미지·문서 미리보기, 파일 첨부, diff 보기, 데스크톱 플러그인 사용 불가**. Windows 컴퓨터에서 **Desktop 내장 SSH 클라이언트**를 쓰면 **SFTP 없이는 연결 자체가 안 됨** |
| 홈 디렉터리 | **약 1GB 여유**, **`noexec` 아닌 파일시스템** — Claude Code가 **`~/.claude/remote/`** 에서 실행되고, 첫 연결 시 Desktop이 **Claude Code와 헬퍼 프로그램을 설치** |
| 셸 | 계정 셸이 **SSH로 보낸 명령을 실행**할 수 있어야 함 |
| 네트워크 | Claude Code가 요구하는 네트워크 접근. Linux에서 프록시·CA 인증서가 필요하면 **SSH 세션용으로 설정** |

**연결 절차(원문 7단계)**

1. Code 탭 → **환경 선택기**(툴팁 **Runs on**/**Environment**) → **Other machines** → **Add SSH connection**
2. **SSH host** 에 터미널에서 `ssh` 뒤에 치는 값(`~/.ssh/config`의 이름 또는 `user@hostname`). 포트·키 파일은 **SSH port**·**SSH key (optional)** 에 입력
3. (선택) **Worktree folder** — 새 세션이 worktree를 쓸 때 만들 위치(예: `~/worktrees`). **Windows 원격 머신에서는 무시**되고 프로젝트 폴더 안에 만듭니다
4. **Test connection** — `Connect to SSH host?`(신뢰하는 호스트만 **Connect**), **`Connect to <host> for the first time?`(호스트 키 확인 후 Trust and connect)**, 로그인 프롬프트(비밀번호·키 passphrase·일회용 코드). `Connection failed`면 문제 해결 문서로
5. **Choose folder** → **Select remote folder** 로 코드 폴더 선택
6. `Trust this workspace?` → 신뢰하면 **Trust workspace**
7. 프롬프트에 작업을 입력하고 **Enter**

**호스트 키 확인 절차(원문 강조)**

- 지문은 **연결을 통해 받지 말고, 머신 자체에서** 확인합니다. 관리자는 **관리자에게 물어보고**, 직접 관리하면 **`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`**(ECDSA·RSA는 이름만 교체)를 **콘솔 또는 이미 신뢰하는 연결**에서 실행합니다.
- **지문이 일치할 때만** **Trust and connect**/**Trust new key**(터미널은 `yes`). 다르거나 확인할 수 없으면 **연결하지 않습니다**(`Cancel`/`no`).
- 타이틀이 `Connect through <jump host> for the first time?` 면 **그 키는 점프 호스트의 것**입니다.

**SSH config·키·점프 호스트**

- (Windows 일부 예외를 빼면) Desktop은 **내 컴퓨터의 `ssh` 프로그램을 실행**하므로 **SSH config·키·에이전트·점프 호스트를 그대로** 씁니다. **`IdentityFile`·`CertificateFile`·`ProxyCommand`·`ProxyJump`, Kerberos 로그인**도 동작합니다.
- Windows에서 **Claude 계정으로 로그인**하고 **Microsoft Store 설치본**이거나 **Microsoft OpenSSH 9.4 미만**이면 **내장 SSH 클라이언트**를 씁니다. 이 클라이언트는 **`ProxyJump`·Kerberos·SSH 인증서를 지원하지 않습니다.**
- **포워딩**: Desktop은 원격 머신 연결에서 **agent·port·X11 포워딩을 모두 끕니다**(SSH config 설정과 무관). 단 **`ProxyCommand`가 `ssh`를 실행하는 경우**, **점프 호스트의 `GSSAPIDelegateCredentials`**, **`ControlMaster` 공유 연결**은 설정을 따를 수 있습니다(관리 문서에 정리).
- **`RemoteCommand`는 실행하지 않습니다.** 컨테이너 진입에 쓰고 있었다면 문제 해결 문서의 "Sessions in a container"를 봅니다.

**Desktop의 플러그인·커넥터·MCP를 SSH 세션에서 쓰기**

| 구분 | 동작 |
|---|---|
| 플러그인·스킬 | 세션 시작 때마다 **user-scope 플러그인 대부분**과 **Claude 계정의 플러그인·스킬 대부분**을 원격의 **`~/.claude/remote/plugins/`** 로 복사. **복사하지 않은 플러그인은 세션에 목록으로 표시**됩니다 |
| 커넥터 | 작업이 커넥터를 호출하면 **Desktop이 연결돼 있어야** 함(호출이 보통 **내 컴퓨터의 Desktop을 경유**) |
| `claude_desktop_config.json`의 MCP | **대부분 원격 머신에서 시작**하므로 **그 서버들이 실행하는 명령을 원격에 설치**해야 합니다 |
| 복사하지 않는 것 | **`~/.claude/skills/`·훅·설정·`~/.claude.json`/`.mcp.json` MCP·Git 자격증명** — 원격에 직접 설정하고 **새 세션** 시작 |
| ⚠️ 시크릿 | Desktop은 **복사본을 마스킹하지 않습니다**(예: 플러그인의 `.mcp.json` 안 시크릿도 그대로). **MCP 서버 인자와 `MCP_` 접두 환경변수도 원격에 그대로** 전송 |

**작업을 계속 돌리기(오래 걸리는 작업)**

- 노트북을 닫거나 Desktop을 종료해도 **원격에서 작업이 계속**됩니다. 단 **Desktop이 연결된 상태에서 세션을 보관(archive)·삭제하면 작업이 멈추고**, **원격 머신이 재시작**해도 멈춥니다.
- **Linux**: systemd-logind의 **`KillUserProcesses=yes`** 가 사용자에게 적용되면 SSH 연결이 끊길 때 프로세스가 종료됩니다 → 관리자에게 **예외(`KillExcludeUsers`)** 요청.
- **Windows 원격**: SSH 서버가 **연결이 끊긴 뒤 프로그램이 살아남는 것을 허용**하지 않으면 **Desktop을 연결한 채로** 둡니다.
- **밤샘 작업**: 원격의 Claude Code **로그인이 유지**되어야 합니다. Desktop이 **최대 30일 로그인**을 줄 수 있지만 **모든 플랜·조직에 해당하지 않고, 남은 시간을 Desktop이 표시하지 않습니다.**
  - **6시간 이하 작업**: 마지막 메시지를 보내고 **Claude가 응답을 시작할 때까지 기다립니다**(6시간 미만이면 갱신 가능 → 갱신 후 최소 6시간).
  - **6시간 초과 작업**: **Desktop을 연결한 채로 유지**(뚜껑 열고, 절전 해제, 온라인). **원격·점프 호스트는 프롬프트 없는 로그인**이어야 자동 재연결됩니다.
  - **끊기면 안 되는 작업은 클라우드 세션**을 씁니다.
- **끊기 전 준비**: Desktop을 **미리 업데이트**(작업 중 업데이트되면 재연결이 안 될 수 있음), **권한 프롬프트 줄이기**(Auto mode 또는 원격 `~/.claude/settings.json`의 허용 규칙), **`permissions.denyInsteadOfPrompting: true`**(v2.1.319 이상, 묻지 않고 거부), **worktree 없이 시작**(끊긴 동안 편집 실패 가능), 폴더 제한 조직은 **연결 유지**, **워크플로**·**커넥터** 사용 시 연결 유지, **로그인 노드 대신 특정 머신 호스트명** 저장.

---

## 7. 새 문서 ② — `Troubleshoot SSH sessions in Claude Desktop` (desktop-ssh-troubleshooting.md)

원칙: **메시지에 안내가 있으면 그대로 따르고**, 없거나 반복되면 **메시지 제목으로 이 문서를 찾습니다.** `Blocked by policy`나 조직 설정 관련 메시지는 **관리자에게 메시지와 관리 문서 링크를 전달**합니다.

**연결 실패 메시지 → 원인 → 조치**

| 메시지(예) | 의미 | 조치 |
|---|---|---|
| `Host did not respond`, `<host> didn't respond in time`, `Host unreachable`, `Host name not found`, `Connection refused`, `Connection timed out`, `SSH handshake failed` | 컴퓨터가 **SSH 연결을 열지 못함** | 30초 넘게 걸리거나 점프 호스트·`ProxyCommand` 경유면 **`ConnectTimeout`** 절차. 아니면 **터미널에서 같은 `ssh` 시도** |
| `SSH key not accepted`, `Check your username and SSH key for <host>` | **로그인 거부** | 연결 설정의 **SSH host**를 `user@hostname` 또는 config 이름으로, **SSH key**를 `-i`로 넘기는 키 파일로 수정 |
| `Password or code not accepted`, `Sign in to <host> again` | 인증 실패 | **다시 로그인** |
| `Proxy or jump host didn't connect`, `Check the proxy or jump host for <host>` | 점프·프록시 실패 | **View details**로 출력 확인. `ProxyCommand`를 **`ProxyJump`** 로 바꾸거나 **`ssh -W %h:%p`** 형태로 재작성 |
| `Connecting to <host> timed out` | 기본 `ssh` 타임아웃 30초 초과 | `~/.ssh/config`의 해당 `Host`에 **`ConnectTimeout`**(점프·프록시 90초 초과 권장, 예시 120) → **Desktop 재시작**. 단 원격이 **휴대폰 승인**을 기다리면 최대 **75초** 안에 승인 |
| `Host key changed or not trusted`, `SSH host key verification failed` | **호스트 키 변경·미신뢰** | **Review new key**로 지문 비교 후 **Trust new key**, 불일치면 **Cancel**. 버튼·명령이 없으면 **터미널에서 `ssh`로 확인** |

**터미널로 확인하는 절차(원문)** — 연결 설정의 값으로 **`ssh -v -i <키> -p <포트> <host>`** 를 실행합니다(Windows는 PowerShell, Git Bash·WSL의 `ssh`는 Desktop이 쓰지 않음). 결과별 분기: 연결됨 → **터미널에서만 되는 설정**인지 확인 / 호스트 키 경고 → 지문 비교 후 판단(일치하면 `Offending ... key in <file>:<line>` 줄을 삭제) / PowerShell에 `ssh` 없음 → Microsoft OpenSSH 설치 / `ssh`도 실패 → **출력물을 관리자에게 전달**.

**세션 중 오류 카드**

| 카드 | 의미 | 조치 |
|---|---|---|
| `Session was interrupted` | 세션 중단(원격 Claude Code 프로세스 종료 등) | **Try again** 또는 `continue` |
| `<host> doesn't have this conversation` | 원격 `~/.claude/projects/` 의 **대화 기록을 못 찾음** | 기록을 복원(예: 홈 마운트) 후 **Try again**. **Start fresh** 는 이전 대화로 돌아갈 수 없음 |
| `Lost connection to Claude Code on <host>` | 원격 작업 진행 여부 **불명** | **두 번 실행되면 안 되는 작업**이면 원격에서 완료 여부를 먼저 확인. **Continue here anyway** 는 작업을 반복할 수 있음. 원격에서 **`claude --resume` 금지** |
| `Couldn't access this folder`(macOS 원격) | macOS가 **`~/Desktop`·`~/Documents`·`~/Downloads`** 로 SSH 로그인을 막음 | 프로젝트를 다른 폴더로 옮기거나, 관리자가 **원격 로그인 전체 디스크 접근 허용** 설정(모든 원격 사용자에게 디스크 전체 접근을 준다는 점 주의) |

**로그인 후 원격 설정 실패** — `Remote setup failed`, `Couldn't set up Claude Code on <host>` 등. **`[CLI_UNRESPONSIVE]`** 는 1분 뒤 재시도, **`[LINE_NOT_RUN]`** 은 메시지가 지목한 점검을 수행하고 **`ForceCommand` 래퍼·명령 필터·세션 기록기**가 Desktop 명령을 막고 있으면 **계정 명령은 여과 없이 통과**하도록 관리자에게 요청.

---

## 8. 새 문서 ③ — `Manage SSH sessions for your organization` (desktop-ssh-admin.md)

**원칙**: SSH 세션 제어는 **Claude Code의 관리 설정(managed settings)** 으로 합니다. **어디서 실행되는지 제한**하려면 **사용자 컴퓨터**에, **훅 강제**는 **원격 머신**에 배포합니다.

**관리 설정 키 3+1**

| 키 | 역할 | 주의 |
|---|---|---|
| **`sshHostAllowlist`** | Desktop이 연결할 수 있는 **호스트명 패턴 목록**. `ssh -G`가 출력하는 `hostname`이 어떤 패턴과도 맞지 않으면 **연결 거부**. **점프 호스트도 목록에 있어야** 함 | **`[]`(빈 배열)이면 SSH 세션 전면 차단**. **네트워크 이그레스 통제가 아니라 "연결 대상" 통제** — CLI·IDE 확장은 이 키를 읽지 않고, **세션 안에서 Claude가 Bash로 실행하는 `ssh`** 도 제한하지 않으며, **`ProxyCommand`가 연결하는 대상**까지 허용됨 |
| **`sshConfigs`** | **전 직원 공용 SSH 연결 배포**(예: `id`·`name`·`sshHost`) | 배포해도 **사용자가 자기 `~/.claude/settings.json`에 추가**할 수 있으므로 **제한이 아님**. 제한은 `sshHostAllowlist`로 |
| **`disableDesktopLocalSessions`** | **로컬 세션 끄기**(Claude Desktop v1.37937.0 이상). **자기 컴퓨터로 돌아오는 SSH 연결**도 거부 | **CLI·Cowork·Cowork 예약 작업·클라우드 세션**에는 적용되지 않음(클라우드 세션은 **Admin console** 설정으로) |
| **`sshHostCommands`** | **명령으로 원격 머신 생성** — 환경 선택기에 **Create <이름>** 항목이 생기고, 명령이 출력한 호스트로 연결 | **Desktop은 머신을 중지·삭제하지 않음**(계속 과금될 수 있음). 명령은 **터미널·입력 없이** 실행되고 **10분 후 강제 종료**. **서버 관리 설정에서는 무시**됨 → **MDM·관리 설정 파일**에 배포 |

**설정을 두는 위치**

- **`sshConfigs`·`sshHostAllowlist`·`disableDesktopLocalSessions`** → **사용자 컴퓨터의 Claude Code 관리 설정**. MDM 정책이 있으면 그쪽(**macOS `com.anthropic.claudecode`**, **Windows `HKLM\SOFTWARE\Policies\ClaudeCode`**), 없으면 관리 설정 파일(예: macOS `/Library/Application Support/ClaudeCode/managed-settings.json`).
- **한 컴퓨터에 MDM 정책과 파일이 함께 있으면**, MDM에 정책 키를 하나라도 넣은 경우 Desktop은 **파일 쪽 SSH 키를 무시**합니다 → **정책에 넣습니다.**
- **서버 관리 설정**을 쓰는 조직은 **서버와 각 컴퓨터 양쪽**에 넣습니다. **`sshHostAllowlist`를 서버에만 두면, 조직 설정을 아직 받지 않은 Desktop이 아무 호스트나 허용**할 수 있습니다.
- **Desktop의 디바이스 관리 정책**(Claude Code MDM과 별개)에는 넣지 않습니다 — **Claude 계정 사용 시 Desktop이 무시**합니다.

**적용 확인(원문 절차)** — Desktop 재시작 → Code 탭 환경 선택기에서 ① 배포한 연결 이름이 **SSH/Other machines** 아래 보이는지, ② `disableDesktopLocalSessions: true`면 **테스트 컴퓨터가 회색이거나 목록에 없는지**, ③ `sshHostAllowlist: []`면 **저장된 연결이 없고 Add SSH connection이 사라졌는지**. 그리고 **목록에 없는 호스트로 Test connection** → **`Connection failed: Blocked by policy`** 가 나와야 적용된 것입니다.

**원격 머신에 남는 것(감사·보안 검토용)**

| 경로 | 내용 |
|---|---|
| `~/.claude/remote/srv/` | 헬퍼 프로그램 `server`(버전별 폴더) |
| `~/.claude/remote/ccd-cli/` | Claude Code(버전별 파일) |
| `~/.claude/remote/run/` | 헬퍼 소켓·로그, **Desktop이 헬퍼에 제시하는 토큰** |
| `~/.claude/remote/plugins/` | **Desktop이 복사한 플러그인·스킬·MCP 값** |
| `~/.claude/uploads/` | 메시지 첨부 |
| `~/.claude/` · `~/.claude.json` | 세션 트랜스크립트 등 Claude Code 데이터 |

- 설치는 **`sudo` 없이** 해당 사용자 권한으로 수행됩니다. **헬퍼는 네트워크 포트를 열지 않지만**, Claude Code와 그 자식 프로세스는 열 수 있습니다. 소켓은 **mode 600 / 폴더 700** 이라 root 외 다른 사용자는 접속 불가.
- **프로세스 수명**: Desktop이 **30일간 연결하지 않으면** 헬퍼가 멈추고 **그 아래 Claude Code 프로세스를 모두 종료**합니다. 그보다 빨리 끝나는 경우 — **로그아웃 시 `KillUserProcesses`**, **조직이 정한 무연결 시간 제한**, **사용자가 세션을 보관(archive)할 때**.
- **제거 절차**: Desktop 종료 → **`pgrep -fl "$HOME/.claude/remote/"`** 로 확인 → Claude Code들부터 `kill`(계속 확인) → `server`(헬퍼) `kill` → **백그라운드에 남은 프로그램 `ps -u "$(id -u)" -f`** 로 확인·종료 → **`~/.claude/remote/` 삭제**.

**로그인 길이와 오프보딩**

| 항목 | 내용 |
|---|---|
| 로그인 길이 | Claude 계정 사용 시 Desktop이 **최대 30일**(또는 **조직의 세션 길이**가 더 짧으면 그 값) 로그인. **Code 탭 자체 로그인은 조직 설정과 무관하게 최대 30일** |
| 지원 범위 | **모든 플랜·조직이 원격 로그인을 받지 않고, 누가 받았는지 목록으로 볼 수 없음** → **최대 30일로 가정해 계획** |
| ⚠️ 자격증명 위치 | **자격증명은 원격 머신에 보관**되므로 **머신 관리자나 그 로그인을 공유하는 사람이 읽을 수 있음** → **사람마다 별도 계정** |
| 세션 길이 단축 | **Organization settings > Organization and access > Security > Shortened session length**(Code 탭 로그인은 줄지 않음). **이미 만들어진 로그인은 그대로**일 수 있어 **Sign out everywhere** 필요 |
| 로그인 종료 | **Members > 행 메뉴 > Sign out everywhere**, 또는 **멤버 제거**. SCIM 관리면 **IdP에서 삭제·비활성·역할 그룹에서 제외** → 보통 몇 분 내 종료 |

**조직 정책 강제**

- **서버 관리 설정을 못 받는 SSH 세션 거부**: 원격 머신 관리 설정에 **`forceRemoteSettingsRefresh: true`**(프록시가 필요하면 먼저 설정) 또는 **`allowedProviders: ["anthropic"]`**(Bedrock 등 다른 제공자 세션 차단). 단 **설정을 가져오지 않는 자격증명** 세션은 여전히 시작될 수 있습니다.
- **훅 강제**: SSH 세션의 Claude Code는 **원격 머신의 관리 설정**을 읽으므로 **훅 정책은 원격에** 둡니다. **`allowManagedHooksOnly: true`** 로 **조직이 배포한 훅만** 실행. **서버 관리 설정·MDM이 있으면 최상위 소스만 적용**되므로, 모든 소스를 합치려면 **`managedSourcesBehavior: "merge"`**, Desktop 자체 정책의 제한을 유지하려면 **`parentSettingsBehavior: "merge"`** 를 함께 설정합니다.
- **플러그인 훅을 원격에서 막기**: Desktop이 **일부 플러그인의 훅을 복사하지 않으므로**, 플러그인 훅을 **원격 관리 설정에 직접 정의**해야 합니다. 이때 **스크립트 복사 → `CLAUDE_PLUGIN_ROOT`·`CLAUDE_PLUGIN_DATA`·`CLAUDE_PLUGIN_OPTION_<KEY>` 변수 치환 → 시크릿은 파일로 분리(스크립트·훅 명령에 노출 금지) → 프로그램은 전체 경로로 → 폴더는 관리자만 쓰기** 로 준비하고, **마커 파일로 테스트**한 뒤 **`"onFailure": "block"`** 을 추가합니다. 원문 경고: **사용자 로그인으로 실행되므로 완전한 변조 방지는 아니며, 확실한 경계는 머신 자체 계정·권한**입니다.
- **`sshHostCommands` 운영 주의**: 명령은 **stdout에 호스트만**(`host`·`user@host` 한 줄 또는 `{"sshHost": ..., "sshPort": ...}` JSON) 출력하고 **exit 0**. **호스트명을 재사용하는 도구**라면 `StrictHostKeyChecking`을 켜고 `known_hosts`를 유지하지 않으면, **사용자가 보낸 메시지가 새 머신으로 갈 수 있습니다.** 머신을 지우기 전에 사용자가 **세션 보관 → 연결 교체/제거 → Desktop 재시작** 순으로 정리해야 합니다.
- **SSH 링크 공유**: `claude://code/new?ssh_host=<host>&ssh_port=2222&ssh_folder=/srv/payments&q=<프롬프트>` (Desktop v2.110.0 이상). **확인 프롬프트를 거치고**, 프롬프트는 **자동 전송되지 않으며**, **`sshHostAllowlist`를 우회하지 못합니다.**

---

## 9. 실무 포인트

- **2.1.347은 "기능 릴리스"가 아니라 "정책 릴리스"로 봐야 합니다.** Added 20건보다 **파괴적 변경 5건**이 조직에 미치는 영향이 큽니다. 특히 **B3(`xargs` + `Bash(rm *)`)과 B4(SDK·GitHub Actions 권한)** 는 **자동화가 조용히 거부로 바뀌는** 유형이라, 릴리스 노트만 보고 넘기면 **CI가 밤에 멈춥니다.**
- **B2(TLS)는 프록시 조직의 숨은 지뢰입니다.** 사내 TLS 검사 프록시의 루트 CA가 **`basicConstraints CA:TRUE`가 아니거나 용도 제한(OBSOLETE 등)이 붙어 있으면** 연결이 거부됩니다. **인증서 재발급 → 구 사본 제거 → 소수 PC 테스트** 순서로 진행합니다.
- **B1(`CLAUDE_CONFIG_DIR`)은 "지침이 사라진" 형태로 나타납니다.** 오류가 아니라 **Claude가 사내 규칙을 갑자기 무시하는** 증상이므로, 관리 설정을 배포한 팀은 **`@~/.claude/CLAUDE.md` 링크와 `rules` 연결**을 배포물에 함께 넣습니다.
- **`ctrl+x y` / `ctrl+x o`를 팀 문서에 적어 둡니다.** auto mode가 막았을 때 **Claude가 멈춰 있는데 이유를 모르는** 상황이 줄어듭니다. `y`는 **항상 허용**이므로 **무엇을 항상 허용하는지** 확인하는 습관이 필요합니다.
- **`rm` 안전 검사는 "스크립트에도 적용"이 핵심입니다.** 홈·디스크·최상위 시스템 폴더 삭제를 막지만, **self-hosted runner와 임시 설정 폴더에서는 꺼진다**는 예외를 함께 기억합니다. Bazel을 쓰는 팀은 **`PATH` 관련 설정**(Changed 12번)도 같이 손봐야 합니다.
- **SSH 세션은 "노트북을 닫아도 도는 작업"의 답이지만, 로그인 만료가 진짜 한계입니다.** Desktop이 **남은 로그인 시간을 표시하지 않으므로**, 6시간 초과 작업은 **연결 유지 + 프롬프트 없는 재연결**을 전제로 잡고, **끊기면 안 되는 작업은 클라우드 세션**으로 보냅니다.
- **원격 머신을 "내 PC의 연장"으로 취급하면 시크릿이 샙니다.** 플러그인 복사본은 **마스킹되지 않고**, MCP 인자·`MCP_` 환경변수는 **그대로** 갑니다. **개발 서버라도 신뢰 경계**를 긋고, `.mcp.json`·환경변수에서 토큰을 뺍니다.
- **`sshHostAllowlist`는 "네트워크 차단"이 아닙니다.** CLI·IDE 확장, 세션 안 Bash의 `ssh`, `ProxyCommand`가 우회로가 될 수 있으므로, **강한 경계가 필요하면 네트워크·제로트러스트 통제와 함께** 씁니다.
- **서버 관리 설정만 믿지 않습니다.** 조직 설정을 아직 받지 않은 Desktop은 **아무 호스트나 허용**할 수 있어, **허용목록은 각 컴퓨터에도** 배포해야 합니다.
- **오프보딩은 "계정 제거"로 끝나지 않습니다.** 원격 머신의 **`~/.claude/remote/`와 Claude Code 로그인 자격증명**이 남습니다. **Sign out everywhere → 원격 프로세스·파일 정리 → (필요 시) 기기 초기화**까지 묶어 절차서에 넣습니다.

---

## 10. 원문 링크

- 체인지로그(2.1.347): https://code.claude.com/docs/en/changelog.md · GitHub 원본: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt
- SSH 세션 사용 안내: https://code.claude.com/docs/en/desktop-ssh.md
- SSH 세션 문제 해결: https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md
- 조직용 SSH 세션 관리: https://code.claude.com/docs/en/desktop-ssh-admin.md
- 서드파티 제공자용 SSH 가이드: https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions
- Desktop 앱 레퍼런스: https://code.claude.com/docs/en/desktop.md
- 관리 설정: https://code.claude.com/docs/en/managed-settings.md · 서버 관리 설정: https://code.claude.com/docs/en/server-managed-settings.md
- 설정 레퍼런스(`sshHostAllowlist`·`sshConfigs`·`disableDesktopLocalSessions`·`sshHostCommands`·`permissions.denyInsteadOfPrompting`): https://code.claude.com/docs/en/settings-reference.md
- 네트워크 구성: https://code.claude.com/docs/en/network-config.md
- 플러그인 설치 범위: https://code.claude.com/docs/en/plugins/install.md
- 직전 정리: `일반자료/2026/12/15/Claude_Code_공식문서_업데이트_2026-12-15.md` (마켓플레이스 정리·HIPAA 통합 구성·Communications kit 이관)
