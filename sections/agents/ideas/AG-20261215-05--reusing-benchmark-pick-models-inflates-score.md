---
id: AG-20261215-05
title: Reusing a benchmark to pick models inflates its score at one bit per round
tldr: Keeping a candidate only when it beats the current model on one fixed benchmark raises that benchmark's score round after round while independent test accuracy stays flat.
section: agents
also_in: []
subtopic: agent-evaluation
type: finding
tags: [benchmark-quality, agent-evaluation, statistical-power, placebo-replay, self-improvement]
aliases: [validation-test gap, public-private gap, benchmark reuse overfitting, Ladder rule, Illusion of Progress]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.18423', title: 'Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark', role: origin}
related:
- {id: ENV-20261127-01, rel: alternative-to}
- {id: AG-20261211-06, rel: combines-with}
- {id: ENV-20261224-02, rel: has-variant}
superseded_by: null
---

## Summary

Model and agent development usually ends each round with a keep-if-better comparison on one fixed benchmark, which turns that benchmark into a validation set. The paper tracks the validation-test gap round by round: accuracy of the model selected after round k on the validation batch minus its accuracy on an independent test set. A Transformer trained on random labels rises from 48.93% to 64.26% on the reused benchmark after 256 rounds, while independent test accuracy ends at 49.85%, near chance. On BANKING77 over 32 rounds and 128 paired runs, reuse adds 6.58 points to the gap even when the candidate list is fixed in advance, and lowers test accuracy by 0.66 points (95% paired interval -1.01 to -0.30). A coding agent shown public test scores alongside validation widens the public-private gap by 2.60 to 8.51 points on four of five tasks. Remedies are fresh or rotating batches, never showing an agent the public test score, and a Ladder rule that accepts a change only when the mean paired gain exceeds one standard error of the paired differences. The caveats are small validation batches, classifier-level tasks in the agent experiment, and a fresh-batch fix that reduces the gap without reliably improving real test accuracy.

## Detail

### Problem

Agent development is a loop of change, run the benchmark, keep if better. Every team that does this makes the benchmark a validation set, whether or not it meant to. The paper quantifies how much that matters even when the benchmark only returns one bit per round ("did the candidate beat the current model?"), and when a coding agent writes the candidates.

The practical stake: leaderboard gains and internal regression suites can reflect selection on the suite itself, not capability.

### Mechanism

**Validation set vs test set.** A validation set is data you use to choose between models; a test set is data used once to estimate the final model's quality. Reusing validation data for many choices biases its score upward.

**Validation-test gap.** The paper's $G_k=\mathrm{Acc}(m_k,V_k)-\mathrm{Acc}(m_k,A)$: accuracy of the model selected after round $k$ on the validation batch $V_k$ minus its accuracy on an independent test set $A$. **Public-private gap:** the same, with public test scores (visible to the developer) against private ones.

**Ladder rule.** A procedure (from adaptive data analysis) that accepts a candidate and releases its score only when the mean paired gain exceeds one standard error of the paired per-example changes. **Paired runs:** searches that share the training set, starting model and test set, so differences come from the update rule or data schedule.

**Selection loop.** Train a candidate on the train set $T$, score it and the current model on a validation batch, keep the candidate only if it is strictly better, repeat. The test set $A$ is scored only after the loop. The proposer never sees test examples or scores.

**Schedules.** *Fixed*: the same batch (the benchmark $B$) every round. *Rotating*: cycle through a pool. *Fresh*: a new independent batch each round. For comparing schedules, all selected models are also scored on the common benchmark, giving the common-benchmark gap $G^B_k$.

**Experiments.**
1. A Transformer on random labels, where true accuracy is 50% so any benchmark gain is pure selection.
2. TF-IDF plus logistic regression on six BANKING77 intents, 12 validation examples per round, 32 rounds, 128 paired runs, with either a candidate list fixed in advance or adaptive edits to the current winner.
3. A coding agent (Qwen3.8-27B) that writes classifier code on five text tasks, 32 paired searches of 16 rounds, shown validation scores alone or validation plus public test scores.
4. Mitigations: the Ladder rule on a fixed 12-example batch; fresh synthetic batches written by Qwen2.5-3B-Instruct; interpolation checks and a human audit of generated labels.

### Why it works

A candidate that beats the current model on a small batch is partly better and partly lucky on those examples; keeping it keeps the luck. Repeated over rounds, the kept models accumulate fit to the batch's specific examples. With fresh batches the luck is drawn anew each round, so it averages out. The Ladder rule raises the bar so that only gains larger than the noise in the paired differences count.

