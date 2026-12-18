---
id: AG-20261218-02
title: Treating prompt caches as versioned Frames cuts agent input spend by eliminating warm rewrites
tldr: Production audit of 206,753 agent calls finds warm prefix rewrites cause 59% of cache-write spend; treating prompts as versioned, byte-stable Frames cuts first-call input cost 61%.
section: agents
also_in: []
subtopic: memory-context
type: finding
tags: [kv-cache, cost-reduction, harness-coupling, long-horizon-agents, memory-systems]
aliases: [Frames, FRAME.md, prompt cache as versioned context, cache-write spend audit, warm rewrite, cache Bill, prefix invalidation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.25352', title: 'Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills', role: origin}
related:
- {id: AG-20261207-02, rel: combines-with}
- {id: AG-20261218-08, rel: combines-with}
superseded_by: null
---

## Summary

Long-running agents report ~90% prompt-cache hit rates so teams assume caching is healthy, but commercial APIs charge 1.25x-2.0x base input for cache writes against 0.05x-0.10x for reads, so a small share of rewritten tokens dominates the input bill. The authors formalize a Frame (FRAME.md) as a named, versioned, byte-stable prompt prefix paired with a sharing scope and TTL policy, a per-call cost and reset-cause ledger, and a trace-driven replay simulator that prices any harness policy change on recorded traffic before deployment. They argue it is a third category of agent context beside Memory and Skills, because neither governs byte-level prefix stability, TTL selection or cross-thread sharing. In a production audit of 206,753 calls (29.35B tokens read, 3.02B written), 89.9% of tokens are cache reads yet cache writes are 54.0% of input spend at 0.10x read pricing and 68.4% at 0.05x, and warm rewrites within TTL are 59% of write spend versus 15% for idle expiry. Guided by that audit they freeze the tools array mid-thread and defer 40 on-demand tools (93 tokens vs 18,039 full declarations), append volatile preference and memory-digest edits as tail notes, share a scheduled-job prefix with affinity hints, and drop keep-alive pings and non-textual reasoning-effort changes; replay estimates ~23% lower weekly cache-write spend. Live on one project's 12 threads, a FRAME.md raised first-call reads from 16.3% to 72.9% and cut first-call cost 61%. Keep-alive pings lost 6.5x the rewrites they prevented and 1-hour TTL on interactive threads raised weekly write spend 31%, so use this when auditing agent input cost; the caveats are one developer's workspace, replay rather than live A/B savings, and 34 live threads on one explicit-breakpoint commercial API.

## Detail

### Problem

Long-running coding and productivity agents routinely report ~90% prompt-cache hit rates, leading teams to assume their caching is healthy. Because commercial APIs charge 1.25x–2.0x base input for cache writes versus 0.05x–0.10x for cache reads, a tiny fraction of rewritten tokens dominates the bill. Neither Memory (what the agent knows) nor Skills (how it works) governs byte-level prefix stability, TTL selection, or cross-thread sharing, so harness bugs silently burn half the input budget.

### Mechanism

**Prompt caching** reuses the computed Key-Value (KV) states of an exact byte-identical prompt prefix across API calls at a steep discount (0.05x–0.10x base input on Anthropic's pricing, versus 1.25x for 5-minute cache writes and 2.0x for 1-hour writes). A **cache breakpoint** marks the end of the cached prefix; providers scan a finite **lookback window** (e.g., 20 content blocks) to locate prior breakpoints. **Replica affinity** routes requests with the same prefix hint to the serving replica holding that warm cache.

The authors formalize a **Frame** (`FRAME.md`) as a third category of agent context alongside Memory and Skills: a named, versioned, byte-stable prompt prefix paired with (1) a sharing scope and TTL policy (`5m`, `1h`, or `auto`), (2) a per-call cost and reset-cause ledger (`cache Bill` and per-thread `X-ray`), and (3) a trace-driven replay simulator that prices any harness policy change on recorded traffic before deployment.

Guided by a production telemetry audit of 206,753 calls (14,022 sessions), they implement five harness interventions:
1. **Freeze the tools array mid-thread** and move 40 on-demand tools behind `defer_loading` (93 tokens vs. 18,039 full declarations).
2. **24-hour preference freeze**: append mid-thread user preference edits as tail notes instead of mutating the system header.
3. **24-hour memory-digest freeze**: hold the summary table of contents constant for 24 hours to eliminate mid-thread re-renders.
4. **Shared scheduled-job prefix**: route recurring jobs with a shared prefix-affinity hint and upgrade to 1-hour TTL only when seen within the hour.
5. **Disable background keep-alive pings** and hold non-textual request parameters (such as reasoning `effort`) constant across turns.

### Why it works

Provider prompt caches match strictly from byte zero and also hash non-textual request parameters into the cache key. Any mid-thread edit to a system block, tool declaration, or reasoning `effort` parameter—or emitting more than 20 content blocks in a turn so the prior breakpoint falls outside the lookback window—invalidates the entire 60k–250k token prefix while it is still warm. Moving volatile updates to the prompt tail and routing related threads to a shared compiled Frame turns repeated cold writes into cheap reads.

### Evidence

Across 206,753 production calls (29.35B tokens read, 3.02B written, 0.28B uncached), the authors report 89.9% cache-read token share, yet cache writes account for **54.0%** of input spend at 0.10x read pricing and **68.4%** at 0.05x (§4.1). Their trace simulator matches empirical hit rate within 0.1 percentage points (89.5% vs. 89.6%).

| Write-Spend Category / Experiment | Measured Result |
| --- | --- |
| Warm rewrites within TTL (full history) | 59% of write spend (30% root, 29% sub-agents) vs. 15% idle expiry |
| Labelled warm-rewrite causes (27,533 calls) | 27% lookback stranding, 11% mid-thread mutation, 8% replica availability |
| Non-textual `effort` drop on call 2 | 720/720 sub-agents missed cache vs. 14/14 constant hit |
| Five harness interventions (replay) | ~23% weekly cache-write spend reduction |
| Negative: keep-alive pings (1,901 pings/14d) | Lost **6.5x** the rewrites they prevented (970/1,107 waits ended in 240–300s) |
| Negative: 1-hour TTL on interactive threads | Increased weekly write spend by **+31%** |
| Live Project `FRAME.md` (12 threads) | First-call reads 16.3% -> 72.9%; **-61%** first-call cost (-58% at 0.10x) |
| Live `lifetime: auto` (10 threads, 7–15m gaps) | Breaks even on thread 3; **-27%** first-call cost vs. 5m TTL |
| Live pinning 3 repo files | **-40%** whole-turn cost, **-29%** wall time |

In the shared scheduled-job intervention, warm starts rose from 8 to 1,043 of 1,419 runs (~9% net weekly savings).

### Limitations and open questions

The observational trace comes from a single developer's workspace with heavy sub-agent and scheduled-job traffic, and the 23% weekly savings are trace-replay estimates rather than a longitudinal live A/B rollout. Live experiments total 34 threads on one project and one explicit-breakpoint commercial API. Sharing Frames across multiple users also introduces a cache-timing side channel. My read: even though exact spend shares will vary by team, the diagnostic taxonomy (lookback stranding, non-textual keys like `effort`, and the 6.5x keep-alive trap) applies immediately to almost every production LLM agent harness.

### How to apply

Stop monitoring cache hit rate alone; log cache-write spend as a share of total input cost and classify every call where `<50%` of a warm prompt hits cache. Audit your harness for four common bugs: (1) mutating tool lists or system prompts mid-thread (move updates to tail notes and use `defer_loading`), (2) changing non-textual parameters like reasoning `effort` between turns or sub-agents, (3) emitting >20 content blocks before placing a cache breakpoint, and (4) running keep-alive pings or blanket 1-hour TTLs without trace replay. Smallest experiment: run a one-week log audit of your agent's API responses, flag every call within 5 minutes of the previous turn that had `<50%` cache read, and inspect what byte or parameter changed.

Assessment: Adopt now. A concrete, low-effort harness audit that fixes silent 50%+ input-spend leaks and debunks costly keep-alive and 1-hour TTL habits.

### Connections

Prior context frameworks (Generative Agents, MemGPT, CoALA, Anthropic Agent Skills) treat context purely as an information-retrieval problem. Frames is the first production measurement study attributing every cache reset by cause and formalizing prompt-cache economics as a versioned harness primitive.

**Connections:** Directly complements Idea 8 (Reprise): Frames prevents avoidable prefix invalidations at the API/harness layer, while Reprise recovers KV/recurrent states inside a self-hosted inference engine when context compaction forces the prefix to mutate.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills](https://arxiv.org/abs/2612.25352) — Auditing 206,753 production agent calls (89.9% cache-read token share), cache writes were 54.0% of input spend at 0.10x read pricing and 68.4% at 0.05x, and warm rewrites within TTL were 59% of write spend versus 15% idle expiry; a live FRAME.md raised first-call reads from 16.3% to 72.9% (-61% first-call cost), replay of five harness interventions cut ~23% weekly write spend, while keep-alive pings lost 6.5x the rewrites they prevented and 1-hour TTL on interactive threads added 31%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation combines-with AG-20261218-08.
- 2026-12-18: created from bulletin 2026-12-18 (#2).
