# Claude Code 공식문서 업데이트 — 2.1.345 · 2.1.341 (이틀치 195건)

### 앤트로픽 〈Claude Code changelog〉·〈Best practices〉·〈Docs 목차〉 변경 한국어 정리 (2026-12-11 기준)

> **한 줄 요약:** 12월 9일 **2.1.341**과 12월 10일 **2.1.345**가 연달아 나와 **체인지로그에 195건(추가 22 · 변경 44 · 개선 21 · 버그 픽스 108)** 이 새로 들어왔고, 하루 만에 올라온 **2.1.345가 이번의 본체**입니다. 흐름은 넷입니다 — ① **안전·권한의 기본값을 조였습니다**: auto 모드가 **스킬·명령·에이전트 훅의 승인을 더 이상 신뢰하지 않고**, 샌드박스 Bash 명령도 **일반 명령처럼 검사**하며(`sandbox.autoAllowBashIfSandboxed`가 승인하지 않음), **관리 `sandbox` 설정의 잘못된 값이 무시되지 않고 명령 제한·시작 실패로 이어집니다(breaking)**. ② **self-hosted runner는 호환되지 않는 변경이 6건**이라 업데이트 전에 git 래퍼·`--base-dir`·`--hooks-dir`·프록시 CA를 손봐야 합니다. ③ **계정·로그인**이 정비되어 `/login`에 **Workforce Identity(Vertex)·Entra ID(Foundry)** 가 들어오고, `claude login/logout`은 `claude auth login/logout`을 안내만 합니다. ④ **관측성**이 좋아져 OpenTelemetry에 **`canonical_model`·요청별 비용·컨텍스트 창 크기**, 훅에 **`model`·`context_window_size`** 가 전달됩니다. 같은 기간 **모범 사례 문서 3곳**, **문서 목차(llms.txt) 13줄**도 바뀌었습니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Code changelog / Best practices for Claude Code / Claude Code Docs (llms.txt) |
| 원문 URL | https://code.claude.com/docs/en/changelog.md · https://code.claude.com/docs/en/best-practices.md · https://code.claude.com/docs/llms.txt |
| 원본 출처 | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (체인지로그 페이지는 이 파일에서 생성됨) |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-11 조회 |
| 체인지로그 원문 | 1,636,110바이트 · SHA-256 `f858137fcba1fa412e691a5f8ce09cf8608d8df954953d49120b34ef92eb8935` |
| 모범 사례 원문 | 52,779바이트 · SHA-256 `b65c6f05f7a6d39108d17fd848b2c75c99823b9f2dc4e93e514c8837d25a0c96` |
| 문서 목차 원문 | 53,954바이트 · SHA-256 `10093a67e106b0133a342f814baaf85f78940f663fc727231ed778c23a3931e0` |
| 직전 비교 기준 | 2026-12-10 스냅샷 — 체인지로그 1,608,959바이트(`544b642a…`) · 모범 사례 52,389바이트(`8ca43e1a…`) · 목차 54,135바이트(`3fd93e88…`) |
| 새로 추가된 릴리스 | **2.1.345 — 2026년 12월 10일** · **2.1.341 — 2026년 12월 9일** (2건) |
| 2.1.345 구성 | `Added` 16 · `Changed` 26 · `11 improvements` · `52 bug fixes` = **105건** |
| 2.1.341 구성 | `Added` 6 · `Changed` 18 · `10 improvements` · `56 bug fixes` = **90건** |
| 체인지로그 diff | **추가 226줄 · 삭제 0줄(+27,151바이트)** — 2.1.340 블록 위에 2.1.345·2.1.341 블록이 통째로 삽입되었습니다. 기존 문장은 삭제·수정되지 않았습니다. |
| 모범 사례 diff | **4줄 교체(+4/−4, +390바이트)** — 3곳의 문장 정비(동작 변경 아님, 단 Stop 훅 예외 안내 추가) |
| 문서 목차 diff | **12줄 교체(+12/−12, −181바이트)** — 문서 설명 2건 수정 + 다국어 인덱스 11줄의 페이지 수 `220 → 223` |
| 확인 명령 | `claude --version` |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문 순서와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 "실무 포인트"로 구분해 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 규모 |
|---|---|---|
| **① 안전·권한 기본값 (가장 중요)** | auto 모드가 **스킬·명령·에이전트 훅의 승인을 무시**, **샌드박스 Bash도 일반 명령처럼 검사**(`sandbox.autoAllowBashIfSandboxed`가 더 이상 승인하지 않음), **`sandbox` 관리 설정의 잘못된 값이 조용히 무시되지 않고 명령 제한·시작 실패로 연결(breaking)**, 관리 설정에 **`sandbox.allowManagedExcludedCommandsOnly`**(관리자만 샌드박스 예외 지정)·**`permissions.webFetchAllowRulesSkipAsk`** 추가 | 추가 2 · 변경 4 |
| **② self-hosted runner (breaking 6건)** | git에 넘기는 명령이 늘어 **자체 `git` 래퍼가 모르는 명령을 막으면 세션·플러그인 설치가 실패**, **`--base-dir` 편집 권한 제한**, **`--hooks-dir`가 60초 멈추면 시작 실패**, **`--system-prompt`는 `-file` 형식만 대체 가능**, **TLS 검사 프록시 뒤에서는 `GIT_SSL_CAINFO` 필요**, 유지 디스크 재개 세션은 **옛 파일이 동료 작업을 되돌릴 수 있음** | 추가 2 · 변경 10 |
| **③ 로그인·계정** | `/login`에 **Workforce Identity(Vertex AI)·Microsoft Entra ID(Foundry)** 로그인(gcloud·az 대체). **`claude login/logout`은 `claude auth login/logout` 안내만** 하고 세션을 열지 않음. **`claude -p`가 다른 계정·API 키의 세션을 이어가기 전에 멈춤**(`--allow-account-switch`로 허용). Workforce Identity 관리자는 **업데이트 전에 `/gateway-sign-in/callback` 리디렉트 등록** 필요 | 추가 2 · 변경 3 |
| **④ 관측성·자동화** | OpenTelemetry에 **`canonical_model`**(제공자와 무관한 동일 모델명)·**요청별 비용·컨텍스트 창 크기**·**플러그인 로드 실패 이벤트**, 훅에 **`model`·`context_window.context_window_size`** 전달. **`/release-notes` → `/changelog`**(검색 가능) | 추가 2 · 변경 2 |
| **⑤ Windows** | **`claude purge`가 지우지 못하면 성공 대신 상태 1로 종료**하고 지울 목록을 출력, **훅이 백슬래시를 두 배로 만든 명령은 대부분 거부**(그 훅은 2.1.340부터 불필요), **`.lnk`·시스템 파일 쓰기·이동·삭제 전에 질문**, **한·중·일 명령 출력 깨짐** 수정 | 추가 0 · 변경 3 · 픽스 4 |
| **⑥ VS Code** | Claude가 **최근 터미널 명령과 출력**을 보고 **열린 탭 목록**을 조회하는 도구 추가(권한 규칙으로 매번 묻기/끄기), **권한 프롬프트가 떠도 키보드는 메시지 상자에 유지**, **신뢰한 폴더에서만 채팅 시작**(홈 폴더 포함) | 추가 1 · 변경 2 · 개선 2 · 픽스 10 |
| **⑦ Cloud·Remote Control** | 2.1.345: 서브에이전트 패널에 **메시지 상자**, 관리자용 **"Retry on any runner"**, Remote Control 모델 메뉴에 **Fast mode 스위치**. 2.1.341: 세션 재시작 후 **서브에이전트 자동 재개**, Changes 패널 **"Compare against"** | 추가 3 · 추가 2 |
| **⑧ UX·동작** | **plan mode는 Claude가 Explore·Plan 에이전트 사용을 스스로 결정**하고 **필요할 때만 권유**, **질문에 답하면 같은 응답에서 계획한 다른 동작은 실행하지 않음**, **auto memory가 기억해 둔 사전 승인("커밋 뒤엔 항상 푸시")을 다시 실행** | 변경 3 |
| **⑨ Slack (Claude Tag)** | **Claude Tag가 Team·Enterprise에서 정식 출시(GA)** | 변경 1 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **auto 모드를 쓰는 모든 팀** | ① **스킬·명령·에이전트의 훅이 자동 승인하지 못합니다**(내 설정·플러그인 훅만 승인 가능). 자동화가 그 훅의 승인에 기대고 있었다면 **명시적 allow 규칙으로 옮깁니다**. ② **샌드박스 Bash 명령이 일반 명령처럼 검사**됩니다. `sandbox.autoAllowBashIfSandboxed`로 무인 실행을 돌리던 파이프라인은 **`Bash` 전체 ask 규칙이 있으면 이제 그것도 묻습니다**는 점을 확인합니다. |
| **관리자(Team·Enterprise / 관리 설정 배포)** | ① **`sandbox` 관리 설정에 잘못된 값이 있으면 더 이상 무시되지 않고** 명령을 제한하거나 **시작을 막습니다(breaking, 2.1.283 이후 적용분)**. 업데이트 전에 **`claude doctor`로 목록을 뽑아 정리**합니다. ② **`sandbox.allowManagedExcludedCommandsOnly`** 로 샌드박스 예외를 **관리자만** 정하도록 잠글 수 있습니다. ③ **`permissions.webFetchAllowRulesSkipAsk`** 로 "모두 묻기" 규칙이 있어도 **허용한 사이트는 묻지 않게** 할 수 있습니다. |
| **self-hosted runner 운영자 (필독)** | 업데이트 전 점검: ⓐ 자체 **`git` 래퍼**가 새 명령(`symbolic-ref`·`for-each-ref`·`version`·`refs/worktree/` 페치)을 허용하는지, ⓑ **TLS 검사 프록시** 뒤라면 **`GIT_SSL_CAINFO`** 를 CA 파일로 지정, ⓒ **`--system-prompt`/`--append-system-prompt`의 `-file` 형식**으로 교체, ⓓ **`--base-dir`** 를 다른 샌드박스 세션이 건드릴 수 있는지, ⓔ **`--hooks-dir`** 가 60초 안에 응답하는지, ⓕ `--push-outcome-on-release`에서 **느린 푸시가 세션을 최대 15분 붙잡고**, 종료 여유를 **110초 이상** 줘야 한다는 점. **재개 세션은 새 디스크를 쓰는 편이 안전**합니다(옛 파일 사본이 커밋에서 동료 작업을 되돌릴 수 있음). |
| **on-demand runner / 헬스체크 운영자** | on-demand runner는 **등록을 계속 재시도하는 동안 `/healthz`가 응답하지 않습니다**. **liveness 프로브를 2분 이상**으로 늘립니다. |
| **게이트웨이·Bedrock·Vertex 운영자** | ① Bedrock·Vertex에서 **리전 설정과 모델이 맞지 않거나 일부 설정에만 `[1m]`이 붙은 경우 경고**가 나옵니다. ② **`/model`이 `ANTHROPIC_DEFAULT_OPUS_MODEL` 등으로 고정한 버전보다 오래된 버전도 나열**하므로, 목록을 직접 정하려면 **`modelPicker`** 를 씁니다. ③ **`ANTHROPIC_BASE_URL` 게이트웨이 뒤에서 재개한 대화가 다른 모델 ID로 바뀌던 문제**가 수정되었습니다. |
| **Workforce Identity(Vertex AI) 도입 조직** | 사용자가 업데이트하기 **전에** IdP에 **`/gateway-sign-in/callback`으로 끝나는 리디렉트 주소를 등록**합니다. 등록하지 않으면 **로그인 자체가 실패**합니다. |
| **macOS 관리 프로파일·MDM 배포 조직** | **`Settings` 키 아래의 `cleanupPeriodDays`·`desktopSessionCleanupPeriodDays`는 다시 무시**됩니다(2.1.341 이전 동작으로 복귀). **`Settings` 밖에** 두어야 적용됩니다. |
| **VS Code 사용자** | ① **터미널 명령·열린 탭 조회 도구**가 새로 생겼으니, 조직 정책상 막아야 하면 **`mcp__claude-vscode__getTerminalCommands`·`getOpenTabs` 권한 규칙**으로 `ask`/`deny`를 넣습니다. ② **채팅은 이제 신뢰한 폴더에서만 시작**합니다(홈 폴더 포함). |
| **Claude Desktop 관리자** | **`allowedWorkspaceFolders`만으로 샌드박스가 켜진 경우**, Code 탭의 샌드박스 명령이 **저장된 SSH·클라우드 로그인을 다시 읽을 수 있습니다**(2.1.341의 차단이 되돌려짐). 반대로 계속 차단하려면 **`sandbox.credentials.preset: "none"`** 설정을 확인합니다. |
| **Windows 사용자** | ① **`claude purge`** 가 데이터를 지우지 못하면 **성공으로 보고하지 않고 상태 1로 끝나며 지울 목록을 출력**합니다. ② **`PreToolUse` 훅이 백슬래시를 두 배로 만드는 구성은 제거**합니다 — 2.1.340부터 불필요하고, **`rm`이 엉뚱한 파일을 지울 수 있습니다**. ③ **`.lnk`·시스템 파일**을 쓰기·이동·삭제하기 전에 묻습니다. |
| **`/release-notes`를 문서·스크립트에 쓰던 사람** | **`/changelog`** 로 이름이 바뀌었습니다(이전 이름도 동작). 새 명령은 **마지막 업데이트 이후 변경만 보여 주고 검색**됩니다. |
| **대화형 스크립트·봇을 만드는 사람** | **질문에 답한 뒤 같은 응답에서 계획한 다른 동작이 실행되지 않습니다**. 답을 받은 뒤 Claude가 **다시 판단**하므로, 한 턴에 여러 단계를 기대하던 자동화는 **턴 수가 늘어날 수 있음**을 전제로 타임아웃을 잡습니다. |

