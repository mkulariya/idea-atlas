---
id: AG-20261228-08
title: Likelihood-ratio oversight starves monitor-blind violation types below random auditing
tldr: Ranking actions by monitor likelihood ratio can starve rare, hard-to-spot violation types below random-audit recall even without distribution shift; a 15-stratum robust LP reallocates audits to fix it.
section: agents
also_in: []
subtopic: agent-safety-security
type: method
tags: [agent-safety, monitorability, agent-evaluation, prompt-injection, uncertainty-calibration]
aliases: [audit starvation, robust audit allocation LP, worst-type recall, likelihood-ratio auditing, AI control audit budget]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.41276', title: 'Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It', role: origin}
related:
- {id: AG-20261218-04, rel: combines-with}
- {id: AG-20261211-02, rel: combines-with}
superseded_by: null
---

## Summary

Production agent oversight pairs cheap automated monitors with a small human audit budget spent on the most suspicious actions, and likelihood-ratio ranking is optimal for aggregate violation recall. This paper shows that ranking can starve an entire violation type below the recall of uniform random auditing without any distribution shift: an information gap (a vague instruction hides the true limit, so the LLM judge ranks vague-requirement violations below compliant actions, AUROC 0.32–0.49) combines with a concentrated violation mix (prompt injections dominate workers' errors, 71–74% on Llama, 51–52% on Qwen). At a 10% audit budget, vague-requirement recall is 3.4% (hotel), 1.9% (restaurant) and 7.5% (errands) against 10% for random auditing. A robust linear program over 15 monitor-score strata that trades off worst-type recall against nominal overall recall restores it, beating the best convex mixture of likelihood-ratio ranking and random auditing by +0.098 [+0.049, +0.126] in the hotel/restaurant settings, and with 500 labeled audits it retains 75–84% of full-label worst-type recall. The LP only pays off when standard worst-type recall is at or below 45% of the random-audit budget; above that, a ranking-plus-random mixture already matches the frontier. Revealing the hidden limit to the judge lifts restaurant vague-requirement recall from 0.019 to 0.126 but can move starvation to another type, and an LP fit on one worker model loses to the frontier on another (−0.031 at 10%). Environments are synthetic single-option choice tasks with two 4-bit 7B–8B open workers and no released code.

## Detail

### Problem

Production AI control and agent oversight systems cannot human-audit every action; they pair cheap automated monitors (like an LLM judge and semantic entropy) with a small human audit budget (5–20%) spent on the most suspicious actions. Optimizing aggregate violation recall looks safe on top-line dashboards, but it can silently allocate almost zero audits to an entire class of failures—leaving a permanent, unmeasured blind spot.

### Mechanism

**Likelihood-ratio ranking** scores each action by its estimated odds of violation versus compliance given monitor signals $s(x) = (s_1(x), s_2(x))$ and audits the top $B$ fraction; under the calibration distribution it maximizes **overall violation recall** $\bar{D}(\pi) = \sum_t w_t D_t(\pi)$.

**Worst-type recall** $\min_t D_t(\pi)$ is the lowest detection rate across distinct violation types $t \in \mathcal{T}$ (spontaneous errors, buried requirements, vague requirements, or prompt-injected violations); uniform random auditing guarantees $D_t = B$ for every type.

The paper diagnoses why starvation happens and formulates a **robust linear program (LP)** over monitor-score strata, tested against a strict Pareto comparator:

1. **Discretize monitor scores into strata**: partition the 2D monitor space (semantic entropy $\times$ LLM judge) into $K = 15$ strata ($3 \times 5$ training quantiles) with type-conditional stratum distributions $F_{tk}$ and stratum masses $n_k$.
2. **Solve the robust allocation LP** for per-stratum audit probabilities $\pi_k \in [l, u] \subseteq [0, 1]$:
$$\max_{\pi, z, l, u}\; (1 - \rho)\sum_t \hat{w}_t \sum_k F_{tk}\pi_k + \rho z - \kappa(u - l)$$
subject to $z \le \sum_k F_{tk}\pi_k\; \forall t$, $\sum_k n_k\pi_k \le B$, and $l \le \pi_k \le u$. Here $z$ is worst-type recall, $\rho$ trades off worst-type versus nominal overall recall ($\rho=1$ is max-min), and $\kappa(u - l)$ penalizes probability spread (controlling sensitivity to total-variation shift).
3. **Strict Gate 2 comparator**: rather than comparing only against pure ranking, test whether the robust LP strictly beats the best convex **mixture** of standard likelihood-ratio ranking and uniform random auditing at matched overall recall.

### Why it works

Starvation arises from two interacting mechanisms—neither requiring distribution shift. First, an **information gap**: when a user's instruction blurs a hard limit into a vague phrase ('close to the office' instead of 'at most 1.5 km'), the LLM judge cannot see the true limit and actually ranks vague-requirement violations *below* compliant actions (AUROC 0.32–0.49), while semantic entropy catches them only weakly. Second, a **concentrated violation mix**: when easy-to-spot prompt injections dominate a worker's errors (71–74% on Llama vs 51–52% on Qwen), the likelihood ratio spends the entire budget harvesting easy injections and starves everything else. The robust LP reallocates audit probability into strata where the secondary monitor (entropy) has signal on the starved type, beating naive ranking+random mixtures whenever starvation is severe.

### Evidence

Evaluated across 3 environments (hotel booking pilot, restaurant replication, 3-step errands; 10,800 labeled decisions across 3–6 seeds, with a frozen prospective analysis plan on errands seeds 4–6), 2 open workers (Qwen2.5-7B-Instruct and Llama-3.1-8B-Instruct, 4-bit), and 5%, 10%, and 20% audit budgets.

| Finding / Metric (10% Audit Budget) | Standard LR Ranking | Robust LP / Ablation | Location |
| --- | --- | --- | --- |
| Judge AUROC on vague-requirement violations | 0.34 (hotel), 0.49 (rest.), 0.32 (errands) | Below chance (information gap) | Sec. Diagnosis, Fig. 1 |
| Vague-requirement recall (random baseline = 10%) | **3.4%** (hotel), **1.9%** (rest.), **7.5%** (errands) | Restored above random | Fig. 2 |
| Gate 2 margin over best ranking/random mixture | 0.000 (frontier) | **+0.098** $[+0.049, +0.126]$ (hotel/rest.) | Table 2 |
| Few-audit calibration ($n = 500$ labeled audits) | Starved | Retains **75–84%** of full-label worst-type recall | Table 3 |

Crucially, the paper reports exact boundary conditions and negative results: (1) Robust LP beats the ranking+random mixture significantly only when standard worst-type recall is $\le 45\%$ of uniform random auditing (Fig. 5); (2) revealing the hidden limit to the judge fixes restaurant vague-requirement recall (0.019 $\to$ 0.126 at 10%, Table 1) but can *move* starvation to another type; and (3) a robust LP fit on one worker model *fails* cross-worker transfer, losing to the mixture frontier (e.g., $-0.031$ at 10% in restaurant/errands).

### Limitations and open questions

Environments are synthetic single-option choice tasks, workers are 4-bit 7B–8B open models rather than frontier agents, and no code URL is included. Because the robust LP requires labeled violation-type strata and does not transfer across different worker models, teams must recalibrate whenever the underlying agent backbone changes. My read: even if you never solve an LP, reporting per-type recall against uniform random auditing ($B$) is an immediate must-have diagnostic for any production monitor stack.

### How to apply

Apply this diagnostic to any human-in-the-loop or LLM-monitored agent oversight pipeline operating under a fixed audit budget $B$.

1. Label a stratified calibration set of ~500 audited actions by **violation type** (not just binary pass/fail) and compute per-type recall of your current monitor ranking against uniform random auditing ($D_t$ vs $B$).
2. Check whether any monitor lacks context needed to judge a failure mode (information gap) before changing allocation.
3. If any violation type still falls below $0.45 B$, fit the 15-stratum robust LP *per worker model*; if worst-type recall is above $0.45 B$, a simple mixture of top-$k$ ranking plus uniform random audits already matches the frontier.

**Smallest experiment:** Take 500 historical labeled oversight decisions from your agent logs, tag 3–4 failure categories, and compare top-10% monitor ranking against a 50/50 ranking-random mixture and the 15-stratum LP on worst-type recall.

Assessment: Adopt now. Rigorous, prospective-plan empirical diagnosis with a clear operational threshold (<45% of random budget) that immediately prevents silent oversight blind spots.

### Connections

Prior AI control work (Greenblatt et al., 2024) optimizes aggregate detection under trusted monitoring; audit games and group DRO provide the LP math, which the author explicitly credits. The real contribution is diagnosing *audit starvation without distribution shift*, establishing the strict ranking/random mixture comparator, and deriving the empirical 45%-of-budget decision threshold and cross-worker transfer failure.

**Connections:** Pairs with **#2 (Titrate)** on calibrated budget allocation in agent evaluation and with **#10 (Counterfactual Tool Auditing)** as another case where aggregate metrics conceal systematic oversight blind spots.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276) — Across 3 environments, 2 open 7B–8B workers, 10,800 labeled decisions and 5/10/20% audit budgets, likelihood-ratio ranking left vague-requirement recall at 1.9–7.5% versus 10% for random auditing, and a 15-stratum robust LP beat the best ranking/random mixture by +0.098 [+0.049, +0.126] whenever worst-type recall was at or below 45% of the budget.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#8).
