# Claude Platform 릴리즈 노트 업데이트 — 2026년 12월 3일

### 앤트로픽 〈Claude Platform release notes〉 신규 항목 한국어 정리 (2026-12-04 기준)

> **한 줄 요약:** 12월 3일자에 **Anthropic Terraform provider가 베타로 출시**된 1건이 올라왔습니다. Claude Platform 자원을 코드로 정의해 **plan·apply**할 수 있게 되었고, 관리 범위는 **조직 자원(워크스페이스, 서비스 계정, Workload Identity Federation 발급자·규칙)** 과 **Claude Managed Agents 자원(에이전트, 환경, 볼트, 스킬)** 입니다. Terraform Registry에서 소스 주소 **`anthropics/anthropic`** 으로 설치합니다. 베타인 만큼 자원 형식·인자가 바뀔 수 있어 **lock 파일을 커밋해 적용 시점을 직접 고르는 것**이 권장됩니다. 조직 단위로 쓰는 입장에서는 **IAM·WIF·서비스 계정을 콘솔 수작업 대신 코드로 리뷰·재현**할 수 있게 된 것이 핵심 변화입니다.

| 항목 | 내용 |
|---|---|
| 문서 제목 | Claude Platform release notes |
| 원문 URL | https://platform.claude.com/docs/en/release-notes/overview.md (표시 URL: https://platform.claude.com/docs/en/release-notes/overview) |
| 발행 | Anthropic (Claude Platform 공식 문서) |
| 문서 설명(원문) | Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console. |
| 기준일 | 2026-12-04 조회 · 원문 159,271바이트 · SHA-256 `bf7d24b000e0cffce3cab5ab3daf51b7bdff57484fe3eea01c427b9f989a60e6` |
| 새로 추가된 날짜 | **2026년 12월 3일 (1건)** |
| 직전 비교 기준 | 2026년 12월 1일 (이전 스냅샷 상단, 158,045바이트) |
| 이전 스냅샷 대비 diff | **추가 4줄 · 삭제 0줄** — 12월 1일 블록 위에 12월 3일 블록이 삽입되었고, 12월 1일 이하 본문은 그대로입니다(+1,226바이트). |
| 범위 메모(원문) | Claude Code 변경은 이 문서가 아니라 `anthropics/claude-code` 저장소의 CHANGELOG.md에서, Claude 앱 변경은 Claude Help Center의 release notes에서 확인합니다. |

---

## 0. 30초 요약 — 이번에 새로 생긴 것과 경계

| 구분 | 항목 | 실무 의미 |
|---|---|---|
| 🆕 | **Terraform provider 베타**, 소스 주소 `anthropics/anthropic` | Claude Platform 자원을 **코드로 정의하고 리뷰·plan·apply**합니다. 콘솔 클릭 대신 Git 이력으로 변경을 남길 수 있습니다. |
| 🆕 | 조직 자원: **워크스페이스·워크스페이스 멤버·서비스 계정·WIF 발급자·WIF 규칙·외부 키·OpenTelemetry 목적지** | 조직·권한 구성을 **재현 가능한 코드**로 관리합니다. |
| 🆕 | Managed Agents 자원: **에이전트·환경·볼트·볼트 자격증명·스킬·메모리 스토어·메모리·배포** | 에이전트 하네스를 **세션과 분리해 한 번 만들고 계속 쓰는 자원**으로 다룹니다. |
| 🆕 | 클라우드 플랫폼 지원: **Claude Platform on AWS, Claude Models on Google Cloud(Anthropic 관리), Claude Managed Agents on Amazon Bedrock** | Bedrock 판은 **에이전트·메모리 스토어·메모리**만 관리합니다. |
| ⚠️ | **베타** — 자원 형식·인자가 바뀔 수 있음 | lock 파일을 커밋해 릴리스 적용 시점을 직접 정합니다. |
| ⚠️ | **삭제 보호(`deletion_protection`) 기본 켜짐** | `terraform destroy`가 오류로 멈춥니다. 끄려면 별도 apply가 필요합니다. |
| 🔐 | **state는 평문** — 시스템 프롬프트·메모리 내용·스킬 파일이 들어감 | state 저장소(원격 백엔드) 접근 권한을 조직 자원 수준으로 제한해야 합니다. |

---

## 1. 2026년 12월 3일 (1건)

