# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 16일 (6건) + 12월 3일 소급 1건 · OpenTelemetry export 정식 출시(GA) · Sign in with Claude 베타 · Rust SDK 공개 베타 · 태그별 사용량·비용 분석 베타 · Claude Tag API 확장

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-17 기준)

> **한 줄 요약:** 이번에는 **12월 16일 6건**이 새로 올라오고, **12월 3일 블록에 1건이 소급 추가**되었습니다. 흐름은 네 갈래입니다. ① **OpenTelemetry export가 정식 출시(GA)** 되어 `telemetry-destinations-2026-08-11` 베타 헤더가 더 이상 필요 없고, 응답 필드명이 바뀝니다(`delivery_health.last_error` → `delivery_health.traces.last_error` 등). ② **Sign in with Claude(베타)** — 사용자가 Claude 계정으로 커넥터·앱·웹사이트에 가입·로그인하는 기능이 나왔고, **Console에서 별도 신청 없이 앱을 만들어 테스트 사용자 10명까지 시험한 뒤 심사 게시**할 수 있습니다. ③ **Rust SDK가 공개 베타**로 출시(`cargo add anthropic`, Rust 1.94.1+, 1.0 전까지 마이너 릴리스에 파괴적 변경 가능). ④ **Usage and Cost Analytics API가 태그별로 프로젝트·채팅·세션 전반의 사용량·비용을 분해**(적격 Claude Enterprise 조직 대상 베타)합니다. 12/3 소급분은 **Claude Tag API가 Access 번들의 GitHub 저장소·플러그인을 읽고 교체**할 수 있게 된 것입니다. 지난 12/16 정리에서 다룬 **advisor tool·compaction tracing 두 줄은 변경 없이 그대로**입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | `manage-claude/opentelemetry/api`(GA·베타 마이그레이션) · `manage-claude/oauth-apps/sign-in-with-claude`·`sign-in-with-claude-setup` · `cli-sdks-libraries/sdks/rust` · `usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags` · `manage-claude/opentelemetry` |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-17 09:0x 조회 (감지 2026-12-17 00:05 UTC) |
| 새로 추가된 날짜 | **2026년 12월 16일(6건)** |
| 소급 추가 | **2026년 12월 3일 블록에 1건**(Claude Tag API Access 번들 저장소·플러그인 관리) |
| 원문 분량 | **175,656바이트 · 1,020줄 · SHA-256 `eaaadb9aafba1c56c4d94d37c1b9e98a0cc12ade96644d97e40ca7b32b54aab3`** |
| 직전 비교 기준 | 2026-12-16 조회 스냅샷 — **172,691바이트 · 1,013줄 · SHA-256 `b27a719ef86303c6e1b15dd1855a381571609b4060677d7b01c288bc8e360c36`** |
| diff | **+2,965바이트 · +7줄 삽입 · 0줄 삭제.** `### December 16, 2026` 블록에 6줄, `### December 3, 2026` 블록에 1줄 삽입. **12월 15일 이하 블록은 변경 없음** |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| ✅ | **OpenTelemetry export GA** | **베타 종료**. `telemetry-destinations-2026-08-11` 베타 헤더 없이 호출합니다. **응답 필드명 4곳이 바뀝니다** — `delivery_health.last_error`·`last_success_at`·`last_error_at` → `delivery_health.traces.*`, 삭제 응답 `id` → `telemetry_destination_id`. 베타 헤더를 보내는 요청은 계속 동작하지만 **베타 필드명으로 응답**합니다. |
| 🧹 | **Compliance Activity Feed URL 최소화** | `platform_telemetry_destination_created`·`_updated` 활동이 **scheme·host·port만** 기록합니다(예: `https://collector.example.com`). **이전에 기록된 활동은 전체 URL 유지**. |
| 🔐 | **Sign in with Claude 베타** | 사용자가 **Claude 계정으로 커넥터·앱·웹사이트에 가입·로그인**. OIDC 인가 코드 + PKCE, Anthropic이 OpenID 제공자. 앱은 **사용자가 승인한 이름·이메일만 받고 Claude 자격증명은 받지 않습니다.** |
| 🧪 | **Sign in with Claude 앱 셀프 생성** | **Console에서 별도 액세스 요청 없이** 앱 생성 → **테스트 사용자 최대 10명**으로 시험 → **심사 게시**. 이전에는 신청·승인이 필요했습니다. |
| 🦀 | **Rust SDK 공개 베타** | `cargo add anthropic`(**Rust 1.94.1+**). 타입 요청·응답, 스트리밍, 구조화 출력, 재시도, 페이지네이션, OpenTelemetry 추적. Bedrock·Claude Platform on AWS·Google Cloud(Anthropic·Google 관리)·Microsoft Foundry 지원. **1.0 전까지 마이너 릴리스에 파괴적 변경 가능.** |
| 💰 | **태그별 사용량·비용 분석(베타)** | Usage and Cost Analytics API가 **프로젝트와 그 밖의 채팅·세션**(Claude Code·Cowork 포함)의 사용량·비용을 **태그(예: cost code)별로 분해**. **적격 Claude Enterprise 조직** 대상. `group_by[]=tags.claude_apps[<키>]`. |
| 🏷️ | **Claude Tag API 확장(12/3 소급)** | Access 번들의 **GitHub 저장소·플러그인을 읽고 교체**. Claude Enterprise 조직 베타, 헤더 **`experimental-claude-tag-2026-10-21`**. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 16일 · **6건** / 12월 3일 **소급 1건**
- **성격**: **관측성(OpenTelemetry) 베타 종료 1건**, **컴플라이언스 로그 최소화 1건**, **OAuth 로그인(Sign in with Claude) 베타 + 셀프 설정 2건**, **Rust SDK 베타 1건**, **비용 분석 확장 1건**, **Claude Tag API 확장(소급) 1건**
- **원문 분량 변화**: 172,691 → **175,656바이트(+2,965)**, 1,013 → **1,020줄(+7)**, **삽입만 있고 삭제 없음**
- **직전 흐름과의 관계**: 12/14는 **Plugins API GA**, 12/15는 **관측성·샌드박스 네트워크·Terraform 파괴적 변경**, 12/16은 **tracing 세부 확장(advisor tool·compaction)** 이었고, 이번 12/17 감지분은 그 연장선에서 **tracing의 베타 졸업(GA)과 신규 SDK·로그인·비용 분석 확장**을 냈습니다.
- **변경 없음**: 12월 16일 블록의 **advisor tool tracing**·**Managed Agents compaction tracing** 두 줄은 지난 12/16 정리에서 이미 다룬 내용이며 이번 스냅샷에서 바뀐 것이 없습니다. 12월 15일 이하 블록도 그대로입니다.

