# Claude Code 공식문서 업데이트 — VS Code 문서가 4개로 분리·확장

### 앤트로픽 〈Claude Code Docs〉 목차(llms.txt) 변경과 신규 VS Code 문서 4종 한국어 정리 (2026-12-10 기준)

> **한 줄 요약:** 오늘 바뀐 것은 **체인지로그나 모범 사례 문서가 아니라 공식문서 전체 목차(`llms.txt`)** 입니다. `Platforms and integrations` 아래에 **`Visual Studio Code` 하위 절이 새로 생기고**, 그 자리에 있던 **문서 1개(`vs-code.md`)가 4개로 쪼개져** 들어갔습니다 — ① **설치·로그인·첫 대화**(`vs-code.md`), ② **사용법 전반**(`vs-code-guide.md`), ③ **설정·단축키 레퍼런스**(`vs-code-settings.md`), ④ **문제 해결**(`vs-code-troubleshooting.md`). 분량도 함께 늘었습니다(약 12KB → **합계 약 96KB**). 내용상 가장 눈에 띄는 것은 ③의 **`claudeCode.*` 설정 표**와 ②의 **터미널 명령·열린 탭 읽기**(확장 **2.1.339 이상**, `mcp__claude-vscode__getTerminalCommands`·`getOpenEditors` 도구)이며, 이 둘은 **권한 규칙으로 켜고 끌 수 있고 터미널 출력에 비밀값이 섞일 수 있다**는 경고가 함께 붙어 있습니다. 오늘 **체인지로그와 모범 사례 문서는 변경이 없었습니다**.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Code Docs (공식문서 전체 목록) |
| 원문 URL | https://code.claude.com/docs/llms.txt |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-10 조회 · 원문 54,135바이트 · SHA-256 `3fd93e88606a9aa08f6e839c9ca583a04d4488b03217085090a9fcdf8accfa64` |
| 직전 비교 기준 | 2026-12-09 스냅샷, 53,423바이트 · SHA-256 `737125f2f89d91be8c6906b348f46f1dac2316f21cd2bc826e08f42f73c9173d` |
| 이전 스냅샷 대비 diff | **추가 8줄 · 삭제 1줄(+712바이트)** — VS Code 문서 1줄이 빠지고, 새 하위 절 제목 1줄과 문서 항목 4줄이 들어왔습니다(나머지는 빈 줄). **다른 절은 변동 없음** |
| 변경 성격 | 새 기능 출시가 아니라 **문서 구조 개편**입니다. 다만 4개 문서의 **본문 분량이 이전 1개 문서보다 약 8배**로, 그 안에 **설정 항목·문제 해결 절차**가 대량으로 들어왔습니다 |
| 함께 확인한 문서 | `changelog`(변동 없음) · `best-practices`(변동 없음) |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았습니다.

---

## 0. 30초 요약 — 무엇이 어떻게 바뀌었나

| 구분 | 변경 전 | 변경 후 |
|---|---|---|
| 목차 위치 | `#### Platforms and integrations` → `##### Claude Code on desktop` 절 안에 **`- [Use Claude Code in VS Code]` 1줄** | 같은 상위 절 아래 **`##### Visual Studio Code` 하위 절 신설**, 문서 **4줄** |
| 문서 수 | 1개 | **4개** |
| 문서 분량 | `vs-code.md` 약 12KB | `vs-code.md` 12KB + `vs-code-guide.md` 28KB + `vs-code-settings.md` 33KB + `vs-code-troubleshooting.md` 23KB = **약 96KB** |
| 설명 문구 | "확장 설치·구성, 인라인 diff, @-멘션, 계획 검토, 단축키" | "**VS Code 또는 Cursor**용 확장 설치, 로그인, **파일 옆 채팅 패널에서 첫 대화**" |
| 실질 내용 | 설치·기능 요약이 한 문서에 압축 | **설치** / **사용법** / **설정·단축키** / **문제 해결** 로 나뉘어 **각각 레퍼런스 수준** |

**새로 생긴 4개 문서**

| 문서 | URL | 한 줄 성격 |
|---|---|---|
| Use Claude Code in VS Code | https://code.claude.com/docs/en/vs-code.md | **설치·로그인·첫 대화** (입문) |
| Use the VS Code extension | https://code.claude.com/docs/en/vs-code-guide.md | **채팅·편집 검토·세션·MCP/플러그인/Chrome** (사용법 전체) |
| VS Code extension settings and shortcuts | https://code.claude.com/docs/en/vs-code-settings.md | **`claudeCode.*` 설정·명령·단축키 레퍼런스** + CLI 연동 + 제거 |
| Troubleshoot the VS Code extension | https://code.claude.com/docs/en/vs-code-troubleshooting.md | **오류 메시지별 해결** (설치·시작·로그인·세션·단축키) |

