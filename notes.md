## Googld Cloud - Agentic Data Cloud

# 1. 엔터프라이즈 컨텍스트 이해

Context Rot (양적 팽창)과 Lost in the Middle 이 겹치면 컨텍스트가 무너진다.

방대한 컨텍스트 x / 정제된 도메인 지식 (토큰의 양이 아니라 정제된 도메인 지식의 밀도)

“ “ 논문 - ELT 에 M(Modeling) 이 추가되어야 함. ELTM 은 Bronze/Silver/ Semantic Gold Layer

시맨틱 (결정론적 수치) + 온톨로지 (관계 기반 추론 극대화) = Semantic Ontology

LLM Wiki vs 정형 온톨로지

>> Knowledge as Code 기반 런타임 컨텍스트 엔지니어링으로 수렴중 <<

모델이 아무리 발전해도 사내 규정, 감사 등은 바뀌지 않고 실행 주체만 사람에서 에이전트로 변경되는 것.

완성형 컨텍스트 레이어: 정형과 실시간, 비정형 런타임 결합

01-05 (정형 데이터) : 메타데이터, 텍손뫼, 온톨로지, 지식 그래프, 시멘틱 레이어
06 (컨텍스트 레이어) : 런타임 번들 즉시 조합

—

## 2. Knowledge Catalog (데이터 카탈로그 및 메타데이터 관리 개요)

Aggregation // Enrichment // Search

비즈니스 용어집 (Glossaires/Category/Term)


제약사항 : VPC-SC 지원 불가(내달 예정), Enrich는 Gemini를 쓰는데 Seoul 리전은 지원 불가

—

## 3. 지식 모델링과 AI 기반 시맨틱 자동화 운영 (Knowledge Modeling)

메타 모델 구조
Glossary vs Custom Aspect vs Entry Link 

보강Enrich 에이전트 - 비즈니스 컨텍스트 셋으로 임베딩, 자동 완료 후 사용자 큐레이션(루프)

Context Set - 에이전트 용 6대 컨텍스트 번들

Entry Group - Bigquery / BigTable 등의 레벨
Entry Type - a
Aspect Type - a

* Console UI

**Knowledge Catalog**
- Manage metadata
  - Glossaries
  - Metadata Types
  - Data domains
  - Connectors
  - Cloud Storage Discovery
- Govern


Graph vs Ontology : 무엇이 연결되었는지의 구조 vs 어떤 행동까지 이어지는가(Actionable)

OKF(비정형) vs OSI(정형)

앤트로픽(Knowledge Wiki)
Knowledge as code 의 방향성은 맞지만 갈래는 춘추전국시대

—

## 4. 비즈니스 지식 체계 구축 전략 및 도입 사례

5대 구성 요소

Grounding. 비즈니스 질문 먼저. 이에 따라 시맨틱 레이어가 필요할수도, 안할수도.
Retrieval. 어떻게 서빙할지.
Self-Improving. 피드백 루프.

OKF 시나리오 아키텍처
1. 정적 원천, 레거시 BI - 비즈니스 문서, 레거시 BI, SQL 을 파서(스킬) 통해 역공학 변환
2. OKF GitOps 원장
3. 시맨틱 거버넌스, 컴파일
4. 대화형 분석 서빙

-
LG유플러스 사례
정형은 잘하지만 비정형은 잘 안됨 -> 공시지원금 가이드, 약관 등이 홈페이지에만 나와있음.

콜 상담사들 콜 로그 기반으로 자주 묻는 질문과 정답지를 만들어 놓음. competency questions, evalutaion set

RAG(80.5) < OKF Wiki(86.5) < Graph (93.3)



