---
id: AG-20261210-02
title: Store removed tool outputs under typed pointers so compacted agents can reload them verbatim
tldr: Masking old tool outputs behind deterministic typed pointers, keeping originals in a store with a load tool, lets a 32K-context agent match or beat the same agent at a 200K window.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [context-folding, long-horizon-agents, harness-coupling, memory-systems, training-free, cost-reduction]
aliases: [Context Bookmarking, CB, typed pointer compaction, load(id) verbatim reload, recoverable context compression]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 73
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.12493', title: Recoverable Context Compression for Long-Horizon LLM Agents, role: origin}
related:
- {id: AG-20261127-04, rel: variant-of}
- {id: AG-20261125-07, rel: alternative-to}
- {id: AG-20261210-03, rel: combines-with}
- {id: AG-20261215-09, rel: has-variant}
- {id: AG-20261225-07, rel: alternative-to}
- {id: AG-20261230-08, rel: has-variant}
superseded_by: null
---

## Summary

Long-horizon coding and research agents accumulate tool outputs faster than their context window, and the standard production fixes, summarization and observation masking, discard the original text permanently, so an agent that loses an ephemeral observation such as a search result or build log must re-issue the call, which returned different content in 34% of 2,411 re-run calls (89% of re-issued searches). Context Bookmarking is training-free: every stage that removes content first writes it to a bookmark store under a deterministic typed ID (e.g. b1.s1 for the first search result of branch 1), then masks the transcript, escalating only if the budget is still exceeded. The cascade orders compression by semantic cost: on branch close mask tool outputs with no LLM call, then merge branch transcripts into a summary that cites pointer IDs, then mask old main-context tool outputs, then summarize the main context into a structured checkpoint. A single load(id) tool returns stored content verbatim, and branch/return_branch keep bulky observations inside isolated sub-contexts. With Claude Sonnet 4.5 at a 32K budget, CB leads the strongest irrecoverable baseline on SWE-bench Verified, SWE-bench Pro, TerminalBench 2 and BrowseComp-Plus by 1.2, 0.1, 5.6 and 3.9 pp, and at 32K it exceeds ReAct at 200K by 1.4, 4.5 and 17.6 pp on Verified, TB2 and BC-Plus. On BC-Plus the ablation favours pointer lookup (73.4) over BM25 retrieval from the same store (71.9) and over re-running the stored call (71.7), and load itself adds 1.6 pp. Use it when compaction already triggers and tool outputs cannot be regenerated; the lead is small on persistent benchmarks (1.2 and 0.1 pp) where the agent can re-read a file, and it was mainly tested with one model family.

## Detail

### Problem

Long-horizon agents (coding, research) accumulate history faster than the context window. The common production fix is summarisation or observation masking, which discards the original text permanently. The risk that a critical observation is gone grows with trajectory length, and the agent then has to repeat tool calls to get it back, which may themselves be compressed on the next overflow.

This hurts most for *ephemeral* observations that the environment cannot return again unchanged, such as search results or build logs. When the paper re-ran stored calls, 34% of 2,411 returned different content (89% of re-issued searches).

### Mechanism

**Observation masking.** Replace old tool outputs with a placeholder while keeping the model's reasoning and tool calls.

**Summarisation / compaction.** Replace old turns with an LLM-written summary when the token budget is hit.

**Context-Folding.** Run each subtask in a branch and fold the branch into a summary when it ends.

**Persistent vs ephemeral observation.** Persistent: the agent can re-read a file on disk. Ephemeral: once compressed, the environment cannot reproduce it (search results, test logs).

**ReAct.** The agent loop of reason, act, observe, with the whole history appended each step. Here $\tau$ is the full trajectory $(a_1,o_1,\dots,a_T,o_T)$ and $C_t$ the active context.

CB is training-free and adds three things to a standard agent loop.

**1. Branch isolation.** Two extra tools, `branch` and `return_branch`, let the agent run a self-contained subtask in its own sub-context. Branches are not nested. Large tool outputs stay inside the branch.

**2. Progressive compression cascade.** Every stage that removes content first writes it to a bookmark store $\mathcal S$ under a deterministic typed ID (for example `b1.s1` is the first search result of branch 1), then escalates only if the budget is still exceeded:
- Stage 0, on branch close: replace each tool output in the branch with its pointer; keep reasoning and calls verbatim. No LLM call.
- Stage 1: merge masked branch transcripts into one rolling summary that cites pointer IDs.
- Stage 2: mask old tool outputs in the main context, keeping the most recent ones. No LLM call.
- Stage 3: summarise old main-context turns into a structured checkpoint; the pre-summary transcript is stored.

**3. Pointer access.** One tool, `load(id)`, returns stored content verbatim. Granularity can be a single observation, a branch transcript or a main-context transcript. The model formulation is $p^{CB}_\theta(\tau\mid q)=\prod_t \pi_\theta(a_t\mid q, C(\tau_{<t},\mathcal S))\,P(o_t\mid\tau_{<t},a_t)$, where $C$ is the compression function that writes to $\mathcal S$ and, for a `load` action, the environment response is fixed as $\mathcal S[id]$.

Example: a branch investigating a failing test produces four observations totalling 25K tokens; Stage 0 turns them into four pointers, and later the agent can call `load("b1.s1")` for the exact grep output.

### Why it works

