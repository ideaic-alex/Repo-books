# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 1일

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-02 기준)

> **한 줄 요약:** 12월 1일자에 **Claude Managed Agents가 Amazon Bedrock에서 베타로 출시**된 1건이 새로 올라왔습니다. **AWS가 운영하고 사용량을 청구하며, AWS IAM이 접근을 제어**하는 형태이고, 에이전트가 쓰는 도구는 **고객 자신의 AWS 계정이나 자신의 컴퓨터**에서 돕니다. Claude API의 Managed Agents와 달리 Bedrock 판에서는 **웹 검색·코드 실행·웹 가져오기·advisor 같은 서버 측 도구와 파일·Agent Skills·MCP 커넥터가 빠지고**, 서울(`ap-northeast-2`)을 포함한 14개 리전에서 쓸 수 있습니다. API를 직접 호출하는 조직이라면 **Bedrock 경유로 에이전트 하네스를 직접 운영하지 않아도 되는 선택지가 생긴 것**이 이번 변경의 의미입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-02 조회 · 원문 159,637바이트 · SHA-256 `ab643ccb529a5d213c7d9c78494add6c7c959bc517b781e27b675a38a59fb648` |
| 새로 추가된 날짜 | **2026년 12월 1일 (1건)** |
| 직전 비교 기준 | 2026년 11월 30일 (이전 스냅샷 상단) |
| 이전 스냅샷 대비 diff | **추가 4줄 · 삭제 0줄 · 변경 블록 1개** — 11월 30일 블록 위에 12월 1일 블록이 삽입되었고, 11월 30일 이하 본문은 그대로입니다. |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서 확인합니다. Claude 앱 변경은 Claude Help Center의 release notes에 있습니다. |

---

## 0. 30초 요약 — 이번에 새로 생긴 것과 달라진 경계

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Amazon Bedrock에서 Claude Managed Agents 베타** — AWS가 운영·과금, AWS IAM이 접근 제어 | Anthropic 계정·API 결제 없이 **이미 쓰는 AWS 계정·IAM·청구 체계 안에서** 에이전트 하네스를 쓸 수 있습니다. |
| 🆕 | 도구는 **고객 AWS 계정 또는 고객 컴퓨터**에서 실행 | 데이터·파일이 어디에 남는지가 Anthropic 호스팅 버전과 다릅니다. |
| 🔎 | Bedrock 판은 **서버 측 도구·파일 입력·Agent Skills·MCP 커넥터·서버 측 폴백 미지원** | Claude API의 Managed Agents에서 쓰던 기능이 그대로 있지 않습니다. 이전 전에 미지원 목록을 확인해야 합니다. |
| 📍 | **서울(`ap-northeast-2`) 포함 14개 리전** | 국내 리전에서 바로 시작할 수 있습니다. |
| ⚠️ | 데이터: **ZDR·HIPAA 대상 아님**(자체 호스팅 Managed Agents는 예외), Bedrock 데이터 정책 적용 | 규제 요건이 있으면 수집·보존 정책을 AWS 기준으로 다시 확인해야 합니다. |

---

## 1. 2026년 12월 1일 (1건)

### 1.1 Claude Managed Agents, Amazon Bedrock에서 베타 출시

**원문 (그대로)**

> We’ve launched [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) in beta on Amazon Bedrock. AWS operates it and bills your usage, and AWS IAM controls access. See [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents).

**번역·정리**

- **Claude Managed Agents**가 **Amazon Bedrock에서 베타**로 출시되었습니다.
- **AWS가 운영하고 사용량을 청구**하며, **AWS IAM이 접근을 제어**합니다.
- 세부 내용은 Claude in Amazon Bedrock 문서의 "Claude Managed Agents" 절을 보라고 안내합니다.

#### 무엇이 달라지나 (원문 연결 문서 기준)

- 요청은 **Amazon Bedrock**으로 보내고 **AWS 자격증명으로 서명**합니다. 에이전트의 내장 도구는 **고객의 AWS 계정이나 고객의 컴퓨터**에서 실행됩니다.
- AWS 계정 설정·에이전트 생성·세션 실행 절차는 **AWS의 Amazon Bedrock 문서**를 따르며, 그 문서가 Anthropic 호스팅 서비스와 다른 API 차이도 나열합니다.
- 다른 AWS 서비스와 함께 씁니다.
  - **Amazon Bedrock AgentCore Runtime**: 내장 도구가 고객 AWS 계정에서 돌 때 세션마다 컨테이너 하나를 받습니다.
  - **Amazon Bedrock AgentCore Gateway**: 에이전트가 MCP 도구에 접근하는 경로이며, 고객이 정의한 **IAM 역할**로 접근을 제어합니다.
  - **Amazon EventBridge**: 정해진 일정으로 에이전트를 실행합니다.
