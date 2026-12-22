# 『AI 엔지니어를 위한 에이전트 완벽 가이드』 실습 노트북

『AI 엔지니어를 위한 에이전트 완벽 가이드』(원서 『AI Agents: The Definitive Guide』, Nicole Koenigstein, O'Reilly)의 한국어판 실습 저장소입니다.

원서 저장소의 노트북을 한국 독자가 바로 실행할 수 있게 다시 만들었습니다.

- **키 하나로 시작:** 기본 실습은 OpenRouter API 키 하나로 실행됩니다. LLM 호출, 임베딩, 웹 검색을 모두 OpenRouter로 처리합니다.
- **한국어 실습:** 설명, 프롬프트, 예시 시나리오를 한국어와 한국 상황으로 바꿨습니다.
- **최신 패키지:** 2026년 11월 기준 최신 패키지 버전에서 작동을 확인했습니다.

번역서의 코드 목록은 이 저장소를 기준으로 합니다. 원서와 다른 부분은 번역서 본문과 각 노트북 첫머리에 밝혀 두었습니다.

## 시작하기

### 1. OpenRouter API 키 만들기

1. [openrouter.ai](https://openrouter.ai)에 가입하고 크레딧을 충전합니다. 기본 실습 전체를 한 번씩 실행하는 데 몇 달러 정도 듭니다(모델 가격과 실행 횟수에 따라 달라짐).
2. [Keys](https://openrouter.ai/settings/keys) 화면에서 키를 만듭니다. `sk-or-`로 시작하는 문자열입니다.

### 2-A. 코랩에서 실행하기(기본)

1. 아래 노트북 목록에서 '코랩에서 열기' 배지를 누릅니다.
2. 코랩 왼쪽의 열쇠 아이콘(보안 비밀)을 누르고 `OPENROUTER_API_KEY`라는 이름으로 키를 등록합니다. '노트북 액세스'를 켭니다.
3. 맨 위 셀부터 차례로 실행합니다. 첫 번째 코드 셀이 필요한 패키지를 설치하고, 두 번째 코드 셀이 키를 읽습니다.

선택 실습에 필요한 다른 키(E2B, LangSmith 등)도 같은 방법으로 등록합니다.

설치 셀을 실행하면 `ERROR: pip's dependency resolver does not currently take into account …`로 시작하는 빨간 글씨가 나올 수 있습니다. 실습 패키지가 코랩에 미리 깔린 패키지(google-colab, google-adk, transformers 등)와 다른 버전을 요구한다는 경고입니다. 실습 실행에는 영향이 없으니 다음 셀로 넘어가면 됩니다. 노트북마다 새 런타임에서 실행하는 것을 권합니다. 한 런타임에서 여러 노트북을 이어 실행하면 앞 노트북이 설치한 패키지 때문에 경고가 늘어납니다.

### 2-B. 내 컴퓨터에서 실행하기

[uv](https://docs.astral.sh/uv/)가 필요합니다.

```bash
git clone https://github.com/TeeDDub/ai-agents-guide-ko.git
cd ai-agents-guide-ko
uv sync --all-extras
cp .env.example .env   # .env 파일을 열어 OPENROUTER_API_KEY를 채웁니다
```

그다음 VS Code나 Jupyter에서 노트북을 열고, 커널로 저장소의 `.venv`를 고릅니다. 터미널에서 Jupyter를 열려면 `uv run --with jupyterlab jupyter lab`을 실행합니다.

운영체제별로 따로 설치할 것:

- **2장 CoT(Pyodide 샌드박스):** [Deno](https://deno.com)가 필요합니다. macOS는 `brew install deno`.
- **2장 CoT(SVG 차트 변환):** macOS는 `brew install cairo`가 필요합니다.
- **6장 E2B 대안, 9장 Langfuse 대안:** Docker가 필요합니다.

## 실습 구분

- **기본 실습:** OpenRouter 키 하나로 실행합니다.
- **선택 실습(GPU):** 코랩의 GPU 런타임이 필요합니다. [런타임] > [런타임 유형 변경]에서 GPU를 고르세요.
- **선택 실습(외부 서비스):** 원서처럼 해당 서비스의 키가 필요합니다. 일부는 로컬 Docker로 키 없이 실행하는 방법을 노트북에 안내합니다.

## 노트북 목록

<!-- NOTEBOOK-TABLE:START -->
| 노트북 | 내용 | 구분 | 필요한 키 | 코랩 |
|---|---|---|---|---|
| [ch01_code_examples.ipynb](ch01/ch01_code_examples.ipynb) | 1장. LLM에서 에이전트로: 기본 설계도 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch01/ch01_code_examples.ipynb) |
| [ch02_CoT.ipynb](ch02/ch02_CoT.ipynb) | 2장. 아키텍처와 패턴: 사고 사슬(CoT) | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_CoT.ipynb) |
| [ch02_HITL.ipynb](ch02/ch02_HITL.ipynb) | 2장. 아키텍처와 패턴: 휴먼 인 더 루프(HITL) | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_HITL.ipynb) |
| [ch02_ToT.ipynb](ch02/ch02_ToT.ipynb) | 2장. 아키텍처와 패턴: 사고 트리(ToT) | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_ToT.ipynb) |
| [ch02_hierarchical_agent_teams.ipynb](ch02/ch02_hierarchical_agent_teams.ipynb) | 2장. 아키텍처와 패턴: 계층적 에이전트 팀 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_hierarchical_agent_teams.ipynb) |
| [ch02_react.ipynb](ch02/ch02_react.ipynb) | 2장. 아키텍처와 패턴: ReAct | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_react.ipynb) |
| [ch02_swarms.ipynb](ch02/ch02_swarms.ipynb) | 2장. 아키텍처와 패턴: 스웜 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch02/ch02_swarms.ipynb) |
| [ch03_ART_RULER.ipynb](ch03/ch03_ART_RULER.ipynb) | 3장. 고급 계획과 추론: ART와 RULER로 수학 에이전트 학습하기 | 선택(GPU) | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch03/ch03_ART_RULER.ipynb) |
| [ch03_RULER_cat_poems.ipynb](ch03/ch03_RULER_cat_poems.ipynb) | 3장. 고급 계획과 추론: RULER로 고양이 시 채점하기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch03/ch03_RULER_cat_poems.ipynb) |
| [ch03_TreeQuest.ipynb](ch03/ch03_TreeQuest.ipynb) | 3장. 고급 계획과 추론: TreeQuest로 답변 다듬기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch03/ch03_TreeQuest.ipynb) |
| [ch04_supervisor_agent_team.ipynb](ch04/ch04_supervisor_agent_team.ipynb) | 4장. 모델 선택: 슈퍼바이저가 이끄는 연구 팀 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch04/ch04_supervisor_agent_team.ipynb) |
| [ch05_deep_agents.ipynb](ch05/ch05_deep_agents.ipynb) | 5장. 딥 에이전트: 실행 전에 계획하기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch05/ch05_deep_agents.ipynb) |
| [ch05_mcp_langgraph.ipynb](ch05/ch05_mcp_langgraph.ipynb) | 5장. LangGraph에서 MCP 서버 쓰기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch05/ch05_mcp_langgraph.ipynb) |
| [ch05_MCP_server_composio.ipynb](ch05/ch05_MCP_server_composio.ipynb) | 5장. Composio로 큰 도구 생태계 다루기 | 선택(외부 서비스) | OpenRouter, COMPOSIO_API_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch05/ch05_MCP_server_composio.ipynb) |
| [ch05_product_reliability_rule.ipynb](ch05/ch05_product_reliability_rule.ipynb) | 5장. 곱의 신뢰도 규칙으로 본 멀티 에이전트 시스템의 신뢰도 | 기본 | 없음 | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch05/ch05_product_reliability_rule.ipynb) |
| [ch05_pydantic_agent_consistency.ipynb](ch05/ch05_pydantic_agent_consistency.ipynb) | 5장. Pydantic 컨트랙트로 에이전트의 일관성 지키기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch05/ch05_pydantic_agent_consistency.ipynb) |
| [ch06_A2A_MCP_Governed.ipynb](ch06/ch06_A2A_MCP_Governed.ipynb) | 6장. A2A 통제기로 MCP 도구 실행 다스리기 | 선택(외부 서비스) | OpenRouter, EXA_API_KEY, SERPAPI_API_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch06/ch06_A2A_MCP_Governed.ipynb) |
| [ch06_langgraph_E2B.ipynb](ch06/ch06_langgraph_E2B.ipynb) | 6장. E2B 클라우드 샌드박스와 LangGraph | 선택(외부 서비스) | OpenRouter, E2B_API_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch06/ch06_langgraph_E2B.ipynb) |
| [ch06_programmatic_tool_calling_monty.ipynb](ch06/ch06_programmatic_tool_calling_monty.ipynb) | 6장. Monty로 하는 프로그래밍 방식 도구 호출 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch06/ch06_programmatic_tool_calling_monty.ipynb) |
| [ch07_hardening_backbone.ipynb](ch07/ch07_hardening_backbone.ipynb) | 7장. 실제 제품에 에이전트 배포하기: 에이전트 루프 강화 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch07/ch07_hardening_backbone.ipynb) |
| [ch07_inference_backends.ipynb](ch07/ch07_inference_backends.ipynb) | 7장. 실제 제품에 에이전트 배포하기: 추론 백엔드 | 선택(GPU) | 없음 | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch07/ch07_inference_backends.ipynb) |
| [ch07_model_fallback.ipynb](ch07/ch07_model_fallback.ipynb) | 7장. 실제 제품에 에이전트 배포하기: 모델 폴백과 구조화된 출력 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch07/ch07_model_fallback.ipynb) |
| [ch08_OWASP_ASI_2026.ipynb](ch08/ch08_OWASP_ASI_2026.ipynb) | 8장. 에이전트 시스템의 기초 평가와 운영 관찰: OWASP ASI 02 위협 테스트 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch08/ch08_OWASP_ASI_2026.ipynb) |
| [ch08_eval_harness.ipynb](ch08/ch08_eval_harness.ipynb) | 8장. 에이전트 시스템의 기초 평가와 운영 관찰: 평가 하네스 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch08/ch08_eval_harness.ipynb) |
| [ch09_agentvista.ipynb](ch09/ch09_agentvista.ipynb) | 9장. 평가: AgentVista로 멀티모달 에이전트 비교하기 | 선택(외부 서비스) | OpenRouter, SERPAPI_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch09/ch09_agentvista.ipynb) |
| [ch09_example_external_evaluation_pipelines_Langfuse.ipynb](ch09/ch09_example_external_evaluation_pipelines_Langfuse.ipynb) | 9장. 평가: Langfuse 트레이스로 외부 평가 파이프라인 만들기 | 선택(외부 서비스) | OpenRouter, LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch09/ch09_example_external_evaluation_pipelines_Langfuse.ipynb) |
| [ch09_example_external_evaluation_pipelines_langsmith.ipynb](ch09/ch09_example_external_evaluation_pipelines_langsmith.ipynb) | 9장. 평가: LangSmith 트레이스로 외부 평가 파이프라인 만들기 | 선택(외부 서비스) | OpenRouter, LANGSMITH_API_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch09/ch09_example_external_evaluation_pipelines_langsmith.ipynb) |
| [ch09_ruler_trace_answer_ranking_langsmith.ipynb](ch09/ch09_ruler_trace_answer_ranking_langsmith.ipynb) | 9장. 평가: RULER로 트레이스 답변 순위 매기기(LangSmith) | 선택(외부 서비스) | OpenRouter, LANGSMITH_API_KEY | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch09/ch09_ruler_trace_answer_ranking_langsmith.ipynb) |
| [ch10_agent_memory_langgraph.ipynb](ch10/ch10_agent_memory_langgraph.ipynb) | 10장. 메모리: LangGraph로 만드는 단기·장기 메모리 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch10/ch10_agent_memory_langgraph.ipynb) |
| [ch10_memory_no_memory.ipynb](ch10/ch10_memory_no_memory.ipynb) | 10장. 메모리: 기억 없는 챗봇과 기억하는 챗봇 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch10/ch10_memory_no_memory.ipynb) |
| [ch10_memory_topologies.ipynb](ch10/ch10_memory_topologies.ipynb) | 10장. 메모리: 서브에이전트의 메모리 범위 | 기본 | 없음 | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch10/ch10_memory_topologies.ipynb) |
| [ch11_agent_cost_estimator_based_on_topology.ipynb](ch11/ch11_agent_cost_estimator_based_on_topology.ipynb) | 11장. 연산에서 비용으로: 토폴로지별 에이전트 비용 추정기 | 기본 | 없음 | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch11/ch11_agent_cost_estimator_based_on_topology.ipynb) |
| [ch11_memoizing_swarm_research_engine.ipynb](ch11/ch11_memoizing_swarm_research_engine.ipynb) | 11장. 연산에서 비용으로: 메모이제이션 스웜 리서치 엔진 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch11/ch11_memoizing_swarm_research_engine.ipynb) |
| [ch11_memory_footprint_throughput_and_GPU_requirements.ipynb](ch11/ch11_memory_footprint_throughput_and_GPU_requirements.ipynb) | 11장. 연산에서 비용으로: 메모리 사용량·처리량·GPU 요구 사항 | 기본 | 없음 | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch11/ch11_memory_footprint_throughput_and_GPU_requirements.ipynb) |
| [ch12_LlamaFirewall.ipynb](ch12/ch12_LlamaFirewall.ipynb) | 12장. 에이전트 보안: LlamaFirewall로 프롬프트 방화벽 만들기 | 기본 | OpenRouter | [![코랩에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeeDDub/ai-agents-guide-ko/blob/main/ch12/ch12_LlamaFirewall.ipynb) |
<!-- NOTEBOOK-TABLE:END -->

## 원서 저장소와 다른 점

- 검색 도구(SerpAPI, Tavily, Exa)를 OpenRouter 웹 검색으로 바꿨습니다. 원서와 같은 도구 이름으로 에이전트가 직접 호출합니다.
- OpenAI·Nebius를 직접 호출하던 코드를 OpenRouter로 바꿨습니다. 모델 이름은 `openai/gpt-5.4-mini`처럼 OpenRouter 형식입니다.
- OpenRouter에서 내려간 모델(`claude-3.5-haiku`, `gemini-2.0-flash`, `o4-mini`, `qwen3-max-thinking`)을 현재 모델로 바꿨습니다.
- 원서 노트북에서 반복되던 셀을 번역서 예제 흐름에 맞춰 정리했습니다.
- 실제 실행에서 드러난 버그를 고쳤습니다(예: 1장 계산기 도구가 `^`를 거듭제곱으로 처리하지 못하던 문제).

원서 코드와 달라진 점은 번역서 본문의 코드 목록과 옮긴이 주에 반영했습니다.

## 출처

원서 실습 코드: [Nicolepcx/ai-agents-the-definitive-guide](https://github.com/Nicolepcx/ai-agents-the-definitive-guide). 한국어판 저장소는 출판사와 저자의 협의에 따라 원서 코드를 바탕으로 만들었습니다.
