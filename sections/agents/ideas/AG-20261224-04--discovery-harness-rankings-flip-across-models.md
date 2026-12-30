---
id: AG-20261224-04
title: Discovery harness rankings flip across models and budgets, and agent loops need frontier backbones
tldr: A controlled benchmark of 11 LLM discovery harnesses finds harness choice often beats a model upgrade, but 41% of rankings flip across models and 26% across budgets.
section: agents
also_in: []
subtopic: planning-search
type: finding
tags: [planning-search, agent-evaluation, harness-coupling, cost-reduction, benchmark-quality, best-of-n]
aliases: [When Does the Harness Matter, discovery harness benchmark, harness ranking flip, AutoResearch FML vs AutoResearch CLI]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.36303', title: 'When Does the Harness Matter for LLM-Driven Discovery?', role: origin}
related:
- {id: AG-20261203-04, rel: combines-with}
- {id: AG-20261207-02, rel: combines-with}
- {id: AG-20261218-11, rel: combines-with}
- {id: AG-20261224-06, rel: combines-with}
- {id: AG-20261230-07, rel: combines-with}
superseded_by: null
---

## Summary

Teams building automated code-optimization, kernel-tuning or algorithm-discovery pipelines choose among discovery harnesses — best-of-N sampling, greedy refinement, tree search, evolutionary search, agent-directed loops — whose leaderboards are usually reported at fixed candidate counts. The authors connect 11 reference harnesses to a shared task interface, identical evaluators and a unified API cost ledger across three CPU math-construction tasks and two GPU tasks, running each with Claude Sonnet 4.5 and Opus 4.6 up to a $60 budget and ranking the same runs by dollars and by candidate count K. Search harnesses beat Best-of-N in 78 of 100 harness–task–model combinations, and the median harness gain exceeds the Sonnet-to-Opus upgrade on 4 of 5 tasks. Yet 143 of 550 pairs (26%) flip between the dollar and candidate-count budgets, and 112 of 275 pairs (41%) flip between the two models. Orchestration is isolated by running AutoResearch FML, a fixed greedy pipeline, against AutoResearch CLI, a coding-agent session given the same greedy loop: CLI beats FML on 5 of 5 tasks with Opus but wins 0 of 5 averaged with Sonnet. Leading harnesses never change from $20 to $60 on math tasks, while GPU leaders always change. Use it to justify benchmarking two or three harnesses on your own model and dollar budget before paying for a model upgrade; the caveat is that only two Claude models, a $60 cap and author-default harness settings were tested.

## Detail

### Problem

Teams building automated code-optimization, kernel-tuning, or algorithm-discovery systems face a bewildering menu of harnesses—independent sampling, greedy refinement, tree search, evolutionary pools, and agent-directed loops—each claiming state-of-the-art results on different tasks, models, and evaluation budgets. Picking the wrong harness or extrapolating a leaderboard ranking from a fixed-candidate benchmark to a fixed-dollar production budget can waste tens of thousands of dollars in API spend or leave massive speedups on the table.

### Mechanism

An **LLM discovery harness** specifies two design axes: its **search strategy** (which prior candidates the LLM conditions on—Best-of-$N$ independent sampling, greedy refinement like AutoResearch, tree search like AIDE/AI Scientist v2, evolutionary search like OpenEvolve/ShinkaEvolve/AdaEvolve/GEPA/SCS, or agent-directed search like AutoScientists) and its **orchestration** (a fixed Python pipeline issuing LLM calls vs. a coding agent such as Claude Code deciding when to edit, evaluate, and keep). Harnesses differ by over $10\times$ in API cost per evaluated candidate depending on how many auxiliary reasoning or multi-agent messages they exchange.

The authors connect 11 reference harnesses to a shared task interface, identical evaluators, and a unified API cost ledger across five optimization tasks:

1. **Three CPU mathematical construction tasks:** Circle packing (26 circles in unit square), convex-region Heilbronn (13 points), and second autocorrelation constant C2.
2. **Two GPU tasks:** TriMul (AlphaFold-style triangle multiplicative GPU kernel, geometric mean latency across 18 shapes) and nanoGPT training.

Every harness runs with two models—**Claude Sonnet 4.5** and **Claude Opus 4.6**—up to a **$60 API budget** (three runs per harness on four tasks). The authors rank the exact same runs under two budget dimensions: $V^{\text{API}}(60)$ (best score within $60) versus $V^{\text{cand}}(K)$ (best score within the first $K$ evaluated candidates, where $K \in [18, 49]$ is the smallest candidate count any harness reaches within $60$). To isolate orchestration while holding search strategy fixed, they directly compare **AutoResearch FML** (fixed pipeline greedy refinement) against **AutoResearch CLI** (a Claude Code session instructed to run the exact same greedy loop).

### Why it works