---

## 1. 원문 diff (그대로)

```diff
39d38
< - [Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code.md): Install and configure the Claude Code extension for VS Code. Get AI coding assistance with inline diffs, @-mentions, plan review, and keyboard shortcuts.
57a57,63
> 
> ##### Visual Studio Code
> 
> - [Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code.md): Install the Claude Code extension for VS Code or Cursor, sign in, and have your first conversation with Claude in a chat panel beside your files.
> - [Use the VS Code extension](https://code.claude.com/docs/en/vs-code-guide.md): Chat with Claude in VS Code: add files, switch models, review and undo edits, manage sessions, and connect MCP servers, plugins, and Chrome.
> - [VS Code extension settings and shortcuts](https://code.claude.com/docs/en/vs-code-settings.md): Reference for Claude Code VS Code extension settings, commands, and shortcuts, plus using the CLI with VS Code and uninstalling.
> - [Troubleshoot the VS Code extension](https://code.claude.com/docs/en/vs-code-troubleshooting.md): Fix the Claude Code VS Code extension when you can't install it, start it, or sign in, or when a button, shortcut, or conversation is missing.
```

목차 상 위치는 다음과 같습니다(신규 절은 `##### Claude Code on desktop` 바로 뒤).

```
#### Platforms and integrations
  ##### Claude Code in the cloud
  ##### Claude Code on desktop
  ##### Visual Studio Code      ← 신설
  #### Code review and pull requests
```

---

## 2. `vs-code.md` — 설치·로그인·첫 대화

**원문 요약(문서에서 확인한 내용)**

- **VS Code 옆에 채팅 패널**을 붙이는 확장입니다. Claude는 프로젝트의 파일을 **읽고 만들고 고치고**, **명령을 실행**합니다. **코드뿐 아니라 문서·메모 작업에도** 쓸 수 있습니다.
- 설치 경로: **VS Code 마켓플레이스**, **Cursor**, **Open VSX**(VS Code 기반 다른 편집기). 마켓플레이스는 **Anthropic이 유지·감사하지 않는 써드파티 소프트웨어**라는 안내가 붙습니다.
- **전제 조건**: **VS Code 1.94.0 이상**, 그리고 **유료 Claude 플랜**(Pro·Max·Ultra·Team·Enterprise) 또는 **API 사용료를 내는 Claude Console 계정**.
- 조직이 **Amazon Bedrock·Google Cloud·Microsoft Foundry·자체 게이트웨이**로 Claude를 제공하면 **로그인·사용량 확인 절**이 따로 있습니다.
- **확장이 자체 Claude Code 사본을 포함**하므로, 설치 후에는 **로그인만** 하면 됩니다.
- `Cmd+Shift+P` / `Ctrl+Shift+P` → **Claude Code: Open Walkthrough** 로 **VS Code 안에서 안내 투어**를 열 수 있습니다.
- **v2.1.283 이상**은 대화가 **auto 모드로 시작**해 Claude가 묻지 않고 편집합니다. 편집마다 승인하려면 **Manual 모드**로 바꿉니다.
- 스크린샷은 **v2.1.339 기준 첫 설치 기본 디자인**이고, 다르게 보이면 **New Look 설정**을 켭니다.

**실무 포인트**: 문서가 **"확장이 곧 Claude Code"** 라고 정리합니다(자체 사본 포함). 그래서 **CLI를 따로 설치하지 않아도 되지만, 확장 버전과 CLI 버전이 따로 논다**는 뜻이기도 합니다. 문제가 생겼을 때 **`/status`가 아니라 확장 버전과 CLI 버전을 각각 확인**해야 하는 이유입니다.

---

## 3. `vs-code-guide.md` — 사용법 전체 (가장 큰 문서)

**구성(원문 목차 순)**

