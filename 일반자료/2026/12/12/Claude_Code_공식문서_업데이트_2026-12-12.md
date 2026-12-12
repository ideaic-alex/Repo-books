# Claude Code 공식문서 업데이트 — 샌드박싱 문서 4부작 개편 · `/eval-builder` · 조직 샌드박싱 강제

### 앤트로픽 〈Bash sandboxing〉·〈/eval-builder〉·〈조직 샌드박스 정책〉·〈Best practices〉·〈Docs 목차〉 변경 한국어 정리 (2026-12-12 기준)

> **한 줄 요약:** 이번에는 **릴리스 노트가 아니라 문서 개편**입니다. ① Bash 샌드박스를 설명하던 **`sandboxing.md` 한 장이 4부작으로 쪼개졌습니다** — 개념·판단 기준(**overview**), 켜는 법과 경계 조정(**setup**), 기본값·권한 모드별 동작 표(**reference**), 오류 메시지별 해결(**troubleshooting**). ② `/code-review`가 **내 저장소의 과거 버그를 실제로 잡는지** 측정하고 `REVIEW.md` 규칙을 그것으로 튜닝하는 **`/eval-builder`** 가 새로 들어왔습니다(공개 베타, **Claude Code v2.1.346 이상** 필요). ③ 조직 전체에 **Bash 샌드박스를 강제**하는 관리자 문서 **`sandbox-admin-config`** 가 생겼습니다 — 예제 `managed-settings.json` 하나로 **차단 호스트 목록·자격증명 차단·개발자/저장소의 우회 금지**까지 잠글 수 있고, 잘못 배포하면 **Claude Code가 시작 단계에서 종료**됩니다. 문서 목차는 **223 → 227페이지**(문서 5개 추가 − 1개 통합), **체인지로그는 상단 `agent:` frontmatter만** 추가되어 **새 버전 릴리스는 없습니다**(2.1.346은 아직 체인지로그에 없음).

| 항목 | 내용 |
|---|---|
| 문서 제목 | Bash sandboxing overview / Set up Bash sandboxing / Bash sandboxing reference / Troubleshoot Bash sandboxing / Test and tune code review with /eval-builder / Require Bash sandboxing for your organization |
| 원문 URL | https://code.claude.com/docs/en/sandboxing.md · https://code.claude.com/docs/en/sandbox-setup.md · https://code.claude.com/docs/en/sandbox-reference.md · https://code.claude.com/docs/en/sandbox-troubleshooting.md · https://code.claude.com/docs/en/eval-builder.md · https://code.claude.com/docs/en/sandbox-admin-config.md |
| 함께 확인한 문서 | https://code.claude.com/docs/en/best-practices.md · https://code.claude.com/docs/llms.txt · https://code.claude.com/docs/en/changelog.md |
| 발행 | Anthropic (Claude Code 공식 문서) |
| 기준일 | 2026-12-12 조회 |
| 신규·개편 핵심 6문서 분량 | **97,156바이트 합계** — `eval-builder` 9,473 · `sandbox-admin-config` 17,374 · `sandboxing` 8,550 · `sandbox-setup` 15,238 · `sandbox-reference` 18,308 · `sandbox-troubleshooting` 28,213 |
| `eval-builder` 원문 | 9,473바이트 · SHA-256 `6bdb93fa267b71de7cd5ba794bdd659abcf4505fca17bc192c591b1cd898eaf7` |
| `sandbox-admin-config` 원문 | 17,374바이트 · SHA-256 `6f151d42ae28bc34e2ab6bdd2d114391dc38ff32baa25f7430ec752489b8181e` |
| `sandboxing` 원문 | 8,550바이트 · SHA-256 `ccacf06155dac96047c842dfd6e344c72f3b85c2dd6ae36d3bdee3e99b67b606` |
| `sandbox-setup` 원문 | 15,238바이트 · SHA-256 `7c14fb8d1a35c88e65e42e178f086827d1d56a9ac9e8e4ffbb486a89001b3229` |
| `sandbox-reference` 원문 | 18,308바이트 · SHA-256 `f2d6d924784979dd0369743c3b9095ce205063f1ff912f2b22e9dbdd50e4206e` |
| `sandbox-troubleshooting` 원문 | 28,213바이트 · SHA-256 `ec003d3f1f9c048195396fb4d875b15c1866cad819e68447f66e7fc8ec581a19` |
| 모범 사례 원문 | 53,095바이트 · SHA-256 `b8cb7cf4b207d3616817d11c859f4325ad2a5fdf7f66910b6f7bdd0725049086` |
| 문서 목차 원문 | 55,050바이트 · SHA-256 `46443134663efcfe6ced0c3f072a540146eb4928bfffbd9fd1acbd47d5b94864` |
| 체인지로그 원문 | 1,636,490바이트 · SHA-256 `561e4242924961de131288c21895370599a753490cebe3f1b5b4612fd131f458` |
| 직전 비교 기준 | 2026-12-11 스냅샷 — 모범 사례 52,779바이트(`b65c6f05…`) · 목차 53,954바이트(`10093a67…`) · 체인지로그 1,636,110바이트(`f858137f…`) |
| 문서 목차 diff | **20줄 추가 · 12줄 삭제(+1,096바이트)** — 신규 문서 2개 + `Bash sandboxing` 하위 섹션(제목 + 문서 4개) 추가, 기존 `sandboxing.md` 한 줄 삭제, 다국어 인덱스 11줄의 페이지 수 `223 → 227` |
| 모범 사례 diff | **본문 5줄 교체(+5/−5)** + 상단 `agent:` frontmatter 8줄 추가(+316바이트) — 문구 2곳 정비, 링크 3곳을 새 문서로 이동 |
| 체인지로그 diff | **상단 `agent:` frontmatter 추가만(+380바이트), 버전 내역 변경 없음** — 12/10의 2.1.345가 여전히 최신 |
| 문서 수 변화 | **223 → 227페이지** = `eval-builder` `sandbox-admin-config` `sandbox-setup` `sandbox-reference` `sandbox-troubleshooting` **5개 추가** − `sandboxing` **1개 통합** |
| 확인 명령 | `/eval-builder` 사용 가능 여부는 `claude --version`(**2.1.346 이상**) · 샌드박스 상태는 `/status`·`/sandbox` |

> 원문에서 확인한 사실만 정리했습니다. 원문에 없는 기능·일정·의도는 넣지 않았고, 항목은 원문의 구조와 표현을 최대한 유지해 옮겼습니다. 원문에 없는 판단은 **"실무 포인트"** 로 구분해 적었습니다.

---

## 0. 30초 요약 — 무엇이 달라지고, 누가 무엇을 해야 하나

