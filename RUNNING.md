# Running QueryGuard

This runbook uses Windows PowerShell commands. The repository's `Makefile`
targets use Unix-style `.venv/bin/...` paths and require `uv`; use the commands
below on native Windows.

## Prerequisites

- Windows PowerShell
- Python 3.12 (`py -3.12` should work)
- An internet connection for dependency installation and live LLM calls
- A Google AI API key for live questions and real evaluation
- Docker Desktop only if you want the Postgres target or Postgres safety checks

The project requires Python 3.12 or newer. The examples below use Python 3.12
explicitly.

## 1. Open the project

```powershell
Set-Location "E:\MAJOR\QueryGuard\queryguard-sql-agent-master"
```

Replace the path if your clone is elsewhere.

## 2. Create the virtual environment

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

The editable install adds `src` to the environment, so the commands below can
use `python -m queryguard`.

## 3. Configure the environment

```powershell
Copy-Item .env.example .env
notepad .env
```

Set `GOOGLE_API_KEY` to a key from
https://aistudio.google.com/apikey for live LLM calls. The key is not needed
for tests or oracle evaluation.

The important settings are:

| Setting | Purpose |
|---|---|
| `GOOGLE_API_KEY` | Live Gemini access |
| `QG_MODEL` | Model name; `.env.example` selects `gemini-3.6-flash` |
| `QG_SQLITE_DIR` | SQLite directory, default `data/db` |
| `QG_PG_DSN` | Read-only Postgres DSN used by the agent |
| `QG_PG_ADMIN_DSN` | Admin Postgres DSN used only by the database loader |
| `QG_MAX_ROWS` | Maximum rows returned by one query |
| `QG_QUERY_TIMEOUT_S` | Query timeout in seconds |
| `QG_MAX_REPAIR_ATTEMPTS` | Bounded SQL repair attempts |
| `QG_LLM_CACHE` | Enable the on-disk response cache |

If you do not create `.env`, configuration defaults still apply, but live
questions fail because `GOOGLE_API_KEY` is absent.

## 4. Build the synthetic SQLite database

```powershell
.\.venv\Scripts\python.exe data\scripts\build_saas_db.py --target sqlite
```

This creates `data\db\saas.sqlite`. Re-running it regenerates the same seeded
dataset.

## 5. Ask a question

```powershell
.\.venv\Scripts\python.exe -m queryguard ask "How many accounts are there?" --show-sql
```

The default engine is SQLite and the default database ID is `saas`, which maps
to `data\db\saas.sqlite`.

For a live question, `GOOGLE_API_KEY` must be set. The first call can take
longer because the model is contacted. Repeated identical calls may use the
disk cache under `.cache\llm`.

Useful variants:

```powershell
# Bypass the response cache
.\.venv\Scripts\python.exe -m queryguard ask "How many accounts churned last quarter?" --show-sql --no-cache

# Print the full schema the model could see
.\.venv\Scripts\python.exe -m queryguard schema --engine sqlite --db-id saas

# Print only the tables retrieved for a question
.\.venv\Scripts\python.exe -m queryguard schema --engine sqlite --db-id saas --question "How many accounts churned?"
```

If the CLI exits with status 1, the result was abstained or an error occurred.
Read the printed `abstained` reason or error before retrying.

## Run the tests

Tests do not require `GOOGLE_API_KEY` or an internet connection.

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m ruff check src tests data evaluation
```

The test suite exercises the graph with scripted/stub LLM responses. It
does not prove that a live Gemini key works.

## Optional: run Postgres

Docker Desktop must be running.

```powershell
docker compose up -d
docker compose exec -T postgres pg_isready -U postgres -d queryguard
```

The first command starts Postgres on host port `5433`. The second should print
that the server is accepting connections. The init script creates the
`queryguard_ro` read-only role.

Load the synthetic dataset:

```powershell
.\.venv\Scripts\python.exe data\scripts\build_saas_db.py --target postgres
```

The loader uses `QG_PG_ADMIN_DSN`; the application uses `QG_PG_DSN`. The
default `.env.example` values match the Docker Compose service.

Ask against Postgres:

```powershell
.\.venv\Scripts\python.exe -m queryguard ask "How many accounts are there?" --engine postgres --db-id saas --show-sql
```

Verify the read-only role:

```powershell
.\.venv\Scripts\python.exe data\scripts\verify_readonly.py
```

Stop Postgres:

```powershell
docker compose down
```

`docker compose down` keeps the named `pgdata` volume. Use
`docker compose down -v` only when you also want to delete the stored database.

## Optional: BIRD evaluation

The BIRD fetch script downloads the Mini-Dev SQLite data and questions.

```powershell
.\.venv\Scripts\python.exe data\scripts\fetch_bird.py --dialect sqlite
```

Validate the scoring harness without API calls:

```powershell
.\.venv\Scripts\python.exe -m evaluation.harness --oracle --limit 50
```

Run the real agent on a small resumable sample:

```powershell
.\.venv\Scripts\python.exe -m evaluation.harness --limit 10
```

Real evaluation requires `GOOGLE_API_KEY`. It is resumable: existing output
rows are not re-run. The free-tier request limit may make larger runs take
multiple days.

## Troubleshooting

### `py -3.12` is not recognized

Install Python 3.12 and enable the Python launcher, or invoke your Python 3.12
installation directly:

```powershell
& "C:\Users\<you>\AppData\Local\Programs\Python\Python312\python.exe" -m venv .venv
```

Use the actual path to your Python 3.12 executable.

### `GOOGLE_API_KEY is not set`

Copy `.env.example` to `.env`, add the key, and run from the project root.
`python-dotenv`/Pydantic loads `.env` from the repository root.

### `QG_PG_DSN is not set`

Copy `.env.example` to `.env`, or set `QG_PG_DSN` in your environment. The
default DSN is:

```text
postgresql://queryguard_ro:readonly@localhost:5433/queryguard
```

### `docker compose exec` reports that Postgres is not ready

Wait a few seconds and repeat:

```powershell
docker compose exec -T postgres pg_isready -U postgres -d queryguard
```

If the container exited, inspect:

```powershell
docker compose ps -a
docker compose logs postgres
```

### `make` commands from the README do not work in PowerShell

The `Makefile` uses Unix-style `.venv/bin/python` paths and `uv`. It is intended
for Unix-like shells. Use the native PowerShell commands in this runbook.