---

## 2. 12월 16일 (6건)

### 2.1 OpenTelemetry export 정식 출시(GA) — 베타 헤더 제거·응답 필드명 변경

**원문**

> [OpenTelemetry export](…) is out of beta, and the telemetry destinations API no longer requires the `telemetry-destinations-2026-08-11` beta header. See [Migrate from the beta](…).

**무엇이 달라지나** (`opentelemetry/api` 문서의 "Migrate from the beta"에서 확인)

- **`telemetry-destinations-2026-08-11` 베타 헤더가 더 이상 필요 없습니다.** Console·Admin API에서 목적지를 추가·변경하는 요청이 정식 API가 되었습니다.
- **베타 헤더를 보내는 요청은 계속 동작**합니다(베타 기간에 출시된 SDK·CLI 포함). 다만 그 응답은 **베타의 필드명을 유지**합니다. 정식 필드명으로 가려면 **헤더를 빼고 아래 새 이름**을 씁니다.

| 베타 | 헤더 없이(정식) |
|---|---|
| `delivery_health.last_error` | `delivery_health.traces.last_error` |
| `delivery_health.last_success_at` | `delivery_health.traces.last_success_at` |
| `delivery_health.last_error_at` | `delivery_health.traces.last_error_at` |
| 삭제(delete) 응답의 `id` | `telemetry_destination_id` |