| 흐름 | 이번에 달라진 것 | 규모 |
|---|---|---|
| **① 샌드박싱 문서 4분할 (가장 큼)** | 기존 `sandboxing.md` 한 장이 **overview / setup / reference / troubleshooting** 으로 나뉘었습니다. **켜는 절차·설정 키·권한 모드별 동작 표·오류 메시지별 해결**이 각각 따로 있고, overview는 "무엇을 막고 무엇을 못 막는가"만 다룹니다. 다른 문서들의 **`sandboxing.md#...` 앵커 링크가 `sandbox-setup.md`·`sandbox-reference.md`로 바뀌었습니다.** | 문서 1 → 4 |
| **② `/eval-builder` 신규 (공개 베타)** | `/code-review`가 **과거 PR의 버그를 실제로 잡는지** 측정하는 평가(eval)를 만듭니다. 과거 버그 PR을 테스트 세트로 모아 **Recall(잡은 비율)·Noise(건강한 PR에 단 코멘트 수)** 를 보고, **`REVIEW.md` 규칙을 하나씩 넣어 점수가 우연 이상으로 오르는지** 확인합니다. **Claude Approvals 커스텀 분류기**도 같은 방식으로 테스트합니다. | 문서 1 신규 |
| **③ 조직 샌드박싱 강제 신규** | `managed-settings.json` 예제 하나로 **`enabled`·`failIfUnavailable`·`allowUnsandboxedCommands: false`·`network.allowManagedDomainsOnly`·`credentials` 차단 목록**을 배포합니다. **개발자·저장소 설정으로는 풀 수 없게** 잠그는 방법과, **플랫폼별 1대씩 시험 배포** 절차가 들어 있습니다. | 문서 1 신규 |
| **④ 모범 사례 문구·링크 정비** | "샌드박스는 `Read` deny·`WebFetch` 규칙을 함께 집어 온다"는 문장에서 **"보안 관련이면 둘 다 켜라"는 권고가 빠지고**, "confines"가 **"limits"** 로 바뀌었습니다. auto 모드 차단 시 **"알림을 받는다"는 문구 삭제**. 링크 3곳이 새 문서로 이동. | 5줄 교체 |
| **⑤ 체인지로그** | **상단 `agent:` frontmatter(Cloudflare AI Search API 안내)만** 추가. **버전 항목 변화 없음**, 2.1.345(12/10)가 여전히 최신. | 0건 |

**지금 조치가 필요한 사람**

| 대상 | 할 일 |
|---|---|
| **사내 문서·위키에 샌드박스 링크를 걸어 둔 사람** | `sandboxing.md#permission-rules`, `sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode`, `sandboxing.md#what-runs-outside-the-sandbox` 같은 **앵커 링크가 더 이상 그 자리에 없습니다**. 각각 **`sandbox-setup.md`**(strict mode·켜기), **`sandbox-reference.md`**(밖에서 도는 것)로 옮겨야 합니다. 오래된 링크는 **문서 맨 위로만 떨어지고 해당 절로 가지 않습니다**. |
| **Team·Enterprise 관리자** | **`sandbox-admin-config`의 예제 정책을 그대로 배포하면 위험합니다.** `failIfUnavailable: true` 상태에서 **Linux/WSL2에 `bubblewrap`·`socat`이 없거나, 네이티브 Windows에서는 Claude Code가 시작 단계에서 종료**됩니다. 배포 전에 **① 플랫폼별 1대씩 시험**, **② WSL2에 `wslInheritsWindowsSettings: true` 설정**, **③ Windows는 WSL2 이동 또는 MDM 대상에서 제외** 중 하나를 정합니다. |
| **샌드박스를 쓰는 개발자** | 기본값을 다시 확인합니다 — **쓰기는 작업 폴더·`$TMPDIR`만(홈 폴더 직접 쓰기 실패)**, **네트워크는 허용 목록이 비어 있고 권한 모드가 판단**, **자격증명은 v2.1.341부터 `~/.ssh`·`~/.aws`·`~/.config/gcloud`·`~/.azure`·`~/.kube` 등이 기본 숨김**. `aws`·`gcloud`·`az`·`vault`·`gh`·`docker`·`gpg` 서명 커밋이 실패하면 **`troubleshooting` 표에서 메시지로 찾습니다**. |
| **코드 리뷰 품질을 재고 싶은 팀** | `/eval-builder`는 **Claude 구독 필요(API 키 불가)**, **v2.1.346 이상**, **텔레메트리 켜짐**, **버그 수정 이력이 있는 전체 클론**이 필요합니다. **HIPAA 조직은 사용 불가**, 평가 실행도 **사용량에 포함**됩니다. 세트는 `.claude/code-review/eval/`에 저장되므로 **커밋해서 팀과 공유**합니다. |
| **온프레미스·컨테이너에서 Claude Code를 돌리는 사람** | 샌드박스는 **보안 경계가 아니라고 문서가 명시**합니다(악성 저장소가 샌드박스 밖 재실행을 유도 가능). **진짜 격리는 컨테이너·VM + 네트워크 허용 목록**으로 하라고 안내합니다. |

---

## 1. 이번 변경 개요

**무엇이 바뀌었나 (문서 목차 기준)**

| 구분 | 이전 | 이후 |
|---|---|---|
| 샌드박스 문서 | `sandboxing.md` **1개** — "Configure the sandboxed Bash tool" | `Bash sandboxing` **하위 섹션 신설** + **4개** — overview / setup / reference / troubleshooting |
| 코드 리뷰 | `code-review-local`·`ultrareview` | **`eval-builder`** 추가 |
| 관리자 | `manage-mcp`·`auto-mode-config` 등 | **`sandbox-admin-config`** 추가 |
| 페이지 수 | 223 | **227** |

**문서 목차 diff 상세 (20줄 추가 · 12줄 삭제)**

| 위치 | 변경 |
|---|---|
| `On-demand reviews` | `Test and tune code review with /eval-builder` **추가** — "과거 버그 중 `/code-review`가 잡는 것 찾기, 결과로 `REVIEW.md` 튜닝, Claude Approvals 분류기 테스트" |
| `Security` / `Administration` | `Require Bash sandboxing for your organization` **추가** — "관리 설정으로 샌드박스 요구, 개발자가 바꿀 수 있는 설정 제한, 정책 테스트" |
| `Permissions` | 기존 `Configure the sandboxed Bash tool`(sandboxing.md) **삭제** |
| `Permissions` 아래 | **`##### Bash sandboxing`** 소제목 + `Bash sandboxing overview`·`Set up Bash sandboxing`·`Bash sandboxing reference`·`Troubleshoot Bash sandboxing` **4줄 추가** |
| `Indexes` (다국어 11줄) | **`223 pages` → `227 pages`** |

> 페이지 수 검산: 223 + 5(신규) − 1(통합) = **227**. 목차의 페이지 수 표기와 실제 문서 수가 맞습니다.

**원문 분량 변화**

| 문서 | 이전 | 이후 | 변화 |
|---|---|---|---|
| `best-practices.md` | 52,779바이트 | 53,095바이트 | **+316** (frontmatter 8줄 + 본문 5줄 교체) |
| `llms.txt` | 53,954바이트 | 55,050바이트 | **+1,096** (20줄 추가 · 12줄 삭제) |
| `changelog.md` | 1,636,110바이트 | 1,636,490바이트 | **+380** (frontmatter만) |
| `sandboxing.md` | (단일 문서) | 8,550바이트 | 4분할로 축소 |
| `sandbox-setup`·`sandbox-reference`·`sandbox-troubleshooting`·`eval-builder`·`sandbox-admin-config` | — | 88,606바이트 | 신규 5문서 |