| 영역 | 내용 |
|---|---|
| **확장의 구성 요소** | ① 액티비티 바 Claude 아이콘(세션 목록) ② 세션 목록 ③ 에디터의 Claude 아이콘(채팅 패널) ④ 채팅 패널(에디터 탭 또는 사이드바) ⑤ **Session history** 버튼 ⑥ 프롬프트 상자 ⑦ 상태 표시줄의 **Claude Code** |
| **채팅** | 파일 첨부·모델 전환·명령 실행, **프롬프트에 맥락 추가**, **터미널 명령과 열린 탭 읽기**, 작업 중 **메시지 대기열(queue)**, 모델·effort 변경, 응답 다루기, **응답의 다이어그램 보기**, **컨텍스트 사용량·프롬프트 캐시 확인** |
| **편집 통제·검토** | **권한 모드 전환**, **시작 전 계획 검토**, **제안된 편집 검토**, 편집 후 변경 검토, **체크포인트로 되감기(rewind)**, **커밋·PR 열기**, **Jupyter 노트북 편집** |
| **세션·백그라운드 작업** | 과거 대화 재개, **사라진 세션 찾기**, **claude.ai의 클라우드 세션 재개**, 여러 대화 동시 실행, **서브에이전트·백그라운드 작업 확인**, **실행 중인 명령/서브에이전트를 백그라운드로 이동**, 이름 변경·보관·삭제, **그룹 정리**, 목록 필터, **창 새로고침 후 대화 이어가기** |
| **다른 도구 연결** | **MCP 서버**, **플러그인 관리**, **Chrome으로 브라우저 작업 자동화** |

**가장 주목할 부분 — 터미널 명령과 열린 탭 읽기**

- 채팅 패널에서 Claude가 **VS Code 통합 터미널에서 실행한 명령**과 **열어 둔 파일**을 직접 조회합니다. 빌드 실패 출력을 붙여 넣지 않고 **"빌드가 왜 실패했어?"** 로 물을 수 있습니다.
- **확장 2.1.339 이상** 필요.
- **권한 모드에 따라 묻거나 묻지 않습니다**: **Manual·Accept edits**는 기본으로 묻고(**"Allow reading this terminal text?"** 프롬프트가 Claude가 받을 텍스트를 보여 줌), **Auto·Plan·Bypass**는 묻지 않을 수 있습니다. **`Read` 거부 규칙**이 있으면 터미널을 읽기 전에 묻습니다.
- **경고(원문)**: 터미널 출력에는 **비밀값이나 Claude에게 숨긴 파일 내용**이 섞일 수 있고, 확장은 **비밀값처럼 보이는 것을 마스킹하지만 일부는 놓칩니다**. **`Read` 규칙·`Read` 도구 훅·샌드박스는 터미널 텍스트를 걸러 주지 않습니다**. 파일을 숨기려는 목적이라면 **먼저 묻도록** 설정해야 합니다.
- 끄는 방법: 권한 규칙의 도구 이름은 **`mcp__claude-vscode__getTerminalCommands`**(최근 명령·종료 코드·출력 끝부분)와 **`mcp__claude-vscode__getOpenEditors`**(탭 경로·보이는 줄 번호·저장 안 된 파일). `~/.claude/settings.json`에 **`ask`/`deny`** 로 넣거나, 프롬프트 상자에서 `/` → **Permissions** 로 추가합니다.
- **현재 파일·선택 영역은 이 도구들과 별개로** Claude에게 전달됩니다. 그것까지 막으려면 **"선택·열린 파일을 메시지에서 빼기"** 설정을 씁니다.

**그 밖의 실무 포인트**

- **모델 선택기에 Effort·Ultracode 스위치**가 함께 있습니다. **Ultracode**는 세션의 각 실질 작업에 **다중 에이전트 워크플로**를 짜게 하고, **dynamic workflows**가 필요합니다.
- **체크포인트 rewind**와 **PR 열기**가 채팅 패널에서 끝납니다. 터미널로 나가지 않고 **편집 검토 → 되감기 → 커밋** 흐름을 유지할 수 있습니다.
- **세션 목록이 그룹·필터**를 지원해, 여러 저장소를 오가며 대화를 쌓는 사용에 맞춰졌습니다.

---

## 4. `vs-code-settings.md` — 설정·단축키 레퍼런스

- **모든 설정 이름이 `claudeCode.`로 시작**합니다. VS Code 설정 검색에 **전체 이름**을 넣어 바꿉니다. 표의 **Minimum version** 열은 **확장 버전**입니다.

