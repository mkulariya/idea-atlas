---
id: PT-20261204-09
title: Credit for the current action can come from past rollouts via a gradient kernel.
tldr: CRISP adds step-level credit to GRPO advantages for text agents by matching each turn to retrieved past turns and weighting them by a gradient-kernel similarity, centred on retrieved success rates.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [credit-assignment, agent-rl, process-reward, reward-shaping, rlvr, replay]
aliases: [CRISP, credit from past decisions, gradient-kernel credit]
status: emerging
scores: {actionability: 3, evidence: 4, generality: 3, leverage: 3, novelty: 4, surprise: 3}
power: 69
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.03272', title: 'Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions', role: origin}
related:
- {id: PT-20261125-08, rel: alternative-to}
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261126-05, rel: alternative-to}
- {id: PT-20261207-01, rel: combines-with}
- {id: PT-20261217-05, rel: alternative-to}
superseded_by: null
---

## Summary

In multi-turn agent RL an outcome reward says whether an episode worked but not which turn mattered, and step-level methods that compare actions taken from the same state inside the current rollout group often find only one distinct action at a state; sampling extra continuations from intermediate states is expensive. CRISP reuses turns already logged in earlier training iterations: a summarization model extracts a decision question and decision conditions, comparable past turns are retrieved with their action and binary episode outcome, and each current turn is compared with them through an action kernel, the cosine between TensorSketch sketches of the output-head gradients of the two actions. Retrieved records are down-weighted by how far their action-token log-probabilities have drifted since collection, and the signed credit is the drift-weighted covariance of the positive kernel with the centred outcome, so it is zero when all retrieved outcomes are equal and needs at least two records. Credit is computed only for the top 20% of turns by mean token entropy, normalized over the batch and added to every token of the response, then optimized with GRPO's clipped objective. The authors report the best WebShop score and success at both scales (77.07% success for Qwen3-4B, 83.53% for 8B), 91.90% overall on ALFWorld with the 8B policy, and the highest seven-benchmark search-QA average at 46.2; entropy-based turn selection beats random selection at the same 20% budget by 1.54 percentage points of success. The gains over the current-batch reference variant are 0.85 score points and 2.54 success points on one model, and only 5.51-7.23% of turns receive nonzero historical credit, which the authors' own read treats as closer to a variance-reduction trick than a new credit paradigm.

## Detail

### Problem

In multi-turn agent RL (WebShop, ALFWorld, search agents), outcome rewards say whether a whole episode worked, not which turn mattered. Step-level methods such as GiGPO compare returns of different actions taken from the same state *inside the current rollout group*. But a group of eight or so rollouts often shows only one distinct action at a state, leaving nothing to compare against, and sampling extra continuations from intermediate states is expensive. Past rollouts already sit in the training log. The paper asks how to reuse them without being misled when the past context or action differs from the current one.

### Mechanism

**GRPO.** Group Relative Policy Optimization: sample a group of rollouts per task and use each rollout's reward standardized within the group as its advantage (no learned value function).

**Credit assignment.** Deciding which turns of a trajectory deserve credit or blame for the outcome.

**Advantage.** How much better a response is than the baseline expectation; positive advantage raises the probability of the response.

**Instance-based learning theory (IBLT).** A cognitive account in which people judge a new choice by recalling actions taken in similar situations and what resulted.

**TensorSketch.** A randomized method for compact approximations of outer-product structures, used to avoid forming large gradient matrices.

For each current turn $i$ in a rollout batch (only the top 20% by mean token entropy get credit, to limit cost):

1. **Retrieve.** A summarization model extracts a *decision question* (what needs resolving, e.g. which product size) and *decision conditions* (known facts and constraints). Past turns from earlier iterations with similar question and conditions are retrieved with their action and episode outcome $Y_j\in\{0,1\}$.
2. **Action kernel.** Under the current policy, compare the gradient directions of the current action $A_i$ and each past action $A_j$ with respect to the output head $U$. With $G_k=\nabla_U L_k$, where $L_k$ is the sum of log-probabilities of action tokens, a small step favoring action $j$ changes the log-probability of action $i$ by about $\eta\langle G_i,G_j\rangle_F$. The kernel is the cosine $K_{ij}=\cos(\mathrm{TS}(G_i),\mathrm{TS}(G_j))$ using TensorSketch (TS).
3. **Drift weight.** Weight records whose action-token log-probabilities have moved since collection: $d_j=\frac1{|A_j|}\sum_u(\ell^{s}_{j,u}-\ell^{\mathrm{src}}_{j,u})^2$ gives $\omega_j$ (larger drift, smaller weight).
4. **Signed credit.** With $\bar Y_i$ the drift-weighted success rate of retrieved records and $K^+=\max(K,0)$: $C_i=\mathrm{mean}_j[\omega_jK^+_{ij}(Y_j-\bar Y_i)]$. This equals $\bar\omega_i\,\mathrm{Cov}_\omega(K^+_{ij},Y_j)$, so it is positive when the current action aligns more with successes than failures, and zero when all retrieved outcomes are equal. At least two records are needed.
5. **Update.** Normalize $\Delta_i=C_i/\max_j|C_j|$ over the batch and add it to every token of the response: $A^{\mathrm{final}}_{i\ell}=A^{\mathrm{base}}_i+\Delta_i$. Optimize with GRPO's clipped objective.

