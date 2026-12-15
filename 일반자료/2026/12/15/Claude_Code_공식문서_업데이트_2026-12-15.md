# Claude Code 공식문서 업데이트 — 2026-12-15 · 플러그인 마켓플레이스 정리 · HIPAA 통합 구성(클라우드 세션·예약 작업·Remote Control) 확대 · Communications kit 문서 이관

### 앤트로픽 〈Claude Code 공식문서 목차(llms.txt)〉 2026-12-15 감지 변경 한국어 정리

> **한 줄 요약:** 이번에는 **본문이 아니라 문서 목록의 설명·구성이 세 곳** 바뀌었습니다. ① **`Anthropic's marketplaces`** 문서의 성격이 "공식·커뮤니티 마켓플레이스 안내"에서 **"공식 마켓플레이스만 쓰고, 지원 종료(deprecated)된 마켓플레이스에서 옮겨 나가기"** 로 좁혀졌고, ② **`HIPAA-ready 조직용 Claude Code 설정`** 문서가 제목·설명에서 **`(local mode)` 한정을 떼고** **클라우드 세션·클라우드 예약 작업·Remote Control까지 포함한 "통합 HIPAA 구성(unified HIPAA configuration)"** 기준으로 바뀌었으며, ③ **`Adoption` 섹션의 `Communications kit` 문서가 목록에서 빠지면서** 전체 다국어 인덱스 페이지 수가 **`228 pages` → `227 pages`(11개 언어 전부)** 로 줄었습니다. 빠진 문서는 삭제가 아니라 **Claude 도움말 센터(support.claude.com)로 옮겨진 것**입니다. 즉 ①·②는 **엔터프라이즈 조직의 플러그인 배포·HIPAA 운영 방식이 바뀌는 흐름**, ③은 **문서 위치 변경**입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Code Docs — 전체 문서 목록(`llms.txt`) |
| 원문 URL | https://code.claude.com/docs/llms.txt |
| 함께 확인한 문서 | https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md · https://code.claude.com/docs/en/hipaa-setup.md · https://support.claude.com/en/articles/14555877-claude-code-communications-kit |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-15 09:0x 조회 (감지 2026-12-15 00:03 UTC) |
| 원문 분량 | **54,803바이트 · 453줄 · SHA-256 `384348ff0096aedee23186d798052f2f70032838f05e79f4050ab81e7ec10a0d`** |
| 직전 비교 기준 | 2026-12-13 스냅샷 — **55,050바이트 · 454줄 · SHA-256 `1bbcb8ba22604bc582011fbd48dd580957bef03a0a4935efeb783be0ae85f4f4`** |
| diff | **27줄 변경(삭제 14줄 · 추가 13줄), 순 −247바이트 · −1줄.** 내용 변경은 **3건**(설명 2건 교체, 항목 1건 삭제)과 **다국어 인덱스 페이지 수 11줄 교체** |
| 페이지 수 | 다국어 인덱스 **228 → 227 pages**(불어·독어·이탈리아어·일어·서어·한국어·중국어 간체·중국어 번체·러시아어·인도네시아어·브라질 포르투갈어 11개) |
| 영문 인덱스 항목 수 | **1건 감소**(`Communications kit`), 새로 **추가된 페이지는 없음** |
| 확인 문서 분량 | `anthropic-marketplaces.md` **8,978바이트** · `hipaa-setup.md` **34,809바이트** |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문의 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 포인트"** 로 구분해 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 대상 |
|---|---|---|
| **① 플러그인 마켓플레이스 정리** | 문서 설명이 **"공식·커뮤니티 마켓플레이스 안내"** → **"공식 마켓플레이스 사용 + 지원 종료된 마켓플레이스에서 이전"** 으로 바뀌었습니다. 본문에는 **`claude-community`(커뮤니티)와 `anthropics/claude-code`의 `claude-code-plugins`가 모두 지원 종료**로 적혀 있고, **`ralph-wiggum` → `ralph-loop` 개명**, **`claude-opus-4-5-migration` 은퇴**가 명시됩니다. | 플러그인을 쓰는 모든 사용자, 특히 **튜토리얼의 `/plugin marketplace add anthropics/claude-code`를 따라 하던 팀** |
| **② HIPAA 통합 구성** | 문서가 **`(local mode)` 한정**에서 **통합 HIPAA 구성 전체**로 확대되었습니다. 이 구성은 **채팅·Claude Code(로컬)·Cowork(로컬)·통합 Claude·Claude Code 클라우드 세션·클라우드 예약 작업·Remote Control** 을 포함하고, 적용 시 **기능 일부를 제한**합니다. 클라우드 기능은 **구성을 적용한 뒤 Owner가 켜야** BAA가 적용됩니다. | **Claude Enterprise + BAA 보유 조직의 IT·보안 관리자, Owner** |
| **③ Communications kit 이관** | 목록에서 빠진 문서는 **Claude 도움말 센터 기사**(`support.claude.com/en/articles/14555877-claude-code-communications-kit`)로 옮겨졌습니다. 페이지 수 **228 → 227**. | 사내 Claude Code 확산 공지 문안이 필요했던 관리자 |
| **④ 새 페이지 없음** | 이번 감지에는 **새 문서가 추가되지 않았습니다.** | — |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **커뮤니티 마켓플레이스(`claude-community`)로 플러그인을 쓰는 팀** | 플러그인이 **더 이상 로드되지 않을 수 있습니다.** ⓵ claude.ai 계정으로 로그인한다면 **claude.ai/plugins에서 같은 플러그인을 계정에 추가 → Claude Code 재시작(백그라운드 다운로드)** → `claude plugin list`로 `@synced` 확인 → `claude plugin disable <plugin>@claude-community`. ⓶ 그 외 로그인 방식이거나 claude.ai에 없으면 **공식 마켓플레이스나 제작자 마켓플레이스**에서 찾아 설치한 뒤 커뮤니티 사본을 끕니다. |
| **`/plugin marketplace add anthropics/claude-code` 를 안내하던 사내 문서** | 이 마켓플레이스는 **지원 종료**입니다. 설치 명령을 **`claude plugin install <plugin>@claude-plugins-official`** 로 바꾸고, 튜토리얼의 마켓플레이스 추가 단계는 건너뜁니다. |
| **`ralph-wiggum` 사용자** | 플러그인이 **`ralph-loop`** 로 개명되고 명령 접두사가 **`/ralph-loop:`** 로 바뀌었습니다. 명령이 안 보이면 **`claude plugin install ralph-loop@claude-plugins-official`**. |
| **`claude-opus-4-5-migration` 사용자** | **은퇴한 플러그인**입니다. **`claude plugin uninstall claude-opus-4-5-migration@claude-code-plugins`** 로 제거합니다. |
| **HIPAA 대상 조직의 IT 관리자** | 적용 **전에** 개발자 로컬 작업 **백업**(적용 후 30일 유휴 데이터가 영구 삭제될 수 있음), **연결 방식 점검**(Enterprise 계정 + Claude API 직접 연결만 대상), **Claude Code v2.1.285·Claude Desktop v2.19675.0 이상** 업데이트, **네트워크 허용 목록**, **관리 설정 배포**(`forceLoginMethod`·`forceLoginOrgUUID`·`allowedProviders`·`cleanupPeriodDays`)를 준비합니다. |
| **HIPAA 조직의 Owner** | 적용 후 **최소 1시간 기다린 뒤** **Cloud sessions → Remote Control → Scheduled tasks** 순으로 필요한 것만 켜고, **GitHub 통합·네트워크 이그레스**는 BAA 범위 밖이므로 정책에 맞게 다시 결정합니다. |
| **Claude Code 확산 공지 문안이 필요했던 관리자** | 문서가 **도움말 센터로 이동**했습니다. Slack·Teams·메일용 문안은 새 위치에서 받습니다(기사 설명: "Ready-to-send messages for Slack, Teams, and email — Enterprise admin enablement"). |

