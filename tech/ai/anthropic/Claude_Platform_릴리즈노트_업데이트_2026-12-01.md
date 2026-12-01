# Claude Platform 릴리즈 노트 업데이트 — 2026년 11월 30일 · 11월 13일

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-01 기준)

> **한 줄 요약:** 11월 30일자에 **6건**이 새로 올라왔습니다 — Claude Enterprise Analytics API의 새 프로젝트 경험 사용량 보고, **Claude Sonnet 4.5의 Claude API 퇴역(요청 시 오류, Sonnet 5.5로 이전 권장)**, Compliance API의 새 프로젝트 지원, **Opus 4.8의 fast 모드 제거**(Opus 4.8 자체는 유지, fast 모드를 계속 쓰려면 Opus 5.5로 이전), Managed Agents 에이전트 갱신 절차, fast 모드 폴백 설정 안내. 11월 13일자에는 Compliance API **Activity Feed 기록 범위가 축소**된 1건이 추가되었습니다. API를 직접 호출하는 코드가 있다면 **Sonnet 4.5 호출부와 `speed: "fast"`가 붙은 `claude-opus-4-8` 요청**이 이번에 깨지는 지점입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-01 조회 · 원문 159,282바이트 · SHA-256 `5b3d00ae11b2623b06e0477e89a2ba88c07698732f6d6e203058ed595e7a746c` |
| 새로 추가된 날짜 | **2026년 11월 30일 (6건)** · **2026년 11월 13일 (1건)** |
| 직전 비교 기준 | 2026년 11월 23일 (이전 스냅샷 상단) |
| 이전 스냅샷 대비 diff | **추가 17줄**(신규 날짜 블록 13줄 + 과거 문구 교체 4줄) · **문구·링크 정정 4건** · 삭제된 항목 0건 |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서 확인합니다. Claude 앱 변경은 Claude Help Center의 release notes에 있습니다. |

---

## 0. 30초 요약 — 이번에 깨지는 것과 새로 생긴 것

| 구분 | 항목 | 실무 대응 |
|---|---|---|
| ⚠️ **깨짐** | **Claude Sonnet 4.5 퇴역** — `claude-sonnet-4-5-20250929`, `claude-sonnet-4-5` 요청이 이제 모두 오류 | 모델 ID를 **Claude Sonnet 5.5**로 교체 (마이그레이션 가이드 있음). 다른 플랫폼의 적용일은 Model deprecations 문서 확인 |
| ⚠️ **깨짐** | **Opus 4.8 fast 모드 제거** — `claude-opus-4-8`에 `speed: "fast"`를 보내면 오류 | Opus 4.8을 그대로 쓰려면 해당 요청에서 `speed`를 빼고, fast 모드를 계속 쓰려면 **Opus 5.5로 이전하며 `speed: "fast"` 유지** |
| ⚠️ **확인 필요** | Managed Agents에서 Opus 4.8에 `speed: "fast"`를 설정한 에이전트 | 에이전트를 갱신(새 버전 생성)해야 하며, 유지할 설정은 `model` 객체에 다시 적어야 함 |
| 🆕 | Enterprise Analytics API가 **새 프로젝트 경험**의 일별 사용량을 `GET /v1/organizations/analytics/projects`로 보고(베타) | 기존(클래식) 프로젝트 사용량 엔드포인트는 클래식 프로젝트만 보고 |
| 🆕 | Compliance API가 새 프로젝트 경험을 포함(베타) — `is_coordinated: true`, ID 접두사 `chan_`, 원격 세션 목록에 `project_ids[]` 필터 | 규정 준수 수집 파이프라인에 프로젝트 필터 추가 가능 |
| 🔎 | Compliance API **Activity Feed**가 계정 소유 활동을 **검증된 도메인**의 구성원에 대해서만 기록(11월 13일) | 다른 도메인 구성원의 로그아웃·계정 삭제·이메일 링크/소셜 로그인 기록이 필요하면 해당 도메인 검증 |

---

## 1. 2026년 11월 30일 (6건)

### 1.1 Claude Enterprise Analytics API — 새 프로젝트 경험 사용량 보고

> 원문: "The Claude Enterprise Analytics API now reports daily usage of the new projects experience, in beta for Claude Enterprise organizations, at `GET /v1/organizations/analytics/projects`. The classic project usage endpoint reports classic projects only."

- Claude Enterprise Analytics API가 **새 프로젝트 경험(new projects experience)** 의 일별 사용량을 `GET /v1/organizations/analytics/projects`로 보고합니다. Claude Enterprise 조직 대상 베타입니다.
- 기존의 클래식 프로젝트 사용량 엔드포인트는 **클래식 프로젝트만** 보고합니다. 두 경험의 수치를 같은 엔드포인트에서 합쳐 볼 수는 없습니다.
- 지표 정의는 원문의 "How metrics are defined" 절을 참고하도록 안내합니다.
- 링크: https://platform.claude.com/docs/en/manage-claude/analytics-api

