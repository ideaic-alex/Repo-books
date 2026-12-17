# Claude Code 공식문서 업데이트 — 2026-12-17 · Claude Code v2.1.348 릴리스(Added 10·Changed 15·개선 7·버그픽스 72) · 문서 목록 다국어 인덱스 227→230페이지

### 앤트로픽 〈Claude Code 체인지로그 · 공식문서 목록(llms.txt)〉 2026-12-17 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **체인지로그에 v2.1.348(2026-12-15) 릴리스 1건**이 올라오고, **문서 목록(llms.txt)에서 다국어 인덱스 페이지 수(227→230)와 설명 2건이 갱신**되었습니다. 릴리스는 **Added 10건 · Changed 15건(파괴적 변경 4건은 모두 self-hosted runner) · 개선 7건 · 버그픽스 72건**입니다. 실무에서 먼저 볼 것은 **① auto memory의 `MEMORY.md`가 더 이상 "반드시 따라야 하는 지침"으로 제시되지 않는 변경 → 엄격한 규칙은 `CLAUDE.md`에 배치**, **② Claude 로그인 상태의 OpenTelemetry 데이터에 서드파티 플러그인·스킬 이름이 포함 → `OTEL_LOG_TOOL_DETAILS=0`**, **③ 2.1.347 회귀 수정 4건(HTTP MCP 도구 유실·게이트웨이 403 베타 헤더·게이트웨이 400/422 중복 전송·재개 세션 400)** 입니다. self-hosted runner를 쓰지 않는다면 **파괴적 변경 4건은 직접 해당 없음**입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | ① Claude Code changelog ② Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/llms.txt |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-17 09:0x 조회 (감지 2026-12-17 00:05 UTC) |
| 원문 분량(체인지로그) | **1,679,941바이트 · 16,709줄 · SHA-256 `a993d9537275921bdd820d99d030d58ef88e633d37c3fb04d32cf55973db59e8`** |
| 직전 비교 기준(체인지로그) | 2026-12-16 스냅샷 — **1,664,621바이트 · 16,589줄 · SHA-256 `234077cc57d7833e044af413985c555c4e4b0e44d61b84094567973bcc1a23f4`** |
| 원문 분량(문서 목록) | **55,494바이트 · 456줄 · SHA-256 `0da3ea61aadd031e1bddd610d0ab8003b7d4230d03ab93c9728a0b8669ff59c1`** |
| 직전 비교 기준(문서 목록) | 2026-12-16 스냅샷 — **55,501바이트 · 456줄 · SHA-256 `965ad74c573d1a024837363f749e1662c120ac0076bf02271709f573516d2d28`** |
| diff(체인지로그) | **+15,320바이트 · +120줄, 삭제 0줄.** 문서 최상단(`**2.1.348**` 블록)에 **릴리스 1건 전체**가 추가되고 나머지는 그대로 |
| diff(문서 목록) | **-7바이트 · 456줄 그대로(13줄 교체).** ① `ship-command` 설명의 "GitHub pull request" → "pull request", ② `tools-reference` 설명의 "permission requirements" → "permission rule formats", ③ 다국어 인덱스 11개 언어 `227 pages` → **`230 pages`**. **새 문서 추가는 없음** |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 포인트"** 로 구분해 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① v2.1.348 릴리스(12/15)** | **Added 10 · Changed 15(파괴적 4) · 개선 7 · 버그픽스 72.** 2.1.347 다음 날 나온 **안정화·후속 개선 릴리스** 성격입니다. | Claude Code 사용자 전체 |
| **② `MEMORY.md` 지침 처리 변경** | auto memory의 `MEMORY.md`가 **더 이상 Claude가 반드시 따라야 하는 지침(instructions it must follow exactly)으로 제시되지 않습니다.** **엄격한 규칙은 `CLAUDE.md`에 둡니다.** | CLAUDE.md·auto memory로 규칙을 관리하는 개발자·팀 |
| **③ OpenTelemetry에 플러그인 이름 노출** | Claude 로그인 상태에서 **비용·토큰·API 요청 데이터에 서드파티 플러그인과 그 스킬 이름**이 붙습니다. **`OTEL_LOG_TOOL_DETAILS=0`** 으로 끕니다. | OTel(모니터링)로 Claude Code를 수집하는 조직 |
| **④ 2.1.347 회귀 수정 4건** | **HTTP MCP 서버 도구 유실**, **게이트웨이·프록시가 새 베타 헤더를 403으로 거부할 때 모든 메시지 실패**, **게이트웨이 400/422에서 같은 메시지 최대 13회 전송**, **게이트웨이 뒤 비-Claude 모델 재개 세션 400**. 2.1.347 사용자는 **2.1.348로 올리면 해소**됩니다. | 2.1.347 사용자, 게이트웨이·프록시 환경, MCP 서버 사용자 |
| **⑤ 파괴적 변경 4건(모두 self-hosted runner)** | ① `--nested-model-access` 동작을 2.1.346 기준으로 되돌림, ② 작업 공간 미신뢰 상태 git 읽기가 대부분의 클론 필터(plain Git LFS 제외)를 건너뜀, ③ 심볼릭 링크된 `.git/index`·`.git/objects`에서 실패·`timeout` 접두 `git ls-remote`·Windows에서 먼저 승인, ④ 자체 `git` 래퍼가 `--exec-path`·`rev-parse`·`config` 허용 및 `PATH`·`GIT_*` 전달 필요 | **self-hosted runner 운영자**, 자체 `git` 래퍼 사용 조직 |
| **⑥ 문서 목록(llms.txt)** | 새 문서는 없고, **한국어 포함 다국어 인덱스가 227→230페이지**로 늘었습니다. `ship-command`·`tools-reference` 설명 문구가 정리되었습니다. | 문서 목록으로 Claude Code 문서를 탐색·수집하는 도구 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **Claude Code에서 "항상 이렇게 해라" 같은 엄격한 규칙을 auto memory에 맡긴 팀** | **`MEMORY.md`는 더 이상 반드시 따라야 하는 지침으로 제시되지 않습니다.** 반드시 지켜야 할 규칙은 **`CLAUDE.md`(또는 `CLAUDE.local.md`·관리 설정 `CLAUDE.md`)로 옮깁니다.** auto memory에는 학습·패턴·선호 기록만 둡니다. |
| **Claude Code OTel(OpenTelemetry) 모니터링을 운영하는 조직** | 비용·토큰·API 요청 데이터에 **서드파티 플러그인·스킬 이름이 포함**됩니다. 이름을 빼려면 **`OTEL_LOG_TOOL_DETAILS=0`** 을 설정하고, 대시보드·보존 정책을 재확인합니다. |
| **2.1.347로 게이트웨이·프록시·HTTP MCP·재개 세션을 운용 중인 팀** | **2.1.348로 업데이트**합니다. 2.1.347에서 생긴 회귀 4건이 수정됩니다. |
| **`claude -p`·파이프 자동화에서 `!` 셸 줄이 들어간 스킬·명령을 쓰는 팀** | 파이프 인자가 **단순 한 단어를 넘으면 `!` 셸 줄을 Claude가 직접 실행**합니다. **신뢰하는 인자만 프롬프트로 전달**하도록 스킬·명령을 점검합니다. |
| **`.credentials.json`을 마운트한 컨테이너에서 Claude Code를 쓰는 팀** | 컨테이너에서 로그아웃하면 **호스트도 로그아웃되고 저장된 플러그인 시크릿이 지워집니다.** 컨테이너 안 로그아웃 절차에 주의합니다. |
| **Claude 유료 플랜 대화를 Console API 키로 이어서 쓰던 사용자** | VS Code·`claude -p`가 **플랜 대화를 Console API 키로 이어가기 전에 멈춥니다.** 계속하려면 VS Code는 **`/fork`**, `claude -p`는 **`--fork-session`** 또는 **`--allow-account-switch`** 를 씁니다. |
| **self-hosted runner 운영자** | 파괴적 변경 4건을 확인합니다 — **`--nested-model-access`**, **클론 필터 건너뜀(diff 오류·잘못된 편집 가능, 부분 클론은 전체 fetch)**, **심볼릭 링크 `.git/index`·`.git/objects` 거부**, **자체 `git` 래퍼 요구사항**. |