**성격**: 기능 릴리스가 아니라 **문서 구조 개편 + 두 개의 신규 주제(평가·조직 정책)** 입니다. 지난 12/11 정리에서 다룬 **2.1.345의 auto 모드·샌드박스 검사 변경**이 이번 문서 개편의 배경으로 보이지만, **원문이 그 인과를 명시하지는 않습니다**(추정).

---

## 2. 신규 문서 ① `Test and tune code review with /eval-builder`

**한 줄**: `/code-review`가 **내 저장소의 과거 버그를 실제로 잡는지** 측정하고, 놓친 버그를 **`REVIEW.md` 규칙**으로 메우는 도구입니다.

### 2.1 무엇을 하는가

- 과거 이력에서 **버그를 넣었다가 나중에 고친 PR**을 찾아 **테스트 세트**로 저장합니다.
- 그 PR이 **머지되던 시점 그대로** `/code-review`를 돌려 **어떤 버그를 잡는지** 봅니다.
- 놓친 버그에 대해 **`REVIEW.md` 규칙을 추가하고 다시 돌려** 규칙이 도움이 됐는지 확인합니다.

첫 실행 시 Claude가 안내하는 3단계:

1. **과거 버그 찾기** — 버그를 넣은 PR을 찾아 테스트 세트로 저장(최대 3건 + 비슷한 건강한 PR).
2. **리뷰 시험** — 세트의 각 PR을 **머지 당시 상태로** 리뷰하고, 잡은 버그를 확인.
3. **빈틈 메우기** — 놓친 버그에 `REVIEW.md` 규칙을 추가하고 재실행해 효과 확인.

### 2.2 언제 쓰는가 (원문의 세 경우)

- **내 코드에서 `/code-review`를 평가**하고 싶을 때 — 과거 버그를 잡는지, 빈틈이 어디인지.
- **버그가 리뷰를 통과했을 때** — 왜 놓쳤는지 찾고 `REVIEW.md` 규칙으로 막습니다.
- **루트 `REVIEW.md`를 바꿀 때** — 머지 전에 그 변경이 도움이 되는지 확인.

### 2.3 요건 (하나라도 빠지면 못 씀)

| 요건 | 내용 |
|---|---|
| **공개 베타** | `/eval-builder`는 public beta |
| **Claude 구독** | **API 키는 지원되지 않습니다.** 셸·설정에 `ANTHROPIC_API_KEY`가 있으면 **지우고 시작**해야 합니다 |
| **버전** | **Claude Code v2.1.346 이상** |
| **텔레메트리** | 켜져 있어야 함. `DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 등 **일부 설정이 `/eval-builder`를 끕니다** |
| **저장소** | **버그 수정·리버트 이력이 있는 Git 전체 클론** |
| **모델** | 코드 리뷰 평가는 **세션 모델이 Claude Opus 5가 아니어야** 함(예: Opus 5.5) |
| **Windows** | 네이티브 Windows는 **Git Bash** 필요 |
| **예외** | **HIPAA가 켜진 조직은 구독으로 사용 불가** |

### 2.4 절차

**테스트 세트 만들기**

1. 사고 기록 위치를 알려 주거나 **Git 이력만** 쓰게 합니다.
2. 각 PR이 **정말 그 버그를 넣었는지, 설명이 맞는지** 사람이 확인합니다.
3. `.claude/code-review/eval/` 폴더에 저장하게 합니다. **팀과 공유하려면 이 폴더를 커밋**합니다.

**평가 실행**

- Claude가 제안하면 승인합니다. 기본값은 **PR마다 3회, `high` effort** 리뷰.
- **세트 구성과 평가 실행 모두 사용량에 포함**됩니다. 실행 전 **리뷰 수와 비용 한도**를 보여 주지만, **실제 총액은 한도를 넘을 수 있습니다**(원문 명시).

**점수 읽기**

```text
Recall      3 of 4 findings caught
Noise       4.1 comments per review of a healthy PR, 0.3 of them important
```

| 지표 | 정의 |
|---|---|
| **Recall** | 알려진 버그 중 잡은 수. 버그 1건 = 발견 1건(PR 하나에 여러 개 가능). **그 PR 리뷰의 절반 넘게 `important` 심각도를 주면 잡은 것**으로 셉니다 |
| **Noise** | **건강한 PR**을 리뷰할 때 평균 코멘트 수. **실제 버그로 라벨한 코멘트는 제외** |

- 이 점수는 **`/code-review` 명령**의 것이고, GitHub에 코멘트하는 **Code Review 서비스는 자체 리뷰**라 결과가 다를 수 있습니다.
- 결과는 테스트 세트 옆에 저장되어 **이전 실행에 대해서도 질문**할 수 있습니다.

**세트 키우기 / `REVIEW.md` 튜닝**

- **버그를 넣은 PR 20건 이상 + 건강한 PR 20건**을 권장(점수가 비교 가능할 만큼 안정되도록).
- 20건이 넘으면 평가가 **약 1/3을 최종 검증용으로 떼어 두고 총점만** 보여 줍니다 — **규칙을 쓰지 않은 버그에도 통하는지** 판단하려는 장치입니다.
- 규칙 테스트 순서: ① **자동 업데이트 끄기**(비교 가능성 유지) → ② 변경 전 **같은 조건으로 2회** 돌려 점수 변동 폭 확인 → ③ 루트 `REVIEW.md`에 규칙 추가(없으면 생성) → ④ 재실행해 **"우연 이상(more than chance)" 변화인지** 판정 → ⑤ 채택 시 **기본 브랜치에 머지**(관리형 Code Review 서비스도 같은 파일을 읽음).

### 2.5 Claude Approvals 분류기 테스트

- `/eval-builder classifier <이름>` — 예: `/eval-builder classifier change_risk`.
- 요건: 위 공통 요건 + 분류기의 **`outputs` 키가 `criteria` 또는 `ordinal` 타입**.
- 과거 PR을 골라 **정답을 사람이 지정**하고, 분류기를 돌려 정답률을 봅니다.

```text
Right       5 of 6 answers (83%), each by more than half of its case's 3 reviews
Wrong       pr-2092 (high, expected risk = low)
```

- 틀린 답은 **작업 트리에서 분류기 파일을 고치고 재실행**합니다. 분류기 평가도 **사용량에 포함**됩니다.

---

## 3. 신규 문서 ② `Require Bash sandboxing for your organization`

**한 줄**: 관리 설정으로 **조직 전체에 Bash 샌드박스를 강제**하고, **개발자와 저장소가 그 경계를 넓히지 못하게** 잠그는 방법입니다.

### 3.1 먼저 컴퓨터를 준비 (배포 전 필수)

- **Linux·WSL2**: `bubblewrap`·`socat` 설치. **`enabled`·`failIfUnavailable`를 `true`로 두면 패키지가 없을 때 Claude Code가 시작 단계에서 종료**합니다. Ubuntu는 **AppArmor 프로필**이 필요할 수 있습니다.
- **Windows**: 샌드박스는 **WSL2에서만** 동작. **네이티브 Windows에서는 `failIfUnavailable: true`면 시작 실패**합니다. 정책을 Windows에 배포하려면 **`wslInheritsWindowsSettings: true`** 를 HKLM 레지스트리 또는 Windows 관리 설정 파일에 넣어 WSL2가 정책을 읽게 합니다.
- **Windows 롤아웃 선택지 2개**
  - **WSL2로 이동**: 개발자에게 WSL2 설치를 안내하고 WSL2를 준비. **서버 관리 설정**을 쓰면 네이티브 Windows에도 닿으므로 **이 선택이 필수**.
  - **Windows 제외**: **MDM 또는 `managed-settings.json`으로 macOS·Linux에만** 배포.
- `enabled`만 켜고 `failIfUnavailable`을 빼면 **네이티브 Windows에서 Bash가 샌드박스 없이 실행**됩니다. 여기에 **`allowUnsandboxedCommands: false`까지 겹치면 네이티브 Windows의 PowerShell 명령이 (일부 예외 빼고) 거부**됩니다.

### 3.2 예제 정책 (`managed-settings.json`)

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "autoAllowBashIfSandboxed": false,
    "enableWeakerNestedSandbox": false,
    "enableWeakerNetworkIsolation": false,
    "allowAppleEvents": false,
    "allowNestedUserNamespaces": false,
    "allowNewRepositories": false,
    "filesystem": { "disabled": false },
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["git.example.com", "packages.example.com"],
      "allowAllUnixSockets": false,
      "allowLocalBinding": false
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

| 키 | 배포 후 결과 |
|---|---|
| `enabled` | 샌드박스를 켜고, **개발자가 설정한 값보다 관리 값을 우선** |
| `failIfUnavailable` | 시작 검사 실패 시 **종료**, 세션 중 나중에 실패하면 **샌드박스 명령을 거부**(이때도 `excludedCommands`와 `!`로 직접 친 명령은 실행됨) |
| `allowUnsandboxedCommands` | Claude의 **샌드박스 밖 재실행 요청을 무시** |
| `autoAllowBashIfSandboxed` | `false`면 **권한 규칙·모드대로 묻습니다**. `true`면 auto-allow(대부분 무프롬프트) |
| `network.allowManagedDomainsOnly`·`allowedDomains` | **관리 설정에 없는 호스트를 프록시가 거부** — **auto 모드에서 Claude가 명령별로 제시하는 호스트까지 포함** |
| `credentials` | 나열한 파일 내용을 **숨기고**, 나열한 환경 변수를 **샌드박스 명령 환경에서 제거**. **`~/.ssh`를 막으면 SSH git이 실패**할 수 있음 |
| 나머지 `false` 키 | 샌드박스를 **느슨하게 만드는 설정을 모두 끔** |

- **`allowedDomains`는 필요한 호스트만** 넣습니다. 허용한 호스트로는 **어떤 데이터든 나갈 수 있고**, 프록시는 **호스트 이름으로만** 거르므로 **domain fronting 여지**가 있습니다(원문 경고).
- **회사 프록시**를 쓴다면 `HTTPS_PROXY`/`HTTP_PROXY`를 `http://`·`https://` URL로 지정하면, **샌드박스 프록시가 허용/차단을 판단한 뒤 회사 프록시로 넘깁니다**.

