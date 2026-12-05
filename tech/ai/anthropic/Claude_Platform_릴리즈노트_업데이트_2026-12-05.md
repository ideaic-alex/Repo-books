# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 4일

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-05 기준)

> **한 줄 요약:** 12월 4일자에 **Inference hooks의 파일 검사(File checks)가 Claude Enterprise 조직 대상 베타로 출시**된 1건이 올라왔습니다. 구성원이 claude.ai에 **파일을 첨부하는 순간**(메시지를 보낼 때가 아니라) 파일의 메타데이터·민감도 레이블·구성원 ID·이메일·사용 앱·대화 ID를 담은 **파일 프레임(file frame)** 이 조직의 **AI 보안 서버**로 전송되고, 서버가 정한 시간 안에 **`allow`/`deny` 판정**을 돌려주면 그때 파일이 저장되거나 거부됩니다. 파일 바이트는 기본적으로 보내지 않으므로 **Microsoft Purview 민감도 레이블(MIP 레이블)만 보고 판단**할 수 있고, 원하면 **Send file content**를 켜서 최대 **64 MiB** 요청 안에서 내용까지 검사할 수 있습니다. 다만 이 검사는 **claude.ai의 채팅·프로젝트 업로드에만 적용되는 느슨한 경계**이며, Claude Code·Cowork·Files API·커넥터로 가져온 파일·앱이 텍스트로 읽어 보내는 평문/코드 파일은 대상이 아닙니다. "파일 검사는 데이터 유출 방지(DLP)의 하드 경계가 아니라 **실수 방지 장치**"라는 점이 원문의 핵심입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-05 조회 · 원문 159,569바이트 · SHA-256 `83802479fd827dcb2cff6e4a5fca4d4cb137ee7c934692878642e9d41042bad5` |
| 새로 추가된 날짜 | **2026년 12월 4일 (1건)** |
| 직전 비교 기준 | 2026년 12월 3일 (이전 스냅샷 상단, 159,271바이트 · SHA-256 `bf7d24b000e0cffce3cab5ab3daf51b7bdff57484fe3eea01c427b9f989a60e6`) |
| 이전 스냅샷 대비 diff | **추가 4줄 · 삭제 0줄** — 12월 3일 블록 위에 12월 4일 블록이 삽입되었고, 12월 3일 이하 본문은 그대로입니다(+298바이트). |
| 상세 문서 | https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks (File checks, beta) |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약 — 이번에 새로 생긴 것과 경계

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **File checks(beta)** — Claude Enterprise 조직 | 구성원이 claude.ai에 파일을 **첨부하는 시점**에 조직의 AI 보안 서버가 **저장 전에 허용/거부**를 판정합니다. 프롬프트 검사와 같은 **엔드포인트·서명 비밀·Failure handling**을 공유합니다. |
| 🆕 | **파일 프레임(file frame)** | 파일 **메타데이터와 민감도 레이블**, 구성원 **ID·이메일(있을 때)**, 사용한 **앱**, 앱이 보낸 **대화 ID**를 담습니다. 파일 전체는 **Send file content**를 켰을 때만 실립니다. |
| 🆕 | **MIP 레이블만으로 판정** | 바이트를 보내지 않고 **Microsoft Purview 민감도 레이블**(Word·Excel·PowerPoint·PDF)만 읽어 `found`/`unreadable`/`not_applicable`/`not_checked` 네 값으로 정책을 세울 수 있습니다. |
| ⚠️ | **검사 범위가 좁다** | claude.ai의 **채팅·프로젝트 업로드**만 대상입니다. **Claude Code·Cowork·클라우드 세션·Files API·Claude in Chrome·커넥터로 가져온 파일·Drive 동기화 텍스트·Slack/Teams/메일·회의 내용**은 검사되지 않거나 항상 검사되지 않습니다. |
| ⚠️ | **평문·코드 파일은 빠질 수 있다** | 앱이 직접 읽어 **텍스트로 보내는** 경우 파일 검사를 받지 않고 판정 전에 저장될 수도 있습니다. 이 텍스트는 **프롬프트 검사**만 볼 수 있으므로 **Check prompts and tool calls**를 끄면 안 됩니다. |
| ⚠️ | **우회 가능** | 원문은 "검사를 피하려는 구성원은 피할 수 있다"고 명시합니다. 레이블은 파일 안의 텍스트일 뿐이라 **편집·삭제가 가능**합니다. |
| 🔧 | **설정값** | **File verdict timeout** 1~10,000ms(기본 **10,000ms**), **Largest file size** 1~30MB(기본 **30MB**, 1MB=1,048,576바이트), **Send file content** 기본 **꺼짐**. |
| 🔒 | **HIPAA-ready Enterprise 등은 사용 불가** | 해당 플랜으로 옮기면 **파일 검사가 사라지고 설정 페이지에도 알림이 없습니다**. 파일 설정이 보이지 않는 조직 유형이 있습니다. |

