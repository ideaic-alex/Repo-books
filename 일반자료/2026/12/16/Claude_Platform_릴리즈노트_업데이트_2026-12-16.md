# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 16·15일 (7건) + 12월 10일 소급 1건 · API tracing 확장(advisor tool·compaction·OpenAI 호환 엔드포인트·MCP 클라이언트·Google Cloud) · Terraform provider 0.2.0 파괴적 변경

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-16 기준)

> **한 줄 요약:** 이번에는 **12월 16일 2건**, **12월 15일 5건**이 새로 올라왔고, **12월 10일 블록에 1건이 소급 추가**되었습니다. 흐름은 세 갈래입니다. ① **API tracing(OpenTelemetry)이 적용 범위를 넓혔습니다** — **advisor tool의 모델 호출**, **Managed Agents 세션의 compaction**, **OpenAI 호환 엔드포인트(`POST /v1/chat/completions`)**, **MCP 서버로 나가는 요청·알림**, 그리고 **Google Cloud의 Anthropic 관리형 Claude 모델**까지 추적됩니다. ② **Managed Agents의 `limited` 네트워크 샌드박스에서 Claude API 호출이 단계적으로 거부**되기 시작했습니다(다른 조직의 키·토큰 사용 등). ③ **Terraform provider 0.2.0(2026-12-15)이 파괴적 변경**을 포함합니다 — `effort`·`permission_policy` 같은 값이 **문자열에서 객체로** 바뀌어, **문자열로 설정하면 `terraform plan`이 멈추고**, **문자열과 비교하면 오류 없이 조용히 틀린 판정**을 내 `apply`가 리소스를 **변경·삭제·생성**할 수 있습니다. 마지막으로 12/10 소급분은 **Usage and Cost Analytics API에서 claude.ai 프로젝트·프로젝트 태그별 사용량·비용 분해(베타)** 입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | `limited-sandbox-api-calls`(5,309바이트) · Terraform provider `CHANGELOG.md`(GitHub, 17,935바이트) · `usage-cost-analytics-api/projects-and-project-tags`(17,190바이트) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-16 09:0x 조회 (감지 2026-12-16 00:03 UTC) |
| 새로 추가된 날짜 | **2026년 12월 16일(2건)** · **2026년 12월 15일(5건)** |
| 소급 추가 | **2026년 12월 10일 블록에 1건**(Usage and Cost Analytics 프로젝트·태그 분해) |
| 원문 분량 | **172,691바이트 · 1,013줄 · SHA-256 `b27a719ef86303c6e1b15dd1855a381571609b4060677d7b01c288bc8e360c36`** |
| 직전 비교 기준 | 2026-12-15 조회 스냅샷 — **169,060바이트 · 999줄 · SHA-256 `cc7e33d1cfa3a1e7e8104a98d2c9258d3b206c247788c0ee2d214716d32ec27c`** (상단이 12월 14일 블록) |
| diff | **+3,631바이트 · +14줄 삽입 · 0줄 삭제.** 상단에 `### December 16, 2026`(3줄) · `### December 15, 2026`(7줄) 두 블록이 삽입되고, **12월 10일 블록에 항목 1줄**이 추가됨. **12월 14일 블록(Plugins API GA)은 변경 없음** — 직전(12/15) 정리에서 이미 다룬 내용입니다 |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🔭 | **tracing: advisor tool** | advisor tool이 자기 모델을 호출할 때마다 **`anthropic.model_request` 스팬**이 생기고 **advisor의 모델·토큰 사용량**이 담깁니다. |
| 🔭 | **tracing: compaction** | Managed Agents 세션의 **압축(compaction)** 의 모델·토큰 사용량이 **모델 요청 스팬으로 이동**했습니다. **`anthropic.compaction` 스팬에서 읽던 쿼리는 수정 필요.** |
| 🔭 | **tracing: OpenAI 호환 엔드포인트** | `POST /v1/chat/completions` 요청이 **`anthropic.chat.completions.create` 스팬**으로 추적됩니다. **Full content** 모드면 **프롬프트·응답까지** 목적지로 갑니다. |
| 🔭 | **tracing: MCP 클라이언트** | API가 **내 MCP 서버로 보내는 요청·알림**(`initialize`, `tools/list`, `tools/call`)에 **MCP client 스팬**이 붙고, 서버가 받는 **`traceparent`가 그 스팬을 가리킵니다** → **MCP 서버 로그와 API 트레이스를 이어 붙일 수 있습니다.** |
| 🔭 | **tracing: Google Cloud** | **Google Cloud의 Anthropic 관리형 Claude 모델**에서도 tracing 사용 가능. **`roles/claude.admin`** 역할로 Console 또는 Admin API에서 OpenTelemetry 목적지를 추가합니다. |
| 🚧 | **limited 샌드박스 API 거부** | **`limited` 네트워크** Managed Agents 샌드박스에서 **다른 조직의 키·토큰** 등 일부 호출이 **거부**됩니다(400·403·404). **오류는 단계적으로(staged)** 도달합니다. |
| 💥 | **Terraform provider 0.2.0** | **`effort`·`permission_policy` 등이 문자열 → 객체**. **`validate`·`plan`은 "object required, but have string"으로 실패**하고, **비교식은 오류 없이 항상 false/true**가 되어 **리소스 삭제로 이어질 수 있습니다.** |
| 💰 | **사용량·비용 프로젝트 분해(베타)** | Usage and Cost Analytics API에서 **claude.ai 프로젝트·프로젝트 태그별** 사용량·비용을 볼 수 있습니다. **Claude Enterprise + 프로젝트 태그 접근 권한**이 필요하고, **베타 헤더 `analytics-usage-cost-2026-08-24`** 를 씁니다. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 16일 · **2건** / 12월 15일 · **5건** / 12월 10일 **소급 1건**
- **성격**: 새 제품이 아니라 **관측성(tracing) 적용 범위 확장 5건**, **샌드박스 네트워크 정책 강화 1건**, **IaC(Terraform) 파괴적 변경 1건**, **비용 분석 기능 확장 1건**
- **원문 분량 변화**: 169,060 → **172,691바이트(+3,631)**, 999 → **1,013줄(+14)**, **삽입만 있고 삭제 없음**
- **직전 흐름과의 관계**: 12/14는 **엔터프라이즈 플러그인 거버넌스(Plugins API GA)**, 12/15는 **관측성·네트워크·IaC**, 12/16은 **관측성 세부 확장(advisor·compaction)** 입니다. 사흘 연속으로 **"운영 중인 에이전트를 어떻게 보고·통제·재현할 것인가"** 쪽에 무게가 실렸습니다.
- **주의**: 12월 14일 블록(Plugins API GA)은 **이번 스냅샷에서 한 글자도 바뀌지 않았습니다.** 12/15 정리 문서에서 이미 다루었으므로 여기서는 반복하지 않습니다.