### 1.1 Terraform provider 베타 출시

**원문 (그대로)**

> We've launched the [Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform) in beta, so you can manage Claude Platform resources as code. It manages organization resources, such as workspaces, service accounts, Workload Identity Federation issuers, and federation rules. It also manages Claude Managed Agents resources, such as agents, environments, vaults, and skills. On [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication#claude-models-on-google-cloud-anthropic-managed) and [Claude Platform on AWS](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication#claude-platform-on-aws), you can manage [many of these resources](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior#resources-on-each-cloud-platform). On [Claude Managed Agents on Amazon Bedrock](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication#claude-managed-agents-on-amazon-bedrock), you can manage agents, memory stores, and memories. Install it from the Terraform Registry with the source address `anthropics/anthropic`.

**번역·정리**

- **Terraform provider가 베타로 출시**되어 Claude Platform 자원을 **코드로 관리**할 수 있습니다.
- 관리 대상은 두 갈래입니다.
  - **조직 자원**: 워크스페이스, 서비스 계정, Workload Identity Federation 발급자, federation 규칙 등
  - **Claude Managed Agents 자원**: 에이전트, 환경, 볼트, 스킬 등
- **Claude Models on Google Cloud(Anthropic 관리)** 와 **Claude Platform on AWS** 에서는 이 자원 중 **상당수**를 관리할 수 있습니다.
- **Claude Managed Agents on Amazon Bedrock** 에서는 **에이전트, 메모리 스토어, 메모리**를 관리합니다.
- **Terraform Registry**에서 소스 주소 **`anthropics/anthropic`** 으로 설치합니다.

#### 설치·첫 적용 (원문 문서 기준)

| 항목 | 내용 |
|---|---|
| 요구 사항 | **Terraform 1.11 이상**, **`ant` CLI**, Managed Agents 자원을 쓰려면 Claude Managed Agents 접근 권한이 있는 조직 |
| provider 블록 | `required_providers`에 `anthropic = { source = "anthropics/anthropic" }`을 넣고 `terraform init` |
| 공식 소스 주소 | **`anthropics/anthropic`이 유일한 공식 주소**입니다. provider는 Anthropic 자격증명에 접근하므로 다른 주소에서 설치한 provider는 자격증명을 읽을 수 있습니다. |
| 조직 고정 | Claude API에서는 `organization_id`가 **필수**입니다. provider는 plan·apply 전에 자격증명이 그 조직 소속인지 확인하고, 아니면 **거부**합니다. ID는 Console의 Organization settings 또는 `ant auth status`에서 확인합니다. |
| 워크스페이스 고정 | `workspace_id`는 **선택**이며, 지정하면 자격증명이 실제로 활동하는 워크스페이스와 일치하는지 검사합니다. |
| 로그인 | 터미널에서는 `ant auth login`으로 프로필을 만들고, 그 프로필을 provider가 사용합니다. 셸에 `ANTHROPIC_API_KEY`·`ANTHROPIC_AUTH_TOKEN`이 있으면 **로그인보다 우선**하므로 `unset` 합니다. |
| 파이프라인 | Workload Identity Federation을 쓰고, 규칙의 `oauth_scope`·서비스 계정 역할로 권한을 제한합니다. GitHub Actions에서는 프로필을 쓰지 않으면 `terraform apply`가 실패합니다(plan·apply가 두 번 연결되는데 기본적으로 JWT는 1회만 허용). |

자격증명 탐색 순서(원문): ① provider 블록의 `profile`·`api_key`·`auth_token` → ② `ANTHROPIC_API_KEY` → ③ `ANTHROPIC_AUTH_TOKEN` → ④ `ANTHROPIC_PROFILE`이 가리키는 프로필 → ⑤ federation 환경변수 → ⑥ 활성 프로필.

#### 자원과 `terraform destroy`가 하는 일 (원문 표)

**조직 자원** (Admin API 호출)