### 3.3 정책 시험 (플랫폼별 1대)

1. **정책 로드 확인**: `/status`의 `Setting sources` 줄에 **`Enterprise managed settings`** 가 보여야 합니다.
2. **프로젝트 밖 쓰기 실패 확인**: 홈이 아닌 폴더에서 `claude --permission-mode manual`로 열고 `touch ~/sandbox-probe`를 승인 → **Linux·WSL2는 `Read-only file system`, macOS는 `Operation not permitted`**.
3. 팀이 쓰는 프로그램이 실패하면 **`troubleshooting`에서 그 오류의 설정을 찾아 관리 설정에 추가**합니다. **macOS 키체인에 쓰는 프로그램**도 시험 대상입니다.

### 3.4 개발자·저장소가 정책을 넓히지 못하게 잠그기

**개발자(`~/.claude/settings.json`, `--settings`)에 대해 잠글 수 있는 키**

| 설정 | 잠그는 방법 |
|---|---|
| `network.allowedDomains`, `WebFetch(domain:...)` allow, `network.httpProxyPort`, `network.socksProxyPort` | **`network.allowManagedDomainsOnly: true`** — 아니면 개발자가 자기 프록시 포트로 우회 |
| `filesystem.allowRead` | **`filesystem.allowManagedReadPathsOnly: true`** |
| `credentials.preset` | **`"standard"`** 로 고정(v2.1.341 이상). 그래도 개발자는 **기본 숨김 위치를 `allowRead`로 열 수 있고**, **일부 Claude Desktop 세션은 이 키를 무시**하므로 그 위치는 **관리 `deny` 항목을 따로 추가** |
| `filesystem.disabled`, `enableWeakerNestedSandbox`, `enableWeakerNetworkIsolation`, `allowAppleEvents`, `allowNestedUserNamespaces`, `allowNewRepositories`, `network.allowAllUnixSockets`, `network.allowLocalBinding` | 각각 **`false`** |

**개발자가 관리 항목 위에 덧붙일 수 있는 키**(막을 수 없음): `excludedCommands`, `filesystem.allowWrite`, `network.allowUnixSockets`, `network.allowMachLookup`, `ignoreViolations` — 그리고 **`Edit` allow 규칙·`permissions.additionalDirectories`·`--add-dir`** 로 쓰기 경로를 늘릴 수 있습니다.

**저장소 설정(`.claude/settings.json`·`settings.local.json`) 무시하기** (v2.1.285 이상)
- 관리 설정에서 `sandbox.enabled: true` + **① `network.allowManagedDomainsOnly: true`** 또는 **② `allowUnsandboxedCommands: false`** 중 하나를 걸면, 저장소의 다음 항목이 **무시**됩니다: `excludedCommands`·`ignoreViolations`·`allowedDomains`·`allowUnixSockets`·`allowMachLookup` 목록, `httpProxyPort`·`socksProxyPort` 값, `allowWrite`·`Edit` allow·`additionalDirectories` 경로, `WebFetch` allow 호스트, `enableWeaker*`·`allowAllUnixSockets`·`allowLocalBinding`의 `true`, (`failIfUnavailable`·`enabled`가 사용자 설정에서 `true`면) 저장소의 `false`, 그리고 `allowRead`의 **네트워크 경로·`/**` 외 와일드카드·관리에서 거부한 경로**.
- **저장소의 `deny` 항목과 `autoAllowBashIfSandboxed` 값은 그대로 적용**됩니다. auto-allow를 통제하려면 **정책에서 `autoAllowBashIfSandboxed`를 지정**합니다.
- 원문 경고: 개발자는 **저장소 항목이 무시됐다는 안내를 못 볼 수 있습니다**. 필요한 항목은 **관리 설정으로 옮기십시오**.

