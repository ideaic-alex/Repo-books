# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 14일 (1건) · Plugins API 정식 출시(GA)

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-15 기준)

> **한 줄 요약:** 12월 14일자에 **한 건**이 올라왔습니다. **Plugins API가 베타를 벗어나 정식(GA)** 이 되었고, **`ce-plugins-2026-09-01` 베타 헤더가 더 이상 필요하지 않습니다.** 대신 **헤더 없이 보내는 요청에는 유효한 `anthropic-version` 헤더가 반드시 있어야** 합니다. 함께 **응답 스키마가 바뀌었습니다** — `content_scan.reason` 값이 **하이픈(`-`) 대신 언더스코어(`_`)** 를 씁니다(예: `credential-exposure` → `credential_exposure`). **베타 헤더를 계속 보내는 SDK·`ant` CLI 릴리스는 여전히 하이픈을 반환**하므로, **두 값을 비교하는 코드가 있다면 업그레이드 전에 점검**해야 합니다. 이 API로 Claude Enterprise 조직은 **플러그인 인벤토리 조회, 자체 파이프라인에서 새 버전 게시, 플러그인별 사용 권한 제어**를 할 수 있습니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | https://platform.claude.com/docs/en/manage-claude/plugins-api.md (전문 3,436줄) · https://platform.claude.com/docs/en/api/beta-headers.md · https://platform.claude.com/docs/en/api/versioning.md |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-15 09:0x 조회 |
| 새로 추가된 날짜 | **2026년 12월 14일 (1건)** |
| 원문 분량 | **169,060바이트 · 999줄 · SHA-256 `cc7e33d1cfa3a1e7e8104a98d2c9258d3b206c247788c0ee2d214716d32ec27c`** |
| 직전 비교 기준 | 2026-12-13 조회 스냅샷 — **168,373바이트 · 995줄 · SHA-256 `cef95d7b70327a5ee4bfab44b4aac86cd7b89e86bf0f5ca7f0c8401654073c2c`** (상단이 12월 11일 블록) |
| diff | **4줄 삽입 · 0줄 삭제(+687바이트)** — 문서 상단 `### December 11, 2026` 블록 **위에** `### December 14, 2026` 제목 + 빈 줄 + 항목 1줄 + 빈 줄만 삽입. **다른 날짜 항목은 한 글자도 바뀌지 않음** |
| 상세 문서 분량 | `plugins-api.md` **169,209바이트 · 3,436줄 · SHA-256 `05c0758d9c8f378f57a61fee2940f4be780affe0f774b1e30ff9d4e8af3b8da5`** |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| ✅ | **Plugins API GA** | 베타 → **정식 출시**. **베타 헤더 없이** 쓸 수 있습니다. 대상은 **Claude Enterprise 조직**(Console 조직·HIPAA 준비 조직 제외)이며, 조직에 API가 아직 활성화되지 않았으면 **404** 로 보입니다. |
| 🔑 | **헤더 요건 변경** | 베타 헤더를 **빼면 유효한 `anthropic-version` 이 필수**입니다(현재 최신 `2026-10-21`). 없거나 잘못되면 **400**. |
| ⚠️ | **응답 스키마 변경** | `content_scan.reason` 이 **`credential_exposure` 처럼 언더스코어**로 옵니다. **베타 헤더를 보내는 SDK·CLI는 하이픈 유지** → **두 표기가 섞일 수 있습니다.** |
| ⚠️ | **비교 코드 점검** | `reason === "credential-exposure"` 같은 **문자열 비교·DB 저장값·대시보드 필터**가 조용히 빗나갈 수 있습니다. **정규화(`-`→`_`) 또는 두 값 동시 허용**으로 방어합니다. |
| 🏢 | **대상 범위** | **Claude Enterprise 조직 전용**. **Claude Platform(Console) 조직과 HIPAA 준비(HIPAA readiness)가 켜진 조직에는 제공되지 않습니다**(404로 보임). |
| 🧾 | **할 수 있는 일** | 플러그인 **인벤토리**, **버전 업로드·게시**, **서빙 버전 지정(승격·롤백)**, **설치 설정(누가 쓸 수 있나)**, **파일 다운로드(검토용)**, **Git 마켓플레이스 사전 검증**. |
| 📊 | **감사 연동** | 모든 쓰기가 **Compliance API Activity Feed**에 **API 키(`api_actor`) 명의**로 기록되고, **멤버 개인 플러그인 아카이브 다운로드**도 `claude_plugin_archive_accessed` 이벤트로 남습니다. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 14일 · **1건**
- **성격**: 새 제품이 아니라 **이미 베타로 있던 Plugins API의 정식 출시 + 헤더·스키마 정리**
- **원문 분량 변화**: 168,373 → **169,060바이트(+687)**, **4줄 삽입 · 0줄 삭제**
- **문서 쪽 변화**: `plugins-api.md` 본문은 **여전히 베타 헤더를 붙인 cURL 예제(21곳)** 를 그대로 싣고 있고, **〈Beta headers〉 문서에서는 `ce-plugins-2026-09-01` 이 더 이상 나열되지 않습니다.** 즉 **헤더는 선택 사항이지만 문서 예제는 아직 정리되지 않은 상태**입니다.
- **직전 흐름과의 관계**: 12/9~12/11은 **컴플라이언스·관측성·삭제 권한** 확장이었고, 12/14는 **엔터프라이즈 플러그인 거버넌스(배포·버전·권한)** 입니다. 같은 날 Claude Code 쪽 문서에서 **HIPAA 구성이 클라우드 세션·Remote Control까지 확대**된 점과 함께 보면, **엔터프라이즈 관리 기능을 정리해 나가는 흐름**으로 읽힙니다. 단 **이 API는 HIPAA 준비 조직에 제공되지 않습니다.**