---

## 1. 2026년 12월 4일 (1건)

### 1.1 Inference hooks 파일 검사(File checks) 베타 — Claude Enterprise

**원문 (그대로)**

> [File checks](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks) for Inference hooks are in beta for Claude Enterprise organizations. Your AI security server can allow or deny some files that members upload on claude.ai before they're stored.

**번역·정리**

- **Inference hooks의 파일 검사가 Claude Enterprise 조직 대상 베타**로 제공됩니다.
- 조직의 **AI 보안 서버**가 구성원이 **claude.ai에 업로드하는 일부 파일**을, **저장되기 전에** 허용(`allow`)하거나 거부(`deny`)할 수 있습니다.

#### 1.1.1 동작 순서 (원문 문서 기준)

**Check files**와 **Enforce verdicts**가 켜져 있고, **shadow mode가 아니며** 롤아웃 비율 안에 들면 업로드는 다음 순서를 거칩니다.

1. 구성원이 claude.ai에 파일을 첨부합니다.
2. 조직의 **크기 제한**을 넘는 파일은 Anthropic이 **거부**하고, 프레임을 보내지 않습니다.
3. Anthropic이 파일의 **민감도 레이블**을 읽습니다.
4. Anthropic이 **파일 프레임**을 조직의 AI 보안 서버로 보냅니다. 프레임에 **파일 전체**가 실리는 것은 **Send file content**가 켜져 있을 때뿐이며, **업로드는 대기**합니다.
5. 서버가 설정한 **File verdict timeout(ms)** 안에 **판정**을 돌려줍니다.
6. **`allow`** 면 파일이 정상 진행되고, **`deny`** 면 그 업로드가 거부되어 **Anthropic이 파일을 저장하지도, Claude에게 넘기지도 않습니다**.

서버가 응답하지 않으면 **Failure handling** 설정이 결과를 정합니다. 파일 검사는 프롬프트 검사와 **같은 엔드포인트·서명 비밀·Failure handling**을 쓰고, **Shadow mode·롤아웃 비율·Limit by role**도 함께 적용됩니다.

#### 1.1.2 검사 대상 (원문 문서 기준)

다음 업로드는 **Claude Desktop·모바일 앱을 포함해** 파일 검사 대상입니다(아래 "대상이 아닌 것" 제외).

- 구성원이 **채팅**(통합 Claude 경험의 채팅 포함)이나 **프로젝트**에 첨부한 파일. 단 앱이 직접 읽는 **평문·코드 파일은 예외**입니다.
- **커넥터에서 첨부**되어 파일로 저장되는 것(예: 이미지).
- 구성원이 저장하는 **프로젝트 문서**, 또는 구성원 계정으로 로그인된 상태에서 **Claude Code·Cowork**가 컴퓨터에서 작성한 프로젝트 문서.
- Claude가 코드를 실행하는 환경에서 **프로젝트로 저장**하는 파일(스프레드시트 등). 단 Claude가 그 환경에서 작성한 프로젝트 문서는 포함되지 않습니다.

이 목록에 없는 업로드는 **검사되지 않을 수 있습니다**. **제로 데이터 보존(ZDR)·고객 관리 키(CMK)** 는 파일 검사 동작을 바꾸지 않습니다.