---

## 2. 12월 16일 (2건) — tracing 세부 확장

**원문**

> * [API tracing](…) now covers the [advisor tool](…)'s calls to its model. Each call has an [`anthropic.model_request`](…) span with the advisor's model and token usage.
> * [API tracing](…) now covers compactions in Managed Agents sessions. A compaction's model and token usage are now on the spans for its model requests, so update any queries that read them from the compaction span. See [`anthropic.compaction`](…).

**번역·정리**

| # | 내용 | 실무 의미 |
|---|---|---|
| 1 | **API tracing이 advisor tool의 모델 호출을 포함**합니다. 호출마다 **`anthropic.model_request`** 스팬이 생기고 **advisor의 모델과 토큰 사용량**이 들어갑니다. | advisor를 쓰는 앱은 **비용·지연이 advisor 호출까지 합산**되어 보입니다. 기존 대시보드의 **모델별 토큰 집계가 늘어날 수 있습니다.** |
| 2 | **Managed Agents 세션의 compaction을 추적**합니다. **압축의 모델·토큰 사용량이 "모델 요청 스팬"으로 이동**했으므로, **compaction 스팬에서 그 값을 읽던 쿼리를 수정**해야 합니다(`anthropic.compaction` 참조). | **파괴적이지 않지만 조용한 변화**입니다. compaction 스팬의 토큰 필드를 읽어 비용을 계산하던 코드는 **0으로 보이거나 값이 비게 됩니다.** |