The cascade orders compression by semantic cost: it first removes what is cheapest to recover (tool outputs, which are bulky and mechanically restorable) and keeps reasoning, then falls back to lossy summarisation. Because the pointer is deterministic, recovery is exact, unlike embedding or BM25 search over a store, which can return an approximate match.

The authors attribute the small-context result to this: ReAct at 200K never loses an observation but must attend to all of them, whereas CB keeps the active context short and loads an observation only when needed. Their cited background is that models degrade on recall-heavy long inputs.

My read: the main effect is removing the *irreversibility* of compaction.

### Evidence

**Setup.** Claude Sonnet 4.5 (temperature 0) at a 32K active-context budget on SWE-bench Verified, SWE-bench Pro, TerminalBench 2 (TB2) and BrowseComp-Plus (BC-Plus). Code tasks use mini-SWE-agent with one bash tool in Docker; BC-Plus uses a custom agent with BM25 `search` over a 100K-document corpus and `open_page`. Step limit 250 turns. Baselines: summarisation, observation masking, Context-Folding, plus ReAct without compression.

**Results (text of the paper).**
- CB leads the strongest irrecoverable baseline on all four: by 1.2 (Verified), 0.1 (Pro), 5.6 (TB2) and 3.9 pp (BC-Plus). On BC-Plus the gaps to Context-Folding and Summarization are 3.9 and 4.0 pp (both $p\le0.008$).
- At 32K, CB exceeds ReAct at 200K by 1.4 (Verified), 4.5 (TB2) and 17.6 pp (BC-Plus); it is competitive on Pro. ReAct at 32K trails by 9.0 to 65.2 pp because 26% to 90% of tasks outgrow the budget.
- Other models on BC-Plus: Haiku 4.5 reaches 65.2 and Opus 4.6 82.0; CB leads Summarization by 8.3 and 6.8 pp.
- At a 16K budget (Table 4), CB gets 71.2 on Verified and 72.3 on BC-Plus while observation masking drops to 58.0 on Verified.
- About half the tool calls of Context-Folding on Verified and Pro.

**Ablation (Table 5, BC-Plus, 32K).** Branch only (the Context-Folding baseline) 69.5; Summarization 69.4; branch + load 72.8; full CB 73.4. CB without load 71.8, so load adds 1.6. Replacing `load` with embedding search 69.4, BM25 71.9, or re-running the stored call 71.7, against 73.4 for pointer lookup. Removing only Stage 1 or Stage 2 lowers BC-Plus by 1.3 and 1.4 pp.

### Limitations and open questions

**Authors' limits.** On the persistent benchmarks the lead is small (1.2 and 0.1 pp), because the agent can usually re-read a file; the paper expects this.

**What was not tested / my read.** One main model family (Claude Sonnet 4.5) with other sizes only on BC-Plus. The search tool is BM25 over a fixed corpus, so ephemerality there is partly a property of the harness. The agent has to choose to call `load`; failure cases where it forgets a pointer exist but I found no rate for it in the text. The comparison with search-based retrieval uses the same store, so it supports pointers over similarity, not CB over a well-built memory system. I found no code link in the text.

### How to apply

**When:** your agent already hits the context limit and relies on summarisation or masking, especially if tool outputs cannot be regenerated (search results, test logs, API responses).

**Steps.**
1. Add `branch`/`return_branch` and `load(id)` tools to your harness.
2. On branch close, write every tool output to a key-value store under IDs like `<branch>.<type><n>`, and mask them in context. Do not call an LLM here.
3. Only if still over budget, summarise the branch and cite the IDs; then mask main-context outputs; summarise main context last.
4. Keep the most recent observations unmasked.

**Pitfall.** Store the full original, not a truncation, or `load` stops being verbatim.

**Smallest experiment.** Take 30 tasks from your own agent logs where compaction happened. Run your current compaction and the pointer variant at a 32K budget and compare resolve rate and mean tool calls.

Assessment: Adopt now. Cheap, training-free, consistent across four benchmarks and three model sizes on BC-Plus, with an ablation isolating pointer-based loading.

### Connections

Closest work named in the paper: MemGPT (evicts to an external store, retrieves by similarity search), Mem0 and A-MEM (extracted facts or notes, retrieved by similarity), ReadAgent (gist memory over a fixed input document), Lossless Context Management (summaries expandable by identifier, evaluated on long-context aggregation rather than coding or search), and Context-Folding (same branch structure, but folds to a summary only). The difference: every removal is stored under a deterministic pointer, so recovery is exact and addressable, and the cascade is ordered by semantic cost.

**Connections.** Idea 3 (LookAgain) cuts the context growth at its source by grouping GUI operations so fewer screenshots are produced; CB manages growth that has already happened, so the two combine. Idea 9 (skill ablation) notes that long tool-call chains are where context management becomes a bottleneck. Compared with plain summarisation (the production default) CB is a drop-in alternative that keeps the same compaction trigger.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [Recoverable Context Compression for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.12493) — Deterministic typed pointers plus a load tool beat irrecoverable compaction on four benchmarks by 1.2 to 5.6 pp and beat 200K ReAct at 32K by up to 17.6 pp, with pointer lookup (73.4) above BM25 retrieval (71.9) and re-running the stored call (71.7) on BrowseComp-Plus.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation has-variant AG-20261230-08.
- 2026-12-25: +relation alternative-to AG-20261225-07.
- 2026-12-15: +relation has-variant AG-20261215-09.
- 2026-12-10: +relation combines-with AG-20261210-03.
- 2026-12-10: created from bulletin 2026-12-10 (#2).
