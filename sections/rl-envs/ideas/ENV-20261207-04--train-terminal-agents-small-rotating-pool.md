---
id: ENV-20261207-04
title: Train terminal agents on a small rotating pool of tasks the model sometimes solves
tldr: Screen a task corpus for mixed-outcome tasks, train on a rotating 64-task pool with retirement rules, and match the large-corpus recipe at about a twentieth of the GPU cost.
section: rl-envs
also_in: []
subtopic: curricula-open-endedness
type: recipe
tags: [agent-rl, rlvr, cost-reduction, difficulty-labels, long-horizon-agents, coding-agents]
aliases: [TMin, ZPD task screen, active task set with retirement]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 2}
power: 70
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.04874', title: 'TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute', role: origin}
related:
- {id: PT-20261211-08, rel: alternative-to}
- {id: ENV-20261231-04, rel: combines-with}
- {id: ENV-20261231-08, rel: alternative-to}
superseded_by: null
---

## Summary

The open terminal-agent RL recipe (TMax) samples from 14.6k containerised environments and visits each at most once; this costs roughly 4 TB of images with cold-start latency, makes training reward swing with random batch difficulty, and leaves 32% of rollout groups dead (18% all-fail, 14% all-pass) with zero advantage. The authors instead run a one-off offline screen of the untrained model over the corpus and keep tasks it passes in 1 to 6 of 8 rollouts — about 70 GPU-hours, roughly $80, reusable across runs. Training then draws only from an active set of 64 environments, tracked with a recency-weighted pass rate and retired above an 85% pass rate, below 5% after two visits, or after 6 visits, with freed slots filled from the screened pool. Groups of 16 rollouts per task plus dead-group filtering to 8 useful groups per step keep the curve stable and interpretable. TMin-4B averages 47.6 across four benchmarks against 48.4 for TMax-4B and 38.6 for a matched single-visit run on random uncurated tasks, at about $335 against about $6,400 of GPU compute, with dead groups around 10% rather than 32%; at 27B it scores 68.4 against 69.0 using 8 rather than 64 H100s and 219 rather than 1,600 distinct environments. Use it when you train container-heavy agents with limited GPUs and disk, or when you need a readable training signal. The caveats: costs are estimates, step counts differ between arms, evaluation covers 63 of 89 TerminalBench 2.1 tasks, the accuracy parity is a one-point gap with no visible standard errors, and screening is per base model so each new model needs a new screen.

## Detail

### Problem

The open recipe for terminal-agent RL (TMax) samples from 14.6k containerised environments and visits each at most once. The authors list three costs. Images average about 276 MB, so the corpus is roughly 4 TB, and streaming them adds cold-start latency. Training reward swings with random batch difficulty, so you cannot tell whether the policy is improving without evaluating checkpoints. And 32% of rollout groups are "dead": every rollout in the group got the same reward (18% all-fail, 14% all-pass), so the advantage is zero and the rollouts teach nothing. That is a third of the compute.

### Mechanism

**Group-based RL and dead groups.** The policy samples several rollouts per task and learns from reward differences within the group. If all rollouts tie, there is no gradient.

**Zone of Proximal Development (ZPD).** Tasks of intermediate difficulty: the current model passes some but not all attempts.

**DPPO.** The policy objective the authors keep from the TMax recipe (Qi et al., 2026); the paper does not need it explained for this idea.

**Pass@1 (%).** Success rate of a single attempt, averaged over repeats.

1. **Offline ZPD screen.** Run the untrained model on the corpus and keep tasks it passes in 1 to 6 of 8 rollouts (about 70 GPU-hours, roughly \$80, reusable across runs).
2. **Active set.** Keep $K=64$ environments and draw batches only from them, revisiting each several times.
3. **Retirement.** Track a recency-weighted pass rate per environment. Retire a task above an 85% pass rate, below 5% after two visits, or after $V=6$ visits.
4. **Replacement.** Fill the freed slot with the next task from the screened pool.
5. **Other settings.** 16 rollouts per task instead of 32, dead-group filtering until each step has 8 useful groups, 65K context, up to 64 tool calls, full fine-tuning of Qwen3.5-4B, two GPUs training and two generating.

