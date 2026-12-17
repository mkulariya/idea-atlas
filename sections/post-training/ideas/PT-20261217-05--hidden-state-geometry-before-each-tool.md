---
id: PT-20261217-05
title: Hidden-state geometry before each tool call can reweight turn advantages without step labels
tldr: GEMTA scales each turn's GRPO advantage by a factor from the local dimension and spread of hidden states before the tool call, keeping the outcome's sign.
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: method
tags: [credit-assignment, agent-rl, rlvr, reward-shaping, process-reward, training-free]
aliases: [GEMTA, geometry-guided agentic RL, hidden-state geometry turn credit, geometry-modulated turn advantage]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-17'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.24136', title: Reasoning Geometry Guides Agentic Reinforcement Learning, role: origin}
related:
- {id: PT-20261204-09, rel: alternative-to}
- {id: PT-20261217-04, rel: alternative-to}
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261125-08, rel: alternative-to}
superseded_by: null
---

## Summary

Multi-turn tool-use agents trained with outcome-only GRPO give every turn of a trajectory the same advantage, so a failed run that retrieved the right record but edited the wrong field cannot tell which turn deserves the blame. GEMTA adds a label-free turn-level modulation computed from the hidden states of the reasoning tokens before each tool call: the local intrinsic dimension D is estimated with the TLE estimator over k nearest neighbours and the information volume V as a log-determinant of the centred state cloud, giving H = V exp(-kappa D), which is calibrated against a batch-0 median and mapped by tanh to a factor in [-1, 1]. The turn's advantage becomes A + lambda |A| phi with lambda = 0.1 after a warm-up, so the sign of the trajectory advantage always comes from the verifiable outcome. With Qwen3.5-4B and a MiniCPM model across six agent benchmarks, GEMTA beat both the base policy and outcome-only GRPO in all 12 comparisons, largest gain 12.52 to 22.76 on AgentDiff with MiniCPM, and +4.80 and +3.40 on AppWorld. Output tokens fell 16.35-40.3% on several benchmarks with no length penalty, and matching each reading to its own turn beat averaging by 0.53-2.59 points and shuffling by 0.11-3.43 points. Reach for it when you already run GRPO on multi-turn tool use and want a label-free turn-level tweak that cannot flip the sign of an update. The main caveat is that no run-level variance is reported and the margins over shuffling can be tiny, so the verdict is to watch for replication and to run the shuffled-reading control with several seeds first.

## Detail

### Problem

Multi-turn tool-use agents are usually trained with a trajectory-level reward: every turn of a successful run is reinforced equally and every turn of a failed run is penalised equally. An agent that retrieved the right record but edited the wrong field gets a uniform penalty, so the update cannot tell which turn deserves the blame. Human step labels fix this but are costly and do not transfer across tasks.

GEMTA asks whether a label-free signal already inside the model can distribute credit across turns while leaving the sign of the update to the verifiable outcome. The reported effect is modest in size per turn, but it was tested across two models and six agent benchmarks.

### Mechanism

**Group-relative advantage (GRPO):** sample $G$ trajectories for a task, score them with a return $R_g$, and use $A_g = (R_g - \mu_R)/(\sigma_R + 10^{-6})$ as the advantage of every token in trajectory $g$.

**Hidden states:** the final-layer vector the model computes at each token position. A reasoning segment of $T$ tokens gives a cloud of $T$ points in $\mathbb{R}^d$.

**Local intrinsic dimension:** how many directions a small neighbourhood of points really spans; estimated here with the TLE estimator on the $k$ nearest neighbours of each token.

**Information volume:** a log-determinant measure of how widely the point cloud spreads.

For each batch, sample $G = 8$ trajectories per task and compute the GRPO advantage $A_g$. Then, per turn $t$ that has a tool action:

1. **Collect the segment.** Take the hidden states (after final layer norm) of the reasoning tokens between the opening reasoning marker and the tool call, requiring $T \ge 8$. Centre them: $z_i = x_i - \bar x$.
2. **Dimension.** For each token, find its $k = \min(20, T-1)$ nearest neighbours and compute the TLE local dimension $\hat d_i$; average to $D_{g,t}$.
3. **Volume.** $V_{g,t} = \tfrac12 \log\det(I + \tfrac{d}{T} Z^\top Z)$.
4. **Score.** $H_{g,t} = V_{g,t} \exp(-\kappa D_{g,t})$ with $\kappa = 0.1$: more spread is good, more dimension is penalised.
5. **Calibrate.** On the first batch, freeze $H_0$ as the median of all valid scores. Set $\phi_{g,t} = \tanh\big((\log H_{g,t} - \log H_0)/2\big) \in [-1, 1]$.
6. **Adjust the advantage.** $\tilde A_{g,t} = A_g + \lambda_b |A_g| \phi_{g,t}$, with $\lambda_b = 0.10 \min(1, b/30)$ for batch $b$. The adjustment is at most $0.1|A_g|$, so the sign of the trajectory advantage is preserved. Invalid segments keep $A_g$.
7. **Update** with a clipped policy-ratio loss and KL penalty, no length penalty; two AdamW updates per batch.

Example from the paper: with $\lambda = 0.1$ and $\phi = 0.6$, an advantage of +1 becomes +1.06 and -1 becomes -0.94.

### Why it works

