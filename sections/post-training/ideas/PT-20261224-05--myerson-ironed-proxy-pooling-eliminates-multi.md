---
id: PT-20261224-05
title: Myerson-ironed proxy pooling eliminates multi-peak Best-of-N oscillations optimally at every budget
tldr: Pooling proxy scores inside misaligned intervals, via Myerson ironing fitted on calibration data, removes multi-peak Best-of-N oscillations and maximizes expected true reward at every budget N.
section: post-training
also_in: [agents]
subtopic: reward-models
type: method
tags: [best-of-n, reward-hacking, test-time-compute, test-time-action-selection, uncertainty-calibration, verifier]
aliases: [Myerson ironing for Best-of-N, ironed proxy pooling, optimal proxy score pooling, tail alignment beta(q), Pool Adjacent Violators for Best-of-N]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.37479', title: Nonmonotone Scaling of Best-of-N under Reward Misalignment, role: origin}
related:
- {id: PT-20261224-09, rel: combines-with}
superseded_by: null
---

## Summary

Practitioners assume proxy misalignment in Best-of-N produces a single rise-then-fall hump, so they tune an early-stopping cap N*. The authors analyze V(N), expected true reward at the argmax of the proxy score, through a tail alignment function beta(q) whose sign changes bound the number of turning points in V(N). They document multi-turning-point curves on AlpacaFarm and WritingBench under single LLM judges and two-judge ensembles, including 17 AlpacaFarm prompts with at least two resolved turning points under Jev 1.13 and both rise-fall-rise and fall-rise-fall patterns (e.g. V(2) < V(1) < V(16)). Applying Myerson ironing to the calibrated expected-true-reward curve gives one optimal interval collection P*: scores inside each interval are pooled to a representative value and ties broken uniformly at random. The resulting pooled Best-of-N is nondecreasing in N and simultaneously maximizes expected true reward at every budget, among score-monotone selection rules, without knowing N in advance. For fall-rise-fall prompts the authors prove no budget-truncation rule can both stay monotone and beat uniform sampling. Use it when deploying Best-of-N reranking with an imperfect RM or judge: collect a calibration set scored by both proxy and gold evaluator, fit isotonic/Pool Adjacent Violators buckets, and pool scores inside decreasing intervals. The main caveats are that P* must be estimated from calibration data whose finite-sample noise can shift interval boundaries, and experiments use LLM judges on text benchmarks rather than learned neural RMs in RL loops.

## Detail

### Problem

Best-of-$N$ (sampling $N$ candidates and picking the highest-scoring one under a reward model or LLM judge) is the simplest and most widespread test-time scaling method. Practitioners usually assume that proxy misalignment causes a single unimodal hump (true reward rises, then falls due to reward hacking), so they tune an early-stopping cap $N^*$. If the Best-of-$N$ curve actually rises, falls, and rises even higher—or falls first and then rises—early stopping either leaves performance on the table or breaks monotonicity completely.

### Mechanism

