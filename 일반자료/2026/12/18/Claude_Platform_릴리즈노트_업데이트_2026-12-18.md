# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 17일 (1건) · Enterprise Frontier Safeguards(EFS) 고객 제공 베타 + 11월 24일 소급 1건 (Google Cloud Agent Platform용 data controls API 베타)

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-18 기준)

> **한 줄 요약:** 이번에는 **12월 17일 1건**이 새로 올라오고, **11월 24일 블록에 1건이 소급 추가**되었습니다. 12/17은 **승인받은 회사가 자사 적격 고객에게 Enterprise Frontier Safeguards(EFS)를 제공**할 수 있게 된 것(제공은 **베타**)입니다. EFS는 **앤트로픽이 프롬프트·응답을 보존하지 않고**, 암호화된 **봉인된 안전 데이터(Sealed Safety Data)** 를 **제공자 또는 고객이 소유한 클라우드 버킷**에 두며, **안전 케이스(Safety Case)를 앤트로픽이 아닌 제공자·고객 팀이 검토**하는 체계입니다. 11/24 소급분은 **EFS를 위한 data controls API(베타)** — Google Cloud의 **Agent Platform**에서 프로젝트가 쓰는 **Cloud Storage 버킷과 Cloud KMS 키**를 설정하며, **키·버킷 설정에는 Anthropic의 승인**이 필요합니다. 12월 16일 이하 블록은 변경 없습니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 함께 확인한 문서 | `manage-claude/enterprise-frontier-safeguards/overview` · `.../platforms`(고객 제공) · `.../platforms#feature-availability` · `.../setup-google-cloud-agent-platform` |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 기준일 | 2026-12-18 09:02 KST 조회 (감지 2026-12-18 00:01 UTC) |
| 새로 추가된 날짜 | **2026년 12월 17일 (1건)** |
| 소급 추가 | **2026년 11월 24일 블록에 1건** (data controls API 베타) |
| 원문 분량 | **176,676바이트 · 1,028줄 · SHA-256 `b58079d7f1fd9b78c2bc653ae9aad9546173e86114078ca0073fc93eb59c851a`** |
| 직전 비교 기준 | 2026-12-17 조회 스냅샷 — **175,656바이트 · 1,020줄 · SHA-256 `eaaadb9aafba1c56c4d94d37c1b9e98a0cc12ade96644d97e40ca7b32b54aab3`** |
| diff | **+1,020바이트 · +8줄 삽입 · 0줄 삭제.** `### December 17, 2026` 블록(제목·빈 줄·항목 1줄)과 `### November 24, 2026` 블록(제목·빈 줄·항목 1줄)이 삽입됨. **12월 16일 이하 블록은 변경 없음** |
| 범위 메모(원문) | Claude Code 변경은 `anthropics/claude-code`의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🛡️ | **EFS 고객 제공 베타 (12/17)** | **승인받은 회사**가 자사 **적격 고객**에게 **Enterprise Frontier Safeguards(EFS)** 를 제공할 수 있습니다. 고객의 **봉인된 안전 데이터(Sealed Safety Data: 프롬프트·응답의 암호화 사본)** 와 메타데이터가 **제공자 또는 고객이 보유한 버킷**으로 가고, **버킷 보유자가 Safety Case를 검토**합니다. **제공은 베타**이며 Commercial Terms·Service Specific Terms가 적용됩니다. |
| 🗂️ | **EFS란** | **적격 조직을 위한 ZDR(Zero Data Retention)** — Anthropic은 프롬프트·응답을 보존하지 않고, **고객 소유 버킷**에만 봉인 데이터를 씁니다(작업 공간이 Anthropic 관리 스토리지면 EFS가 아님). **Anthropic Human Review는 항상 꺼져** 있고, 자동 안전 모니터링이 표시한 케이스를 **조직·고객 팀이 검토**합니다. **EFS 자체에 대한 Anthropic 요금은 없고** 모델 동작·API 가격·속도 한도도 바뀌지 않습니다(클라우드 저장소·읽기·쓰기·이그레스는 클라우드 사업자 청구). |
| 🚫 | **EFS 범위 밖** | Messages API 요청 중 **EFS 작업 공간**의 것은 모델과 무관하게 적용되지만, **코드 실행 컨테이너·Files API 업로드·Batch API 결과·Claude Managed Agents 세션**처럼 플랫폼 기능이 자체적으로 저장하는 데이터는 **포함되지 않습니다.** **HIPAA 대상이 아니고 BAA 적용을 받지 않으므로 PHI를 보내면 안 됩니다.** |
| 🧭 | **누가 EFS를 제공할 수 있나** | **Anthropic의 승인**이 필요합니다(계정 팀·세일즈에 문의). EFS를 제공하는 회사가 **스스로 EFS 사용 허가가 없다면 먼저 EFS를 신청**합니다. 플랫폼별 절차가 다릅니다(Bedrock·Google Cloud 관리형 등). |
| 🧩 | **두 갈래 선택** | ① **끝 사용자가 자유 프롬프트·자유 출력을 보내는가**(promptable 여부) → 고객 자격 확인이 필요한지 결정, ② **키와 버킷을 누가 보유하는가**(Anthropic은 **제공자가 보유**하길 권장) → 장애 영향·고객의 프롬프트 노출 여부를 결정. |
| ☁️ | **data controls API 베타 (11/24 소급)** | Google Cloud **Agent Platform**에서 EFS가 쓰는 **Cloud Storage 버킷·Cloud KMS 키**를 설정합니다. **Agent Platform이 아니라 Claude API로 호출**합니다. 조건: **클라우드 사업자 관리가 아닌 Claude Console 조직**, **각 프로젝트 소유 증명**, **Anthropic의 승인**. |

