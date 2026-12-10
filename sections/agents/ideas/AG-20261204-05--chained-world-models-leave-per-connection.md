---
id: AG-20261204-05
title: Chained world models leave per-connection error that makes plan search overconfident
tldr: Chaining separately trained world models leaves an unobserved error at each connection; sampling calibrated per-connection errors in Monte Carlo rollouts and scoring plans by expected return and failure probability removes search's overconfidence.
section: agents
also_in: []
subtopic: planning-search
type: method
tags: [world-models, uncertainty-calibration, model-composition, optimizers-curse, planning-search, monte-carlo-rollouts]
aliases: [CALICO, calibrated error composition, connection residual modelling]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-10'
sources:
- {arxiv: '2612.03945', title: 'CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models', role: origin}
related:
- {id: AG-20261207-05, rel: alternative-to}
- {id: PT-20261210-01, rel: alternative-to}
superseded_by: null
---

## Summary

Agents that plan with several specialist models chain them through small learned interfaces fitted on pairwise data, and the usual fix for a mismatch is a better interface. The authors argue that hidden factors no expert measures leave a residual error at each connection even with a perfect interface, and that searching over many candidate plans then selects exactly the plans sitting just inside the predicted feasibility limit, where a small residual causes failure — an instance of the optimizer's curse. CALICO bins held-out interface residuals by predicted value, estimates the share of each edge's error that persists across repeated tests and the cross-edge correlation where pairwise datasets share units, then runs Monte Carlo rollouts through the frozen experts and scores each plan by expected return and failure probability. Regret falls from 0.942 to 0.498 in logistics, from 0.907 to 0.430 on real wind-farm data with 8 links, and from 3.11 to 0.815 on a synthetic 8-expert chain, against point composition that shares the same experts, pairwise data and planner. Over-confidence for point composition reaches +53.1 on the 8-chain and +40.1 on wind pairs versus +4.1 and +0.2 for CALICO, and per-expert residuals are close only where the experts' own error dominates. In continuous search point composition fails on about half the tasks and a perfect interface on about 40%, versus within 3% for calibrated composition, and giving LLM agents a calibrated rollout tool lowers regret for every agent, roughly by half for the stronger ones. Use it when you chain two or more learned or programmatic models and rank many candidate plans, as in energy dispatch, logistics or tool-plan search with learned simulators. The main caveat is that calibration holds only for conditions the pairwise data cover, errors are modelled as Gaussian within bins, most composites are simulated with hidden ground truth, and the LLM-agent test covers one domain.

## Detail

### Problem

Agents increasingly plan with several specialist models at once: a vehicle model feeding a bridge model, a neural net feeding a rules engine, an LLM next to a simulator. The usual fix for a mismatch is a better interface between models. The authors argue this misses the real problem. Hidden factors that no expert measures (a vehicle's spring stiffness changes the bridge load but is in neither model's inputs) leave a *residual error* at each connection even with a perfect interface. A search procedure then picks exactly the plans that sit just inside the predicted feasibility limit, where a small residual is enough to make them fail. The more candidate plans the planner considers, the worse the selection effect (an instance of the optimizer's curse). So a planner that looks reliable on average can be overconfident precisely on the plans it chooses.

### Mechanism

**World model / expert.** A learned or programmatic model of one mechanism that predicts the next state or outcome.

**Interface.** A small learned map from one expert's output to the next expert's input, fitted on *pairwise* data (records of one upstream mechanism and the downstream one it drives).

**Regret.** Return of the best plan minus the return of the plan actually chosen, averaged over tasks.

**Over-confidence.** Realised failure rate of the chosen plan minus the failure rate the model predicted for it.

**Optimizer's curse.** Choosing the maximum of noisy estimates biases the chosen value upward.

**Monte Carlo rollout.** Simulating the whole system many times with randomly sampled errors, to estimate an expectation.

**Offline, per connection (edge) $e$ in the expert graph:**

1. Fit the interface $\hat g_e$ on the pairwise data and collect held-out residuals.
2. Bin residuals into four bins at the quartiles of the predicted value $\hat y_e$, and store each bin's mean $\mu_{e,b}$ and standard deviation $\sigma_{e,b}$ (errors are heteroscedastic).
3. Using two tests of the same unit, estimate $\rho_e$, the share of an edge's error variance that persists across tests. If pairwise datasets of two edges share units, estimate the correlation $C_{ee'}$ of their persistent errors; $C$ is projected to the nearest valid correlation matrix.

**Online, per candidate plan $a$:** run $M$ Monte Carlo rollouts through the frozen experts in causal order. At each connection:

$$\tilde y^{(m,t)}_e=\hat g_e(\tilde s_i^{(m,t)})+\mu_{e,b}+\sigma_{e,b}\,\xi^{(m,t)}_e,\qquad \xi=\sqrt{\rho_e}\,z_e^{(m)}+\sqrt{1-\rho_e}\,\epsilon^{(m,t)}_e$$

Here $\tilde s_i$ is the sampled upstream prediction, $z^{(m)}\sim\mathcal{N}(0,C)$ is a persistent error shared within a rollout and $\epsilon\sim\mathcal{N}(0,1)$ is fresh at each query. Then score each plan by $\hat J(a)=\frac1M\sum_m\Phi(\tilde{\mathbf y}^{(m)};a,x)$ (expected return) and $\hat p(a)=\frac1M\sum_m\mathbf 1(\tilde{\mathbf y}^{(m)};a,x)$ (the share of rollouts violating a threshold). Choose $\hat a=\arg\max_a\hat J(a)$, or maximise $\hat J$ subject to $\hat p\le\delta$.

