# Forge Remote — supervise your agents from anywhere

The remote layer of the Forge runtime: agents, threads and automations live on your server, and any client you sign in on can see and steer them. Workspaces can be hosted on another machine; hosts can be watched; workers can be spread across the machines you own.

> Most Forge source is private. This page is about what the remote layer makes possible — and the rules that keep it safe.

## What it does

- **Remote agents** — agents are grouped by GitHub repository. Threads, automations, skills, secrets (names only), provider setup and chat all travel with your account, so a phone, a laptop and a desktop see the same agent.
- **Remote workspaces** — a broker / gateway / protocol layer lets a focused client work inside a folder hosted somewhere else. Requests carry a per-request workspace identity; an API key can only narrow access, never widen it.
- **Host monitors** — the infrastructure owner can attach an agent to a specific host (VPS, Mac Studio, the home server), put it on a schedule, and get results in the same conversation. Everyone else only sees ordinary repository projects.
- **Remote workers** — a standalone worker module (`serve(host, tokenFile)`) runs under a user service. Each host gets its own 32-byte random token (stored only as a SHA-256 digest); valid host IDs are a fixed set; work is pulled, never pushed.
- **Remote companion** — a VS Code Remote session can be paired with Forge and report its connection info, so the runtime knows where the real files live.
- **Model proxy** — remote Ollama requests forward to the machine that actually holds the model, so a thin client can still use a big local model.

## Rules the design enforces

| Rule | Why it matters |
| --- | --- |
| Hosts poll; nothing inbound | No listening port, no tunnel, no inbound firewall rule on a machine you own |
| Ask every time for host commands | One command per approval; 45 s wait, then it expires; switching workspace cancels |
| 60 s timeout, bounded output | Host commands are non-interactive, return ≤ 32 KB of combined output |
| Two concurrent runs per account by default | Extra work waits for a free slot instead of stampeding |
| Per-agent lease, session, memory and checkout | Automations cannot collide with each other or with you |
| Only the infrastructure owner sees host choices | Host monitors are invisible to normal accounts |

## What it measured

- Remote worker jobs complete end to end from the VPS to a paired Mac Studio and to the Linux home server — snapshot compaction, source analysis and search all ran through the pool.
- Resource-aware worker selection (CPU load, free memory, latency, active jobs) went live, with a 24-hour monitoring pass.
- The automation scheduler and lease paths were verified with synthetic conversations and disposable data before any live host was touched.

## Stack

TypeScript / Node · SQLite · SSE · Cloudflare tunnels · per-host tokens · Swift client

## Status

Active and in daily use across the Forge fleet. Implementation (broker, protocol, worker internals) is private.