### 3.5 정책 밖에서 도는 것들

| 종류 | 별도 통제 |
|---|---|
| Claude의 파일·웹 도구(Read/Edit/Write/WebFetch/WebSearch) | **권한 규칙**(예: `Read` deny) |
| **명령 훅** | `allowManagedHooksOnly` |
| **로컬 MCP 서버** | 관리 MCP(`managed-mcp`) |
| 컴퓨터 유즈가 조종하는 앱, worktree용 git 명령 | 샌드박스 밖(원문 reference 참조) |
| **`excludedCommands`에 맞는 명령** | 개발자도 추가 가능 → **개발자와 같은 파일·자격증명·호스트 접근** |
| **`!`로 직접 친 명령** | 대부분 세션에서 샌드박스 밖 |
| **Anthropic 호스팅 세션** | 의존 패키지가 없어도 **시작될 수 있고, 그때는 `sandbox` 규칙 없이 실행** |

---

## 4. 개편: `sandboxing.md` → Bash sandboxing 4문서

**무엇이 어디로 갔나**

| 알고 싶은 것 | 볼 문서 |
|---|---|
| 샌드박스가 뭔지, **무엇을 막고 무엇은 못 막는지**, 권한과 어떤 순서로 동작하는지 | **`sandboxing.md` (overview)** |
| **켜는 법**, 모드 선택, 허용 폴더·호스트·자격증명, 예외 명령, strict 모드, `failIfUnavailable` | **`sandbox-setup.md`** |
| **기본 접근 권한 표**, 기본 숨김 자격증명 목록, **권한 모드별 동작 표**, 프록시, 보호 경로, 설정 파일 위치 | **`sandbox-reference.md`** |
| **오류 메시지별 해결** | **`sandbox-troubleshooting.md`** |
| 조직 강제 | **`sandbox-admin-config.md`** (신규) |

### 4.1 overview — `Bash sandboxing overview` (8,550바이트)

**기본 접근 (샌드박스 켠 상태)**

| 대상 | 기본 허용 |
|---|---|
| **쓰기** | **Claude Code를 시작한 폴더** + Claude Code가 만든 임시 폴더. **홈 폴더 직접 쓰기 등은 실패** 가능 |
| **네트워크** | 허용하지 않은 사이트·서버로 연결할 때 **물어볼 수 있음** |
| **읽기** | **대부분의 파일**(자격증명 다수 포함). 특정 파일은 **거부 가능** |

- **막는 대상**: Claude가 실행하는 **Bash·PowerShell·Monitor 세 도구의 명령** + 그 명령이 띄운 프로그램. **서브에이전트도 같은 샌드박스**.
- **안 막는 대상**: **Read/Edit/Write 같은 내장 도구**(권한 규칙·모드가 결정), **명령 훅**, **로컬 MCP 서버**. 단 **`sed` 같은 셸 명령으로 파일을 고치면 그 명령은 샌드박스 안**입니다.
- **권한 → 샌드박스 순서**: ① **권한이 실행 여부를 결정**(manual이면 승인 요청, auto면 무프롬프트 승인 가능) → ② **샌드박스가 실행 중 제한**(막힌 쓰기는 오류).
- **예시 표**: `touch notes.txt`는 **off/on 모두 성공**, `touch ~/notes.txt`는 **off면 홈에 생성, on이면 실패**(Linux·WSL2 `Read-only file system`, macOS `Operation not permitted`).
- **경고(중요)**: **"Bash 샌드박싱은 보안 경계가 아닙니다."** 악성 저장소처럼 **명령을 고를 수 있는 사람은 샌드박스 밖 재실행으로 우회**할 수 있습니다. 진짜 격리는 **컨테이너·VM**.
- **OS**: macOS·Linux·WSL2. **네이티브 Windows는 WSL2**에서 Claude Code를 실행해야 사용 가능.
- 켜려면 **`/sandbox`** 에서 모드 선택, Linux·WSL2는 **패키지 2개 선설치**.

### 4.2 setup — `Set up Bash sandboxing` (15,238바이트)

**사전 준비**: macOS는 **설치 없음**, Linux·WSL2는 **`bubblewrap`·`socat`**(Debian·Ubuntu: `sudo apt-get install bubblewrap socat` 후 재시작), Windows는 **WSL2**.

**샌드박스 모드 2가지 (제한은 동일, 프롬프트 빈도만 다름)**

| `/sandbox` 표시 | 동작 | 고를 때 |
|---|---|---|
| **Sandbox commands, with regular permissions** | 권한 규칙·모드대로 승인을 물음 (**기본값**) | 계속 검토하고 싶을 때 |
| **Sandbox commands, with auto-allow** | **대부분의 샌드박스 Bash 명령을 자동 승인** | 프롬프트를 줄이고 싶을 때 |

- auto-allow도 **ask 규칙(`Bash(git push *)` 등)에 맞는 명령은 물을 수 있습니다**.
- **혼동 주의**: **auto-allow는 샌드박스 모드**, **auto 모드는 권한 모드**입니다. **v2.1.345부터 auto-allow는 auto 모드의 명령을 승인하지 않습니다**(그 이전 버전에서는 분류기를 건너뛸 수 있었음).
- **auto-allow 경고**: **쓰기 가능 폴더에서 프롬프트 없이 파일을 바꾸거나 지울 수 있고**, 그 폴더에 스크립트를 심어 **나중에 샌드박스 밖에서 실행**될 수 있습니다.

**켜기**
- **한 프로젝트**: `/sandbox` → **Mode** 탭에서 모드 선택 → `✓ Sandbox enabled with regular bash permissions` 확인. 선택값은 **`.claude/settings.local.json`** 에 저장.
- **모든 프로젝트**: `~/.claude/settings.json`에 `"sandbox": { "enabled": true }` (auto-allow는 `autoAllowBashIfSandboxed`도 `true`).
- **`/sandbox`에 Dependencies 탭만 보이면**: 필요한 프로그램이 없는 것 → 설치 후 재시작. Ubuntu는 **AppArmor 제한** 확인.

**동작 확인 (manual 모드에서)**

```bash
touch ~/sandbox-probe
curl --noproxy '*' https://example.com
```

- 둘 다 승인하고 **샌드박스 밖 재실행 요청은 "No"**. 첫 명령은 `Read-only file system`/`Operation not permitted`, 두 번째는 `Could not resolve host`.
- **`~/sandbox-probe`가 생겼다면 지우고** `/sandbox`로 상태·의존성 재확인.

**경계 조정**