---

## 1. 이번 변경 개요

- **감지 방식**: 문서 목록(`llms.txt`) 해시 변화 감지 → 이전 스냅샷과 줄 단위 비교. **실제 본문 페이지 3곳을 다시 받아 확인**했습니다.
- **변경 성격**: **새 기능 추가 없음.** ① 플러그인 문서의 **범위 축소(공식 중심)**, ② HIPAA 문서의 **범위 확대(로컬 → 통합)**, ③ **문서 1건 이관**.
- **분량 변화**: 55,050 → **54,803바이트(−247)**, 454 → **453줄(−1)**. 삭제 14줄 · 추가 13줄.
- **구조 확인**: 변경 3건 모두 **한 줄짜리 목록 항목**의 제목·설명 수준이며, **영문 인덱스의 문서 목록 자체는 1건 감소**했습니다(추가 0건).

**diff 내역(전체)**

| 위치 | 변경 |
|---|---|
| `Use plugins` 섹션 · `Anthropic's marketplaces` | 설명 1줄 **교체** |
| `Security and data` 섹션 · `Set up Claude Code … HIPAA-ready organization` | 제목·설명 1줄 **교체**(제목에서 `(local mode)` 제거) |
| `Adoption` 섹션 · `Communications kit` | 항목 **1줄 삭제** (섹션에는 `Champion kit` 1건만 남음) |
| 문서 끝 · 다국어 인덱스 11종 | 페이지 수 **`228 pages` → `227 pages`** 11줄 교체 |

