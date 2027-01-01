---
id: AG-20261218-10
title: Rolling out-of-batch verification prevents self-improving agents from overfitting noisy production feedback
tldr: Freezing the configuration within each batch and verifying proposed edits only on later noisy batches, with post-merge rollback, preserves 76.8%–89.5% of clean-feedback self-improvement gains.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [scaffold-search, harness-coupling, self-improvement, agent-evaluation, distribution-shift]
aliases: [RoVeRSI, rolling-verified recursive self-improvement, out-of-batch verification, post-merge rollback]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 78
evidence: B
first_seen: '2026-12-18'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.25282', title: 'RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams', role: origin}
related:
- {id: AG-20261211-06, rel: alternative-to}
- {id: AG-20261204-10, rel: alternative-to}
- {id: AG-20261218-09, rel: combines-with}
- {id: ENV-20261224-07, rel: combines-with}
- {id: AG-20261225-04, rel: combines-with}
- {id: AG-20270101-03, rel: alternative-to}
superseded_by: null
---

## Summary

Production agents generate abundant everyday user and system feedback, but that feedback is messy—incomplete, inconsistent, or wrong (e.g., a user marking a real invoice as junk)—and standard recursive self-improvement (RSI) uses the same feedback both to propose and to accept configuration edits, so it memorizes feedback errors and loses 10–24 points when feedback is noisy. RoVeRSI decouples proposal, acceptance and retention across time on the same noisy feedback stream, with no clean validation set: the agent configuration is frozen within each batch and edits are merged only at batch boundaries; proposals are modular and traceable, and every task that inspired or selected a candidate is banned from ever verifying it; pending candidates are evaluated counterfactually (with and without the edit) on later batches and merged only when accumulated out-of-batch evidence crosses a positive threshold; and merged edits stay under monitoring, with rollback of the edit together with its dependents when net evidence turns negative. On an industrial Root Cause Analysis stream (148 clean / 196 noisy train) and ServeLearnBench Banking L1 (336 train, 28 corrupted labels) with gpt-5.6-terra, all five RSI baselines drop under noisy feedback — Meta-Harness loses 10.09 points on RCA and GEPA 24.16 points on ServeLearnBench relative to clean feedback, reversing clean-feedback rankings — while RoVeRSI ranks first under noise on both and preserves 76.8% and 89.5% of its clean-feedback gain. Disabling both temporal gates costs 5.48 points on RCA and 6.18 on ServeLearnBench. Use it when a production agent automatically edits its own rules, skills or prompts from user corrections: batch updates, tag proposed rules with the task IDs that produced them, shadow-run pending rules on the next one or two batches of incoming traffic against incoming corrections, and track post-merge win/loss deltas to revert drifting rules. Main caveats: it requires task-level feedback targets that can score alternative counterfactual outputs, so pure bandit feedback that only rates the served response does not apply; counterfactual with/without re-runs add inference cost; and all experiments used a single backbone.

## Detail

### Problem

Production agents generate abundant everyday user and system feedback, but that feedback is messy—incomplete, inconsistent, or flat-out wrong (e.g., a user accidentally marking a real invoice as junk). Standard recursive self-improvement (RSI) methods use the same feedback to both propose and accept configuration edits, causing them to memorize feedback errors and lose 10–24 points when feedback is noisy.

### Mechanism

**Batched stream RSI** updates an agent's editable configuration (instructions, operating rules, skills, or code modules) across sequential batches $B_t = \{(I_j, \widetilde{Y}_j)\}$ where $\widetilde{Y}_j$ is observed, potentially noisy feedback. **Counterfactual scoring** runs both the current configuration and a candidate edit on the same task input $I_j$ and compares both outputs against the same observed feedback target $\widetilde{Y}_j$.

**RoVeRSI** decouples proposal, acceptance, and retention across time using the *same* noisy feedback stream (no clean validation set required):
1. **Freeze within batch:** Keep the agent configuration $A_t$ fixed throughout batch $B_t$ and apply merges/removals only at batch boundaries.
2. **Traceable proposals:** At the end of batch $B_t$, propose modular, traceable configuration edits (with explicit dependency links) from errors in $B_t$. Crucially, **exclude every task that inspired or selected a candidate from ever verifying it**.
3. **Rolling candidate verification:** On subsequent batches $B_{t+1}, B_{t+2}, \dots$, evaluate each pending candidate counterfactually (running the agent with and without the edit on incoming tasks) against the incoming noisy feedback $\widetilde{Y}_j$. Merge a candidate only once accumulated out-of-batch evidence crosses a positive threshold.
4. **Continued post-merge monitoring & rollback:** Keep merged edits under ongoing verification on later batches; if shifting user behavior or residual noise turns an edit's net evidence negative, roll back the edit **together with any dependent edits**, and log the failure in memory to inform future proposals.