| 자원 | `terraform destroy` 동작 |
|---|---|
| `anthropic_workspace` | 워크스페이스와 그 **Developer API 키를 영구 보관(archive)** |
| `anthropic_workspace_member` | 워크스페이스에서 사용자 제거 |
| `anthropic_service_account` | 서비스 계정 **영구 보관** |
| `anthropic_workspace_service_account` | 워크스페이스에서 제거. **기본 워크스페이스**에서는 역할을 `workspace_user`로 되돌리기만 함 |
| `anthropic_federation_issuer` | 발급자 **영구 보관** |
| `anthropic_federation_rule` | 규칙 **영구 보관** |
| `anthropic_federation_rule_workspace` | 그 워크스페이스에서 규칙 비활성화. `applies_to_all_workspaces = true`인 규칙은 계속 활성 |
| `anthropic_external_key` | 키 설정 삭제. 단 **그 키를 쓰는 워크스페이스(보관된 것 포함)가 없을 때만** 가능하고, 워크스페이스에 연결하는 것은 되돌릴 수 없음 |
| `anthropic_beta_telemetry_destination` | 목적지 삭제 |

**Managed Agents 자원**

| 자원 | `terraform destroy` 동작 |
|---|---|
| `anthropic_beta_agent` | 에이전트와 그 배포를 **영구 보관** |
| `anthropic_beta_environment` | 환경 삭제 |
| `anthropic_beta_vault` | 볼트 삭제 |
| `anthropic_beta_vault_credential` | 자격증명 삭제 |
| `anthropic_skill` | 스킬과 **모든 버전** 삭제 |
| `anthropic_beta_memory_store` | 스토어 삭제 |
| `anthropic_beta_memory` | 문서 삭제 |
| `anthropic_beta_deployment` | 배포를 **영구 보관**하고 스케줄 종료 |

`beta_` 자원은 매 호출에 해당 beta API 헤더를 붙입니다.

#### 클라우드 플랫폼별 범위 (원문 문서 기준)

| 플랫폼 | provider 블록 | 관리 가능한 자원 |
|---|---|---|
| **Claude API** | `organization_id`(필수), `workspace_id`(선택) | 위 표의 조직·Managed Agents 자원 전체 |
| **Claude Platform on AWS** | `platform = "aws"`, `aws_region`, `aws_account_id`, `workspace_id` | `anthropic_workspace`, `anthropic_external_key`, `anthropic_beta_telemetry_destination`, `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault`, `anthropic_beta_vault_credential`, `anthropic_skill`, `anthropic_beta_memory_store`, `anthropic_beta_memory`, `anthropic_beta_skill`, `anthropic_compliance_settings`, `anthropic_models` 데이터 소스 |
| **Claude Models on Google Cloud (Anthropic 관리)** | `platform = "google_cloud"`, `google_cloud_project`, `workspace_id` | `anthropic_external_key`, `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault`, `anthropic_beta_vault_credential`, `anthropic_skill`, `anthropic_beta_memory_store`, `anthropic_beta_memory`, `anthropic_beta_deployment`, `anthropic_beta_skill`, `anthropic_compliance_settings`, `anthropic_models`·`anthropic_rate_limits`·`anthropic_workspace_rate_limits`·`anthropic_workspaces` 데이터 소스 |
| **Claude Managed Agents on Amazon Bedrock** | `platform = "bedrock"`, `aws_region`, `aws_account_id`, `workspace_id`(Bedrock 프로젝트, 기본 `default`) | `anthropic_beta_bedrock_agent`, `anthropic_beta_bedrock_memory_store`, `anthropic_beta_bedrock_memory` |

> Bedrock 판에서는 `workspace_id`가 **Amazon Bedrock 프로젝트**를 가리키고(`default` 또는 `proj_`로 시작하는 ID), provider는 프로젝트 존재를 확인하지 않으며 IAM 역할·프로젝트를 만들지 않습니다. `AWS_BEARER_TOKEN_BEDROCK`가 설정돼 있으면 provider가 **멈춥니다**(Bedrock API 키를 받지 않음).

#### 운영상 알아 둘 것 (원문 문서 기준)

