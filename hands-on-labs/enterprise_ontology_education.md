# Enterprise Ontology Education

## 1. 실습 개요 (Overview)

본 워크숍은 동일한 K마켙(K-Market) 이커머스 원천 데이터(정형 CSV 8종 · 비정형 법령/내규 PDF 10종 · OKF v0.2 마크다운 번들)를 사용하여, 단순 RAG + SQL 에이전트(`kmarket_rag_agent`)의 한계를 Google Cloud 기반 두 가지 아키텍처로 해결·비교하는 핸즈온입니다.

- Track 1 (Knowledge Studio & 원격 MCP): Knowledge Studio의 Context Set · Entry Links · Data Product로 비즈니스 규칙을 관리하고, 원격 MCP(`lookup_context`)로 에이전트에 실시간 주입합니다.
- Track 2 (Spanner & BigQuery Property Graph): Cloud Spanner(OLTP) + BigQuery(OLAP)를 무복제 연합하고, BigQuery Property Graph와 GCS `ObjectRef`로 멀티홉 추론 및 정본 원문 인출을 구현합니다.
---
## 2. 내 Qwiklabs 실습 환경 정보

좌측 상단의 **Start Lab**을 클릭하면 아래 값이 자동으로 채워집니다.

| 항목 | 할당 값 |
|---|---|
| GCP Project ID | `{{{project_0.project_id |
| 실습 계정 (Username) | `{{{user_0.username |
| 전용 GCS 버킷명 | `gs://kmarket-okf-{{{project_0.project_id |
| 기본 리전	| `us-central1` (비교용 RAG 코퍼스만 `us-west1` 자동 생성) |

## 3. 트랙 한눈에 비교 (선택 가이드)

목표와 실습 시간에 맞춰 Track 1 또는 Track 2 중 하나를 선택해 진행하세요.

| 구분 | Track 1 · Knowledge Studio & MCP | Track 2 · Spanner & BQ Property Graph |
|---|---|---|
| 핵심 스택 | Knowledge Studio(Context Set · Entry Links · Data Product) · 원격 MCP | Cloud Spanner · BigQuery 연합 뷰 · Property Graph · `ObjectRef` |
| 비교 에이전트	| `kmarket_rag_agent` (9.5/21) vs `kmarket_context_agent` (21/21) | `kmarket_rag_agent` (13/20) vs `kmarket_graph_agent` (20/20) |
| 핵심 체험 | UI 기반 시맨틱 큐레이션 · 코드 수정 없는 신규 테이블/규칙 즉시 반영 | OLTP+OLAP 무복제 연합 · 멀티홉 GQL 추론 · 정본 조문 원문 인출 |
| 실습 단계 | Step 1 ~ Step 3 | Step 0 ~ Step 5 |
| 예상 소요 | 약 40~60분 | 약 60~90분 |
| 배포 패키지 | `gs://hands-on-ontology-krda/ks-hands-on.tar.gz` | `gs://hands-on-ontology-krda/hands-on.tar.gz` |

## 4. 트랙별 실습 요약 및 웹 가이드 바로가기

### Track 1. Knowledge Studio & 원격 MCP (Context Engineering)

👉 Track 1 웹 가이드 바로가기: https://ks-guide-web-71836519828.us-central1.run.app/#tab-overview

- Step 1. 환경 셋팅 & 신규 테이블 추가: 필수 API 활성화, 원격 MCP(`dataplex.googleapis.com/mcp`) 확인, K-Market 원장·Knowledge Studio 시드(89개 엔트리 · 274개 Entry Links)·비교용 RAG 코퍼스 일괄 적재 후 신규 테이블(`channel_promo_budget`) 추가
- Step 2. Knowledge Studio UI 큐레이션 & MCP 검증: 시맨틱 그래프 탐색 후, 신규 테이블에 비즈니스 용어(`고효율 집중투자 채널`)·조인 및 ROAS 가드레일(`concepts_channel_budget_roas_guardrail`)·Entry Links 연결 및 `lookup_context` YAML 검증
- Step 3. ADK Web 에이전트 비교: `adk web` 에서 신규 테이블 문항 포함 7문항으로 `kmarket_rag_agent` 와  `kmarket_context_agent` 의 정답률·생성 SQL·인용 근거 비교

### Track 2. Spanner & BigQuery Property Graph (Ontology GraphRAG)

👉 Track 2 웹 가이드 바로가기: https://kmarket-hands-on-guide-977852254605.asia-northeast3.run.app/#tab-overview

- Step 0. 비즈니스 사전 정의 & CQ 합의: 부서별(MD·CS·정산·준법) 용어·본칙/단서 특례(`l1.yaml`) 및 인수 기준 질의(`competency_questions.yaml`) 확인
- Step 1. GCS 데이터·OKF 적재 & Knowledge Catalog 등록: PDF 10종·OKF 번들 업로드 및 Knowledge Catalog(`ecommerce-okf`, 85개 엔트리 · 7개 용어, 폐기 내규 `deprecated` 통제) 등록
- Step 2. Cloud Spanner OLTP & BigQuery OLAP 연합: Spanner 트랜잭션 원장(5종)과 BigQuery 마스터(3종) 적재 및 `EXTERNAL SCHEMA` 연합 뷰(`ont_*`) 구성
- Step 3. BigQuery Property Graph 구축: `kmarket_ontology.ecommerce_graph` 생성(`OBJ.MAKE_REF` 포함) 및 그래프 엔트리 클래스 앵커 부착
- Step 4. RAG vs Graph Agent 구현: Vertex AI RAG 코퍼스 준비 후 ADK 기반 `kmarket_rag_agent`와  `kmarket_graph_agent` 구성
- Step 5. 비교 구동 & CQ 평가: `adk web` 에서 복합 비즈니스 질의를 두 에이전트에 실행해 정확도·근거 조문·거버넌스 안전성 비교

## 5. 실습 시작 절차 (공통)

1. 좌측 상단의 Start Lab을 누르고 발급된 계정(`{{{user_0.username | "Username"}}}`)으로 Open Google Cloud Console에 로그인합니다.
2. 콘솔 우측 상단의 Cloud Shell 활성화(`>_`)를 열고 프로젝트를 기본 설정합니다.
```
gcloud config set project {{{project_0.project_id | "PROJECT_ID"}}}
```
1. 선택한 트랙의 웹 가이드 링크를 새 탭으로 엽니다.
2. 웹 가이드 상단 GCP Project ID 배너에 아래 프로젝트 ID를 입력하고 [적용]을 누릅니다(모든 CLI·SQL 명령어가 본인 프로젝트로 자동 치환됩니다).
```
{{{project_0.project_id | "PROJECT_ID"}}}
```
1. 웹 가이드의 단계별 안내에 따라 실습을 진행합니다.

## 6. 실습 시 주의사항

- 한 랩 세션에서는 1개 트랙 선택 진행 권장: Track 1과 Track 2는 동일한 BigQuery 데이터셋(`kmarket_ecommerce`, `kmarket_ontology`), GCS 버킷(`gs://kmarket-okf-{{{project_0.project_id | "PROJECT_ID"}}}`), 용어집(`kmarket-ecommerce-glossary`), RAG 코퍼스(`kmarket-rag-pdfs`) 및 `adk web` 포트(`8080`)를 사용합니다. 두 트랙을 같은 프로젝트에서 섞어 실행하면 테이블/뷰가 덮어씌워질 수 있으므로 트랙 하나를 선택해 완주하세요.
- 리전 고정 (`us-central1`): 데이터셋 · 버킷 · Knowledge Studio 리소스는 모두 `us-central1`에 생성됩니다. 비교 대조군용 Vertex AI RAG Engine 코퍼스만 신규 프로젝트 Spanner 모드 제한으로 스크립트가 자동으로 `us-west1`에 생성하며, 에이전트는 전체 리소스 경로로 자동 참조합니다.
- Vertex AI 콘솔 배너 안내: 콘솔에서 RAG 코퍼스를 확인할 때 상단에 `Enable APIs to access full platform capabilities.` 배너가 보일 수 있으나 부가 기능 권장 API 안내일 뿐이므로 무시해도 됩니다(실습 필수 API는 Step 1에서 자동 활성화됩니다).