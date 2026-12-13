# CI Intelligence Agent

A local CLI tool that catches CI build and test failures, looks up past fixes in a SQLite failure memory, recommends `rerun`, `fix`, `revert`, or `escalate`, and blocks unsafe deploy commands until release checks pass. Built in a 4-member team for the IBM Bob 2.0 Hackathon and later decoupled from IBM Bob so it runs standalone.

## How It Works

- **Failure fingerprinting:** Each failure is keyed by `SHA-256(test_name + ":" + error_type + ":" + failing_file)` so repeat failures match regardless of run ID.
- **SQLite failure memory:** `mcp/db.js` wraps `sql.js` (WASM SQLite) over `memory/failures.db`, storing historical failures and outcomes in `failures`, `sessions`, and `schema_migrations`.
- **Node.js MCP server:** `mcp/server.js` exposes 5 tools over STDIO (`run_pipeline`, `recall_failures`, `store_failure`, `check_release_readiness`, `get_coverage_report`) via `@modelcontextprotocol/sdk`.
- **Release and deploy safety gates:** `src/safety/deployGuard.js` blocks commands such as `kubectl apply`, `helm upgrade`, and `git push --force` unless `check_release_readiness` returns `PASS` (coverage >= 80% and no open escalations).
- **Dual session audit logs:** `src/memory/sessionManager.js` loads the 5 most recent failures at startup and writes each session summary to both `memory/sessions.jsonl` and the SQLite `sessions` table.

## System Flow

```text
CI failure / CLI prompt
          |
          v
  Safety guards (promptGate, deployGuard)
          |
          v
  Agent workflows (src/ai, src/workflows)
          |
          v
  MCP client -> Node.js STDIO server (mcp/server.js)
          |
          v
  Python services (python/) + SQLite DB (memory/failures.db)
```

## Benchmarks & Tests

Results from `bob-ci-agent/evaluation/results/benchmark_20260926T172730Z.md` (10 ground-truth cases in `evaluation/fixtures/ci_failure_cases.json`):

| Metric | Result |
|---|---|
| Retrieval accuracy | 10/10 (100%) |
| Recommendation match rate | 10/10 (100%) |
| Escalation accuracy | 10/10 (100%) |
| False escalations | 0 |
| Lookup latency (p50 / p95 / max) | 0.055 ms / 0.097 ms / 2.384 ms |

Test suites:
- `pytest` suite: 124 unit tests across `tests/test_*.py` (19 in `test_failure_memory.py`).
- Node test suite: integration, MCP client, and workflow tests run via `npm test`.

## Project Layout

```text
bob-ci-agent/
├── bin/ci-agent.js          # CLI entry point
├── src/
│   ├── ai/                  # Rule-based + optional Gemini provider
│   ├── cli/                 # Interactive menu, commands, demo runner
│   ├── mcp/                 # STDIO MCP client
│   ├── memory/              # sessionManager.js (context + audit logs)
│   ├── safety/              # promptGate.js and deployGuard.js
│   └── workflows/           # Triage, coverage, release, deploy flows
├── mcp/
│   ├── server.js            # Node.js STDIO MCP server
│   ├── db.js                # sql.js SQLite wrapper
│   └── tools/               # 5 MCP tool handlers
├── memory/                  # schema.sql, seed.sql, failures.db
├── python/                  # ci_client, coverage_reader, release_checks
├── evaluation/              # benchmark.py, fixtures/, results/
├── scripts/                 # seed-db.js, integration-test.js
└── tests/                   # Node and pytest unit tests
```

## Run Locally

Requires Node.js >= 20.0.0 and Python >= 3.10.

```bash
cd bob-ci-agent

# Install dependencies and seed the database
npm install
pip install -r requirements-dev.txt
npm run seed-db

# Run the deterministic demo
npm run demo

# Run tests
npm test
pytest

# Run the failure-memory benchmark (stdlib only)
python evaluation/benchmark.py
```

By default, pipeline runs and coverage reports read from local fixtures (`demo/fixtures/run-42.json`, `reports/coverage-feat-auth.json`). Set `CI_API_TOKEN` and `GITHUB_REPO` for live GitHub Actions lookups, or `GEMINI_API_KEY` to enable LLM-backed reasoning.

## Team & Role

Built as a 4-member team project with `SiddharthAgr` and teammates for the IBM Bob 2.0 Hackathon. My role was building the SQLite failure-memory subsystem (`memory/`, `mcp/db.js`, `recall_failures`/`store_failure`), dual session audit logging (`src/memory/sessionManager.js`), and the Python evaluation benchmark (`evaluation/benchmark.py` and `tests/test_failure_memory.py`).