---

## 2. 변경 ① — `Anthropic's marketplaces`: "공식 마켓플레이스 + 지원 종료 마켓플레이스에서 이전"

**목록 설명 변경(원문 → 번역)**

| 구분 | 문구 |
|---|---|
| 이전 | *Anthropic's official and community plugin marketplaces for Claude Code: their names, repositories, how you add each, and where to browse their plugins.* |
| 이전(번역) | Claude Code의 **공식·커뮤니티** 플러그인 마켓플레이스: 이름, 저장소, 추가 방법, 플러그인을 둘러보는 곳. |
| 이후 | *Get Anthropic's official plugin marketplace for Claude Code, browse its plugins, and move off the deprecated marketplaces.* |
| 이후(번역) | Claude Code의 **공식** 플러그인 마켓플레이스를 받아, 플러그인을 둘러보고, **지원 종료된 마켓플레이스에서 옮겨 나갑니다.** |

**현재 페이지 본문에서 확인한 내용**

| 구분 | 내용 |
|---|---|
| 공식 마켓플레이스 | **`anthropics/claude-plugins-official`** 저장소의 카탈로그. 설치 시 **`/plugin install <plugin>@claude-plugins-official`** 처럼 `@` 뒤에 마켓플레이스 이름을 씁니다. |
| 자동 추가 | **대화형 터미널 세션을 처음 시작할 때** 공식 마켓플레이스가 자동 추가됩니다. 단, **관리 정책**이 막거나 **`CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL`** 이 설정되면 추가되지 않습니다. |
| 주제별 마켓플레이스 | 공식 외에 **`anthropics/skills`, `anthropics/knowledge-work-plugins`** 같은 주제별 마켓플레이스를 Anthropic이 운영하며, **`/plugin marketplace add <owner>/<repo>`** 로 추가합니다. |
| 카탈로그 구성 | 공식 마켓플레이스의 대부분은 **파트너·외부 제작자** 플러그인이고, Anthropic 자체 플러그인은 **`commit-commands`, `code-review`, `feature-dev`, 언어 서버 플러그인** 등 소수입니다. 카탈로그가 자주 바뀌어 **문서에 목록을 싣지 않습니다.** |
| 둘러보는 곳 | Claude Code의 **`/plugin` → Discover 탭**(검색 가능), 웹의 **Claude Marketplace**(`claude.com/marketplace/plugins`, 설치 수·**Anthropic verified** 표시), GitHub의 **`marketplace.json`**. |
| 디렉터리와 구분 | **claude.ai의 "디렉터리"는 마켓플레이스와 별개**입니다. 디렉터리에서 추가한 플러그인은 **계정 동기화**로 Claude Code에 도달합니다. |

**지원 종료(deprecated) 마켓플레이스 2종**