**권한·맥락 설정**

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `initialPermissionMode` | – | 새 대화의 권한 모드: `default`(별칭 `manual` = **Manual**), `plan`, `acceptEdits`, `bypassPermissions`(아래 설정 필요) |
| `allowDangerouslySkipPermissions` | `false` | 모드 선택기에 **Bypass** 추가. **인터넷 없는 샌드박스에서만** |
| `attachOpenFile` | `true` | 열어 둔 파일 경로를 메시지에 첨부 (v2.1.271+) |
| `attachSelection` | `true` | 선택 텍스트를 메시지에 첨부 (v2.1.300+) |
| `respectGitIgnore` | `true` | `.gitignore` 대상 파일을 **@-멘션 제안·선택 맥락에서 제외** |
| `autosave` | `true` | Read·Edit·Write 도구 실행 전 **자동 저장** |
| `showFixActions` | `true` | 편집기 오류·경고·실패한 테스트에 **Fix with Claude Code** 표시 (v2.1.331+) |

- **v2.1.225 이상**은 `initialPermissionMode`를 **사용자 설정에서만** 읽고 워크스페이스 값은 무시합니다. **WSL·SSH·dev container 창**에서는 **remote 설정**에 넣어야 합니다.

**모양 설정(주요 항목)**

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `newLook` | 설치별로 다름 | 채팅 패널·세션 목록의 **새 디자인**(창 새로고침 필요, v2.1.333+) |
| `useTerminal` | `false` | 채팅 패널 대신 **터미널 모드**로 실행 |
| `preferredLocation` | `panel` | `sidebar` 또는 `panel`(에디터 탭) |
| `lockEditorGroups` | `true` | Claude 탭이 쓰는 편집기 그룹을 잠가, Claude 탭에 포커스가 있을 때 연 파일이 다른 그룹으로 감 |
| `openSessionsInActiveGroup` | `false` | Claude 탭이 없는 그룹이 없을 때 활성 그룹 사용 (v2.1.335+) |
| `focusView` | `false` | 도구 호출·결과·사고 과정을 **접이식 행**으로 숨김 |
| `scrollToBottomOnSend` | `true` | 보낼 때 대화를 맨 아래로 |
| `pinPrompt` | `true` | 스크롤 중에도 내 메시지를 위에 고정 (v2.1.330+) |
| `showMessageTimestamps` | `true` | 메시지 시각 표시(New Look에서는 대부분 호버) |
| `promptSuggestions` | `true` | 응답 후 **다음 프롬프트 제안** (v2.1.326+) |
| `contextUsageThreshold` | `50` | 컨텍스트 사용량이 이 %를 넘으면 표시 (v2.1.330+) |
| `spinnerVerbs` | `{"mode":"append","verbs":[]}` | 대기 스피너 동사(CLI와 같은 형식) |
| `hideOnboarding` | `false` | 온보딩 체크리스트 숨김 |

**키보드·세션 설정**

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `useCtrlEnterToSend` | `false` | Enter 대신 **Ctrl/Cmd+Enter로 전송** |
| `escapeStopsClaude` | `true` | `Esc`로 턴 중단(끄면 **Stop** 버튼) |
| `enableNewConversationShortcut` | `false` | **Cmd/Ctrl+N**으로 새 대화 |
| `enableReopenClosedSessionShortcut` | `true` | **Cmd/Ctrl+Shift+T**로 최근 닫은 세션 탭 다시 열기 |
| `archiveInactiveSessions` | `14` | **1·2·7·14일** 무활동 시 자동 보관, `0`은 끄기 (v2.1.265+) |
| `continueAfterReload` | `true` | 창 새로고침 후 **중단된 단계를 이어서** 실행 (v2.1.274+) |

**시작 설정**

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `environmentVariables` | `[]` | 채팅 패널 세션의 환경 변수(`name`·`value` 목록) |
| `usePythonEnvironment` | `true` | 워크스페이스 **Python 환경 활성화**(Python 확장 필요) |
| `disableLoginPrompt` | `false` | 인증 프롬프트 생략(써드파티 제공자 구성용) |
| `claudeProcessWrapper` | – | Claude 프로세스를 띄우는 실행 파일. **확장 빌드에 자기 플랫폼 바이너리가 없을 때** 별도 설치한 `claude` 지정 |

- `environmentVariables`에 **`CLAUDE_CONFIG_DIR`** 을 넣는다면 **절대 경로**를 써야 합니다. **확장은 `~`를 펼치지 않고 상대 경로는 무시**합니다.

**그 밖의 절**