#### 1.1.3 검사하지 않는 것 (원문 문서 기준) — 여기가 실무상 가장 중요합니다

파일 검사는 **claude.ai의 일부 업로드**만 덮는 **강한 경계가 아닙니다**.

- **채팅·프로젝트가 아닌 제품과 화면**: **Claude Code, Cowork, 클라우드 세션**(채팅이 클라우드 세션으로 이어지는 경우 포함), **새 버전의 프로젝트**, **Files API**, **Claude Tag**, **Claude in Chrome**.
- **큰 파일**: shadow mode이거나 롤아웃 비율 밖이면, 제한을 넘는 대상 파일도 거부되지 않고 서버에 프레임이 가지 않습니다.
- **구성원이 claude.ai에 업로드하지 않은 내용**: Claude가 **커넥터로 가져오거나 보내는 파일**, 연결된 컴퓨터에서 옮긴 파일, **Google Drive처럼 연결된 원본에서 동기화되는 텍스트**, **Slack·Microsoft Teams·Discord·메일의 파일**, 회의 내용.
- **앱이 텍스트로 보내는 파일**: 앱이 평문·코드 파일을 직접 읽어 **메시지와 함께 텍스트로 전송**하는 경우(통합 Claude 경험에서 흔함). 붙여넣은 텍스트와 음성 텍스트도 같습니다. 이 텍스트는 **파일 검사를 받지 않고 서버 응답 전에 저장될 수 있으며**, **프롬프트 검사만** 볼 수 있습니다. 긴 텍스트는 **일부만 또는 전혀** 보지 못할 수 있으므로 **Check prompts and tool calls**를 유지해야 합니다. 앱이 사본을 함께 업로드해도, 그 사본에 대한 deny가 텍스트 전송을 막지 못할 수 있습니다.

> 원문: "A member who sets out to get around the check can do so." — 검사를 우회하려는 구성원은 우회할 수 있습니다.

#### 1.1.4 설정 항목과 기본값 (원문 문서 기준)

| 설정 | 범위·기본값 | 메모 |
|---|---|---|
| **Check files** | 기본 **꺼짐** | 켜면 검사 대상 파일마다 프레임을 보내고 판정을 기다립니다. |
| **Send file content** | 기본 **꺼짐**, Check files가 켜져 있을 때만 켤 수 있음 | 파일 전체를 프레임에 싣습니다. 앱이 보여 주지 않는 부분도 포함될 수 있습니다. 서버가 **최대 64 MiB 요청 본문**을 받아야 합니다. |
| **File verdict timeout (ms)** | **1~10,000ms**, 기본 **10,000ms** | 프레임 전송을 포함한 **교환 전체**를 덮습니다. 더 느린 판정은 **도달 불가**로 처리됩니다. |
| **Largest file size (MB)** | 정수 **1~30**, 기본 **30** | 올릴 수는 없고 내릴 수만 있습니다. 제한 초과 대상 파일은 거부됩니다(위 "대상이 아닌 것" 경우 제외). **1MB = 1,048,576바이트**. |
| **Custom blocked prompt message** | 최대 **500자** | 거부 시 사용자가 보는 메시지 끝에 붙습니다(보통 연락처·예외 요청 경로). 최종 메시지는 서버의 `deny_reason`, 빈 줄, 이 텍스트 순서입니다. |

**끄면 함께 꺼지는 것**: Check files를 끄면 **Send file content도 꺼지고** 크기 제한이 적용되지 않습니다. 다시 켜면 **Send file content는 다시 직접 켜야** 합니다.

#### 1.1.5 MIP 레이블만으로 판정하기 (원문 문서 기준)

**Send file content**가 꺼져 있으면 프레임에 파일의 **바이트·텍스트가 들어가지 않습니다**. 그래서 보안팀은 **내용을 보지 않고 민감도 레이블로만** 결정할 수 있습니다. 규칙에서 각 파일 프레임의 **`file.sensitivity_labels.type`** 을 읽습니다.