| 마켓플레이스 | 상태 | 옮기는 방법 |
|---|---|---|
| **`claude-community`** (`anthropics/claude-plugins-community`) | **지원 종료**. 여기서 설치한 플러그인은 **로드되지 않을 수 있음** | ① claude.ai 계정 로그인 사용자는 **claude.ai/plugins에 플러그인 추가 → Claude Code 재시작**(백그라운드 다운로드) → ② `claude plugin list`에서 **`<plugin>@synced`**(Synced from claude.ai) 확인 → ③ **`claude plugin disable <plugin>@claude-community`**. 프로젝트 범위로 설치했다면 프로젝트에서 **`--scope local`** 로 실행해 본인만 끕니다. ④ 다른 방식으로 로그인하거나 claude.ai에 없으면 **공식 마켓플레이스 또는 제작자 마켓플레이스**에서 찾아 설치한 뒤 ③을 실행 |
| **`claude-code-plugins`** (`anthropics/claude-code`) | **지원 종료(경고문)** | 새 설치는 **`claude plugin install <plugin>@claude-plugins-official`**. 튜토리얼의 **`/plugin marketplace add anthropics/claude-code`** 단계는 **건너뜁니다.** 기존 플러그인은 **`claude-plugins-official` 저장소에서 갱신**되므로, 아래 2건이 아니면 그대로 두어도 됩니다. |

| 특수 케이스 | 조치 |
|---|---|
| **`ralph-wiggum`** | 플러그인이 **`ralph-loop`** 로 개명, 명령은 **`/ralph-loop:`** 접두사. 명령이 안 보이면 **`claude plugin install ralph-loop@claude-plugins-official`** |
| **`claude-opus-4-5-migration`** | **은퇴**. **`claude plugin uninstall claude-opus-4-5-migration@claude-code-plugins`** |

> 서드파티 마켓플레이스는 **Anthropic이 검토하지 않습니다.** 추가 전에 **〈Plugin security and trust〉** 문서를 읽으라고 원문이 안내합니다. 마켓플레이스 이름은 그 저장소 `marketplace.json`의 **`name` 필드**이고, 추가하면 Claude Code가 이름을 출력합니다.

---

## 3. 변경 ② — HIPAA 문서: `(local mode)` 한정 제거 → **통합 HIPAA 구성** 기준

**목록 항목 변경(원문 → 번역)**

| 구분 | 문구 |
|---|---|
| 이전 제목 | *Set up Claude Code **(local mode)** for a HIPAA-ready organization* |
| 이후 제목 | *Set up Claude Code for a HIPAA-ready organization* |
| 이전 설명 | *Prepare **developers' computers** to run Claude Code (local mode) under the HIPAA configuration. Covers versions, network access, managed settings, and local data.* |
| 이후 설명 | *Prepare **computers and organization settings** to run Claude Code under the **unified HIPAA configuration**, with **cloud sessions, scheduled tasks, and Remote Control**.* |
| 이후 설명(번역) | **컴퓨터와 조직 설정**을 준비해, **클라우드 세션·예약 작업·Remote Control** 을 포함한 **통합 HIPAA 구성** 아래에서 Claude Code를 실행하도록 합니다. |

**3.1 통합 HIPAA 구성이란**

- **Claude Enterprise 플랜의 조직 설정**이며, **PHI(보호대상 건강정보)를 다루고 Anthropic과 BAA를 체결한 조직**이 대상입니다.
- 포함 범위: **채팅 · Claude Code(로컬 모드) · Cowork(로컬 모드) · 통합 Claude · Claude Code 클라우드 세션 · 클라우드에서 실행되는 예약 작업 · Remote Control**, 그리고 이들 제품의 **기능 일부 제한**.
- **구성을 적용하는 것만으로 클라우드 세션·클라우드 예약 작업·Remote Control이 켜지지 않습니다.** BAA가 이 세 가지를 덮으려면 **구성 적용 + Owner가 기능을 켜야** 합니다.
- **"(local mode)"의 정의**: 클라우드 세션이 아닌 로컬 세션으로, **터미널의 Claude Code · Claude Desktop의 Code 탭 · Claude Desktop의 Cowork** 입니다. **VS Code·JetBrains 확장은 (local mode)에 포함되지 않으며**, HIPAA 구성에서도 동작하지만 **BAA가 덮지 않습니다.**

**3.2 적용 전 준비(원문이 권고하는 순서)**