The authors do not give a causal account; they show what the adjustment does to the gradient. Writing a trajectory's adjustment as a shared mean plus deviations, matched assignment keeps the same total advantage as averaging but redistributes it between turns, and the gradient difference is proportional to the covariance between turn readings and turn gradients. The sign convention matters: on a below-average attempt, a high geometric reading softens the penalty; multiplicative scaling would instead raise it.

My read: the geometric score may act as a proxy for something simpler, such as reasoning length, entropy or token likelihood, and the paper concedes these could explain part of it. The plausible mechanism is a mild reweighting that favours turns whose reasoning is more "committed", but the evidence shows association with score gains, not that the signal ranks good versus bad actions at the same state.

### Evidence

**Setup.** Qwen3.5-4B and a MiniCPM model, trained with outcome-only GRPO, GEMTA, and four other published methods (GACA, AgentOPSD, IAPO, ARPO); six benchmarks (AppWorld, DataAgentBench, MCPMark, AgentDiff, WorkBench, AutomationBench).

**Main result (Figure 2).** GEMTA beat both the base policy and outcome-only GRPO in all 12 model-benchmark comparisons; GRPO was below the base policy in 4 of 12. Largest gain over GRPO: AgentDiff with MiniCPM, 12.52 to 22.76 (+10.24 points). On AppWorld, gains were +4.80 (Qwen3.5-4B) and +3.40 (MiniCPM); on DataAgentBench +0.97 and +0.32. With Qwen3.5-4B, GEMTA ranked first on four of six benchmarks (GACA first on DataAgentBench, ARPO on MCPMark); with MiniCPM it ranked first on all six.

**Length.** Output tokens fell relative to base by 16.35% on AgentDiff, 19.51% on WorkBench and 22.71% on AutomationBench, and by 40.3% on AppWorld; counting inputs, the AppWorld saving was only 1.90%. There was no explicit length penalty.

**Controls (Qwen3.5-4B).** Matching each reading to its own turn beat averaging by 0.53-2.59 points and shuffling by 0.11-3.43 points; the averaged control still beat GRPO by 0.44-2.40 points. Against multiplicative scaling, GEMTA's margin ranged from 0.91 (DataAgentBench) to 4.76 points (MCPMark: GRPO 13.33, multiplicative 12.78, GEMTA 17.54).

**Sensitivity.** Doubling $\lambda$ to 0.20 dropped WorkBench to 59.42, below GRPO's 61.59. Setting $\kappa$ from 0 to 0.10 raised the scores by 5.08 and 3.47 points on the two validation benchmarks. Both models improved on 16 of 21 task subsets; on MCPMark filesystem tasks Qwen3.5-4B fell by 26.67 points.

### Limitations and open questions

The authors say the twelve comparisons share models and benchmarks and are not independent replicates; tables give no run-level variation, so small margins (such as 0.11 over shuffling on DataAgentBench) warrant caution; assignment and update ablations use only Qwen3.5-4B; shorter outputs could mean fewer calls or less reasoning per call; computational cost (replay and geometry estimation) was not timed. Whether a higher reading predicts a better action from the same history is left open.

My read: the effect sizes are small relative to unknown seed variance, and reproduction needs access to hidden states plus a $k$-NN dimension estimate per token, which is real extra compute at long segments.

### How to apply

**When to reach for it:** you already run GRPO on multi-turn tool use and want a label-free turn-level tweak.

1. Capture hidden states of the reasoning tokens before each tool call.
2. Compute $D$, $V$ and $H$ as above; freeze $H_0$ at the batch-0 median.
3. Apply $\tilde A = A + \lambda |A| \phi$ with $\lambda = 0.1$ and $\kappa = 0.1$ after a short warm-up.
4. Track success, output length and per-turn adjustment histograms.

**Pitfalls:** $\lambda$ twice as large hurt one benchmark; segments shorter than 8 tokens must be skipped; do not confuse shorter outputs with fewer tool calls.

**Smallest experiment:** replicate the shuffled-reading control. If shuffled readings do as well as matched ones on your task, the geometry is not carrying turn-specific information. Run it with several seeds.

Assessment: Watch. Consistent across 12 comparisons but small margins, no seed variance and a plausible length confound, so wait for replication.

### Connections

Named prior work: GRPO, VinePPO and ProVer (value estimates from continuations), GiGPO (compares actions from recurrent states), entropy- and self-distillation-based credit, and ProcessLID, which uses local intrinsic dimension to assess reasoning steps. GEMTA combines local dimension with spread across a single reasoning segment, computes it before the tool responds, and lets it modulate only the magnitude of an advantage whose sign still comes from the outcome.

**Connections:** Alternative to idea 4, which obtains credit from resampled continuations rather than a model-internal signal. Idea 3 is the relevant warning: self-derived signals often fail to track a Monte Carlo advantage, and GEMTA has not been tested that way.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [Reasoning Geometry Guides Agentic Reinforcement Learning](https://arxiv.org/abs/2612.24136) — GEMTA modulates each turn's GRPO advantage by a hidden-state geometry factor (local intrinsic dimension and log-det volume of the reasoning segment before a tool call), beating base policy and outcome-only GRPO in all 12 model-benchmark comparisons across two models and six agent benchmarks, with the largest gain 12.52 to 22.76 on AgentDiff with MiniCPM and +4.80 / +3.40 on AppWorld, while shuffled-reading controls trail by as little as 0.11 points.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: created from bulletin 2026-12-17 (#5).