| 하려는 것 | 방법 |
|---|---|
| 다른 폴더에 쓰기 허용 | `sandbox.filesystem.allowWrite`. **`$PATH`·`~/.bashrc` 근처는 절대 허용 금지**(프로그램을 심어 나중에 밖에서 실행될 수 있음). Linux·WSL2는 **폴더를 미리 만들어야** 함 |
| 사이트·서버 허용 | **manual이면 "Network request outside of sandbox" 프롬프트의 "Yes"**(세션 한정) 또는 `sandbox.network.allowedDomains`(`example.com`, `*.example.com`). **`github.com`처럼 넓은 호스트는 피할 것** |
| 허용 안 한 호스트 전면 차단 | `sandbox.network.strictAllowlist: true` |
| 자격증명 접근 거부 | v2.1.341부터 **일부 기본 숨김**, 나머지는 `sandbox.credentials`의 `files`·`envVars`에 `deny`. **Read 도구까지 막으려면 `Read` deny 규칙 추가** |
| 샌드박스 밖에서 프로그램 실행 | `sandbox.excludedCommands` (예: `"docker compose *"`, 끝의 ` *`는 인자 유무 모두 매칭). 먼저 **폴더·호스트 허용을 시도**할 것. Linux·WSL2에서 **`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`이면 이 목록이 무시**됨 |
| 샌드박스 밖 재실행 금지 | `/sandbox` **Overrides** 탭의 **Strict sandbox mode** 또는 `sandbox.allowUnsandboxedCommands: false`. 단 **`excludedCommands`와 `!` 명령은 여전히 밖에서 실행** |
| 샌드박스가 없으면 시작 거부 | `sandbox.failIfUnavailable: true` (**`/status`의 "Sandbox not running" 줄은 v2.1.327 이상**) |

### 4.3 reference — `Bash sandboxing reference` (18,308바이트)

**기본 접근 표**

| 대상 | 기본 |
|---|---|
| 쓰기 | **작업 디렉터리**, **`$TMPDIR`**, **일부 추가 폴더** |
| 읽기 | **대부분의 파일**, `~/.npmrc`·`~/.kube/config` 같은 자격증명 포함. **일부는 기본 숨김** |
| 환경 변수 | **Claude Code의 환경**(`GITHUB_TOKEN` 등 export한 비밀 포함) |
| 네트워크 | **허용 목록**(처음엔 **비어 있음**) |

**기본 숨김 자격증명 (v2.1.341 이상, macOS·Linux·WSL2, self-hosted runner 포함)**

| 자격증명 | 숨기는 위치 |
|---|---|
| SSH | `~/.ssh` — 단 `known_hosts`·`allowed_signers`·`*.pub` 최대 100개는 예외 |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json`, `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | 로그인 토큰 파일 |

- **적용 범위 주의**: 이 목록은 **샌드박스 명령에만** 적용됩니다. **Read 도구·샌드박스 밖 재실행은 여전히 읽을 수 있습니다**(`Read(~/.aws/**)` deny 규칙 필요).
- **예외**: `filesystem.disabled`면 전체 미적용. Linux·WSL2에서 **`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`을 설정하면 미적용**. **그 위치 안에서 Claude Code를 시작**하거나 **`allowWrite`/`--add-dir`로 쓰기를 허용**해도 읽힙니다.
- **계속 읽히는 것**: **npm·GitHub CLI·HTTPS git·Docker·Kubernetes 자격증명**(일상 명령이 쓰므로), **환경 변수**, **macOS 키체인**, `~/.claude.json`의 API 키, **WSL2의 Windows 프로필 자격증명**.
- **Claude Desktop Code 탭의 일부 세션은 `credentials.preset: "standard"`여도 이 위치들을 읽을 수 있습니다** → 둘 다 제어하려면 **`sandbox.credentials.files` deny**와 **`filesystem.allowRead`** 를 **세션을 실행하는 컴퓨터의 `~/.claude/settings.json`** 에 직접 넣습니다.

**그 밖의 경계**

| 항목 | 내용 |
|---|---|
| 홈 폴더 읽기 제한 | `permissions.blockReadsOutsideWorkingDirectories: true`(v2.1.257 이상) — 홈·`/mnt` 등에서 **작업 디렉터리 밖 읽기를 제한** |
| 쓰기가 실패하는 설정 파일 | `.claude` 설정, `.mcp.json`, `.git/hooks`, `.git/config`, `.zshrc`, `.vscode`, `.idea`, `~/.claude` 대부분 — **`git config user.name` 같은 명령이 실패**할 수 있음. `/sandbox` **Config** 탭의 **Writes denied** 줄에서 경로 확인 |
| 샌드박스에 적용되는 권한 규칙 | **`WebFetch(domain:)` allow/deny**, **`Edit(path)` allow/deny**, **`Read(path)` deny** — 도메인 와일드카드는 **`*.example.com`만**(`example.*` 무시) |
| 네트워크 프록시 | 기본은 **OS가 직접 연결을 막고 로컬 샌드박스 프록시**를 통과. **대부분의 DB 드라이버가 프록시 환경 변수를 무시**해 허용 호스트에도 실패 |
| `.git` 쓰기 위험 | 샌드박스가 `.git` 일부에 쓸 수 있어 **악성 파일이 심기면 다음 git 실행이 밖에서 파일을 쓰거나 프로그램을 실행**할 수 있음 → **auto 모드 + regular permissions** 또는 **`.git` 쓰기 차단**(단 `git commit`이 실패) |
| 보호 경로 | `.git/config` 등 — `unable to unlink old`, `could not lock config file`은 **Claude Code 밖 터미널**에서 마무리 |

**권한 모드별 동작 (허용 안 한 호스트 / 샌드박스 밖 명령)**

| 권한 모드 | 허용 안 한 호스트 | 샌드박스 밖 명령 승인 |
|---|---|---|
| Manual, `acceptEdits` | 물어봄 | 물어봄 |
| `auto` | Claude가 **명령의 `allowed_domains` 파라미터로 제시**해 분류기가 검토. 제시 안 한 호스트는 차단 가능 | 분류기가 결정 |
| `plan` | `bypassPermissions`가 가능하면 연결, 아니면 물어봄 | plan 모드 규칙 |
| `dontAsk` | 차단 | 거부 |
| `bypassPermissions` | 무프롬프트 연결 | 무프롬프트 실행(자동 승인 불가 동작 제외) |

**auto-allow여도 물을 수 있는 것**: deny·ask 규칙에 맞는 명령, **`Read`/`Edit` deny 규칙 경로를 지정한 일부 명령**(v2.1.345 이상, `allowRead`에 있어도), **인식된 중요 경로의 최상위 `rm`/`rmdir`**, **Monitor·PowerShell 명령**(auto-allow는 Bash만), **plan·auto 모드의 명령**, **`FOO=bar npm test`처럼 변수를 먼저 지정한 명령**.

**설정 파일 위치**: `~/.claude/settings.json`(전체 프로젝트), `.claude/settings.local.json`(한 프로젝트, **관리 설정에 따라 일부 무시**). **백그라운드 세션은 실행 폴더의 설정**을 읽습니다.

### 4.4 troubleshooting — `Troubleshoot Bash sandboxing` (28,213바이트)

**먼저**: 실패한 명령의 오류는 **`Ctrl+O` 트랜스크립트 뷰어**로 봅니다. 조직이 샌드박스를 강제하면 **수정은 `~/.claude/settings.json`에 저장**해야 하고(프로젝트 설정은 무시될 수 있음), **관리 설정이 잠근 키는 관리자가 바꿔야** 합니다.

