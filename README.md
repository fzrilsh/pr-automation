<div align="center">

<h1>PR AUTOMATION</h1>

<p>
  <strong>Self-hosted Instagram fleet automation engine built on the PR.SOCIAL Official Worker API v1.</strong><br />
  Distributed as a multi-arch container image with a web dashboard, SQLite WAL or Upstash Redis storage,<br />
  Proxy Pool, and built-in Chromium Live View.
</p>

<p>
  <a href="./version.json"><img src="https://img.shields.io/badge/version-v2.1.0-FF6B3D?style=flat-square&labelColor=15161B" alt="Version v2.1.0" /></a>
  <a href="https://github.com/fzrilsh/pr-automation/pkgs/container/pr-automation"><img src="https://img.shields.io/badge/ghcr.io-amd64%20%7C%20arm64-4F6BF6?style=flat-square&labelColor=15161B" alt="GHCR multi-arch linux/amd64 and linux/arm64" /></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/worker%20api-PR.SOCIAL%20v1-FF6B3D?style=flat-square&labelColor=15161B" alt="PR.SOCIAL Worker API v1" /></a>
  <a href="#backup-and-migration"><img src="https://img.shields.io/badge/storage-SQLite%20WAL%20%7C%20Upstash-22C55E?style=flat-square&labelColor=15161B" alt="Storage SQLite WAL or Upstash Redis" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-4F6BF6?style=flat-square&labelColor=15161B" alt="MIT License" /></a>
</p>

<p>
  <a href="#quick-start">Quick Start</a>
  &nbsp;&middot;&nbsp;
  <a href="#architecture">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#deployment-targets">Deployment</a>
  &nbsp;&middot;&nbsp;
  <a href="#backup-and-migration">Backup &amp; Migration</a>
  &nbsp;&middot;&nbsp;
  <a href="#monitoring-api">Monitoring API</a>
  &nbsp;&middot;&nbsp;
  <a href="./docs/User_Manual_PR_Automation.pdf">User Manual</a>
</p>

<br />

<img src="./docs/thumbnail.webp" alt="PR Automation v2 web dashboard and mobile fleet view" width="100%" />

</div>

<br />