In **Best-of-$N$** selection, $N$ independent outputs are drawn from a base policy and scored by an imperfect **proxy reward** $Y^{\text{proxy}}$, while we care about expected **true reward** $V(N) = \mathbb{E}[Y^{\text{true}} \mid \text{argmax}_{i \leq N} Y^{\text{proxy}}_i]$. **Myerson ironing** (from 1981 optimal auction theory) takes a non-monotone function on $[0, 1]$ and replaces decreasing regions with flat constant intervals (its greatest convex minorant's derivative), pooling scores inside those intervals so they are treated as tied.

The authors analyze $V(N)$ through the **tail alignment** function $\beta(q)$, which measures how expected true reward changes with the proxy reward quantile $q \in [0, 1]$:

1. **Turning-point bounds (Section 3):** The number of sign changes in tail alignment $\beta(q)$ upper-bounds the number of turning points (direction reversals) in $V(N)$, while sustained sign changes lower-bound the number of statistically significant turning points.
2. **Optimal pooling via Myerson ironing (Theorem 4.2):** Given a collection $\mathcal{P}$ of pairwise disjoint proxy-score intervals, **pooling** maps every score $y \in I \in \mathcal{P}$ to a single representative $r_I \in I$ and runs Best-of-$N$ on the pooled score $s_{\mathcal{P}}(Y^{\text{proxy}})$, breaking ties uniformly at random. Applying Myerson's ironing construction to the calibrated expected-true-reward curve yields a single optimal interval collection $\mathcal{P}^*$.

Because uniform tie-breaking over an ironed interval averages out local downward slopes where the proxy actively prefers worse responses, $\mathcal{P}^*$ yields a nondecreasing $V^{\mathcal{P}^*}(N)$ and **simultaneously maximizes expected true reward at every budget $N$** among all score-monotone selection rules—without ever needing to know $N$ in advance.

### Why it works

Standard Best-of-$N$ trusts every tiny ordering difference in the proxy score, even in score bands where the proxy is negatively correlated with true quality (for example, mid-high scores where verbose hallucinations outrank concise correct answers, before genuinely great answers dominate the extreme top tail). Budget truncation stops $N$ before reaching the upper tail, whereas Myerson pooling flattens only the misaligned score intervals into ties—so extra samples $N$ still let you climb into genuinely aligned higher quantiles without getting trapped in misaligned middle bands.

### Evidence

The authors validate multi-turning-point scaling empirically on AlpacaFarm and WritingBench using single LLM judges (Jev 1.13, Haiku 5.5, GPT-6 Luna) and two-judge ensembles (Section 5.2, Figures 6–7):

| Dataset & Proxy Judge | Prompts with $\geq 2$ Resolved Turning Points | Observed Patterns |
| --- | --- | --- |
| AlpacaFarm — Jev 1.13 (single) | **17** prompts | Both rise–fall–rise and fall–rise–fall (e.g., $V(2) < V(1) < V(16)$) |
| AlpacaFarm — Haiku 5.5 / GPT-6 Luna | **3** / **1** prompts | Rise–fall–rise |
| AlpacaFarm — 2-judge ensemble | **4** prompts | Rise–fall–rise (ensembling does not eliminate multi-peak oscillation) |
| WritingBench — Haiku 5.5 / GPT-6 Luna | **13** / **16** prompts | Rise–fall–rise |

Across instances with two resolved turning points, significance levels $\delta$ range from 0.00011 to 0.06136 on AlpacaFarm and 0.00247 to 0.10394 on WritingBench, with up to **five** resolved sign changes in tail alignment $\beta$. On fall–rise–fall prompts where $V(2) < V(1) < V(16)$, Proposition 4.6 proves no budget-truncation rule can both stay monotone and beat uniform sampling, whereas optimal pooling achieves monotonicity and dominance across all $N$.

### Limitations and open questions

The authors note that constructing $\mathcal{P}^*$ requires estimating the conditional expected true reward as a function of proxy quantile from calibration data, and finite-sample estimation noise can shift interval boundaries; additionally, experiments use LLM judges as proxies on text generation benchmarks rather than learned neural RMs in RL training loops. My read: the theorem is rock-solid and practically appealing because you only need a small labeled calibration set to fit isotonic/ironed buckets once per reward model, though how sensitive the learned pooling intervals are to prompt distribution shift remains to be tested.

### How to apply

When deploying Best-of-$N$ reranking with an imperfect RM or LLM judge:

1. Collect a calibration set of candidate responses scored by both your fast proxy judge and a higher-trust gold evaluator (human labels, stronger judge, or verifier).
2. Plot empirical expected true reward against proxy-score quantiles (or run isotonic regression / Pool Adjacent Violators, the discrete equivalent of Myerson ironing) to identify any score intervals where true reward dips.
3. Bucket proxy scores inside each decreasing interval into a single tied score and break ties uniformly at random during Best-of-$N$ selection.

**Smallest experiment:** On 200 calibration prompts with 16–32 sampled responses each from your current Best-of-$N$ pipeline, fit Pool Adjacent Violators to map raw proxy scores to ironed buckets, and compare true-reward curves for $N \in \{1, 2, 4, 8, 16, 32\}$ against raw Best-of-$N$ and early stopping using the authors' released code.

Assessment: Try in an experiment. Myerson-ironed score pooling is a clean, theoretically optimal drop-in post-processing step for any calibrated Best-of-N pipeline, with code released and low implementation effort.

### Connections

Prior reward-hacking theory focused on unimodal rise-then-fall curves and KL-regularized or early-stopped mitigations. This paper proves and empirically documents multi-turning-point Best-of-$N$ curves (including under judge ensembles) and imports Myerson ironing as a universally $N$-optimal proxy coarsening rule. Connections: complements Idea 1's finding that LLM judge magnitudes are noisy and unreliable—pooling proxy scores into calibrated tie buckets is a principled way to discard untrustworthy fine-grained score distinctions.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [Nonmonotone Scaling of Best-of-N under Reward Misalignment](https://arxiv.org/abs/2612.37479) — The paper bounds turning points of Best-of-N true-reward curves by sign changes in tail alignment, documents >=2 resolved turning points on up to 17 AlpacaFarm and 16 WritingBench prompts (significance levels 0.00011 to 0.10394, up to five sign changes), and proves Myerson-ironed proxy pooling is simultaneously optimal for expected true reward at every N.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation combines-with PT-20261224-09.
- 2026-12-24: created from bulletin 2026-12-24 (#5).