### Why it works

Feedback noise in a batch is correlated with the edit proposed from that batch, so in-batch selection rewards memorizing the error. Independent future tasks break that correlation: an edit that overfit one corrupted label (e.g., "send invoices to junk") fails on normal invoices in later batches even if later batches also contain occasional noise. Post-merge monitoring adds a second safety net when operating policies drift over time.

### Evidence

Evaluated with `gpt-5.6-terra` (medium reasoning effort) on two continual streams—an industrial Root Cause Analysis dataset (RCA: 148 clean / 196 noisy train with 48 missing/vague/wrong labels, 76 clean test, 3 inference runs) and ServeLearnBench Banking L1 (336 train across 4 shifting rule windows with 28 corrupted labels, 178 clean test)—against five RSI baselines (GEPA, ACE, RRSI, Meta-Harness, DREAM-RSI) (Tables 1–2):
- **Noise sensitivity of baselines:** Under noisy feedback, every RSI baseline drops on RCA and all but near-static ACE drop on ServeLearnBench—**Meta-Harness loses 10.09 points** on RCA and **GEPA loses 24.16 points** on ServeLearnBench relative to clean feedback, reversing clean-feedback rankings.
- **RoVeRSI robustness:** Ranks **#1 under noisy feedback** on both datasets and **#2 under clean feedback**, preserving **76.8%** of its clean-feedback gain on RCA and **89.5%** on ServeLearnBench.
- **Ablation (Table 2):** Disabling both candidate verification and post-merge monitoring drops noisy-feedback performance by **5.48 points on RCA** and **6.18 points on ServeLearnBench**, confirming both temporal gates earn their keep.

### Limitations and open questions

Requires task-level feedback targets $\widetilde{Y}_j$ that can score *alternative* counterfactual outputs (such as corrected decisions or issue labels), so it does not apply directly to pure bandit feedback that only rates the served response. Counterfactual with/without re-runs add inference cost, and all experiments used a single backbone (`gpt-5.6-terra`). My read: the rule "never verify a prompt/skill edit on any task that inspired it, and keep monitoring it after merge" is simple, open-sourced, and immediately practical for any team doing continual agent prompt evolution.

### How to apply

If your production agent automatically edits its own rules, skills, or prompts from user corrections: (1) batch updates (e.g., daily or weekly) instead of mutating live per interaction; (2) tag every proposed rule with the task IDs that generated it and ban those IDs from its verification score; (3) shadow-run pending rules on the next 1–2 batches of incoming traffic against incoming corrections before merging; and (4) track post-merge win/loss deltas so any rule that drifts negative is automatically reverted along with downstream rules built on it. Smallest experiment: take 50 recent production tickets with ~15% noisy labels, run your prompt-evolution loop with in-batch selection vs. RoVeRSI's next-batch holdout verification, and compare accuracy on the final 50 clean tickets.

Assessment: Adopt now. Simple, open-sourced temporal verification and rollback discipline that prevents continual self-improving agents from memorizing noisy user feedback.

### Connections

Prior RSI frameworks (GEPA, ACE, RRSI, Meta-Harness, DREAM-RSI) optimize against fixed clean splits or reuse the proposing batch for selection. RoVeRSI is the first continual RSI workflow to enforce strict out-of-batch temporal verification plus dependency-aware post-merge rollback using only noisy production feedback.

**Connections:** Complements Idea 9 (NavRSI handles multi-objective offline search; RoVeRSI handles noisy online deployment streams) and pairs naturally with Idea 2 (treating agent configuration changes as versioned, replay-tested artifacts rather than unverified live mutations).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams](https://arxiv.org/abs/2612.25282) — Freezing the configuration per batch, verifying each proposed edit only on later noisy batches, and monitoring merged edits for rollback ranked first under noisy feedback on both continual streams and preserved 76.8% (RCA) and 89.5% (ServeLearnBench) of its clean-feedback gain, while GEPA lost 24.16 points on ServeLearnBench; ablating both temporal gates cost 5.48 and 6.18 points.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation alternative-to AG-20270101-03.
- 2026-12-25: +relation combines-with AG-20261225-04.
- 2026-12-24: +relation combines-with ENV-20261224-07.
- 2026-12-18: created from bulletin 2026-12-18 (#10).