---

## 1. 이번 변경 개요

**규모**

| 버전 | 날짜 | Added | Changed | improvements | bug fixes | 합계 |
|---|---|---|---|---|---|---|
| **2.1.345** | 2026-12-10 | 16 | **26** | 11 | 52 | **105** |
| **2.1.341** | 2026-12-09 | 6 | 18 | 10 | 56 | **90** |
| 합계 | | 22 | 44 | 21 | **108** | **195** |

> 참고: 2.1.345의 `Changed`는 원문 기준 **26건**입니다(브리핑에 적힌 24건이 아니라 26건). self-hosted runner 항목이 10건으로 늘어난 것이 차이입니다.

**태그 집계 (2.1.345)**

- 코어(CLI·모델 제공자·게이트웨이·Windows/macOS·self-hosted runner) **85** · `[VSCode]` **10** · `[Claude Code on the web]` **8** · `[Remote Control]` **2**
- 성격: **안전·권한 기본값 강화** + **self-hosted runner 호환성 정리(breaking 6건)** + **로그인·관측성 확장** + **Windows·VS Code 안정성**

**태그 집계 (2.1.341)**

- 코어 **67** · `[VSCode]` **17** · `[Claude Code on the web]` **4** · `[Remote Control]` **2**
- 성격: **자격 증명 노출 축소**(샌드박스가 저장된 SSH·클라우드 로그인을 기본으로 읽지 않음) + **신뢰 경계 강화**(폴더 신뢰, 다른 저장소 worktree, 계정 전환) + **자동화·게이트웨이 확장**(`customHeadersHelper`, `/readyz`)

**원문 분량 변화**: 1,608,959바이트 → 1,636,110바이트(**+27,151**), **추가 226줄 · 삭제 0줄**. 2.1.340 블록 위에 두 버전이 통째로 삽입되었고, **기존 문장은 손대지 않았습니다**.

**두 버전의 관계**: 2.1.341에서 **샌드박스가 저장된 로그인을 읽지 못하게** 막았는데, 이것이 데스크톱·일부 구성에서 작업을 막자 2.1.345에서 **`allowedWorkspaceFolders`로만 샌드박스가 켜진 경우에 한해 되돌렸습니다**. 또 2.1.341이 넣은 **`Settings` 키 아래 관리 프로파일 값 적용**도 2.1.345에서 **다시 무시**로 돌아갔습니다. 즉 **하루 만에 일부 변경이 롤백**된 릴리스입니다.

---

## 2. 2.1.345 — 추가(Added) 16건

**워크플로·터미널 (2건)**

- **1.** **중단·실패한 워크플로 재개**: `/workflows`에서 **`p`** 를 누르면 실패했거나 직접 멈춘 워크플로를 이어서 돌립니다. **이미 끝난 에이전트는 다시 실행하지 않습니다**.
- **2.** **전체 화면에서 Shift-클릭 선택**: 드래그 없이 **시작점을 클릭하고 끝점을 Shift-클릭**해 텍스트를 선택합니다. **Shift-클릭을 Claude Code에 전달하는 터미널**에서 동작합니다.

