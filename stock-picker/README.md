# Stock Picker Crew

A [CrewAI](https://crewai.com) hierarchical crew that finds trending companies in a sector, researches them, picks the best investment, and optionally sends a push notification.

Copied from `3_crew/stock_picker` for standalone use under `crewai_agents/stock-picker`.

## What it does

A manager agent delegates three tasks:

1. **Find trending companies** — web search via Serper → `output/trending_companies.json`
2. **Research companies** — deeper analysis → `output/research_report.json`
3. **Pick best company** — final decision + push notification → `output/decision.md`

Agents use short-term, long-term, and entity memory (stored under `memory/`). Default sector is `Technology` in `src/stock_picker/main.py`.

## Prerequisites

- **Python** 3.10–3.12 (`>=3.10,<3.13`)
- **[uv](https://docs.astral.sh/uv/)** — install with `pip install uv`
- **API keys** in a `.env` file at the project root:
  - `OPENAI_API_KEY` — all agents use OpenAI models
  - `SERPER_API_KEY` — [Serper](https://serper.dev/) for news/search tools
  - `PUSHOVER_USER` and `PUSHOVER_TOKEN` — optional; [Pushover](https://pushover.net/) for the pick task notification (the crew still runs if push fails)

## Setup

From this directory (`crewai_agents/stock-picker`):

```bash
cp .env.example .env
# Edit .env and add your API keys

uv sync
```

Alternatively:

```bash
crewai install
```

Memory and output directories are created on first run; empty `memory/` and `output/` folders are included in the repo layout.

## Run

From the project root:

```bash
crewai run
```

Equivalent alternatives:

```bash
uv run crewai run
# or
uv run stock_picker
```

When finished, check:

- `output/trending_companies.json`
- `output/research_report.json`
- `output/decision.md`

The final decision is also printed to the terminal.

## Customize

- **Sector and date** — edit `inputs` in `src/stock_picker/main.py`
- **Agents** — `src/stock_picker/config/agents.yaml`
- **Tasks** — `src/stock_picker/config/tasks.yaml`
- **Crew / memory** — `src/stock_picker/crew.py`
- **Push notifications** — `src/stock_picker/tools/push_tool.py`

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| Serper / search errors | Set `SERPER_API_KEY` in `.env` |
| OpenAI / embedding errors | Set `OPENAI_API_KEY` in `.env` |
| Push notification fails | Set Pushover keys or ignore; the tool still logs the message |
| Stale memory | Delete contents of `memory/` and re-run for a fresh session |

## Links

- [CrewAI docs](https://docs.crewai.com)
- [Serper API](https://serper.dev/)
- [Pushover API](https://pushover.net/api)
