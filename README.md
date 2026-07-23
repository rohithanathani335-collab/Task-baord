# pybench-live

**Real-time dashboard for running many coding-agent (or candidate) evaluations
concurrently against [pybench](https://github.com/<your-username>/pybench)
tasks, with live WebSocket updates.**

This solves a genuine bottleneck in AI-coding-agent evaluation pipelines
(the kind of work behind Terminal-Bench-style benchmarks): when you're
scoring dozens or hundreds of submissions against a task set, you don't want
to poll a database or wait for a batch job to finish before you know
something broke. `pybench-live` runs everything concurrently, in isolated
Docker sandboxes, and pushes every state change — `queued → running →
passed/failed/error` — to a live-updating leaderboard the instant it happens.

```
┌──────────┐   POST /runs    ┌──────────────┐   asyncio.to_thread   ┌────────────┐
│  client  │ ───────────────▶│ Orchestrator │──────────────────────▶│ pybench's  │
│ (curl /  │                 │ (bounded     │                       │ DockerRunner│
│  script) │                 │  semaphore)  │◀──────────────────────│ (per task) │
└──────────┘                 └──────┬───────┘   TaskResult          └────────────┘
                                     │ RunUpdate
                                     ▼
                              ┌─────────────┐   WebSocket    ┌─────────────┐
                              │ Broadcaster │───────────────▶│  Dashboard  │
                              └─────────────┘   (fan-out)    │ (live table)│
                                                              └─────────────┘
```

## Features

- **Real-time, not polling** — a single `/ws` WebSocket fans every status
  change out to all connected dashboard clients as it happens.
- **Bounded concurrency** — an `asyncio.Semaphore` caps how many sandboxes
  run at once, so a burst of submissions can't exhaust the host.
- **Never blocks the event loop** — Docker execution goes through
  `asyncio.to_thread`, since `docker-py` itself is synchronous; dozens of
  containers can be in flight from one process.
- **Resilient broadcaster** — a disconnected browser tab is dropped silently
  on its next failed send; it never blocks or crashes delivery to everyone
  else.
- **Crash-safe orchestration** — if a sandbox run raises (bad image, Docker
  daemon down, whatever), that submission surfaces as an `error` status on
  the dashboard instead of taking down the whole service.
- **Swappable runner** — the orchestrator takes a `runner: Task -> TaskResult`
  callable, so the whole pipeline (queueing, concurrency limits, broadcast,
  leaderboard) is unit-tested with a fake runner and needs no live Docker
  daemon or network in CI.

## Installation

```bash
git clone https://github.com/<your-username>/pybench-live.git
cd pybench-live
pip install -e ".[dev]"
```

Requires Python 3.10+, `pybench` (declared as a dependency), and a running
Docker daemon to actually execute submissions (not needed to run the test
suite, which mocks the runner).

## Running it

```bash
pybench-live
# -> Uvicorn running on http://0.0.0.0:8000
```

Open `http://localhost:8000` for the live dashboard, then submit a run:

```bash
curl -X POST http://localhost:8000/runs -H "Content-Type: application/json" -d '{
  "candidate": "alice",
  "task_id": "reverse-string-01",
  "image": "python:3.12-slim",
  "command": "python3 -c \"print(\\\"pybench\\\"[::-1])\"",
  "checks": [{"type": "stdout_contains", "value": "hcnebyp", "weight": 1}]
}'
```

Watch the row appear and update live in the browser — no refresh needed.

## Project layout

```
pybench-live/
├── src/pybench_live/
│   ├── models.py        # Submission / RunUpdate / RunStatus
│   ├── broadcaster.py   # WebSocket fan-out with dead-client handling
│   ├── orchestrator.py  # Bounded-concurrency runner + leaderboard state
│   └── app.py            # FastAPI: POST /runs, GET /leaderboard, WS /ws
├── static/index.html      # Single-file live dashboard (vanilla JS + WebSocket)
├── tests/                  # pytest + pytest-asyncio, all Docker-free
└── .github/workflows/ci.yml
```

## Running tests

```bash
pytest -v
```

All 10 tests run without Docker or a live server: the broadcaster is tested
against fake WebSocket objects, and the orchestrator is tested against a
swapped-in fake runner (covering success, failure, exceptions, and bounded
concurrency).

## Roadmap

- [ ] Persist the leaderboard (SQLite/Redis) so it survives a restart
- [ ] Auth on `/runs` so only trusted graders can submit
- [ ] Per-candidate aggregate scores across a whole task set, not just
      per-submission rows
- [ ] Replace the in-memory `asyncio.Semaphore` with a Redis-backed queue for
      multi-process/multi-host scaling

## License

MIT — see [LICENSE](LICENSE).