**오류 → 해결 (대표 항목)**

| 보이는 것 | 해결 |
|---|---|
| `CONNECT tunnel failed, response 403` · `Connection blocked by network allowlist` | `allowedDomains`에 호스트 추가 → 그래도 안 되면 프록시 거부 사유 확인(`host is on the deny list` → `deniedDomains`·`WebFetch` deny 제거 / `not in this command's allowed_domains` → auto 모드에서 `allowed_domains`로 재실행 / `only managed settings can add it` → 관리자) |
| SSH git 실패 · `Permission denied (publickey)` | 호스트를 **포트 없이** 추가(`github.com:443`은 22번 제외, `ssh.bitbucket.org`는 별도), 회사 프록시 22번 허용, **키 파일·`~/.ssh/config`를 `filesystem.allowRead`에 추가**, **SSH agent 소켓은 기본 차단**이므로 **키 파일 사용**. 그래도 실패하면 **HTTPS remote** 또는 **`git fetch/pull/push *`를 `excludedCommands`에 추가**(`cd`·`git -C`를 쓰면 샌드박스에 남음) |
| DB 클라이언트·`ssh`·`dig`가 허용 호스트에도 실패(`Network is unreachable` 등) | 프록시를 무시하는 프로그램 → **`excludedCommands`에 추가** |
| localhost 서버 접근 실패 | **macOS**: `network.allowLocalBinding: true`(모든 localhost 포트 개방) / **Linux·WSL2**: **`excludedCommands`** |
| `resolved to a loopback address` | 허용 호스트 옆에 **IP·포트도 추가**(`["myapp.test:3000","127.0.0.1:3000"]`) |
| `gh`·`gcloud`·`terraform`이 macOS에서 TLS 검증 실패 | **macOS TLS 서비스 접근이 차단**됨 → `excludedCommands`에 `gh *` 등. 커스텀 TLS 프록시면 `enableWeakerNetworkIsolation`(데이터 유출 가능) |
| `aws`·`gcloud`·`az`·`vault`가 로그인 안 됐다고 함 · `No private key found` | **자격증명 기본 숨김 때문** → `filesystem.allowRead`에 그 위치 추가. `gcloud`·`az`는 **해당 명령을 `excludedCommands`에** 추가(단 **`~/.config/gcloud`·`~/.azure`에 쓰기를 허용하지 말 것** — 코드가 심길 수 있음). **역할 수임·SSO AWS 프로파일**은 `~/.aws/cli/cache`(+SSO면 `sso/cache`)를 `allowWrite`에 추가 |
| `gpg: signing failed: No secret key` | `~/.gnupg` 기본 숨김 → **샌드박스 밖에서 커밋** |
| `jest` 멈춤/실패 | `watchman` 비호환 → **`jest --no-watchman`** |
| `docker` 실패 | 필요한 패턴만(예: `docker compose *`) `excludedCommands`에, **`cd` 없이** |
| Chromium `No usable sandbox!` / Podman `cannot clone` / `unshare ... failed` | Chromium `--no-sandbox` / Podman은 예외 명령 / `allowNestedUserNamespaces`(**탈출 가능성**) |
| 쓰기 시 `Read-only file system`·`Device or resource busy`·`Operation not permitted` | 숨김 자격증명 폴더면 **밖에서 실행**, 다른 폴더면 **`allowWrite`**(Linux·WSL2는 폴더 존재 필요), 보호 경로면 **밖에서 편집** |
| 홈이 심볼릭 링크라 `allowWrite`가 실패 | v2.1.341 이상 경고 표시 → **`cd ~ && /bin/pwd -P`로 실제 경로**를 찾아 **deny 항목부터 실제 경로를 병기**(권한 규칙은 `Read(//data/you/...)`처럼 `//`) |
| `unable to unlink old` / `could not lock config file .git/config` / `Unable to create '…/index.lock'` | 밖에서 merge·checkout 마무리 / `.git/config`는 밖에서 / **저장소 루트에서 Claude Code 재시작** |
| 프로젝트에 0바이트 읽기 전용 파일이 남음 | 백그라운드 명령 중 남은 **마스크 파일** → `claude doctor` 후 **문서의 제거 절차** |
| `HEAD`·`objects`·`refs`가 사라지거나 이름이 바뀜 | 폴더를 닫고 재생성. `objects`·`refs`는 **`<name>.claude-sandbox-quarantine-<hex>`로 격리**되어 있음 → 세션 닫고 이름 복원 |
| `/sandbox`에 Dependencies 탭만 · `/status`가 `Sandbox not running` | 실패 사유를 고치고 **재시작** |
| Ubuntu AppArmor가 bubblewrap을 막음(`setting up uid map: Permission denied` 등) | **`/etc/apparmor.d/bwrap` 프로필 추가** 후 `sudo systemctl reload apparmor`, 그래도 안 되면 `sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` |
| `Can't mount proc on /newroot/proc` | 비특권 컨테이너 → `enableWeakerNestedSandbox` |
| `sandbox required but unavailable` / `Sandbox is required` / `Sandboxing is disabled for the rest of this session` | 사유 수정 후 재시작. **`failIfUnavailable`을 켜면 다음부터는 밖에서 실행하는 대신 거부** |
| `Sandbox settings can't be changed here` / `overridden by a higher-priority configuration` | `/status`의 **Setting sources** 확인 → `--settings` 또는 **관리 설정**에서 고쳐야 함 |
| `Sandboxing needs WSL2` | `wsl -l -v` → **`wsl --set-version <배포판> 2`** |
| `Sandbox settings not changed` | JSON 문법 오류 수정 또는 쓰기 가능한 폴더에서 재시작, `~/.claude/settings.json`에 직접 설정 |

---

## 5. 〈Best practices for Claude Code〉 문구·링크 수정 5건

| # | 위치 | 이전 | 새 문구 | 읽는 법 |
|---|---|---|---|---|
| 1 | **strict sandbox mode 링크** | `sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode` | **`sandbox-setup.md#turn-off-the-retry-with-strict-sandbox-mode`** | 문서 4분할에 맞춘 **링크 이동**(내용 변화 없음) |
| 2 | **OS 수준 제한 문단** | `It confines Claude's shell commands on macOS, Linux, and WSL2 and [picks up your Read deny rules and WebFetch(domain:...) rules] too, so for anything security-related you want both.` | `It limits Claude's shell commands on macOS, Linux, and WSL2 and [picks up …] too.` | **"confines"→"limits"**(샌드박스가 보안 경계가 아니라는 톤에 맞춤) + **"보안 관련이면 둘 다 켜라"는 권고 문장 삭제** |
| 3 | **strict sandbox mode 링크(2번째)** | `sandboxing.md#…` | **`sandbox-setup.md#…`** | 1번과 같은 링크 이동 |
| 4 | **auto 모드 차단 안내** | `you get a notification and the action shows up under **Recently blocked** in /permissions` | `the action shows up under **Recently blocked** in /permissions` | **"알림을 받는다"는 문구 삭제** — 실제 동작이 알림 없이 목록에만 쌓이는 쪽으로 바뀐 것으로 읽힘(**해당 릴리스 노트는 아직 없음**) |
| 5 | **샌드박스가 감싸는 명령** | `sandboxing.md#what-runs-outside-the-sandbox` | **`sandbox-reference.md#what-runs-outside-the-sandbox`** | 문서 4분할에 맞춘 **링크 이동** |