### 1.2 Claude Sonnet 4.5, Claude API에서 퇴역

> 원문: "We've retired the Claude Sonnet 4.5 model (`claude-sonnet-4-5-20250929` and `claude-sonnet-4-5`) on the Claude API. All requests to this model on the Claude API will now return an error."

- **`claude-sonnet-4-5-20250929`** 와 **`claude-sonnet-4-5`** 두 ID가 Claude API에서 퇴역했습니다. 이 모델로 가는 모든 요청이 **이제 오류를 반환**합니다.
- Anthropic은 **Claude Sonnet 5.5**로의 업그레이드를 권장하며, "Migrating from Claude Sonnet 4.5 or earlier" 마이그레이션 가이드를 안내합니다.
- 다른 플랫폼(예: 클라우드 파트너 경유)의 적용 날짜는 "Model deprecations" 문서에서 확인하라고 명시합니다.
- 링크: https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45 · https://platform.claude.com/docs/en/about-claude/model-deprecations

### 1.3 Compliance API — 새 프로젝트 경험 지원(베타)

> 원문 요지: 프로젝트 엔드포인트가 새 프로젝트를 `is_coordinated: true`와 `chan_` 접두사 ID로 반환하고, 원격 세션 엔드포인트가 그 세션을 반환. 원격 세션 목록에 `project_ids[]` 필터 추가.

- Compliance API가 Claude Enterprise 조직 베타로 **새 프로젝트 경험**을 다룹니다.
- 프로젝트 엔드포인트는 이 프로젝트들을 `is_coordinated`가 `true`이고 **ID가 `chan_`으로 시작하는** 형태로 반환합니다.
- 원격 세션(remote session) 엔드포인트는 이 프로젝트들의 세션을 반환합니다.
- 원격 세션 목록의 새 **`project_ids[]`** 필터는 지정한 프로젝트들의 세션만 반환하며, **그 프로젝트들의 ID만** 받습니다.
- 링크: https://platform.claude.com/docs/en/manage-claude/compliance-api · https://platform.claude.com/docs/en/manage-claude/compliance-content-data#the-new-projects-experience

### 1.4 Claude Opus 4.8의 fast 모드 제거

> 원문: "We've removed fast mode for Claude Opus 4.8. Requests to `claude-opus-4-8` with `speed: \"fast\"` now return an error. Claude Opus 4.8 itself remains available."

- **`claude-opus-4-8`에 `speed: "fast"`를 붙인 요청은 이제 오류**를 반환합니다.
- Claude Opus 4.8 모델 자체는 계속 제공됩니다. 이 모델을 그대로 쓰려면 해당 모델 요청에서 **`speed`를 제거**하면 됩니다.
- fast 모드를 계속 쓰려면 **Claude Opus 5.5로 이전하고 `speed: "fast"`를 유지**합니다.
- 링크: https://platform.claude.com/docs/en/build-with-claude/fast-mode · https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-4-8

### 1.5 Claude Managed Agents — `speed: "fast"` 에이전트 갱신 절차

> 원문 요지: Opus 4.8에 `speed: "fast"`를 설정한 에이전트는 각각 갱신해야 하며, 모델을 유지하려면 `speed`를 뺀 `model` 객체에 유지할 설정을 다시 담아 보낸다. 갱신은 새 에이전트 버전을 만든다.

- Claude Managed Agents에서 **Claude Opus 4.8에 `speed: "fast"`를 설정한 에이전트마다** 갱신해야 합니다(원문 "Update semantics" 절 참고).
- 그 모델을 유지하려면 `speed`를 **빼고**, 유지하려는 설정을 다시 담은 `model` 객체를 보냅니다. 갱신은 **새 에이전트 버전을 만듭니다**.
- 그 버전을 쓰려면 "When a model is retired" 절의 절차를 그대로 따릅니다.
- 링크: https://platform.claude.com/docs/en/managed-agents/agent-setup#update-semantics · https://platform.claude.com/docs/en/managed-agents/migration#when-a-model-is-retired

### 1.6 fast 모드 요청이 Opus 4.8로 폴백되는 경우

> 원문 요지: fast 모드 요청이 Claude Opus 4.8로 폴백될 수 있다면 그 모델의 폴백 항목을 확인하고, 서버 측 폴백과 SDK 미들웨어 각각에서 `speed`를 무엇으로 설정해야 하는지 확인한다.

- fast 모드 요청이 **Claude Opus 4.8로 폴백**될 수 있는 구성이라면, 그 모델의 폴백(fallback) 항목을 점검해야 합니다.
- "Fallback for fast mode requests" 절이 **서버 측 폴백**과 **SDK 미들웨어** 각각에서 `speed`를 무엇으로 설정해야 하는지 설명합니다.
- 링크: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#falling-back-from-fast-mode