**요금·모델 (2건)**

- **3.** **fast mode 사용 크레딧 안내**: 구독자에게 **fast mode가 사용 크레딧에서 차감**된다는 사실을 **시작 시(켜져 있을 때)** 와 **`/fast`** 에서 알립니다.
- **4.** **암호분석(cryptanalysis) 자동 모델 전환**: 안전장치(safeguards)가 **암호분석으로 표시한 메시지**는 **Fable 5.2 → Fable 5.1**, **Opus 5.5 → Opus 5** 로 **자동 전환**합니다.

**로그인 (1건)**

- **5.** **Workforce Identity(Vertex AI)·Microsoft Entra ID(Foundry) 로그인**: **Anthropic Enterprise Admin Console에서 관리되는 조직**은 **`/login`** 에서 이 두 방식을 쓸 수 있습니다. **gcloud·az를 대체**합니다.

**권한·샌드박스 관리 설정 (2건)**

- **6.** **`permissions.webFetchAllowRulesSkipAsk`**: 관리 설정에 넣으면, **모든 사이트를 묻도록 만드는 규칙이 있어도** 허용한 사이트는 **묻지 않고 가져옵니다**.
- **7.** **`sandbox.allowManagedExcludedCommandsOnly`**: 이 설정을 켜면 **관리자만** 명령을 샌드박스에서 제외할 수 있습니다.

**훅·관측성 (3건)**

- **8.** **훅이 받는 정보 확장**: **도구·권한·Stop 훅**이 **`model`** 과 **`context_window.context_window_size`** 를 받습니다.
- **9.** **OpenTelemetry 확장**: **`canonical_model`**(모든 제공자에서 같은 방식으로 모델을 지칭), **요청별 비용**, **컨텍스트 창 크기**, **로드되지 않은 플러그인 이벤트**가 추가되었습니다.
- **10.** **Bedrock·Vertex 경고**: **리전 설정이 모델과 맞지 않을 때**, **일부 모델 설정에만 `[1m]`이 붙었을 때** 경고합니다.

**self-hosted runner (2건)**

- **11.** **세션 시작 단계별 로그·지표**: 세션 시작의 **각 단계에 걸린 시간**, **실패한 `PreToolUse` 훅이 검사하지 못한 도구 호출**에 대한 로그 줄과 지표를 추가했습니다.
- **12.** **시작 중단·`--exec-path` 경고**: **Anthropic이 그 세션의 러너 시작을 포기할 때**, **`--exec-path`가 실행할 수 없는 파일을 가리킬 때** 경고합니다.

**`[VSCode]` (1건)**

- **13.** **터미널 명령·열린 탭 조회 도구**: Claude가 **최근 터미널 명령과 그 출력**을 보고, **열린 탭 목록**을 가져오는 도구가 생겼습니다. **권한 규칙으로 각각 묻게 하거나 끌 수 있습니다**.

**`[Claude Code on the web]` (2건)**

- **14.** **실행 중 서브에이전트 패널의 메시지 상자**: 대부분의 새 클라우드·Remote Control 세션에서 서브에이전트 패널에 **메시지 상자**가 생겼습니다(**Remote Control은 Claude Code v2.1.339 이상 필요**).
- **15.** **관리자용 "Retry on any runner"**: self-hosted 환경에서 대기 중인 세션이 **이미 실패한 러너들을 피해 대기**하고 있을 때, 관리자가 **아무 러너에서나 재시도**하도록 지정할 수 있습니다.

**`[Remote Control]` (1건)**

- **16.** **Fast mode 스위치**: claude.ai/code의 **모델 메뉴**에 Fast mode 스위치가 생겼습니다. **fast mode를 쓸 수 있는 세션**에만 표시됩니다(**Claude Code v2.1.340 이상 필요**).

---

## 3. 2.1.345 — 변경(Changed) 26건 (breaking 6건 포함)

### 3.1 안전·권한 (5건, 이 중 1건 breaking)

- **6.** **auto 모드가 훅 승인을 무시**: **스킬·명령·에이전트의 훅**이 내는 승인을 auto 모드가 **더 이상 인정하지 않습니다**. **내 설정(`settings.json`)과 플러그인의 훅**은 여전히 승인할 수 있습니다. → 남이 배포한 스킬이 스스로 승인해 자동 실행되던 경로가 닫혔습니다.
- **7.** **샌드박스 Bash도 똑같이 검사**: auto 모드가 **샌드박스 안에서 도는 Bash 명령을 일반 명령과 동일하게** 검사합니다. **`sandbox.autoAllowBashIfSandboxed`가 더 이상 그것들을 승인하지 않고**, **`Bash` 전체에 건 ask 규칙이 있으면 샌드박스 명령도 묻습니다**.
- **12.** **(breaking, 2.1.283 이후 적용분) 관리 `sandbox` 설정의 잘못된 값**: 값이 유효하지 않을 때 **더 이상 무시되지 않고**, **명령을 제한하거나 시작을 막을 수** 있습니다. **`claude doctor`가 대부분의 해당 값을 나열**합니다.
- **14.** **Claude Desktop 관리자(되돌림)**: **`allowedWorkspaceFolders`만으로 샌드박스가 켜진 경우**, Code 탭의 샌드박스 명령이 **저장된 SSH·클라우드 로그인을 다시 읽을 수 있습니다**.
- **9.** **macOS 관리 프로파일(되돌림)**: **`Settings` 아래의 `cleanupPeriodDays`·`desktopSessionCleanupPeriodDays`가 다시 무시**됩니다(2.1.341 이전과 같음). **`Settings` 밖에** 설정합니다.

### 3.2 대화·동작 (3건)

- **1.** **plan mode 판단 주체 변경**: Claude가 **Explore·Plan 에이전트를 쓸지 스스로 결정**하고, **접근 방식이 불명확할 때만** plan mode를 권합니다.
- **2.** **질문 후 동작 중단**: Claude가 **질문을 한 뒤**, 같은 응답에서 **계획해 둔 다른 동작을 더 이상 실행하지 않습니다**. 답을 받으면 **그 답으로 다시 판단**합니다.
- **3.** **auto memory 재개**: **"커밋한 뒤에는 항상 푸시해"** 처럼 **기억해 달라고 한 사전 승인**을 Claude가 **매번 묻지 않고 다시 실행**할 수 있습니다(2.1.341에서 막혔던 동작의 복원).

### 3.3 명령·모델 (3건)

- **4.** **`/release-notes` → `/changelog`**: 새 이름은 **마지막 업데이트 이후 무엇이 바뀌었는지** 보여 주고 **검색**할 수 있습니다. **이전 이름도 계속 동작**합니다.
- **5.** **`claude login` / `claude logout`**: 이제 **세션을 시작하지 않고** **`claude auth login` / `claude auth logout`** 을 안내합니다.
- **8.** **Bedrock·Vertex의 `/model` 목록**: **`ANTHROPIC_DEFAULT_OPUS_MODEL` 같은 설정으로 고정한 버전보다 오래된 버전도** 목록에 나옵니다. 목록을 직접 정하려면 **`modelPicker`** 를 씁니다.

### 3.4 플랫폼·런타임 (2건)

- **10.** **macOS computer use**: **새 프롬프트를 입력하면**, **지난 24시간 안에 허용한 앱**을 Claude가 다시 쓸 수 있습니다.
- **11.** **샌드박스 런타임 탐색 경로**: 샌드박스가 **`@anthropic-ai/sandbox-runtime`을 `PATH`에서** 찾습니다. **Java 도구가 네트워크를 잃으면 `--prefix ~/.npm-global`로 재설치**합니다.

### 3.5 로그인 관리자 (1건)

- **13.** **Workforce Identity 관리자(필수 조치)**: 사용자가 업데이트하기 **전에**, **`/gateway-sign-in/callback`으로 끝나는 리디렉트 주소를 IdP에 등록**합니다. 등록하지 않으면 **로그인할 수 없습니다**.

### 3.6 Windows (1건)

- **15.** **`claude purge` 동작 변경**: **`~/.claude`가 네트워크 공유를 가리키는 등 일부 구성**에서 **데이터를 그대로 두고 상태 1로 종료**합니다. 출력에 **직접 지울 목록**이 나옵니다.

