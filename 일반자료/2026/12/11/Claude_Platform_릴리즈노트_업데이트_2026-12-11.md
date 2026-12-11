# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 10일 (2건)

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-11 기준)

> **한 줄 요약:** 12월 10일자에 **두 건**이 올라왔습니다. ① **Admin API로 프로젝트 태그(project tags)를 다루는 기능이 베타**로 열려, Claude Enterprise 조직이 **비용 코드·고객 번호 같은 자체 코드로 claude.ai 프로젝트의 사용량·비용을 분류**할 수 있게 되었습니다(태그 키 조회, 태그 키 값 목록에 값 추가, 프로젝트에 태그 설정). ② **Message Batch를 처리할 때 API가 요청마다 `anthropic.messages.create` OpenTelemetry span을 발생**시키도록 바뀌었습니다 — 큰 배치는 **span이 대량으로 생기고**, Full content 모드에서는 **프롬프트와 응답까지 span에 담깁니다**. 배치 단위로 끄려면 **생성 요청에 `traceparent` 헤더를 샘플링 플래그를 끈 채로** 보냅니다. 함께, 12월 9일 항목의 **`Security posture` 표기가 `Security center`로** 바뀌었습니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-11 조회 · 원문 167,861바이트 · SHA-256 `0e831e627ae5ed6cce3d514855c4286ab2227842fc2dbcfc35f788ee778992f0` |
| 새로 추가된 날짜 | **2026년 12월 10일 (2건)** + 12월 9일 항목 1건의 명칭 수정 |
| 직전 비교 기준 | 2026-12-10 스냅샷(상단 12월 9일 블록), 166,900바이트 · SHA-256 `22d4b5fa29c18d733fb8f14b4ed9f3d31b7f90f9a0a8a88da20065fc22b9b22e` |
| 이전 스냅샷 대비 diff | **추가 5줄 · 삭제 0줄(+961바이트)** — 12월 9일 블록 위에 **12월 10일 블록 5줄**(제목·빈 줄·항목 2개·빈 줄)이 삽입되고, **12월 9일 항목 중 1줄이 교체**(`Security posture` → `Security center`)되었습니다. 그 밖의 문장은 그대로입니다. |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약 — 누가 무엇을 얻고, 무엇을 조심해야 하나

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Admin API project tags (beta)** | Claude Enterprise 조직의 **claude.ai 프로젝트**에 **`cost_code`·`team` 같은 태그**를 **자체 시스템에서** 붙입니다. 태그 키는 **조직 소유자가 claude.ai의 태그 페이지에서** 만들고, **값 설정은 Admin API**가 합니다. **여러 프로젝트를 코드 하나로 합산**해 볼 수 있습니다. |
| ⚠️ | **태그는 "설정한 시점부터" 집계** | 원문 표현 그대로 **"프로젝트의 사용량은 사용이 발생한 시점에 그 프로젝트가 갖고 있던 값으로 집계"** 됩니다. **작업이 시작되기 전에 태그를 붙여야** 하며, 나중에 붙이면 **이전 사용량은 그 값으로 잡히지 않습니다**. |
| ⚠️ | **태그 이름·값은 조직 전체에 노출** | 원문은 **"조직의 모든 구성원이 태그 키 이름과 값을 볼 수 있으니 민감한 정보를 넣지 말라"** 고 명시합니다. **고객사 이름·계약 금액**을 값으로 쓰는 관행은 재검토 대상입니다. |
| ℹ️ | **Console 조직은 대상 아님** | project tags는 **Claude Enterprise 조직용**입니다. **Claude Console 조직**에서 비용을 나누려면 **Usage and Cost Analytics API**를 워크스페이스 단위로 씁니다. |
| 🆕 | **Message Batch의 `anthropic.messages.create` span** | 배치를 처리할 때 **API가 요청마다 span을 만듭니다**. **큰 배치는 span이 대량으로 생겨** 트레이스 백엔드의 **수집량·비용·카디널리티**가 늘 수 있습니다. |
| ⚠️ | **Full content 모드면 프롬프트·응답까지 span에** | 콘텐츠 모드를 **Full content**로 둔 조직은 **배치 요청의 프롬프트와 응답이 span 속성에 실립니다**. 트레이스 저장소의 **접근 권한·보존 기간**을 함께 봐야 합니다. |
| 🆕 | **끄는 방법: `traceparent`의 샘플링 끄기** | 배치 **생성 요청**에 **`traceparent` 헤더를 샘플링 플래그를 끈 상태로** 보내면 그 배치의 span이 생기지 않습니다. **배치 단위 선택**이라, 필요한 배치만 남기고 끌 수 있습니다. |
| ℹ️ | **12월 9일 항목 명칭 변경** | **`Security posture` → `Security center`**. 링크는 그대로 **Compliance API의 security posture 문서**를 가리킵니다. **사내 문서·SIEM 파서에 옛 이름이 있으면** 함께 고칩니다. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 10일 · **2건**
- **성격**: ① **비용 분류 자동화**(project tags Admin API) ② **관측성 기본값 변화**(Message Batch에 API span 기본 발생)
- **원문 분량 변화**: 166,900바이트 → 167,861바이트(**+961**), **추가 5줄 · 삭제 0줄**, 그리고 **12월 9일 항목 1줄 교체**
- **직전 블록과의 관계**: 12월 9일에는 **telemetry destination 변경 권한을 API 키에서 떼어내** 목적지 변경 경로를 좁혔는데, 12월 10일에는 **배치 처리에서 span이 기본으로 생기도록** 바뀌었습니다. **"목적지를 함부로 바꾸지는 못하게, 대신 흐르는 데이터는 더 촘촘하게"** 라는 방향이 겹칩니다. 비용 쪽은 12월 8일 Centralized Management·12월 9일 IP allowlist와 같은 **관리자 API 확장 흐름**의 연장입니다.