> [!NOTE]
> **Official Distribution:** This application is distributed exclusively as a multi-arch container image on GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest` and `:v2.1.0`), paired with the PDF user manual in this repository.

---

## Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Targets](#deployment-targets)
- [Configuration](#configuration)
- [Backup and Migration](#backup-and-migration)
- [Monitoring API](#monitoring-api)
- [Documentation and Updates](#documentation-and-updates)
- [Security and Privacy](#security-and-privacy)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Architecture

| Component | Capabilities |
| :--- | :--- |
| **Official Worker API v1 (Developer Fleet)** | Connects to `https://api.pr.social/api/v1` and manages up to 500 Instagram accounts under one `prsa_...` key for account sync, confirmation, live limits, and Follow/Like execution. |
| **Hybrid 1-Slot IG Web Cabinet** | Runs one PR.SOCIAL Web Cabinet Instagram slot alongside the Developer Fleet using an isolated `cabinet-ig` profile on the shared FIFO Chromium Pool. Enforces a 24-hour maturity gate (`waiting_24h`), anti-conflict checks against Developer accounts, and zero-tolerance `free-unlink` (`$0`) on first `action_block`, `challenge`, or `suspended` redirect while preserving the browser profile. |
| **Auto-Withdraw USDT BEP20** | Opt-in scheduler polling `GET /api/cabinet/wallet` every `10` minutes with 8 mandatory wallet guards (threshold default `$0.50`). Pauses only the Cabinet slot (`paused_wd`) during automatic or manual withdrawals while the Developer Fleet and 24/7 surfing keep running, then resumes on `paid` or alerts on `rejected`. |
| **Cookie-First Master Account** | A single global PR.SOCIAL session powers dashboard balances, wallet operations, 24/7 surfing, and API key creation or rotation. Defaults to Cookie-First (`PR_MASTER_AUTO_LOGIN="0"`), locks `PR_MASTER_USER_ID` via a JWT guard, and warns when `kd` contains multiple account IDs (with a per-signature override that resets if a new ID appears). |
| **API-Key-Only Mode (`api_only`)** | Runs the Instagram fleet using only a `prsa_...` key without linking Master Account cookies. Balances are estimated from local order history. |
| **Scheduled API Key Rotation** | Automatically rotates `prsa_...` keys every 1 to 30 days (default `3`) with atomic in-memory hot-swap so active workers continue without restarting. Handles `key_exists` explicitly with Rotate or Manual Key options. |
| **Wallet Management** | Add or update PR.SOCIAL withdrawal addresses from `/wallet` (`POST /api/wallet/addresses`), with status visibility for `SOFTWARE_HOLD` and `SOFTWARE_RETURN_NEEDED`. |
| **Dual Storage Backend** | Defaults to embedded pure-Go SQLite (`data/pr-automation.db`, WAL mode, `0600` permissions), or Upstash Redis (`MGET` batching and 15s cache) for ephemeral cloud environments. Non-destructive `legacy_import_v1` migration preserves legacy v1 JSON files. |
| **Browser Pool & Fleet Engine** | In-process `FleetRunner` goroutine pool, Local Chromium Pool (`LOCAL_MAX_CONCURRENT`, Burst Turn Batching at 3 tasks / 90s), optional shared `KERNEL_API_KEY` or External CDP, deterministic sticky profiles with the host browser's native User-Agent, 24-hour SQLite-persisted Dead-Target Cache across accounts and restarts, sticky least-loaded Proxy Pool, noVNC Live View with collapsible sidebar and manual file upload/attach for verification flows, headless heavy-media blocking, profile cache auto-pruning, staggered start (`2-5s`), dual-bucket sliding-window Worker API rate limiter (`55` req/min per `general`/`finish` group + 5-minute Dashboard summary cache), and randomized daily sleep windows (`4-6` hours). |
| **Account Safety** | Auto-Unfollow is removed entirely to comply with Official API rules (*"Keep the like and the follow"*) and prevent frozen balances or revoked keys. |

---

## Prerequisites

