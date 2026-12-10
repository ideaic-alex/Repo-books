# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 9일 (10건)

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-10 기준)

> **한 줄 요약:** 12월 9일자에 **열 가지**가 한꺼번에 올라왔고, 중심은 **에이전트를 오래 걸리는 도구와 함께 굴리는 방식**입니다. ① Messages API의 **async tools가 정식 출시(GA)** 되어, 느린 도구 호출에 `status: "running"`으로 먼저 답하고 결과는 나중에 보내면 **Claude가 그동안 다른 일을 계속합니다**. ② 같은 기능이 **Claude Managed Agents에서는 베타**(세션 생성 시 `async_tools: {"type": "enabled"}`)로 들어왔습니다. ③ Managed Agents **커스텀 도구에 permission policy**(`auto`·`always_ask`·`always_allow`)가 생겨 서버가 호출마다 허용·거부·질문을 판단합니다. ④ 관리자 쪽은 **Admin API로 IP allowlist 조회·교체(beta)**, **Compliance Access Key로 Connectors API 읽기(beta)**, **Activity Feed의 Microsoft Purview 민감도 레이블(beta)**, **Security posture 정식 출시**, **telemetry destination 변경 권한 축소**가 들어왔습니다. ⑤ self-hosted Managed Agents에는 **에이전트 일시정지(pause)** 와 **workload authorization grants(beta)** 가 추가되었습니다. 함께 **12월 3일 절에 remote session 목록의 `order_by=updated_at` 폴링** 1줄이 보강되었습니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-10 조회 · 원문 166,900바이트 · SHA-256 `22d4b5fa29c18d733fb8f14b4ed9f3d31b7f90f9a0a8a88da20065fc22b9b22e` |
| 새로 추가된 날짜 | **2026년 12월 9일 (10건)** + 12월 3일 절 보강(1건) |
| 직전 비교 기준 | 2026년 12월 8일 (이전 스냅샷 상단, 161,801바이트 · SHA-256 `f6b3b5dd52c1bf0ce9914b2bf51010a9dac8405fc3a2ad27b9bca436bf6789fe`) |
| 이전 스냅샷 대비 diff | **추가 14줄 · 삭제 0줄(+5,099바이트)** — 12월 8일 블록 위에 **12월 9일 블록 13줄**(제목+빈 줄+10개 항목+빈 줄)이 삽입되고, **12월 3일 절 끝에 1줄**이 추가되었습니다. 기존 문장은 수정되지 않았습니다. |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약 — 누가 무엇을 얻고, 무엇을 조심해야 하나

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Messages API async tools GA** | 느린 도구(테스트 실행·빌드·외부 작업)에 **먼저 `status: "running"` 결과를 보내고** 결과는 준비되면 보냅니다. 그동안 Claude는 **다른 도구를 호출하고 사용자 메시지에 답합니다**. 지금까지는 느린 도구 하나가 **같이 호출한 빠른 도구의 결과까지 막았습니다**. |
| ⚠️ | **`wait` 도구를 직접 선언해야 함** | `tools`에 **`wait` 도구를 선언**해야, Claude가 "할 일이 없고 결과만 기다리는" 상황에서 그 도구를 호출합니다. 선언하지 않으면 **턴이 끝나버려** 대기 중이라는 표시가 사라집니다. |
| ⚠️ | **API는 타임아웃·실행 목록을 관리하지 않음** | 서버가 **연결을 붙잡지 않고, 타임아웃을 재지 않고, 어떤 호출이 실행 중인지 알려주지 않습니다**. **실행 추적·대기·결과 전송은 전부 애플리케이션 몫**입니다. |
| 🆕 | **Managed Agents async tools (beta)** | 세션을 만들 때 **`async_tools: {"type": "enabled"}`**. 켜면 에이전트가 도구를 직접 부르지 않고 **짧은 스크립트를 써서** 부르고, Anthropic 서버가 그 스크립트를 실행합니다. **기존 클라이언트는 이벤트에 답하는 부분을 고쳐야** 합니다. |
| 🆕 | **커스텀 도구 permission policy** | `auto`(서버가 호출마다 판단) · `always_ask`(매번 승인) · `always_allow`(검사 없이 실행). **정책이 없는 커스텀 도구는 API 응답에 `always_allow`로 표시**되므로, **`ant apply` 전에 `ant`를 업데이트**해야 합니다. |
| 🔒 | **IP allowlist Admin API (beta)** | 조직 IP allowlist를 **코드로 조회·교체**합니다. **쓰기는 전체 목록 교체**이고 **`ip_ranges_version`을 함께 보내야** 합니다. allowlist가 켜져 있으면 **요청을 보내는 주소가 목록에 있어야** 하고, **Console Admin API 키는 모두 이 목록을 교체할 수 있습니다**(권한이 넓어졌다는 뜻). |
| 🆕 | **Compliance Access Key로 Connectors API** | `read:compliance_org_data` 키가 **조직의 커넥터·커넥터 요청·차단 목록**을 읽습니다. **`anthropic-beta: ce-connectors-2026-09-16` 헤더가 없으면 404**입니다. **읽기는 활동으로 기록되지 않고**, 승인·거부 같은 쓰기는 **Enterprise Admin API 키** 몫입니다. |
| 🆕 | **MIP 민감도 레이블 (beta)** | 채팅·프로젝트에 올린 **Word·Excel·PowerPoint·PDF**의 **Microsoft Purview 민감도 레이블**을 Activity Feed와 파일 메타데이터·메시지 엔드포인트에서 볼 수 있습니다. **Anthropic이 파일에서 직접 읽으므로 Purview 설정이 필요 없습니다.** |
| ⚠️ | **telemetry destination 변경 권한 축소** | **Console API 키(Admin API 키 포함)는 조회·테스트만** 가능합니다. 추가·변경·비활성·삭제는 **Console, 관리자로 로그인한 `ant` CLI, 서비스 계정의 `org:admin` 토큰**으로 해야 합니다. **이때 `ANTHROPIC_API_KEY`를 비워 둬야** 합니다. |
| 🆕 | **Security posture GA** | claude.ai의 **Security posture(Security Center)** 페이지가 기록하는 **보안 통제·위험 수용(attestation) 변경**을 Compliance API로 읽을 수 있습니다. **설정을 바꾸지는 않고 보고만** 합니다. |
| 🆕 | **self-hosted: 에이전트 pause** | 요청 한 번으로 **에이전트의 실행 중 세션을 끊고 새 작업을 거부**합니다. 다만 **샌드박스 종료를 되돌릴 수 없고**(`/workspace` 볼륨 밖 프로세스·로그·파일 소실), **탈취된 샌드박스는 멈추지 못합니다**. |
| 🆕 | **self-hosted: workload authorization grants (beta)** | 서버가 **에이전트별 OAuth 액세스 토큰**을 직접 받아, **사용자가 준 토큰 없이** 인가 서버가 보호하는 MCP 서버를 호출합니다. **서명 키를 가진 사람은 어떤 에이전트로도 서명할 수 있으니** 키 관리가 곧 권한입니다. |
| ℹ️ | **12월 3일 절 보강** | Compliance API **remote session 목록**에서 **`order_by=updated_at` + `updated_at.gte`/`.gt`** 로 **특정 시점 이후 활동이 있는 세션만** 받습니다. 전체 목록을 매번 넘기던 폴링을 줄일 수 있습니다. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 9일 · **10건**
- **성격**: ① **에이전트 실행 모델 확장**(async tools GA·Managed Agents 베타, 커스텀 도구 권한 정책) ② **관리자·컴플라이언스 API 확장**(IP allowlist, Connectors, MIP 레이블, Security posture GA) ③ **권한 경계 조정**(telemetry destination은 조회·테스트만) ④ **self-hosted 운용 도구**(pause, WAG)
- **원문 분량 변화**: 161,801바이트 → 166,900바이트(**+5,099**), 줄 수 기준 **추가 14줄 · 삭제 0줄**
- **직전 블록과의 관계**: 12월 8일의 Centralized Management GA·Activity Feed 확장·workload authorization grants(Claude API) 흐름이 **self-hosted와 Messages API 쪽으로 이어졌습니다**. 12월 9일 항목 중 **Admin API 키의 권한을 오히려 줄인 것**(telemetry destination)과 **IP allowlist는 넓힌 것**이 함께 들어와, 키를 어디에 쓰는지 다시 정리할 시점입니다.

