# Using Grok Bot to Run, Test & Monitor Bots

A practical setup guide for turning Grok Bot into a hands-free operations team: triaging Discord and bug databases, running live GUI test probes on Grok Bot's Linux computer, and keeping everything recovering automatically.

## Table of Contents

- [Intro](#intro)
- [What Grok Bot Can (and Can't) Do](#what-grok-bot-can-and-cant-do)
- [How the Setup Fits Together](#how-the-setup-fits-together)
- [Recommended Multi-Bot Team](#recommended-multi-bot-team)
- [Connecting Discord, Bug DBs & VPS Runs](#connecting-discord-bug-dbs--vps-runs)
- [Running Live Test Probes on Grok Bot's Computer](#running-live-test-probes-on-grok-bots-computer)
- [Automating Monitoring & Auto-Recovery](#automating-monitoring--auto-recovery)
- [Copy-Paste Starter Prompts](#copy-paste-starter-prompts)

## Intro

This guide shows how to run bot operations with Grok Bot as a small, always-available team. You keep production systems on your own servers. Grok Bot watches those systems, triages new bugs and failed runs, launches live GUI test probes on its Linux computer, and recovers those probes after idle sleep or reboot.

The workflow is generic and reusable:

1. Triage Discord tickets, SQLite or Postgres bug tables, and VPS run logs over read-only SSH.
2. Route confirmed bugs and run failures to a Co-Ordinator bot so coding agents can fix them on test builds.
3. Run live Java / Microbot GUI test probes inside virtual Xvfb screens, with a read-only viewer.
4. Schedule watchdog routines that stay silent when healthy and ping you only on real diffs or failures.

Replace the example host aliases, account names, and port numbers with your own. Keep secrets, tokens, and customer data off Grok Bot's computer.

## What Grok Bot Can (and Can't) Do

Grok Bot comes with a persistent Linux computer (shell, filesystem, virtual display, and browser) and can also run approved commands on your linked desktop PC. That makes it strong at two jobs: automated triage across your VPS and Discord, and spinning up headless or GUI test probes for scripts.

### Works great for

- Automated triage of SQLite/Postgres bug tables, Discord bot APIs, and VPS run logs.
- Running multiple Java / Microbot GUI test probes inside virtual Xvfb screens with a live read-only viewer.
- Routing bugs straight to a Co-Ordinator bot so coding agents fix them on test builds.
- Scheduled watchdog routines that stay silent when healthy and only ping you on real diffs or failures.

### Know these limits

- All of your Grok Bots share one Linux computer — creating more bots does not give you separate VMs.
- The computer can sleep or restart when idle and has no Docker, so true 24/7 production infrastructure still belongs on a dedicated VPS.
- Live game accounts run on a cloud datacenter IP unless routed through your own proxy or pointed at a private test server.
- Keep Windows/Wine clients that rely on machine-bound auth tokens (such as DPAPI) on their existing VPS rather than copying sessions.

## How the Setup Fits Together

Keep your private game server, production Discord bots, and live databases on your VPS. Let Grok Bot read them over SSH for triage, and connect test probes on Grok Bot's computer back to your private server through a locked-down SSH tunnel.

```mermaid
flowchart LR
    You["You (Desktop / Phone)"]
    Ops["Support & Ops Bot<br/>Triage, probes, routines"]
    Coord["Co-Ordinator Bot<br/>Dispatches code fixes"]
    Box["Grok Bot's Computer<br/>Linux, Java, Xvfb, Viewer"]
    VPS["Your VPS / Private Server<br/>DB, Discord Bot, Game Server"]

    You -- "Tasks & approvals" --> Ops
    Ops -- "New bugs & run failures" --> Coord
    Ops -- "Runs test probes & viewer" --> Box
    Box -. "Locked-down SSH tunnel" .-> VPS
    Ops -- "Read-only triage via PC SSH" --> VPS
```

| Flow | Purpose |
| --- | --- |
| You → Support & Ops Bot | Send tasks and approve customer-facing actions. |
| Support & Ops Bot → Co-Ordinator Bot | Forward new bugs and run failures for test-build fixes. |
| Support & Ops Bot → Grok Bot's Computer | Launch test probes and the live viewer. |
| Grok Bot's Computer → Your VPS | Reach the private game server through a locked-down SSH tunnel. |
| Support & Ops Bot → Your VPS | Read databases, Discord bot APIs, and run logs over PC SSH. |

## Recommended Multi-Bot Team

| Bot | Role | Hands off to |
| --- | --- | --- |
| **Support & Ops** | Watches Discord tickets, bug databases, VPS run logs, and update diffs. | Reports bugs & failures to Co-Ordinator; sends clean diffs to you. |
| **Co-Ordinator** | Receives triaged bug briefs and drives your local coding agent (Claude / Codex). | Opens fixes on test builds; holds customer releases for your approval. |
| **VPS / Security** | Runs scheduled health, disk, RAM, and security checks across your servers. | Alerts you early when swap, disk, or load gets tight. |
| **Prompter** | Sharpens complex specs before they go to coding or ops agents. | Keeps instructions tight so workers don't drift. |

## Connecting Discord, Bug DBs & VPS Runs

Skip signing Grok Bot into Discord in a browser — cloud IPs trigger captchas and login blocks. If you already run a Discord bot or database on your VPS, let Grok Bot query them directly over read-only SSH through your linked PC.

1. **Link your desktop PC in Grok Bot** — Make sure your PC can already reach your VPS over passwordless SSH (`ssh your-vps`).
2. **Keep every triage check read-only** — Open SQLite databases with `?mode=ro` and query Discord channels through your existing bot's API inside a script on the VPS without ever printing tokens.
3. **Store a lightweight state file on Grok Bot's computer** — Save the last seen ticket IDs, Discord message IDs, and run timestamps in `/workspace/ops-state.json` so every run reports only genuine diffs.
4. **Gate customer-facing actions behind your approval** — Tell your bots to draft fixes on test builds and prepare Discord replies, but never release jars or post to public channels until you explicitly say send.

Example read-only SQLite check from the linked PC:

```bash
ssh your-vps 'sqlite3 "file:/path/to/bugs.db?mode=ro" \
  "SELECT id, title, status, updated_at FROM bugs ORDER BY updated_at DESC LIMIT 20;"'
```

Example ops state file (IDs and timestamps only):

```json
{
  "lastTicketId": 0,
  "lastDiscordMessageId": "0",
  "lastRunTimestamp": "1970-01-01T00:00:00Z"
}
```

## Running Live Test Probes on Grok Bot's Computer

Grok Bot's Linux computer includes `Xvfb`, `openbox`, and `x11vnc`, so it can run native GUI clients without Docker. Keep all durable files in a dedicated folder like `/workspace/probes/` (avoid folders named `build`, `dist`, `out`, or leading-dot caches, which can be cleared during box updates).

### Sizing guide

| Workload | RAM | CPU | Notes |
| --- | --- | --- | --- |
| Java / Microbot probe (Xvfb) | 1.0 – 1.3 GB | 0.35 – 0.5 core | Up to 6 probes safely on a 15 GB / 8-core box |
| Lightweight Python live viewer | 100 – 150 MB | 0.2 – 0.4 core | 1 viewer covers all probe slots |
| Local private game server | 3.5 – 4.5 GB | 0.2 – 0.5 core | Better kept on your VPS via tunnel so you keep full probe slots |
| Windows / Wine client probes | 2.5 – 3.0 GB | 1.0+ core | Best kept on a dedicated VPS if they rely on Windows auth tokens |

### Setup steps

1. **Install the matching JDK locally** — Unpack a Linux x64 Temurin JDK tarball into `/workspace/probes/jdk` so it matches the exact Java version your VPS probes use.
2. **Create a port-forwarding-only SSH tunnel to your private server** — Generate a dedicated ed25519 key on Grok Bot's computer and restrict it in your VPS `authorized_keys` so it can only forward the game and HTTP ports — never open a shell.
3. **Use a tiny local HTTP proxy if your world list advertises a public IP** — Proxy the HTTP config port locally and rewrite the advertised game host to `127.0.0.1` (or an `/etc/hosts` alias) so clients connect smoothly through the tunnel.
4. **Assign dedicated test accounts and scale up one slot at a time** — Give the box its own account names (`boxprobe1`, `boxprobe2`, ...) so they never collide with your VPS slots. Launch slot 1 first, verify RAM and logs, then scale up while leaving at least 2–3 GB of RAM free.
5. **Add a read-only live viewer on a free localhost port** — Run a small Python viewer that grabs screenshots from each `Xvfb` display and tails each slot's logs so Grok Bot can verify runs visually and send you composite screenshots.

Generate the tunnel key on Grok Bot's computer:

```bash
mkdir -p /workspace/probes/ssh
ssh-keygen -t ed25519 -f /workspace/probes/ssh/box_tunnel -N "" -C "grok-bot-probe-tunnel"
```

```bash
# Append this single line to ~/.ssh/authorized_keys on your VPS.
# The key can ONLY forward the two private-server ports — no shell or commands.
restrict,port-forwarding,permitopen="127.0.0.1:43594",permitopen="127.0.0.1:43601" ssh-ed25519 AAAA...your-box-public-key...
```

Open the tunnel from Grok Bot's computer. Replace `your-vps` with your SSH host alias:

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -i /workspace/probes/ssh/box_tunnel \
  -L 43594:127.0.0.1:43594 \
  -L 43601:127.0.0.1:43601 \
  your-vps
```

If the world list advertises a public host, keep a tiny local HTTP proxy on `127.0.0.1:43602` and point the client at that local URL so the advertised game host is rewritten to `127.0.0.1`.

```bash
#!/bin/bash
# Native Xvfb + Openbox + Java probe launcher (no Docker needed)
SLOT=${1:?slot}
ACCOUNT=${2:?account}
DISPLAY_NUM=$((100 + SLOT))

Xvfb ":$DISPLAY_NUM" -screen 0 1100x740x24 -nolisten tcp -ac >/tmp/xvfb-$SLOT.log 2>&1 &
sleep 2
export DISPLAY=":$DISPLAY_NUM"
openbox >/dev/null 2>&1 &

exec /workspace/probes/jdk/bin/java -Xms512m -Xmx2048m \
  -Duser.home="/workspace/probes/bots/$SLOT/home" \
  -Drunelite.http-service.url="http://127.0.0.1:43602" \
  -jar /workspace/probes/jars/client.jar
```

Suggested durable layout:

```text
/workspace/probes/
  jdk/
  jars/
  bots/<slot>/home/
  ssh/
  start-all.sh
  status.sh
  viewer/
```

> [!IMPORTANT]
> **Important security habit:** Never copy secret folders, `.env` files, payment keys, or live customer/account credentials onto the test box. Only transfer client jars, test plugin jars, and non-secret templates.

## Automating Monitoring & Auto-Recovery

Routines let Grok Bot run on a schedule even while you are away. Because Grok Bot's computer can sleep or reboot when idle, pair your triage watch with an idempotent watchdog script (`start-all.sh` + `status.sh`) that brings the tunnel, probes, and viewer back automatically.

| Schedule | Routine | What it does | Window |
| --- | --- | --- | --- |
| Every 3h (9am–9pm) | Tickets, Bugs & VPS Runs Watch | Reads your bug DB, Discord support/run channels, and changelogs; forwards new failures to Co-Ordinator and stays silent when nothing changed. | Daytime |
| Every 2h (24/7) | Probe Watchdog & Auto-Recovery | Checks tunnel ports, viewer, and probe loops; runs an idempotent `start-all.sh` automatically if the computer ever slept or rebooted. | Always-on |

Keep `start-all.sh` idempotent: if the tunnel, a probe slot, or the viewer is already healthy, leave it running. Use `status.sh` as the single health check the watchdog reads before deciding whether to restart anything.

## Copy-Paste Starter Prompts

Anyone setting this up for the first time can paste these prompts directly into Grok Bot and adjust the server or client names.

### 1. Set up a Support & Ops triage watch

> Set up a recurring watch for my bot project. Connect to my VPS read-only through my PC over SSH, check my bug reports database, Discord support tickets, and VPS run logs every 3 hours from 9am to 9pm, and track diffs so you only alert me when something is new. Forward any new bugs or failed runs to @Co-Ordinator to fix on a test build, and never post to Discord or release anything without my approval.

### 2. Spin up live GUI test probes and a viewer

> Inspect my probe containers and viewer on my VPS (read-only, no secrets printed), check exact RAM and CPU per probe, and tell me how many test probes can safely run on your computer. Set up a locked-down port-forwarding-only SSH tunnel to my private server, install the matching Java version under /workspace/probes/, launch the probes in native Xvfb displays with a local read-only viewer, and send me a live screenshot once they are running.

### 3. Add a 24/7 auto-recovery watchdog

> Create an idempotent start-all.sh and status.sh for the probes on your computer, then add a recurring watchdog routine every 2 hours (24/7) that checks status.sh, runs start-all.sh automatically if anything went down after a sleep or reboot, and only messages me if something had to be restarted or failed.
