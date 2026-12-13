# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 11일 (1건)

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-13 기준)

> **한 줄 요약:** 12월 11일자에 **한 건**이 올라왔습니다. **Compliance API가 "새 프로젝트 경험(new projects experience)"의 프로젝트와 그 파일을 삭제할 수 있게** 되었고, **그 프로젝트를 지우면 원격 세션(remote sessions)까지 함께 지워져 그 세션에서 이어지던 채팅에 영향**이 갑니다. 그래서 원문은 **"반드시 필요한 것은 먼저 내보내라(Export what you must keep first)"** 고 경고합니다. 삭제는 **되돌릴 수 없고**, 삭제 후에도 **남는 콘텐츠**(일부 원격 세션·예약 작업·게시된 아티팩트·사용자 컴퓨터의 파일 등)가 있어 **"지웠으니 끝"으로 처리하면 감사·정리 업무에서 어긋납니다**.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | https://platform.claude.com/docs/en/manage-claude/compliance-content-data.md (본문에 링크된 삭제 절차·남는 콘텐츠) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-13 조회 |
| 새로 추가된 날짜 | **2026년 12월 11일 (1건)** |
| 원문 분량 | **168,373바이트 · 995줄 · SHA-256 `cef95d7b70327a5ee4bfab44b4aac86cd7b89e86bf0f5ca7f0c8401654073c2c`** |
| 직전 비교 기준 | 2026-12-11 조회 스냅샷 — 167,861바이트 · SHA-256 `0e831e627ae5ed6cce3d514855c4286ab2227842fc2dbcfc35f788ee778992f0` (상단이 12월 10일 블록) |
| diff | **4줄 삽입 · 0줄 삭제(+512바이트)** — 12월 10일 블록 위에 **`### December 11, 2026` 제목 + 빈 줄 + 항목 1줄 + 빈 줄**만 삽입. 다른 날짜 항목은 **변경 없음** |
| 상세 문서 분량 | `compliance-content-data.md` **43,581바이트 · SHA-256 `da32dcd70833fe04e0d9a97a6199f8416c0c0d71b900cdef6903188c98222133`** |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Compliance API의 새 프로젝트 삭제** | 새 프로젝트 경험의 **프로젝트와 그 파일**을 **Compliance API로 삭제**할 수 있습니다. 프로젝트 삭제는 **원격 세션·첨부·프로젝트용 메모리까지** 함께 지웁니다. |
| ⚠️ | **진행 중 채팅에 영향** | 프로젝트 삭제로 **원격 세션이 사라지면**, 그 세션에서 이어지던 **채팅이 새 메시지를 받지 못하거나 세션에만 있던 내용을 잃을 수 있습니다.** |
| ⚠️ | **먼저 내보내기** | 원문이 **"Export what you must keep first"** 라고 명시합니다. **세션 목록·첨부·소유자 채팅**을 **삭제 전에** 내보냅니다. 세션 목록은 **오래된 세션을 빠뜨릴 수 있는데 삭제는 그것까지 지웁니다.** |
| ⚠️ | **되돌릴 수 없음** | 성공한 삭제는 **복구 창이 없습니다.** 삭제 후 **API가 더 이상 그 항목을 반환하지 않고 저장된 콘텐츠가 지워집니다.** |
| ⚠️ | **그래도 일부는 남음** | **일부 원격 세션, 업그레이드 전 세션, 예약 작업, 게시된 아티팩트, 사용자 컴퓨터·self-hosted runner에 남은 파일, 사용자가 올린 원본 업로드, 일부 채팅**은 남을 수 있습니다. |
| 🔑 | **별도 스코프** | 삭제에는 **`delete:compliance_user_data`** 스코프가 필요하고, 이는 **읽기 스코프(`read:compliance_user_data`)와 따로** 발급됩니다. |
| ℹ️ | **클래식 프로젝트와 다름** | 클래식 프로젝트는 **채팅이 붙어 있으면 삭제가 409로 거부**되고, 사용자가 지운 클래식 프로젝트는 **`deleted_at`이 붙은 채 목록에 남습니다.** 새 프로젝트 경험은 **목록에서 사라집니다.** |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 11일 · **1건**
- **성격**: 기능 추가가 아니라 **관리·컴플라이언스 도구의 삭제 범위 확장**(기존 삭제 API가 **새 프로젝트 경험**까지 다룸)
- **원문 분량 변화**: 167,861 → **168,373바이트(+512)**, **4줄 삽입 · 0줄 삭제**
- **직전 흐름과의 관계**: 12/8~12/10은 **Admin API·태그·관측성 확장**이었고, 12/11은 **Compliance API의 삭제 권한**입니다. 12/9에 **컴플라이언스 키로 커넥터·활동 피드**를 읽게 한 흐름의 연장으로, **"읽기"에서 "삭제"로** 범위가 넓어진 항목입니다.

---