---

## 2. 에이전트 실행 — async tools (정식·베타)와 커스텀 도구 권한

### 2.1 Messages API async tools 정식 출시 (GA)

**원문 (그대로)**

> We’ve launched [async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) on the Messages API. Your application can now answer a slow tool call right away with a `tool_result` block whose `status` is `"running"`. Claude keeps working, and you send the tool's result when it's ready. Declare the new wait tool in `tools`, and Claude calls it when it has nothing else to do or say until a result arrives. See [API support for async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#availability-feature-support) for the platforms and models that support them. To check a model in code on the Claude API, read its `capabilities.async_tools.supported` value from the [Models API](https://platform.claude.com/docs/en/api/models/list). To get the types, update to the [latest version of the SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/overview#latest-versions).

**번역·정리**

- Messages API에서 **async tools가 출시**되었습니다.
- 느린 도구 호출에 대해 애플리케이션이 **곧바로 `status: "running"`인 `tool_result` 블록으로 답할 수 있습니다**.
- Claude는 **계속 일하고**, 결과가 준비되면 **그때 결과를 보냅니다**.
- **`tools`에 `wait` 도구를 선언**하면, Claude가 **결과가 올 때까지 할 일이나 할 말이 없을 때** 그 도구를 호출합니다.
- 지원 플랫폼·모델은 문서의 "API support" 표에서 확인합니다. 코드에서는 **Models API의 `capabilities.async_tools.supported`** 값으로 확인합니다.
- **타입 정의가 필요하면 SDK를 최신 버전으로** 올립니다.

**동작 방식(상세 문서에서 확인한 내용)**

| 용어 | 뜻 |
|---|---|
| **first result** | 호출 직후 `user` 메시지에 들어가는 첫 결과 |
| **late result** | 같은 호출에 대한 이후 결과 |
| **running result** | `status: "running"`인 `tool_result` — **호출을 열어 둡니다** |
| **final result** | 그 밖의 `tool_result` — **호출을 끝냅니다** |
| **async call** | 첫 결과가 running result인 호출. **final result가 `messages`에 들어갈 때까지 running** |
| **progress update** | running result인 late result |

- 일반 호출은 **결과 하나**를 받고 그때까지 대화가 멈춥니다. async 호출은 **결과를 여러 번** 받을 수 있어, 도구가 도는 동안 **대화가 이어집니다**.
- API는 **대기 중에 연결을 열어 두지 않고, 타임아웃을 재지 않고, 어떤 호출이 실행 중인지 보고하지 않습니다**. 호출 상태는 **오직 대화(`messages`)에서 읽습니다**. 실행·추적·대기·결과 전송은 **애플리케이션 책임**입니다.
- 용도는 **분 단위로 걸리는 커스텀 도구**(테스트 실행, 빌드, 다른 시스템의 작업)입니다. **몇 초 안에 끝나는 도구는 일반 결과가 더 단순**합니다(늦게 보내면 보통 요청·응답이 한 번 더 들기 때문).
- 공식 문서는 **위험한 단계(배포·결제)를 밟는 도구**라면 "Handle async tool output safely"를 먼저 읽으라고 안내합니다.

**지원 범위(문서 표 기준)**

- **Claude API**: Claude Fable 5.2/5.1/5, Mythos 5.2/5.1/5, Opus 5.5/5, Sonnet 5.5/5, Haiku 5.5, Opus 4.8 등
- **Amazon Bedrock**: Fable 5.1/5, Mythos 5.1/5, Opus 5.5/5, Sonnet 5.5/5, Haiku 5.5, Opus 4.8
- **Claude Platform on AWS**: Fable 5.2/5.1/5, Opus 5.5/5, Sonnet 5.5/5, Haiku 5.5, Opus 4.8
- **Microsoft Foundry**: Anthropic 호스팅은 Claude API와 같은 범위, **Azure 호스팅은 Opus 5.5/5, Sonnet 5.5/5, Haiku 5.5, Opus 4.8**
- **데이터 처리**: **ZDR 적격**(Covered Models 제외). **메시지 스레드를 쓰지 않으면 async tools 자체는 저장을 늘리지 않고**, 스레드를 쓰면 그 스레드의 보존 정책이 실행 중 호출까지 포함한 대화 전체에 적용됩니다. **HIPAA는 적격이 아닙니다.**

**실무 포인트**

- **도구 루프를 직접 돌리는 팀**은 "느린 도구 하나가 대화 전체를 막는" 구조를 이제 끊을 수 있습니다. 다만 **실행 상태를 스스로 저장**해야 하므로, **서버리스처럼 인스턴스가 사라지는 환경**에서는 실행 상태를 **외부 저장소에 두는 설계**가 먼저 필요합니다.
- **`wait` 도구를 선언하지 않으면** 결과를 기다리는 구간에서 Claude가 **턴을 끝내버립니다**. "대기 중" 표시나 진행 안내를 사용자에게 보여 주려면 **`wait` 선언이 전제**입니다.
- **SDK를 최신으로** 올리지 않으면 새 블록 타입이 **타입 오류**로 걸립니다. 배포 전에 `capabilities.async_tools.supported`로 **모델별 지원 여부를 코드에서 확인**하는 편이 안전합니다.

### 2.2 Managed Agents async tools 베타

**원문 (그대로)**

> We’ve launched async tools in beta for Claude Managed Agents. With async tools, the agent can keep working and respond to your messages while its tool calls run. To turn them on, set `async_tools` to `{"type": "enabled"}` when you create a session. Async tools change how your client answers tool calls, so read [Async tools in Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/async-tools) first.

**번역·정리**

- **Claude Managed Agents**에서 async tools가 **베타**로 출시되었습니다.
- 도구 호출이 도는 동안 **에이전트가 계속 일하고 메시지에 답합니다**.
- 켜려면 **세션을 만들 때 `async_tools`를 `{"type": "enabled"}`로** 설정합니다.
- **클라이언트가 도구 호출에 답하는 방식이 바뀌므로** 먼저 상세 문서를 읽습니다.

**동작 방식(상세 문서에서 확인한 내용)**

- async tools를 켠 세션에서 에이전트는 **내장 도구·MCP 도구·커스텀 도구를 직접 호출하지 못합니다**. 대신 **짧은 스크립트를 써서** 호출하고, **Anthropic 서버가 그 스크립트를 실행**합니다. 도구 결과는 **호출한 스크립트로** 가고, 에이전트는 **스크립트의 출력**을 읽습니다.
- 에이전트는 **스크립트가 출력을 내거나, 스크립트가 끝나거나, 메시지가 도착할 때까지** 기다린 뒤 응답하거나 새 스크립트를 시작합니다.
- **기존 클라이언트는 "이벤트가 왔을 때 기다리는 호출에 답하는" 부분을 고쳐야** 합니다. 안전하게 쓰는 방법("Use async tools safely")을 먼저 읽으라고 안내합니다.
- **ZDR 적격이 아닙니다**(Legacy ZDR의 self-hosted는 예외). 세션은 상태를 가진 자원이라 **트랜스크립트가 삭제할 때까지 남습니다**.

**실무 포인트**: Managed Agents에서 **여러 개의 긴 도구를 동시에 돌리는 워크플로**(배포+릴리스 노트 작성 등)가 가능해졌지만, 켜는 순간 **도구 호출 경로가 스크립트 실행으로 바뀝니다**. 기존 세션·클라이언트를 그대로 두고 켜면 **호출에 답하지 못해 멈춘 것처럼 보일 수 있으니**, 세션 단위로 켜고 클라이언트부터 갱신합니다.

### 2.3 Managed Agents 커스텀 도구 permission policies

**원문 (그대로)**

> We’ve added permission policies to custom tools in Claude Managed Agents. Use `auto` to have the server check each call or `always_ask` to approve each one yourself. In your application, run only the calls that are allowed. API responses now show `always_allow` on custom tools with no policy, so [update `ant`](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart#installation) before your next `ant apply`. See [Custom tools](https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools).

**번역·정리**

- Claude Managed Agents의 **커스텀 도구에 permission policy**가 추가되었습니다.
- **`auto`**: 서버가 **호출마다** 허용·거부·질문을 판단합니다.
- **`always_ask`**: **호출마다 사용자가 승인**합니다.
- 애플리케이션은 **허용된 호출만 실행**해야 합니다.
- 정책이 없는 커스텀 도구는 **API 응답에 `always_allow`로 표시**되므로, **다음 `ant apply` 전에 `ant`를 업데이트**합니다.

**정책 종류와 기본값(상세 문서에서 확인한 내용)**

| 정책 | 동작 |
|---|---|
| `auto` | 서버가 **허용·거부·질문**을 판단. Anthropic 호스팅 Managed Agents에서 이 검사는 **과금되지 않음** |
| `always_ask` | 호출마다 **승인 대기** |
| `always_allow` | **검사 없이 실행** |

- API에서 **에이전트 도구셋과 커스텀 도구의 기본값은 `always_allow`**, **MCP 도구셋의 기본값은 `always_ask`** 입니다.
- 커스텀 도구는 **정의에 `permission_policy`를 넣어** 정책을 지정합니다. **`auto`는 도구의 이름과 설명에 의존**하므로 **무엇을 바꾸는 도구인지 설명에 적어야** 합니다.
- **정책을 걸기 전에** 애플리케이션이 **호출 결과(허용·거부·승인 대기)에 따라 실행 여부를 결정**해야 합니다. 그러지 않으면 **거부된 호출이나 승인 대기 중인 호출을 실행**하게 됩니다. **오래된 tool runner·environment worker도 거부된 호출을 실행할 수 있으므로 SDK를 최신으로** 올립니다.
- 모든 대기 호출이 해결되면 세션이 이어집니다. 세션에 할 일이 없는데 호출이 대기 중이면 **`session.status_idle` 이벤트의 `stop_reason.type`이 `requires_action`** 으로 오고, `stop_reason.event_ids`에 **기다리는 호출 목록**이 담깁니다.
- Amazon Bedrock·self-hosted에서는 **커스텀 도구에 `permission_policy`가 있을 때만** `agent.custom_tool_use` 이벤트에 `evaluated_permission`이 붙습니다.

**실무 포인트**: 지금까지 커스텀 도구는 **사실상 무조건 실행**이었습니다. `auto`를 걸면 **부작용이 큰 도구**(티켓 변경, 배포, 결제)를 서버 판단에 맡길 수 있지만, **판단 근거가 도구 설명**이라는 점이 핵심입니다. 설명이 "무엇을 하는지"만 적고 "무엇을 바꾸는지"를 적지 않으면 **기대와 다른 판단**이 나옵니다. 또 `ant apply`로 에이전트를 배포하는 팀은 **`ant` 업데이트를 빼먹으면 `always_allow` 표기가 어긋납니다**.

---

## 3. 관리자·컴플라이언스 — IP allowlist, Connectors, MIP 레이블, telemetry, Security posture

### 3.1 Admin API로 IP allowlist 조회·교체 (beta)

**원문 (그대로)**

> You can now read and replace the IP allowlist of your Claude Console or Claude Enterprise (claude.ai) organization with the Admin API. This capability is in beta. See [Manage the IP allowlist with the Admin API](https://platform.claude.com/docs/en/manage-claude/ip-allowlist-api) for the credentials, the beta header, and the limits.

**번역·정리**

- **Claude Console 조직과 Claude Enterprise(claude.ai) 조직의 IP allowlist**를 **Admin API로 읽고 교체**할 수 있습니다. **베타**입니다.
- 자격 증명·베타 헤더·한도는 상세 문서를 봅니다.

**상세 문서에서 확인한 내용**

| 항목 | 내용 |
|---|---|
| 조회 | `GET /v1/organizations/ip_allowlist` — `ip_ranges`와 **`ip_ranges_version`** 반환 |
| 교체 | `POST /v1/organizations/ip_allowlist` — **목록 전체를 교체**하므로 **먼저 읽고 전체 목록을 보냅니다**. `ip_ranges`와 **읽을 때 받은 `ip_ranges_version` 둘 다 필수** |
| 베타 헤더 | **`anthropic-beta: admin-ip-allowlist-2026-10-22`** (`anthropic-version` 헤더도 매 요청에 필요). SDK·`ant` CLI는 자동으로 보냄 |
| Console 조직 자격 증명 | **`org:admin` 스코프 액세스 토큰**, 워크스페이스에 묶이지 않은 **personal·service account 키**(연결 계정이 admin 역할), 또는 **Console Admin API 키** |
| Enterprise 조직 자격 증명 | **primary owner가 만든 Enterprise Admin API 키**. 스코프는 `read:ip_allowlist`(읽기) / `write:ip_allowlist`(읽기·교체) / `read:org_audit` |
| 한도 | 목록 **1,000개 범위**, 한 요청에서 **추가+제거 450개**, 추가 가능한 최대 범위 **IPv4 `/8`·IPv6 `/32`**, 읽기 **분당 300회**, 쓰기 **분당 60회** |
| 안전장치 | allowlist가 켜져 있으면 **요청을 보내는 주소가 목록에 남아 있어야** 통과. 제거한 범위는 **한도 때문에 다시 못 넣을 수 있음** |

**실무 포인트**

- **쓰기가 "전체 교체"** 입니다. 읽기→수정→쓰기 사이에 다른 사람이 목록을 바꾸면 **`ip_ranges_version` 불일치**로 실패하므로, **재시도 로직(읽기부터 다시)** 을 넣어야 합니다.
- **트래픽을 새 대역으로 옮길 때**는 **두 대역을 함께 올려 두고 옮긴 뒤 옛 대역을 제거**하는 순서를 문서가 안내합니다. 새 대역만 올리고 옛 대역을 지우면 **진행 중인 연결이 끊깁니다**.
- **Console Admin API 키는 모두 이 목록을 교체할 수 있습니다**(이 API를 쓰기 전에 만든 키 포함). **IP allowlist를 보안 경계로 쓰는 조직**이라면 **키 보관·회수 정책을 다시 점검**해야 합니다. Enterprise에서는 **읽기만 하는 도구에 `read:ip_allowlist`만** 주는 것이 안전합니다.
- **클라우드 플랫폼이 관리하는 조직(AWS·Google Cloud 등)** 에서는 이 엔드포인트가 **403/404**로 막힙니다.

### 3.2 Compliance Access Key로 Connectors API 읽기 (beta)

**원문 (그대로)**

> A Compliance Access Key with the `read:compliance_org_data` scope can now read your organization’s connectors and connector requests through the Admin API’s Connectors API. The Connectors API is in beta for Claude Enterprise organizations. The [Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed) records the approvals, denials, and blocks that Enterprise Admin API keys make. See [Read connectors and connector requests](https://platform.claude.com/docs/en/manage-claude/compliance-org-data#read-connectors-and-connector-requests).

**번역·정리**

- **`read:compliance_org_data` 스코프를 가진 Compliance Access Key**가 **Admin API의 Connectors API**로 **조직의 커넥터와 커넥터 요청**을 읽을 수 있습니다.
- Connectors API는 **Claude Enterprise 조직 대상 베타**입니다.
- Activity Feed에는 **Enterprise Admin API 키가 한 승인·거부·차단**이 기록됩니다.

**읽을 수 있는 엔드포인트(상세 문서에서 확인한 내용)**

| 엔드포인트(`/v1/organizations` 기준) | 반환 |
|---|---|
| `GET /connectors`, `GET /connectors/{connector_id}` | 조직의 커넥터. **켜짐 여부, 제한하는 도구, 추가한 사람** |
| `GET /connectors/{connector_id}/rbac_roles` | 커스텀 역할이 그 커넥터에서 허용하는 것 |
| `GET /connector_requests`, `GET /connector_requests/{directory_connector_id}` | 구성원이 요청한 커넥터. **상태(`pending`·`approved`·`denied`)와 결정한 사람** |
| `GET /connector_requests/{directory_connector_id}/requesters` | 구성원이 요청한 **매 건** |
| `GET /connector_request_blocks`, `.../{directory_connector_id}` | **요청이 차단된** 커넥터 |

- 모든 요청에 **`anthropic-beta: ce-connectors-2026-09-16`** 헤더가 필요합니다. 없으면 **404**입니다.
- **Compliance Access Key는 승인·거부·차단 설정을 바꿀 수 없습니다**. 그 쓰기는 **커넥터 요청 쓰기 스코프를 가진 Enterprise Admin API 키** 몫입니다.
- **읽기는 활동으로 기록되지 않습니다.** 쓰기도 **아무것도 바뀌지 않으면 기록되지 않습니다**. 피드를 읽으려면 키에 **`read:compliance_activities` 또는 `read:org_audit`** 가 필요합니다.
- 관련 활동: `admin_request_created`(구성원이 claude.ai에서 요청, `request_type`=`enable_connector`) · `admin_connector_request_resolved`(키 승인=`approved`, 키·소유자 거부=`dismissed`, `resolved_count`는 그 결정이 답한 대기 구성원 수) 등.
- **HIPAA 준비도가 켜진 조직에서는 사용할 수 없습니다.**

**실무 포인트**: 컴플라이언스 감사용 키 하나로 **"누가 어떤 커넥터를 요청했고 누가 승인했는지"** 를 **읽기 전용**으로 가져올 수 있습니다. **감사 키에 쓰기 권한을 주지 않는 것**이 이 설계의 요점이니, 자동화가 승인까지 하게 만들려면 **별도 키를 만들고 그 키의 활동이 피드에 남는다는 점**을 전제로 설계합니다.

### 3.3 Activity Feed의 Microsoft Purview 민감도 레이블 (beta)

**원문 (그대로)**

> The Compliance API [Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed) now shows the Microsoft Purview sensitivity labels (MIP labels) of files that members upload to a chat or project. The file metadata and chat messages endpoints can return the labels of files in chats too. Labels are in beta for Claude Enterprise organizations. See [Microsoft Purview sensitivity labels (MIP labels)](https://platform.claude.com/docs/en/manage-claude/compliance-content-data#sensitivity-labels).

**번역·정리**

- Compliance API **Activity Feed**가 구성원이 **채팅이나 프로젝트에 올린 파일의 Microsoft Purview 민감도 레이블(MIP 레이블)** 을 보여 줍니다.
- **파일 메타데이터**와 **채팅 메시지** 엔드포인트도 채팅에 있는 파일의 레이블을 반환합니다.
- **Claude Enterprise 조직 대상 베타**입니다.

**상세 문서에서 확인한 내용**

- 레이블이 나오는 곳: **파일 메타데이터 조회**(채팅 파일), **채팅 메시지 조회의 `files` 항목**, Activity Feed의 **`claude_file_uploaded`·`claude_project_file_uploaded`·`claude_project_document_uploaded`** 활동.
- 대상 파일: **Word·Excel·PowerPoint·PDF**. **Anthropic이 파일에서 직접 읽으므로 Microsoft Purview 설정이 필요 없습니다.** 켜는 옵션도 없습니다.
- **HIPAA 준비 Enterprise 플랜이나 ZDR 조직 등 일부는 받지 못합니다.**
- **텍스트로만 도착한 내용**(커넥터 텍스트, 코드 실행이 꺼진 채팅·프로젝트의 Word·PowerPoint)은 **레이블이 없습니다**.
- 응답 필드 `purview_sensitivity_labels.type`은 **`found`**(최대 16개, 비어 있거나 불완전할 수 있음) · **`unreadable`**(손상·암호 보호·구형 Office 형식 등) · **`not_applicable`**(이미지처럼 읽지 않는 형식) 중 하나입니다. 레이블 항목에는 `label_id`, `entra_tenant_id`, `set_at`, `has_protection`이 담깁니다.

**실무 포인트**: DLP·eDiscovery에서 **"기밀(Confidential) 파일이 외부 AI에 올라갔는지"** 를 **업로드 시점 기준**으로 조회할 수 있습니다. 다만 ① **`type`이 `unreadable`·`not_applicable`인 경우를 "레이블 없음"으로 처리하면 안 되고**, ② **암호가 걸린 파일은 읽히지 않는다**는 점(레이블이 비어 있다고 안전한 파일이 아님), ③ **`found`의 목록이 불완전할 수 있다**는 점을 전제로 규칙을 만듭니다.

### 3.4 telemetry destination 변경 권한 변경

**원문 (그대로)**

> API keys from the Claude Console, including Admin API keys, can now only view and test telemetry destinations. To add, change, disable, or delete one, use the Console, sign in to the `ant` CLI as an admin, or use a service account’s `org:admin` token. With a sign-in or a token, leave `ANTHROPIC_API_KEY` unset. See [Admin API and CLI](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#admin-api-and-cli).

**번역·정리**

- **Claude Console의 API 키(Admin API 키 포함)** 는 이제 **telemetry destination을 조회하고 테스트만** 할 수 있습니다.
- **추가·변경·비활성화·삭제**는 ① **Console**, ② **관리자로 로그인한 `ant` CLI**, ③ **서비스 계정의 `org:admin` 토큰**으로 합니다.
- 로그인이나 토큰을 쓸 때는 **`ANTHROPIC_API_KEY`를 비워 둡니다**.

**실무 포인트**

- 이 변경은 **"API 키로 텔레메트리 목적지를 마음대로 바꿀 수 있었던 경로"를 닫은 것**입니다. 목적지를 바꾸면 **조직의 트레이스가 다른 곳으로 흘러갈 수 있기 때문**입니다.
- **IaC·CI에서 목적지를 만들던 스크립트**는 이제 **`org:admin` 토큰**으로 바꿔야 합니다. **`ANTHROPIC_API_KEY`가 환경에 남아 있으면 CLI가 토큰 대신 키를 보내** 조용히 조회만 되고 실패할 수 있습니다.
- **Claude Platform on AWS**에서는 대상이 `https://aws-external-anthropic.{region}.api.aws`이고, **IAM 정책**이 관리 권한을 정합니다.

### 3.5 Security posture 정식 출시 (GA)

**원문 (그대로)**

> Security posture is out of beta for Claude Enterprise organizations. See [Security posture in the Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview).

**번역·정리**

- **Claude Enterprise 조직**에서 **Security posture가 베타를 종료**했습니다.
- 상세는 Compliance API 문서를 봅니다.

**상세 문서에서 확인한 내용**

- claude.ai **조직 설정**의 **Security posture** 페이지(사이드바 이름은 Security posture, 페이지 제목은 **Security Center**)가 조직 설정을 **Anthropic 권장 보안 통제**와 비교합니다.
- Compliance API로 **그 페이지가 기록한 변경**과 **현재 결과**를 읽을 수 있습니다. **보고만 하고 설정은 바꾸지 않습니다.**
- 통제는 세 종류입니다: **자동 통제**(권장값과 현재값을 자동 비교, 예 `sso_enabled`), **수동 통제**(Anthropic이 설정을 읽을 수 없어 사람이 판단, 예 `oauth_conditional_access`), **정보 전용 통제**(권장값이 없어 평가하지 않음, 예 `allowed_invite_domains`).
- **attestation**은 "점검 결과"가 아니라 **사람이 기록한 조직의 입장**이고, 대부분의 통제에 붙일 수 있습니다.
- SIEM 연동 경로: **Security posture 이벤트를 SIEM으로 보내기** → **위험한 변경 감지** → **OCSF 매핑**. 전체 Activity Feed를 이미 수집한다면 **이미 이벤트를 갖고 있으니 두 가지만 확인**하면 됩니다.

**실무 포인트**: **SSO·조건부 액세스·초대 도메인**처럼 **다른 벤더 콘솔에 있는 설정**까지 한 화면에서 **권장값과 비교한 결과**로 볼 수 있습니다. GA가 되었으니 **SIEM 알림 규칙에 연결**해 두면, **SSO가 꺼지는 순간** 같은 위험한 변경을 자동으로 잡을 수 있습니다.

---

## 4. self-hosted Claude Managed Agents — pause와 workload authorization grants

### 4.1 에이전트 일시정지(pause)

**원문 (그대로)**

> You can now [pause an agent](https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent) in self-hosted Claude Managed Agents. One request interrupts the agent’s running sessions and refuses new work until you unpause the agent. Some work can continue during a pause.

**번역·정리**

- self-hosted Claude Managed Agents에서 **에이전트를 일시정지**할 수 있습니다.
- **요청 한 번**으로 **에이전트의 실행 중 세션을 중단**하고, **일시정지를 풀 때까지 새 작업을 거부**합니다.
- **일부 작업은 정지 중에도 계속될 수 있습니다.**

**상세 문서에서 확인한 내용**

- **pause는 에이전트 세션의 샌드박스를 종료**합니다(유휴 세션 포함, 코디네이터 세션이 그 에이전트의 명령을 실행 중인 경우 포함). **일시정지를 풀어도 `/workspace` 볼륨 밖의 프로세스·로그·파일은 돌아오지 않습니다.**
- **탈취된(compromised) 샌드박스는 멈추지 못합니다.** 그때는 **샌드박스를 직접 중지**해야 합니다.
- 요청: `POST /v1/agents/{agent_id}/pause` (`anthropic-beta: managed-agents-2026-04-01`). 응답의 `status.type`은 **`pausing`** 이고, `paused_reason`에 **`manual`, `paused_by`, `paused_at`** 이 담깁니다.
- **SDK와 `ant` CLI에는 pause 메서드가 없어 HTTP 요청**으로 보냅니다.
- 자격: **관리자 또는 에이전트 생성자의 SSO 토큰**(터미널 로그인에서 `-print-env`로 출력) 또는 **서버 API 키**.
- 릴리스 **0.17.x**에서는 pause 뒤에도 **도구 호출이 실행될 수 있고**, Kubernetes에서는 **pause 중 유휴 볼륨이 삭제**될 수 있어 **`dispatcher.retentionDays`를 `0`으로** 두라고 안내합니다.
- 서버 콘솔에 **risk detection**이 보이면 **Agents → 에이전트 → Pause agent** 로도 할 수 있습니다(보관·일시정지 상태가 아닌 에이전트).

**실무 포인트**: **"잘못 동작하는 에이전트를 즉시 멈춘다"** 는 운영 요구를 위해 생긴 기능이지만, **멈추는 대가가 샌드박스 종료**입니다. 장기 실행 작업을 `/workspace` 밖에 두는 구성이라면 **pause가 곧 데이터 손실**입니다. 사고 대응 절차에 **pause → 샌드박스 중지 → 원인 확인** 순서를 적어 두고, **0.17.x 서버**는 보존 설정을 먼저 확인합니다.

### 4.2 workload authorization grants 베타 (self-hosted)

**원문 (그대로)**

> We’ve added [workload authorization grants](https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants) in beta to self-hosted Claude Managed Agents, as part of agent identity. Your server can get an OAuth access token for each agent, in place of a token that you supply. Agents can then call MCP servers that an authorization server protects.

**번역·정리**

- **self-hosted Claude Managed Agents**에 **workload authorization grants**가 **베타**로 추가되었습니다. **agent identity**의 일부입니다.
- **서버가 에이전트마다 OAuth 액세스 토큰**을 받습니다. **사용자가 토큰을 주는 대신**입니다.
- 그러면 에이전트가 **인가 서버가 보호하는 MCP 서버**를 호출할 수 있습니다.

**상세 문서에서 확인한 내용**

- 서버가 **grant**(에이전트를 식별하는 **단명 JWT**, 사용자가 아님)를 서명하고, **MCP 서버를 보호하는 인가 서버에서 그것을 토큰으로 교환**합니다.
- 준비물: 모든 서버의 **최신 릴리스**, **다른 배포와 겹치지 않는 issuer·서명 키**, **호환 인가 서버**(또는 추가 설정을 거친 오픈소스 Keycloak), **streamable HTTP 전송을 쓰는 HTTPS MCP 서버**(쿼리·`%` 없음).
- **누구에게 에이전트 접근을 맡기는지**가 핵심 위험입니다: ① **인가 서버가 한도를 정하고**, 서버 역할을 가진 사람은 누구나 에이전트·볼트를 만들어 **스코프를 고를 수 있습니다**. ② **MCP 서버는 받은 토큰을 쓰거나 넘길 수 있고**, 도구 결과에 써 넣으면 **세션 이력에 남습니다**. ③ **서명 키를 가진 사람은 어떤 에이전트로도 서명**할 수 있습니다.
- 설정 시 **허용 호스트·포트**를 열어야 하는데, **`urls` 설정이 그 요청 범위를 제한하지 않습니다**. **에이전트를 저장하거나 세션을 시작할 수 있는 사람이 허용된 호스트·포트의 임의 경로로 요청을 보낼 수 있으므로**, 그 포트에 **내부 신뢰 서비스가 있으면 안 됩니다**.

**실무 포인트**: 12월 8일에 Claude API용으로 나온 WAG가 **self-hosted로 확장**되었습니다. **정적 클라이언트 비밀값을 없애는 대신, 서명 키와 인가 서버 규칙이 곧 권한**이 됩니다. 도입 전에 ① **인가 서버 스코프를 에이전트 1개 단위로 좁히고**, ② **허용 호스트·포트에 내부 신뢰 서비스가 없는지** 확인하고, ③ **서명 키 교체·폐기 절차**를 문서화해야 합니다.

---

## 5. 12월 3일 절에 추가된 항목 (1건) — remote session 목록의 `updated_at` 폴링

**원문 (그대로)**

> The Compliance API’s [remote session list](https://platform.claude.com/docs/en/manage-claude/compliance-sessions#retrieve-remote-sessions) can now return only the sessions with activity since a given time: use `order_by=updated_at` with `updated_at.gte` or `updated_at.gt`. See [Poll for sessions with new activity](https://platform.claude.com/docs/en/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity).

**번역·정리**

- Compliance API의 **remote session 목록**이 **특정 시점 이후 활동이 있는 세션만** 반환할 수 있습니다.
- **`order_by=updated_at`** 과 **`updated_at.gte`**(이상) 또는 **`updated_at.gt`**(초과)를 함께 씁니다.
- 문서의 "새 활동이 있는 세션 폴링" 절을 참고합니다.

**실무 포인트**: 지금까지는 **매번 전체 세션 목록을 넘기며 바뀐 것을 골라내야** 했습니다. 이제 **마지막으로 본 시각(`gt`)을 들고 다니며 증분 폴링**하면 됩니다. **경계값 처리** 때문에 보통 **`gte`로 조금 겹쳐 읽고 중복을 제거**하는 편이 안전합니다.

> 참고: 이 항목은 **12월 9일자 블록이 아니라 12월 3일 절 끝**에 추가되었습니다(이전 스냅샷에는 없던 1줄). 날짜가 과거인 절에 새 내용이 붙는 유형이므로, **"최신 날짜 블록만" 읽는 습관으로는 놓칩니다.**

---

## 6. 실무 체크리스트

1. **async tools 도입 검토**: 느린 도구(테스트·빌드·외부 작업)가 대화를 막는 구간이 있으면 **`status: "running"` + `wait` 도구** 조합을 시험합니다. **실행 상태 저장 위치**(서버리스 대비)와 **SDK 최신화**가 선행 조건입니다.
2. **모델 지원 확인**: 코드에서 **`capabilities.async_tools.supported`** 를 읽어 **배포 전에 차단**합니다. HIPAA 대상이면 **async tools는 적격이 아님**을 기억합니다.
3. **Managed Agents async tools는 세션 단위로**: `async_tools: {"type": "enabled"}`를 켜기 전에 **클라이언트의 호출 응답 처리**를 갱신합니다. 켜면 도구가 **스크립트 실행 경로**로 바뀝니다.
4. **커스텀 도구 권한 정책**: 부작용이 큰 도구부터 **`auto` 또는 `always_ask`** 를 걸고, **도구 설명에 "무엇을 바꾸는지"** 를 적습니다. **정책 없는 커스텀 도구가 `always_allow`로 보이는** 변경 때문에 **`ant`를 먼저 업데이트**합니다.
5. **IP allowlist 자동화**: 쓰기는 **전체 교체**이므로 **읽기→수정→쓰기 + 버전 불일치 재시도**를 구현합니다. 대역 이전은 **겹쳐 두고 옮기기**. **Console Admin API 키가 모두 교체 가능**하다는 사실에 맞춰 **키 회수 정책**을 재점검합니다.
6. **감사 자동화 분리**: **Compliance Access Key는 읽기 전용**으로 두고, 승인·차단 같은 쓰기는 **Enterprise Admin API 키**로 분리합니다. Connectors API 호출에는 **`ce-connectors-2026-09-16` 베타 헤더**가 필요합니다.
7. **MIP 레이블 규칙**: `found`·`unreadable`·`not_applicable`을 **각각 다르게 처리**합니다. `unreadable`(암호·손상)을 "레이블 없음"으로 집계하면 **기밀 파일을 놓칩니다**.
8. **텔레메트리 목적지 자동화 수정**: 키 대신 **`org:admin` 토큰 또는 관리자 로그인**을 쓰고, **`ANTHROPIC_API_KEY`를 비웁니다**. 목적지 변경은 이제 **키로 불가**입니다.
9. **Security posture를 SIEM에 연결**: GA가 되었으니 **위험한 설정 변경(SSO 해제 등)** 을 **자동 알림**으로 잡습니다.
10. **self-hosted 사고 대응 절차**: **pause → (필요 시) 샌드박스 중지 → 원인 확인** 순서와, **pause가 `/workspace` 밖 데이터를 되돌리지 못한다**는 점을 문서화합니다. **0.17.x**는 `dispatcher.retentionDays`를 확인합니다.
11. **WAG 도입 전 확인**: **인가 서버 스코프를 에이전트 1개 단위로**, **허용 호스트·포트에 내부 신뢰 서비스 없음**, **서명 키 교체·폐기 절차**를 먼저 정합니다.
12. **세션 감사 폴링 개선**: `order_by=updated_at` + `updated_at.gt`로 **증분 수집**으로 바꿉니다.

---

## 7. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Async tools (Messages API): https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
- Async tools 지원 범위: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#availability-feature-support
- Models API: https://platform.claude.com/docs/en/api/models/list
- Async tools 안전하게 다루기: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely
- Managed Agents async tools: https://platform.claude.com/docs/en/managed-agents/async-tools
- Permission policies / Custom tools: https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools
- IP allowlist API: https://platform.claude.com/docs/en/manage-claude/ip-allowlist-api
- Connectors와 커넥터 요청 읽기: https://platform.claude.com/docs/en/manage-claude/compliance-org-data#read-connectors-and-connector-requests
- Microsoft Purview 민감도 레이블: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#sensitivity-labels
- Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- Admin API와 CLI (OpenTelemetry): https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#admin-api-and-cli
- Security posture 개요: https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview
- Self-hosted 에이전트 pause: https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent
- Self-hosted workload authorization grants: https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants
- Remote session 폴링: https://platform.claude.com/docs/en/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity
- 직전 정리: `일반자료/2026/12/09/Claude_Platform_릴리즈노트_업데이트_2026-12-09.md` (12월 8일, Centralized Management GA)