| 단계 | 내용 |
|---|---|
| **로컬 작업 백업** | 구성 적용 후 **30일(또는 조직·개발자가 정한 기간) 이상 유휴 데이터가 영구 삭제**될 수 있습니다. 대상은 **Code 탭 세션, Cowork(로컬) 작업, Claude Code 트랜스크립트·프롬프트 기록**이고, **앱을 다음에 열 때 몇 분 안에** 시작될 수 있습니다. 기존 (local mode) 구성에서 통합 구성으로 옮기는 경우에는 **로컬 작업이 삭제되지 않습니다.** |
| **연결 방식 점검** | HIPAA 구성은 **Claude Enterprise 계정으로 로그인하고 Claude Code가 Claude API에 직접 연결**된 세션에서만 적용됩니다. **Bedrock·Google Cloud Agent Platform·Microsoft Foundry·Claude Platform on AWS·Claude apps gateway·LLM 게이트웨이·커스텀 `ANTHROPIC_BASE_URL`·`ANTHROPIC_AUTH_TOKEN`/`apiKeyHelper`·Console API 키·페더레이션 자격증명** 세션은 대상이 아닙니다. 컴퓨터에서 **`claude` → `/status`** 로 `Login method`·`Organization`·`API provider`·`Anthropic base URL` 줄을 확인합니다. |
| **앱 버전** | **Claude Code v2.1.285 이상, Claude Desktop v2.19675.0 이상**. 구버전은 **서버가 요청을 거부**하며, Claude Code는 **API Error**(조직 정책의 최소 버전보다 낮다는 메시지), Claude Desktop은 **Update required** 대화상자를 표시합니다. |
| **네트워크 허용** | **443/HTTPS**로 호스트 단위 허용: `api.anthropic.com`(API·텔레메트리·**HIPAA 정책 조회**), `claude.ai`·`claude.com`·`platform.claude.com`(로그인·토큰 갱신), `sso.claude.com`(SSO 사용 시), `downloads.claude.ai`(네이티브 설치·업데이트), `mcp-proxy.anthropic.com`(claude.ai 커넥터). **TLS 검사 프록시**를 써도 위 호스트에 닿으면 대상입니다. 정책은 **시작 시, 그리고 사용 중 약 1시간마다** `api.anthropic.com`에서 가져옵니다. |
| **관리 설정 배포** | 권장 예시 4키 — `forceLoginMethod: "claudeai"`, `forceLoginOrgUUID: <조직 ID>`, `allowedProviders: ["anthropic"]`, `cleanupPeriodDays: 30`. ① **`forceLoginOrgUUID` 값을 배포 전에 반드시 확인**(불일치 시 **claude.ai 로그인 개발자 전원이 시작 단계에서 종료**), ② 이 키들을 설정하면 **`ANTHROPIC_API_KEY`·`ANTHROPIC_AUTH_TOKEN`·`apiKeyHelper` 세션도 거부**, ③ **`cleanupPeriodDays`는 HIPAA 구성이 제한하지 않으므로** 개발자가 자기 설정에서 늘릴 수 있는데, **관리 설정에 넣으면 개발자 값이 무시**됩니다. |
| **클라우드 세션용 설정** | 컴퓨터에 배포하는 관리 설정은 **클라우드 세션에 닿지 않습니다.** 클라우드 세션을 쓸 조직은 **Owner가 서버 관리 설정(server-managed settings)** 에 같은 키를 넣습니다. |
| **구버전 예외** | **v2.1.285 미만은 `allowedProviders`를 무시**해 클라우드·게이트웨이에서 시작될 수 있습니다. **v2.1.163~v2.1.284**는 **`requiredMinimumVersion: "2.1.285"`** 를 함께 넣어 막을 수 있고, **v2.1.163 미만은 이 키도 무시**하므로 업데이트가 필요합니다. |
| **Claude Desktop 로그인 제한** | Code 탭을 쓰면 **Claude Desktop 정책에도 `forceLoginOrgUUID`** 를 넣습니다. Claude Code 쪽에만 넣으면 **이미 API 키·Console 계정을 쓰는 개발자의 Code 탭 세션**이 그대로 살아남습니다. |

**3.3 적용 후 확인(관리 컴퓨터 1대에서)**