| Requirement | Details |
| :--- | :--- |
| **Container runtime** | Docker, Podman, or `udocker` on a 64-bit `amd64` or `arm64` host. |
| **PR.SOCIAL account** | An account at [pr.social](https://pr.social), with either Master Account session cookies or a `prsa_...` Worker API key for `api_only` mode. |
| **Browser backend** | Built-in Local Chromium (budget ~350 MB RAM per concurrent slot), a shared Kernel.sh API key, or an External CDP endpoint. |
| **Instagram accounts** | Public profiles with a profile photo, at least 5 posts, and usernames without 5 consecutive digits. |
| **Crypto wallet** | A supported wallet address for PR.SOCIAL withdrawals. |

---

## Quick Start

### Docker CLI

```bash
docker pull ghcr.io/fzrilsh/pr-automation:latest

mkdir -p data logs profiles
docker run -d \
  --name pr-automation \
  --restart unless-stopped \
  --shm-size=1g \
  -p 8080:8080 \
  -e LOCAL_MAX_CONCURRENT=2 \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  -v "$PWD/profiles:/app/profiles" \
  ghcr.io/fzrilsh/pr-automation:latest
```

On Windows PowerShell, replace `"$PWD/..."` with `"${PWD}/..."` and use backticks (`` ` ``) for line continuations.

### Docker Compose

Save the following as `compose.yaml` and run `docker compose up -d`:

```yaml
services:
  pr-automation:
    image: ghcr.io/fzrilsh/pr-automation:latest
    container_name: pr-automation
    restart: unless-stopped
    shm_size: "1gb"
    ports:
      - "8080:8080"
    environment:
      PORT: "8080"
      LOCAL_MAX_CONCURRENT: "2"
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
      - ./profiles:/app/profiles
```

After the container starts, open `http://localhost:8080/login`, set a dashboard password, and complete the 4-step Setup Wizard at `/onboarding`.

> [!IMPORTANT]
> - Always bind-mount **directories** (`/app/data`, `/app/logs`, `/app/profiles`). Never mount a single `.db` file directly, or SQLite WAL files and backups can break.
> - Allocate at least `512m` to `1g` of shared memory (`--shm-size`) when running Local Chromium.
> - Budget roughly **350 MB RAM per `LOCAL_MAX_CONCURRENT` slot**. Use `1` on 1-2 GB hosts and `2` or higher on hosts with 4 GB+ RAM.

---

## Deployment Targets

| Environment | Recommended Setup |
| :--- | :--- |
| **VPS / Dedicated Linux Server** | Local Chromium Pool with SQLite WAL (`--shm-size=1g`; `LOCAL_MAX_CONCURRENT=1` for 1-2 GB RAM, `2-4` for 4 GB+ RAM). |
| **Local Workstation (Linux, Windows, macOS)** | Docker or Podman with persistent bind mounts for `data/`, `logs/`, and `profiles/`. |
| **Ephemeral Cloud PaaS (Render, Railway, Fly.io)** | `STORAGE_BACKEND=upstash` with Upstash Redis, Kernel.sh as the browser provider, and an external uptime monitor polling `GET /healthz`. |
| **ARM64 / Edge / Mobile (`aarch64`, e.g. Termux + `udocker`)** | Native `linux/arm64` image; Kernel.sh is recommended when available memory is limited. |

---

## Configuration

Operational settings (API keys, Proxy Pool, rate limits, sleep windows, and surfing) are managed in the web UI at `/settings` and persisted in SQLite or Upstash Redis. The table below covers bootstrap environment variables and container defaults.

| Variable / Setting | Default | Purpose |
| :--- | :--- | :--- |
| `PORT` / `WEB_PORT` | `8080` | HTTP port exposed inside the container. |
| `LOCAL_MAX_CONCURRENT` | `2` | Maximum concurrent Local Chromium instances (`1` to `10`, hot-reloadable). |
| `PR_API_RATE_LIMIT_PER_MIN` | `55` | Per-minute Worker API rate cap for each independent quota group (`general` and `finish`), keeping a safety margin below PR.SOCIAL's `60` req/min default. |
| `STORAGE_BACKEND` | `sqlite` | Storage engine: `sqlite` or `upstash`. |
| `UPSTASH_REDIS_REST_URL` | Empty | Required when `STORAGE_BACKEND=upstash`. |
| `UPSTASH_REDIS_REST_TOKEN` | Empty | Required when `STORAGE_BACKEND=upstash`. |
| `TZ` | System default | Container timezone (for example `UTC` or `Asia/Jakarta`). |
| Healthcheck endpoint | `GET /healthz` | Returns HTTP `200` with JSON status and active version. |
| Official image tags | `latest`, `v2.1.0` | Multi-arch manifests for `linux/amd64` and `linux/arm64`. |

---

## Backup and Migration

Download a consistent SQLite snapshot at any time, including while workers are active. The endpoint runs `VACUUM INTO` and returns the database with `Cache-Control: no-store`.

```bash
curl -fsS -H "Cookie: prbot_sid=<SESSION_COOKIE>" \
  -o pr-automation-backup.db \
  http://localhost:8080/api/backup/db
```

Portability notes:
- `data/pr-automation.db` is portable across CPU architectures and operating systems. Place it in the target host's `data/` directory with `chmod 600`.
- `profiles/` is portable between hosts that share the same OS and container runtime. When moving across different operating systems or browser builds, copy `data/` only and sign in to Instagram accounts again through Live View on the destination host.

---

## Monitoring API

The read-only `GET /api/monitoring/summary` endpoint accepts either the `prbot_sid` session cookie or a dedicated `MONITOR_API_TOKEN` sent via `X-Monitor-Token` or `Authorization: Bearer`. You can generate, reveal, copy, or rotate `MONITOR_API_TOKEN` directly from the **API Monitoring & Backup Database** card on `/settings`.

```bash
curl -fsS -H "X-Monitor-Token: <MONITOR_API_TOKEN>" \
  http://localhost:8080/api/monitoring/summary
```

Alert codes returned in `alerts[]`:

| Code | Severity | Condition |
| :--- | :---: | :--- |
| `master_cookie_expired` | `warning` | Master Account cookies are missing or no longer valid outside `api_only` mode. |
| `master_kd_multi_account` | `warning` | The `kd` cookie lists more than one PR.SOCIAL account ID (can be temporarily overridden until the ID set changes). |
| `key_rotate_failed` | `warning` | The latest automatic API key rotation returned an error. |
| `cabinet_auto_unlinked` | `warning` | The Web Cabinet Instagram slot was unlinked automatically via `free-unlink` (`$0`) after a trigger event. |
| `cabinet_unlink_blocked` | `critical` | A Web Cabinet trigger fired, but `free-unlink` failed or was not ready. Review the account on PR.SOCIAL. |
| `auto_withdraw_failed` | `warning` | An Auto-Withdraw request or check failed outside `SOFTWARE_CHECKING` and entered backoff. |
| `auto_withdraw_rejected` | `critical` | The latest payout was rejected by PR.SOCIAL; Cabinet and Auto-Withdraw are paused pending review. |
| `software_return_needed` | `critical` | PR.SOCIAL requested an account return (`SOFTWARE_RETURN_NEEDED`) in the Developer Area; Auto-Withdraw is paused. |
| `ig_logged_out` | `critical` | An Instagram worker stopped with a `logged_out` browser session. |
| `ig_challenge` | `critical` | An Instagram worker stopped at a verification or checkpoint prompt. |
| `ig_check_failed` | `warning` | An Instagram account failed PR.SOCIAL quality checks. |
| `proxy_unhealthy` | `warning` | An active proxy in the Proxy Pool failed its latest health check. |
| `surfing_captcha_waiting` | `warning` | 24/7 Surfing is waiting for robot / CAPTCHA verification. |
| `surfing_error` | `warning` | 24/7 Surfing encountered an error outside a CAPTCHA wait. |
| `bot_stopped_unexpectedly` | `warning` | The fleet stopped outside manual stop and scheduled sleep windows (not emitted while `fleet.status` is `"sleeping"`). |

Legacy v1 endpoints remain available for existing integrations: `POST /api/login`, `GET /api/status`, `GET /api/insights`, `GET /api/version`, `GET /api/logs`, `POST /api/bot/{start|stop|restart}`, and `POST /api/surf/{start|stop|restart}`.

---

## Documentation and Updates

### User Manual

- [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf): step-by-step setup guide, settings reference, and troubleshooting (currently written in Indonesian).

### Upgrading the Container

Pull the latest image and recreate the container using the same volume mounts so your database, logs, and browser profiles stay intact:

```bash
docker pull ghcr.io/fzrilsh/pr-automation:latest
docker stop pr-automation && docker rm pr-automation
docker run -d \
  --name pr-automation \
  --restart unless-stopped \
  --shm-size=1g \
  -p 8080:8080 \
  -e LOCAL_MAX_CONCURRENT=2 \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  -v "$PWD/profiles:/app/profiles" \
  ghcr.io/fzrilsh/pr-automation:latest
```

---

## Security and Privacy

- **Self-hosted storage:** SQLite (`data/pr-automation.db`, `0600` permissions), logs (`data/logs.jsonl`), and browser profiles (`profiles/`) remain on your host, or in your own Upstash Redis instance when enabled.
- **Cookie-First defaults:** Automated email/password login for the Master Account is disabled by default (`PR_MASTER_AUTO_LOGIN="0"`). Sensitive values are masked in `/settings`.
- **Restricted outbound traffic:** The application does not phone home or transmit credentials to the maintainer. Outbound requests go only to `pr.social`, `api.pr.social`, and optionally `api.onkernel.com` or your Upstash Redis URL if you enable them.

---

## Disclaimer

You run this software at your own risk.

- Account restrictions, action blocks, temporary locks, frozen balances, or suspensions on Instagram or PR.SOCIAL are solely the operator's responsibility.
- The software is provided "as is", without warranty of availability or compatibility with third-party platforms.
- The author is not liable for any direct or indirect loss arising from the use of this software.

---

## License

<div align="center">

Released under the [MIT License](./LICENSE) &middot; Author: **Fazril**

</div>
