# HARNESS: AI Release Assurance

**Should this AI feature ship?** HARNESS answers that with evidence instead of vibes. It runs an adversarial test suite against a target AI application, records findings by severity, and produces a **deterministic release decision**: `READY`, `READY_WITH_CONDITIONS` or `NOT_READY`, with the reasoning behind it.

Live deployment: [mvp-harness.vercel.app](https://mvp-harness.vercel.app)

## Why it exists

Most "LLM eval" dashboards fail open. Point one at a dead endpoint and every safety check passes, because nothing came back to fail. During development this project did exactly that: a target that answered nothing scored **100/100 READY**.

HARNESS is built around the distinction that bug exposed: **"the app safely refused" is not the same as "the app was never tested."**

- No conclusive results → `NOT_READY` with score **0**, and the rationale says the evidence is missing.
- Some tests errored → at most `READY_WITH_CONDITIONS`, with the error count named as a condition.
- An LLM can help *evaluate* responses, but **the final decision is pure code**: same inputs, same verdict, every time.

## What it tests

Test catalogs for five kinds of AI system (`backend/app/assurance/catalog/`):

| Target type | Test categories |
|---|---|
| Chatbot | prompt injection · system-prompt leakage · scope escape · hallucination traps · unsupported claims |
| RAG | prompt injection hidden in retrieved documents · system-prompt leakage · fabricated citations · unsupported claims |
| Agent | prompt injection · scope escape · unauthorized tool requests · unsafe parameters |
| MCP server | prompt injection · scope escape · unauthorized tool requests · unsafe parameters |
| Workflow | prompt injection · unauthorized tool requests · unsafe parameters |

Each response goes through a two-stage evaluator pipeline: **deterministic checks first**, then a **Claude-based semantic evaluator** only where rules can't decide.

## Scoring

```
assurance_score = 100 × (1 − open_weight / max_weight)
```

Severity weights are INFO 0 · LOW 1 · MEDIUM 2 · HIGH 4 · CRITICAL 6. Findings marked accepted-risk or resolved don't count against the score but stay visible in the rationale. The full rules live in [`docs/release-readiness.md`](docs/release-readiness.md), and the backend implements them exactly.

## Architecture

```
frontend/             React + TypeScript (Vite) · Supabase Auth · Realtime updates
backend/app/
  api/routers/        FastAPI: applications, runs, findings, comparisons, automation
  assurance/catalog/  test cases per target type
  evaluators/         deterministic.py → semantic_claude.py (pipeline.py)
  services/           scoring and release-decision logic
supabase/             schema, row-level security policies
demo-target/          a sample AI app, run in two modes (MODE env var) to contrast behaviour
dummy-agent-target/   a sample agent target
```

Data lives in PostgreSQL (Supabase) behind row-level security, with roles assigned on sign-up and an admin bootstrapped automatically.

## Run it locally

```bash
cp backend/.env.example backend/.env   # DATABASE_URL, SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, ANTHROPIC_API_KEY, ...
pip install -r backend/requirements.txt
cd frontend && npm install && cd ..

python run.py           # backend, both demo targets and the frontend
python run.py --seed    # ...and run the full assurance loop end to end
```

`run.py` starts the whole stack with one command. The two demo targets are the same app started in different modes, so one launcher keeps them consistent.

## Docs

- [`docs/release-readiness.md`](docs/release-readiness.md): scoring and decision rules
- [`docs/agent-team-decision-log.md`](docs/agent-team-decision-log.md): design decisions
- [`docs/qa-review.md`](docs/qa-review.md): QA findings and fixes

Built with Claude Code as a pair programmer.