- **베타 헤더**: 모든 Managed Agents 엔드포인트에 `managed-agents-2026-04-01`이 필요합니다(SDK가 자동으로 붙임). Anthropic은 릴리스 사이에 동작을 다듬을 수 있다고 밝힙니다.
- **세션은 상태를 가집니다**: 대화 기록·샌드박스 상태·출력이 서버 측에 남고, 중단 후 깔끔하게 이어집니다. 그래서 세션은 **직접 삭제**해야 하며, 업로드한 파일도 별도로 삭제할 수 있습니다.
- **ZDR·HIPAA**: Managed Agents는 Zero Data Retention 대상이 아니고(HIPAA BAA도 해당 없음), 예외는 **자체 호스팅 Managed Agents**(데이터를 고객이 직접 보관)입니다. Amazon Bedrock 경유 시 데이터 처리는 **Amazon Bedrock의 데이터 보호 정책**을 따릅니다.
- **모니터링**: Amazon Bedrock의 Claude는 **CloudWatch**와 **CloudTrail**에 로그를 남깁니다. Anthropic은 사용 패턴 파악과 문제 조사를 위해 **최소 30일 롤링 보관**을 권장합니다.
- **지원**: AWS Support 또는 AWS 계정 팀에 문의하고, **AWS 계정 ID**와 실패한 응답의 **`request-id`**를 함께 전달합니다.

#### Bedrock 판에서 지원되지 않는 것 (원문 "Features not supported")

| 범주 | 미지원 항목 |
|---|---|
| 입력 소스 | 이미지·문서의 URL 소스, Files API |
| 서버 측 도구 | 코드 실행(code execution), 웹 검색(web search), 웹 가져오기(web fetch), advisor |
| 에이전트 인프라 | Agent Skills, MCP 커넥터(MCP connector), programmatic tool calling |
| API 엔드포인트 | Message Batches, Models, Admin, Compliance, Usage and Cost |
| 폴백 | 서버 측 폴백(`fallbacks` 매개변수) — 대신 **클라이언트 측 폴백 패턴** 사용 |

> 위 표는 릴리즈 노트에 직접 실린 내용이 아니라, 릴리즈 노트가 링크한 Claude in Amazon Bedrock 문서에서 확인한 내용입니다. 원문 릴리즈 노트 본문은 1.1의 한 문단이 전부입니다.

#### 사용 가능한 리전 (원문 문서 기준, 14개)

`ap-northeast-1`(도쿄) · **`ap-northeast-2`(서울)** · `ap-south-1`(뭄바이) · `ap-southeast-1`(싱가포르) · `ap-southeast-2`(시드니) · `ca-central-1` · `eu-central-1`(프랑크푸르트) · `eu-north-1`(스톡홀름) · `eu-west-1`(아일랜드) · `eu-west-2`(런던) · `sa-east-1`(상파울루) · `us-east-1` · `us-east-2` · `us-west-2`

참고로 같은 문서의 **Messages API**용 Bedrock 리전 표는 더 넓고, 엔드포인트가 **Global**(전 리전 동적 라우팅, 추가 요금 없음)과 **Regional**(지정 리전 고정, 10% 요금 할증)로 나뉩니다. Managed Agents의 사용 가능 리전 목록은 위 14개로 별도 표기되어 있습니다.

#### 할당량 (원문 문서 기준)

- 기본 **분당 입력 200만 토큰**(2M input TPM). Anthropic의 추가 승인 없이 **입력 500만·출력 50만 TPM**까지 요청할 수 있습니다.
- 분당 요청 수(RPM)는 **AWS 쪽에서** 제한하며, 조정은 AWS Support에 문의합니다.

#### Managed Agents의 기본 개념 (원문 "managed-agents/overview")

| 개념 | 설명 |
|---|---|
| **Agent** | 모델, 시스템 프롬프트, 도구, MCP 서버, 스킬의 묶음. 한 번 만들어 ID로 여러 세션에서 참조 |
| **Environment** | 세션이 도는 곳: Anthropic 관리 클라우드 샌드박스 또는 자체 인프라의 자체 호스팅 샌드박스 |
| **Session** | 환경 안에서 특정 작업을 수행하는 실행 중인 에이전트 인스턴스 |
| **Events** | 애플리케이션과 에이전트 사이의 메시지(사용자 턴, 도구 결과, 상태 업데이트). 서버가 이벤트 기록을 보관하며 전체를 다시 받을 수 있음 |

