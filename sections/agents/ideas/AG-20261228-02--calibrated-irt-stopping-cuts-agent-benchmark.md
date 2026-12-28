---
id: AG-20261228-02
title: Calibrated IRT stopping cuts agent benchmark executions by up to 80%
tldr: Fitting a regularized 2PL IRT model to past agents, then selecting tasks by Fisher information and stopping on a replay-calibrated error bound, reaches a 4-point tolerance with ~20% of SWE-bench tasks.
section: agents
also_in: []
subtopic: agent-evaluation
type: method
tags: [agent-evaluation, benchmark-quality, statistical-power, cost-reduction, uncertainty-calibration, difficulty-labels, distribution-shift]
aliases: [Titrate, Titrate stopping rule, replay-calibrated IRT stopping, 2PL IRT adaptive task selection, Fisher-information task selection]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 5, generality: 4, actionability: 4, surprise: 3}
power: 83
evidence: A
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.40453', title: 'Titrate: Evaluating LLM agents with fewer executions', role: origin}
related:
- {id: ENV-20261224-02, rel: combines-with}
superseded_by: null
---

## Summary

Full agent benchmark passes over suites like SWE-bench Verified or multi-attempt Terminal-Bench burn thousands of sandbox runs per checkpoint, while fixed-size subsampling ignores benchmark size and accuracy needs. Titrate fits regularized 2PL IRT task parameters (discrimination confined to [0.4, 2.5] with an L2 penalty) on historical agent-by-task outcome matrices, then selects tasks sequentially by Fisher information at the test agent's current ability estimate and imputes unexecuted tasks from the model to estimate the full score. Because the 2PL posterior understates error, it replays sequential testing on held-out historical splits into 10 bins of an error-inflation factor and stops at the first K<=min(N,200) where the inflated predicted MAE falls below an explicit tolerance epsilon. On SWE-bench Verified and Lite the default rule used about 20% of tasks at 91-97% coverage (epsilon = 4 pp, target 95%) against tinyBenchmarks, Fluid, Atlas, PTA-IRT, CTT and random subsets. Under temporal shift the default rule used 61 of 500 tasks at 85% coverage while a randomized, inverse-propensity-corrected variant used 129 tasks at ~95%, and with zero historical agents the randomized variant still hit 95-96% coverage with 250 and 184 tasks. Use it for repeated inner-loop screening of a benchmark with >=200 tasks and >=20 historical agent records, switching to the randomized variant whenever the test agent has a new backbone or scaffold. Caveats: savings shrink below 100 tasks, repeat-attempt allocation gave no gain over one uniform pass on Terminal-Bench 2.1 and 4.0, and the selected boundary tasks are more expensive per task (18% of tasks were 22% of the API bill).

## Detail

### Problem

Evaluating an LLM agent on a 500-task suite like SWE-bench Verified or a multi-attempt suite like Terminal-Bench burns thousands of sandbox runs and dollars per checkpoint. Yet fixed-size subsampling (say, always running 50 tasks) ignores benchmark size and accuracy needs: missing 20 tasks on SWE-bench Verified is a 4-point error, whereas missing just 2 tasks on CORE-bench Hard already exceeds 4 points. Teams either over-spend on full passes or rely on uncalibrated subsets whose error bars silently break on newer frontier agents.

### Mechanism

**Two-Parameter Logistic Item Response Theory (2PL IRT)** models the probability that agent $i$ with latent ability $\theta_i$ solves task $j$ as a logistic function of task difficulty $b_j$ and discrimination $a_j$, $p_j(\theta_i) = \sigma(a_j(\theta_i - b_j))$.

**Fisher information $I_j(\theta)$** measures how sharply task $j$'s outcome narrows uncertainty about an agent's ability $\theta$; in 2PL IRT it scales with $a_j^2 p_j(\theta)(1 - p_j(\theta))$.

**Coverage** at tolerance $\varepsilon$ is the fraction of evaluated agents whose estimated benchmark score $\hat{s}_i$ lands within $|\hat{s}_i - s_i| \le \varepsilon$ of their true full-benchmark score $s_i$.

Titrate separates **historical agents** (with full task-by-agent outcome matrices) from the **test agent** being evaluated one task at a time:

1. **Fit regularized task parameters** on historical agents, confining discrimination $a_j \in [0.4, 2.5]$ with an $L_2$ penalty $\lambda \sum_j (a_j - 1)^2$ tuned on a validation split so small historical pools do not overfit accidental task separation.
2. **Select tasks sequentially** by updating the posterior of $\theta_i$ after each outcome $Y_{ij1} \in \{0,1\}$, picking the unused task maximizing $I_j(\hat{\theta}_i)$, and estimating the full score over $N$ tasks as:
$$\hat{s}_i = \frac{1}{N} \left( \sum_{j \in Q_i} Y_{ij1} + \sum_{j \notin Q_i} p_j(\hat{\theta}_i) \right).$$
Here $Q_i$ is the set of tasks already executed for agent $i$, and the second sum imputes remaining tasks from the 2PL model.
3. **Stop via a replay-calibrated error bound**: compute raw predicted MAE $u_i(K) = \sqrt{2/\pi}\,\mathrm{SD}_{\mathrm{post}}(\hat{s}_i)$ after $K$ tasks. Because 2PL assumes known task parameters and understates error, Titrate replays sequential testing on held-out historical splits, sorts $(u, e = |\hat{s}_i - s_i|)$ pairs into 10 bins, and takes the $(1-\alpha)$-quantile of $e/u$ in each bin as inflation factor $c_{1-\alpha}(u)$ (default $\alpha=0.05$). Stop at the first $K \le \min(N, 200)$ satisfying:
$$c_{1-\alpha}\big(u_i(K)\big)\, u_i(K) \le \varepsilon,$$
and subtract the mean signed replay error from $\hat{s}_i$.
4. **Handle shift and repeat attempts**: when test agents differ from historical ones, a **randomized variant** samples unused tasks with positive probabilities biased toward uncertainty and applies inverse-propensity error correction. A **conformal variant** swaps the 10 bin factors for a single conformal-risk-control factor $c$. For benchmarks with $T_{ij} > 1$ attempts per task, Titrate runs one full pass and allocates extra attempts using an agent-task random effect $\delta_{ij}$.

