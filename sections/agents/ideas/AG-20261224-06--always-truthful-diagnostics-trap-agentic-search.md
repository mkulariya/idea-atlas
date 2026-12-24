---
id: AG-20261224-06
title: Always-on truthful diagnostics trap agentic search; intermittent or early-only feedback restores exploration
tldr: Truthful execution diagnostics every iteration narrow a search agent into local tweaks; delivering the same diagnostics every 3–5 submissions or turning them off mid-search beats both always-on and score-only feedback.
section: agents
also_in: []
subtopic: planning-search
type: finding
tags: [planning-search, iterative-refinement, coding-agents, exploration-exploitation, agent-evaluation]
aliases: [exploration cost of auxiliary feedback, Feedback Is Not a Free Lunch, intermittent diagnostic feedback, feedback scheduling]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.36306', title: 'Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery', role: origin}
related:
- {id: AG-20261203-04, rel: alternative-to}
- {id: AG-20261224-04, rel: combines-with}
superseded_by: null
---

## Summary

Search agents that receive behavioral diagnostics on each candidate can exploit them to polish a promising heuristic instead of trying a structurally different algorithm family. Across 15 matched tasks (10 Frontier-CS algorithmic tasks with GPT-5.5 and 5 Frontier-Eng tasks with DeepSeek V4 Pro), the authors compare score-only feedback with the same objective score plus truthful auxiliary diagnostics, holding harness, prompts and budgets fixed. Diagnostics raised best-found scores on Polyomino Packing (77,340 to 81,392 for GPT-5.5) but lowered them on Data-Center Control for all five tested models and reduced the diversity of control features explored. The authors explain this as reweighting the agent's proposal distribution toward diagnostic-aligned edits, which accelerates local ascent but suppresses jumps to better algorithmic regions (also verified in a controlled Bayesian optimization testbed). Delivering the identical diagnostics only every 3–5 submissions scored 32.57–32.61 on Data-Center Control after 5 runs per condition, beating both always-on (31.72) and score-only (32.01). In a mid-search switch that retained full history, removing new diagnostics for the remaining 50 submissions beat keeping them on 7 of 8 tasks, with code diffs showing structural expansions such as non-adjacent swaps. Use intermittent or early-then-off diagnostics in iterative coding or algorithm-discovery loops and log structural diversity alongside best-so-far score; the main caveats are run-to-run variability with 3–8 runs per task and an optimal cadence that depends on the task landscape.

## Detail

### Problem

When engineers build iterative coding or algorithm-discovery agents, the universal reflex is to stuff every truthful profiling metric, failure breakdown, and behavioral diagnostic into the prompt after every evaluation. If even 100% truthful auxiliary feedback systematically degrades discovery on hard tasks by anchoring the LLM to refining its initial idea instead of trying structurally new algorithms, then more observability in the loop is actively hurting your search budget.

### Mechanism

In iterative agentic discovery, an evaluator returns an objective score $f(x_t)$ for candidate program $x_t$ and optionally **auxiliary feedback** $z_t$—truthful behavioral summaries such as contact density, workload/cooling action frequencies, or bottleneck timings. Search agents face an **exploration–exploitation trade-off**: exploiting diagnostics to polish a promising heuristic versus exploring qualitatively different algorithmic families.

The authors run a matched 15-task study (10 Frontier-CS algorithmic tasks with GPT-5.5 under 5-hour budgets; 5 Frontier-Eng tasks with DeepSeek V4 Pro under 100-submission caps) comparing score-only baseline feedback against baseline + truthful auxiliary diagnostics $z_t$, holding harness (OpenCode), prompts, and budgets fixed. They then explain and fix the failure mode in three steps:

1. **Formalization as proposal reweighting:** Auxiliary feedback shifts the agent's candidate distribution $\pi_0(\cdot \mid H_t)$ to $\pi_z(x \mid H_t) \propto \pi_0(x \mid H_t) \exp(\lambda g_t(x))$, concentrating probability mass along diagnostic-aligned edits—which accelerates local ascent when the current family is near-optimal, but suppresses jumps to better algorithmic regions (verified in a controlled Bayesian optimization testbed).
2. **Intermittent feedback:** Deliver the exact same diagnostics only every $k$-th submission ($k = 3\text{--}5$) instead of every step.
3. **Early feedback + renewed exploration:** Start with auxiliary feedback to build a strong search history, then stop appending new diagnostics mid-search while retaining the full history and objective scores for the remaining iterations.

