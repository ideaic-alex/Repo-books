# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 8일

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-09 기준)

> **한 줄 요약:** 12월 8일자에 **세 가지**가 올라왔습니다. ① **Centralized Management가 베타를 종료(GA)** 해, 상위 조직(parent organization)이 등록되어 있고 그 안에 **Claude Enterprise 조직**이 있으면 **`admin.claude.com`에서 상위 조직 전체에 통하는 Admin API 키**를 만들 수 있습니다(단, **claude.ai·Claude Console에서 새로 만드는 키는 조직 1곳만** 커버하고, **기존 키의 접근 권한은 유지**). ② **한 조직으로 제한된 Compliance API 키가 Activity Feed를 더 읽을 수 있게** 되어, **로그인·로그아웃과 상위 조직 보안 설정 변경**까지 돌려받습니다(상위 조직 키의 반환 내용은 그대로, **`has_more`가 `false`가 될 때까지 계속 페이지를 넘겨야** 함). ③ **Claude Managed Agents의 workload authorization grants가 베타**로 출시되어, **에이전트가 자기 자신으로 OAuth 보호 MCP 서버를 호출**하고 **저장할 비밀값이 없어집니다**(사용하려면 **액세스 신청** 필요). 함께, **9월 28일 절에 Compliance API의 `system_actor` 항목 1건**이 추가되었습니다 — 레거시 메모리 경험에서의 **대량 이전 작업이 만든 메모리 활동**에 `system_actor`(`service`가 `memory-migration`)가 기록되고, **이미 기록된 활동은 다시 표시되지 않습니다**.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-09 조회 · 원문 161,801바이트 · SHA-256 `f6b3b5dd52c1bf0ce9914b2bf51010a9dac8405fc3a2ad27b9bca436bf6789fe` |
| 새로 추가된 날짜 | **2026년 12월 8일 (3건)** + 9월 28일 절 보강(1건) |
| 직전 비교 기준 | 2026년 12월 4일 (이전 스냅샷 상단, 159,569바이트 · SHA-256 `83802479fd827dcb2cff6e4a5fca4d4cb137ee7c934692878642e9d41042bad5`) |
| 이전 스냅샷 대비 diff | **추가 7줄 · 삭제 0줄(+2,232바이트)** — 12월 4일 블록 위에 **12월 8일 블록 6줄**(제목+빈 줄+3개 항목+빈 줄)이 삽입되고, **9월 28일 절 끝에 1줄**이 추가되었습니다. 기존 문장은 수정되지 않았습니다. |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약 — 누가 무엇을 얻고, 무엇을 조심해야 하나

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Centralized Management GA** — 상위 조직 + Claude Enterprise 조직 | **`admin.claude.com`에서 만든 Admin API 키가 상위 조직의 모든 조직에 통합니다**. 여러 사업부·계열 조직을 한 콘솔에서 관리하던 팀이 **조직마다 키를 만들 필요가 없어집니다**. |
| ⚠️ | **새 키의 범위는 1개 조직** | **claude.ai·Claude Console에서 새로 만드는 Admin API 키는 조직 1곳만** 커버합니다. 여러 조직을 다루려면 **`admin.claude.com`에서 만들어야** 합니다. **기존 키는 접근 권한을 그대로 유지**합니다. |
| 🆕 | **Compliance API Activity Feed 확장** | **한 조직으로 제한된 키**도 이제 **로그인·로그아웃과 상위 조직의 보안 설정 변경**을 읽습니다. **상위 조직용 키는 이전과 같은 활동**을 반환합니다(과거 데이터는 소급되지 않음). |
| ⚠️ | **페이지네이션 규칙** | 한 페이지가 **`limit`보다 적은 활동을 담을 수 있습니다**. **`has_more`가 `false`가 될 때까지 계속 넘겨야** 누락이 없습니다. \"받은 개수가 limit보다 적으니 끝\"으로 처리하던 수집기는 **활동을 놓칩니다**. |
| 🆕 | **workload authorization grants (beta)** — Managed Agents | 에이전트가 **자기 자신(agent identity)으로 OAuth 보호 MCP 서버를 호출**합니다. **저장·회전해야 할 클라이언트 비밀값이 없어집니다**. **액세스 신청 폼**을 먼저 내야 합니다. |
| ℹ️ | **`system_actor` (9월 28일 절에 추가)** | 레거시 메모리 경험에서의 **Anthropic 대량 이전**으로 생긴 메모리 활동은 **`user_actor`가 아니라 `system_actor`**(`service` = `memory-migration`)로 기록됩니다. **이미 기록된 활동은 다시 표시(relabel)되지 않습니다.** 감사 로그에서 **사용자 행위와 마이그레이션 행위를 구분**하는 규칙을 조정해야 합니다. |
| 🔒 | **적용 시점이 조직마다 다름** | Activity Feed 확장은 **상위 조직으로 점진적으로 도달**합니다. 같은 상위 조직 아래에서도 **조직별로 보이는 시점이 다를 수 있습니다**. |