### 3.7 self-hosted runner (10건, 이 중 breaking 6건)

- **16.** **유지 디스크 재개 세션 위험**: `--push-outcome-on-release`로 **유지한 디스크에서 세션을 재개**하면, **옛 파일 사본이 커밋에서 동료의 작업을 되돌릴 수 있습니다**. **세션마다 새 디스크**를 쓰라고 안내합니다.
- **17.** **(breaking) git에 넘기는 명령 변경**: **자체 `git` 스크립트를 git 자리에 두고 모르는 명령을 막는 구성**이면 **세션 시작과 플러그인 설치가 실패**할 수 있습니다.
- **18.** **(breaking) `--base-dir` 편집 권한**: macOS·Linux에서 **다른 샌드박스 세션도 그 디렉터리에서 시작**해야 하거나, **사용자·관리 설정에서 허용**해야 합니다.
- **19.** **(breaking) `--hooks-dir`**: 그 폴더가 **60초 동안 멈추거나 오류**를 내면 **러너 또는 세션이 시작되지 않을 수 있습니다**.
- **20.** **(breaking, 2.1.283 적용분) `--system-prompt`·`--append-system-prompt`**: 이제 **서버 프롬프트에 "덧붙이는" 텍스트**로 동작합니다. **대체하려면 플래그의 `-file` 형식**을 씁니다.
- **21.** **(breaking, 2.1.283 이후 적용분) TLS 검사 프록시**: Anthropic이 관리하는 git이 TLS를 들여다보는 프록시 뒤에 있으면 **`GIT_SSL_CAINFO`에 그 CA 파일을 지정**합니다. **`GIT_SSL_NO_VERIFY`만으로는 부족할 수 있습니다**.
- **22.** **`--push-outcome-on-release` 시간 제약**: **느린 푸시가 세션을 최대 15분 붙잡습니다**. 러너를 멈출 때 **최소 110초**를 주어야 합니다.
- **23.** **on-demand runner**: **등록을 계속 재시도**하고, 그동안 **`/healthz`가 응답하지 않습니다**. **liveness 프로브를 2분 이상**으로 설정합니다.
- **24.** **호스트 `settings.json`의 백그라운드 훅**: **프로젝트가 같은 훅을 나열해도 실행**됩니다. **한 곳에만 적지 않으면 두 번 실행**될 수 있습니다.
- **25.** **로그 줄 변경(알림 규칙 주의)**: 러너 종료 시 **`account workload drained`**, 그리고 **`RefreshToken call:`**·**`IssueSessionToken call:`** 로그를 찾도록 알림 규칙을 고칩니다.

### 3.8 `[Claude Tag]` (1건)

- **26.** **Claude Tag GA**: Slack의 Claude Tag가 **Team·Enterprise 플랜에서 베타를 종료하고 정식 출시**되었습니다.

---

## 4. 2.1.345 — 개선(improvements) 11건

**코어 (5건)**

- **1.** **시작 속도**: 프롬프트가 **최대 2초 빨리** 나타납니다.
- **2.** **화면 읽기 모드**: **MCP 질문·폼, 탭, `/diff`** 가 **무엇이 선택되어 있는지** 읽어 주고, **Ctrl+C로 프롬프트 입력란을 비웁니다**.
- **3.** **화면 읽기 모드**: **위·아래 키로 `/`·`@` 제안을 이동**하고, **화살표로 고르거나 이름 전체를 입력한 경우에만** Enter가 명령을 실행합니다.
- **4.** **자동 세션 제목**: 이제 **그 작업의 목표**를 제목으로 붙입니다.
- **5.** **`ANTHROPIC_BASE_URL` 프록시 뒤 비용**: **서브에이전트의 상태 줄이 쓰는 토큰이 크게 줄었습니다**.

**`[VSCode]` (2건)**

- **6.** **CPU·긴 세션 열기**: Claude가 응답하는 동안의 **CPU 사용**과, **길게 압축된 세션을 여는 속도**가 개선되었습니다.
- **7.** **좁은 채팅 패널의 권한 프롬프트**: **No·Submit이 화면 밖으로 나가는 일이 줄었습니다**.

**`[Claude Code on the web]` (4건)**

- **8.** **`/autocompact` 크기 기억**: 설정한 크기가 **같은 모델을 쓰는 이후 클라우드 세션 대부분에 저장**됩니다(터미널·VS Code에서는 **v2.1.340 이상** 필요).
- **9.** **예약 작업 재시도**: **일회성·Run now·API 트리거** 실행이 시작 중 **일시적 문제를 만나면 실패 대신 재시도**합니다.
- **10.** **저장소 접근 불가 카드**: Claude가 **원하는 저장소에 접근할 수 없을 때** 카드가 **저장소 이름을 표시**하고, **"See how to fix"가 GitHub 접근 점검**을 엽니다.
- **11.** **GitHub 이메일 미인증 안내**: 저장소·브랜치를 불러오지 못한 이유가 **이메일 미인증**일 때, 메시지가 **GitHub 이메일 설정으로 연결**됩니다.

---

## 5. 2.1.345 — 버그 픽스(bug fixes) 52건

원문 순서를 그대로 유지했습니다.

**코어 (1~37)**