---

## 2. 2026년 11월 13일 (1건)

### 2.1 Compliance API Activity Feed — 계정 소유 활동의 기록 범위 축소

> 원문 요지: Activity Feed가 구성원의 계정 소유 활동을 모든 구성원에 대해 기록하지 않고, 구성원의 이메일 주소가 **상위 조직이 검증한 도메인**에 있을 때만 기록한다.

- Compliance API **Activity Feed**가 구성원의 **계정에 속한 활동(activities that belong to an account)** 을 더 이상 모든 구성원에 대해 기록하지 않습니다.
- 기록하는 조건은 **그 구성원의 이메일 주소가 상위 조직(parent organization)이 검증한 도메인**에 있는 경우입니다.
- 대상 활동에는 **로그아웃(sign-outs), 계정 삭제(account deletions), 이메일 링크 또는 소셜 로그인으로 한 로그인(sign-ins)** 이 포함됩니다.
- 이 변경 **이전에 기록된 활동은 피드에 그대로 남고**, **SSO 로그인은 이전과 같이** 기록됩니다.
- 다른 도메인의 구성원에 대해서도 이 활동들을 기록하려면 **그 도메인을 검증**해야 합니다. 검증이 **SSO에 영향을 줄 수 있는지**는 원문 "Activities that belong to an account" 절에 정리되어 있습니다.
- 링크: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed

---

## 3. 함께 바뀐 과거 항목 문구·링크 (4건, 내용 변경 아님)

이번 조회에서 함께 확인된 변경으로, 새 기능이 아니라 **과거 릴리스 문구 정정과 링크 이동**입니다.

| 날짜 | 바뀐 내용 |
|---|---|
| 2026년 8월 27일 | personal key·service account key 설명 정정: "같은 권한" → **"그 계정의 권한"**, 만료 조건을 "조직에서 계정이 제거될 때" → **"조직을 떠나거나 서비스 계정이 보관(archive)될 때"**, 범위는 **워크스페이스 하나 또는 조직 전체**로 scoping, 링크를 `manage-claude/authentication` → **`manage-claude/api-keys`**(Key types)로 이동 |
| 2026년 8월 11일 | `anthropic-workspace-id` 헤더 설명에서 "Default Workspace" → **"default workspace"** (표기만) |
| 2026년 7월 8일 | API 키 만료 설명: 콘솔의 **API keys · Admin keys** 페이지를 각각 링크하고, `expires_at` 설명 링크를 List API Keys로, 안내 링크를 **`manage-claude/api-keys`**(Key expiration)로 이동 |
| 2024년 12월 4일 | API keys 페이지 링크가 `console.anthropic.com` → **`platform.claude.com`** 으로 이동 |

---

## 4. 실무 체크리스트

1. **모델 ID 교체**: 요청·배치·에이전트 설정에 `claude-sonnet-4-5-20250929`·`claude-sonnet-4-5`가 남아 있는지 검색하고 Claude Sonnet 5.5로 바꿉니다. (마이그레이션 가이드: sonnet-5-5)
2. **`speed: "fast"` 정리**: `claude-opus-4-8`에 fast를 쓰던 요청은 `speed` 제거(모델 유지) 또는 Opus 5.5 이전(모델 변경) 중 하나를 선택합니다.
3. **Managed Agents**: Opus 4.8 + fast 설정 에이전트를 갱신하고, 갱신이 새 버전을 만든다는 점을 배포 절차에 반영합니다.
4. **폴백 구성 점검**: fast 모드가 Opus 4.8로 폴백되는 경로가 있으면 서버 측 폴백·SDK 미들웨어의 `speed` 설정을 원문 기준으로 맞춥니다.
5. **Enterprise 분석**: 새 프로젝트 경험 사용량은 `GET /v1/organizations/analytics/projects`, 클래식은 기존 엔드포인트로 나뉘었으므로 대시보드 합산 방식을 확인합니다.
6. **규정 준수 수집**: Activity Feed에서 사라지는 계정 소유 활동이 있다면 도메인 검증 여부와 SSO 영향(원문 "Activities that belong to an account")을 확인합니다.

---

## 5. 원문 링크 모음

- 릴리즈 노트 본문: https://platform.claude.com/docs/en/release-notes/overview.md
- Analytics API: https://platform.claude.com/docs/en/manage-claude/analytics-api
- Sonnet 5.5 마이그레이션: https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45
- 모델 퇴역 일정: https://platform.claude.com/docs/en/about-claude/model-deprecations
- Compliance API: https://platform.claude.com/docs/en/manage-claude/compliance-api
- Compliance Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- fast 모드: https://platform.claude.com/docs/en/build-with-claude/fast-mode
- Opus 5.5 마이그레이션: https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-4-8
- Managed Agents 갱신 의미: https://platform.claude.com/docs/en/managed-agents/agent-setup#update-semantics