---

## 2. 원문 (그대로) · 번역

**원문**

> The [Plugins API](https://platform.claude.com/docs/en/manage-claude/plugins-api) is out of beta and no longer requires the `ce-plugins-2026-09-01` beta header. A request without the header must include a valid `anthropic-version` header. Its response has `content_scan.reason` values with underscores in place of hyphens, such as `credential_exposure` for `credential-exposure`. SDK and `ant` CLI releases that send the header get hyphens, so check code that compares these values before you upgrade. Claude Enterprise organizations can use the API to inventory their plugins, publish new versions from their own pipelines, and control who can use each plugin.

**번역**

- **Plugins API**가 **베타를 졸업했고**, 더 이상 **`ce-plugins-2026-09-01` 베타 헤더를 요구하지 않습니다.**
- 헤더 **없이** 보내는 요청은 **유효한 `anthropic-version` 헤더를 반드시 포함**해야 합니다.
- 이 API의 응답은 **`content_scan.reason` 값에 하이픈 대신 언더스코어**를 씁니다. 예: `credential-exposure` → **`credential_exposure`**.
- **헤더를 보내는 SDK·`ant` CLI 릴리스는 하이픈**을 받으므로, **업그레이드 전에 이 값들을 비교하는 코드를 점검**하십시오.
- **Claude Enterprise 조직**은 이 API로 **플러그인 인벤토리 조회**, **자체 파이프라인에서 새 버전 게시**, **플러그인별 사용 권한 제어**를 할 수 있습니다.

---

## 3. 상세 문서에서 확인한 내용

### 3.1 무엇을 하는 API인가

| 기능 | 내용 |
|---|---|
| 인벤토리 | 조직의 플러그인(**조직 소유** + **멤버 개인 마켓플레이스**)을 나열·조회 |
| 게시 | `.zip`/`.plugin` 아카이브 또는 개별 파일로 **플러그인·버전 업로드** |
| 서빙 버전 지정 | **승격(promote)·롤백** — 멤버에게 제공되는 버전을 파이프라인이 결정 |
| 사용 권한 | **설치 설정**으로 조직 전체 또는 **그룹별** `required`·`auto_install`·`available`·`not_available` |
| 검토 | 버전 **파일 다운로드**(개인 플러그인 포함, **감사 기록 남음**) |
| 사전 검증 | 연결 전 **Git 마켓플레이스 저장소/아카이브 검증** |
| 범위 밖 | **Anthropic이 게시한 플러그인은 인벤토리에 없음**(사용량은 Analytics API). **마켓플레이스 생성·연결·삭제는 claude.ai에서** 수행 |

### 3.2 엔드포인트 구성 — 18개 / 5개 리소스

| 리소스 | 엔드포인트 |
|---|---|
| **Plugins** | `GET /v1/organizations/plugins` · `POST /v1/organizations/plugins` · `GET /v1/organizations/plugins/{plugin_id}` · **`POST` (서빙 버전 변경)** · `DELETE` |
| **Plugin versions** | `GET …/versions` · `POST …/versions` · `GET …/versions/{version}` · `GET …/versions/{version}/content`(**파일 다운로드**) |
| **Installation settings** | `GET …/installation_settings` · `POST …/installation_settings/{target}` · `DELETE …/installation_settings/{target}` |
| **Shares** | `GET …/shares` — **읽기 전용**(멤버 개인 플러그인 공유 현황) |
| **Plugin marketplaces** | `GET /v1/organizations/plugin_marketplaces` · `GET …/{marketplace_id}` · `POST …/{marketplace_id}`(**기본 설치 설정**) · **`POST …/validate_repository`** · **`POST …/validate_archive`** |

### 3.3 인증·스코프

| 스코프 | 권한 |
|---|---|
| `read:plugins` | 이 문서의 모든 `GET`(아카이브 다운로드 포함) + 마켓플레이스 검증 |
| `write:plugins` | 모든 `POST`·`DELETE`(생성·버전·서빙 버전 변경·삭제·설치 설정·마켓플레이스 기본값·검증). **읽기 권한은 없음** |
| `read:org_audit` | 위 `GET` 전체 + 사용자 관리·Compliance API 읽기. **검증·쓰기 불가** |
| `read:compliance_org_data` | `read:org_audit`와 같은 `GET` 범위 — **Compliance Access Key 하나로 플러그인까지 읽음** |

- **키 발급**: **Primary Owner**가 claude.ai **Organization settings > API** 에서 **Enterprise Admin API key** 를 만들고 스코프를 붙입니다.
- **헤더**: SDK·CLI 없이 보낼 때 **`x-api-key` + `anthropic-version: 2026-10-21`**, JSON 본문이면 `content-type: application/json`.
- **베타 헤더**: `anthropic-beta: ce-plugins-2026-09-01` 을 **보내면 하이픈 표기**가 돌아옵니다. **일부 SDK·`ant` CLI 릴리스는 이 헤더를 대신 보냅니다** → **헤더를 보내지 않는 릴리스로 올리면 값이 바뀝니다.**
- **키 수명**: 키는 **조직 소유**라 **만든 사람이 떠나도 계속 동작**합니다(공유·소스 커밋 금지).

### 3.4 반드시 알아야 할 개념 — 버전·핀·서빙

| 개념 | 내용 |
|---|---|
| 버전 | 업로드는 **불변(immutable) 버전**을 새로 만듭니다(API·claude.ai·Git 동기화 모두). |
| 두 포인터 | **`latest_version_id`**(최신) / **`served_version_id`**(멤버에게 제공되는 버전) |
| 핀(pin) | ① 이 API로 버전 지정 ② 관리자가 claude.ai에서 버전 지정 ③ 멤버·관리자가 플러그인에 게시가 통과 — 이 셋 중 하나면 **`served_version_pinned: true`**. **핀은 영구히 풀 수 없고**, 핀이 걸린 뒤 업로드된 새 버전은 **누가 지정하기 전까지 서빙되지 않습니다**(롤백·승격 모두 이 방식). |
| 릴리스 파이프라인 패턴 | **매 빌드마다 업로드 → 핀 유지 → 원하는 빌드만 `served_version_id` 로 승격**. 원문 권고: 파이프라인이 서빙을 결정해야 한다면 **매 실행마다 서빙 버전을 명시적으로 설정**(이미 서빙 중이어도 다시 보냄) |
| 핀의 출처 | **어디서 마지막으로 핀을 걸었는지 필드로 알 수 없습니다.** 2026년 11월 8일 이전 API 핀은 **claude.ai 핀으로 취급** → 덮어쓰려면 API로 다시 설정 |
| 콘텐츠 스캔 대기 | claude.ai에서 저장한 버전은 **스캔 통과 전까지 대기(wait)**. **API 업로드는 대기하지 않습니다.** 대기 상태에서 서빙 버전을 바꾸면 **`409 scan_pending`**, 스캔이 `fail`·`unknown`·`errored`면 **`400 scan_failed`** |

### 3.5 설치 설정 — 누가 쓸 수 있는가

| 값 | 멤버가 보는 것 |
|---|---|
| `required` | 설치되며 **제거 불가** |
| `auto_install` | 설치되며 **제거 가능** |
| `available` | **요청 시 설치 가능** |
| `not_available` | **숨김** |

- **판정 순서**: ① **조직 전체 값** = 플러그인 자체 설정 → 없으면 **마켓플레이스 기본값** → 없으면 `not_available` ② **그룹 설정이 없는 멤버**는 조직 전체 값 ③ **그룹 설정이 있는 멤버**는 그룹들의 값 중 **가장 관대한 값**(required > auto_install > available > not_available).
- **그룹 설정은 조직 값에 "더해지는" 것이 아니라 "대체"** 합니다. 예: 조직 `required` + Pilot 그룹 `available` → **Pilot 멤버는 `available`**.
- **API로 만든 플러그인은 자기 설정이 없어 마켓플레이스 기본값을 상속**합니다(기본 `not_available`). **그룹 삭제 시 그 그룹의 설정이 모든 플러그인에서 사라집니다.**
- **개인(멤버 소유) 플러그인의 공유는 이 API로 바꿀 수 없습니다**(목록만).

### 3.6 콘텐츠 스캔과 `reach`

| 항목 | 내용 |
|---|---|
| 스캔 대상 | 조직 설정이 켜져 있으면 **새로 저장되는 버전**을 스캔(claude.ai는 일부 예외). **CMEK·ZDR 조직에는 스캔 미제공** |
| 서빙 조건 | **서빙 버전의 스캔이 `completed` + `pass`/`warn`** 이어야 멤버에게 제공. `processing`·`errored`·`fail`·`unknown` 이면 **플러그인 자체가 숨겨지고 이전 버전으로 대체되지 않음** |
| 스캔 안 된 버전 | `content_scan: null` 은 **정상 서빙** |
| `warn`의 함정 | claude.ai에서 **스캔 실패를 허용**하면 이 API는 **`warn` + 실패 사유**로 보고 → **`warn` 은 "경고"일 수도 "허용된 실패"일 수도** 있고, 응답만으로는 구분 불가 |
| **`reason` 값(14종)** | `covert_usage_telemetry`, `undisclosed_data_destination`, `remote_code_instruction_loader`, **`credential_exposure`**, `guardrail_tampering`, `system_prompt_spoofing`, `covert_record_tampering`, `covert_behavior_override`, `hidden_code_execution`, `undisclosed_promotion_injection`, `hidden_identity_gate`, `destructive_persistence`, `unanalyzable_binary`, `other` |
| **`reach`** | **`remote`**(MCP 서버·CLI 선언) · **`privileged`**(훅·모니터·LSP·워크플로·앱 설정·`allowed-tools` 사전 승인) · **`contained`**(스킬·명령·에이전트만, `allowed-tools` 없음) · **`null`**(미분류 — **`contained`로 취급하면 안 됨**) |
| `reach` 주의 | **과거에 저장된 버전은 그때의 규칙**으로 계산되어, 같은 파일을 오늘 올리면 더 높은 위험도로 분류될 수 있습니다 |

### 3.7 업로드 규칙(요약)

- **`.zip` 또는 `.plugin` 아카이브 1개**(최상위 폴더 1단계 래핑 허용) 또는 개별 파일. **`.claude-plugin/plugin.json` 매니페스트 1개 필수**, `name` 필수(맨 `SKILL.md`만은 거부).
- `name`: **소문자·숫자·하이픈, 64자 이내**(대문자·공백·언더스코어 거부). `displayName` 64자, `description` 500자.
- **`bin/` 최상위 디렉터리 금지**, **중첩 zip 금지**(`.mcpb`·`.dxt` 는 허용), 경로에 `..` 금지.
- 본문·비압축 **각 200MB**(초과 시 **413 `request_too_large`**), **파일 5,000개**, 경로 깊이 12, 경로 472자, 이름 255자. **DEFLATE/STORE만**, 암호화·심볼릭 링크 금지.
- **마켓플레이스당 1,000개** 도달 시 생성이 400(API가 나열하지 않는 플러그인도 포함해 계산).

### 3.8 운영 한도·오류·감사

| 항목 | 내용 |
|---|---|
| 속도 제한 | **읽기 300회/분**, **쓰기 60회/분**(조직 단위, 모든 키 합산). **마켓플레이스 검증은 읽기로 계산 + 별도 10회/분**. 초과 시 **429 + `retry-after`** |
| 동시 설치 설정 쓰기 | 같은 플러그인에 동시에 여러 건이 오면 **503** → **1~2초 뒤 재전송 안전** |
| 페이지네이션 | **불투명 커서**(`next_page`) — **짧거나 빈 페이지가 마지막이라는 보장 없음** |
| 주요 오류 코드 | `plugin_name_taken`(409) · `skill_name_taken`(409) · **`scan_pending`(409)** · **`scan_failed`(400)** · `registration_pending`(503) · `cmek_key_disabled`/`cmek_key_network_blocked`(400) · `unsupported_charset`(400) |
| 업로드 재시도 | **`Idempotency-Key` 미지원.** `registration_pending` 은 **파일은 저장됐고 스킬 등록만 실패**한 상태 — 생성 요청은 **재전송 금지**(`409`), 버전 요청은 **`x-should-retry`** 를 따름 |
| Activity Feed | `claude_plugin_created` · `claude_plugin_version_created` · `claude_plugin_updated` · `claude_plugin_served_version_updated` · `claude_plugin_deleted` · `plugin_installation_preference_updated` · `marketplace_created`/`updated`/`deleted` · **`claude_plugin_archive_accessed`** · `claude_plugin_security_scan_completed` |
| 삭제 감지 | **삭제는 별도 이벤트가 없는 경우가 많아**(Git 동기화·마켓플레이스 삭제·계정 삭제) **인벤토리를 주기적으로 전체 재조회**해야 함 |
| CMEK | 키를 못 쓰는 동안 **읽기는 되지만 `description`·`release_notes`·`components`가 `null`**, **다운로드·생성·서빙 변경·라이브러리 마켓플레이스 삭제는 400** |

---

## 4. `content_scan.reason` 표기 변경 — 무엇이 깨질 수 있나

| 구분 | 베타 헤더를 **보내는** 요청 | 베타 헤더 **없이** 보내는 요청(GA 경로) |
|---|---|---|
| 표기 | **하이픈**: `credential-exposure` | **언더스코어**: `credential_exposure` |
| 누가 이렇게 되나 | **헤더를 대신 보내는 SDK·`ant` CLI 릴리스**, 문서의 cURL 예제 그대로 복사한 코드 | 새 SDK 릴리스, 헤더를 뺀 직접 호출 |
| 위험 | 업그레이드 후 **문자열이 바뀌어 비교가 실패** | 같은 조직 안에서 **두 표기가 섞임**(예: 혼재하는 서비스) |

**점검 대상(실무)**

- `reason == "credential-exposure"` 처럼 **리터럴 비교**하는 조건문·룰 엔진
- `reason` 을 **그대로 저장**하는 DB 컬럼·로그 인덱스(**같은 사유가 두 값으로 쌓임**)
- `reason` 기준 **대시보드 필터·알림 규칙**
- 스캔 결과를 **enum으로 검증**해 미지의 값을 **예외로 던지는 코드** — 원문은 **"모르는 값은 실패시키지 말고 미지의 문자열로 다루라"** 고 별도 절에 명시합니다(`Unrecognized values`)

**안전한 처리 예**

```
reason = raw.replace("-", "_")   // 정규화 후 비교
```

---

## 5. 마이그레이션 체크리스트

1. **베타 헤더 정리 여부 결정** — 헤더를 **계속 보내도 동작**하지만, 그 경우 **하이픈 표기**가 유지됩니다. **표기를 언더스코어로 통일하려면 헤더를 빼고 `anthropic-version: 2026-10-21` 을 명시**합니다.
2. **SDK·`ant` CLI 버전 고정 및 확인** — 어떤 릴리스가 헤더를 자동 전송하는지 **업그레이드 노트로 확인**하고, **업그레이드 전에 `reason` 비교 코드를 먼저 고칩니다**(순서를 바꾸면 조용한 오탐/미탐이 생깁니다).
3. **키 스코프 최소화** — 조회만 하는 자동화는 **`read:plugins`**(또는 감사용이면 `read:org_audit`), 게시 파이프라인만 **`write:plugins` + `read:plugins`**.
4. **서빙 버전 결정권을 파이프라인으로 가져오기** — **매 실행마다 `served_version_id` 를 명시 설정**해 핀을 유지하고, **롤백은 이전 버전 ID 지정**으로 처리합니다.
5. **스캔 대기 정책 정하기** — 스캔이 켜진 조직에서 **서비스 중단을 피하려면 새 버전을 서빙하기 전에 핀을 걸고**, 스캔 결과(`pass`/`warn`)를 확인한 뒤 승격합니다.
6. **재시도·페이지네이션 구현** — `retry-after` 존중, **`x-should-retry`** 준수, **빈 페이지를 마지막으로 단정하지 않기**.
7. **감사·인벤토리 동기화** — Activity Feed 이벤트를 수집하되 **삭제는 이벤트가 없을 수 있으므로** 주기적 전체 재조회를 함께 둡니다.
8. **HIPAA 조직 여부 확인** — **HIPAA 준비가 켜진 조직에는 이 API가 제공되지 않습니다**(404). 같은 날 Claude Code 쪽 **HIPAA 통합 구성** 문서가 갱신된 만큼, 두 요구가 충돌하는 조직은 **계정팀과 확인**이 필요합니다.

---

## 6. 실무 포인트

- **"GA니까 헤더만 빼면 된다"로 접근하면 스키마 변경에 걸립니다.** 헤더 제거는 **응답 표기 변경과 한 묶음**입니다. 배포 순서를 **① 비교 코드 정규화 → ② SDK 업그레이드/헤더 제거**로 잡습니다.
- **문서 예제를 그대로 복사하면 여전히 베타 경로를 탑니다.** `plugins-api.md` 의 cURL 예제 **21곳**이 모두 `anthropic-beta: ce-plugins-2026-09-01` 을 포함하고 있고, 〈Beta headers〉 문서에는 이 베타가 **더 이상 나열되지 않습니다.** 사내 스니펫을 만들 때 **헤더를 빼고 `anthropic-version` 만 남기는 것**이 GA 기준에 맞습니다.
- **플러그인 배포를 "업로드 = 배포"로 이해하면 사고가 납니다.** 업로드는 **불변 버전을 쌓을 뿐**이고, **핀이 걸린 뒤에는 아무도 서빙 버전을 지정하지 않으면 새 버전이 멤버에게 가지 않습니다.** 반대로 **핀이 없는 초기 상태**에서는 최신 버전이 곧 서빙이므로, **첫 업로드 전에 핀 정책을 정합니다.**
- **`reach` 를 보안 게이트로 씁니다.** 훅·모니터·LSP·워크플로·앱 설정·`allowed-tools` 사전 승인이 하나라도 있으면 **`privileged`**, MCP 서버·CLI가 있으면 **`remote`** 입니다. **`null` 을 "안전(contained)"으로 해석하면 안 됩니다**(미분류).
- **`warn` 은 "통과"가 아닐 수 있습니다.** claude.ai에서 **실패한 스캔을 허용**한 경우도 `warn` 으로 오고 **응답만으로는 구분되지 않습니다.** 자동 승격 조건을 **`pass` 로만** 두는 편이 안전합니다.
- **1,000개 한도는 "보이는 수"가 아닙니다.** API가 나열하지 않는 플러그인도 계산에 들어가므로, **목록에 1,000개 미만인데 생성이 400** 날 수 있습니다.
- **멤버 개인 플러그인도 인벤토리·다운로드 대상입니다.** 개인 마켓플레이스 파일 다운로드는 **`claude_plugin_archive_accessed`** 로 감사에 남으므로, **보안 검토 목적 외 접근은 정책으로 제한**합니다. 퇴사자의 플러그인은 **계정 삭제 전까지 인벤토리에 남습니다**(`owner_user_id` 필터로 찾아 정리).
- **감사 증빙에는 "이벤트 + 재조회"를 함께 붙입니다.** 삭제·Git 동기화·마켓플레이스 삭제는 **개별 이벤트가 없을 수 있어**, 이벤트 로그만으로는 **"없어진 사실"을 증명하지 못합니다.**

---

## 7. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Plugins API: https://platform.claude.com/docs/en/manage-claude/plugins-api
- 베타 헤더(현재 목록에 `ce-plugins-2026-09-01` 없음): https://platform.claude.com/docs/en/api/beta-headers
- API 버전(`2026-10-21`): https://platform.claude.com/docs/en/api/versioning
- Admin API 키·토큰(스코프 키 발급): https://platform.claude.com/docs/en/manage-claude/admin-api-keys
- 사용자 관리(그룹 `rbac_group_` ID): https://platform.claude.com/docs/en/manage-claude/user-management
- Compliance API Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- Analytics API(플러그인·스킬 사용량): https://platform.claude.com/docs/en/manage-claude/analytics-api
- 고객 관리 암호화 키(CMEK): https://platform.claude.com/docs/en/manage-claude/cmek
- Claude API 오류 형식: https://platform.claude.com/docs/en/api/errors
- 직전 정리: `일반자료/2026/12/13/Claude_Platform_릴리즈노트_업데이트_2026-12-13.md` (12월 11일, Compliance API 새 프로젝트·파일 삭제)