---

## 3. 12월 15일 (5건)

### 3.1 `limited` 샌드박스에서 Claude API 호출 거부 (단계적 적용)

**원문**

> The Claude API has started to reject more calls from Claude Managed Agents cloud sandboxes with `limited` network access, such as calls with another organization's API key or token. The errors reach sandboxes in stages. For the calls and how to move them, see Claude API restrictions in limited sandboxes.

**무엇이 거부되나** (`limited-sandbox-api-calls` 문서에서 확인)

- **`allowed_hosts`가 `api.anthropic.com` 접근을 허용하고, 샌드박스 코드가 Claude API를 호출하는 경우** 적용됩니다.
- 적용 예: **다른 Claude 조직의 키·토큰 사용**, 샌드박스 코드에서 **에이전트·세션·환경·배포 생성/수정**, **vault 자격증명 저장·메모리 스토어 변경**, **fallback credit 사용**, **샌드박스 안에서 self-hosted worker 실행**.

| 샌드박스에서의 호출 예 | 세션 조직의 키 | 다른 조직의 키 |
|---|---|---|
| 메모리 스토어 삭제 | **실패** | **실패** |
| 세션 읽기 | 영향 없음 | **실패** |

- **응답**: 400·403·404. 예시(다른 조직 키로 Messages API 호출)는 **403** 과 함께 **`Access restricted by network policy. Contact IT Administrator.`**
- **오류는 단계적으로 도달**하므로 **"지금 되는 호출"도 옮겨야 할 수 있습니다.**
- ⚠️ 원문 경고: **다른 조직의 키를 세션 조직의 키로 바꿔 넣지 마십시오**(마이그레이션 문서 4단계에 이유).
- 마운트된 **메모리 스토어는 계속 동작**합니다(제한은 **Claude API 호출**에만 해당).

> 메모: 이 안내 문서는 **"2026년 12월 14일 이전에는 API가 이런 호출 상당수를 받아 준다"** 고 적고 있고, 릴리스 노트는 **12월 15일부터 더 많은 호출을 거부하기 시작**했다고 적습니다. **문서와 릴리스 노트의 날짜 표기가 어긋나며**, 원문은 **단계적 적용(staged)** 을 명시하므로 **"정확한 컷오프 날짜"보다 "이미 시작됐다"** 로 읽는 편이 안전합니다.

### 3.2 Google Cloud(Anthropic 관리형)에서 tracing 사용 가능

- **Google Cloud의 Claude Models(Anthropic managed)** 에서 **API tracing** 을 쓸 수 있습니다.
- **`roles/claude.admin`** 역할이 있으면 **Claude Console 또는 Admin API로 OpenTelemetry 목적지**를 추가하고, API가 **요청 스팬을 그 목적지로 내보냅니다.**

### 3.3 OpenAI 호환 엔드포인트 tracing

- **`POST /v1/chat/completions`**(OpenAI 호환) 요청이 **`anthropic.chat.completions.create`** 스팬으로 추적됩니다.
- 목적지를 **Full content** 모드로 두면 **그 요청의 프롬프트와 응답도** 목적지로 전송됩니다 → **민감정보 취급 범위가 넓어진다**는 뜻이므로 목적지 정책을 함께 확인해야 합니다.

