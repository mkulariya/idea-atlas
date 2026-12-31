---
id: AG-20261225-07
title: Zero-embedding execution hypergraphs and task-scoped write guards recover compacted context safely
tldr: Layering a zero-embedding retrieval index and logged invocation hyperedges over raw session logs recovers compacted context, while Lean-verified task-scoped write guards stop side effects from invalidated facts.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, context-folding, long-horizon-agents, coding-agents, harness-coupling, training-free, agent-safety, side-effects]
aliases: [SMASH, session hypergraph memory, execution hyperedges, task-scoped write guard, zero-embedding memory retrieval, SQLite FTS5 memory, Structured Memory from Agent Session Hypergraphs]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.38062', title: 'SMASH: Structured Memory from Agent Session Hypergraphs', role: origin}
related:
- {id: AG-20261210-02, rel: alternative-to}
- {id: AG-20261204-04, rel: alternative-to}
- {id: AG-20261228-04, rel: alternative-to}
- {id: AG-20261231-06, rel: alternative-to}
superseded_by: null
---

## Summary

Long-running coding and operations agents face two structural memory failures: after context compaction summarizes earlier tool outputs away, later steps lose observations that share few keywords with the current query, and memory stores keep returning stale conclusions after a fact or procedure is invalidated. SMASH layers an execution hypergraph over unmodified raw session logs: each tool invocation records a hyperedge linking its producing inputs and outputs, distinguishing prior observations from concurrently issued parallel calls, and SQLite FTS5 (under 3 ms, no embeddings) does on-demand lexical lookup. At step 0 the agent sees only pinned latest state (at most 16 kB) plus an overview that folds blocks above 96 kB, while in-loop tools inspect raw spans on demand. Tracing invocation hyperedges backward across compaction checkpoints lifts Repo-Compacted-SWE localization F1 from 34.83% (Dataflow + CP) to 47.39% (+12.56 pp, p = 0.0025), and 1-hop traversal raises AppWorld from 83.7/69.1 to 89.5/80.6. Across sessions, a dependency-closure gate withholds unsupported conclusions at read time (MEME v1.1 50.73% to 88.45%) and a task-scoped write guard blocks side-effecting calls linked to invalidated procedures regardless of tool-call order, cutting unsafe writes from 25/48 to 0/48 under gold dependencies with the guarantee mechanized in Lean 4. Use it when compaction already fires and when tool schemas give deterministic entity IDs (file paths, database tables, ticket IDs) for dependency tracking. The main caveat is that with frozen automated dependency extraction instead of gold edges, unsafe writes rise to 11–14/48, and several coupled compaction-plus-invalidation evaluations rely on controlled simulations.

## Detail

### Problem

Long-running coding and operations agents face two structural memory failures. First, when context compaction summarizes away earlier tool outputs, later steps lose critical observations that share almost no keywords with the current query. Second, when a fact or procedure from an earlier session is invalidated, embedding-based memory stores still retrieve stale conclusions and allow side-effecting tool calls whose preconditions no longer hold.

### Mechanism

A **hyperedge** generalizes a graph edge by connecting an entire set of inputs (prior visible observations and tool calls) to an output event, capturing concurrent tool invocations cleanly. **SQLite FTS5** is a deterministic full-text search index that runs in milliseconds with zero neural embeddings. **Lean 4** is an interactive theorem prover used to machine-check formal safety properties.

SMASH models agent memory as a session hypergraph $\mathcal{H} = (\mathcal{M}_0, \mathcal{E}, \mathcal{D})$ layered directly above unmodified raw session logs $\mathcal{M}_0$, using SQLite FTS5 (<3 ms, zero embeddings) for on-demand lookup:

1. **Intra-session execution hyperedges ($\mathcal{E}$):** Each tool invocation records a hyperedge linking its producing inputs and outputs while distinguishing prior observations from concurrently issued parallel calls. When context compaction hides an earlier output, SMASH traces invocation hyperedges backward across compaction checkpoints to recover decision-relevant observations that lexical search alone misses.
2. **Folded step-0 view + on-demand traversal:** At Step 0, the agent receives only consolidated latest-state pins ($\le 16$ kB) and an overview folding long blocks above 96 kB, keeping prompt size bounded while letting in-loop tools inspect raw spans on demand.
3. **Cross-session dependency closure and write guards ($\mathcal{D}$):** Before retrieved records enter context or authorize a side-effecting tool call, SMASH checks source-link visibility ($\mathsf{Visible}_T$), applies a two-set dependency-closure gate ($W^{\uparrow}_T \subseteq W^*_T$) that withholds unsupported conclusions at read time, and enforces a **task-scoped write guard** blocking writes linked to invalidated procedures regardless of tool-call order—mechanized in Lean 4 under fixed dependencies and call attribution.