### Why it works

Adaptive Fisher-information selection spends executions near the agent's ability boundary rather than on trivial or impossible tasks, while explicit replay calibration turns overconfident Bayesian posterior intervals into empirically valid point-tolerance stopping rules. Under distribution shift (e.g., a new scaffold or much stronger model), deterministic IRT selection can over-rely on stale task parameters; adding non-zero sampling probabilities and inverse-propensity correction lets the test agent's own residuals self-correct the bias.

### Evidence

The authors evaluate Titrate on public leaderboard matrices spanning SWE-bench Verified (500 tasks), SWE-bench Lite (300), CORE-bench Hard, $\tau$-bench airline, Terminal-Bench 2.0/2.1/4.0, and Toolathlon against tinyBenchmarks, Fluid, Atlas, PTA-IRT, CTT, and random subsets (2,000 bootstrap resamples).

| Setting ($\varepsilon = 4$ pp, target 95% coverage) | Mean Tasks / Runs Used | Coverage Achieved | Location |
| --- | --- | --- | --- |
| Default rule on SWE-bench Verified & Lite | ~20% of tasks | 91–97% | Sec. 5.1, Table 2 |
| Default rule on Toolathlon / small benches | 45% / 67–82% | 91–97% | Sec. 5.1, Table 2 |
| Shift (later Verified submissions): Default vs Randomized | 61 vs 129 tasks (of 500) | 85% vs **~95%** | Sec. 5.4, Table 8 |
| Zero historical agents (Verified / Lite, Randomized) | 250 / 184 tasks | **95% / 96%** | Sec. 5.4, App. D.5 |
| Repeat-attempt allocation (TB 2.0, Toolathlon) | ~20% fewer runs | Matched MAE | Sec. 7, Table 5 |

The authors also report honestly where Titrate does not pay off: on benchmarks with fewer than 100 tasks (where one task equals $>1$ point), savings shrink sharply; on Terminal-Bench 2.1 and 4.0 (only 16 and 13 historical agents), repeat-attempt allocation was unreliable and no better than one uniform pass at matched run cost.

### Limitations and open questions

A 'run' is not uniform in dollar or wall-clock cost: across 35 SWE-bench Verified submissions on a common scaffold, the 18% of tasks selected by Titrate accounted for 22% of the API bill because informative boundary tasks take longer to solve. Benchmarks under 100 tasks leave little room for early stopping, and the authors note there is no general formula for the minimum number of historical agents needed for calibration. My read: treat the default rule as an inner-loop dev screen and switch to the randomized variant whenever you evaluate a genuinely new model family or agent scaffold.

### How to apply

Use Titrate whenever you run repeated evaluations on a benchmark with $\ge 200$ tasks and have $\ge 20$ historical agent-by-task pass/fail records (or use the randomized variant cold-start).

1. Clone `github.com/JundaHe/titrate-replication` and fit regularized 2PL parameters ($a_j \in [0.4, 2.5]$) on your historical matrix.
2. Pick an explicit tolerance $\varepsilon$ (e.g., 4 percentage points for dev screening, 2 points for release candidates) and $\alpha = 0.05$.
3. Use the **randomized variant** if your new agent introduces a new backbone or tool scaffold, as the default rule drops to 82–88% coverage under shift.

**Smallest experiment:** Take your team's existing eval logs (agent $\times$ task pass/fail matrix), hold out the 5 most recent checkpoints, and replay Titrate's default and randomized rules at $\varepsilon = 3$–$4$ pp to measure actual run savings and coverage before deploying it live.

Assessment: Adopt now. Grade-A empirical rigor, open replication code, honest failure boundaries, and immediate 5x eval-cost savings on large agent suites.

### Connections

Prior efficient-evaluation suites (tinyBenchmarks, Fluid, Atlas, PTA-IRT) fix a subset budget or rely on uncalibrated IRT stopping rules that under-cover when new agents shift away from historical leaderboards. Titrate introduces tolerance-driven stopping calibrated by historical replay, adds an importance-weighted randomized fallback that recovers 95% coverage under temporal and top-quartile shift, and extends the same task model to repeat-attempt allocation.

**Connections:** Directly complements **#9 (RSI-Galaxy)** and **#7 (TraceCraft)** by cutting the evaluation cost of inner-loop checkpoint screening, and pairs with **#8 (Audit Starvation)** as another reminder that adaptive selection rules need explicit calibration guarantees.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Titrate: Evaluating LLM agents with fewer executions](https://arxiv.org/abs/2612.40453) — Regularized 2PL IRT task selection with a replay-calibrated posterior-error stopping rule reached a 4-point tolerance using ~20% of SWE-bench Verified/Lite tasks at 91-97% coverage, 61 vs 129 of 500 tasks under shift (85% vs ~95% with the randomized variant), and ~20% fewer repeat-attempt runs on Terminal-Bench 2.0 and Toolathlon.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#2).