- **SDK·CLI를 쓰는 경우**: 업그레이드하고 호출을 **`beta` 밖으로** 옮깁니다. 업그레이드된 버전에서 `beta` 아래 메서드는 남아 있지만 **헤더를 보내지 않으므로** 역시 **새 필드명**만 반환합니다.
- **compaction 토큰 쿼리 마이그레이션**도 같은 절에 다시 안내됩니다 — `anthropic.compaction` 스팬에서 모델·토큰 사용량을 읽던 쿼리는 그 아래 **`anthropic.model_request`** 스팬에서 읽도록 바꿉니다.

**함께 확인한 GA 문서의 핵심 조건** (`manage-claude/opentelemetry`, `opentelemetry/api`)

- **권한**: Console 조직의 **admin 역할**이 목적지를 추가·변경, **developer 역할**은 보기만 가능. Google Cloud(Anthropic 관리형)에서는 **`roles/claude.admin`** 이 추가·변경, `roles/claude.user`는 API로 보기만.
- **엔드포인트**: OTLP/HTTP, **protobuf 인코딩**, **HTTPS, 포트 443**, 호스트명(IP 주소 불가), 경로 접두사 가능. Collector 기본 4318 포트는 443 HTTPS로 바꾸거나 리버스 프록시를 둡니다.
- **콘텐츠 모드**: 기본은 **Metadata only**(식별자·타이밍·상태·토큰 수 등), **Full content**는 프롬프트·응답까지 포함. Full content 기본 한도는 스팬당 **0.75 MB**(초과 시 잘림 표시 `anthropic.content.truncated=true`). HIPAA·FERPA 제한 조직은 모드와 무관하게 메타데이터만 내보내고 `user.id` 등을 제외합니다.
- **전달 규칙**: **최소 1회(at-least-once)** — 같은 스팬이 중복 도착할 수 있어 **trace ID·span ID로 중복 제거**. **best effort** — 손실 스팬 재전송 없음. 요청은 **gzip** 압축, `400·406·415·422`이면 압축 없이 재시도. 타임아웃은 TLS 5초·헤더 5초·전체 10초. **User-Agent `Claude-Platform`**.

> **실무 의미**: 베타 헤더를 코드·스크립트·IaC에 고정해 둔 곳을 찾아 지웁니다. **응답을 파싱하는 코드는 새 필드명으로 수정**해야 하며, SDK·CLI를 올리면 `beta` 메서드도 새 필드명을 반환하므로 **같이 배포**해야 합니다. **대시보드·알림 임계값**과 **compaction 스팬 기반 토큰 집계**도 함께 재확인합니다.

### 2.2 Compliance API Activity Feed — 목적지 URL 최소화

**원문**

> In the Compliance API [Activity Feed](…), `platform_telemetry_destination_created` and `platform_telemetry_destination_updated` activities now record only the scheme, host, and any port of each destination URL, such as `https://collector.example.com`. Activities recorded before this change keep the whole URL.

| 항목 | 내용 |
|---|---|
| 대상 활동 | `platform_telemetry_destination_created` · `platform_telemetry_destination_updated` |
| 이전 | 목적지 URL **전체**(경로·쿼리 포함) 기록 |
| 이후 | **scheme·host·(있으면) port만** 기록 — 예: `https://collector.example.com` |
| 소급 여부 | **이 변경 이전에 기록된 활동은 전체 URL 그대로 보존** |

- **실무 의미**: 새 활동 기록에는 목적지 URL의 **경로·쿼리 문자열이 남지 않습니다.** 경로·쿼리에 토큰·키를 넣어 목적지를 설정한 조직은 **과거 Activity Feed 기록은 여전히 전체 URL을 갖고 있으므로** 감사 로그 보존·열람 권한을 확인합니다. Activity Feed를 파싱해 호스트를 뽑던 스크립트는 경로가 없는 형식(`https://host[:port]`)에 맞게 점검합니다.

### 2.3 Sign in with Claude 베타 출시

**원문**

> We've launched support for [signing in with Claude](…) in beta. Your users can sign up or sign in with their Claude account from your connector, app, or website.