### Why it works

Every time an LLM reads granular diagnostics about its latest program (for example, cooling was triggered at low carbon intensity), its next revision naturally patches that specific symptom rather than discarding the controller architecture to try new state features or long-range search moves. Removing diagnostics intermittently—or dropping them mid-search while keeping the high-scoring incumbent in history—relaxes the exponential preference reweighting $\exp(\lambda g_t(x))$, letting the agent combine earlier diagnostic-refined mechanisms with fresh structural moves (such as non-adjacent swaps, tabu walks, or temperature-conditioned scheduling).

### Evidence

The authors report matched cross-model comparisons, frequency sweeps, and mid-search removal (Table 1, Figure 2, Table 4, Table 15):

| Task & Condition | GPT-5.5 | Gemini 3.8 Flash | Grok 4.6 | GPT-5.6 Sol |
| --- | --- | --- | --- | --- |
| Polyomino Packing — Baseline vs. +Aux | 77,340 $\rightarrow$ **81,392** | 80,779 $\rightarrow$ **87,959** | 83,572 $\rightarrow$ **90,219** | 82,783 $\rightarrow$ **91,696** |
| Data-Center Control — Baseline vs. +Aux | **31.32** vs. 31.00 | **30.10** vs. 23.84 | **33.23** vs. 32.06 | **32.71** vs. 32.09 |

On Data-Center Control, sustained diagnostics lowered the best-found score for **all five** tested models and reduced the diversity of control features explored. Sweeping feedback cadence (5 runs per condition) showed that always-on diagnostics scored **31.72** (worse than score-only's **32.01**), whereas delivering the exact same diagnostics **every 3 to 5 submissions** rose to **32.57–32.61**, beating both endpoints. In the mid-search switch experiment (retaining full history and running 50 additional submissions with GPT-5.6 Sol across 3 continuations per task), **removing new diagnostics beat keeping them on 7 of 8 tasks**, with code diffs confirming concrete structural expansions (e.g., Defensive Lineup jumping from 60,014.40 to 60,091.52 via long-range swaps; Max-Cut branching tabu tenures from 87,314.70 to 87,486.86).

### Limitations and open questions

The authors note stochastic run-to-run variability with 3–8 runs per task due to 5-hour/100-submission budgets, and that the ideal diagnostic cadence $k$ or mid-search cutoff depends on the task landscape (diagnostics still helped on Polyomino Packing and Beacon String). My read: because changing diagnostic cadence costs zero extra tokens or engineering complexity, intermittent or annealed diagnostic scheduling is an almost free win—though teams should still track whether early-stage debugging needs denser error traces before throttling diagnostics.

### How to apply

In any iterative coding, prompt-optimization, or algorithm-discovery agent loop:

1. Separate **hard failure traces** (compile/crash errors needed to produce a valid candidate) from **behavioral/profiling diagnostics** (bottleneck stats, action distributions).
2. Do not inject behavioral diagnostics on every iteration; default to **every 3rd–5th valid submission**, or use an **explore–exploit schedule** that includes diagnostics for the first 30–50% of the budget and drops them (score-only + full history) for the remainder.
3. Log structural diversity (distinct algorithmic templates or state features tried) alongside best-so-far score to spot premature lock-in.

**Smallest experiment:** On one iterative discovery or kernel-tuning task over 50–100 iterations, run 3 seeds each of score-only, always-on diagnostics, and every-4th-step diagnostics, comparing both best-found score and number of distinct solution families explored.

Assessment: Adopt now. Throttling truthful behavioral diagnostics to every 3–5 iterations or turning them off mid-search is a zero-cost, single-line loop change that beat both score-only and always-on baselines.

### Connections

Prior work focused on noisy, misleading, or reward-hacked feedback; this paper demonstrates across 15 tasks and 5 frontier models that even *perfectly truthful* diagnostics impose an exploration cost, and validates two zero-cost scheduling fixes (intermittent delivery and mid-search removal). Connections: directly complements Idea 4's harness design choices and Idea 7's focus on what information evaluators expose to self-improving agents.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery](https://arxiv.org/abs/2612.36306) — Across 15 tasks and 5 frontier models, truthful diagnostics lowered best-found scores on Data-Center Control for all five models (always-on 31.72 vs score-only 32.01), while the same diagnostics every 3–5 submissions reached 32.57–32.61 and removing diagnostics mid-search beat keeping them on 7 of 8 tasks.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: created from bulletin 2026-12-24 (#6).