1. **재시작** — 사용 중인 세션은 **약 1시간 안에** 구성을 받지만, 재시작하면 즉시 받습니다.
2. **시작 알림** — `Per your organization's policy, some features are limited · /status for details`
3. **푸터** — 오른쪽에 **`HIPAA configured`** 태그(v2.1.286 이전은 `HIPAA`)
4. **`/status`** — Status 탭의 **`Organization configuration`** 줄에 `HIPAA`
5. **Claude Desktop** — 적용 시 **Code 탭이 꺼질 수 있으므로** Owner가 **Organization settings > Claude Code** 의 **Desktop 토글**을 켜야 합니다. 제목 표시줄에 **HIPAA configured** 라벨 확인.

`HIPAA`가 안 보이면 ① **계정·연결이 틀림**(`Organization` 줄 확인, `API provider`·`Anthropic base URL` 줄이 없어야 함) ② **정책 조회 차단**(`/status` 또는 `claude doctor`의 **`Organization policy`** 줄 확인 → `api.anthropic.com` 허용 후 재시작) ③ **아직 구성 미적용**(Primary Owner 확인) 순으로 점검합니다.

**3.4 어떤 구성이 적용됐는지 확인**

- Owner가 **Organization settings > Data and privacy** 의 **HIPAA configuration** 행 아래를 봅니다.
- **체크 표시가 있는 `Unified HIPAA configuration` 행(버튼 없음)** → 적용됨.
- **"…HIPAA configuration" 행 + Apply 버튼** → 미적용. **Primary Owner만 적용할 수 있고 되돌릴 수 없습니다.**
- **`Apply HIPAA configuration` 버튼만 있는 경우**는 **통합 구성이 아니며**, 눌러도 통합 구성이 적용되지 않습니다 → **Anthropic 계정팀 또는 지원**에 문의.

**3.5 적용이 바꾸는 것 / 클라우드 기능 켜기**

