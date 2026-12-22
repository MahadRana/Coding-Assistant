# Evals for Coding-Assistant

Coding-Assistant is the real agent behind AgentRoute's evals. The eval tools
live in the [AgentRoute](https://github.com/MahadRana/agentroute) repo
(`docs/evals.md` there is the full guide); this folder holds what is specific
to this agent:

- `tasks.yaml`: the system-eval task set (DRAFT), twelve self-contained tasks
  with deterministic checks
- this README: how to run each piece against this repo

Nothing here changes how Coding-Assistant runs unless `ANTHROPIC_BASE_URL` is
set. When it is, the planner and coder calls carry two plain-label headers for
AgentRoute: `x-agentroute-session` (the LangGraph thread id) and
`x-agentroute-node` (`planner`, `coder` or `debugger`).

## Trace viewer

1. Start AgentRoute in observe mode with recording on (AgentRoute
   `docs/dogfooding.md`): `agentroute serve --config dogfood.yaml`
2. Start the backend through it:

   ```bash
   cd backend
   ANTHROPIC_BASE_URL=http://127.0.0.1:8787 uv run uvicorn main:app --port 8001
   ```

   Under Docker, set `ANTHROPIC_BASE_URL=http://host.docker.internal:8787` in
   `backend/.env` instead (and start AgentRoute with `--host 0.0.0.0`).
3. Use the app as usual, then open the viewer from the AgentRoute checkout:

   ```bash
   agentroute viewer --config dogfood.yaml --no-transcripts \
     --langgraph ../Coding-Assistant/backend/checkpoints.sqlite
   ```

The viewer reads `backend/checkpoints.sqlite` read-only. Each turn shows the
task or reviewer feedback, tool results, the error being fixed, the response,
the agent's turn type (`plan`, `plan_after_search`, `plan_revision`, `code`,
`code_followup`, `debug`, `debug_followup`), what happened next and how the
task ended. You label right / too strong / too weak; labels append to
`evals/labels.jsonl` in the AgentRoute checkout. Nothing is pre-labeled.

## Router eval

```bash
agentroute eval router --config dogfood.yaml
```

Needs labeled turns from the viewer. No model judge.

## System eval

Two backends from this checkout, one direct and one through AgentRoute in
route mode:

```bash
cd backend
uv run uvicorn main:app --port 8000
ANTHROPIC_BASE_URL=http://127.0.0.1:8787 uv run uvicorn main:app --port 8001
```

Then from the AgentRoute checkout, first without `--run` (estimate only,
nothing sent):

```bash
agentroute eval system ../Coding-Assistant/evals/tasks.yaml \
  --arm direct=http://127.0.0.1:8000 --arm agentroute=http://127.0.0.1:8001 \
  --checkpoints ../Coding-Assistant/backend/checkpoints.sqlite --config dogfood.yaml
```

Add `--run` to spend. Plans are approved automatically. Estimated first run:
12 tasks x 2 arms = 24 runs, about USD 1 to 2 on `claude-sonnet-4-6`
($3 / $15 per million tokens), within the USD 5 total cap the run enforces.
Tavily searches by the planner aren't counted.

Running evals adds rows to `backend/checkpoints.sqlite`, which is tracked in
git here and holds full prompts and responses; don't commit it after a run.
