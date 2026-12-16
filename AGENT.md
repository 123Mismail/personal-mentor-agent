# AGENT.md — Claude Agent Guide for Personal Mentor

> Read this file completely before writing any code or making any decisions.

---

## Project Summary

**Personal Mentor** is an AI-powered learning assistant for Programming & Tech topics.
It helps a single user learn tech skills through:
- Conversational Q&A (mentor-style)
- Skill level assessment via 2–3 diagnostic questions
- Personalized week-by-week learning plans (based on goal + hours/week)
- Progress tracking with milestone completion and un-marking
- Resource search returning written articles/docs and GitHub repos

Full client requirements are in `project_requirement.md`. Read it before implementing any feature.

---

## Official Documentation (Validate Before You Code)

> LangChain moves fast — patterns go deprecated without warning. Always verify against official docs before writing any implementation.

| Library | Official Docs URL | What to Validate |
|---------|------------------|-----------------|
| **LangChain Agents** | https://docs.langchain.com/oss/python/langchain/agents | `create_agent()`, `@tool`, `checkpointer`, `thread_id` usage |
| **LangChain Tools** | https://python.langchain.com/docs/how_to/custom_tools/ | `@tool` decorator, `args_schema`, tool descriptions |
| **LangChain Memory** | https://python.langchain.com/docs/how_to/chatbots_memory/ | Checkpointer types, `InMemorySaver` vs `SqliteSaver` |
| **LangChain Google Gemini** | https://python.langchain.com/docs/integrations/chat/google_generative_ai/ | Model name strings, auth, `ChatGoogleGenerativeAI` params |
| **LangGraph Checkpointers** | https://langchain-ai.github.io/langgraph/reference/checkpoints/ | `SqliteSaver`, `AsyncSqliteSaver`, connection strings |
| **FastAPI** | https://fastapi.tiangolo.com/tutorial/ | Routing, Pydantic models, dependency injection, async |
| **SQLAlchemy Async** | https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html | `AsyncSession`, `async_sessionmaker`, query patterns |
| **Alembic** | https://alembic.sqlalchemy.org/en/latest/tutorial.html | Migration init, `env.py` setup, `upgrade head` |
| **Pydantic v2** | https://docs.pydantic.dev/latest/ | `BaseModel`, `Field`, validators — v1 syntax is different |

---

## Critical Rules (Never Break These)

1. **Spec before code.** Every tool and feature must have a spec file in `specs/` before implementation begins.
2. **Validate against official docs** before using any pattern — especially for LangChain.
3. **Schema before function.** Every tool input/output must be a Pydantic model. Never use raw `dict`.
4. **Never modify `project_requirement.md`.** It is the client document. All technical decisions go in spec files or this file.
5. **Always use `uv` for dependencies.** Never use `pip install`. Use `uv add <package>`.
6. **All env vars loaded only from `config.py`.** Never call `os.getenv()` directly in tools, routers, or agents.
7. **All prompt strings live only in `prompts/mentor_prompts.py`.** Never inline prompts elsewhere.

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Python | 3.13 |
| Package Manager | uv | latest |
| LLM | Google Gemini 2.5 Flash | via `langchain-google-genai` |
| Agent Orchestration | LangChain `create_agent()` | via `langchain` >= 1.7 |
| REST API | FastAPI | >=0.168.1 |
| Config | python-dotenv | >=1.2.4 |
| Observability | LangSmith | >=0.17.0 |
| Testing | pytest + pytest-asyncio + httpx | dev deps |
| DB | SQLite via aiosqlite | to be added |
| ORM | SQLAlchemy (async) | to be added |
| Migrations | Alembic | to be added |
| Web Search | Tavily or duckduckgo-search | to be added |

---

## Project Structure