---

## 1. 이번 변경 개요

- **감지 방식**: 체인지로그·문서 목록 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교.
- **변경 성격**: **① 체인지로그 릴리스 1건 추가(2.1.348, 2026-12-15)**, **② 문서 목록의 기존 줄 13개 교체(새 문서 없음)**.
- **분량 변화**: 체인지로그 1,664,621 → **1,679,941바이트(+15,320)**, 16,589 → **16,709줄(+120)**. 문서 목록 55,501 → **55,494바이트(-7)**, 456줄 그대로.
- **직전과의 관계**: 2.1.347(12/14, Added 20·Changed 20·버그픽스 62)이 **대규모 기능·정책 릴리스**였고, 2.1.348은 그 **다음 날 나온 후속 릴리스**로 **2.1.347 회귀 4건 수정 + UI·입력·자동화 세부 개선 72건**을 담았습니다.
- **문서 목록**: 새 문서는 없지만, **다국어 인덱스가 11개 언어 모두 227→230페이지**로 늘었습니다 — 번역 문서 3종이 늘어난 것입니다(영문 항목 수 변동 없음).

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| 체인지로그 최상단 | `**2.1.348**` / `December 15, 2026` 블록 **1개 삽입**(Added 10 · Changed 15 · 7 improvements · 72 bug fixes) |
| 문서 목록 `ship-command` | "open a **GitHub** pull request" → "open a pull request" |
| 문서 목록 `tools-reference` | "including permission **requirements**" → "including permission **rule formats**" |
| 문서 목록 다국어 인덱스 11종 | `227 pages` → `230 pages` (프랑스어·독일어·이탈리아어·일본어·스페인어·한국어·중국어 간체·중국어 번체·러시아어·인도네시아어·브라질 포르투갈어) |

