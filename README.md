# MetaCog (메타코그)

학생들이 ChatGPT 한테 정답만 묻고 스스로 안 풀어서 생각하는 힘이 떨어지는 문제를 해결하기 위한 학습 도우미 에이전트입니다. 
정답을 바로 알려주지 않고 **힌트와 되묻는 질문**으로 응답해서, 학생이 스스로 답에 도달하도록 옆에서 도와주는 것이 목표입니다.

이름은 **Meta**(메타인지 — 자기 생각을 생각하는 능력) + **Cog**(인지/톱니바퀴)의 합성어입니다.

## 과제 요구사항 충족

- **노드 4개** (3개 이상 충족) — `analyze`, `respond_with_hint`, `search_examples`, `summarize`
- **Conditional Edge** (1개 이상 충족) — `analyze` 다음에 학생 메시지 종류에 따라 `hint` / `search` / `summary` 세 갈래로 분기
- **Tool** (1개 이상 충족) — `web_search_tool`. 기본은 키 없이 쓰는 DuckDuckGo 검색이고, `.env` 에 `TAVILY_API_KEY` 가 있으면 자동으로 Tavily 검색으로 업그레이드됩니다.

## 그래프 구조

```
START → analyze → ┬─ "hint"    → respond_with_hint            → END
                  ├─ "search"  → search_examples (web_search) → END
                  └─ "summary" → summarize                    → END
```

각 노드 역할을 짧게 설명하면 다음과 같습니다. 
`analyze` 는 학생의 마지막 메시지를 LLM 으로 분류해서 어느 분기로 갈지 결정합니다. 
`respond_with_hint` 는 정답을 직접 주지 않고 비유나 되묻는 질문으로 학생의 사고를 유도합니다. 
`search_examples` 는 학생이 "예시 보여줘", "실제로 어디 쓰여?" 같은 구체 사례를 요구하면 발동하는데, 검색 쿼리를 만들어서 
`web_search_tool` 로 자료를 가져온 다음 그 결과를 그대로 정리해 주는 게 아니라 "이 사례에서 어떤 원리가 보일까?" 식의 되묻는 질문으로 가공합니다. 
`summarize` 는 학생이 "왜냐하면 ~기 때문에" 처럼 자기 말로 핵심을 설명했을 때 칭찬과 함께 핵심을 정리해 줍니다.

## 실행

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # OPENAI_API_KEY 채우기 (TAVILY_API_KEY 는 선택)
jupyter notebook metacog.ipynb
```

## 분기 발동 예시

학습 주제를 입력한 뒤 자유롭게 대화하면 됩니다. "재귀 함수가 뭐야?" 나 "정답 알려줘" 같은 일반 질문은 
`respond_with_hint` 로 가서 힌트만 받게 되고, "재귀 함수가 실제로 어디에 쓰여?" 처럼 구체 사례를 물으면 
`search_examples` 가 웹 검색을 호출해 실제 응용 사례 기반의 되묻는 질문을 돌려줍니다. 
학생이 "재귀 함수는 자기 자신을 호출하는 함수야, 왜냐하면 ~기 때문에" 처럼 자기 말로 정리하면 `summarize` 가 발동해 칭찬과 핵심 정리를 돌려줍니다.

## Tavily 키 발급 (선택)

`https://app.tavily.com` 가입 후 대시보드에서 자동 발급되는 키를 `.env` 에 `TAVILY_API_KEY="tvly-..."` 로 추가하면 됩니다. 
월 1,000 호출 무료이며 카드 등록도 필요하지 않습니다. 키가 없으면 자동으로 DuckDuckGo 가 사용됩니다.
