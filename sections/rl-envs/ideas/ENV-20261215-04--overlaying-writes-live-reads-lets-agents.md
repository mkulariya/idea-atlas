---
id: ENV-20261215-04
title: Overlaying writes on live reads lets agents train and search with real tools safely
tldr: A proxy keeps an agent's tool writes in a session-private log and merges them into live read responses, so rollouts can call real write tools without side effects.
section: rl-envs
also_in: []
subtopic: env-infrastructure
type: method
tags: [side-effects, replay, agent-rl, monte-carlo-rollouts, test-time-action-selection]
aliases: [ToolVisor, interface virtualization, copy-on-write tool overlay, speculative tool execution]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.17637', title: 'ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents', role: origin}
related:
- {id: ENV-20261215-02, rel: alternative-to}
- {id: ENV-20261217-09, rel: alternative-to}
superseded_by: null
---

## Summary

RL post-training, evaluation and inference-time search need to try write actions — sending email, editing calendars, updating records — without committing them, and mocked writes break when paired with live reads because a draft created by a mock never appears in the next real read. ToolVisor puts a proxy in front of each tool server, keeps every write in a per-session log of effects and speculative identifiers, and merges that log into live read responses, committing by ordered replay only after approval. On held-out tasks against real tools, virtualized LoRA tuning reaches 83.3% task pass against 66.7% for mock-tuned and 58.3% for base, and virtualized skill tuning reaches 48.0% against 38.2%. On 600 AutomationBench tasks, MCTS with virtualization reaches 77.0% pass@1 against 48.6% for MCTS that must commit at each write and 43.7% single-shot. The median handler is 598 lines per tool server and exact reconstruction is possible for 96.5% of tools, so use it when you tune or search over live MCP-style tools you can proxy. Caveats: no snapshot isolation or atomic commit, side-effecting reads must be routed through the proxy, and the tuning comparisons are small with vendor-built mock baselines.

## Detail

### Problem

RL post-training, evaluation harnesses and inference-time search all need to *try* actions and see their consequences without committing them. For tools that read, that is easy. For tools that send email, edit calendars or update records, current practice substitutes mocks, and mocks fail in a specific way: they must reproduce the data and the behaviour of every read (pagination, ranking, errors, time-zone handling), and services keep changing. The authors cite 45.1% of 10,929 public MCP servers changing tool definitions in one 27-day window. Pairing live reads with mocked writes also breaks, because a draft created by a mocked write never shows up in the next live read.

The result is agents tuned against an approximation of the service that learn habits that fail on the real one.

### Mechanism

**Speculative execution.** Running an action to observe its consequences while preventing those consequences from becoming real.

**Copy-on-write overlay.** A union file system presents a read-only lower layer merged with a private writable upper layer; reads see both, writes touch only the upper layer. ToolVisor applies the same idea at the tool-call interface.

**MCP.** The Model Context Protocol, a standard for exposing tools to agents. **Rollout:** one run of the agent on a task. **MCTS** (Monte Carlo tree search) explores several candidate trajectories before committing to one. **Pass@1** here is the share of tasks the final selected trajectory completes.

A proxy sits between the agent and each tool server and exposes the original tool interface, so neither agent nor service changes. Four components:

1. **Proxy:** routes each call (server-qualified tool name plus authenticated session) to that server's handler.
2. **Handler:** service-specific code that classifies each call as read, write or unsupported, simulates writes, adjusts later reads, and declares what commit depends on. It covers all related tools of a server (supporting CreateDraft requires modelling get, list, search, update and send).
3. **Session store:** an ordered log of writes $W_s=[w_1,\dots,w_n]$ with their effects $\Delta E_i$, the effect history $E_s=\Delta E_1\|\cdots\|\Delta E_n$, a mapping $M_s$ from speculative to real identifiers, a revision number and commit progress.
4. **Commit orchestrator:** replays approved sessions against the real service.

**Write path.** The handler computes the effects (a create introduces an object, an update changes fields, a delete hides it, a move relocates it) and returns a response in the tool's normal format with a speculative identifier. The service is never called.

**Read path.** The read goes to the *live* service. The handler merges $E_s$ into the response, or builds the response from effects alone if the object exists only in the session.

**Commit.** Writes are replayed in order, real identifiers are substituted only in *declared reference fields* (not where the same string appears in an email subject), each outcome is recorded before the next write, and the process stops on an uncertain outcome unless retry is safe. It does not roll back applied writes if a later write fails.

**When exact answers are impossible.** The authors give a necessary and sufficient condition for when interface observations determine the right speculative result; otherwise the handler issues bounded supporting reads, returns a declared approximation, or rejects the call.