**무엇인가** (`sign-in-with-claude` 문서에서 확인)

- **사용자가 Claude 계정으로 내 커넥터·앱·웹사이트에 가입·로그인**합니다. 앱은 **사용자가 승인한 이름과 이메일**만 받고 **Claude 자격증명은 받지 않습니다.**
- **Claude Platform OAuth** 기반의 **OpenID Connect(OIDC) 인가 코드 흐름 + PKCE**이며, **Anthropic이 OpenID 제공자**입니다.
- **OAuth 앱 1개를 등록해 커넥터와 제품이 함께** 씁니다. 승인 페이지에는 앱 이름과 요청 범위(계정 식별자, 요청 시 이메일·이름)가 표시됩니다.
- **이 로그인 승인은 앱이 사용자 대신 Claude를 쓰거나 과금하는 권한을 주지 않습니다.**(Claude 사용료 결제는 별도 기능 **Linked billing**)
- **베타 서비스 조건**: 프리릴리스 소프트웨어로 Commercial Terms of Service·Service Specific Terms가 적용되며, **엔드포인트·파라미터·동작이 베타 중 바뀔 수 있고 프로덕션에 부적합할 수 있습니다.**

**주의할 점(`sign-in-with-claude` 문서에서 확인)**

- **조직**: **first-party Claude API(`api.anthropic.com`)의 Claude Console 조직**이 필요합니다.
- **사용자**: **일부 Claude Enterprise 조직 구성원은 Claude로 로그인할 수 없습니다**(이전에 그렇게 가입했더라도). **모든 계정에 다른 로그인 수단**을 제공합니다.
- **커넥터 도달 범위**: Claude Enterprise 구성원과 Claude 모바일 앱 사용자 등 **일부는 커넥터의 "Continue with Claude" 대화상자를 보지 못합니다.**
- **데스크톱·모바일·CLI 앱**: 로그인 결과를 기다리는 동안 **백엔드에서 폴링 등으로 결과를 가져오지 않습니다** — 다른 사람이 내 사용자로 로그인할 수 있습니다.

### 2.4 Sign in with Claude 앱 — 신청 없이 Console에서 생성·10명 테스트·게시 심사

**원문**

> You can now create an app for signing in with Claude in the Claude Console without requesting access. Test it with up to 10 test users, and then publish it for review. See [Set up and publish your sign-in app](…).

**절차** (`sign-in-with-claude-setup` 문서에서 확인)

| 단계 | 내용 |
|---|---|
| 시작 조건 | **Claude Console 조직**(first-party Claude API) + **Admin 역할**. 백엔드가 있으면 앱 인증 수단(클라이언트 시크릿 또는 IdP가 발급한 서명 JWT). |
| 클라이언트 유형 | **Confidential client**(백엔드 있음 — 클라이언트 시크릿 또는 `private_key_jwt` 클라이언트 어설션, **Linked billing은 이것만 가능)** / **Public client**(데스크톱·모바일·CLI, 백엔드 없음 — 자격증명 없음). **브라우저 전용 앱은 CORS를 지원하지 않는 토큰 엔드포인트 때문에 백엔드를 두고 confidential client**를 고릅니다. |
| 앱 생성 | Console의 OAuth apps에서 **Create** → 이름, **Sign in with Claude for individuals**, 인증 모드, 리디렉트 URI → **Linked Identity Terms 동의** → 클라이언트 ID 복사 → 홈페이지·로고 등록. |
| 인증 설정(confidential) | 클라이언트 시크릿(한 번만 표시) 또는 **Workload Identity Federation**으로 IdP 서명 JWT(issuer·subject 패턴·audience 설정). |
| 테스트 | 새 앱은 **testing 상태** — 앱을 만든 사람 외에 **테스트 사용자**를 Settings 탭에서 Claude 계정 이메일로 추가. **테스트 사용자 최대 10명**(원문 릴리스 노트 기준). 로그인 시 승인 페이지에 앱 이름이 보이고 토큰 응답에 `id_token`이 있어야 합니다. |
| 게시 | **Submit for review**. **도메인 소유 증명(DNS TXT 레코드)** 을 요구할 수 있고 **반영에 최대 48시간**이 걸릴 수 있습니다. 홈페이지는 **소유 도메인**이어야 하고(공유 호스팅 도메인 불가), 기본 워크스페이스에서 제출합니다. |
| 주의 | **앱마다 같은 사람에게 다른 `sub`** 가 부여되므로 **프로덕션 앱 하나로 로그인을 유지**합니다. |