### 3.4 MCP 클라이언트 스팬

- API가 **내 MCP 서버로 보내는 요청과 알림**(`initialize`, `tools/list`, `tools/call` 등)마다 **MCP client 스팬**이 생깁니다. 위치는 **Messages API와 Managed Agents 세션** 양쪽입니다.
- **MCP 서버가 받는 `traceparent`가 그 스팬을 참조**하므로, **서버 쪽 로그를 API 트레이스에 연결**할 수 있습니다.

### 3.5 Terraform provider 파괴적 변경 — 상세

**원문**: 최신 Terraform provider 릴리스에 **파괴적 변경**이 있고, **일부 인자·속성이 객체**가 되었습니다. **문자열로 설정하면 `terraform plan`이 멈추고**, **문자열과 비교하면 오류가 나지 않으면서** Terraform이 리소스를 **변경·삭제·생성**할 수 있습니다.

**확인한 릴리스**: **`terraform-provider-anthropic` v0.2.0 (2026-12-15)** — GitHub `CHANGELOG.md`에서 확인.

| 항목 | 내용 |
|---|---|
| 바뀐 형태 | `effort = "high"` → **`effort = { high = {} }`**, `permission_policy = "always_ask"` → **`permission_policy = { always_ask = {} }`**. **중괄호 안 이름은 기존 값을 소문자로** 쓴 것 |
| 1단계 | **설정 수정**. 하지 않으면 `validate`·`plan`이 **"object required, but have string"** |
| 2단계 | **값을 읽는 표현식·output 수정**. `model.effort == "high"` → **`model.effort.high != null`**. output 타입이 바뀌므로 **`terraform_remote_state`로 그 output을 읽는 구성**에도 영향 |
| 3단계 | **첫 `plan`을 반드시 읽기.** 수정하지 않은 문자열 비교는 **오류 없이** `model.effort == "high"` 가 **항상 false**, `model.effort != "low"` 가 **항상 true** → **`count = model.effort == "high" ? 1 : 0` 은 리소스를 파괴할 계획**을 만듭니다 |
| state | **별도 조치 불필요** — provider가 0.1.0 state를 스스로 업그레이드 |
| 영향 리소스 | `anthropic_beta_agent`·`anthropic_beta_bedrock_agent`(`model.effort`, 모든 `permission_policy`, `web_fetch.url_sources`의 `user_input`, multiagent의 `inline_agents`) · `anthropic_beta_claude_tag_slack_channel`·`…_slack_workspace`(`settings.guest_policy`·`settings.reply_mode`) · `anthropic_compliance_settings`(`state`) · 읽기 전용: `anthropic_beta_deployment`(`paused_reason.error.error`), `anthropic_beta_telemetry_destination`(`state.disabled.reason`), `anthropic_external_key`(`attachment`) · 데이터 소스의 같은 속성 + `rbac_role(s)`의 `source`, `workspace_rate_limits`의 `limits.source`, `beta_telemetry_destination(s)`의 `workspaces`, `beta_vault_credential(s)`의 `auth.mcp_oauth.refresh.token_endpoint_auth` |

**같은 릴리스의 다른 파괴적 변경 2건**

| 변경 | 내용 |
|---|---|
| **웹훅 `url`을 sensitive로** | `anthropic_beta_organization_webhook`과 두 데이터 소스의 **`url`이 `(sensitive value)`** 로 표시됩니다. 그 값을 넘기는 **root output은 `sensitive = true`** 를 넣지 않으면 **"Output refers to sensitive values"** 로 실패 |
| **도구셋 기본 권한 정책 계획** | `anthropic_beta_agent`에서 **`permission_policy`를 생략한 도구셋은 "기본값"** 으로 해석됩니다(`agent_toolset_20260401` = `always_allow`, `mcp_toolset` = `always_ask`). **업그레이드 후 정책이 기본값과 다른 에이전트는 update 1건을 계획**하며, `agent_toolset_20260401` 은 **`always_allow` 로 완화**됩니다 → **plan을 읽고**, 유지하려면 **구성에 명시하거나 `ignore_changes`** 에 넣습니다 |

