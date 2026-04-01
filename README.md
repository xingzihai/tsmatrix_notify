# TSMatrixNotify

**TeamSpeak ↔ Matrix Notification Bridge**

TSMatrixNotify is a Python-based bridge that connects a TeamSpeak 3 server to a Matrix room.
It relays real-time TS3 events (joins, leaves, moves, kicks, bans) to Matrix and provides Matrix-side bot commands for monitoring and control.


---

## Features

### TeamSpeak Integration

* Connects via ServerQuery
* Subscribes to server + channel events
* Tracks connected users and session durations
* Announces:

  * Joins / leaves
  * Channel moves
  * Kicks / bans

### Matrix Bot

* Uses `simplematrixbotlib` + `matrix-nio`
* Sends TS3 event notifications to a room
* Supports commands:

  * `!ping` / `!p` – latency check
  * `!ts3health` / `!th` – TS3 connectivity + version
  * `!ts3online` / `!who` / `!list` – list online TS3 users
  * `!goodbot` / `!badbot` – feedback with stats
  * `!restart` / `!rs` – restart the bot
  * `!debug` / `!d` – run all diagnostics
  * `!help` / `!h` – show help

### Resiliency Architecture

The bridge implements a robust supervisor architecture for handling connection failures:

#### TS3 Reconnect Supervisor
* Monitors the TS3 recv thread via a custom `threading.excepthook`
* Detects recv-thread crashes and triggers automatic reconnect
* Uses exponential backoff with jitter (2s–120s) for retry delays
* Logs: `"TS3 recv thread crashed, scheduling reconnect"` and `"TS3 reconnecting now"`

#### Matrix Reconnect Supervisor
* Preflight probe: checks `/_matrix/client/versions` before starting sync
* Handles three error categories with different strategies:
  * **Invalid homeserver config**: fixed 60s retry delay (logs `"Matrix config invalid"`)
  * **Transient network errors**: exponential backoff (5s–600s) with jitter
  * **Unexpected errors**: exponential backoff, logged with full exception
* Logs: `"versions probe"` status, `"Transient Matrix error"` warnings

#### Watchdogs
* **Sync-rate watchdog**: detects stalled Matrix connections (no SyncResponse in 60s)
  * Logs: `"sync-rate watchdog: no SyncResponse in last 60s"`
* **Time-based watchdog** (optional, `--watchdog`): restarts bot after timeout (default 1800s)

#### Exponential Backoff
* Both supervisors use `ExponentialBackoff` with configurable parameters:
  * `min_delay`: minimum retry delay (2s for TS3, 5s for Matrix)
  * `max_delay`: maximum retry delay (120s for TS3, 600s for Matrix)
  * `factor`: exponential growth factor (2x)
  * `jitter_ratio`: random jitter added to prevent thundering herd (50%)

#### Automatic Recovery
* Graceful shutdown with session cleanup
* All reconnects and restarts are automatic
* Presence reconciliation runs every 10 seconds

### Cross-Platform

* Windows & Linux aware paths
* Uses OS-appropriate data/session directories
* No hardcoded file locations

---

## Requirements

* Python **3.10+**
* TeamSpeak 3 ServerQuery access
* A Matrix account + access token

### Python dependencies

Installed via:

```bash
pip install -r requirements.txt
```

Main libraries:

* `simplematrixbotlib`
* `matrix-nio`
* `aiohttp`
* `python-dotenv`
* `ts3API`

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourname/tsmatrix_notify.git
cd tsmatrix_notify
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
# or
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy the example and edit it:

```bash
cp .env.example .env
```

Then set all required values in `.env`.

### 5. Start the bot

```bash
python tsmatrix_notify.py
```

---

## Quick start (Windows PowerShell)

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# edit .env in your editor, then:
python tsmatrix_notify.py
```

## Quick start (Linux/macOS)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# edit .env in your editor, then:
python tsmatrix_notify.py
```

---

## Command-Line Options

| Flag           | Description                   |
| -------------- | ----------------------------- |
| `--debug`      | Enable debug logging          |
| `--trace`      | Log full Matrix SyncResponses |
| `--no-startup` | Skip startup announcement     |
| `--watchdog`   | Enable time-based watchdog    |

Example:

```bash
python tsmatrix_notify.py --debug --watchdog
```

---

## Tests

### Basic Tests

```bash
pip install -r requirements-dev.txt
python -m pytest -q
```

Tests use fakes and do not contact real TeamSpeak or Matrix servers.

### Failure-Injection Tests

The `tests/test_supervisors.py` module validates resiliency behavior:

* **TS3 thread exception hook**: tests that recv-thread crashes trigger restart events
* **TS3 reconnect backoff**: tests that reconnect retries with exponential delays on failure
* **Matrix invalid homeserver**: tests that config errors use fixed 60s delay
* **Matrix transient errors**: tests that network timeouts use exponential backoff

To run supervisor tests specifically:

```bash
python -m pytest tests/test_supervisors.py -v
```

---

## Files Overview