- 적합한 작업: 분~시간 단위의 **장기 실행**, 여러 도구 호출, 클라우드 샌드박스, 데이터 상주·규정 때문에 **자체 인프라 실행**이 필요할 때, 에이전트 루프·샌드박스를 직접 만들 필요가 없을 때, **상태 있는 세션**, **cron 일정 실행(scheduled deployments)**.
- Claude API의 Managed Agents에서 지원하는 모델 목록(원문 메타데이터): `claude-fable-5-2` · `claude-mythos-5-2` · `claude-fable-5-1` · `claude-mythos-5-1` · `claude-fable-5` · `claude-mythos-5` · `claude-mythos-preview` · `claude-opus-5-5` · `claude-opus-5` · `claude-sonnet-5-5` · `claude-sonnet-5` · `claude-haiku-5-5` · `claude-haiku-4-5-20251001` · `claude-opus-4-8` · `claude-opus-4-7` · `claude-opus-4-6` · `claude-sonnet-4-6` · `claude-opus-4-5-20251101`

---

## 2. 이번 조회에서 바뀌지 않은 부분

- 이전 스냅샷(2026-12-01)의 상단은 **2026년 11월 30일** 블록이었고, 이번 조회에서 11월 30일 이하 본문에는 **추가·삭제·문구 수정이 없습니다**(diff 블록 1개, 추가 4줄).
- 11월 30일 항목(Sonnet 4.5 퇴역, Opus 4.8 fast 모드 제거, Enterprise Analytics API의 새 프로젝트 사용량, Compliance API 베타, Managed Agents 갱신 절차, fast 모드 폴백)은 지난 문서 `Claude_Platform_릴리즈노트_업데이트_2026-12-01.md`에 정리되어 있습니다.

---

## 3. 실무 체크리스트

1. **Bedrock로 Managed Agents를 검토할지 결정**: 이미 AWS를 쓰고 IAM·청구·CloudTrail로 통제한다면, Anthropic 계정·결제를 새로 만들지 않고 에이전트 하네스를 도입할 수 있는 경로입니다.
2. **미지원 기능 확인**: 웹 검색·코드 실행·웹 가져오기·advisor, 파일 입력(Files API·URL 소스), Agent Skills·MCP 커넥터, 서버 측 폴백이 필요한 설계라면 Bedrock 판으로는 그대로 옮길 수 없습니다. 폴백은 클라이언트 측 패턴으로 바꿉니다.
3. **리전 선택**: 서울(`ap-northeast-2`)이 목록에 있으므로 국내 상주 요건과 지연을 함께 볼 수 있습니다. 데이터 상주가 엄격하면 Regional 엔드포인트(10% 할증)와 리전 고정을 검토합니다.
4. **데이터·규제**: 세션 기록이 서버에 남고 ZDR·HIPAA 대상이 아니므로, 자체 호스팅 Managed Agents를 쓸지 아니면 Bedrock의 데이터 보호 정책 아래에서 쓸지 정합니다. 세션·업로드 파일 삭제 절차를 운영 문서에 넣습니다.
5. **운영 관측**: CloudTrail·CloudWatch 로그를 최소 30일 롤링으로 보관하고, 장애 문의에는 AWS 계정 ID와 `request-id`를 붙입니다.
6. **할당량 계획**: 기본 2M input TPM에서 시작해 필요하면 5M input·500K output TPM까지 올리고, RPM은 AWS Support와 조정합니다.

---

## 4. 원문 링크 모음

- 릴리즈 노트 본문: https://platform.claude.com/docs/en/release-notes/overview.md
- Claude Managed Agents 개요: https://platform.claude.com/docs/en/managed-agents/overview
- Claude in Amazon Bedrock(Managed Agents 절): https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents
- Amazon Bedrock의 Claude(legacy `bedrock-runtime`): https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy
- Claude Platform on AWS(AWS Marketplace 결제 대안): https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws
- Managed Agents 세션: https://platform.claude.com/docs/en/managed-agents/sessions
- Managed Agents 예약 실행: https://platform.claude.com/docs/en/managed-agents/scheduled-deployments
- 자체 호스팅 Managed Agents: https://platform.claude.com/docs/en/managed-agents/self-hosted
- 데이터 보존·ZDR 범위: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope
- Amazon Bedrock 데이터 보호: https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html