- **프롬프트 상자의 명령 메뉴**(`/`), **VS Code 명령·단축키**(Claude Code 열기/이동, 프롬프트·편집, 세션·로그·로그아웃)
- **스크린 리더 사용**: 대화 이동, **승인 저장 위치를 키보드로 변경**
- **CLI·스크립트·링크와 VS Code 연결**: **확장과 CLI 비교**, **CLI를 VS Code와 함께 실행**, **CLI가 VS Code에 연결되는 방식**, **다른 도구에서 Claude Code 탭 열기**, **플러그인 설치 링크 공유**
- **확장 비활성화·제거**

**실무 포인트**: Windows에서 주로 쓰는 환경이라면 **`useCtrlEnterToSend`** 와 **`escapeStopsClaude`** 가 체감 차이가 큽니다. 또 **WSL·SSH·dev container**에서는 `initialPermissionMode`가 **remote 설정**에 있어야 적용된다는 점이, "설정했는데 안 먹는다"의 대표 원인입니다.

---

## 5. `vs-code-troubleshooting.md` — 문제 해결

**구성(원문 목차 순)**

| 영역 | 다루는 증상 |
|---|---|
| **오류 메시지 찾아보기** | 메시지별 해결로 바로 이동 |
| **버튼·명령이 없음** | UI에서 사라진 항목 |
| **설치·시작·로그인 문제** | 설치 실패, **Claude 아이콘이 안 보임**, 채팅 패널이 **비었거나 로드 실패**, 패널이 **로그인을 요구**, **Claude가 응답하지 않음** |
| **세션 문제** | **다른 곳에서 같은 대화가 열려 있음**, 재개한 대화가 **처음에 비어 보임**, 대화 **멈춤·재개 실패**, 재개 후 **Plan 모드가 꺼짐**, 서브에이전트 아래 **Run in background가 없음** |
| **터미널·탭을 못 봄** | Claude가 **터미널 명령·열린 탭을 못 읽는** 경우 |
| **단축키 문제** | macOS에서 **`Cmd+Esc`가 동작하지 않음**, **`Ctrl+J`가 프롬프트에 줄바꿈을 넣음** |
| **프록시·렌더링** | **TLS 검사 프록시 뒤에서 받아쓰기·Cloud 탭 실패**, **수식이 방정식이 아니라 코드로 보임** |
| **제거 관련** | **제거 후에도 확장이 되살아남**, **제거 후 데이터 삭제** |
| **문제 보고** | **피드백이 꺼져 있는** 경우 포함 |

**실무 포인트**: 앞의 세 문서와 달리 **증상 → 원인 → 조치** 순서입니다. 특히 **"제거했는데 확장이 돌아온다"** 는 절은 **조직 관리 설정으로 확장이 재설치되는 경우**를 다루므로, 관리자와 함께 봐야 하는 항목입니다. **TLS 검사 프록시** 절은 사내 보안 프록시를 쓰는 환경(대기업·공공)에서 **받아쓰기와 Cloud 탭이 조용히 실패**하는 원인을 짚어 줍니다.

---

## 6. 오늘 함께 확인한 다른 문서

| 문서 | 결과 |
|---|---|
| `changelog` (`https://code.claude.com/docs/en/changelog.md`) | **변동 없음** (스냅샷 해시 동일) |
| `best-practices` (`https://code.claude.com/docs/en/best-practices.md`) | **변동 없음** (스냅샷 해시 동일) |

> 따라서 오늘의 Claude Code 쪽 업데이트는 **"새 버전 배포"가 아니라 "VS Code 문서 정비"** 입니다. 12월 8일 2.1.340 배포 이후 새 체인지로그 항목은 아직 없습니다.

---

## 7. 원문 링크

- 공식문서 전체 목록: https://code.claude.com/docs/llms.txt
- Use Claude Code in VS Code: https://code.claude.com/docs/en/vs-code.md
- Use the VS Code extension: https://code.claude.com/docs/en/vs-code-guide.md
- VS Code extension settings and shortcuts: https://code.claude.com/docs/en/vs-code-settings.md
- Troubleshoot the VS Code extension: https://code.claude.com/docs/en/vs-code-troubleshooting.md
- 권한 모드: https://code.claude.com/docs/en/permission-modes.md
- 설정 파일: https://code.claude.com/docs/en/settings.md
- 조직 관리 설정: https://code.claude.com/docs/en/managed-settings.md
- 직전 정리: `일반자료/2026/12/09/Claude_Code_공식문서_업데이트_2026-12-09.md` (2.1.340 · 모범 사례 문구 정비)