### Why it works

Only tasks with mixed outcomes produce gradient, and the screen plus retirement keep the active set's mean pass rate in the middle of the learnable band (Figure 2c). Revisiting tasks also makes the training curve interpretable. The authors suggest that the ZPD selection is why a group size of 16 stayed stable, though they do not test that explanation directly. My read: this is classic curriculum learning applied to container-heavy agent RL, where the operational savings (disk, cold starts) matter as much as the sample efficiency.

### Evidence

**Setup.** Qwen3.5-4B on four 48 GB RTX 6000 Ada GPUs; Qwen3.6-27B on 8 H100s. Baselines: released TMax checkpoints (TMax-4B at 500 steps, TMax-27B at 200 steps) and a matched Single-Visit run on random uncurated tasks. All evaluated in the same harness. Benchmarks: TerminalBench-Lite, 63 of 89 TerminalBench 2.1 tasks, AIME 24/25, SWE-bench Verified.

**Numbers (authors report).**
- Four-benchmark average: TMin-4B 47.6, TMax-4B 48.4, Single-Visit 38.6 (Table 1).
- Cost: about \$335 against about \$6,400 of GPU compute (nearly 20x lower).
- Dead groups: about 10% for TMin versus 32% for Single-Visit.
- 27B: TMin-27B 68.4 vs TMax-27B 69.0 with 8 against 64 H100s, roughly a third of the GPU cost, and 219 against 1,600 distinct environments.
- 200 steps surpasses TMax-4B on both TerminalBench suites at about a tenth of its compute; pool-size ablations (Appendix C) say a few hundred ZPD tasks suffice.

### Limitations and open questions

Costs are estimates (TMax runtimes inferred from checkpoint timestamps; 4B 100-step costs scaled from 200-step runs). The comparison uses different step counts (TMax-4B at 500 steps). Evaluation is on a subset of TerminalBench 2.1 (63 of 89 tasks) because of an IT policy. Screening is per base model, so each new model needs a new screen. Out-of-domain gains on AIME and SWE-bench are shown for two model sizes only.

My read: the headline "matches TMax" is within a one-point gap with standard errors that are not visible in my extracted text, so treat the cost reduction as clearer than the accuracy parity.

### How to apply

**When:** you run agent RL on containerised tasks with limited GPUs and disk.

**Steps:** screen with 8 rollouts per task and keep 1-6 passes; start with 64 active tasks; retire at >85% or <5% after two visits or 6 visits; log the dead-group rate; reuse the pool across runs.

**Pitfalls:** pools go stale when the model improves, so rescreen; very small pools can overfit.

**Smallest experiment:** run your current RL for 100 steps with and without the ZPD screen and compare dead-group rate and held-out pass rate.

Assessment: Adopt now. Cheap, simple, and the savings in dead rollouts and storage are measured directly; verify parity on your own tasks.

### Connections

Curricula that target intermediate difficulty are established (the paper cites Florensa et al., 2018; Jiang et al., 2021 and others). The contribution is a concrete small-pool recipe with retirement rules for containerised terminal tasks, and a cost comparison showing it reaches the large-corpus recipe's score.

**Connections.** Idea 3 uses TMin to run its reward-hacking study. Idea 1 is complementary: that trains robustness to degraded context, this selects tasks. Dead-group filtering is the same concern that motivates dynamic-sampling variants of GRPO.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://arxiv.org/abs/2612.04874) — Offline screening for tasks passed in 1-6 of 8 rollouts plus a 64-task active set with retirement rules gave TMin-4B 47.6 versus TMax-4B 48.4 and single-visit 38.6 on four benchmarks, cutting dead groups from 32% to about 10% at roughly $335 versus $6,400 of GPU compute.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to ENV-20261231-08.
- 2026-12-31: +relation combines-with ENV-20261231-04.
- 2026-12-11: +relation alternative-to PT-20261211-08.
- 2026-12-07: created from bulletin 2026-12-07 (#4).