The authors note that adaptivity is not required: with a candidate list fixed in advance, reuse still adds 6.58 points. How much adaptive proposals add is left uncertain.

### Evidence

**Random labels (Transformer, 64 paired runs).** Reused benchmark accuracy rises from 48.93% to 57.13% after eight rounds, 60.35% after 32 and 64.26% after 256, while independent test accuracy ends at 49.85%. With a new batch each round the search ends at 50.24% on the benchmark and 49.85% on test. Larger train sets and validation batches shrink the effect.

**BANKING77 (32 rounds, 128 paired runs).** With candidates chosen in advance, reuse adds 6.58 points to the gap and lowers test accuracy by 0.66 (95% paired interval -1.01 to -0.30). With adaptive proposals reuse adds 6.44; the difference between the two reuse effects is -0.14 (interval -1.49 to 1.21).

**Direct-fit reference (Transformer, 64 rounds).** Selecting on $B$ recovers 30.3% of the gain from training on the benchmark labels directly (8.11 of 26.76 points); fresh batches recover 8.5%. Reuse adds 5.83 points on $B$ (interval 4.65 to 7.01) and 0.08 on the test set (interval -0.83 to 0.99).

**Agent.** Showing Qwen3.8-27B the public test scores alongside validation widens the public-private gap by 2.60 to 8.51 points on four of five tasks. Fresh synthetic batches reduce the synthetic gap by 2.17-4.24 points on all five tasks after 16 rounds, but the interval for the change in real test accuracy includes zero on all five.

**Mitigation limits.** The Ladder rule on 12 examples reduces inflation and accepts fewer changes with little change in test accuracy; it requires at least two net corrections, and can hold the search at its start. Fresh batches improve real test accuracy on three of seven tasks with random changes.

### Limitations and open questions

The authors state that validation batches are small, the agent can use only a limited set of classifier operations, effects depend on test-set size, some test samples are shared across experiments, generated labels are imperfect (in the BANKING77 audit even the most varied panel supplied messages that neither annotator assigned to the prompted intent), and the Ladder rule can keep a search at its starting point.

My read: the agent here edits TF-IDF/linear classifiers on 5-6 small text tasks; whether frontier coding agents on SWE benchmarks inflate similarly is untested. The fix that works best on the generator's own test set does not reliably improve real test accuracy (all five agent intervals include zero), so "use fresh synthetic data" is a gap reducer, not a capability booster.

### How to apply

**When:** you iterate on prompts, scaffolds or models against one internal benchmark, or an agent edits its own code against a score.

**Steps:**
1. Split off a final test set you never use for selection; draw it after the model is chosen if you can sample new labelled examples.
2. For selection, use fresh or rotated batches, not one frozen suite, and report the validation-test gap.
3. Do not show an autonomous agent the public test score together with the validation score.
4. When data is small and fixed, accept updates only when the paired gain exceeds its standard error (Ladder-style).

**Smallest experiment:** replicate the random-label control on your own task: shuffle labels, run your usual keep-if-better loop for 8-32 rounds, and watch whether the benchmark score climbs while a fresh sample stays at chance. Cost: minutes of compute.

**Pitfall:** the more rounds and the smaller the batch, the larger the inflation.

Assessment: Adopt now. The control experiment is cheap, the bias is real in every setting tested, and the remedies cost only discipline in how you split data.

### Connections

This is a measurement paper. The closest prior work is the adaptive-data-analysis literature on holdout reuse, including the Ladder mechanism the authors adopt; the selection bias itself is well known. What they add is round-by-round tracking against an independent test set, a random-label control that isolates selection, the finding that planned (non-adaptive) submissions already inflate scores, and the same effect in an LLM code-writing loop with public test scores.

Connections: relates to idea 1 (a local success signal read as global success) and idea 6 (verified progress as a reward), since both rely on a score that must be checked on data the optimizer did not touch. It is an alternative to static-benchmark gating for the loops in ideas 2 and 7.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark](https://arxiv.org/abs/2612.18423) — On random labels, reusing a fixed validation batch lifted its accuracy from 48.93% to 64.26% over 256 keep-if-better rounds while independent test accuracy ended at 49.85%; on BANKING77 reuse added 6.58 points (and cut test accuracy by 0.66, 95% interval -1.01 to -0.30), and an agent shown public test scores widened the public-private gap by 2.60-8.51 points on four of five tasks.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation has-variant ENV-20261224-02.
- 2026-12-15: created from bulletin 2026-12-15 (#5).