- **실무 의미**: 커넥터·사내 도구에 "Claude 계정으로 로그인" 버튼을 **신청 절차 없이 바로 시험**해 볼 수 있게 되었습니다. 프로덕션 공개 전에는 **도메인 DNS 증명(최대 48시간)** 과 **심사** 일정을 잡고, Enterprise 사용자·모바일 사용자처럼 **Claude 로그인이 닿지 않는 사용자**를 위해 다른 로그인 수단을 함께 둡니다.

### 2.5 Rust SDK 공개 베타 출시

**원문**

> We've launched the [Rust SDK](…) in public beta. You can call the Claude API from Rust with typed requests and responses, streaming, structured outputs, retries, pagination, and OpenTelemetry tracing. To install it from [crates.io](…), run `cargo add anthropic`. You can authenticate with an API key, [Workload Identity Federation](…), or an `ant` CLI profile. The SDK also works with Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed and Google managed), and Microsoft Foundry. Until version 1.0, minor releases can include breaking changes.

**확인한 상세** (`cli-sdks-libraries/sdks/rust` 문서에서 확인)

| 항목 | 내용 |
|---|---|
| 설치 | `cargo add anthropic` (+ Tokio: `cargo add tokio --features macros,rt-multi-thread`) |
| 요구 버전 | **Rust 1.94.1 이상** |
| 인증 | **API 키**, **Workload Identity Federation**, **`ant` CLI 프로필** |
| 지원 플랫폼 | Claude API, **Amazon Bedrock**, **Claude Platform on AWS**, **Claude Models on Google Cloud**(Anthropic 관리형·Google 관리형), **Microsoft Foundry** |
| 주요 기능 | 비동기·**타입이 있는 요청/응답**, 스트리밍(`create_stream()`·`accumulate()`), **구조화 출력**(`schemars` feature), 도구 입력 타입 파싱(`parse_input`), **재시도**(기본 최대 2회 재시도 = 3회 시도, `Retry-After`·`x-should-retry` 존중), **페이지네이션**(`auto_pager()`), 타임아웃(기본 10분), 미들웨어, `tracing` 로깅, **OpenTelemetry 추적**(`opentelemetry-0_33` feature), 목 클라이언트(`test-util` feature), 베타 API(`client.beta()`) |
| 주의 | **버전 1.0 전까지 마이너 릴리스에 파괴적 변경이 포함될 수 있습니다.** |

- **실무 의미**: Rust 서비스에서 Claude API를 공식 SDK로 붙일 수 있게 되었습니다. **1.0 전 베타**이므로 **버전을 고정(pin)** 하고 마이너 업그레이드마다 릴리스 노트를 확인합니다. **Workload Identity Federation·`ant` 프로필 인증**을 지원하므로 장기 API 키 없이 CI·워크로드 자격증명으로 인증할 수 있습니다.

### 2.6 Usage and Cost Analytics API — 태그별 분석(채팅·세션 태그 포함) 베타

**원문**

> The Usage and Cost Analytics API can now break down usage and cost by tag, such as a cost code, across projects and the chats and sessions outside them. This is in beta for eligible Claude Enterprise organizations. See [Include chat and session tags in a report](…).

**확인한 상세** (`projects-and-project-tags/chat-and-session-tags` 문서에서 확인)