| `type` 값 | 의미 | 규칙에서 고려할 점 |
|---|---|---|
| `found` | Anthropic이 레이블을 찾음. `labels`에 최대 **16개**가 나열됨 | 각 `label_id`를 차단 대상 레이블 GUID와 비교해 일치하면 deny. 파일은 **적용된 레이블 하나만** 이름에 담으므로 **하위 레이블도 모두 목록에 넣습니다**. 목록은 비거나 불완전할 수 있어 "일치 없음"이 "해당 레이블 없음"을 뜻하지는 않습니다. `labels`가 비면 **레이블 없는 파일용 정책**을 적용합니다. |
| `unreadable` | 레이블을 담을 수 있는 형식인데 읽지 못함 | deny로 정하면 **레이블 없는 옛 Office 파일, 암호·키가 필요한 암호화 신형 Office 파일·PDF**, 손상 파일까지 막힙니다. allow로 정하면 **사람이 파일을 암호화해 레이블 규칙을 통과**할 수 있습니다. |
| `not_applicable` | 이미지·텍스트처럼 **레이블을 읽지 않는 형식** | 레이블은 아무것도 알려 주지 않습니다. 압축 파일에 레이블 파일을 넣어 이 값을 만들 수도 있으므로, **프레임의 다른 필드와 내용**(보낸 경우)으로 판단합니다. |
| `not_checked` | 레이블을 읽지 않았거나 읽기가 끝나지 않음 | 베타 기간에 Anthropic이 레이블 읽기를 **일시 중지**하면 이 값이 나옵니다. deny로 정하면 **정상 파일이 막히는 때가 생기고**, allow로 정하면 **읽기가 건너뛰거나 실패할 때 레이블된 파일이 통과**합니다. 모르는 값은 `not_checked`로 취급합니다. |

> 원문 경고: **"레이블은 파일 안의 텍스트일 뿐"** 이라 편집 권한이 있는 사람은 바꾸거나 지울 수 있습니다. 그러므로 레이블 규칙은 **실수 방지**용이고, "레이블이 없으니 허용"하는 판단은 피해야 합니다. 규칙을 신뢰하기 전에 **조직이 레이블한 실제 파일로 테스트**합니다.

#### 1.1.6 켜기 전에 알아 둘 운영상 함정 (원문 문서 기준)

- **서버를 먼저 업데이트해야 합니다.** 파일 프레임을 모르는 서버는 **모르는 프레임 형식을 allow하도록 프로토콜이 되어 있어 모든 파일을 허용**합니다. Failure handling과 무관하게 전부 통과합니다(**Forward compatibility**).
- **파일만 처리하는 서버도 프롬프트에 답해야 합니다.** **Test connection**과 **서킷 브레이커**의 복구 확인은 **프롬프트만** 보냅니다. 답하지 못하면 브레이커가 계속 열려 있습니다.
- **파일만 위한 shadow mode는 없습니다.** shadow mode를 켜면 프롬프트·도구 호출 차단도 함께 멈춥니다. 프롬프트 차단을 유지하려면 파일 프레임마다 `allow`를 돌려주고 실제로 낼 판정을 로그로 남깁니다. 이때 **실패한 파일 프레임도 서킷 브레이커에 집계**되어, 브레이커가 열리면 프롬프트 검사까지 멈춥니다.
- **서킷 브레이커 공유**: 파일 검사 실패는 프롬프트·도구 호출 검사와 **같은 브레이커**에 집계됩니다. 서버가 **HTTP 413**을 내면 실패이며, Send file content를 켠 채 큰 업로드가 반복되면 브레이커가 열릴 수 있습니다. 서버가 받는 크기에 맞춰 **Largest file size를 낮춥니다**.
- **감사 기록**: 조직의 **Activity Feed**에 설정 변경·거부·브레이커 작동·판정 없이 진행된 요청이 기록됩니다. 파일 검사는 **거부된 파일**과 **판정을 못 받아 진행된 파일**에 같은 기록을 추가하며, 그 기록은 파일에 관한 것임을 밝히고 다른 파일 데이터는 담지 않습니다. **크기 때문에 거부된 파일**이나 판정 없이 거부된 파일은 기록이 추가되지 않습니다.
- **롤아웃·역할 제한**: 요청은 **대화 턴 단위로 한 번** 추첨되므로 한 대화가 턴마다 부분적으로 검사될 수 있습니다. **Limit by role**로 제외된 구성원은 파일 검사도 받지 않고 **크기 제한도 적용되지 않습니다**(제외는 조직이 만든 **사용자 정의 역할**만 가능).
- **플랜 변경 주의**: **HIPAA-ready Enterprise 플랜** 등 일부 조직 유형은 파일 설정을 쓸 수 없고, 그런 플랜으로 옮기면 **파일 검사가 사라지며 설정 페이지에 알림이 없습니다**.