- **삭제 보호**: `deletion_protection`이 기본 `true`입니다. 켜져 있으면 destroy·교체가 계획 단계에서 실패하고 아무것도 지워지지 않습니다. provider가 **state에서 값을 읽으므로**, 한 번의 apply로 보호를 끄고 동시에 삭제할 수 없습니다. 자원 블록을 지워도 보호가 유지되는 점이 `lifecycle { prevent_destroy = true }`와 다릅니다.
- **강제 교체**: `-replace`·`replace_triggered_by`·tainted 자원으로 교체가 강제되면 Terraform이 provider에 알리지 않아, 계획이 통과해도 apply가 실패하며 그 전에 **의존 자원이 삭제될 수 있습니다**.
- **삭제가 곧 보관인 자원**: 워크스페이스·서비스 계정·발급자·규칙·에이전트·배포는 destroy가 **영구 보관**입니다. 재생성해도 같은 ID로 돌아오지 않습니다.
- **state 내용**: state와 plan 출력은 평문이며 PR 코멘트·CI 로그에도 보입니다. 자유 텍스트로는 **에이전트 시스템 프롬프트, 커스텀 도구 스키마, 메모리 내용, `content`로 쓴 스킬 파일**이 들어갑니다(`source`로 준 스킬 파일은 해시만). 볼트 자격증명의 비밀 인자(`token_wo`·`secret_value_wo`)와 배포의 GitHub 토큰은 **write-only**로 state에 남지 않지만, 값 변경을 Terraform이 감지하지 못하므로 `*_wo_version`을 올려 다시 보내야 합니다.
- **에이전트 버전**: 에이전트를 바꾸는 apply마다 **서버 측 버전이 새로 생깁니다**. 세션은 ID만 지정하면 최신 버전을, 버전까지 지정하면 그 버전에 고정됩니다.
- **스킬 파일**: `anthropic_skill`은 폴더를 스킬로 게시하며, `SKILL.md`가 최상위 폴더 바로 아래에 있어야 하고 폴더 이름이 frontmatter의 `name`과 같아야 합니다. `display_name`이나 `name`을 바꾸면 **스킬이 교체되어 모든 버전이 삭제**됩니다.
- **자격증명 범위**: Managed Agents 자원은 federation 규칙의 `workspace:developer` 또는 로그인(기본 scope)으로, 조직 자원은 `org:admin`(federation 규칙 또는 `--scope org:admin` 로그인) 또는 Admin API 키로 관리합니다. `org:admin`이 없으면 서비스 계정·WIF 자원 요청이 **"not found"** 로 돌아옵니다.
- **오류 보고**: API 오류 시 provider가 메시지·유형·엔드포인트·**request ID**를 함께 보여 줍니다. 이슈에는 request ID를 붙입니다.

---

## 2. 실무 체크리스트

1. **도입 여부 판단**: 조직·권한(워크스페이스, 서비스 계정, WIF)을 콘솔에서 반복 수작업하고 있다면 provider로 옮길 실익이 큽니다. 반대로 한 번 만든 뒤 거의 바꾸지 않는 Managed Agents만 쓴다면 이득이 작습니다.
2. **버전 고정**: 베타이므로 `terraform init` 후 **`.terraform.lock.hcl`을 커밋**해 릴리스 적용 시점을 직접 정합니다.
3. **자격증명 분리**: 조직 자원과 Managed Agents 자원을 한 구성에서 관리할 때는 **provider 블록을 두 개**(기본=워크스페이스 로그인, alias=조직 프로필)로 나눠 각 블록에 필요한 권한만 줍니다. 공유 runner에 장기 org:admin 자격증명을 두지 않습니다.
4. **CI는 프로필로**: GitHub Actions는 JWT가 1회만 허용되어 federation 환경변수만으로는 `terraform apply`가 실패합니다. **federation 프로필 파일 + `ANTHROPIC_PROFILE`** 을 씁니다.
5. **삭제 보호 절차 문서화**: destroy가 필요할 때 `deletion_protection = false`를 먼저 apply하고 그다음 destroy하는 2단계를 런북에 적어 둡니다.
6. **state 백엔드**: 평문 state에 시스템 프롬프트·메모리 내용이 들어가므로 원격 백엔드의 접근 권한과 잠금(locking)을 먼저 정합니다.
7. **기존 자원 가져오기**: 콘솔에 이미 있는 워크스페이스·서비스 계정·WIF 발급자는 import로 state에 넣고, `name`을 기존 값과 맞춥니다.

---

## 3. 원문 링크

- 릴리즈 노트: https://platform.claude.com/docs/en/release-notes/overview.md
- Terraform provider 문서: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform
- 인증(파이프라인·터미널·클라우드 플랫폼): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication
- 동작 방식(자격증명·destroy·state): https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior
- GitHub 저장소: https://github.com/anthropics/terraform-provider-anthropic
- Terraform Registry: https://registry.terraform.io/providers/anthropics/anthropic/latest/docs