### Why it works

The authors' account: success rate alone is not credit, since a retrieved context with a 90% success rate says little about whether *this* action is good. Centering outcomes by the retrieved set's success rate and weighting by action compatibility turns the credit into a covariance between "my action looks like this past action" and "that past episode succeeded". The same history can then push different current actions in opposite directions. The gradient-inner-product kernel is a first-order estimate of how reinforcing one action changes the likelihood of the other.

My read: this is a kernel-regression baseline built from the model's own gradients. On WebShop most credited turns have zero group advantage, which is where GRPO has no signal.

### Evidence

**Setup.** Qwen3-4B and 8B on WebShop (score 0-100 and success), Qwen3-8B on ALFWorld after task SFT, Qwen2.5-7B-Instruct on search QA (trained on NQ and HotpotQA; seven benchmarks). Baselines: GRPO, GiGPO, ECPO and SkillRL.

**Main results (Tables 1, 2).** The authors report the best WebShop score and success at both scales, success of 77.07% (4B) and 83.53% (8B); ALFWorld 91.90% overall with the 8B policy (highest on Look, joint-best on Clean and Heat); and the highest search-QA average, 46.2 across seven benchmarks. The paper's text does not give the GRPO baseline numbers on WebShop; the table is not readable in the text I have.

**Reference pool (Table 4, WebShop, Qwen3-4B).** Current group: task score 83.19, success 72.20%. Current batch: 85.24 and 74.53%. Past rollouts: 86.09 and 77.07%. Entropy-based turn selection beats random at the same 20% budget by 1.54 percentage points of success.

**Coverage.** Only 5.51-7.23% of all turns receive nonzero historical credit. On WebShop, turns with zero GRPO base advantage make up 70.5% of credited turns. On ALFWorld 8B, navigation and inspection are 68.23% of turns but 87.58% of credited turns.

**Diagnostics.** Direction of kernel-predicted likelihood changes agrees with first-order changes 66.12-84.62% of the time on WebShop and 65.21-73.82% on ALFWorld (balanced agreement, 50% is chance). Across 12,176 continuation rollouts, higher-credit responses had higher continuation success at all four checkpoints in both environments, by 2.1-5.8 points (WebShop) and 0.4-5.7 points (ALFWorld). Credit distinguished the two responses in 87 of 389 valid comparisons on WebShop (22.4%) and 286 of 373 on ALFWorld (76.7%).

### Limitations and open questions

**Stated by the authors:** historical credit needs comparable past turns with contrasting outcomes (zero otherwise); the kernel is a local output-head approximation, while updates change the whole model; summarizing contexts, retrieving and comparing actions adds compute during training.

**Threats I see:** gains over the current-batch variant are 0.85 score points and 2.54 percentage points of success on one model; the main-table gaps over the strongest baselines are not readable in the text I have; the ALFWorld/WebShop credit-separation analysis covers 8-10 tasks per checkpoint on WebShop and 16 on ALFWorld; the context summary comes from an LLM and adds a failure source.

My read: the effect is real but small and applies to a minority (5-7%) of turns, so it is closer to a variance-reduction trick than a new credit paradigm.

### How to apply

**When:** you train multi-turn agents with GRPO-style RL and see many turns with zero group advantage.

**Steps:**

1. Log, per turn, the summarized decision question and conditions, the action, the token log-probabilities at collection time, and the episode outcome.
2. After each update, store records of the top-entropy 20% of turns.
3. For current high-entropy turns, retrieve at least two comparable records and compute kernel, drift weights and signed credit.
4. Add the batch-normalized credit to the base advantage.

**Pitfalls:** all-same-outcome retrievals give zero credit; stale records need drift down-weighting; summarization adds cost.

**Smallest experiment:** add historical credit to your existing GRPO run on one environment, compare success at equal rollouts, and report the fraction of turns that receive credit.

Assessment: Watch. Plausible and well diagnosed, but the gain is small, affects few turns, and adds retrieval and summarization cost.

### Connections

Closest prior work: GiGPO (step credit from same-state comparisons within the group), ECPO (calibrating noisy local comparisons), T2SPO and SPA-RL (progress or contribution estimated from past trajectories), SkillRL and SLEA-RL (retrieved strategies and warnings guiding rollouts). Different here: past turns are used as *comparison evidence for credit*, matched by decision question and conditions, and related to the current action through a gradient kernel, not through text similarity.

**Connections.** An alternative to idea 2 (GPL) at the objective level: GPL changes *what each step is scored against* for screen agents, CRISP supplies *credit* for text agents. It combines with GiGPO-style group comparisons.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions](https://arxiv.org/abs/2612.03272) — CRISP retrieves past turns with similar decision question and conditions and adds a signed gradient-kernel credit to GRPO advantages, reaching WebShop success of 77.07% (Qwen3-4B) and 83.53% (Qwen3-8B), 91.90% on ALFWorld, and a 46.2 seven-benchmark search-QA average, with nonzero credit on only 5.51-7.23% of turns.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: +relation alternative-to PT-20261217-05.
- 2026-12-07: +relation combines-with PT-20261207-01.
- 2026-12-04: created from bulletin 2026-12-04 (#9).