```
personal_mentor/
│
├── AGENT.md                        ← read first every session
├── project_requirement.md          ← client requirements — never modify
├── .env.example                    ← copy to .env and fill in keys
├── pyproject.toml                  ← managed by uv
│
├── specs/                          ← write specs here before any implementation
│   ├── agent_spec.md
│   ├── tools/
│   │   ├── search.md
│   │   ├── planner.md
│   │   └── progress.md
│   └── workflows/
│       └── mentor_agent.md
│
├── src/personal_mentor/
│   ├── config.py                   ← all env vars — only place to call os.getenv()
│   ├── schemas/                    ← Pydantic models only, no logic
│   │   └── tool_schemas.py
│   ├── tools/                      ← one file per LangChain tool
│   │   ├── search.py
│   │   ├── planner.py
│   │   └── progress.py
│   ├── prompts/                    ← all prompt strings live here, nowhere else
│   │   └── mentor_prompts.py
│   ├── memory/                     ← DB models and async helpers
│   │   └── memory.py
│   ├── agents/                     ← create_agent() builder
│   │   └── mentor_agent.py
│   └── api/
│       ├── main.py
│       ├── dependencies.py
│       └── routers/
│           ├── chat.py
│           ├── plans.py
│           ├── progress.py
│           └── sessions.py
│
├── tests/
│   ├── unit/                       ← one test file per tool
│   ├── integration/                ← one test file per router
│   └── evals/                      ← LangSmith eval datasets
│
└── alembic/                        ← DB migrations (added in Phase 1)
    └── versions/
```

---

## Environment Variables

```env
GOOGLE_API_KEY=          # Google AI Studio — required for Gemini
LANGCHAIN_API_KEY=       # LangSmith — required for tracing
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=personal_mentor
TAVILY_API_KEY=          # Tavily web search — optional (fallback: duckduckgo)
DATABASE_URL=sqlite+aiosqlite:///./mentor.db
```

---

## LangChain Agent Architecture

```
User Message (via POST /chat)
        ↓
  [create_agent()]  ←  src/personal_mentor/agents/mentor_agent.py
  - model: google_genai:gemini-2.5-flash
  - checkpointer: SqliteSaver (auto-manages history by thread_id)
  - Gemini decides which tool(s) to call — no manual routing needed
        ↓
  ┌────────────────┬─────────────────┬──────────────────┐
  │  search_tool   │  planner_tool   │  progress_tool   │
  │  (web search)  │  (create plan)  │  (track progress)│
  └────────────────┴─────────────────┴──────────────────┘
        ↓
  Response → FastAPI → User
  (history auto-saved by checkpointer per thread_id)
```

| Component | File | Responsibility |
|-----------|------|---------------|
| `create_agent()` | `agents/mentor_agent.py` | Builds the agent — model + tools + checkpointer |
| `search_tool` | `tools/search.py` | Search web for articles + GitHub repos |
| `planner_tool` | `tools/planner.py` | Assess skill level, ask hours/week, generate plan |
| `progress_tool` | `tools/progress.py` | Mark/unmark milestones, query progress |
| `checkpointer` | `agents/mentor_agent.py` | `SqliteSaver` — persists all messages automatically |

---

## Database Schema

### `sessions`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| topic | str | Main learning topic |
| user_goal | str | User's stated goal |
| skill_level | str | beginner / intermediate / advanced |
| hours_per_week | int | Hours user can dedicate weekly |
| created_at | datetime | Auto set |

### `messages`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| session_id | UUID | FK → sessions |
| role | str | "user" or "assistant" |
| content | text | Message body |
| created_at | datetime | Auto set |

### `learning_plans`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| session_id | UUID | FK → sessions |
| goal | str | Learning goal |
| skill_level | str | Level at plan creation |
| hours_per_week | int | Hours/week at plan creation |
| plan_json | JSON | Full structured roadmap |
| is_active | bool | True = current, False = archived |
| created_at | datetime | Auto set |

### `milestones`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | Primary key |
| plan_id | UUID | FK → learning_plans |
| week_number | int | Week number in the plan |
| title | str | Milestone title |
| description | text | What to learn/do |
| is_completed | bool | Default False |
| completed_at | datetime | Nullable |

---

## API Endpoints

