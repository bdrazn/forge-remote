# Forge Remote

**Start an investigation in VS Code, let another machine do the work and check the result from a phone.**

I built Forge Remote because the device in my hand, the machine with the repository and the machine with enough memory to run a job can be three different computers.

[View the timing study](https://jimpopoola-website.vercel.app/lab/offload) · [Explore the agent runtime](https://github.com/bdrazn/forge-agents) · [See the iOS client](https://github.com/bdrazn/forge-web-ios)

## How a job finds a machine

Consider an agent that needs to compact a snapshot of its saved state while a conversation is still active.

1. **Identify the workspace.** The request carries its workspace identity. A VS Code Remote companion can report where the working files actually live.
2. **Choose a worker.** The scheduler weighs CPU load, free memory, network latency and active jobs. Workers on registered hosts poll for work, so a worker machine needs no inbound job listener.
3. **Keep concurrent runs separate.** A lease coordinates access to each run’s checkout, session and memory. By default two runs can proceed per account while additional work waits.
4. **Return the result.** The conversation belongs to the account. A user can reopen the thread on another device and review the work.

I exercised snapshot compaction, search and source analysis across a VPS, a Mac Studio and a Linux home server. I tested scheduling and lease behavior with synthetic conversations and disposable data before moving jobs to live hosts.

## When was the extra trip worth it?

| Snapshot compaction | Local path | Worker path |
| --- | ---: | ---: |
| Elapsed time | 1,152 ms | **376 ms** |
| Reported peak memory | 89 MiB | **23 MiB** |

The measured job finished **776 ms sooner**. A busy queue could consume all of that margin. This comparison covers one workload and measures memory on the reported execution paths. Total memory consumption across the machines remains an open question.

For the next benchmark I’d vary snapshot size and queue depth, then separate waiting, transfer and execution time. The result I want is a cutoff for when the scheduler should keep a job local.

## What requires a person

Remote workspace access and host administration carry different permissions. Ordinary users see repository projects. The infrastructure owner can also schedule host monitors and receive their reports in a conversation.

| Host command event | Behavior |
| --- | --- |
| A command is requested | A person reviews that individual command. |
| No decision arrives within 45 seconds | The request expires. Switching workspace also cancels it. |
| An approved command starts | It runs non-interactively for up to 60 seconds and returns at most 32 KB of combined output. |

Remote Ollama requests can travel to the machine that holds the model. That lets a lightweight client use a larger model without moving the weights to the device.

**Engineering notes** · TypeScript, Node.js, SQLite, server-sent events, Cloudflare and Swift. The broker and worker implementation are private.

[Forge Home](https://github.com/bdrazn/forge-chrome) · [Memory benchmarks](https://github.com/bdrazn/forge-memory) · [Jimmy Popoola](https://github.com/bdrazn/bdrazn)