---

## 2. 릴리스 2.1.348 (2026-12-15) — **Added 10건**

| # | 항목 | 내용 |
|---|---|---|
| 1 | **`UserPromptSubmit` 훅 `attachments`** | 훅 입력에 `attachments`가 추가되어, 프롬프트와 함께 보낸 **이미지와 문서**가 들어갑니다. 각 이미지에는 **파일 경로**가 붙습니다. |
| 2 | **전체화면 텍스트 선택·링크 열기 키** | 빈 프롬프트에서 **`Shift+Left`** 로 선택 커서를 띄우고, **`Ctrl+]`** 로 커서 아래 링크를 엽니다. |
| 3 | **`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`** | 이 환경변수를 설정하면 **`claude -p`가 손상된 `~/.claude.json`을 최신 정상 백업에서 복원**하고, 종료하지 않고 진행합니다. |
| 4 | **관리형 훅 실패 경고(`claude -p`)** | 관리형 훅이 실행되지 못하거나 타임아웃·잘못된 JSON을 반환했는데도 `claude -p`가 계속 진행하면 **stderr에 경고**합니다(Windows에서는 터미널의 텍스트 출력일 때만). |
| 5 | **스크린 리더 모드 권한 프롬프트 메모** | 권한 프롬프트에 **메모(note) 필드**가 추가됩니다. 옵션을 고른 뒤 **Tab**을 누릅니다. |
| 6 | **Windows: 홈 폴더 `rm` 검사** | Git Bash 명령에 **직접 입력한** 홈 폴더 `rm`을 거부합니다. 단 **스크립트·`bash -c`·PowerShell** 안에서는 적용되지 않습니다. |
| 7 | **self-hosted runner: 오케스트레이터 메트릭** | **모든 `spawn-runner` 훅 슬롯이 바쁜 시점**과 **Anthropic에 보고하지 못한 실패**를 보여주는 메트릭이 추가되었습니다. |
| 8 | **[VS Code] Bash 변경 파일을 Review Session Changes에** | auto 또는 bypass 권한 모드에서 Claude가 **Bash 명령으로 바꾼 파일**이 **Review Session Changes**에 표시됩니다(Git 저장소만). |
| 9 | **[Claude Code on the web] Copy conversation 버튼** | 일부 클라우드·Remote Control 세션에 **Copy conversation** 버튼이 생겼습니다. 긴 대화를 복사할 때 일부 메시지가 빠지는 경우에 제공됩니다. |
| 10 | **[Claude Code on the web] `/memory`** | 일부 클라우드 세션에서 `/memory`를 쓸 수 있으며, **세션이 로드한 `CLAUDE.md` 파일**을 보여줍니다. |

---

## 3. Changed 15건 — **파괴적 변경 4건 포함**

### 3.1 파괴적 변경(breaking) 4건 — 모두 self-hosted runner

| # | 변경 | 무엇이 달라지나 | 조치 |
|---|---|---|---|
| B1 | **`--nested-model-access`** | **2.1.346처럼 동작하도록 되돌렸습니다** — **서버 관리 설정(server-managed settings) 또는 Anthropic 관리 git** 아래에서는 **중첩 모델 접근 없음**. | 중첩 모델 접근을 기대하고 있었다면 서버 관리 설정·Anthropic 관리 git 환경을 확인합니다. |
| B2 | **작업 공간 미신뢰 상태의 git 읽기 — 클론 필터** | **plain Git LFS를 제외한 대부분의 클론 필터를 건너뜁니다.** 그 결과 **diff가 실패하거나 잘못된 편집(false edits)을 표시**할 수 있습니다. **부분 클론(partial clone)은 전체 fetch**가 필요할 수 있습니다. | 저장소 필터(예: `nbstripout`, LFS 계열 필터)가 걸린 저장소는 **전체 fetch** 후 시작합니다. diff 결과를 그대로 신뢰하지 않습니다. |
| B3 | **위 git 읽기의 심볼릭 링크·`git ls-remote` 처리** | **심볼릭 링크된 `.git/index` 또는 `.git/objects` 항목에서 실패**합니다. 또한 **`timeout` 같은 접두어 뒤의 `git ls-remote`** 와 **Windows**에서는 **먼저 승인을 묻습니다**. | `.git/index`·`.git/objects`가 심볼릭 링크면 실제 디렉터리로 바꾸거나 예외 절차를 문서화합니다. 자동화가 먼저 승인을 받도록 프롬프트 처리·타임아웃을 점검합니다. |
| B4 | **자체 `git` 래퍼 요구사항** | 위 git 읽기가 **자체 `git` 래퍼**에 요구하는 것이 생겼습니다 — **`--exec-path`, `rev-parse`, `config`를 허용**하고 **`PATH`와 `GIT_*` 변수를 전달**해야 합니다. | 사내 `git` 래퍼를 쓰는 self-hosted runner 조직은 래퍼의 허용 목록과 환경변수 전달을 갱신합니다. |