---

## 1. 이번 업데이트 개요

- **날짜 블록**: 2026년 12월 17일 · **1건** / 2026년 11월 24일 **소급 1건**
- **성격**: **Enterprise Frontier Safeguards(EFS)의 "고객 제공(offer to your customers)" 베타 오픈 1건** + **EFS Google Cloud Agent Platform 설정용 data controls API 베타(소급) 1건**
- **원문 분량 변화**: 175,656 → **176,676바이트(+1,020)**, 1,020 → **1,028줄(+8)**, **삽입만 있고 삭제 없음**
- **직전 흐름과의 관계**: 직전 정리(12/17)는 **12월 16일 6건**(OpenTelemetry export GA · Compliance Activity Feed URL 최소화 · Sign in with Claude 베타·셀프 생성 · Rust SDK 공개 베타 · 태그별 사용량·비용 분석 베타)과 **12월 3일 소급 1건**(Claude Tag API)이었습니다. 이번은 **EFS 관련 2건**(신규 12/17, 소급 11/24)뿐이며 12월 16일 블록은 그대로입니다.

---

## 2. 12월 17일 (1건) — Enterprise Frontier Safeguards, 고객에게 제공(베타)

**원문**

> Approved companies can now offer [Enterprise Frontier Safeguards](…) (EFS) to their own eligible customers. Offering EFS is in beta. See [Offer Enterprise Frontier Safeguards to your customers](…) and the [platforms where it’s available](…#feature-availability).

### 2.1 EFS가 무엇인가 (`enterprise-frontier-safeguards/overview`에서 확인)

| 항목 | 내용 |
|---|---|
| 한 문장 | **적격 조직이 Claude의 가장 강력한 모델을 쓰면서 프롬프트·응답을 보존하지 않도록(ZDR) 하는 체계.** Anthropic은 프롬프트·응답을 보존하지 않고, **봉인된 안전 데이터(Sealed Safety Data)** 가 **조직이 소유한 저장소(자체 버킷)** 에 쓰입니다. |
| 상태·약관 | **베타.** Anthropic과의 계약(Internal use only terms, Commercial Terms of Service, Service Specific Terms 등)에 따라 제공됩니다. |
| 전제 조건 | **자체 버킷이 필요**합니다. **Anthropic 관리 스토리지의 작업 공간은 EFS가 아닙니다**(프롬프트·응답의 암호화 사본을 Anthropic이 보관하므로). |
| 두 축 | ① **고객 소유 저장소** — **Sealed Safety Data(프롬프트·응답·모델 추론, Anthropic 형식으로 암호화)** 를 받는 버킷. **조직 팀도 자기 버킷의 봉인 데이터를 읽을 수 없습니다.** ② **조직이 Safety Case 검토** — **Anthropic Human Review는 항상 꺼져** 있고, 자동 안전 모니터링이 표시한 케이스를 **조직 팀이 검토**합니다. |
| 요금·영향 | **Anthropic은 EFS 요금을 받지 않습니다.** EFS는 **모델 동작·API 가격·속도 한도를 바꾸지 않습니다.** 클라우드 사업자가 저장소 사용료(읽기·쓰기·데이터 이그레스 포함)를 평소처럼 청구합니다. |
| 적용 범위 | **EFS로 설정된 작업 공간의 Messages API 요청**에 **모델과 무관하게** 적용됩니다. 다만 **코드 실행 컨테이너, Files API 업로드, Batch API 결과, Claude Managed Agents 세션**처럼 **Claude Platform 기능이 자체 용도로 저장하는 데이터**는 포함되지 않습니다. |
| HIPAA | **HIPAA 대상 서비스가 아니며 BAA(비즈니스 협약) 적용을 받지 않습니다.** **EFS 작업 공간에 PHI(보호 건강 정보)를 보내지 않습니다.** |

**비교 — EFS vs ZDR vs Legacy ZDR** (overview 문서의 카드)

| 구분 | **Enterprise Frontier Safeguards** | ZDR (Anthropic managed, 기본) | Legacy ZDR |
|---|---|---|---|
| 모델 | Claude의 가장 강력한 모델 | Claude의 가장 강력한 모델 | 모델·기능 접근 제한 |
| 검사 | Anthropic이 운영하는 자동 안전 모니터링 | Anthropic이 운영하는 자동 안전 모니터링 | 자동 안전 모니터링 없음 |
| Sealed Safety Data 저장 | **고객 클라우드 계정의 고객 버킷** | Anthropic 관리 스토리지 | 보존 안 함 |
| Safety Case 검토자 | **조직(고객) 팀** | Enterprise Data Controls — Anthropic의 소규모 전문 팀 또는 조직 팀 | — |
| 암호화 | **고객 키(권장) 또는 Anthropic 관리 키** | Anthropic 관리 키 또는 고객 키 | — |

**EFS 사용(조직 자체 사용) 절차**

1. Claude Console의 **Programs 페이지에 Enterprise Frontier Safeguards가 없으면** EFS를 신청합니다.
2. Anthropic이 **조직의 적격을 확인**하면 **Organization Admin**이 Console의 Programs 페이지에서 약관에 동의합니다.
3. 사용하는 플랫폼의 **EFS 설정 가이드**를 따릅니다.
   - Claude Platform: 약관 동의 시 **PHI를 처리하지 않는 조직에만** EFS 접근이 열립니다(BAA가 있어도 마찬가지 — BAA가 있으면 **Google Cloud(Google 관리형)·Amazon Bedrock에서는 현재 EFS 사용 불가**). **BAA와 Legacy ZDR을 함께 쓰는 회사는 새 조직에서 EFS를 씁니다.**
   - Claude Models on Google Cloud(Google 관리형): **Anthropic 계정 팀**을 통해 접근.
   - Amazon Bedrock: **AWS**를 통해 접근.
4. Claude Platform에서 **EFS가 작업 공간에 적용되면 그 작업 공간의 모든 모델 요청 전체**에 적용됩니다. 일부 트래픽에만 쓰려면 **작업 공간을 분리**합니다(Developer API 키·작업 공간 ID가 어느 작업 공간을 쓰는지 결정, 새 작업 공간은 기존 작업 공간·키에 영향 없음).
- **Enterprise Data Controls**: Claude Platform에서 **EFS 약관과 Enterprise Data Controls 약관에 함께 동의**하면 둘 다 얻습니다 — **고객 관리 키** 사용, 또는 Anthropic 관리 스토리지에서 **Anthropic Human Review 끄기**. 둘 중 하나로 **Access Transparency**를 켤 수 있습니다.

### 2.2 고객에게 EFS 제공 (`enterprise-frontier-safeguards/platforms`에서 확인)

| 항목 | 내용 |
|---|---|
| 상태 | **고객 제공은 베타.** Anthropic과의 계약(Commercial Terms of Service, Service Specific Terms 등)에 따라 제공됩니다. |
| 언제 쓰나 | **30일 데이터 보존이 필요한 모델**을 원하는 고객에게 Claude 제공 · **안전 데이터를 누가 보관할지 고객이 고르게** 하려는 경우 · 안전 모니터링이 찾은 것을 **Anthropic이 아니라 제공자 또는 고객 팀이 검토**하게 하려는 경우. |
| 자사 내부 사용과의 차이 | 자사 팀 작업에 쓰려면 **내부 조직용 EFS**를 받습니다. **ZDR 약관만 수락하고 EFS 약관은 안 받았다면** EFS 대신 **User profiles**를 따릅니다. |
| 제공 자격 | **Anthropic의 승인**이 필요합니다 — 계정 팀 또는(없으면) Anthropic 세일즈에 문의. **회사 자체가 EFS 사용 허가가 없다면 먼저 EFS를 신청**합니다. Bedrock은 **Offer EFS on Amazon Bedrock**, Google Cloud(Google 관리형)는 **Google Cloud 설정 단계**를 따릅니다. |
| 동작 방식 | 고객의 **Sealed Safety Data(프롬프트·응답의 암호화 사본)** 와 관련 메타데이터가 **제공자 또는 고객이 보유한 버킷**으로 갑니다. **버킷 보유자가 Safety Case를 검토**합니다 — Safety Case는 자동 안전 모니터링이 **이용정책 위반 가능성**을 찾았을 때 Anthropic이 열 수 있습니다. EFS는 **켜져 있는 작업 공간의 모든 요청**에 적용되고, 선택 사항인 **고객 관리 키**가 그 작업 공간 데이터를 암호화합니다. |
| User profile | 작업 공간 하나가 **여러 고객의 요청**을 실을 수 있어, **각 요청에 user profile ID**가 붙습니다. **user profile**은 Anthropic이 고객·애플리케이션의 요청을 제공자 자신·다른 고객의 요청과 구분하게 해 주는 **API 레코드**입니다. |
| 두 경로 | **제공자가 키·버킷 보유** → 봉인 데이터·Safety Case가 **제공자 버킷**으로 가고 **제공자 팀이 검토**. **고객이 키·버킷 보유** → 고객의 user profile ID 요청이 **연결된 고객 작업 공간**(EFS 켜짐)으로 가고, 봉인 데이터·Safety Case가 **고객 버킷**으로 가며 **고객 팀이 검토**. |
| 일회 설정 | 약관 수락 → 버킷 연결 → 작업 공간 생성. 이 설정은 **한 번** 합니다. |
| 갈림길 ① | **끝 사용자가 자유 프롬프트를 보내고 자유 출력을 받는가**(promptable 여부) — **어떤 고객이 EFS 자격이 있어야 하는지**를 정합니다. |
| 갈림길 ② | **키와 버킷을 누가 보유하는가** — **Anthropic은 고객이 자기 버킷·키를 원하지 않는 한 제공자가 보유**하길 권장합니다. 이 선택이 **키·버킷 장애의 영향 범위**와 **고객이 제공자 프롬프트의 일부를 볼 수 있는지**를 좌우합니다. 제공자 팀이 고객의 Safety Case에 응답하지 않으면 **Anthropic이 그 고객 또는 제공자의 접근을 중지**할 수 있습니다. |
| 고객 자격 | 자격이 필요한 경우 제공자가 **자체 시스템에서 각 고객의 자격을 확인**해 user profile을 **적격으로 표시**하면 Anthropic이 승인·거절합니다. Anthropic이 "고객이 직접 신청한다"고 알린 경우에는 확인·표시 없이 **각 고객이 자기 버킷·키**를 가집니다. **자격 없는 고객**은 EFS가 꺼진 별도 작업 공간으로 가고, **고객의 고객**에게는 EFS를 제공할 수 없습니다. |

**경로 선택표(원문)**

| 답 | 경로 |
|---|---|
| 예(promptable), **제공자가 키·버킷 보유** | 각 고객이 적격이어야 함 → 고객 온보딩 |
| 아니오, **제공자가 키·버킷 보유** | Claude Platform에서는 자격 확인 없음 → 애플리케이션 전체에 **user profile 하나** 사용. (Claude Platform on AWS 포함 클라우드 플랫폼에서는 계정 팀에 먼저 문의) |
| 어느 쪽이든, **고객이 키·버킷 보유** | 그 고객이 적격이어야 함 → Anthropic 승인까지 고객 온보딩 후 고객 버킷·키 설정 |

### 2.3 이용 가능 플랫폼·모델 (기능 가용성 표)

- **고객 트래픽용 EFS는 일부 모델에서 베타**입니다. 기본 설정 단계는 **Claude Platform** 기준이며, Amazon Bedrock·Claude Platform on AWS·Claude Models on Google Cloud(Anthropic 관리형·Google 관리형)는 플랫폼별 절차를 따릅니다. 그 밖의 플랫폼은 **클라우드 사업자 계정 팀**에 문의합니다.

| 상태 | 클라우드 플랫폼 | 모델 |
|---|---|---|
| **Beta** | Claude API · Claude Platform on AWS · Claude Models on Google Cloud(Anthropic 관리형) | **Claude Fable 5.2 · Fable 5.1 · Fable 5 · Opus 5.5 · Opus 5 · Sonnet 5.5 · Sonnet 5 · Haiku 5.5 · Haiku 4.5 · Opus 4.8 · Opus 4.7 · Opus 4.6 · Sonnet 4.6 · Opus 4.5** |
| **Beta** | Amazon Bedrock (`bedrock-runtime`) | Claude Fable 5.2 · Fable 5.1 · Fable 5 |
| **Beta** | Claude Models on Google Cloud(Google 관리형) | Claude Fable 5.2 · Fable 5.1 · Fable 5 |

---

## 3. 11월 24일 소급 추가 (1건) — data controls API 베타 (Google Cloud Agent Platform)

**원문**

> We’ve added the data controls API, in beta. It sets the Cloud Storage buckets and Cloud KMS keys that Enterprise Frontier Safeguards uses for your project on Google Cloud’s Agent Platform. Setting a key or bucket needs Anthropic’s approval. See [Set a project’s keys and buckets](…).

**확인한 상세** (`setup-google-cloud-agent-platform` 문서의 "Set a project's keys and buckets")

| 항목 | 내용 |
|---|---|
| 무엇 | EFS에서 **Google Cloud 프로젝트의 Cloud Storage 버킷**이 EFS가 다루는 **프롬프트·응답의 암호화 사본**을 보관합니다. **data controls API(베타)** 로 프로젝트의 **Cloud Storage 버킷과 선택 사항인 Cloud KMS 키**를 설정합니다. |
| 호출 위치 | **Agent Platform이 아니라 Claude API**로 호출합니다. |
| 요구 사항 | ① **클라우드 사업자를 통해 관리되지 않는 Claude Console 조직**, ② 요청을 보내거나 키·버킷을 보유한 **각 프로젝트의 소유 증명**, ③ **키·버킷 설정에 대한 Anthropic의 승인**. 전체 절차는 **계정 팀의 설정 가이드**에 있습니다. |
| 적용 시점 | **버킷을 설정해도 프로젝트를 EFS에 옵트인(opt in)하기 전까지는 EFS가 그 버킷을 쓰지 않습니다.** |
| 이전 키·버킷 유지 | **키·버킷 설정을 교체·제거·해제한 뒤에도** Google Cloud에서 그 키·버킷을 **부여한 접근 권한 그대로 계속 동작**시켜야 합니다 — Anthropic이 **이미 저장된 데이터**에 그것이 필요합니다. **프로젝트의 data controls를 조회**하면 이전 키·버킷이 `retired_keys`(java·php `retiredKeys`, csharp·go `RetiredKeys`)·`retired_buckets`(`retiredBuckets` / `RetiredBuckets`)로 옮겨지는 시점과 그 안의 **`expires_at`**(`expiresAt` / `ExpiresAt`) 시간이 나오므로 **그때까지 유지**합니다. EFS가 새 데이터에 더 쓰지 않게 된 뒤에야 retired 목록으로 이동합니다. |
| PHI·BAA | **PHI가 포함된 트래픽에는 EFS를 쓰지 않습니다**(클라우드 사업자와 BAA가 있어도 마찬가지). **Anthropic과 BAA가 있는 회사는 이 플랫폼에서 현재 EFS를 쓸 수 없습니다.** |
| 그 밖의 제한 | **Access Transparency가 Claude Models on Google Cloud(Google 관리형)** 요청을 다루지 않습니다. **EFS는 batch prediction을 포함하지 않습니다.** EFS는 설정 가이드가 나열한 엔드포인트·모델만 다룹니다. |
| API 참조 | `GET/POST /v1/organizations/providers/google/projects/{project_id}/data_controls` (베타) · 조회(`retrieve`) 엔드포인트 |

---

## 4. 실무 포인트

- **EFS "고객 제공"은 파트너(플랫폼 사업자·SI·리셀러)용 기능입니다.** 자사 내부용 EFS와 달리, **한 작업 공간에 여러 고객의 요청**을 실고 **user profile ID**로 고객을 구분합니다. 제공하려면 **Anthropic 승인**이 먼저이고, **자사도 EFS 사용 허가**가 없으면 EFS를 먼저 신청합니다. 제공 상태는 **베타**이며 Commercial Terms·Service Specific Terms가 적용됩니다.
- **"누가 키·버킷을 보유하는가"가 설계의 중심입니다.** Anthropic은 **제공자 보유**를 권장합니다 — 고객이 자기 버킷·키를 요구할 때만 고객 보유로 갑니다. 제공자 보유 시에는 **제공자 팀이 고객의 Safety Case를 검토할 의무**를 지게 되고, 응답하지 않으면 **Anthropic이 고객 또는 제공자 접근을 중지**할 수 있습니다. 장애·프롬프트 노출 범위도 이 선택에 달려 있습니다.
- **자격 확인은 제공자의 몫입니다.** promptable 여부(자유 프롬프트·출력)에 따라 **고객 자격 확인이 필요한지**가 갈립니다. 자격이 없는 고객은 **EFS가 꺼진 별도 작업 공간**으로 보내야 하고, **고객의 고객**은 EFS 대상이 아닙니다. 자유 프롬프트가 없는(non-promptable) 제공은 Claude Platform에서 자격 확인 없이 **user profile 하나**로 운영할 수 있지만, 다른 클라우드 플랫폼에서는 **계정 팀에 먼저 문의**합니다.
- **EFS는 "전체 작업 공간" 단위입니다.** Claude Platform에서 한 번 켜지면 **그 작업 공간의 모든 모델 요청**에 적용됩니다. 일부 트래픽만 EFS로 보내려면 **작업 공간을 나누고** API 키·작업 공간 ID로 라우팅합니다.
- **EFS가 다루지 않는 데이터를 잊지 않습니다.** Messages API 요청 중 EFS 작업 공간의 것은 적용되지만, **코드 실행 컨테이너·Files API 업로드·Batch API 결과·Claude Managed Agents 세션**은 플랫폼이 자체 용도로 저장하므로 **EFS 범위 밖**입니다. **HIPAA 대상이 아니고 BAA 적용도 받지 않으므로 PHI는 보내지 않습니다.** Google Cloud(Google 관리형)에서는 **Access Transparency도 적용되지 않고 batch prediction도 제외**입니다.
- **11/24 소급분(data controls API)은 Google Cloud Agent Platform 전용입니다.** **Claude API로 호출**해 프로젝트의 **Cloud Storage 버킷·Cloud KMS 키**를 설정하며, **클라우드 사업자 관리가 아닌 Console 조직 + 프로젝트 소유 증명 + Anthropic 승인**이 필요합니다. **버킷을 설정해도 옵트인 전에는 쓰이지 않습니다.** 키·버킷을 교체·해제한 뒤에는 **기존 데이터 때문에** `retired_keys`·`retired_buckets`의 **`expires_at`까지 계속 동작**시켜야 합니다.
- **EFS 자체 요금은 없습니다.** Anthropic은 EFS 요금을 받지 않고 모델 동작·API 가격·속도 한도도 그대로입니다. 비용은 **클라우드 저장소 사용료(읽기·쓰기·이그레스)** 로 클라우드 사업자에게 발생합니다.

---

## 5. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Enterprise Frontier Safeguards 개요: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview
- 고객에게 EFS 제공: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms · 기능 가용성: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms#feature-availability
- EFS 신청·설정: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply · https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console
- 고객 소유 저장소: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage · 고객 관리 키: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-managed-keys
- Safety Case 검토·Human Review·Access Transparency: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/flagged-cases · https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency
- Google Cloud Agent Platform 설정(data controls API): https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform · "Set a project's keys and buckets": https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#set-a-projects-keys-and-buckets
- data controls API 참조: https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls · 조회: https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls/retrieve
- user profiles·promptable 여부: https://platform.claude.com/docs/en/manage-claude/user-profiles · https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings
- 직전 정리: `일반자료/2026/12/17/Claude_Platform_릴리즈노트_업데이트_2026-12-17.md` (12월 16일 6건 · 12월 3일 소급 1건)
