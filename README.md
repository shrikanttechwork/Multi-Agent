# Multi-Agent Systems with LangGraph & Deep Agents

Hands-on notebooks that build multi-agent LLM systems step by step: first a single **Deep Agent** that plans, delegates and writes to a workspace, then an explicit **supervisor graph** in LangGraph, and finally a **swarm** of agents that hand off control to each other. Along the way they add the parts a real system needs: tracing, call budgets, checkpointing, human approval, MCP tools and PII masking.

## Who this is for

Developers who know Python and have called an LLM API before, and want to learn how to:

- split work across several agents and decide **who controls the next step**
- keep agents on budget and recover from failures (retries, limits, checkpoints)
- put a human in the loop before anything is published
- give agents tools through **MCP** instead of hard-coding them
- trace every run so you can see what each agent did and what it cost

## Learning path

| # | Notebook | Pattern | Example system |
| --- | --- | --- | --- |
| 01 | [deep_agents.ipynb](src/multi_agent/01_deep_agents/deep_agents.ipynb) | One agent that plans and delegates to subagents | Research assistant that writes a cited report |
| 02 | [supervisor_with_langgraph.ipynb](src/multi_agent/02_multi_agents/supervisor_with_langgraph.ipynb) | Supervisor: a central graph decides every step | Research pipeline with parallel workers |
| 03 | [swarm_agents.ipynb](src/multi_agent/03_swarm_multi_agents/swarm_agents.ipynb) | Swarm: the active agent decides who goes next | Student-support desk |

Run them in order. Each one reuses ideas from the one before.

---

### 01 · Deep Agents