## 2. 원문 (그대로) · 번역

**원문**

> The [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api) can delete projects in the new projects experience and their files. Deleting such a project also deletes its remote sessions, which can affect chats that continue in them. Export what you must keep first. See [Delete a project or file in the new projects experience](https://platform.claude.com/docs/en/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

**번역**

- **Compliance API**가 **새 프로젝트 경험의 프로젝트**와 **그 파일**을 **삭제**할 수 있습니다.
- 그런 프로젝트를 삭제하면 **그 프로젝트의 원격 세션도 함께 삭제**되며, 이는 **그 세션에서 이어지던 채팅에 영향을 줄 수 있습니다.**
- **반드시 보관해야 하는 것은 먼저 내보내십시오.**
- 자세한 절차는 **〈새 프로젝트 경험에서 프로젝트 또는 파일 삭제〉** 문서를 보십시오.

---

## 3. 상세 문서에서 확인한 내용

### 3.1 무엇이 지워지나

| 호출 | 지워지는 것 |
|---|---|
| **Delete project** | **프로젝트 + 원격 세션 + 첨부(attachments) + Claude가 그 프로젝트를 위해 보관한 메모리**. **실행 중인 세션은 중지**됩니다. |
| **Delete file** | 프로젝트의 **첨부 파일 하나**(**현재 파일 ID** 기준). |

- 성공하면 **Compliance API가 더 이상 그 항목을 반환하지 않고**, 저장된 콘텐츠도 **지워집니다.**
- **새 프로젝트 경험**에서 프로젝트는 **하나의 이어지는 대화**이고, **과제마다 스레드**를 만듭니다. **ID가 `chan_`로 시작**하며, **`chats_count`는 원격 세션 수**(최대 5,000)입니다.
- **파일은 저장할 때마다 ID가 바뀌고 이전 ID는 404**가 됩니다. **404가 "파일이 없어졌다"는 뜻은 아니므로**, 삭제·조회 전에 **목록 API로 현재 ID를 다시 받아** 씁니다.

### 3.2 삭제 절차(문서 기준)

1. **보관할 것을 내보낸다**
   - **프로젝트의 세션**: 세션 목록이 **오래된 세션 일부를 빠뜨릴 수 있는데도, 삭제는 그것까지 지웁니다.**
   - **프로젝트의 첨부**.
   - **프로젝트 소유자의 채팅**: `user_ids[]`에 소유자 ID를 넣고 **`project_ids[]` 없이** 채팅 목록을 호출해 찾습니다.
2. **프로젝트를 삭제한다**(Delete project). 실패하면 응답별로: **403** 조직 설정이 삭제를 거부 / **409** 삭제를 막는 세션 / **타임아웃·429·5xx** 부분 삭제와 재시도.
3. **삭제를 확인한다**
   - **200이면 프로젝트는 사라진 것**입니다.
   - 마지막 호출이 200이 아니면 **Get project details**로 확인합니다.

| Get project details 결과 | 의미 |
|---|---|
| 프로젝트가 반환됨 | **아직 삭제되지 않음** |
| 404 (삭제 직전에 목록 호출이 그 프로젝트를 반환했던 경우) | **대개 사라진 것** |
| 403 또는 그 밖의 404 | **사라졌는지 알 수 없음** |

### 3.3 삭제가 영향을 주는 채팅

- **업그레이드된 클래식 프로젝트의 채팅**: 업그레이드가 소유자의 세션을 **새 프로젝트로 옮기므로**, 프로젝트 삭제가 **그 세션 일부를 지울 수 있습니다.** 세션이 지워진 채팅은 **남아 있고 메시지 조회도 되지만**, **새 메시지를 받지 못하고 세션에만 있던 내용을 잃을 수 있습니다.** 그 채팅 자체를 지우려면 **Delete chat**을 씁니다.

### 3.4 삭제 후에도 남는 것

| 남는 것 | 비고 |
|---|---|
| **일부 원격 세션** | 프로젝트 세션 중 일부는 남을 수 있음 |
| **업그레이드 전 세션** | 삭제 직전까지 API가 **새 프로젝트 아래에** 표시 |
| **예약 작업(scheduled tasks)** | 일부는 끝나고 **일부는 계속 실행**될 수 있음. 태스크 소유자가 claude.ai에서 지워야 함 |
| **게시된 아티팩트·로컬 파일** | 세션이 게시한 아티팩트, **사용자 컴퓨터·self-hosted runner에 남긴 파일** |
| **업로드 원본** | 사용자가 메시지에 첨부한 파일의 **프로젝트 사본**만 지워지고, **올린 원본**은 남을 수 있음 |
| **일부 채팅** | 3.3절 참고 |

### 3.5 부분 삭제와 재시도

- 세션이 많은 프로젝트는 **삭제에 여러 번 호출**이 필요할 수 있습니다. **503(오류 코드 없음)·429**는 **일부 세션이 이미 지워진 뒤** 올 수 있고, **그 세션들은 지워진 상태로 남습니다.**

| 결과 | 할 일 |
|---|---|
| **`x-should-retry: false`** 헤더 | **반복하지 않음** |
| 타임아웃·5xx | **백오프로 반복** |
| 429 | **`retry-after` 초 이상 기다린 뒤** 반복, 반복되면 백오프 |

- **409 Conflict**: 프로젝트에 **삭제를 막는 세션**이 있으면 **아무것도 지우지 않고** 거부합니다. 예: **소유자의 컴퓨터에 연결된 스레드의 세션**, 또는 **세션이 5,000개를 넘는** 프로젝트.

### 3.6 권한·스코프

- 삭제 엔드포인트 4종(채팅·파일·프로젝트 문서·프로젝트)은 모두 **`delete:compliance_user_data`** 스코프를 요구하며, 이 스코프는 **Compliance Access Key 발급 시 읽기 스코프와 별도로** 부여됩니다.
- 원문 경고: **"모든 성공한 삭제는 영구적이며 복구 기간이 없다."**

---

## 4. 실무 포인트

- **삭제를 자동화하기 전에 "내보내기"를 먼저 배치합니다.** 문서가 **세션 목록이 오래된 세션을 빠뜨릴 수 있다**고 명시하므로, **내보낸 목록에 없다고 지워지지 않는 것이 아닙니다.** 보존 의무가 있는 조직은 **삭제 호출 전에 세션·첨부·소유자 채팅을 한 번에 덤프**하는 단계를 파이프라인에 고정합니다.
- **"삭제 응답 200"만으로 정리 완료로 보고하지 않습니다.** 남는 콘텐츠(예약 작업·아티팩트·로컬 파일·업로드 원본)가 있어 **감사 관점의 "삭제 완료" 증빙**에는 **잔여 항목 점검 결과**를 함께 붙입니다.
- **채팅 사용자에게 미리 알립니다.** 프로젝트 삭제가 **세션에서 이어지던 채팅을 멈추게 할 수 있으므로**, 대량 삭제 전에 **해당 프로젝트 사용자에게 공지**하고 **필요한 대화는 내보내게** 합니다.
- **재시도 정책을 응답 헤더 기준으로 구현합니다.** `x-should-retry: false`면 **반복하지 않고**, 429는 **`retry-after` 존중**. 부분 삭제 후 재호출이 **이미 지워진 세션에 다시 걸리는 것**은 정상 동작입니다.
- **409를 "실패"가 아니라 "선행 조건"으로 읽습니다.** 컴퓨터에 연결된 세션이나 5,000 세션 초과 프로젝트는 **API로 지울 수 없으므로**, **사용자 측 작업(연결 해제·정리)** 이 먼저입니다.
- **키 권한을 최소화합니다.** `delete:compliance_user_data`는 **영구 삭제 권한**입니다. 읽기 전용 자동화와 **키를 분리**하고, 삭제는 **승인 절차를 거친 작업만** 실행하도록 구성합니다.
- **새 프로젝트 경험과 클래식 프로젝트를 코드에서 구분합니다.** ID 접두사(`chan_` / `claude_proj_`)가 아니라 **`is_coordinated` 필드**로 구분하라고 문서가 안내합니다. 클래식은 **채팅이 붙어 있으면 409**이고, 사용자가 지워도 **`deleted_at`으로 목록에 남습니다.**

---

## 5. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Compliance API 개요: https://platform.claude.com/docs/en/manage-claude/compliance-api
- 콘텐츠·데이터(프로젝트·첨부·삭제): https://platform.claude.com/docs/en/manage-claude/compliance-content-data
- 새 프로젝트 경험에서 프로젝트·파일 삭제: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience
- 새 프로젝트 경험 설명: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#the-new-projects-experience
- 삭제 후 남는 콘텐츠: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#content-the-delete-can-leave
- 부분 삭제와 재시도: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#partial-deletes-and-retries
- 삭제를 막는 세션: https://platform.claude.com/docs/en/manage-claude/compliance-content-data#sessions-that-block-the-delete
- 원격 세션·보존·삭제: https://platform.claude.com/docs/en/manage-claude/compliance-sessions#retention-and-deletion
- 삭제 API 레퍼런스: https://platform.claude.com/docs/en/api/compliance/apps/projects/delete · https://platform.claude.com/docs/en/api/compliance/apps/chats/files/delete
- Claude Projects(새 프로젝트 경험): https://code.claude.com/docs/en/claude-projects
- 직전 정리: `일반자료/2026/12/11/Claude_Platform_릴리즈노트_업데이트_2026-12-11.md` (12월 10일, 2건) · `일반자료/2026/12/10/Claude_Platform_릴리즈노트_업데이트_2026-12-10.md` (12월 9일, 10건)