| 항목 | 내용 |
|---|---|
| 대상 | **적격 Claude Enterprise 조직**(베타). 12/10 소급분인 "프로젝트 태그별 보고"의 전제 조건(액세스·태그 키·Analytics API 키)을 먼저 갖춥니다. **태그된 프로젝트는 선택 사항** |
| 태그 설정 | claude.ai의 **태그 페이지**에서 **owner가 태그의 Chats and sessions 설정을 Optional 또는 Required**로 지정 → 멤버가 **프로젝트 밖 채팅·세션**에 태그를 붙임 |
| 대상 범위 | **프로젝트 밖의 작업** — **채팅**과 **Claude Code·Cowork 세션** |
| 요청 방식 | `group_by[]=tags.claude_apps[<태그 키>]` (예: `cost_code` — **`claude_apps`는 그대로** 씀). 헤더 **`anthropic-version: 2026-10-21`** + 베타 **`anthropic-beta: analytics-usage-cost-2026-08-24`** |
| 집계 규칙 | **프로젝트 안 사용량은 프로젝트 태그 값**으로, **프로젝트 밖 사용량은 그 채팅·세션의 태그 값**으로 집계 → 같은 태그의 **프로젝트+채팅+세션 합계**가 나옵니다 |
| 과거 사용량 | 나중에 태그를 바꾸거나 채팅·세션을 프로젝트 안팎으로 옮겨도 **사용량은 값 유지**(이동 후 일부 오래된 사용량은 예외) |
| 값이 없는 행 | 태그 값이 없는 사용량·비용도 존재(모든 작업에 태그를 단 멤버도 일부 비용은 값 없음). **`anthropic:unknown`으로 시작하는 값은 태그 값이 아님** |
| 쪼개 보기 | **프로젝트 몫**은 `claude_project_id`를 함께 group by. **태그 값이 없는 사람**은 `actor`로 group by + `tags[claude_apps][cost_code][]=` 빈 값 필터 |
| 금액 단위 | **센트(cents)**. 응답의 `group.tags.claude_apps.<키>`에 값이 들어갑니다 |

- **실무 의미**: 12/10의 "프로젝트 태그별 분해"를 넘어, **프로젝트에 넣지 않은 Claude Code·Cowork 세션·채팅까지 비용 코드별로** 집계할 수 있게 되었습니다. 이는 **부서·고객별 비용 배분(chargeback)** 의 빈 구간을 메웁니다. **태그를 나중에 붙여도 과거가 소급 이동하지 않는다**는 점, **값 없는 사용량이 남는다**는 점은 청구서 대사 때 차이로 나타나므로 먼저 알아 둡니다.

---

## 3. 12월 3일 소급 추가 (1건) — Claude Tag API, Access 번들의 저장소·플러그인 관리

**원문**

> The [Claude Tag API](…) can now read and replace the GitHub repositories and the plugins in an Access bundle. The endpoints are in beta for Claude Enterprise organizations, with the `experimental-claude-tag-2026-10-21` beta header. See [Manage a Claude Tag Bundle's repositories](…) and [Manage a Claude Tag Bundle's plugins](…).

| 항목 | 내용 |
|---|---|
| 대상 | **Claude Tag API** — **Access 번들**(Claude Tag 액세스 묶음) |
| 새로 가능한 것 | 번들 안의 **GitHub 저장소**와 **플러그인**을 **읽고 교체(replace)** |
| 이용 조건 | **Claude Enterprise 조직** 베타, 베타 헤더 **`experimental-claude-tag-2026-10-21`** |
| 문서 | Manage a Claude Tag Bundle's repositories · Manage a Claude Tag Bundle's plugins |

- **실무 의미**: Claude Tag로 접근을 묶어 주는 번들에 **어떤 저장소와 플러그인이 들어가는지 API로 조회·교체**할 수 있게 되어, 저장소·플러그인 접근 권한을 **코드·IaC처럼 관리**할 수 있는 범위가 넓어졌습니다. 베타 헤더가 붙는 엔드포인트라는 점을 코드에 고정합니다.

---

## 4. 실무 포인트