| File                      | Purpose                              |
| ------------------------- | ------------------------------------ |
| `tsmatrix_notify.py`      | Main application                     |
| `tsmatrix_notify/`        | Hexagonal architecture package       |
| `requirements.txt`        | Python dependencies                  |
| `requirements-dev.txt`    | Test dependencies (optional)         |
| `pyproject.toml`          | Tooling configuration                |
| `.env.example`            | Sample environment file              |
| `tsmatrix_config.py`      | Configuration loading + validation   |
| `message_catalog.py`      | Praise/apology catalog loader        |
| `stats_store.py`          | Review stats persistence             |
| `.env`                    | Local secrets/config (not committed) |
| `bot_messages.json`       | Praise/apology messages              |
| `bot_reviews_stats.json`  | Feedback counters                    |
| `tsmatrix_notify_run.bat` | Windows launcher                     |
| `tests/`                  | Basic unit tests                     |

---

## Architecture Overview (Ports & Adapters)

The project is organized using a hexagonal architecture:

* **Domain** (`tsmatrix_notify/domain/`): pure logic (state, message formatting, event handling).
* **Ports** (`tsmatrix_notify/ports/`): typed interfaces for TeamSpeak, Matrix, and persistence.
* **Adapters** (`tsmatrix_notify/adapters/`): concrete implementations (ts3API, simplematrixbotlib, filesystem).
* **Main** (`tsmatrix_notify/main.py`): wiring, event loop, and runtime coordination.

---

## Security Notes

* **Never commit `.env`**
* Matrix access tokens grant full account access
* TS3 ServerQuery credentials are powerful
* Keep logs private if they contain internal hostnames

---

## Operational Behavior

* The bot runs inside its **own asyncio loop**
* All reconnects and restarts are automatic
* Matrix outages are handled silently with backoff (configuration errors fail fast)
* TS3 socket drops are detected within ~12 seconds
* Presence reconciliation runs every 10 seconds

---

## Known Limitations

* TS3 event callbacks come from a background thread
* State is stored in memory (not persistent)
* Ban events may not always include `clid`
* Message delivery is best-effort (no retry queue)

---

## Roadmap

* Async queue for TS3 → Matrix events
* Persistent TS3 presence state
* Admin-only Matrix commands
* Multi-room support

---

## License
* GPLv3

---

## Troubleshooting

### Common Log Messages

| Log Message | Meaning | Action |
|-------------|---------|--------|
| `versions probe: ... -> 200` | Matrix homeserver is reachable | Normal operation |
| `versions probe non-OK` | Homeserver returned error status | Check homeserver URL in `.env` |
| `versions probe failed` | Network error reaching homeserver | Verify network connectivity, firewall rules |
| `TS3 recv thread crashed` | TS3 socket/recv thread died unexpectedly | Automatic reconnect will start; check TS3 server logs |
| `TS3 reconnecting now` | Supervisor initiating reconnect | Normal recovery behavior |
| `TS3 reconnect failed` | Reconnect attempt failed | Wait for backoff retry; check TS3 credentials |
| `Matrix config invalid` | Invalid homeserver URL format | Fix `MATRIX_HOMESERVER` in `.env` |
| `Transient Matrix error` | Network timeout or connection issue | Automatic retry with backoff; check network |
| `sync-rate watchdog: no SyncResponse` | Matrix sync stalled for 60s | Matrix loop will restart; check homeserver load |

### Windows: Git "unable to create temporary file"

If you see errors like `unable to create temporary file`, check the following:

* **Long paths**: enable long paths in Windows Group Policy or registry.
* **Antivirus/Defender**: exclude the repo folder to prevent locks on `.git\` temp files.
* **Permissions**: run your shell as the same user that owns the repo.
* **Disk issues**: ensure the drive has free space and isn't set to read-only.

### Matrix or TS3 Connection Loops

If the bot enters a reconnect loop:

* **Check `.env` values**: verify `MATRIX_HOMESERVER`, `MATRIX_USER`, `MATRIX_TOKEN`, `TS3_HOST`, `TS3_USER`, `TS3_PASSWORD`
* **Use `--debug` flag**: see detailed retry/backoff logs
* **Check error type**: transient errors retry with backoff; config errors fail with clear messages
* **Monitor backoff delays**: exponential backoff caps at 600s for Matrix, 120s for TS3

### Stalled Matrix Sync

If Matrix notifications stop arriving:

* Check for `sync-rate watchdog` warnings in logs
* Verify homeserver is reachable (`curl $MATRIX_HOMESERVER/_matrix/client/versions`)
* Use `!ts3health` command to check if TS3 is still connected
* Enable `--watchdog` for time-based restart safety

---

## Commands

| Command | Description |
| --- | --- |
| `!ping`, `!p` | latency check |
| `!ts3health`, `!th` | TS3 connectivity + version |
| `!ts3online`, `!who`, `!list` | list online TS3 users |
| `!goodbot`, `!badbot` | feedback with stats |
| `!restart`, `!rs` | restart the bot |
| `!debug`, `!d` | run all diagnostics |
| `!help`, `!h`, `!man` | show help |