---

## 2. 실무 체크리스트

1. **목적 정의**: 파일 검사를 **DLP의 하드 경계**로 기대하지 않습니다. 원문 기준으로 **claude.ai 채팅·프로젝트 업로드의 실수 방지**이며, Claude Code·Files API·커넥터·Drive 동기화·평문 코드 텍스트는 범위 밖입니다. 이 경계를 보안 정책 문서에 그대로 적어 두는 것이 안전합니다.
2. **프롬프트 검사 유지**: 앱이 텍스트로 보낸 평문·코드 파일은 **프롬프트 검사만** 볼 수 있습니다. **Check prompts and tool calls**를 끄지 않습니다.
3. **서버 선행 업데이트**: 모르는 프레임을 allow하는 기본 동작 때문에, **파일 프레임 처리 로직을 배포한 뒤에** Check files를 켭니다. 파일만 처리하는 서버라도 **프롬프트 판정**에 답하도록 만듭니다.
4. **판정 시간 예산**: File verdict timeout 기본값이 **10,000ms**입니다. 업로드 체감 지연을 줄이려면 **서버가 안정적으로 지킬 수 있는 가장 낮은 값**으로 내립니다(프롬프트는 기본 5,000ms로 별도).
5. **내용 전송 여부 결정**: 민감도 레이블·메타데이터만으로 정책이 서면 **Send file content를 끈 채** 운영합니다. 내용 검사가 필요하면 서버가 **64 MiB 요청 본문**을 받는지 확인하고, 아니면 **Largest file size를 그보다 낮게** 설정합니다.
6. **크기·암호화 파일 정책**: `unreadable`·`not_checked`에 대해 deny/allow 각각의 결과를 문서에 적습니다. deny는 암호화된 정상 파일을 막고, allow는 암호화로 레이블 규칙을 우회하게 합니다.
7. **활성화 검증 절차**: 규칙을 실제 레이블 파일로 테스트 → 감사용으로 shadow mode에서 판정 로그 확인(프롬프트 차단이 함께 풀리는 점 유의) → Enforce로 전환 → **약 1분 뒤** claude.ai 채팅에서 거부 대상 파일을 업로드해 **거부되는지** 확인. 이때 **평문·코드 파일은 쓰지 않습니다**(파일 검사를 받지 않을 수 있음).
8. **대상 확인 안내**: 구성원에게 "파일 **세부 정보가 첨부 시점에** 조직 서버로 간다"는 점을 알립니다. 메시지를 보낼 때가 아닙니다.
9. **감사 로그 연계**: Activity Feed의 파일 거부 기록에 **자체 시스템 기록과 조인할 수 있는 식별자**가 있으므로, SIEM 연계 규칙에 파일 거부 유형을 추가합니다.
10. **플랜 변경 감시**: HIPAA-ready Enterprise 등으로 전환하면 파일 검사가 **조용히 사라집니다**. 플랜 변경 절차에 이 항목을 체크리스트로 넣습니다.

---

## 3. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- File checks(beta) 상세: https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks
- Inference hooks 설정(모드·롤아웃·타임아웃·MIP 레이블): https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration
- 파일 프레임·요청 크기·민감도 레이블 스키마: https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint
- 규정 준수 Activity Feed: https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed
- 직전 정리: `tech/ai/anthropic/Claude_Platform_릴리즈노트_업데이트_2026-12-04.md` (Terraform provider 베타)