### 3.2 우리 워크플로우와 직접 관련된 변경 (파괴적 라벨 외)

| # | 항목 | 내용 |
|---|---|---|
| ★ | **auto memory `MEMORY.md`의 지침 처리** | **auto memory의 `MEMORY.md`가 더 이상 Claude에게 "반드시 정확히 따라야 하는 지침"으로 제시되지 않습니다.** 원문은 **엄격한 규칙은 `CLAUDE.md`에 두라고** 명시합니다. |
| ★ | **OpenTelemetry 데이터에 플러그인·스킬 이름** | Claude 로그인 상태에서 **비용·토큰·API 요청 데이터**에 **서드파티 플러그인과 그 스킬 이름**이 붙습니다. 이름을 빼려면 **`OTEL_LOG_TOOL_DETAILS=0`**. |
| ★ | **`claude -p`·파이프 실행: `!` 셸 줄** | 파이프 인자를 쓰는 스킬·명령에서 **`!` 셸 줄이 단순 한 단어를 넘으면 Claude가 직접 실행**하도록 남겨집니다. **신뢰하는 인자는 프롬프트로 전달**합니다. |
| ★ | **컨테이너 로그아웃의 범위** | **`.credentials.json`을 마운트한 컨테이너**에서 로그아웃하면 **호스트도 로그아웃**되고 **호스트에 저장된 플러그인 시크릿도 지워집니다.** |
| ★ | **Claude 플랜 대화의 Console API 키 전환 차단** | **VS Code·`claude -p`** 에서 Claude 플랜의 대화가 **Console API 키로 계속되기 전에 멈춥니다.** 계속하려면 VS Code는 **`/fork`**, `claude -p`는 **`--fork-session`** 또는 **`--allow-account-switch`**. |
| 1 | **`/code-review`(터미널·클라우드)** | **Opus 5.5·Fable**(max effort 미만)에서 **놓친 버그를 찾고 사소한 발견은 숨깁니다.** 사소한 항목까지 보려면 `--include-nits`, 기존 문제까지 보려면 `--include-pre-existing`. |
| 2 | **샌드박스·클라우드·Remote Control의 diff 뷰** | 저장소의 **자체 git 필터가 내용을 바꾸는 파일**(예: `nbstripout` 적용 노트북)은 **diff 뷰에 내용을 표시하지 않습니다.** |
| 3 | **Artifact 도구 게시 한도** | 페이지·파일 게시 한도가 **23 MiB**로 늘었습니다(페이지·텍스트 파일 16 MiB, 기타 15 MiB에서). |
| 4 | **Mods: `ui.offer`** | **프롬프트 제안이 생성되기 전에도** `ui.offer`가 발생해 모드(mod)가 제안을 거절할 수 있습니다. **`place: "toast"`** 로 맞추면 토스트만 받습니다. |
| 5 | **[VS Code] 로그아웃과 Remote Control** | 로그아웃하면 **열린 대화의 Remote Control도 꺼집니다.** 다시 로그인한 뒤 **`/remote-control`** 로 다시 켭니다. |
| 6 | **[VS Code] 새 룩** | 사용자 메시지가 **오른쪽 말풍선(bubble)** 으로 표시되고, **선택한 코드·터미널 출력·브라우저 탭이 그 안의 칩(chip)** 으로 들어갑니다. |

---

## 4. 개선 7건