**업그레이드 시 함께 알아야 할 것**

- 첫 `apply`(또는 `-refresh-only`) 전까지 **`terraform state show`가 아무것도 보여주지 않고**, 그전까지 **`terraform show`는 실패**합니다.
- **그 apply 이후 0.1.0으로 되돌릴 방법이 없습니다** → 필요하면 **state 파일 사본**을 보관합니다.
- 첫 apply에 **`-refresh=false`를 쓰지 않습니다**(0.1.0 state에 없는 속성 때문에 **"Provider produced inconsistent result after apply"** 가 날 수 있음).
- 새 기능: `anthropic_beta_external_storage`·`anthropic_beta_workspace`(조직에 External Storage 활성화 필요, `inference_data_privacy`는 **`efs-2026-10-01` 베타** 필요), `anthropic_beta_deployment`의 `async_tools`, 커스텀 도구의 `permission_policy`, telemetry destination의 `delivery_health.traces`, **다른 조직 리소스 거부**("Resource belongs to another organization") 등.

---

## 4. 12월 10일 소급 추가 (1건) — 사용량·비용을 프로젝트·프로젝트 태그로 분해(베타)

**원문**

> You can now break down usage and cost by claude.ai project and project tag in the Usage and Cost Analytics API. This is in beta for Claude Enterprise organizations with access to project tags.

| 항목 | 내용 |
|---|---|
| 대상 | **Claude Enterprise 조직**(프로젝트 태그 접근 권한 보유). **Console 조직은 대상 아님** — Console 조직은 워크스페이스 단위로 분해 |
| 요청 방식 | `group_by[]=claude_project_id` · `group_by[]=tags.claude_project[<태그 키>]`. **태그 키는 소문자·공백은 언더스코어**(예: Cost code → `cost_code`), `claude_project`는 **그대로** 씀 |
| 헤더 | **`anthropic-version: 2026-10-21`** + **베타 `analytics-usage-cost-2026-08-24`** |
| 키 | **`read:analytics`** 스코프의 Analytics API 키. **상위(parent) 조직의 키로는 프로젝트 태그별 보고 불가** |
| 집계 규칙 | **사용 시점의 프로젝트 태그**로 집계 — 나중에 태그를 설정·변경·제거해도 **과거 사용량은 이동하지 않음**. **프로젝트 자체 태그만** 반영되고, **프로젝트 밖 사용량은 태그 값이 없음**(채팅·세션 태그와 다름) |
| 표시 | 프로젝트와 태그 조합마다 1행, **`null`은 프로젝트 없음 또는 값 없음** |
| 대안 | 코드 없이 합계·CSV가 필요하면 **claude.ai 관리자 설정의 spend by project or tag 페이지**, 채팅·세션 태그까지 포함한 합계는 **cost 엔드포인트의 `tags.claude_apps[<key>]` group-by**, 멤버별 한도는 **Spend Limits API** |

---

## 5. 실무 포인트