- **1.** **Node.js 18·20에서 `npm install`이 6월 버전(2.1.197)** 을 설치하던 문제 — 버전을 고정하지 않으면 이제 **현재 버전**이 설치됩니다.
- **2.** **MCP 도구가 한 요청에 너무 클 때** 대화가 **"Prompt is too long"에 갇히던** 문제 (anthropics/claude-code#102389).
- **3.** **MCP 서버 설정을 고친 뒤 최대 15분 동안 그 서버를 건너뛰던** 문제, 그리고 **컴퓨터가 잠에서 깨어날 때 로컬 MCP 서버의 긴 호출이 타임아웃**되던 문제.
- **4.** macOS·Linux에서 **로컬 MCP 서버를 멈출 때 관계없는 프로그램까지 종료**되던 문제.
- **5.** **마켓플레이스를 읽을 수 없을 때 이름 변경 후 플러그인이 제거**되던 문제, **마켓플레이스 업데이트가 잘못된 `marketplace.json`을 가져오면 플러그인이 로드되지 않던** 문제.
- **6.** **Claude Code를 한 번도 열지 않은 컴퓨터에서 공식 플러그인의 `claude plugin install`이 실패**하던 문제.
- **7.** **Bitbucket이 `bitbucket.org` → `ssh.bitbucket.org`로 옮긴 뒤 SSH로 플러그인 마켓플레이스가 실패**하던 문제.
- **8.** **Bedrock·Vertex·Foundry의 `/model`이 계정이 쓸 수 없는 모델에 남게 하고**, **현재 모델의 다른 버전을 숨기던** 문제.
- **9.** **관리자가 기본 모델을 지정한 Enterprise 구성원이 자기 모델을 저장해 둔 경우**, `/model`이 **잘못된 기본 모델을 보여 주고 실행**하던 문제.
- **10.** **`ANTHROPIC_BASE_URL` 게이트웨이 뒤에서 재개한 대화가 다른 모델 ID로 바뀌어** 다음 메시지가 실패하던 문제.
- **11.** **Claude의 편집이 거부된 뒤 rewind가 내 파일 변경을 덮어쓰던** 문제.
- **12.** **API가 거부한 그림·문서가 알림 없이 대화에서 사라지던** 문제.
- **13.** **백그라운드 훅이 조용히 실패**하던 문제 — 이제 **실패가 보이고**, **`async` 훅이 코드 2로 끝나면 그 메시지가 Claude에 전달**됩니다.
- **14.** **`/cd` 뒤 프로젝트 설정의 훅이 잘못된 `$CLAUDE_PROJECT_DIR`을 받던** 문제, **`SessionStart` 훅이 만든 CLAUDE.md를 읽지 못하던** 문제.
- **15.** **`~/.claude/rules` 폴더에 읽을 수 없는 링크가 있으면 규칙이 무시**되던 문제.
- **16.** **worktree 세션·서브에이전트가 평범한 Bash 명령(반복문, `source`)을 거부**하던 문제.
- **17.** **`git status`가 느린 저장소에서 병렬 서브에이전트의 Bash 명령이 수 분씩 대기**하던 문제.
- **18.** **예약 작업의 서브에이전트가 작업 전체를 받아, 때로 전부 처리해 버리던** 문제 (anthropics/claude-code#115578).
- **19.** **서브에이전트의 백그라운드 작업이 끝난 뒤 worktree가 잠긴 채 남거나**, **서브에이전트가 끝나는 순간 메시지가 오면 그 worktree가 삭제**되던 문제.
- **20.** **rewind·재시도·메시지 편집 뒤 이미 끝난 백그라운드 에이전트를 기다리던** 문제.
- **21.** **"Send now"로 백그라운드로 보낸 명령을 Stop·Esc가 끝내지 못하던** 문제.
- **22.** **`claude agents`에서 `/stop`을 치면 새 세션이 시작**되던 문제 — 이제 **해당 세션을 열어 거기서 `/stop`하라고** 안내합니다.
- **23.** **재시작 뒤 긴 백그라운드 세션이 첫 턴에서 멈추던** 문제.
- **24.** **브랜치·커밋이 체크아웃되어 있지 않을 때 `/code-review`가 읽기마다 권한을 묻던** 문제.
- **25.** **방금 Write·Edit로 기존 스킬 폴더에 저장한 스킬을 부르면 "Unknown skill"** 이 나던 문제.
- **26.** **auto 모드가 평범한 작업을, Claude Code가 꺼 둔 도구(예: Windows PowerShell)를 우회하는 시도로 오인해 막던** 문제.
- **27.** **auto-memory를 끈 뒤에도 열린 대화에서 Claude가 계속 기억을 저장하던** 문제.
- **28.** **`~/.claude/projects`나 그 안의 프로젝트 폴더가 심볼릭 링크일 때 `claude purge`가 데이터를 남기고도 성공으로 보고**하던 문제 — 이제 **상태 1로 끝나고 지울 목록을 출력**합니다.
- **29.** **아주 큰 파일을 편집하는 세션에서 프롬프트마다 메모리 사용이 높던** 문제.
- **30.** **작거나 좁은 창에서** 질문·`/model`의 선택 항목, MCP 도구 프롬프트의 **"don't ask again"**, `/config`의 긴 설정 이름이 **가려지던** 문제.
- **31.** **전체 화면에서 선택 중 스크롤하면 복사한 텍스트가 반복되거나 순서가 뒤바뀌던** 문제.
- **32.** **홈 폴더에서 Claude Code를 시작하면 macOS가 이유 없이 폴더 접근을 요청**하던 문제.
- **33.** **Linux에서 쓰기 불가 폴더가 읽기 불가 폴더 안에 있을 때 샌드박스 명령이 시작되지 않던** 문제 (anthropics/claude-code#111621).
- **34.** **Linux에서 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`이 Bash의 `~/.profile` 로드를 막던** 문제.
- **35.** **`/voice on`이 알 수 없는 모드로 거부**되던 문제 (anthropics/claude-code#113361).
- **36.** **`modelPicker` 설정의 `opusplan` 행이 `/model`에 나오지 않던** 문제 (anthropics/claude-code#89690).
- **37.** **OpenTelemetry의 활성 시간이 응답 도중 컴퓨터가 잠든 시간까지 세던** 문제 (anthropics/claude-code#109242).

**클라우드·Remote Control (38~40)**

- **38.** **클라우드·Remote Control 세션이 권한 프롬프트에서 영원히 기다리거나, 모델 전환을 무시하거나, 고른 권한 모드를 바꿔 버리던** 문제.
- **39.** **Remote Control**: **시계가 앞서 있는 컴퓨터에서 요청 하나가 거부되면 세션이 끝나던** 문제, **`claude remote-control`이 화면 코드를 로그 파일에 쓰던** 문제.
- **40.** **Remote Control**: **터미널·VS Code가 닫힌 사이 이름을 바꾸면 세션이 옛 이름을 유지**하던 문제.

**Windows (41~42)**

- **41.** **Windows**: **한국어·일본어·중국어 명령 출력이 깨지던** 문제, **PowerShell에서 다운로드와 zip 명령이 느리던** 문제.
- **42.** **Windows**: **컴퓨터가 잠에서 깨어날 때 서브에이전트·워크플로가 실패**하던 문제.

**self-hosted runner (43~44)**

- **43.** **`--push-outcome-on-release` 세션이 느린 푸시 뒤 커밋을 잃던** 문제.
- **44.** **러너가 처리할 수 없는 출력에서 종료**되던 문제, **임시 폴더가 없는 세션을 떠맡던** 문제 — 작업 지시가 있는 세션은 **계속 등록을 재시도**합니다.

**`[VSCode]` (45~51)**

- **45.** **권한 프롬프트 아래에서 메시지를 입력한 뒤 Enter를 두 번 누르면 그 요청이 승인**되던 문제.
- **46.** **창을 열 때마다 세션 목록이 MCP 서버를 시작하고 세션 훅을 실행**하던 문제.
- **47.** **Claude가 아주 큰 파일의 일부를 읽을 때 창이 얼던** 문제.
- **48.** **Claude 패널에서 친 `/model`이 새 채팅에 모델을 저장하지 않던** 문제.
- **49.** **Bedrock·Vertex·Foundry에서 모델 선택기가 계정이 쓸 수 없는 모델에 남던** 문제.
- **50.** **권한 프롬프트가 스스로 닫힐 때, 채팅이 입력 중인 파일·채팅에서 키보드를 빼앗던** 문제.
- **51.** **다른 조직에 로그인되어 있을 때 회사 조직 로그인이 거부**되던 문제, **MCP 서버의 "Reopen sign-in page"가 죽은 페이지로 가던** 문제.

**`[Claude Code on the web]` (52)**

- **52.** **클라우드 세션에서 Claude가 작업 중일 때 "Add repository"가 사이드 패널에 아무것도 보여 주지 않던** 문제 — 이제 **고른 저장소가 바로 표시**됩니다.

---

## 6. 2.1.341 — 추가(Added) 6건

- **1.** **`customHeadersHelper`**: **모델 요청에 HTTP 헤더를 붙이는 명령**을 지정하는 설정입니다. **짧은 수명의 토큰이 필요한 게이트웨이**용입니다.
- **2.** **self-hosted runner 상태 확인**: **`--health-host 127.0.0.1`**, 오케스트레이터의 **`/readyz`** 페이지, **거부된 모델 요청**과 **세션 해제 방식** 지표가 추가되었습니다.
- **3.** **self-hosted runner 시작 경고**: **실행할 수 없는 훅**, **읽을 수 없는 호스트 설정**에 대해 시작 시 경고합니다.
- **4.** **`[Claude Code on the web]` 서브에이전트 자동 재개**: 클라우드 세션이 재시작된 뒤 **서브에이전트가 자동으로 이어서** 작업합니다. **권한 프롬프트에는 여전히 답할 수 있습니다**.
- **5.** **`[Remote Control]` "Compare against"**: claude.ai/code 세션의 **Changes 패널**에서 **푸시한 커밋을 다른 GitHub 브랜치와 비교**합니다.
- **6.** **`[Claude Tag]` 읽기 전용 수준**: 관리 설정에서 **github.com 저장소에 읽기 전용 수준**을 지정해, Claude가 **Slack에서 저장소를 읽되 푸시·코멘트는 하지 못하게** 합니다.

---

## 7. 2.1.341 — 변경(Changed) 18건

### 7.1 자격 증명·샌드박스 (3건)

- **1.** **샌드박스가 저장된 로그인을 읽지 않음**: 샌드박스 명령이 **저장된 SSH·클라우드 로그인을 기본으로 읽지 않습니다**. 하나만 허용하려면 **`sandbox.filesystem.allowRead`**, 전부 허용하려면 **`sandbox.credentials.preset`을 `"none"`** 으로 둡니다.
- **2.** **Claude Desktop 관리자(예외)**: Desktop에서는 **저장된 로그인 숨기기가 일시 중지**되었습니다. 단 **텔레메트리가 꺼져 있거나**, **서드파티 제공자에서 Claude Code 자체 설정이 샌드박스를 켜는 경우**는 예외입니다.
- **3.** **Claude Desktop 관리자(유지 방법)**: 계속 접근을 유지하려면 **관리 설정에서 `sandbox.credentials.preset`을 `"none"`** 으로 둡니다. **`parentSettingsBehavior: "merge"`가 없으면**, 그 위치의 **어떤 설정이든 샌드박스를 꺼 버립니다**.

### 7.2 신뢰 경계 (2건)

- **4.** **데모 모드·백그라운드 세션의 폴더 신뢰**: **`IS_DEMO` 환경과 백그라운드 세션**도 **폴더 신뢰를 묻습니다**. 건너뛰려면 **`~/.claude.json`의 `projects["<path>"].hasTrustDialogAccepted`를 `true`** 로 둡니다(Windows 경로는 `/` 사용).
- **5.** **다른 저장소의 worktree 사용 전 질문**: **신뢰하지 않은 다른 저장소(예: 서브모듈)의 worktree**를 쓰기 전에 묻습니다.

### 7.3 계정·자동화 (3건)

- **6.** **`claude -p` 계정 전환 확인**: **다른 계정·API 키의 세션을 이어가기 전에 멈춥니다**(순차 적용 중). **`--allow-account-switch`** 또는 **`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`** 로 계속할 수 있습니다.
- **7.** **auto 모드의 프로세스 중지 범위**: Claude가 **자기가 시작한 프로그램만 중지**하도록 지시합니다. 다른 프로그램을 멈추려면 **사용자가 요청**해야 합니다.
- **8.** **조직이 제한한 claude.ai 커넥터**: 자체 설정이 없는 도구는 **사용할 때마다 묻습니다**.

### 7.4 연결·표시 (4건)

- **9.** **MCP 로그인 로컬 포트**: 제공자가 **한 포트만 받는 경우** **`--callback-port`** 로 지정합니다.
- **10.** **"You should know" 플러그인**: 안내를 **덜 자주** 표시합니다.
- **11.** **대화상자 키 안내 소문자화**: **`enter to confirm`** 처럼 **소문자**로 바뀌었습니다. **옛 문구를 찾는 스크립트는 고쳐야** 합니다.
- **12.** **게이트웨이 시작 조건**: Claude Desktop이 제거한 `desktop` 설정이 있으면, **시작하지 않는 대신 경고하며 시작**합니다.

### 7.5 Windows (2건)

- **13.** **백슬래시를 두 배로 만든 훅과 충돌**: **`PreToolUse` 훅이 백슬래시를 두 배로 만든 명령은 대부분 거부**합니다. **그런 훅을 제거**하라고 안내합니다 — 2.1.340부터 불필요하고, **`rm`이 엉뚱한 파일을 지울 수 있습니다**.
- **14.** **바로가기·시스템 파일 보호**: **`.lnk` 바로가기와 시스템 파일**을 **쓰기·이동·삭제하기 전에 묻습니다**.

### 7.6 self-hosted runner (2건)

- **15.** **세션 시작 git 명령 확대**: **`symbolic-ref`·`for-each-ref`·`version`·`refs/worktree/`로의 페치** 등이 추가되었습니다. **`git` 래퍼는 이들을 허용**해야 합니다.
- **16.** **도구 목록이 아주 긴 세션의 시작 방식**: 래퍼 스크립트가 **`--session-args-file`·`--sdk-url`·`CLAUDE_CONFIG_DIR`를 전달**하고, **이 버전 이상으로 시작**해야 합니다.

### 7.7 `[VSCode]` (2건)

- **17.** **키보드 유지**: **권한 프롬프트·질문이 떠도 키보드는 메시지 상자에 남아**, 계속 입력할 수 있습니다.
- **18.** **신뢰한 폴더에서만 채팅**: **신뢰한 폴더에서만** 채팅이 시작됩니다. **홈 폴더도 포함**입니다.

---

## 8. 2.1.341 — 개선(improvements) 10건

**코어 (7건)**

- **1.** **압축 속도**: **`/compact`·auto-compact·`/rewind`가 초안 없이 요약을 바로 씁니다**.
- **2.** **플러그인 로드 속도**: 플러그인이 많을 때, 특히 **Windows에서** 빨라졌습니다.
- **3.** **에이전트 보기**: 보기가 열려 있는 동안 **끝난 에이전트가 1시간에서 4시간까지** 준비 상태로 남습니다.
- **4.** **계획 승인**: **"Yes"가 선택된 상태에서 입력을 시작하면**, 그 말이 **피드백으로 Claude에 전달**됩니다.
- **5.** **Linux·WSL 샌드박스**: 샌드박스가 시작되지 않을 때 **이유를 알려 줍니다**.
- **6.** **클라우드 세션 네트워크**: **내 네트워크 설정이 사이트를 막았다는 것을 Claude가 알 수 있어**, 다른 사이트를 시도하는 일이 줄었습니다.
- **7.** **관리 설정의 auto 모드 해제**: 조직에서 auto 모드를 끄면 **실행 중인 세션에도 곧 적용**됩니다.

**`[VSCode]` (1건)**

- **8.** **긴 채팅·세션 기록 속도**가 개선되었습니다.

**`[Claude Code on the web]` (1건)**

- **9.** **self-hosted 환경에서 세션 시작 실패 메시지**: 이제 **저장소를 준비하지 못했는지, 브랜치·태그를 찾지 못했는지** 알려 줍니다.

**`[Remote Control]` (1건)**

- **10.** **새 세션 시작 위치 선택**: claude.ai/code에서 **컴퓨터를 먼저 고르고, 그다음 폴더**를 고릅니다.

---

## 9. 2.1.341 — 버그 픽스(bug fixes) 56건

원문 순서를 그대로 유지했습니다.

**코어 (1~27)**

- **1.** **관리·사용자 설정 최상위에 `"defaultMode": "default"`가 있으면 세션이 auto 모드로 시작**하던 문제 — 이제 **manual 모드**로 시작합니다.
- **2.** **`DISABLE_TELEMETRY`·`DO_NOT_TRACK`이 설정되었거나 VS Code 편집기 텔레메트리가 꺼져 있으면**, claude.ai 계정의 **플러그인·스킬이 동기화되지 않던** 문제.
- **3.** **여러 세션이 동시에 원격 MCP 서버를 쓴 뒤 다시 로그인을 요구**하던 문제, **서버 질문에 대한 답이 유실**되던 문제.
- **4.** **이미지가 대화에서 빠지던** 문제.
- **5.** **큰 이미지가 많은 대화에서 압축이 실패**하던 문제, **큰 파일을 많이 읽은 턴이 "Autocompact is thrashing"으로 끝나던** 문제.
- **6.** **예약 작업이 여러 세션에서 동시에 돌거나**, **재시작된 백그라운드 세션에서 실행되지 않던** 문제.
- **7.** **백그라운드 세션이 재시작 뒤 첫 프롬프트나 도구 호출을 반복**하던 문제.
- **8.** **macOS 백그라운드 세션이 Mac에서 로그아웃하면 로그인·네트워크를 잃던** 문제 — 이제 **다음에 `claude agents`를 열 때 재시작**합니다.
- **9.** **auto 모드가 Sonnet 5.5·Haiku 5.5 같은 모델에서 일부 동작을 거부**하던 문제, **과금되는 안전 검사 안내가 답을 기다리지 않던** 문제.
- **10.** **데스크톱 앱·IDE에서 계획을 승인한 뒤 "Always allow" 규칙을 다시 묻던** 문제.
- **11.** **`claude -p`에서 재개한 세션이 앞선 메시지를 놓치거나**, **바뀌지 않은 파일의 편집을 거부**하던 문제.
- **12.** **`/compact` 같은 내장 명령이 실패할 때 오류 대신 빈 줄을 출력**하던 문제.
- **13.** **`/model`·`/fast`가 fast mode가 꺼져 있는데 켜졌다고 말하던** 문제.
- **14.** **한 턴에 큰 파일을 여러 번 편집하면 메모리가 1GB 이상 늘던** 문제(데스크톱·VS Code·`claude -p`).
- **15.** **데스크톱 앱에서 rewind·메시지 편집 뒤 Claude가 worktree 밖에서 작업**하던 문제.
- **16.** **macOS에서 Claude의 `pkill`이 데스크톱 앱의 다른 세션을 끝내던** 문제.
- **17.** **npm·git이 응답하지 않을 때 `claude doctor`·`claude update`·`/status`·플러그인 설치가 최대 10분 멈추던** 문제.
- **18.** **아주 큰 diff를 펼칠 때**, **MCP 서버 수천 개가 담긴 다른 에이전트 설정을 가져올 때**, **`FileChanged` 훅이 지켜보는 파일 수천 개를 바꿀 때** 멈추던 문제.
- **19.** **세션을 백그라운드로 옮긴 뒤 끝난 서브에이전트가 메시지를 받지 못하던** 문제.
- **20.** **업데이트 뒤 에이전트 보기가 새 세션의 `/model`·`/effort`·`/fast` 선택을 잊던** 문제.
- **21.** **Xcode·Swift·Android Gradle 테스트 실패가 다른 명령으로 파이프되면 실패로 표시되지 않던** 문제.
- **22.** **Claude Code가 다른 프로그램의 `settings.json` 편집을 되돌리거나**, **오타 난 권한 규칙을 경고 전에 삭제**하던 문제.
- **23.** **서버 설정에 유효한 값이 하나도 없을 때 `cleanupPeriodDays`를 뺀 MDM·`managed-settings.json` 규칙이 무시**되던 문제 — 이제 **시작을 막을 수도 있습니다(`sandbox.failIfUnavailable`)**.
- **24.** **macOS 관리 프로파일에서 `Settings` 키 아래 설정이 무시**되던 문제 — 그 위치의 **`cleanupPeriodDays`가 이제 오래된 대화를 지웁니다**(2.1.345에서 다시 무시로 롤백).
- **25.** **2.1.340 이후 자격 파일이 자체 토큰 서비스를 가리킬 때 Vertex 요청이 거부**되던 문제 — 계속되면 **`CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS`** 에 그 호스트를 지정합니다.
- **26.** **프록시가 필요한 네트워크에서 AWS 프로파일이 역할을 수임할 때, 데스크톱 앱의 Bedrock 요청이 실패**하던 문제.
- **27.** **`claude --teleport`가 세션 링크를 받지 않고**, **`/teleport`가 필요 없이 다시 로그인을 요구**하던 문제.

**클라우드·Chrome·터미널 (28~34)**

- **28.** **클라우드 세션에서 `/code-review`가 저장소의 `REVIEW.md`를 따르지 않던** 문제.
- **29.** **클라우드 세션이 메시지에 답하지 않거나, Stop을 무시하거나, rewind가 지운 메시지를 되살리던** 문제.
- **30.** **Chrome의 Claude가 다른 세션의 브라우저로 바뀌거나**, **연결이 응답을 멈췄는데 "브라우저가 연결되지 않았다"고 말하던** 문제.
- **31.** **`claude attach`가 강제 종료되면 터미널을 못 쓰게 되고**, **다른 프로그램이 끝난 뒤 키보드가 멈추던** 문제 — 이제 **Enter로 복구**됩니다.
- **32.** **빠르게 입력하거나 받아쓰기할 때 "down"·"escape" 같은 단어가 메뉴·질문의 키로 동작**하던 문제.
- **33.** **전체 화면에서 선택한 텍스트가 복사되지 않거나**, **맨 아래로 스크롤한 뒤 새 출력을 따라가지 않던** 문제.
- **34.** **아주 긴 목록에서 항목이 빠지고**, **목록 안의 표가 평문으로 보이고**, **힌디어·벵골어 등이 창 오른쪽에서 잘리던** 문제.

**Remote Control (35~37)**

- **35.** **Remote Control**: **요청 하나가 거부되면 연결이 끊기던** 문제, **"Stop all tasks"를 눌러도 Claude가 스스로 다시 시작**하던 문제.
- **36.** **Remote Control**: **재연결 뒤 세션 제목이 바뀌거나**, **새 이름이 VS Code·Claude 앱에 전달되지 않던** 문제.
- **37.** **Remote Control**: **안전장치가 대화를 다른 모델로 전환했을 때 휴대폰·웹이 알려 주지 않던** 문제.

**Windows (38~39)**

- **38.** **Windows**: **앱을 종료한 뒤에도 Claude가 실행한 명령이 계속되고**, **rewind 뒤에도 백그라운드 명령이 계속되던** 문제.
- **39.** **Windows**: **VS Code에서 신뢰한 폴더를 터미널에서 다시 묻거나** 그 반대이던 문제.

**self-hosted runner (40~43)**

- **40.** **Anthropic API가 러너에 대기를 요청할 때**, **도구 목록이 아주 길 때**, **git 페치가 실패하거나 남았을 때 세션이 시작되지 않던** 문제.
- **41.** **러너가 열린 파일 수를 다 쓰면 모든 세션이 끝나던** 문제, **내부 오류 뒤 세션이 실행된 채 남던** 문제.
- **42.** **서버나 프록시가 세션을 거부했을 때 세션 worktree가 삭제**되던 문제, **세션이 다른 대화를 집어 들던** 문제.
- **43.** **세션 후 훅이 띄운 프로그램이 도는 동안 러너가 종료되지 않던** 문제, **훅이 끝없이 출력할 때 시간 제한·종료를 무시하던** 문제.

**`[VSCode]` (44~53)**

- **44.** **창 새로고침 뒤 세션이 다시 열릴 때**, 또는 **Claude 탭이 다른 창으로 옮겨갈 때 메시지 상자 텍스트가 유실**되던 문제.
- **45.** **연 폴더가 Windows 네트워크 공유의 최상위일 때 채팅·세션 기록이 사라지던** 문제.
- **46.** **AWS 로그인이 1분을 넘길 때 Amazon Bedrock에서 채팅이 시작되지 않던** 문제 — 이제 **기다리는 동안 링크와 코드가 표시**됩니다.
- **47.** **5만 자가 넘는 붙여넣기가 거부**되던 문제 — 이제 **약 150KB까지 첨부**됩니다.
- **48.** **다른 확장이나 페이지 번역기가 채팅 텍스트를 바꾸면 "Something went wrong" 오류**가 나던 문제.
- **49.** **effort 슬라이더를 Max로 올린 뒤 새 세션이 "Extra high"로 시작**하던 문제.
- **50.** **`@terminal` 멘션이 다른 터미널의 출력을 보내거나 아무것도 보내지 않던** 문제.
- **51.** **Claude Code를 여는 링크가 프롬프트를 잘라 먹거나 깨뜨리던** 문제.
- **52.** **터미널의 Claude가 어느 파일이 열려 있는지 클릭 전까지 모르던** 문제.
- **53.** **Session history에서 유휴 채팅을 보관한 뒤에도 Claude가 계속 실행**되던 문제.

**`[Claude Code on the web]`·`[Code Review]` (54~56)**

- **54.** **세션을 시작할 수 없을 때 반복 예약 작업이 건너뛰어지고**, **서브에이전트가 일하는 중인데 완료로 표시**되던 문제.
- **55.** **`/goal`로 목표를 설정한 뒤 작업 표시와 Stop 버튼이 사라지던** 문제.
- **56.** **`[Code Review]`**: **URL 경로의 ID처럼 꺾쇠 안에 있는 자리표시자 이름**이 GitHub 리뷰 코멘트에서 빠지던 문제.

---

## 10. 〈Best practices for Claude Code〉 문구 수정 3건 (+390바이트)

동작·권장이 **바뀐 곳은 한 곳(Stop 훅 예외)** 이고, 나머지 둘은 **표현 정비**입니다.

| # | 위치 | 이전 문구 | 새 문구 | 읽는 법 |
|---|---|---|---|---|
| 1 | **작업 완료 보장 — Stop 훅** | `This one is enforced by Claude Code (the harness), so the turn doesn't end until the typecheck passes or the block limit is reached.` | `…enforced by Claude Code (the harness), with exceptions such as the block limit and structured output that matches your schema.` | **Stop 훅도 예외가 있다**는 점이 명시되었습니다. **블록 한도**에 닿거나, **출력이 스키마에 맞는 구조화 출력**이면 턴이 끝날 수 있습니다. "훅을 걸면 무조건 통과할 때까지"라는 기대는 **구조화 출력을 쓰는 파이프라인에서 어긋납니다**. |
| 2 | **자동 포맷 훅 확인** | `…The saved file comes back with the indentation fixed.` (문단 끝) | 같은 문장 + `To also format files that Claude changes with a shell command such as sed -i, add a hook that scans the working tree for changed files.` | **`sed -i` 같은 셸 명령으로 바꾼 파일은 포맷 훅이 잡지 못합니다.** **작업 트리(working tree)를 훑어 바뀐 파일을 찾는 훅**을 추가해야 합니다. |
| 3 | **migrations 차단 규칙** | `…exits with code 2 for any path under migrations/. You don't have to write it yourself: write a hook that blocks edits to the migrations folder works as a prompt, and /hooks shows the result.` | `…exits with code 2 for paths under migrations/. Ask Claude to write a hook that blocks edits to the migrations folder, then check /hooks. To block edits by some shell commands too, add an Edit(./migrations/**) deny rule.` | ① **`any`(모든 경로)가 빠져** 표현이 정확해졌습니다. ② **"직접 쓸 필요 없다"는 단정이 "Claude에게 시키고 `/hooks`에서 확인"** 으로 바뀌었습니다. ③ **셸 명령으로 하는 편집까지 막으려면 `Edit(./migrations/**)` deny 규칙**을 함께 걸어야 합니다 — 훅만으로는 셸 편집을 못 막습니다. |
| 4 | **`/effort max` 설명** | `…so you pay more for an answer that may be no better than high would have given you.` | `…so the answer costs more and may be no better than high would have given you.` | **"당신이 더 낸다"에서 "그 답의 비용이 더 든다"** 로 주어를 바꾼 표현 정비입니다. 뜻은 같습니다. |

> 실무 의미: 2번·3번은 **"훅 하나로 다 막힌다"는 오해를 없애는 수정**입니다. 셸로 파일을 고치거나 지우는 경로가 남아 있다면, **포맷은 작업 트리 스캔 훅**, **보호는 `Edit()` deny 규칙**을 함께 두는 구성이 문서의 권장입니다.

---

## 11. Claude Code 문서 목차(llms.txt) 변경 12줄

| 위치 | 변경 |
|---|---|
| `Desktop application` 설명 | 길게 나열하던 기능 소개 → **"Claude Desktop의 Code 탭 레퍼런스"** 로 압축(병렬 세션, diff 검토, 앱 미리보기, computer use, 커넥터, 엔터프라이즈 구성) |
| `Auto mode classifier request charges` 설명 | **"Claude Code가 이 세션이 auto 모드의 무과금 분류기 요청 대상이 아니라고 알리는 안내를 해결"** 로 문장 정리(의미 동일) |
| 다국어 인덱스 11줄(프랑스어·독일어·이탈리아어·일본어·스페인어·한국어·중국어 간체·번체·러시아어·인도네시아어·브라질 포르투갈어) | 페이지 수 **`220 pages` → `223 pages`** |

> 메모: 이번 목차 diff에는 **새 문서 줄이 추가되지 않았습니다**. 즉 **번역 인덱스가 가리키는 페이지 수 표기만 223으로 올라갔고**, 한국어 인덱스(https://code.claude.com/docs/_llms/ko.txt)의 **페이지 구성은 확인하지 않았습니다**(원문 diff 범위 밖).

---

## 12. 실무 체크리스트

- **1.** **버전 확인**: `claude --version` — 이번 내용은 **2.1.345 이상**에서 적용됩니다.
- **2.** **auto 모드 감사(먼저)**: **스킬·명령·에이전트 훅의 승인이 무시**되고, **샌드박스 Bash가 일반 명령처럼 검사**됩니다. 무인 파이프라인이 "훅이 알아서 승인"에 기대고 있었다면 **명시적 allow 규칙**으로 바꾸고, **`Bash` 전체 ask 규칙**이 샌드박스 명령까지 묻는다는 점을 확인합니다.
- **3.** **관리 `sandbox` 설정 점검**: 잘못된 값이 **조용히 무시되지 않고 명령 제한·시작 실패**로 이어집니다. 업데이트 전 **`claude doctor`** 로 목록을 뽑아 고칩니다.
- **4.** **샌드박스 예외 권한 잠그기**: 조직에서 예외 명령을 관리자만 정하려면 **`sandbox.allowManagedExcludedCommandsOnly`** 를 켭니다.
- **5.** **웹 페치 프롬프트 줄이기**: "모두 묻기" 규칙을 유지하면서 허용 사이트는 조용히 넘어가려면 **`permissions.webFetchAllowRulesSkipAsk`** 를 씁니다.
- **6.** **self-hosted runner 업데이트 순서**: ⓐ **git 래퍼 허용 목록**(`symbolic-ref`·`for-each-ref`·`version`·`refs/worktree/`), ⓑ **TLS 검사 프록시면 `GIT_SSL_CAINFO`**, ⓒ **`--system-prompt`는 `-file` 형식**, ⓓ **`--base-dir`** 접근 권한, ⓔ **`--hooks-dir` 60초 응답**, ⓕ **종료 여유 110초**, ⓖ **세션마다 새 디스크**. 이 중 하나라도 어긋나면 **러너·세션이 시작되지 않습니다**.
- **7.** **상태 프로브 조정**: on-demand runner는 등록 재시도 동안 **`/healthz`가 응답하지 않습니다**. **liveness 프로브 2분 이상**, 새로 생긴 **`/readyz`** 는 오케스트레이터용으로 활용합니다.
- **8.** **Workforce Identity 준비**: 사용자 업데이트 전에 IdP에 **`/gateway-sign-in/callback`** 리디렉트를 등록합니다. **등록이 늦으면 그 조직은 로그인 불가**입니다.
- **9.** **로그 기반 알림 갱신**: 러너 종료는 **`account workload drained`**, 인증 관련은 **`RefreshToken call:`·`IssueSessionToken call:`** 로 바뀌었습니다. 기존 패턴으로 알림을 걸어 두었다면 **조용히 끊깁니다**.
- **10.** **계정·세션 자동화 정비**: `claude login/logout`은 **안내만** 하므로 스크립트를 **`claude auth login/logout`** 으로 바꿉니다. `claude -p`가 **다른 계정 세션 앞에서 멈추는** 동작이 순차 적용 중이니, 계정을 섞어 쓰는 배치는 **`--allow-account-switch`** 또는 계정 분리를 검토합니다.
- **11.** **관측성 연결**: OpenTelemetry의 **`canonical_model`·요청별 비용·컨텍스트 창 크기**로 **제공자별 모델명 차이를 흡수한 비용 집계**가 가능해졌습니다. 훅에서 **`model`·`context_window_size`** 를 받아 로그에 남기면 모델 전환 추적이 쉬워집니다.
- **12.** **Windows 현장 점검**: **`.lnk`·시스템 파일** 작업이 이제 묻습니다(무인 실행은 allow 규칙 필요). **백슬래시를 두 배로 만드는 `PreToolUse` 훅은 제거**합니다. **`claude purge`가 상태 1로 끝나면 출력의 목록을 보고 직접 지웁니다**.
- **13.** **VS Code 정책**: **터미널 명령·열린 탭 조회**를 막으려면 **`mcp__claude-vscode__getTerminalCommands`·`getOpenTabs`** 를 `ask`/`deny`로 둡니다. **신뢰한 폴더에서만 채팅이 시작**되므로, 자동화로 폴더를 열어 쓰는 환경은 **폴더 신뢰를 미리 설정**합니다.
- **14.** **문서·교육 갱신**: **`/release-notes` → `/changelog`**, **plan mode는 Claude가 필요할 때만 권유**, **질문 뒤 다른 동작 중단** — 사내 가이드의 화면 설명과 자동화 타임아웃을 함께 손봅니다.

---

## 13. 원문 링크

- 체인지로그: https://code.claude.com/docs/en/changelog.md · 원본 https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 모범 사례: https://code.claude.com/docs/en/best-practices.md
- 문서 목차: https://code.claude.com/docs/llms.txt · 한국어 인덱스 https://code.claude.com/docs/_llms/ko.txt
- Stop 훅 입력·결정 제어: https://code.claude.com/docs/en/hooks.md#stop-input · https://code.claude.com/docs/en/hooks.md#stop-decision-control
- 훅 매처(작업 트리 스캔): https://code.claude.com/docs/en/hooks-guide.md#filter-hooks-with-matchers
- 권한 규칙이 읽기·편집에 미치는 범위: https://code.claude.com/docs/en/permissions#what-read-and-edit-rules-cover
- 권한 모드·auto 모드: https://code.claude.com/docs/en/permission-modes.md
- 샌드박스: https://code.claude.com/docs/en/sandboxing.md · 관리 설정: https://code.claude.com/docs/en/managed-settings.md
- self-hosted 환경(러너): https://code.claude.com/docs/en/self-hosted-environments.md · 레퍼런스 https://code.claude.com/docs/en/self-hosted-environments-reference.md
- OpenTelemetry: https://code.claude.com/docs/en/monitoring-usage.md
- 직전 정리: `일반자료/2026/12/10/Claude_Code_공식문서_업데이트_2026-12-10.md` (VS Code 문서 4분할) · `일반자료/2026/12/09/Claude_Code_공식문서_업데이트_2026-12-09.md` (2.1.340)
