# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 18일 (3건) · MCP 커넥터 MCP 도구 이미지 반환 베타(`mcp-client-2026-11-21`) + TLS 인증서 P-384 전환·TLS 1.3 향후 필수 + Git 동기화 조직 플러그인 콘텐츠 스캔 대기

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-19 기준)

> **한 줄 요약:** 이번에는 **12월 18일 3건**이 새로 올라왔습니다. ① **MCP 커넥터에서 MCP 도구가 반환한 이미지를 Claude가 받는 기능이 베타**로 열렸고(`mcp-client-2026-11-21` 베타 헤더, 응답의 `mcp_tool_result` 블록에 이미지 포함), ② **Claude API·Claude Console·claude.ai의 TLS 인증서가 P-384 키로 바뀝니다** — 대부분의 클라이언트는 변경이 필요 없지만, P-384를 지원하지 않는 TLS 1.2 클라이언트·프록시는 **지금 TLS 1.3(권장) 또는 P-384를 켜야** 하고 **Claude API는 향후 TLS 1.3을 요구**합니다(인증서 피닝을 쓰면 핀 점검). ③ **조직 소유 플러그인의 Git 동기화 업데이트가 콘텐츠 스캔을 기다리는 동안 멤버는 기존 버전을 유지**할 수 있게 됩니다(조직에 점진 적용 — **최신 버전을 served로 간주하는 Plugins API 코드를 고칩니다**). 그 밖에 **과거 fast mode 항목 3줄**(10/30·5/12·2/7)의 **링크·문구만** 정리되었습니다(기능 변경 아님). 12월 17일 이하 블록은 그대로입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | `agents-and-tools/mcp-connector`(Get images from MCP tools) · `api/errors`(TLS handshake errors) · `manage-claude/plugins-api`(Versions and the served version · Content scanning) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-19 09:08 KST 조회 (감지 2026-12-19 00:05 UTC) |
| 새로 추가된 날짜 | **2026년 12월 18일 (3건)** |
| 원문 분량 | **177,758바이트 · 1,034줄 · SHA-256 `8fe931b854141ffb3923a9de5a67780cb82c8f52b95e5909eddc5cfcc74555eb`** |
| 직전 비교 기준 | 2026-12-18 조회 스냅샷 — **176,676바이트 · 1,028줄 · SHA-256 `b58079d7f1fd9b78c2bc653ae9aad9546173e86114078ca0073fc93eb59c851a`** |
| diff | **+1,082바이트 · +6줄 (9줄 삽입 · 3줄 교체, 삭제 0줄).** `### December 18, 2026` 블록(제목·빈 줄·항목 3줄) 삽입 + 과거 fast mode 3줄 문구·링크 교체. **12월 17일 이하 블록은 변경 없음** |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🖼️ | **MCP 도구 이미지 반환 베타 (12/18)** | MCP 커넥터에서 **도구가 돌려주는 이미지(차트·스크린샷 등)** 를 Claude가 받도록 베타가 열렸습니다. **`mcp-client-2026-11-21`** 을 **유일한 MCP 베타 헤더**로 보내면 Claude가 이미지를 받고 **응답의 `mcp_tool_result` 블록 `content`에 base64 `image` 블록**으로 포함됩니다. |
| 🔐 | **TLS 인증서 P-384 키 전환 (12/18)** | **`api.anthropic.com`·`platform.claude.com`·`claude.ai`** 인증서가 **P-384 키**로 바뀝니다. 대부분의 클라이언트는 변경 없음. **P-384가 없는 TLS 1.2 클라이언트·프록시**는 **TLS 1.3(권장) 또는 P-384(`secp384r1`)를 지금 켭니다.** **Claude API는 향후 TLS 1.3을 요구**합니다. **인증서 피닝(leaf·intermediate 핀)은 제거**합니다. |
| 🧩 | **Git 동기화 플러그인 콘텐츠 스캔 대기 (12/18)** | 조직 소유 플러그인의 **Git 동기화 업데이트가 콘텐츠 스캔을 기다리는 동안 멤버는 지금 버전을 유지**합니다. 곧 **`served_version_id`가 `latest_version_id`와 다를 수 있습니다.** **최신 버전 = 제공 버전으로 간주하는 Plugins API 코드를 고칩니다.** 조직에 **점진 적용**됩니다. |
| 🧹 | **과거 fast mode 항목 3줄 정리** | 10/30(Opus 4.8 폐지) 링크 경로 교체, 5/12(Opus 4.7)와 2/7(Opus 4.6)의 대기자 명단 문구 단순화·링크 제거. **기능 변경 없음.** |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 18일 · **3건** (12월 17일 블록은 변경 없음)
- **성격**: **MCP 커넥터 이미지 베타 1건** + **TLS 인증서 P-384 전환·향후 TLS 1.3 필수 1건** + **조직 플러그인 Git 동기화 스캔 대기 1건** + 과거 문구 정리 3줄
- **원문 분량 변화**: 176,676 → **177,758바이트(+1,082)**, 1,028 → **1,034줄(+6)**, 삽입 9줄·교체 3줄, 삭제 없음
- **직전 흐름과의 관계**: 직전 정리(12/18)는 **12월 17일 1건**(Enterprise Frontier Safeguards 고객 제공 베타)과 **11월 24일 소급 1건**(Google Cloud Agent Platform용 data controls API 베타)이었습니다. 이번은 **12월 18일 3건**뿐이며 12월 17일 이하 블록 내용은 그대로입니다.