Harnesses sit at radically different points on the **candidate-quality vs. candidate-throughput** trade-off: within $60, Best-of-$N$ evaluates 769 candidates on average (0.7% improving) while multi-agent AutoScientists evaluates only 39 (17.8% improving). Matching candidate count $K$ ignores token overhead and rewards heavy multi-agent harnesses, whereas matching dollar spend rewards lean loops that evaluate $10\times$ more candidates. Similarly, upgrading from Sonnet to Opus improves per-candidate reasoning but cuts candidate throughput $3\text{--}20\times$ at fixed dollars; only agent-orchestrated loops (CLI and AutoScientists) adaptively spend extra model calls per candidate (6.48 vs. 2.13 calls/candidate on C2 for CLI) productively enough to gain on every task.

### Evidence

The authors report across 11 harnesses $\times$ 5 tasks $\times$ 2 models (Tables 2, 5, 7, 10, 13; Figures 1–2):

| Comparison / Effect | Result |
| --- | --- |
| Search harnesses vs. Best-of-$N$ at $60 | Search wins in **78 / 100** harness–task–model combos; median harness gain exceeds Sonnet$\rightarrow$Opus upgrade on **4 / 5** tasks |
| Budget flip ($60 API vs. $K$ candidates) | **143 / 550** pairs flip (**26%**); #1 harness changes in **5 / 10** combos (7 / 10 averaged). E.g., TriMul Sonnet: GEPA is 7th at $K=35$ ($3.78, 10,585 $\mu$s) vs. **1st at $60** (1,761 $\mu$s), while AutoScientists spends $59.42 for 35 candidates (6,257 $\mu$s) |
| Model flip (Sonnet 4.5 vs. Opus 4.6 at $60) | **112 / 275** pairs flip (**41%**); negative rank correlation on TriMul (GEPA is #1 with Sonnet, #11 with Opus) |
| Agent orchestration (CLI vs. FML greedy) | CLI beats FML on **5 / 5** tasks with Opus (C2: 0.9367 vs. 0.8794; TriMul drops 3,127 $\rightarrow$ 1,290 $\mu$s from $20 to $60), but **0 / 5** averaged with Sonnet |
| Budget scaling ($20 $\rightarrow$ $60) | Math leaders **never** change (last $20 adds 0.8–3.9% of gain); GPU leaders **always** change (last $20 adds 7.8–8.0% of gain) |

Even within the same strategy family (evolutionary harnesses), the best and worst harnesses are separated by at least 6 ranks out of 11 in every task–model combo—implementation details matter as much as the search family.

### Limitations and open questions

The authors note that only two models from one family (Claude 4.5/4.6) were tested, budgets were capped at $60, and harnesses ran with author defaults rather than per-task hyperparameter tuning. My read: the 41% model-flip and 26% budget-flip rates are robust enough to invalidate single-model, candidate-count-only harness papers, though it remains an open question whether open-weight reasoning models or much larger ($500+) budgets shift the crossover between fixed pipelines and coding-agent loops.

### How to apply

When choosing a discovery harness for code, kernel, or prompt optimization:

1. **Always benchmark under your real constraint** (dollars or wall-clock hours, not candidate count $K$), and never extrapolate early $20 rankings on GPU/systems tasks where late-stage gains persist.
2. **Match orchestration to backbone strength:** use an agent-run loop (like a coding CLI) with your strongest frontier model, and a lean fixed pipeline (greedy or lightweight evolutionary search) when running cheaper/smaller models.
3. **Budget 1–2 days to test 2–3 harnesses on your target model** before committing to a model upgrade—switching harnesses often buys more than upgrading the backbone.

**Smallest experiment:** On one real optimization task from your codebase with a $20–$60 cap, run Best-of-$N$, a fixed greedy pipeline, and a coding-agent loop on both your cheap and frontier models, logging both API cost and candidate count.

Assessment: Adopt now. Benchmarking harnesses under matched dollar spend on your exact target model—and matching agent vs. fixed-pipeline orchestration to model tier—prevents costly misallocation immediately.

### Connections

This is the first controlled cross-domain benchmark of independently built LLM discovery harnesses under matched dollar and candidate budgets across both math and GPU engineering tasks, proving that harness rankings are strongly model- and budget-conditioned and cleanly isolating agent vs. pipeline orchestration. Connections: pairs directly with Idea 6 (how diagnostic feedback shapes discovery loops) and Idea 2 (with 5 tasks and 2 models, treat exact single-task rankings cautiously and benchmark on your own domain).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [When Does the Harness Matter for LLM-Driven Discovery?](https://arxiv.org/abs/2612.36303) — Across 11 discovery harnesses × 5 math and GPU tasks × 2 Claude models at a $60 cap, search harnesses beat Best-of-N in 78/100 combos, 26% of harness pairs flip rankings between dollar and candidate-count budgets and 41% between Sonnet 4.5 and Opus 4.6, and a coding-agent loop beat fixed greedy refinement on 5/5 tasks with Opus but 0/5 with Sonnet.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation combines-with AG-20261230-07.
- 2026-12-24: +relation combines-with AG-20261224-06.
- 2026-12-24: created from bulletin 2026-12-24 (#4).
