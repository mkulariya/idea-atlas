---
id: AG-20261225-12
title: Trajectory-verified memory consolidation beats raw note sharing on long-horizon exploration
tldr: A fresh-context consolidator verifies parallel agents' notes against observer-view trajectories and stores scoped, cited memory entries, lifting ARC-AGI-3 RHAE from 55.1 to 80.1 where raw note sharing degrades it to 51.0.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, long-horizon-agents, process-verification, exploration-exploitation, test-time-compute]
aliases: [CoMATE, consolidating memory across trajectories, trajectory-verified memory consolidation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.38711', title: 'CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration', role: origin}
related:
- {id: AG-20261225-06, rel: alternative-to}
- {id: AG-20261204-01, rel: alternative-to}
- {id: AG-20261217-08, rel: alternative-to}
superseded_by: null
---

## Summary

Parallel test-time exploration on hard, unknown environments naturally invites agents to share written notes across branches, but raw note sharing often pollutes peers' context with confident unverified hypotheses and omits the conditions under which a rule held. CoMATE wraps six parallel agents in a shared level-wise search protocol and replaces naive share with evidence-grounded consolidation: a fresh-context instance of the same gameplay LLM pairs each agent's written notes with an observer-view trajectory (visible observations, actions, environment feedback, no internal chain-of-thought or executable code) and checks every claim against recorded actions and outcomes. It stores granular entries that each record a finding, supporting evidence references, an epistemic status (verified, tentative, or conflicting), and explicit applicability conditions, retrieved on demand instead of as one summary paragraph. In a matched six-agent GPT-5.5 harness on the 25 public ARC-AGI-3 games (183 levels), CoMATE reaches 80.1 RHAE (171 levels, 22 games) versus 55.1 for the unconsolidated harness, while raw self-labeled note sharing drops to 51.0; the ablation ladder runs 51.0 to 64.6 (plain summary) to 72.8 (unverified entries) to 80.1 (verified, status-tagged, scoped). Scaling to nine agents reaches 80.9 RHAE, and with GPT-5.6 Sol CoMATE raises 87.6 to 97.0 and clears all 25 games; GPT-5.4 rises 25.2 to 33.3. The extra 29 levels cleared sit deep in their games with longer human baselines. Use it in any parallel exploration harness whose agents exchange notes; the main caveat is evaluation on a single interactive benchmark suite, though action- and token-budget curves are reported accounting for memory inference.

## Detail

### Problem

Running parallel agents at test time is a standard way to explore hard, unknown environments, and teams naturally let agents share their written notes across branches. Yet raw note sharing often *degrades* performance: agents write speculative hypotheses that sound confident, contradict each other, omit the conditions under which a rule held, and pollute peers' context windows.

### Mechanism

**ARC-AGI-3** is an interactive long-horizon exploration benchmark (25 public games, 183 levels) where agents must discover hidden environment mechanics through trial and error. **RHAE** (Relative Human Action Efficiency) and **LAE** measure completion weighted by action efficiency relative to human baselines, with later, harder levels weighted more heavily.

CoMATE wraps parallel test-time exploration in a shared level-wise search protocol (branching, checkpoint handoff, retries) and replaces naive note sharing with **evidence-grounded consolidation**:

1. **Observer-view pairing:** After parallel agents finish a batch of attempts on level $l$, CoMATE pairs each agent's written notes $W_l^{(i)}$ with an **observer-view trajectory** $\tau_l^{(i)}$ containing visible observations, actions, and environment feedback—deliberately excluding internal chain-of-thought and executed code.
2. **Fresh-context verification:** A fresh-context instance of the same gameplay LLM runs $K_l^+ = \operatorname{Consolidate}(K_l, \mathcal{B}_l)$ without taking new environment actions. It checks every claim against recorded actions and outcomes rather than trusting inter-agent textual agreement.
3. **Structured, on-demand entries:** Each consolidated entry records a finding $\phi$, supporting evidence references, its **epistemic status** (verified, tentative, or conflicting/unresolved), and explicit **applicability conditions**. Subsequent agents retrieve only relevant entries on demand instead of ingesting a monolithic summary.

### Why it works

Separating *exploration* from *fresh-context verification* breaks confirmation bias: an agent stuck inside a long trajectory defends its own narrative, whereas a fresh consolidator reading raw observer-view outcomes catches hallucinated rules immediately. Storing structured entries with applicability scope preserves fine-grained mechanics that a single summary paragraph compresses away, while on-demand retrieval prevents context bloat.

### Evidence

Under a matched six-agent harness (B6) on the 25 public ARC-AGI-3 games (183 levels), the authors isolate both the harness and each memory-design step:

| Condition (6 GPT-5.5 agents, ARC-AGI-3) | RHAE | Levels / Games Cleared | Delta vs. B6 |
| --- | --- | --- | --- |
| Bare6 (direct play) / Symbolica6 | 1.3 / 46.5 | — | Harness baseline ladder |
| B6 (no consolidation, matched search scaffold) | 55.1 | 142 levels / 13 games | Reference baseline |
| Individual self-labeled note sharing | 51.0 | — | **$-4.1$ RHAE** (sharing hurts) |
| Plain fresh-context summary (single paragraph) | 64.6 | — | +9.5 RHAE |
| Unstructured on-demand entries (no verification) | 72.8 | — | +17.7 RHAE |
| **CoMATE (verified evidence + status + scope)** | **80.1** | **171 levels / 22 games** | **+25.0 RHAE** (LAE 85.9 vs 67.5) |

Scaling to 9 GPT-5.5 agents reaches 80.9 RHAE (173 levels). With GPT-5.6 Sol, CoMATE raises RHAE from 87.6 (B6) to **97.0** (LAE 97.7), clearing all 25 games and all 183 levels. GPT-5.4 rises from 25.2 to 33.3 RHAE. The 29 extra levels CoMATE clears over B6 sit deep in their games (79% through on average vs 50%) with 2.4$\times$ longer human baselines (179 vs 73 actions).

### Limitations and open questions

The authors evaluate on a single interactive benchmark suite (ARC-AGI-3), and consolidation adds extra LLM inference tokens (though action- and token-budget curves are reported accounting for both gameplay and memory inference). My read: the ablation ladder is immediately transferable to any parallel SWE, debugging, or research-agent swarm—never dump raw peer notes into sibling prompts; run a fresh-context verifier over raw tool outputs and store scoped, cited entries.

### How to apply

1. **Stop sharing raw agent notes across parallel workers:** Raw self-labeled sharing degraded performance by 4.1 points here due to unverified claims and context crowding.
2. **Add a fresh-context consolidator reading observer-view logs:** Strip internal CoT and verify claims strictly against visible tool inputs/outputs before writing shared memory.
3. **Tag every memory entry with epistemic status and applicability conditions:** Store granular entries for on-demand retrieval rather than a single rolling summary paragraph.

Assessment: Try in an experiment. CoMATE's ablation ladder is crystal clear, code is public, and replacing raw note sharing with fresh-context trajectory verification is a drop-in upgrade for any parallel exploration harness.

### Connections

Prior parallel-agent harnesses either concatenated raw shared notes or collapsed history into one summary. CoMATE's clean four-rung ablation ladder (51.0 $\to$ 64.6 $\to$ 72.8 $\to$ 80.1) proves that raw note sharing actively hurts and quantifies the exact lift of on-demand entries (+8.2) and trajectory-grounded epistemic verification (+7.3). Connections: Idea 4 (PAWL) and Idea 6 (MemAP) complement CoMATE—PAWL statistically retires harmful long-term skills while MemAP compiles verified rules into binding action constraints.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration](https://arxiv.org/abs/2612.38711) — On the 25 public ARC-AGI-3 games with six GPT-5.5 agents, CoMATE's fresh-context, trajectory-verified memory consolidation lifts RHAE from 55.1 (matched harness) to 80.1 (171 levels / 22 games) whereas raw self-labeled note sharing drops to 51.0, with an ablation ladder of 51.0 to 64.6 to 72.8 to 80.1 and 97.0 RHAE clearing all 183 levels with GPT-5.6 Sol.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#12).