| # | 항목 | 내용 |
|---|---|---|
| 1 | **가독성** | **회색 텍스트**와 **라이트 테마의 색상 단어** 대비를 개선했습니다. |
| 2 | **auto mode 차단 후 프롬프트** | **파이프(`\|`)나 `&&`가 들어간 명령**도 **이번 한 번만이 아니라 세션 동안 허용**할 수 있습니다. |
| 3 | **`claude -p`·`dontAsk` 모드** | 권한 규칙이 프로그램은 허용하지만 **`xargs` 경유는 허용하지 않는 경우**, 포기하지 않고 **프로그램을 직접 실행**합니다. |
| 4 | **시작 시간** | **플러그인 스킬이 많은 세션의 시작 시간**을 개선했습니다(특히 느린 디스크). |
| 5 | **Remote Control·클라우드 세션(데스크톱·웹)** | **브랜치가 base보다 얼마나 뒤처졌는지**, **PR에 가져올 새 커밋이 있는지** 표시합니다. |
| 6 | **Windows** | **Git Bash 시작이 10초 넘게 걸리는 느린 PC**에서 Bash 명령 속도를 개선했습니다. 이제 **passphrase가 있는 SSH 키**는 **SSH 에이전트**가 필요합니다. |
| 7 | **[Claude Code on the web] self-hosted 환경 관리자 상세** | **러너가 연결되지 않아 대기 중인 세션**, **시작 실패 후 재시도 대기 중인 세션**을 표시합니다. |

---

## 5. 버그픽스 72건 — 영역별 정리