- **OpenTelemetry는 "베타 헤더 제거 + 필드명 마이그레이션"이 한 묶음입니다.** 헤더만 빼면 **필드명이 바뀌어 파서가 깨질 수 있고**, 헤더를 그대로 두면 **계속 베타 필드명**이 옵니다. SDK·CLI를 올리면 `beta` 메서드도 헤더를 보내지 않으므로, **헤더 제거·필드명 수정·대시보드 반영을 한 번에** 배포합니다. **compaction 토큰은 `anthropic.model_request` 스팬에서** 읽습니다.
- **Activity Feed의 URL 최소화는 "과거 기록은 그대로"가 핵심입니다.** 새 기록은 `https://host[:port]`만 남지만 **이전 기록의 전체 URL(경로·쿼리 포함)은 남아 있습니다.** 목적지 URL에 자격증명을 넣었던 조직은 **과거 로그의 보존·열람 범위**를 점검하고, 새 형식에 맞게 파서를 조정합니다.
- **Sign in with Claude는 "가입 전환율"을 위한 기능이지, Claude 사용 권한의 위임이 아닙니다.** 승인은 **이름·이메일만** 주고, **사용자 대신 Claude를 쓰거나 과금하지 않습니다**(그건 Linked billing). 앱은 **신청 없이 바로 만들 수 있지만**, 공개 전 **도메인 DNS 증명(최대 48시간)+심사**와 **Enterprise·모바일 사용자에게는 로그인이 닿지 않을 수 있다**는 제약을 함께 설계해야 합니다. **앱마다 `sub`가 달라지므로** 프로덕션 앱 하나로 운영합니다.
- **Rust SDK는 "공개 베타"입니다.** `cargo add anthropic`, **Rust 1.94.1+**, **1.0 전까지 마이너 릴리스에 파괴적 변경 가능** → **버전 고정**과 마이너 업그레이드 체크를 릴리스 절차에 넣습니다. 인증은 API 키 외에 **Workload Identity Federation·`ant` 프로필**을 지원합니다.
- **태그별 비용 분석은 "프로젝트 밖 사용량"까지 들어옵니다.** Claude Code·Cowork 세션·채팅을 프로젝트에 넣지 않는 조직도 **태그(cost code)만 붙이면 비용 배분**을 할 수 있습니다. 단, **태그 페이지에서 Chats and sessions 설정을 Optional/Required로 켜야** 멤버가 태그할 수 있고, **값 없는 사용량·`anthropic:unknown` 값**은 별도로 처리해야 합니다. 요청은 `tags.claude_apps[<키>]` group by + 기존 베타 헤더·`anthropic-version: 2026-10-21`.
- **12/3 소급분(Claude Tag API)은 지금 확인해야 합니다.** Access 번들의 **저장소·플러그인을 읽고 교체**할 수 있게 된 엔드포인트는 **`experimental-claude-tag-2026-10-21` 베타 헤더**를 씁니다. Claude Enterprise에서 Claude Tag 번들을 운영 중이면 **번들 구성의 코드 관리(조회·교체)** 자동화 후보입니다.

---

## 5. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- OpenTelemetry tracing: https://platform.claude.com/docs/en/manage-claude/opentelemetry · API tracing: https://platform.claude.com/docs/en/manage-claude/opentelemetry/api · 베타 마이그레이션: https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#moving-from-the-beta
- 스팬 목록(`anthropic.model_request`·`anthropic.compaction`): https://platform.claude.com/docs/en/api/opentelemetry/spans
- Compliance API Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- Sign in with Claude: https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude · 설정·게시: https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup
- Rust SDK: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust · crates.io: https://crates.io/crates/anthropic
- Usage and Cost Analytics API — 채팅·세션 태그: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags · 프로젝트 태그: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags · 규칙·한도: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
- Claude Tag API: https://platform.claude.com/docs/en/manage-claude/claude-tag-api · 번들 저장소: https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-repositories · 번들 플러그인: https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins
- Workload Identity Federation: https://platform.claude.com/docs/en/manage-claude/workload-identity-federation
- 직전 정리: `일반자료/2026/12/16/Claude_Platform_릴리즈노트_업데이트_2026-12-16.md` (12월 16일 tracing 세부 확장 2건 · 12월 15일 5건 · 12월 10일 소급 1건)