---

## 1. 2026년 12월 8일 (3건)

### 1.1 Centralized Management 정식 출시(GA)

**원문 (그대로)**

> [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management) is out of beta. Once your parent organization is enrolled and includes a Claude Enterprise organization, you can create Admin API keys at admin.claude.com that work across all its organizations. New Admin API keys from claude.ai and the Claude Console cover one organization. Existing keys keep their access. See [Keys under Centralized Management](https://platform.claude.com/docs/en/manage-claude/admin-api-keys#keys-under-centralized-management).

**번역·정리**

- **Centralized Management가 베타를 종료**했습니다.
- **상위 조직(parent organization)이 등록되어 있고, 그 안에 Claude Enterprise 조직이 포함**되어 있으면, **`admin.claude.com`에서 상위 조직의 모든 조직에 통하는 Admin API 키**를 만들 수 있습니다.
- **claude.ai와 Claude Console에서 새로 만드는 Admin API 키는 조직 1곳만** 커버합니다.
- **기존 키는 접근 권한을 그대로 유지**합니다.

**정리: 키를 어디서 만드느냐가 범위를 정합니다**

| 키를 만든 곳 | 커버 범위 | 메모 |
|---|---|---|
| **`admin.claude.com`** | 상위 조직의 **모든 조직** | 상위 조직이 등록되어 있고 **Claude Enterprise 조직을 포함**해야 함 |
| **claude.ai / Claude Console (신규)** | **조직 1곳** | 이전에 여러 조직을 다루던 방식과 다르므로 자동화 스크립트의 키 교체 시 주의 |
| **기존 키** | **변경 없음** | 권한이 그대로 유지되므로 급히 교체할 필요는 없음 |

**실무 포인트**: 여러 조직을 순회하는 관리 스크립트·Terraform provider·사내 대시보드는 **어느 조직 범위의 키를 쓰는지**를 명시적으로 기록해 두어야 합니다. 신규 키를 **조직 1곳짜리**로 발급하고 여러 조직에 쓰면 **권한 오류**로 나타납니다.

### 1.2 Compliance API Activity Feed 확장 — 조직 단위 키

**원문 (그대로)**

> Compliance API keys restricted to one organization can read more of the [Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed). They return sign-ins, sign-outs, and changes to the parent organization's security settings. The change reaches parent organizations gradually. Keys for the parent organization return the same activities as before. A page can hold fewer than `limit` activities, so keep paging until `has_more` is `false`. See [Activities copied to each organization](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#activities-copied-to-each-organization).

**번역·정리**

- **한 조직으로 제한된 Compliance API 키**가 **Activity Feed를 더 많이 읽을 수 있습니다**.
- 그 키들은 **로그인(sign-ins)**, **로그아웃(sign-outs)**, **상위 조직의 보안 설정 변경**을 반환합니다.
- 이 변경은 **상위 조직으로 점진적으로 도달**합니다.
- **상위 조직용 키**는 **이전과 같은 활동**을 반환합니다.
- 한 페이지가 **`limit`보다 적은 활동을 담을 수 있으므로**, **`has_more`가 `false`가 될 때까지 계속 페이지를 넘깁니다**.

**실무 포인트**

| 상황 | 해야 할 일 |
|---|---|
| 조직별 Compliance 키로 감사를 수집 중 | **보안 설정 변경·로그인 이벤트 유형이 새로 들어오는지** 확인하고, SIEM 파서의 이벤트 유형 목록을 갱신합니다. |
| 수집 종료 조건이 `받은 개수 < limit` | **`has_more`가 `false`인지로 종료 조건을 바꿉니다.** 그대로 두면 **활동이 조용히 누락**됩니다. |
| 여러 조직을 모아 보는 상위 조직 키 | 반환 내용은 **이전과 같습니다**. 중복 수집을 피하려면 **상위 조직 키와 조직별 키 중 하나만** 쓰도록 정합니다. |
| 도입 시점 | 상위 조직으로 **점진 적용**이므로, 조직마다 **적용 여부가 다를 수 있습니다**. 처음 며칠은 **조직별 수집량 차이**를 정상 범위로 봅니다. |

### 1.3 workload authorization grants 베타 — Claude Managed Agents

**원문 (그대로)**

> We've launched [workload authorization grants](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants) in beta for Claude Managed Agents on the Claude API, as part of agent identity. An agent can call an OAuth-protected MCP server as itself, with no secret for you to store. To use them, [request access](https://claude.com/form/workload-authorization-grants).

**번역·정리**

- **Claude API의 Claude Managed Agents**를 위한 **workload authorization grants**가 **베타**로 출시되었습니다. **agent identity**의 일부입니다.
- **에이전트가 자기 자신으로** OAuth로 보호된 **MCP 서버를 호출**할 수 있고, **저장해야 할 비밀값이 없습니다**.
- 사용하려면 **액세스 신청**을 먼저 합니다(https://claude.com/form/workload-authorization-grants).

**실무 포인트**: 지금까지 OAuth 보호 MCP 서버를 에이전트에 붙이려면 **사용자 자격 증명이나 서비스 계정 비밀값을 별도로 보관·회전**해야 했습니다. 이 베타는 그 자리를 **에이전트 신원(agent identity)에 기반한 권한 부여**로 바꾸는 것입니다. 다만 **베타이고 신청이 필요**하므로, 운영 환경에 넣기 전에 **권한 범위·폐기(revocation) 방식**을 상세 문서에서 확인합니다.

---

## 2. 9월 28일 절에 추가된 항목 (1건) — `system_actor`

**원문 (그대로)**

> The [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api) Activity Feed now records a `system_actor` on memory activities from Anthropic's bulk migration off the [legacy memory experience](https://support.claude.com/en/articles/11817273). The actor's `service` is `memory-migration`. These memory activities used to have a `user_actor` for the user who owns the memory. The change did not relabel activities that were already recorded. See [Understand the Activity object](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#understand-the-activity-object).

**번역·정리**

- Compliance API **Activity Feed**가, Anthropic이 **레거시 메모리 경험**에서 벗어나기 위해 수행한 **대량 이전**으로 생긴 **메모리 활동**에 **`system_actor`** 를 기록합니다.
- 그 actor의 **`service`** 는 **`memory-migration`** 입니다.
- 이런 메모리 활동은 **이전에 그 메모리를 소유한 사용자의 `user_actor`** 를 가졌습니다.
- 이 변경은 **이미 기록된 활동을 다시 표시(relabel)하지 않았습니다**.

**실무 포인트**: 감사 로그에서 **\"누가 메모리를 읽고 썼나\"** 를 집계하던 규칙은 이제 **사용자 행위와 마이그레이션 행위를 구분**해야 합니다. 전환 기간에는 **같은 성격의 활동이 `user_actor`와 `system_actor`로 섞여** 나타날 수 있고, **과거 기록은 소급 변경되지 않으므로** 기간별로 해석이 달라집니다.

> 참고: 이 항목은 **12월 8일자 블록이 아니라 9월 28일 절 끝**에 추가되었습니다(이전 스냅샷에는 없던 1줄). 실제 변경 시점 표기가 과거 날짜로 되어 있으니, 릴리스 노트를 \"최신 날짜만\" 읽으면 놓치는 유형입니다.

---

## 3. 실무 체크리스트

1. **Admin API 키 발급 위치 정리**: 여러 조직을 다뤄야 하면 **`admin.claude.com`** 에서, 한 조직이면 **claude.ai·Console**에서 만듭니다. 기존 키는 **그대로 동작**하니 급히 교체하지 않아도 됩니다.
2. **키 범위 문서화**: 자동화·Terraform provider·사내 도구가 쓰는 키마다 **커버 조직 범위**를 표에 적습니다. 신규 키는 **1개 조직** 범위입니다.
3. **Compliance 수집기 점검**: 종료 조건을 **`has_more == false`** 로 바꿉니다. `limit` 미만 응답으로 끝내던 코드는 **누락**을 만듭니다.
4. **감사 이벤트 유형 갱신**: 조직별 키에서 **로그인·로그아웃·상위 조직 보안 설정 변경**이 새로 들어옵니다. SIEM 파서·대시보드의 유형 목록을 갱신합니다.
5. **적용 시점 차이 수용**: 확장은 상위 조직으로 **점진 적용**됩니다. 조직별 수집량 차이를 **장애로 오인하지 않도록** 알림 임계값을 조정합니다.
6. **`system_actor` 구분 규칙**: 메모리 활동 집계에서 **`service = memory-migration`** 을 별도 분류합니다. 과거 기록은 소급 변경되지 않습니다.
7. **Managed Agents 베타 검토**: OAuth 보호 MCP 서버를 붙일 계획이 있으면 **액세스 신청** 후, **권한 부여·폐기 절차**를 상세 문서로 확인합니다. 운영 반영 전 **비밀값 보관 경로가 사라지는지** 점검합니다.

---

## 4. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Centralized Management 시작하기: https://support.claude.com/en/articles/18232924-get-started-with-centralized-management
- Centralized Management 하의 키: https://platform.claude.com/docs/en/manage-claude/admin-api-keys#keys-under-centralized-management
- Compliance API Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- 조직별로 복사되는 활동: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#activities-copied-to-each-organization
- Activity 객체 이해: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#understand-the-activity-object
- workload authorization grants(beta): https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants
- 액세스 신청: https://claude.com/form/workload-authorization-grants
- 직전 정리: `tech/ai/anthropic/Claude_Platform_릴리즈노트_업데이트_2026-12-05.md` (12월 4일, File checks 베타)