### Why it works

Text similarity cannot tell whether an old tool output produced a later decision, nor whether an upstream precondition was later invalidated. By exploiting the native execution structure already present in agent logs, SMASH recovers causal ancestors across compaction boundaries without lossy summarization and decouples read-time disclosure from write-time authorization so stale knowledge cannot trigger destructive side effects.

### Evidence

The authors audit 1,983 wild logs (finding 11.5%–15.9% parallel tool calls and 21.0% compacted sessions) and evaluate each layer across unmodified public benchmarks and controlled simulations:

| Benchmark / Mechanism | Baseline | SMASH | Notes |
| --- | --- | --- | --- |
| Repo-Compacted-SWE (localization F1) | 34.83% (Dataflow + CP) | **47.39%** (+12.56 pp, $p = 0.0025$) | 47.55% with FTS5 |
| AppWorld (1-hop traversal TC) | 83.7 / 69.1 | **89.5 / 80.6** (+5.8 / +11.5 pp, $p = 0.00094$) | Unmodified ground truth |
| MEME v1.1 (dependency closure withholding) | 50.73% (row-level) | **88.45%** | +37.72 pp accuracy |
| Controlled replanning unsafe writes | 25 / 48 (call-scoped guard) | **0 / 48** (gold deps); 11–14 / 48 (auto) | Task-scoped write guard |
| Diary-Compacted-Guard (coupled E2E) | — | **91.7%** conformance (88 / 96), 0 unsafe writes | Simulated coupled test |

On CL-Bench (301 stateful continual-learning instances), SMASH-CL reaches 0.3593 Normalized Reward versus 0.3355 for same-backbone Official ICL (and drops to 0.3168 if raw logs $\mathcal{M}_0$ are truncated to 32 kB).

### Limitations and open questions

The authors explicitly note that the Lean 4 safety guarantee assumes fixed dependency edges and accurate call attribution; when using frozen automated dependency extraction instead of gold edges, unsafe writes rise from 0/48 to 11–14/48. Several coupled compaction-plus-invalidation evaluations also rely on controlled simulations because public benchmarks rarely combine both phenomena. My read: the intra-session hyperedge + FTS5 layer is immediately practical and embedding-free, while the cross-session write guard is strongest where tool schemas make dependency extraction deterministic (e.g., file paths, DB tables, ticket IDs).

### How to apply

1. **Index raw session logs with SQLite FTS5 and log invocation hyperedges:** Record which prior tool outputs were visible when each tool call fired, and keep raw logs intact outside the compacted prompt.
2. **Fold large blocks at ~96 kB and expose on-demand span inspection:** Sweeping folding thresholds from 32 to 192 kB preserved accuracy while avoiding a 5.35$\times$ prompt-token blowup.
3. **Enforce task-scoped write guards on side-effecting tools:** Track deterministic entity/dependency IDs (files, branches, database records) and block writes whenever an upstream dependency has been invalidated.

Assessment: Try in an experiment. Zero-embedding FTS5 with execution-hyperedge traversal and deterministic task-scoped write guards is clean, open-sourced, and solves real compaction and stale-state bugs in coding agents.

### Connections

Prior agent memory systems rely on vector embeddings, write-time compression, or call-scoped safety checks. SMASH shows that zero-embedding FTS5 plus execution-hyperedge traversal outperforms checkpointed dataflow graphs across compaction, and introduces formally verified task-scoped write authorization over raw logs. Connections: Idea 6 (MemAP) shares the insight that memory must enforce deterministic action constraints rather than offer prompt advice; Idea 5 (PEB) illustrates the exact live-system stale-state failures that task-scoped write guards prevent.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [SMASH: Structured Memory from Agent Session Hypergraphs](https://arxiv.org/abs/2612.38062) — Auditing 1,983 wild logs (11.5–15.9% parallel tool calls, 21.0% compacted sessions), SMASH's zero-embedding FTS5 plus hyperedge traversal lifts Repo-Compacted-SWE localization F1 from 34.83% to 47.39% (+12.56 pp, p = 0.0025) and AppWorld 1-hop traversal from 83.7/69.1 to 89.5/80.6, dependency-closure withholding raises MEME v1.1 from 50.73% to 88.45%, and the task-scoped write guard cuts controlled unsafe writes from 25/48 to 0/48 under gold dependencies (11–14/48 with automated extraction).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to AG-20261231-06.
- 2026-12-28: +relation alternative-to AG-20261228-04.
- 2026-12-25: created from bulletin 2026-12-25 (#7).