- 적용 시 **클라우드 세션·클라우드 예약 작업·Remote Control이 꺼질 수 있습니다.** 이미 켜져 있던 것은 유지될 수 있으므로 **세 가지를 모두 확인**합니다. 위치: **Cloud sessions·Remote Control → Organization settings > Claude Code**, **Scheduled tasks → Organization settings > Capabilities > Remote sessions**.
- **기본 제공 GitHub 통합은 꺼지고**, **네트워크 이그레스는 Owner가 약관에 동의한 기록이 있을 때만 유지**됩니다. 적용 전후에 시작된 세션·예약 실행은 **중지되지 않고 이전 네트워크 접근을 유지**할 수 있습니다.
- ⚠️ **Zero Data Retention(ZDR)을 쓰는 조직**은 통합 HIPAA 구성을 적용하면 **ZDR이 종료되며 되돌릴 수 없습니다.**
- **Owner 절차(요약)**: 적용 후 **최소 1시간 대기**(ZDR 조직은 Anthropic이 약 1시간 뒤 자동 해제, 그때까지 **Cloud features aren't available yet** 표시) → ① **Cloud sessions 켜기**(필요 시 **Remote Control**, 클라우드 세션이 전제) → ② **GitHub·네트워크 접근은 정책에 맞게 재결정**(둘 다 BAA 밖) → ③ GitHub 필요 시 **Connectors에서 다시 켜고 고지 수락** → ④ 세션이 push하려면 **Git providers에서 GitHub 조직 연결**(GitHub 조직 owner가 수행, Claude GitHub App 설치 필요) → ⑤ 필요 도메인은 **Owner가 정확한 이름으로 허용**(와일드카드·`.internal`/`.local` 은 건너뜀) → ⑥ **커스텀 역할에 권한 추가**(Remote Control은 클라우드 세션 권한 + **Claude Code remote control** 권한, 예약 작업은 별도 권한) → ⑦ **Scheduled tasks 토글 결정**(토글이 켜져 있으면 **Cloud sessions가 꺼져 있어도 개발자 예약 작업이 실행**되고, 꺼져 있던 동안 도래한 작업은 켠 뒤 **수 초~1시간 내 1회 실행**) → ⑧ **개발자에게 예약 작업 검토·정리 요청**(Owner가 대신 못 함, 본인 작업만 보임) → ⑨ **관리 설정에서 `disableRemoteControl` 제거** → ⑩ **개발자 재시작**.

**3.6 구성 적용 상태에서 개발자가 겪는 제한(터미널)**

| 증상 | 이유 |
|---|---|
| **WebFetch 사용 불가** | WebFetch 꺼짐(**웹 검색은 동작**) |
| `--cloud`·`/teleport`·**Remote Control** 거부 | 클라우드 세션·Remote Control 꺼짐(통합 구성 적용 후 Owner가 켤 수 있음) |
| `/feedback`·`/bug` 불가 | 피드백 제출 꺼짐 |
| **아티팩트 게시 불가** | 아티팩트 게시 꺼짐 |
| **MCP 도구가 컨텍스트에 미리 로드** | **MCP 도구 검색(tool search) 꺼짐** — `ENABLE_TOOL_SEARCH`나 관리 설정으로도 되돌릴 수 없음 |
| **`ANTHROPIC_API_KEY`를 읽는 MCP 서버·훅 인증 실패** | Claude Code가 시작하는 프로세스에서 **Anthropic 자격증명을 제거**하기 때문 |
| **다른 조직으로 `/login` 해도 제한 유지** | HIPAA 상태는 **재시작 전까지** 유지 |

- **자격증명 제거 범위**: `ANTHROPIC_API_KEY`·`ANTHROPIC_AUTH_TOKEN` 등 **Anthropic 접근 자격증명만** 제거합니다. **클라우드 사업자·GitHub 자격증명은 남아** push·외부 호출은 계속 동작하며, **그 데이터는 BAA가 덮지 않습니다.**

**3.7 로컬 세션 데이터 관리**

| 항목 | 내용 |
|---|---|
| 정리 주기 | 보존 정리는 **누군가 Claude Code를 시작할 때만** 실행되므로, 아무도 시작하지 않는 컴퓨터는 데이터가 남습니다. `cleanupPeriodDays` 기준. |
| Code 탭 | 트랜스크립트는 `~/.claude/projects/`, 앱 데이터는 macOS `~/Library/Application Support/Claude`, Windows `%APPDATA%\Claude`(Anthropic 설치본은 `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude` 도 확인). HIPAA 적용 시 **별표(starred) 세션까지 포함해** 유휴 기간 초과분을 **앱이 실행 중일 때만** 삭제합니다. |
| 즉시 삭제 | v2.1.288 이상 **`claude purge --all --yes`**, v2.1.126~v2.1.287 **`claude project purge --all --yes`**. `--yes` 없으면 계획을 보여주고 확인. **`paste-cache/` 등 일부 경로는 남습니다.** |
| 오프보딩 | **좌석·계정 제거로는 컴퓨터의 데이터가 지워지지 않고, `/logout`도 삭제하지 않습니다.** 완전 삭제는 **기기 관리 도구로 초기화**합니다. |

---

## 4. 변경 ③ — `Communications kit` 목록 제거(→ 도움말 센터로 이관)

| 항목 | 내용 |
|---|---|
| 삭제된 목록 줄 | *[Communications kit](https://code.claude.com/docs/en/communications-kit.md): Launch announcements, drip-campaign messages, and FAQ responses for rolling Claude Code out to your engineering organization.* |
| 현재 동작 | `code.claude.com/docs/en/communications-kit.md` 요청이 **`support.claude.com/en/articles/14555877-claude-code-communications-kit`로 리디렉션**됩니다(HTTP 200, HTML). 기사 제목 **"Claude Code communications kit"**, 설명 **"Ready-to-send messages for Slack, Teams, and email — Enterprise admin enablement"**, `dateModified` **2026-12-10**. |
| 페이지 수 영향 | 다국어 인덱스 **228 → 227 pages**. 영문 인덱스 **1건 감소**, **추가 0건** |
| 남은 Adoption 섹션 | **`Champion kit`** 1건 |

> 즉 **문서가 없어진 것이 아니라 Claude Code 문서 사이트에서 Claude 도움말 센터로 옮겨진 것**입니다. 사내 배포 공지 문안을 이 문서에서 가져오던 팀은 **링크를 도움말 센터 기사로 바꿉니다.**

---

## 5. 실무 포인트

- **"문서 목록만 바뀐 날"로 넘기지 않습니다.** ①·②는 **본문 페이지의 성격이 실제로 바뀐 경우**입니다. 목록 설명은 문서의 범위를 선언하므로, **설명이 바뀌면 본문도 함께 바뀐 것**으로 보고 해당 페이지만 다시 받아 확인하는 편이 안전합니다.
- **사내 온보딩 문서의 플러그인 설치 명령을 한 번에 정리합니다.** `/plugin marketplace add anthropics/claude-code` 가 남아 있으면 **지원 종료 마켓플레이스**를 계속 가리키게 됩니다. 표준 명령을 **`claude plugin install <plugin>@claude-plugins-official`** 로 고정하고, **`claude-community` 설치본 탐지**(`claude plugin list`에서 `@claude-community` 검색)를 정기 점검 항목에 넣습니다.
- **HIPAA 문서를 "로컬 모드 안내"로 읽던 사내 절차서를 갱신합니다.** 이제 이 문서는 **클라우드 세션·예약 작업·Remote Control** 을 포함하므로, ① **BAA가 덮는 범위**(로컬 모드 vs 클라우드) ② **적용 후 1시간 대기** ③ **ZDR 종료(되돌릴 수 없음)** ④ **GitHub·네트워크 이그레스는 BAA 밖** 이 네 가지가 절차서에 명시되어야 합니다.
- **`forceLoginOrgUUID` 는 배포 전 검증 항목 1번입니다.** 값이 틀리면 **개발자 전원이 Claude Code 시작 단계에서 종료**됩니다. 배포는 **소수 컴퓨터에서 `/status`로 확인한 뒤** 확대합니다.
- **구버전이 남아 있으면 정책이 무력화됩니다.** v2.1.285 미만은 `allowedProviders`를 무시하므로, **`requiredMinimumVersion: "2.1.285"`** 를 관리 설정에 함께 넣어 **최소 버전을 강제**하는 편이 안전합니다(v2.1.163 미만은 이 키도 무시 → 업데이트 필수).
- **재시작 전에는 제한이 풀리지 않습니다.** 다른 조직으로 `/login` 해도 HIPAA 상태가 유지되므로, **조직 전환 테스트는 재시작을 전제**로 계획합니다.
- **정리 주기는 "앱이 실행될 때"만 돕니다.** 30일 유휴 삭제를 기대했다면 **사용하지 않는 컴퓨터는 그대로 남는다**는 점을 감안해, **오프보딩은 기기 초기화**로 처리합니다.
- **공지 문안 링크 교체**: `code.claude.com/docs/en/communications-kit` → `support.claude.com/en/articles/14555877-claude-code-communications-kit`.

---

## 6. 원문 링크

- 문서 목록(변경 원본): https://code.claude.com/docs/llms.txt
- Anthropic's marketplaces: https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md
- 플러그인 설치·마켓플레이스 추가: https://code.claude.com/docs/en/plugins/install.md
- 플러그인 문제 해결: https://code.claude.com/docs/en/plugins/troubleshooting.md
- 플러그인 보안·신뢰: https://code.claude.com/docs/en/plugins/security.md
- 계정 동기화(동기 타이밍·이름 충돌): https://code.claude.com/docs/en/plugins/loading.md
- HIPAA-ready 조직용 Claude Code 설정: https://code.claude.com/docs/en/hipaa-setup.md
- HIPAA 설정 예시(`settings-hipaa.json`): https://github.com/anthropics/claude-code/tree/main/examples/settings
- 관리 설정: https://code.claude.com/docs/en/managed-settings.md · 서버 관리 설정: https://code.claude.com/docs/en/server-managed-settings.md
- 네트워크 구성: https://code.claude.com/docs/en/network-config.md
- Claude Code 데이터 디렉터리·정리: https://code.claude.com/docs/en/claude-directory.md
- Zero Data Retention: https://code.claude.com/docs/en/zero-data-retention.md
- Communications kit(도움말 센터): https://support.claude.com/en/articles/14555877-claude-code-communications-kit
- 직전 정리: `일반자료/2026/12/13/Claude_Code_공식문서_업데이트_2026-12-13.md` (체인지로그 2.1.346, 12/12~13)
