# Engineering Team Crew

A [CrewAI](https://crewai.com) multi-agent project that builds a trading simulation account system end to end: design, backend code, Gradio UI, and unit tests.

Copied from `3_crew/engineering_team` for standalone use under `crewai_agents/`.

## What it does

Four agents run in sequence:

1. **Engineering lead** — writes a detailed design (`output/accounts.py_design.md`)
2. **Backend engineer** — implements `output/accounts.py` (runs code in Docker safe mode)
3. **Frontend engineer** — builds `output/app.py` (Gradio demo)
4. **Test engineer** — writes `output/test_accounts.py`

The default task in `src/engineering_team/main.py` is a simple account management system with deposits, withdrawals, share trades, and portfolio reporting.

## Prerequisites

- **Python** 3.10–3.12 (`>=3.10,<3.13`)
- **[uv](https://docs.astral.sh/uv/)** — install with `pip install uv`
- **[Docker](https://www.docker.com/)** — required for backend and test agents (`code_execution_mode: "safe"`)
- **API keys** in a `.env` file at the project root:
  - `OPENAI_API_KEY` — used by the engineering lead (`gpt-4o`)
  - `ANTHROPIC_API_KEY` — used by backend, frontend, and test engineers (`claude-3-7-sonnet-latest`)

## Setup

From this directory (`crewai_agents/engineering_team`):

```bash
cp .env.example .env
# Edit .env and add your API keys

uv sync
```

Alternatively, with the CrewAI CLI after installing dependencies:

```bash
crewai install
```

Ensure Docker Desktop (or the Docker daemon) is running before you start the crew.

## Run

From the project root:

```bash
crewai run
```

Equivalent alternatives:

```bash
uv run crewai run
# or
uv run engineering_team
```

The crew writes artifacts under `output/`. A successful run produces at least:

- `output/accounts.py_design.md`
- `output/accounts.py`
- `output/app.py`
- `output/test_accounts.py`

## Customize

- **Requirements / module name** — edit `src/engineering_team/main.py` (`requirements`, `module_name`, `class_name`)
- **Agents** — `src/engineering_team/config/agents.yaml`
- **Tasks** — `src/engineering_team/config/tasks.yaml`
- **Crew logic** — `src/engineering_team/crew.py`

## Example outputs

The `example_output_*` folders contain sample runs from different models for reference; they are not generated on each run.

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| Code execution fails | Start Docker and confirm `docker ps` works |
| Anthropic errors | Set `ANTHROPIC_API_KEY` in `.env` |
| OpenAI errors | Set `OPENAI_API_KEY` in `.env` |
| Missing `output/` | `main.py` creates it automatically; you can also `mkdir -p output` |

## Links

- [CrewAI docs](https://docs.crewai.com)
- [CrewAI GitHub](https://github.com/joaomdmoura/crewai)