No joint data and no change to any expert is needed.

### Why it works

The authors give a theorem that point composition fails through *selection*, and that regret under calibrated error composition grows only logarithmically in the number of candidates. Ensembles do not help because their disagreement shrinks as pairwise data grow while the connection residual does not. Calibrating each expert separately ignores the error that arises *between* experts.

My read: the central insight is that the uncertainty a planner needs is the error of the *chain*, which cannot be seen from any single model's calibration. Persistent versus fresh error matters because errors that repeat over time steps behave differently from independent noise.

### Evidence

**Setup.** Four simulated composites (logistics, EV depot, cold-chain drone, synthetic chains up to eight experts, one with a pixel world model) and real production-line and wind-farm data (Kelmarsh, Penmanshiel, Hill of Towie). Baselines share experts, pairwise data and planner: point composition, per-expert residuals, ensembles, PETS-style probabilistic ensembles and an end-to-end model on joint trials (privileged).

**Table 4 (regret; lower is better):** logistics 0.942 (point), 0.512 (per-expert residuals), 0.498 (ours); real wind farms, 8 links, 0.907, 0.574, 0.430; synthetic 8-chain 3.11, 1.86, 0.815. Over-confidence for point composition ranges up to +53.1 (8-chain) and +40.1 (wind pairs), versus +4.1 and +0.2 for CALICO. Per-expert residuals are close only where the experts' own error dominates, and in LDF EV depot over-confidence is -10.0 (underconfident).

**Continuous search.** With plans in $[0,1]^d$, $d=2$ to $8$, point composition fails on about half the tasks and a perfect interface on about 40%, versus within 3% for calibrated composition.

**Selection effect.** In logistics, point composition's regret more than doubles when candidates are the plans it rates highest, rather than random ones.

**Wind data scale.** Going from 17 to 174 training days per connection leaves per-expert over-confidence near 20 points, while CALICO stays near calibrated, and with 17 days it beats per-expert residuals with ten times as many.

**LLM agents.** Giving agents a calibrated rollout tool lowers regret for every agent, roughly by half for the stronger ones (Table 6). Scaling the error term by $\lambda$ gives U-shaped curves minimised near $\lambda=1$.

### Limitations and open questions

**Stated:** calibration holds for the conditions the pairwise datasets cover, so the method does not remove the need for validation on the target system. Future work should combine it with a whole-system model as joint data accumulate.

**Not tested / threats:** errors are modelled as Gaussian within bins; most composites are simulated with hidden ground truth; the LLM-agent test is in one domain (logistics). Correlation estimates need pairwise datasets with shared units, otherwise the matrix is assumed or set to zero. The authors state they used generative AI for writing, code debugging and checking derivations, and verified outputs.

My read: the largest practical risk is distribution shift between the pairwise experiments and the plans the search actually selects, since search pushes toward the corners of the plan space.

### How to apply

**When:** you chain two or more learned or programmatic models and rank many candidate plans (energy dispatch, logistics, tool-plan search with learned simulators).

**Steps:**

1. For each connection, hold out data and compute residuals of the interface.
2. Bin them by predicted value, store mean and standard deviation.
3. Where records share units, estimate cross-edge correlation of persistent error.
4. Replace point rollouts by Monte Carlo rollouts with sampled errors; report $\hat J$ and $\hat p$.
5. Select plans under a failure budget $\hat p\le\delta$.

**Pitfalls:** check calibration on plans chosen by search, not on random ones; sweep $\lambda$ to see if $\lambda\approx1$ is best.

**Smallest experiment:** two-expert chain, 50 candidate plans. Compare realised failure rate of the top plan under point composition against under sampled-error composition.

Assessment: Try in an experiment. Sound diagnosis of a selection failure with a cheap fix, but mostly on simulated composites and Gaussian errors.

### Connections

Closest prior work: ensembles and pessimism in model-based RL (PETS, MOPO), per-model calibration and conformal methods, and decision-focused learning. All treat uncertainty inside one model or need held-out outcomes of the composite. New here: identifying the connection residual as the dominant error, proving the selection failure for composed point predictions, and identifying a *joint* error distribution from pairwise datasets that share units.

**Connections.** It is an alternative to ensemble disagreement as the planner's risk signal. In the agent setting it sits beside idea 1: both say that adding structure between components does not remove a global failure unless the interface error is dealt with explicitly. My read: the selection effect is related in spirit to idea 7, where optimization pressure finds the gaps in an imperfect monitor.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models](https://arxiv.org/abs/2612.03945) — CALICO cuts planner regret from 0.942 to 0.498 in logistics and 0.907 to 0.430 on real wind-farm chains versus point composition, with over-confidence of +53.1 versus +4.1 on a synthetic 8-expert chain and continuous search failing on about half of tasks under point composition versus within 3% for calibrated composition.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-10: +relation alternative-to PT-20261210-01.
- 2026-12-07: +relation alternative-to AG-20261207-05.
- 2026-12-04: created from bulletin 2026-12-04 (#5).