- **tracing 확장은 "보이던 것이 더 보이는" 변화입니다.** advisor tool·compaction·OpenAI 호환 호출·MCP 클라이언트가 모두 스팬을 만들기 때문에, **토큰·비용 집계가 갑자기 늘어나거나(정상)** **compaction 스팬에서 읽던 값이 비는(수정 필요)** 두 가지가 동시에 일어납니다. **요금 대시보드와 알림 임계값을 릴리스와 함께 재확인**합니다.
- **compaction 쿼리는 `anthropic.compaction` → 모델 요청 스팬으로 옮깁니다.** 원문이 **"queries that read them from the compaction span을 업데이트하라"** 고 직접 지목한 몇 안 되는 **명시적 마이그레이션 항목**입니다.
- **`traceparent`가 MCP 서버까지 이어집니다.** MCP 서버를 직접 운영한다면 **들어오는 `traceparent`를 로그에 남기는 것만으로** API 트레이스와 서버 로그가 연결됩니다. 반대로 **Full content 모드**에서는 **프롬프트·응답이 목적지로** 가므로 **MCP·OpenAI 호환 트래픽의 민감정보 정책**을 함께 정합니다.
- **limited 샌드박스는 "지금 되는 호출"을 믿지 않습니다.** 단계적 적용이라 **어제 되던 호출이 오늘 403** 이 될 수 있습니다. 샌드박스 코드에서 **다른 조직 키로 API를 부르는 경로**(에이전트·세션·환경 생성, vault·메모리 변경, fallback credit, self-hosted worker)를 **먼저 목록화**하고 **샌드박스 밖으로 옮깁니다.** 키를 세션 조직 키로 바꿔 넣는 우회는 원문이 **명시적으로 금지**합니다.
- **Terraform은 "plan이 통과했으니 안전"이 아닙니다.** 문자열 비교가 **오류 없이 false** 가 되는 유형이라, `count`·`for_each`가 걸린 리소스는 **destroy 계획**으로 나타납니다. 업그레이드 순서는 **① 설정 객체화 → ② 비교식·output 수정 → ③ 소수 워크스페이스에서 plan 검토 → ④ apply(state 사본 보관, `-refresh=false` 금지)**.
- **`-refresh=false`와 "되돌릴 수 없음"이 한 쌍입니다.** 첫 apply를 `-refresh=false`로 돌리면 **inconsistent result** 오류가 나고, 그 apply 후에는 **0.1.0으로 돌아갈 수 없습니다.** 운영 계정이면 **state 백업을 릴리스 노트 체크리스트 1번**으로 둡니다.
- **비용 분해는 "태그를 나중에 붙이면 과거가 바뀐다"는 오해를 먼저 없앱니다.** 원문은 **사용 시점 태그**로 고정된다고 명시합니다. **프로젝트 밖 사용량은 태그가 없다**는 점도 청구서 대사 때 차이로 나타납니다.
- **베타 헤더·스코프를 코드에 고정합니다.** `analytics-usage-cost-2026-08-24` + `read:analytics`, `anthropic-version: 2026-10-21`. **상위 조직 키로는 태그별 보고가 안 된다**는 제약은 **본사·자회사 구조**에서 먼저 걸립니다.

---

## 6. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- API tracing(OpenTelemetry): https://platform.claude.com/docs/en/manage-claude/opentelemetry/api · 개요: https://platform.claude.com/docs/en/manage-claude/opentelemetry
- 스팬 목록(`anthropic.model_request`·`anthropic.compaction`·`anthropic.chat.completions.create`·MCP client spans): https://platform.claude.com/docs/en/api/opentelemetry/spans
- 콘텐츠 모드(Full content): https://platform.claude.com/docs/en/manage-claude/opentelemetry#choose-a-content-mode
- advisor tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool
- Google Cloud의 Anthropic 관리형 모델: https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed
- limited 샌드박스 API 제한: https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls · 거부되는 호출 목록: https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/rejected-calls · 마이그레이션: https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/migration
- Terraform provider: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform · CHANGELOG(v0.2.0): https://github.com/anthropics/terraform-provider-anthropic/blob/main/CHANGELOG.md
- Usage and Cost Analytics API — 프로젝트·태그: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags · 규칙·한도: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
- 프로젝트 태그(Admin API): https://platform.claude.com/docs/en/manage-claude/project-tags
- OpenAI 호환 SDK 사용: https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk
- 직전 정리: `일반자료/2026/12/15/Claude_Platform_릴리즈노트_업데이트_2026-12-15.md` (12월 14일, Plugins API GA)