> **문서 내부 링크 불일치 2건(제가 확인한 것)**
> 1. best-practices에 남은 **`sandboxing#permission-rules`** 앵커는 새 overview에 없는 제목을 가리킵니다(현재 제목은 "How permissions and sandboxing work together").
> 2. `sandbox-setup.md` 첫 문단의 **`sandboxing.md#limitations`** 도 overview에 "Limitations" 제목이 없어 **빈 앵커**입니다.
>
> 둘 다 **해당 절로 바로 가지 않고 문서 위쪽으로만 이동**하는 수준의 문제입니다.

---

## 6. 〈Claude Code changelog〉 — frontmatter만 추가

- 상단에 **`agent:` 블록(Cloudflare AI Search API 안내: `https://code.claude.com/docs/.well-known/search?q={query}`)** 이 붙었습니다. **best-practices·changelog 두 문서 모두** 같은 블록이 추가되었습니다.
- **버전 항목은 전혀 바뀌지 않았습니다** — 12/10의 **2.1.345가 여전히 최신**이고, **2.1.346은 체인지로그에 없습니다.**
- 그런데 **`eval-builder` 문서는 v2.1.346 이상을 요구**합니다. 즉 **문서가 먼저 올라오고 릴리스 노트가 뒤따르는 상태**로 보입니다(추정).

---

## 7. 실무 체크리스트

- **1.** **문서 링크 정비**: 사내 문서의 `sandboxing.md#…` 앵커를 **`sandbox-setup.md` / `sandbox-reference.md`** 로 바꿉니다. 특히 **strict mode·permission rules·what runs outside** 세 앵커.
- **2.** **샌드박스 켜기 전 패키지 확인(Linux·WSL2)**: `bubblewrap`, `socat`. Ubuntu는 **AppArmor bwrap 프로필**까지. **`failIfUnavailable`을 켤 때는 특히** 이 순서를 지킵니다.
- **3.** **`/status`로 현재 상태 확인**: **`Sandbox not running`** 줄이 보이면 사유를 읽고 `troubleshooting`의 해당 절로 갑니다(v2.1.327 이상).
- **4.** **auto-allow와 auto 모드를 구분**: 프롬프트를 줄이려면 **`/sandbox`의 auto-allow**. **v2.1.345 이상에서는 auto-allow가 auto 모드 명령을 승인하지 않습니다.**
- **5.** **자격증명 노출 점검**: `~/.ssh`·`~/.aws`·`~/.config/gcloud`·`~/.azure`·`~/.okta`·`~/.gnupg`·`~/.terraform.d`는 **샌드박스 명령에서 기본 숨김**. **Read 도구까지 막으려면 `Read` deny 규칙**을 함께 겁니다. **WSL2의 Windows 프로필 자격증명은 범위 밖**입니다.
- **6.** **`.git` 쓰기 정책 결정**: 샌드박스가 `.git`에 쓸 수 있는 것을 **허용(auto 모드+regular)** 할지, **차단(`git commit` 실패 감수)** 할지 정합니다.
- **7.** **`/eval-builder` 준비**: 구독 계정, **v2.1.346 이상**, 텔레메트리 ON, **`ANTHROPIC_API_KEY` 제거**, **Opus 5가 아닌 세션 모델**, **Git 전체 클론**. **HIPAA 조직은 불가**, **실행 비용이 사용량에 포함**됨을 팀에 공지.
- **8.** **리뷰 규칙의 근거 만들기**: `REVIEW.md` 규칙은 **세트 20건 이상 → 변경 전 2회 실행 → 규칙 추가 → "우연 이상" 판정** 순서로만 채택합니다. 채택하면 **기본 브랜치에 머지**해야 **관리형 Code Review**에도 적용됩니다.
- **9.** **조직 정책 배포 순서**: ① **플랫폼별 1대 시험** → ② Windows는 **WSL2 이동** 또는 **MDM 대상 제외**(서버 관리 설정이면 WSL2 이동이 필수) → ③ **`wslInheritsWindowsSettings: true`** → ④ **`allowedDomains` 최소화**(domain fronting 여지) → ⑤ **개발자·저장소 잠금 키** 함께 배포.
- **10.** **정책 밖 실행 목록 인지**: **훅·로컬 MCP·`excludedCommands`·`!` 명령·Anthropic 호스팅 세션**은 샌드박스 정책 적용을 받지 않습니다. 각각 **`allowManagedHooksOnly`·관리 MCP·패턴 최소화**로 따로 조입니다.
- **11.** **버전 확인**: 이번 문서가 전제하는 **2.1.346**이 설치되어 있는지 `claude --version`으로 확인합니다. 없으면 **2.1.345(12/10)** 까지가 최신입니다.

---

## 8. 원문 링크

- Bash sandboxing overview: https://code.claude.com/docs/en/sandboxing.md
- Set up Bash sandboxing: https://code.claude.com/docs/en/sandbox-setup.md
- Bash sandboxing reference: https://code.claude.com/docs/en/sandbox-reference.md
- Troubleshoot Bash sandboxing: https://code.claude.com/docs/en/sandbox-troubleshooting.md
- Require Bash sandboxing for your organization: https://code.claude.com/docs/en/sandbox-admin-config.md
- Test and tune code review with `/eval-builder`: https://code.claude.com/docs/en/eval-builder.md
- 모범 사례: https://code.claude.com/docs/en/best-practices.md
- 문서 목차: https://code.claude.com/docs/llms.txt · 한국어 인덱스 https://code.claude.com/docs/_llms/ko.txt
- 체인지로그: https://code.claude.com/docs/en/changelog.md · 원본 https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- 관련 문서: 샌드박스 환경 비교 https://code.claude.com/docs/en/sandbox-environments.md · 설정 레퍼런스 `#sandbox-settings` https://code.claude.com/docs/en/settings-reference.md · 관리 설정 https://code.claude.com/docs/en/managed-settings.md · 권한 https://code.claude.com/docs/en/permissions.md · 권한 모드 https://code.claude.com/docs/en/permission-modes.md
- `/eval-builder` 관련: `/code-review` https://code.claude.com/docs/en/code-review-local.md · Code Review 커스터마이즈 https://code.claude.com/docs/en/code-review-customize.md · Approvals 분류기 https://code.claude.com/docs/en/approvals-classifiers.md
- 직전 정리: `일반자료/2026/12/11/Claude_Code_공식문서_업데이트_2026-12-11.md` (2.1.345·2.1.341) · `일반자료/2026/12/10/Claude_Code_공식문서_업데이트_2026-12-10.md` (VS Code 문서 4분할)