---

## 2. 12월 18일 (3건)

### 2.1 MCP 커넥터 — MCP 도구가 반환한 이미지 받기(베타)

**원문**

> We’ve launched images from MCP tools in beta for the MCP connector. With the `mcp-client-2026-11-21` beta header, Claude receives the images that a tool returns, and the response includes them in the `mcp_tool_result` block. See [Get images from MCP tools](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#mcp-tool-images).

**확인한 상세 — Get images from MCP tools (beta)** (`mcp-connector.md`)

| 항목 | 내용 |
|---|---|
| 무엇 | 차트·스크린샷처럼 **MCP 도구가 이미지를 반환**할 때, Claude가 그 이미지를 받고 **응답에 포함**합니다. |
| 보내는 법 | **`mcp-client-2026-11-21`** 을 **유일한 MCP 베타 헤더**로 보냅니다. (`anthropic-beta: mcp-client-2026-11-21`) |
| 응답 형태 | 응답은 `mcp_tool_listing` 블록으로 시작할 수 있으므로 **`type`으로 `mcp_tool_result` 블록을 찾습니다.** 각 이미지는 그 `content` 안의 **base64 `image` 블록**입니다(`source.type: "base64"`, `media_type: "image/png"` 등). |
| 대화 이어가기 | **assistant 메시지를 그대로 돌려보내고 계속 `mcp-client-2026-11-21`을 보냅니다.** 다른 `mcp-client` 헤더를 쓰면 **`mcp_tool_result`에 이미지가 든 요청은 400 오류**가 됩니다. |
| 이미지 한도 | 되돌려 보내는 이미지도 **요청의 이미지 한도**(vision의 image limits and costs)에 포함됩니다. |
| 이미지가 빠질 때 | API가 이미지를 빼면 **그 자리에 `text` 블록**이 들어가고 응답은 계속됩니다. 문구는 바뀔 수 있으므로 **블록 `type`을 확인**합니다. |
| **항상** 빠지는 경우 | 요청에 `mcp-client-2026-11-21`이 없음 · 도구가 오류를 보고함 · **Claude Mythos Preview 또는 Claude 4.7 이하 모델** · **Azure에 호스팅된 Microsoft Foundry 배포** |
| 빠질 수 있는 경우 | 이미지가 **애니메이션·매우 작음·JPEG/PNG/GIF/WebP 외 형식** · 이미지가 너무 크거나 너무 많음 · **폴백 모델(fallback model)이 넘겨받은 뒤** 도구가 이미지를 반환 · 요청이 **tool result clearing**을 켬 · API가 **의료·금융 서비스로 인식하는 도구·MCP 서버** · 조직·작업 공간이 **CMEK·Access Transparency·ZDR**을 씀 |
| 베타 헤더 조합 | `mcp-client-2026-11-21`은 **도구 목록 고정(pinned tool lists)과 이미지 반환을 모두 지원**합니다(API가 빼는 이미지 제외). **`mcp-client-2026-11-21`을 다른 `mcp-client` 헤더와 함께 보내면 400 오류**입니다. |
| 지원 플랫폼(헤더별) | `mcp-client-2026-11-21`(또는 `2026-09-15`·`2025-11-20`) → Messages API, **Claude API**, **Claude Models on Google Cloud(Anthropic 관리형)** · `mcp-client-2026-11-21`(또는 `2025-11-20`) → **Claude Platform on AWS**, **Microsoft Foundry** |
| ⚠️ 경고(원문) | **MCP 서버가 보낸 이미지는 코드가 검사하기 전에 Claude에 닿고, Claude를 조종하려는 텍스트를 담을 수 있습니다. 신뢰하는 서버만 연결**하고 간접 프롬프트 인젝션 안내를 봅니다. |

### 2.2 TLS 인증서 P-384 전환 및 TLS 1.3 향후 필수

**원문**

> The TLS certificates for the Claude API, Claude Console, and claude.ai are changing to P-384 keys. Most clients need no changes. If your client or proxy uses TLS 1.2 without P-384, enable TLS 1.3 (recommended) or P-384 now. The Claude API will require TLS 1.3 in the future. If you pin our certificates, check your pins. See [TLS handshake errors](https://platform.claude.com/docs/en/api/errors#tls-handshake-errors).

**확인한 상세 — TLS handshake errors** (`api/errors.md`)

| 항목 | 내용 |
|---|---|
| 바뀌는 대상 | **`api.anthropic.com`, `platform.claude.com`, `claude.ai`** 의 TLS 인증서가 **P-384 키**로 바뀝니다. |
| 대부분의 클라이언트 | **변경이 필요 없습니다.** |
| 해야 할 확인 | 클라이언트·프록시가 **P-384를 지원하는지 지금 확인**하고, **leaf·intermediate 인증서 피닝이 있으면 제거**합니다. |
| 지원 시험 | Claude에 쓰는 **같은 클라이언트·프록시·TLS 설정**으로 **`https://code.claude.com/docs`** 를 요청합니다. 이 사이트는 **P-384를 씁니다.** |
| 실패 시 조처 | 핸드셰이크가 **`wrong curve`** 같은 오류로 실패하면 **TLS 1.3(권장) 또는 P-384 곡선(`secp384r1`)** 을 켭니다. |
| 향후 | **Claude API는 앞으로 TLS 1.3을 요구**합니다. |

### 2.3 Git 동기화 조직 플러그인 — 콘텐츠 스캔을 기다리는 동안 기존 버전 유지

**원문**

> Git-synced updates to organization-owned plugins can now wait for their content scan while members keep the version they have. The change reaches organizations gradually. Update any [Plugins API](https://platform.claude.com/docs/en/manage-claude/plugins-api) code that treats the newest version as served. See [Versions and the served version](https://platform.claude.com/docs/en/manage-claude/plugins-api#versions-and-the-served-version).

**확인한 상세 — Versions and the served version · Content scanning** (`plugins-api.md`)

| 항목 | 내용 |
|---|---|
| 두 포인터 | 모든 업로드(API·claude.ai·**Git 동기화**)는 새 **불변 버전**을 만듭니다. 플러그인에는 **`latest_version_id`**(가장 새 버전)와 **`served_version_id`**(멤버가 받는 버전) 두 포인터가 있습니다. |
| 기본 동작 | `served_version_pinned`(java·php `servedVersionPinned`, csharp·go `ServedVersionPinned`)이 기본 **`false`**: 제공 버전은 보통 최신 버전을 따라갑니다. |
| 스캔이 켜져 있을 때(고정 안 된 플러그인) | **이 API로 업로드** — 보통 즉시 제공 · **claude.ai에서 저장하거나 Git 동기화로 저장** — **콘텐츠 스캔을 기다릴 수 있음**(버전은 저장되지만 **제공 버전은 바뀌지 않음**) · 그 밖에는 즉시 제공 · **멤버·관리자가 게시** — 게시가 통과되면 제공되고 **고정(pinned)** 됨 |
| 기다리는 동안 | 두 포인터가 달라집니다. 스캔이 켜져 있는 동안 **`content_scan`이 `completed`이면서 `pass` 또는 `warn`일 때만** 제공되고, 보통 누가 고르지 않아도 제공됩니다. 스캔 실패·업로드 취소로 **영영 제공되지 않을 수도 있으니 포인터가 같아지기를 폴링하지 않습니다.** 이때 플러그인의 `content_scan`은 기다리는 버전을 설명하지 않고 `updated_at`도 안 바뀔 수 있으므로 **버전 자체를 조회**합니다. |
| 고정(pinned) 플러그인 | claude.ai에서 저장한 버전도 기다릴 수 있고, 위 규칙이 같습니다. |
| 콘텐츠 스캔 자체 | **claude.ai의 조직 설정**입니다. 켜져 있으면 새로 저장되는 버전을 스캔하고 결과를 `content_scan`으로 보고합니다(일부는 claude.ai가 제외). **CMEK·ZDR을 쓰는 조직에는 제공되지 않습니다.** 스캔이 버전을 보류해도 **이전 버전이 대신 제공되지는 않습니다.** |
| API 업로드 | 이 API로 올린 버전은 **스캔을 기다리지 않습니다.** 스캔은 백그라운드로 돌고, 업로드가 제공 버전이 되면 멤버는 스캔이 통과할 때까지 **플러그인을 못 받습니다.** 기존 버전을 유지시키려면 **플러그인을 먼저 고정**합니다(고정은 되돌릴 수 없음). |
| 상태별 응답 | 제공 버전을 바꾸는 요청은 `processing`이면 **409 `scan_pending`**, `completed`에 `fail`·`unknown`이거나 `errored`(단 `scan_unavailable` 제외)이면 **400 `scan_failed`** 를 돌려줍니다. |
| 적용 범위 | **조직에 점진 적용**됩니다. 원문 안내대로 **최신 버전을 served로 간주하는 코드**를 고칩니다. |

---

## 3. 과거 fast mode 항목 3줄 문구·링크 정리 (변경 3건)

기능 변경이 아니라 **문구·링크 정리**입니다. 해당 날짜 블록의 위치는 다음과 같습니다.

| 날짜 블록 | 이전 | 이후 |
|---|---|---|
| **October 30, 2026** (Opus 4.8 fast mode 폐지) | "…migrate to [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/**migration-guide#migrating-from-claude-opus-4-8**)." | "…migrate to [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/**overview**)." (링크 경로만 교체, 문장 동일) |
| **May 12, 2026** (Opus 4.7 fast mode 지원) | "Pricing, rate limits, and access are the same as for Opus 4.6 fast mode; **interested customers should join the [waitlist](https://claude.com/fast-mode).**" | "Pricing, rate limits, and **waitlist access** are the same as for Opus 4.6 fast mode." (대기자 명단 링크 제거) |
| **February 7, 2026** (Opus 4.6 fast mode 출시) | "…Fast mode is up to 2.5x as fast at premium pricing. **Interested customers should join the [fast mode waitlist](https://claude.com/fast-mode).**" | "…Fast mode is up to 2.5x as fast at premium pricing. **Access at launch is through a waitlist.**" (링크 제거) |

---

## 4. 실무 체크포인트

- **MCP 도구 이미지는 헤더 하나로 결정됩니다.** `mcp-client-2026-11-21`을 **다른 `mcp-client` 헤더 없이 단독으로** 보냅니다(조합하면 400). 대화를 이어갈 때도 **같은 헤더를 계속** 보내야 하고, 다른 헤더로 바꾸면 `mcp_tool_result`에 이미지가 든 요청이 **400**이 됩니다. 응답을 파싱할 때는 `mcp_tool_result`의 `content`에서 **`type`이 `image`인지 `text`인지** 먼저 확인합니다(이미지가 빠진 자리에는 `text` 안내 블록이 옵니다).
- **MCP 이미지에도 프롬프트 인젝션 경고가 붙습니다.** 도구가 보낸 이미지는 코드가 검사하기 전에 Claude에 닿습니다. **신뢰하는 MCP 서버만** 이미지 도구와 함께 붙이고, 이미지 한도(개수·크기·형식)를 의식해 응답 크기를 관리합니다.
- **TLS 점검은 지금 끝낼 수 있습니다.** Claude에 쓰는 **같은 클라이언트·프록시·TLS 설정으로 `https://code.claude.com/docs`** 를 요청해 보고, `wrong curve` 같은 오류가 나면 **TLS 1.3(권장) 또는 P-384(`secp384r1`)** 를 켭니다. **인증서 피닝(leaf·intermediate)** 이 있으면 지금 풉니다. **Claude API는 향후 TLS 1.3을 요구**하므로, TLS 1.2만 쓰는 사내 프록시·장비·구형 런타임을 미리 목록화합니다.
- **플러그인 "제공 버전"은 이제 최신 버전과 다를 수 있습니다.** Git 동기화로 들어온 조직 플러그인 업데이트는 **콘텐츠 스캔 중 `served_version_id`가 그대로**일 수 있습니다. **`latest_version_id`를 제공 버전으로 쓰던 Assert·배포·캐시 무효화 코드**를 **`served_version_id` 기준으로 바꿉니다.** `content_scan`이 `completed`에 `pass`·`warn`인지 보고, **`409 scan_pending`** 이면 잠시 뒤 재시도합니다. 포인터 일치를 폴링하지 않고 **버전을 조회**하며, 지속적인 버전 유지가 필요하면 **API 업로드 전에 고정**(되돌릴 수 없음)을 검토합니다.
- **콘텐츠 스캔은 조직 설정입니다.** CMEK·ZDR 조직에는 제공되지 않고, claude.ai에서 저장하거나 Git 동기화된 버전만 스캔 대기를 탈 수 있습니다. **API 업로드는 대기하지 않으며**, 그 업로드가 제공 버전이 되면 스캔 통과 전까지 멤버가 플러그인을 못 받을 수 있으니, API 업로드 파이프라인에서 **`content_scan` 확인 단계**를 둡니다.
- **점진 적용을 전제로 합니다.** 원문이 "조직에 점진 적용"이라고 밝혔으므로, 같은 조직·플러그인이라도 적용 시점이 다를 수 있습니다. 롤아웃 기간에는 **두 포인터가 같은 경우와 다른 경우를 모두 처리**하도록 코드를 짭니다.
- **과거 fast mode 3줄은 문서 정리입니다.** 링크·문구만 바뀌었으니 동작이나 요금·한도는 변하지 않았습니다. 문서 링크를 인용해 둔 사내 문서가 있다면 경로(`opus-5-5/migration-guide#...` → `opus-5-5/overview`)만 고칩니다.

---

## 5. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- MCP 커넥터 — MCP 도구에서 이미지 받기(베타): https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#mcp-tool-images
- MCP 커넥터 베타 헤더: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#mcp-beta-headers
- 이미지 한도·비용(vision): https://platform.claude.com/docs/en/build-with-claude/vision#image-limits-and-costs
- 간접 프롬프트 인젝션: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection
- TLS handshake errors: https://platform.claude.com/docs/en/api/errors#tls-handshake-errors · P-384 시험용 사이트: https://code.claude.com/docs
- Plugins API — Versions and the served version: https://platform.claude.com/docs/en/manage-claude/plugins-api#versions-and-the-served-version · Content scanning: https://platform.claude.com/docs/en/manage-claude/plugins-api#content-scanning
- fast mode 문서: https://platform.claude.com/docs/en/build-with-claude/fast-mode
- 직전 정리: `일반자료/2026/12/18/Claude_Platform_릴리즈노트_업데이트_2026-12-18.md` (12월 17일 EFS 고객 제공 베타 · 11월 24일 소급 data controls API 베타)