A research agent built with [`deepagents`](https://github.com/langchain-ai/deepagents). The notebook grows it one feature at a time:

1. **Tools:** Tavily web search and page extraction.
2. **Basic Deep Agent** and helper functions for printing runs.
3. **Todo planning:** the agent writes and updates a task list.
4. **Subagent delegation:** a web researcher and an academic researcher, each with its own context.
5. **Research workspace filesystem:** a real folder as the agent's backend, with a virtual root, read/write permissions and file contracts (`plan.md`, `request.md`, `findings/`, `sources/`, `reports/`, `claims/`, `reviews/`).
6. **Skills and memory:** reusable `SKILL.md` instructions (web research, academic research, evidence verification, report writing) and long-term memory in `memory/AGENTS.md`.
7. **Checkpointer and budgets:** a Postgres checkpointer, model-call and tool-call limits, and summarization of long histories.
8. **Critic:** a reviewer with structured output that scores the draft and asks for more research.
9. **Human-in-the-loop:** approval before extra research is run.
10. **MCP servers:** the hosted Tavily MCP server, plus a local helper server (below).

#### Local MCP server: `research-helpers`

[`mcp_servers/helper_server.py`](src/multi_agent/01_deep_agents/mcp_servers/helper_server.py) is a small [FastMCP](https://github.com/modelcontextprotocol/python-sdk) server that shows all three MCP building blocks:

| Kind | Name | What it does |
| --- | --- | --- |
| Tool | `percent_change` | Percentage change between two numbers, for "grew by X%" claims |
| Tool | `convert_magnitude` | Converts between ones, thousand, lakh, million, crore, billion, trillion |
| Tool | `format_sources` | Builds a numbered `## Sources` list and drops duplicate URLs (ignores `www`, trailing slashes and tracking parameters) |
| Resource | `reference://magnitudes` | Table of number scales the converter understands |
| Prompt | `check_numbers` | Asks the model to recompute every number in a draft and flag unfair comparisons |

---

### 02 · Supervisor with LangGraph

The same research task, rebuilt as an explicit LangGraph `StateGraph` so every step and every route is visible and testable.

```mermaid
flowchart LR
    START([START]) --> plan[create_plan]
    plan -- Send, one per task --> worker[research_worker]
    worker --> validate[validate_evidence]
    validate -- gaps --> worker
    validate --> synth[synthesize]
    validate -- nothing usable --> publish
    validate --> END1([END])
    synth --> critic
    critic -- needs more --> approval
    critic -- good enough --> publish
    approval -- approved --> worker
    approval -- rejected --> publish
    publish --> END2([END])
```

What it covers:

- **Typed state, plan and critique schemas** with Pydantic.
- **Parallel fan-out** to research workers with `Send`.
- **Evidence validation** and citations before anything is written.
- **Synthesis → critique loop**, capped so it cannot run forever.
- **Human approval** with `interrupt`; the run pauses and resumes from the checkpoint.
- **Persistence** with `AsyncPostgresSaver`.
- **Reliability:** retry policies on nodes, per-worker tool budgets and guardrails, and a timing wrapper on every node.
- **Tavily over MCP** for search and extraction.

Run outputs go to `workspace/research/<run-id>/` (`findings/`, `sources/`, `reports/draft.md`, `reports/final_report.md`).

---

### 03 · Swarm agents

A student-support system where agents pass the conversation to each other with **handoff tools** instead of a central router.

```mermaid
flowchart LR
    student([student]) --> course[course_agent]
    course <--> billing[billing_agent]
    course <--> career[career_agent]
    course & billing & career -.-> human[human_support]
```

| Agent | Handles | Tools |
| --- | --- | --- |
| `course_agent` (entry) | Curriculum, lectures, course access | `get_course_info`, `check_access` |
| `billing_agent` | Payments, coupons, orders, enrollment activation | `get_payment_status`, `activate_enrollment` |
| `career_agent` | Placement, interviews, career guidance | `get_career_guidance` |
| `human_support` | Fallback when guardrails trip | — |

What it covers:

- **Agent registry:** each agent is one `AgentSpec` (name, description, instructions, tools, allowed handoffs). The registry is checked when the graph is built, so a bad handoff target fails early.
- **Handoff tools** that pass a short `task_description` instead of the whole history, and always return a `ToolMessage`.
- **Guardrails:** an allowed-transition map, a handoff counter, cycle detection from the handoff history, and escalation to a human (also used when `active_agent` is unknown).
- **Hand-back:** specialists like billing return control to the course agent instead of replying to the student directly.
- **PII detection and masking** with [Maskflow](https://pypi.org/project/maskflow-sdk/), including India and international entity packs, so personal data is masked before it reaches the model and restored afterwards.

#### Supervisor vs swarm

| | Supervisor (02) | Swarm (03) |
| --- | --- | --- |
| Who decides the next step | A central graph | The active agent |
| Running at once | Many workers in parallel | One agent at a time |
| Best for | Planned multi-step work (research) | Needs that come up mid-conversation (support) |
| Control | Fixed order enforced by edges | Allowed-transition map + handoff limit |
| Adding a worker | New node and edges | One new `AgentSpec` |
| Main risk | Over-rigid workflow | Ping-pong loops, lost context |

---

## Homework

[`homework_for_multi-agent_module/`](src/multi_agent/01_deep_agents/homework_for_multi-agent_module/) is a two-part exercise built on module 01: a research desk for **Kaveri ColdChain**, a fictional Bengaluru cold-chain logistics company deciding whether to electrify part of its refrigerated truck fleet.

| Part | Topics | Folder |
| --- | --- | --- |
| **Part 1: build the desk** | Tools, first Deep Agent, todos, subagents, workspace filesystem | `part1/` |
| **Part 2: make it production-grade** | Skills and memory, checkpointer and budgets, summarization, critic, human approval, MCP, capstone | `part2/` |

Each part is graded out of 100 with self-check cells (`checks.py`). Part 2 adds domain skills such as `tco-analysis` and `pharma-compliance-check`, and a sample draft with planted flaws for the critic exercise. Start with the homework [README](src/multi_agent/01_deep_agents/homework_for_multi-agent_module/README.md) and the client brief in [STORY.md](src/multi_agent/01_deep_agents/homework_for_multi-agent_module/STORY.md).

## Project layout

```text
.
├── pyproject.toml / uv.lock           # dependencies (managed with uv)
├── .env.example                       # template for API keys
└── src/multi_agent/
    ├── 01_deep_agents/
    │   ├── deep_agents.ipynb
    │   ├── mcp_servers/helper_server.py   # local FastMCP server
    │   ├── workspace/
    │   │   ├── skills/                    # web-research, academic-research, evidence-verification, report-writing
    │   │   ├── memory/AGENTS.md           # long-term agent memory
    │   │   └── research/<run-id>/         # per-run outputs: plan, request, findings, sources, claims, reviews, reports
    │   └── homework_for_multi-agent_module/
    │       ├── STORY.md, README.md, hw_common.py
    │       ├── data/                      # fictional company profile
    │       ├── part1/                     # notebook + checks
    │       ├── part2/                     # notebook + checks + baseline desk + workspace
    │       └── solutions/
    ├── 02_multi_agents/
    │   ├── supervisor_with_langgraph.ipynb
    │   └── workspace/research/<run-id>/   # findings/, sources/, reports/
    └── 03_swarm_multi_agents/
        └── swarm_agents.ipynb
```

## Tech stack

| Area | Libraries |
| --- | --- |
| Agents and orchestration | [deepagents](https://github.com/langchain-ai/deepagents), [LangChain](https://python.langchain.com/), [LangGraph](https://langchain-ai.github.io/langgraph/) |
| LLM | Any [OpenRouter](https://openrouter.ai/) model through `langchain-openai` |
| Search | [Tavily](https://tavily.com/) (Python SDK and MCP server) |
| Tools | MCP with `langchain-mcp-adapters` and FastMCP (`mcp`) |
| Persistence | PostgreSQL checkpointer (`langgraph-checkpoint-postgres`, `psycopg`) |
| Observability | [Langfuse](https://langfuse.com/) |
| Privacy | Maskflow (reversible PII anonymization) |
| Schemas | Pydantic |
| Visualization | `mermaid-magic` for drawing agent graphs in notebooks |

## Setup

### 1. Prerequisites

- Python 3.14
- [uv](https://docs.astral.sh/uv/)
- API keys for [OpenRouter](https://openrouter.ai/keys) and [Tavily](https://app.tavily.com/)
- PostgreSQL for the checkpointer (local or hosted)
- Optional: a [Langfuse](https://langfuse.com/) project for tracing

### 2. Install

```bash
git clone <this-repo>
cd multi-agent
uv sync
```

### 3. Configure

```bash
cp .env.example .env
```

Then fill in:

```env
OPENROUTER_API_KEY=...        # required
OPENROUTER_MODEL=...          # e.g. openai/gpt-4o-mini
TAVILY_API_KEY=...            # required for web search
LANGFUSE_PUBLIC_KEY=...       # optional: tracing
LANGFUSE_SECRET_KEY=...
LANGFUSE_BASE_URL=...         # e.g. https://cloud.langfuse.com
DATABASE_URL=postgresql://... # Postgres checkpointer
```

`.env` is git-ignored; only `.env.example` is committed.

### 4. Start Postgres (if you don't have one)

```bash
docker run -d --name agents-pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=agents postgres:17

# DATABASE_URL=postgresql://postgres:postgres@localhost:5432/agents
```

The checkpointer creates its own tables on first run.

## Running

1. Open a notebook in Jupyter or VS Code and select the project's `.venv` kernel.
2. Run the cells from top to bottom, in module order (01 → 02 → 03).

Each notebook finds `.env` by searching upward from its own folder and writes run outputs to the `workspace/` folder next to it. If Langfuse keys are set, every run shows up as a trace with each model call, tool call and token count.
## Cost

The agents call paid APIs (OpenRouter and Tavily). The notebooks keep research briefs small and set model-call and tool-call limits. With a small model such as `gpt-4o-mini`, a full run of a notebook usually costs a few cents; runs with critique loops and extra research cost more.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `OPENROUTER_API_KEY` not found | Check that `.env` is in the project root or a parent of the notebook's folder, then restart the kernel. |
| Postgres connection refused | Make sure the database is running and `DATABASE_URL` points to it. |
| Run stops with a limit error | A call budget was hit on purpose. Raise the limit in the notebook or narrow the brief. |
| Run pauses and waits | It is waiting for human approval (`interrupt`). Run the resume cell with your decision. |
| No traces in Langfuse | Check the three `LANGFUSE_*` variables; without them the notebooks run untraced. |