### Why it works

The live service stays authoritative for everything the agent has not changed, so data, defaults, pagination, errors and ranking are real. The handler only has to model how the session's *own* writes change reads, which the authors argue is a much smaller problem: a mock faces the difficulty of reimplementing the read path on every query, a handler only on queries that the session's writes affect.

### Evidence

**Deployment (authors report).** In Microsoft's Copilot Tuning since February 2026: 713 tools (44% write) across 26 tool servers. In November 2026 one tenant issued 12.28 million virtualized calls from 2.06 million sessions; 10.1% of calls were writes and 25.8% of sessions contained at least one write.

**Tuning against mocks (held-out tasks, real tools).**
| Experiment | Base | Mock-tuned | Virtualized-tuned |
|---|---|---|---|
| Model tuning (LoRA, rubric-reward RL; 12 held-out tasks x 3 runs) task pass | 58.3% | 66.7% | 83.3% |
| Skill tuning (10 scenarios; 6 held-out prompts each) task pass | 35.8% | 38.2% | 48.0% |

Model tuning rubric pass rate rises 15.3 points to 91.7% with virtualization against 1.4 points with mocks; skill-tuning rubric pass rises 13.4 points (65.0% to 78.4%) against 7.3. Virtualized skill tuning leads on all 10 scenarios.

**Search (600 AutomationBench tasks, three runs).** Single-shot pass@1 is 43.7%. MCTS that must commit at each write reaches 48.6%; MCTS with virtualization reaches 77.0%.

**Cost.** Per-trajectory Office-tool latency falls 11% across 548 production trajectories. The median handler is 598 lines per tool server. Exact reconstruction is possible for 96.5% of tools; 25 tools (3.5%) are limited, of which 16 are search tools (3 reject, 13 approximate).

### Limitations and open questions

The authors state non-goals: no snapshot isolation or serializability under concurrent external changes; no atomic commit (a successful prefix stays visible if a later write fails); no reproduction of hidden service computation; side-effecting reads and out-of-band calls must be routed through the proxy. They have not measured how search approximations affect agents.

My read: the tuning comparisons are small (12 held-out tasks in model tuning, 10 scenarios in skill tuning), use internal models and tasks, and the mock baselines were built by the vendor, so the gain is evidence for the mechanism rather than a general effect size. Handler quality is an engineering cost per service, and the SDK is promised, not yet released.

### How to apply

**When:** you tune or search agents over live SaaS tools and cannot afford real side effects, and you already have an MCP-style tool layer you can proxy.

**Steps:**
1. Put a proxy in front of the tool servers and classify each tool call as read, write or unsupported.
2. Write a handler per *tool server*, not per tool, modelling how creates, updates and deletes change get/list/search results.
3. Reject or approximate what you cannot model exactly (ranked search, server-side business rules) and log those calls.
4. Discard the session after scoring a rollout; commit only after approval in a search setting.

**Smallest experiment:** pick one write-heavy workflow (draft, update, verify, send), virtualize four tools of one service, and compare an agent tuned or searched with a mock versus the overlay on held-out tasks against the real service. Expect about a few hundred lines of handler code; the paper's median is 598 lines per server.

**Pitfall:** keep session state in a store that meets your data-compliance rules; the authors found that, not reconciliation, dominated cost.

Assessment: Try in an experiment. The mechanism is sound and deployed at scale, but the controlled experiments are small and the SDK is not yet public.

### Connections

Closest prior work, as the authors place it: mocks and service virtualization, ToolEmu and StableToolBench (LLM-emulated tools), AppWorld (reimplemented apps), sandboxes and test tenants, native dry-run modes such as Kubernetes server-side dry-run (later calls cannot see its effects), GoEx (execute, then undo), and database ideas such as Bayou and session guarantees. The difference is a copy-on-write overlay *at the tool interface* of independently operated services, with stable speculative identities and controlled commit.

Connections: it is the safe-execution layer for idea 2's rule-rich environments, and the inference-time search result echoes idea 6, where consequence-aware tries (there repeated attempts) matter more than a single shot. It is an alternative to GoEx-style undo and to the mock pipeline of synthetic-environment work.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents](https://arxiv.org/abs/2612.17637) — ToolVisor's proxy keeps writes in a session log merged into live reads: virtualized tuning reaches 83.3% held-out task pass against 66.7% for mock-tuned and 58.3% base, and MCTS with virtualization reaches 77.0% pass@1 on 600 AutomationBench tasks against 48.6% for commit-at-each-write MCTS.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: +relation alternative-to ENV-20261217-09.
- 2026-12-15: created from bulletin 2026-12-15 (#4).