| Method | Endpoint | Router File | Description |
|--------|----------|-------------|-------------|
| `POST` | `/sessions` | `routers/sessions.py` | Start a new learning session |
| `GET` | `/sessions/{id}/history` | `routers/sessions.py` | Get full chat history |
| `POST` | `/chat` | `routers/chat.py` | Send message, get agent response |
| `POST` | `/plans/generate` | `routers/plans.py` | Generate a learning plan |
| `GET` | `/plans/{plan_id}` | `routers/plans.py` | Get a specific plan |
| `GET` | `/plans` | `routers/plans.py` | List all plans (active + archived) |
| `POST` | `/progress` | `routers/progress.py` | Mark a milestone complete or incomplete |
| `GET` | `/progress/{plan_id}` | `routers/progress.py` | Get all milestones + status for a plan |
| `GET` | `/health` | `api/main.py` | Health check |

---

## Implementation Phases

### Phase 0 ✅ DONE
uv project, FastAPI running, directory structure, `project_requirement.md`, `AGENT.md`.

### Phase 1 — Database Layer
- `uv add sqlalchemy aiosqlite alembic`
- Create models in `src/personal_mentor/memory/models.py`
- `uv run alembic init alembic` → write first migration → `uv run alembic upgrade head`
- Write async DB helpers in `src/personal_mentor/memory/memory.py`

### Phase 2 — Schemas
- Pydantic models in `src/personal_mentor/schemas/tool_schemas.py`
- Cover: session, message, plan, milestone, chat request/response

### Phase 3 — Tools
- Write spec file in `specs/tools/` for each tool **first**
- Implement `tools/search.py`, `tools/planner.py`, `tools/progress.py`
- Unit test each in `tests/unit/`

### Phase 4 — Prompts
- All prompt strings in `src/personal_mentor/prompts/mentor_prompts.py`
- Needed: system prompt, planner prompt, skill assessment prompt

### Phase 5 — LangChain Agent
- Write `specs/workflows/mentor_agent.md` spec **first**
- Implement `create_agent()` in `src/personal_mentor/agents/mentor_agent.py`
- Wire tools + `SqliteSaver` checkpointer + system prompt

### Phase 6 — FastAPI Routers
- Wire agent into all routers
- Register routers in `api/main.py`
- Integration tests in `tests/integration/`

### Phase 7 — Evals
- Evaluation datasets in `tests/evals/`
- Evaluate via LangSmith

---

## Coding Standards

### Tool Pattern
```python
from langchain.tools import tool

@tool
def search_tool(query: str) -> str:
    """Search the web for programming articles and GitHub repos.
    Use this when the user asks for learning resources or tutorials.
    The docstring is what Gemini reads to decide whether to call this tool — make it specific.
    """
    ...
```

### Agent Pattern
```python
# src/personal_mentor/agents/mentor_agent.py
from langchain.agents import create_agent
from langgraph.checkpoint.sqlite import SqliteSaver
from personal_mentor.tools.search import search_tool
from personal_mentor.tools.planner import planner_tool
from personal_mentor.tools.progress import progress_tool
from personal_mentor.prompts.mentor_prompts import SYSTEM_PROMPT

def build_agent():
    checkpointer = SqliteSaver.from_conn_string("./mentor.db")
    return create_agent(
        model="google_genai:gemini-2.5-flash",
        tools=[search_tool, planner_tool, progress_tool],
        system_prompt=SYSTEM_PROMPT,
        checkpointer=checkpointer,
    )

# Invoke per request:
# config = {"configurable": {"thread_id": session_id}}
# result = agent.invoke(
#     {"messages": [{"role": "user", "content": user_message}]},
#     config=config,
# )
# response_text = result["messages"][-1].content
```

---

## Spec File Template

```markdown
# Spec: <Tool Name>

## Purpose
One paragraph — what it does and why.

## Input
- `param` (type, required/optional): description

## Output
- `field` (type): description

## Behavior
- Step 1...
- Step 2...

## Error Handling
- If X → do Y

## Example
Input: ...
Output: ...
```

---

## Deprecated Patterns — Never Use

| Deprecated | Use Instead |
|------------|------------|
| `create_tool_calling_agent` + `AgentExecutor` | `create_agent()` |
| `StructuredTool.from_function()` | `@tool` decorator |
| `ChatPromptTemplate` + `MessagesPlaceholder("agent_scratchpad")` | `system_prompt=` in `create_agent()` |
| Manual `chat_history` injection | `checkpointer` + `thread_id` |