| 영역 | 건수 | 대표 수정 |
|---|---|---|
| **대화·압축·메모리·되감기** | 5 | `/compact`나 `!` 명령 중 입력한 메시지가 **메시지마다 별도 턴으로 전송**되던 문제 · **2.1.341~2.1.346에서 시작한 대화에서 기억하라고 한 비밀번호·코드를 auto memory가 지우던** 문제 · 압축 직후 재개한 세션이 **이전 파일 백업을 덮어써** 되감기 결과가 틀리던 문제 · 클라우드·Remote Control의 되감기(`/compact` 이전으로 되돌린 것이 재시작 후 풀림, 서버 저장 전인데 완료로 표시) · 파일을 읽는 중 멈췄을 때 **보지 않은 노트북(구버전 모델은 아무 파일)** 덮어쓰기 |
| **auto mode** | 5 | 방금 승인한 계획의 단계를 auto mode가 막던 문제 · `PreToolUse`·`PermissionRequest` 훅이 파일을 언급한다는 이유만으로 **`package.json` 같은 일반 프로젝트 파일의 첫 편집**을 거부하던 문제(2.1.346 회귀) · 아무것도 지우지 않는 Bash 명령을 위험한 삭제로 거부하던 문제 · **백그라운드 서브에이전트 완료 후 계속하라고 했을 때 무한 대기** · 게이트웨이 뒤에서 원인 불명 400·422가 나면 **한 메시지를 최대 13회 재전송**(2.1.347 회귀) |
| **게이트웨이·모델·자격증명** | 6 | **게이트웨이·클라우드 프록시가 새 베타 헤더를 403으로 거부할 때 모든 메시지 실패**(2.1.347 회귀) · 게이트웨이 뒤 **비-Claude 모델이 이전 thinking을 요구**해 재개 세션 매 메시지 400(2.1.347 회귀) · `gh` 토큰 갱신 중 호출을 멈추면 **GitHub CLI(`gh` 2.103+) 로그아웃**(Linux `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 사용 시 `gh` 2.104+ 필요) · Microsoft Foundry에서 **날짜 붙은 모델 ID**(`claude-haiku-4-5-20251001` 등)가 기본 이름 배포에서 실패 · Amazon Bedrock(`claude gateway` 경유 포함)에서 **`anthropic-user-profile-id` 헤더 무효**(이제 요청 본문으로 전달) · **IP 주소로 지정한 수집기**로 TLS gRPC OpenTelemetry export 실패 |
| **세션·resume·제목·백그라운드** | 4 | 앱 재시작·세션 재개 후 **멈춰 둔 백그라운드 명령·에이전트·모니터·MCP 호출을 Claude가 다시 시작**하던 문제 · 서브에이전트 보고 시 느린 commit·push가 백그라운드로 넘어가 **실패한 commit 훅이 다음 편집을 지우던** 문제 · 세션 이름 변경·자동 제목이 옛 이름으로 되돌아가고 백그라운드 세션이 첫 턴 뒤 이름이 바뀌던 문제 · `/branch`·다른 계정으로 세션 복사 후 이전 서브에이전트에게 메시지할 때 **"No transcript found for agent ID"** |
| **MCP·커넥터·폼** | 4 | 짧은 네트워크 끊김 후 **HTTP MCP 서버의 도구가 사라지던** 문제(2.1.347 회귀) · 서버가 설정 메시지를 거부했을 때 **커넥터에 도구가 없던** 문제 · 로그인 안 한 같은 주소의 플러그인 MCP 서버가 **claude.ai 커넥터를 가리던** 문제 · MCP 서버 폼(로그인·재연결 후 취소, 서버 취소 후 첫 폼이 열려 있음, 폼이 열려 있는 동안 HTTP 도구 호출 60초 타임아웃) |
| **훅·에이전트·워크플로·CLAUDE.md** | 3 | `~/.claude`의 커스텀 에이전트·명령·출력 스타일을 **3초 넘게 리로드하면 실행 중 세션에서 사라지던** 문제 · 일부 워크플로가 **"parallel() expects an array of functions, not promises"** 로 즉시 실패하던 문제 · `/cd` 후 서브에이전트가 **새 폴더의 `CLAUDE.md`를 받지 못하고** `InstructionsLoaded` 훅이 그 폴더의 `CLAUDE.md`·`AGENTS.md`·rules에 대해 실행되지 않던 문제 |
| **셸·파일·프로세스(OS)** | 7 | `.bash_profile` 같은 셸 시작 파일이 디렉터리를 바꾸면 **Bash 명령이 다른 폴더에서 실행**되던 문제 · 샌드박스 명령 후 **심볼릭 링크된 `.git/hooks`나 설정 파일이 삭제**되던 문제(이제 이름을 바꾸고 알림) · macOS·Linux에서 상태줄·훅·셸 명령 중지가 **같은 PID의 무관한 프로세스를 종료**하던 문제 · gettext 없는 Fedora에서 **알 수 없는 명령이 셸을 계속 띄워 메모리 소진** · Linux `pkill -f`/`pgrep -f`가 **자기 명령·자기 셸을 잡던** 문제 · Linux에서 파일은 쓰기 가능하나 폴더가 읽기 전용(샌드박스 등)일 때 **`~/.claude.json`이 저장되지 않고 첫 실행 설정이 반복**되던 문제 · Windows에서 Claude가 셸 명령을 돌리는 동안 **편집기·스크립트가 큰 파일 저장이나 느린 Git 저장소에서 파일 이동·재작성 실패**하던 문제 |
| **도구·명령·설정 정확성** | 6 | 사용량 한도 메시지가 **백그라운드 명령·예약 작업·팀메이트 등이 깨울 때마다 반복**되던 문제 · **`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`가 한 응답의 동시 도구 호출 수를 제한하지 못하던** 문제 · BOM 없는 UTF-16 파일을 Read 도구가 **깨진 문자로** 보여주던 문제 · 새 GitHub CLI의 클라우드 세션에서 **`/code-review <number>`가 해당 PR이 아니라 체크아웃된 브랜치를 리뷰**하던 문제 · `/permissions`·`/config`가 설정 파일을 못 쓸 때도 **변경됐다고 표시**하던 문제 · `claude purge`가 **프로젝트 밖 git worktree 트랜스크립트를 조용히 남기던** 문제(이제 경고) |
| **Chrome** | 1 | macOS 27에서 **Claude in Chrome 설정이 끝없이 대기**하고 `/chrome`이 설치된 확장을 감지하지 못하던 문제 |
| **터미널·전체화면·입력·스크린 리더** | 11 | 느린 연결·바쁜 컨테이너의 전체화면에서 **마우스 움직임이 Claude를 끊거나 `35;61;29M` 같은 문자열이 프롬프트에 입력**되던 문제 · 전체화면 밖 스크롤백에서 **높은 표가 텍스트를 잃거나 반복**하던 문제 · **실행 취소(`Ctrl+_`)가 입력 텍스트를 붙여넣기·완성·히스토리와 함께 지우거나 대화상자 뒤 무동작**이던 문제(이제 회수한 프롬프트로 바뀐 초안도 복원) · **`↑` 후 대화상자·`Ctrl+O`를 열면 반쯤 쓴 프롬프트가 유실**되고 `↑`가 이미지를 뺀 중단 프롬프트를 복원하던 문제 · 보관한 `!`·`/` 명령이 **저절로 돌아와 다음 입력과 함께 실행**되던 문제(이제 `Ctrl+S` 대기) · 붙여넣은 이미지 뒤 새 줄에 **불필요한 공백** · 스크린 리더에서 응답 링크 주소 미표시·폴더 신뢰 프롬프트의 보안 가이드 주소 미표시·`/tasks` 셸·에이전트 페이지 타이머 매초 다시 그리기·메뉴 입력칸에서 `Ctrl+Backspace`·`Option+Delete`·`Ctrl+W` 단어 삭제 안 됨·`/diff` 등 플러그인 패널에서 화면 확대경이 선택 행을 못 따라감(`CLAUDE_CODE_ACCESSIBILITY=1` 설정 시 커서 이동) |
| **플러그인·마켓플레이스** | 3 | **플러그인 마켓플레이스 업데이트가 마켓플레이스 폴더의 내 미푸시 변경을 삭제**하던 문제(이제 `~/.claude/plugins/.trash`로 잠시 이동) · 자동 플러그인 업데이트가 **npm 패키지를 설치 못 하는 플러그인으로 교체**하던 문제 · 비공개 저장소의 **`git-subdir` 플러그인**이 Apple git이 HTTPS 로그인을 키체인에 보관하는 macOS에서 설치 실패 |
| **Remote Control** | 3 | `claude remote-control`이 **시작할 때마다 보관된 세션을 다시 열고**, 관리자가 허용한 뒤에도 실행을 거부하던 문제 · 로그인이 만료됐을 때 **백그라운드 세션을 삭제하면 로그아웃**되던 문제(2.1.347 회귀) · 데스크톱 앱에서 응답을 읽은 뒤에도 **휴대폰에서 안 읽음으로 남는** 문제 |
| **self-hosted runner** | 3 | **실패한 저장소 다운로드가 디스크에 남아 가득 채우던** 문제 · Gerrit·구버전 git 서버가 큰 저장소를 준비할 때 **`git fetch`가 2분 뒤 끊기던** 문제(이제 최대 10분 대기) · 게이트웨이가 안전 검사에 403을 답하는 뒤에서 **auto mode 턴이 인증 오류로 실패**하던 문제 |
| **[VS Code]** | 8 | **권한 프롬프트가 실수로 응답**되던 문제(메시지 상자에 친 숫자, 채팅 클릭 후 입력한 Enter, Find의 Enter) · 상태 표시줄에서 고른 **Python 환경을 세션이 무시**하던 문제 · Windows **매핑·`subst` 드라이브**에서 같은 파일을 입력하면 Claude 편집이 유실되고, 나중 메시지를 되감으면 Claude가 편집하는 동안 입력한 저장 안 된 텍스트가 삭제되던 문제 · 제안 편집에서 채팅을 누른 뒤 diff를 Save로 닫으면 변경이 유실되고 키가 diff 뒤 채팅으로 가던 문제(이제 diff가 채팅 뒤에 열림) · VS Code를 껐다 켜면 Claude 탭의 **보내지 않은 프롬프트가 유실**되던 문제 · Claude가 하위 폴더로 이동한 뒤 응답의 파일 링크가 **다른 폴더의 같은 이름 파일을 열거나** Remote Control에서 하위 폴더 링크가 안 열리던 문제 · 선택 코드 일부를 편집한 뒤 **선택 코드를 최신으로 취급**하고, 수락·거부 후 메시지 상자에서 지운 선택이 되살아나던 문제 · Claude in Chrome 연결 시 **세션 제목이 브라우저 자동화로 지어지던** 문제 |
| **[Claude Code on the web]** | 1 | self-hosted 환경 관리자 상세에서 **러너가 응답을 멈춘 세션이 계속 Active로 표시**되던 문제(이제 "Runner not responding") |
| **[Claude Tag]** | 2 | Claude가 **다른 Slack 스레드·채널에 대신 글을 올릴 때 사람들에게 알림이 가던** 문제(이제 멘션 대신 프로필 링크) · 봇이 시작한 Slack 스레드에서 Claude를 태그한 사람이 **PR 설명에 이름이 빠지던** 문제 |

> 영역 구분과 건수는 원문 72개 항목을 하나씩 읽고 이 문서에서 분류한 것입니다. 원문은 영역 제목 없이 한 목록으로 나열하며, **합계는 72건**입니다.

---

## 6. 문서 목록(llms.txt) 변경 — 새 문서 없음, 인덱스·설명만 갱신

| 위치 | 이전 | 이후 |
|---|---|---|
| `ship-command` 설명 | "Run `/ship` to open a **GitHub** pull request…" | "Run `/ship` to open a pull request…" (**GitHub** 삭제) |
| `tools-reference` 설명 | "including permission **requirements** and per-tool behavior" | "including permission **rule formats** and per-tool behavior" |
| 다국어 인덱스 11종 | 각 **227 pages** | 각 **230 pages** (3페이지 증가) |

- **새 문서 추가·삭제는 없습니다.** 영문 문서 목록 항목 수는 그대로이고, **다국어 번역 문서 3종이 추가**된 것으로 페이지 수가 늘었습니다.
- `tools-reference` 설명 변경은 이번 릴리스의 **권한 규칙 형식(permission rule formats)** 관련 문서 정비와 같은 흐름으로 보입니다(원문 설명 문구 기준).

---

## 7. 실무 포인트

- **가장 중요한 변화는 `MEMORY.md`의 지위입니다.** 이제 Claude Code는 auto memory의 `MEMORY.md`를 **"반드시 지켜야 하는 지침"이 아니라 학습·패턴·참고 기록**으로 다룹니다. "항상 이렇게 해라", "이 명령은 절대 쓰지 마라" 같은 **강제 규칙은 `CLAUDE.md`(또는 `CLAUDE.local.md`·조직 관리 `CLAUDE.md`)에 옮겨야** 일관되게 지켜집니다. 반대로 **자동으로 쌓이는 선호·교정 기록**은 지금처럼 `MEMORY.md`에 두면 됩니다. 강제가 꼭 필요하면 원문 문서가 안내하듯 **`PreToolUse` 훅**으로 막는 방법이 더 확실합니다.
- **2.1.347은 하루 만에 회귀 4건이 나온 릴리스입니다.** ① HTTP MCP 서버 도구 유실, ② 게이트웨이·프록시가 새 베타 헤더를 403으로 거부하면 **모든 메시지 실패**, ③ 게이트웨이 400·422에서 **같은 메시지 최대 13회 전송**, ④ 게이트웨이 뒤 비-Claude 모델 재개 세션 400. **2.1.347을 쓰는 환경은 2.1.348로 바로 올리는 것이 조치**입니다.
- **OTel을 켜고 Claude 계정으로 로그인해 쓴다면 플러그인 이름이 밖으로 나갑니다.** 비용·토큰·API 요청 데이터에 **서드파티 플러그인과 그 스킬 이름**이 붙습니다. 이름을 빼려면 **`OTEL_LOG_TOOL_DETAILS=0`** — 수집기·대시보드에 플러그인 이름이 남아도 되는지 먼저 정합니다.
- **`claude -p`·파이프 실행의 `!` 셸 줄은 "한 단어를 넘으면 Claude가 실행"으로 바뀌었습니다.** 스킬·명령에 외부 인자를 끼워 넣는 자동화가 있다면, **신뢰하는 인자만 프롬프트로** 넘기도록 점검합니다. 셸 인젝션 표면이 줄어드는 방향이지만, 기존 자동화의 동작이 달라질 수 있습니다.
- **컨테이너 로그아웃이 호스트까지 로그아웃시킵니다.** `.credentials.json`을 마운트한 컨테이너에서 로그아웃하면 **호스트 세션과 저장된 플러그인 시크릿**까지 지워집니다. 컨테이너 안에서 "로그아웃"을 정리 스크립트에 넣어 두었다면 호스트가 튕기는 원인이 됩니다.
- **플랜 대화 ↔ Console API 키 혼용은 이제 막힙니다.** VS Code·`claude -p`에서 Claude 플랜 대화가 Console API 키로 이어가기 전에 멈추므로, **`/fork`·`--fork-session`·`--allow-account-switch`** 중 필요한 것을 워크플로에 넣습니다.
- **self-hosted runner가 아니라면 파괴적 변경 4건은 직접 해당 없습니다.** 다만 self-hosted runner를 쓴다면 **git 클론 필터(특히 노트북 필터)와 심볼릭 링크 `.git/index`·`.git/objects`**, **자체 `git` 래퍼의 허용 목록**을 먼저 확인해야 합니다. **부분 클론은 전체 fetch**가 필요할 수 있고, 필터가 걸린 파일은 **diff가 틀리게 보일 수 있습니다**.
- **`UserPromptSubmit` 훅으로 첨부 파일을 자동 처리할 수 있습니다.** 훅 입력에 `attachments`(이미지·문서, 이미지별 파일 경로)가 들어오므로, 첨부를 읽어 검증·로그·차단하는 훅을 만들 수 있습니다.
- **자동화 도구에 유용한 수정 3가지**: `claude -p`가 **`~/.claude.json` 백업 복원**(`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`), **관리형 훅 실패 시 stderr 경고**, **`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 동시 도구 호출 제한** 수정.

---

## 8. 원문 링크

- 체인지로그(2.1.348): https://code.claude.com/docs/en/changelog.md · GitHub 원본: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt
- `/ship`·`/steward`: https://code.claude.com/docs/en/ship-command.md
- 도구 레퍼런스(권한 규칙 형식): https://code.claude.com/docs/en/tools-reference.md
- 프로젝트 메모리(`CLAUDE.md` vs auto memory): https://code.claude.com/docs/en/memory.md
- 훅(`UserPromptSubmit`·`attachments`): https://code.claude.com/docs/en/hooks.md
- 환경 변수(`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`·`OTEL_LOG_TOOL_DETAILS`·`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`): https://code.claude.com/docs/en/env-vars.md
- OpenTelemetry 모니터링: https://code.claude.com/docs/en/monitoring-usage.md
- self-hosted environments(러너): https://code.claude.com/docs/en/self-hosted-environments.md · 레퍼런스: https://code.claude.com/docs/en/self-hosted-environments-reference.md
- 직전 정리: `일반자료/2026/12/16/Claude_Code_공식문서_업데이트_2026-12-16.md` (Claude Code v2.1.347 릴리스 · Claude Desktop SSH 세션 문서 3종 신규)