---

## 2. Admin API로 프로젝트 태그 관리 (beta)

**원문 (그대로)**

> You can now use the Admin API to manage the project tags that classify your Claude Enterprise organization’s usage and cost. List your tag keys, add values to a tag key’s list, and set the tags on claude.ai projects from your own systems. The Admin API for project tags is in beta. See [Classify Claude Enterprise usage and cost with project tags](https://platform.claude.com/docs/en/manage-claude/project-tags).

**번역·정리**

- **Admin API로 project tags를 관리**할 수 있습니다. project tags는 **Claude Enterprise 조직의 사용량·비용을 분류**하는 태그입니다.
- 할 수 있는 일: **태그 키 목록 조회**, **태그 키의 값 목록에 값 추가**, **claude.ai 프로젝트에 태그 설정** — 모두 **자체 시스템에서**.
- **베타**입니다.

**상세 문서에서 확인한 내용**

| 항목 | 내용 |
|---|---|
| 태그의 두 부분 | **태그 키**(보고 기준이 되는 분류, 예 `cost_code`)와 **값**(코드 자체, 예 `CC-4410`). claude.ai에서는 태그 키를 그냥 **태그**라고 부릅니다. |
| 값 정책 | 태그 키의 `allow_any_value`가 **`false`면 목록에 있는 값만**(claude.ai 표기 "Predefined values only"), **`true`면 아카이브된 값을 뺀 아무 값이나**("Any value") 쓸 수 있습니다. |
| 한 프로젝트에 여러 태그 | **태그 키마다 값 하나**씩, 프로젝트에 여러 태그를 붙일 수 있습니다. |
| 필요한 키·스코프 | **Enterprise Admin API 키**(조직의 primary owner가 발급). 스코프는 **`read:project_tags`**(GET)·**`write:project_tags`**(POST), 프로젝트 ID를 Analytics API에서 가져올 계획이면 **`read:analytics`**. **키는 나중에 스코프를 추가할 수 없으니 발급할 때 모두 요청**합니다. |
| 베타 헤더 | 모든 요청에 **`anthropic-beta: ce-project-tags-2026-10-09`**. SDK와 `ant` CLI는 자동으로 보냅니다. |
| 주요 엔드포인트 | `GET /v1/organizations/apps/project_tag_keys`(태그 키 목록, 기본 20개) · `POST /v1/organizations/apps/project_tag_keys/{id}/values`(값 추가) · `POST /v1/organizations/apps/projects/{project_id}/tags`(태그 설정) |
| 프로젝트 ID | **새 프로젝트 경험**은 `chan_`로 시작하는 ID를 **claude.ai URL의 `/project/` 뒤**에서 복사합니다. **클래식 프로젝트**는 `claude_proj_` ID를 **CSV 내보내기·Analytics API·Compliance API**에서 얻습니다(URL의 ID와 다름). |
| 반복 안전성 | 값 추가 요청은 **반복해도 안전**합니다(이미 목록에 있으면 그대로 돌아옴). **여러 값을 한꺼번에 넣으려면 소유자가 claude.ai 태그 페이지에서 CSV를 가져옵니다**. |

**실무 포인트**

- **태그는 "미래의 사용량"에만 붙습니다.** 원문이 **"프로젝트 태그는 설정한 시점부터 보고에 잡힌다. 작업이 시작되기 전에 태그를 붙이라"** 고 적습니다. **이미 쌓인 사용량을 소급해 재분류하는 용도가 아닙니다** — 원가 배분을 정산하려는 조직은 **프로젝트 생성·태그 설정을 한 파이프라인으로 묶어** 자동화해야 합니다.
- **태그 값에 민감정보를 넣지 않습니다.** 조직 구성원 전체가 **이름과 값**을 볼 수 있습니다. **고객사명·계약번호·개인 식별 정보**를 그대로 넣으면 **claude.ai 화면에서 조직 전체에 노출**됩니다. 코드 체계를 **내부 코드(숫자)** 로 두고 매핑 표를 별도 관리하는 편이 안전합니다.
- **`write:project_tags`는 비용 귀속을 바꿀 수 있는 권한**입니다. 태그를 잘못 붙이면 **원가 배분이 어긋나므로**, 자동화 키는 **프로젝트 단위로 좁히고**, 변경 이력을 남기는 편이 좋습니다. (원문에는 태그 변경의 감사 기록 여부가 적혀 있지 않아 **확인하지 못했습니다**.)
- **Console 조직은 이 기능의 대상이 아닙니다.** Console 조직은 **Usage and Cost Analytics API의 워크스페이스 단위**로 비용을 나눕니다. 두 조직 유형을 함께 쓰는 회사는 **보고 체계가 다르다**는 점을 문서에 남겨야 합니다.

---

## 3. Message Batch 처리 시 `anthropic.messages.create` span 발생

**원문 (그대로)**

> The API emits [`anthropic.messages.create`](https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch) spans for the requests in a [Message Batch](https://platform.claude.com/docs/en/build-with-claude/batch-processing) when it processes them. A large batch can send many spans. With Full content, these spans include the requests’ prompts and replies. To turn off these spans for a batch, send its create request with a `traceparent` header with the sampled flag off.

**번역·정리**

- API가 **Message Batch의 요청들을 처리할 때**, 각 요청에 대해 **`anthropic.messages.create` span을 발생**시킵니다.
- **큰 배치는 span을 많이 보냅니다**.
- **Full content 모드**에서는 이 span들에 **요청의 프롬프트와 응답이 포함**됩니다.
- **배치 단위로 이 span들을 끄려면**, 그 배치의 **생성(create) 요청에 `traceparent` 헤더를 샘플링 플래그를 끈 채로** 보냅니다.

**스팬 참조 문서에서 확인한 내용**

- `anthropic.messages.create` span은 **SDK와 API 양쪽에서** 나오며, **API span의 종류는 `SERVER`** 입니다.
- **API span의 부모는 요청의 `traceparent` 헤더에 있는 span**입니다. **헤더가 없으면 부모가 없는 span**이 됩니다.
- span 이름은 **API 메서드 경로**를 점으로 이은 형태이고(`anthropic.` + 경로), **토큰 사용량·콘텐츠 속성**은 **콘텐츠 모드**에 따라 달라집니다. **Anthropic의 안전장치가 응답에서 내용을 보류하면 그 내용은 span에도 들어가지 않습니다**.
- OpenTelemetry 내보내기 자체가 **베타**이며, **span 이름·속성은 베타 기간에 바뀔 수 있습니다**.

**실무 포인트**

- **배치를 크게 돌리는 팀은 트레이스 비용이 먼저 늘어납니다.** 배치 1건이 요청 수천 건이면 **span도 수천 개**입니다. 트레이스 백엔드가 **span 수 기준으로 과금**되거나 **보존 기간이 길다면**, 배치용 요청은 **처음부터 span을 끄는 편**이 낫습니다. 방법은 **생성 요청에 `traceparent`를 넣고 샘플링 플래그를 끄는 것**(W3C traceparent의 마지막 플래그를 `00`으로 두는 형태)입니다.
- **`traceparent`는 "끄는 스위치"이자 "붙이는 다리"입니다.** 헤더를 보내면 API span이 **그 trace의 자식**이 되므로, **애플리케이션 트레이스와 배치 요청을 한 흐름으로** 볼 수 있습니다. 반대로 **헤더가 없으면 부모 없는 별도 span**이 되어, 배치가 **어느 작업에서 시작됐는지** 추적할 수 없습니다. **관측을 붙일 배치와 끌 배치를 나눠** 설계합니다.
- **Full content 모드 + 배치**는 **프롬프트·응답이 트레이스 저장소로 복제된다**는 뜻입니다. **ZDR·고객 데이터 반입 제약**이 있는 조직은 ① 그 저장소의 **접근 권한·보존 기간**을 확인하고, ② 필요하면 **배치 요청만 span을 끄거나 콘텐츠 모드를 낮춥니다**.
- **기존에 "배치는 span이 없다"는 전제로 대시보드를 만든 팀**은 이번 변경으로 **span 수·비용 지표가 튀는지** 먼저 확인합니다.

---

## 4. 12월 9일 항목 명칭 변경 — `Security posture` → `Security center`

**변경 내용 (원문 비교)**

| 구분 | 문장 |
|---|---|
| 이전 | `Security posture is out of beta for Claude Enterprise organizations.` |
| 이후 | `Security center is out of beta for Claude Enterprise organizations.` |

- 링크 주소는 **그대로** `https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview` 입니다. **제품 화면의 이름(Security center)에 표기를 맞춘 변경**으로 보입니다.
- 12월 9일 정리 문서에서 이 항목을 **"Security posture 정식 출시(GA)"** 로 적었다면, **제품 표기는 Security center**로 읽는 것이 맞습니다.
- **실무 포인트**: 사내 위키·SIEM 규칙·티켓 템플릿에 **`Security posture`** 라는 이름을 써 두었다면 **검색이 끊깁니다**. **API 필드명이 바뀌었다는 뜻은 아니므로**(문장만 교체), **엔드포인트·속성 이름은 기존 문서를 그대로** 따릅니다.

---

## 5. 실무 체크리스트

1. **project tags 준비**: ① 조직 소유자가 **claude.ai 태그 페이지에서 태그 키를 먼저 만들고**(API로는 만들 수 없음), ② **Enterprise Admin API 키**를 **`read:project_tags`·`write:project_tags`(+ 필요 시 `read:analytics`)** 로 발급합니다. **스코프는 나중에 추가할 수 없습니다**.
2. **태그 값 체계는 코드로**: 태그 **이름·값이 조직 전체에 보이는** 구조이므로 **민감정보를 넣지 않습니다**. 고객사·계약 정보는 내부 코드로 두고 매핑 표를 따로 관리합니다.
3. **태그는 작업 전에**: 태그는 **설정 시점 이후 사용량**에만 잡힙니다. **프로젝트 생성 → 태그 설정**을 한 자동화로 묶고, **프로젝트 ID 출처(새 경험 `chan_` / 클래식 `claude_proj_`)** 를 파이프라인에 반영합니다.
4. **베타 헤더 고정**: 모든 project tags 요청에 **`anthropic-beta: ce-project-tags-2026-10-09`** 가 붙는지 확인합니다(SDK·`ant`는 자동).
5. **배치 span 예산 산정**: **큰 배치 = 대량 span**입니다. 트레이스 백엔드의 **수집량·과금·보존**을 기준으로 **배치 요청의 span을 켤지 끌지** 정하고, 끌 배치는 **생성 요청에 샘플링 끈 `traceparent`** 를 붙입니다.
6. **콘텐츠 노출 점검**: **Full content 모드**에서 배치 span에 **프롬프트·응답**이 실립니다. **트레이스 저장소의 접근 권한·보존 기간**을 데이터 처리 정책과 맞춥니다.
7. **부모 trace 설계**: `traceparent`를 보내면 **API span이 그 trace에 붙고**, 보내지 않으면 **부모 없는 span**이 됩니다. 배치를 **어느 작업에서 시작했는지** 추적할 필요가 있으면 **헤더를 유지**합니다.
8. **명칭 정리**: 문서·대시보드의 **`Security posture` → `Security center`** 로 바꾸되, **API 엔드포인트·속성 이름은 그대로** 둡니다.

---

## 6. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- project tags(사용량·비용 분류): https://platform.claude.com/docs/en/manage-claude/project-tags
- project tags 규칙·한도: https://platform.claude.com/docs/en/manage-claude/project-tags/rules-and-limits
- 프로젝트 ID 출처: https://platform.claude.com/docs/en/manage-claude/project-tags/project-ids#sources-of-project-ids
- Enterprise 조직용 Admin API 키 발급: https://platform.claude.com/docs/en/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization
- Console 조직 비용 분석: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api
- OpenTelemetry span 참조: https://platform.claude.com/docs/en/api/opentelemetry/spans
- Message Batch의 `anthropic.messages.create` span: https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch
- Message Batch 처리: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- OpenTelemetry 설정 가이드: https://platform.claude.com/docs/en/manage-claude/opentelemetry
- Security center(Compliance API): https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview
- 직전 정리: `일반자료/2026/12/10/Claude_Platform_릴리즈노트_업데이트_2026-12-10.md` (12월 9일, 10건)
