---
id: AG-20261230-09
title: Iterated tree search with windowed path scores and same-state merging scales coding agents
tldr: Running a coding agent's search in rounds, ranking paths by a windowed discounted reward average, merging branches at identical code states and pruning to top paths makes extra test-time compute raise solve rates.
section: agents
also_in: []
subtopic: coding-agents
type: method
tags: [coding-agents, test-time-compute, planning-search, process-reward]
aliases: [SWE-Xplorer, windowed path score, same-state reconciliation, iterative tree search for coding agents]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 66
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.44936', title: 'SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search', role: origin}
related:
- {id: AG-20261203-04, rel: alternative-to}
superseded_by: null
---

## Summary

Test-time compute is the main lever on coding-agent accuracy, but independent parallel runs restart from scratch and plain tree search buries promising paths under one bad step reward, fills the frontier with half-finished attempts as the budget grows, and discards findings when it prunes. SWE-Xplorer divides the budget into rounds: within a round it expands a frontier best-first (branching factor 2) ranked by a discounted average of the last W node rewards from a small (Qwen-2.5-7B) evaluator, and at each round boundary it merges paths that reached the same code state, synthesizes their findings, and keeps the top k=4 paths to seed the next round. Termination is deferred so proposed patches are recorded without ending search, edited states are added to the candidate pool, only paths with at least one edit expand in the final rounds, and recursive tournament voting over up to 8 candidates picks the final patch. On SWE-bench Verified with gpt-5-mini, raising the budget from 30 to 50 expansions (3 to 5 rounds) lifts resolve rate from 54.6% to 61.4%, where mini-SWE-agent and SWE-Search gain only 1.6 and 0.6 points; against five independent mini-SWE-agent runs with the same tournament selector it scores 61.4% versus 57.2% at 0.137 versus 0.158 USD per task. Across three model families gains over mini-SWE-agent range from +3.0 to +22.3 points (gpt-5-mini 61.4% vs 53.2%; DeepSeek-V4-Flash 65.4% on Verified and 49.33% on Multilingual). Removing path-level selection costs the most (61.4% to 55.2%), while dropping reconciliation, deferred termination or convergence forcing each costs about 3 points. Use it when you have 30-50 expansions per issue and a single agent run plateaus; the main caveats are single-run ablations, a reconciliation ablation that does not reallocate its compute, and general SWE-bench contamination concerns.

## Detail

### Problem

Test-time compute is the main lever for coding-agent accuracy, but how you spend it matters. Independent parallel runs waste work by restarting from scratch. Plain tree search has two failure modes: one low step reward can bury a promising path forever, and as the budget grows the frontier fills with half-finished attempts instead of a few developed fixes. Pruning helps but discards observations (files read, hypotheses tested) that another path could have used. Teams paying for agent runs need search that improves with budget instead of plateauing.

### Mechanism

**Best-first tree search.** Keep a frontier of partial trajectories (nodes) and always expand the one with the highest score.

**Node reward.** A score for one action's resulting state, here from a small LLM evaluator (Qwen-2.5-7B).

**Test-time budget.** For a tree-search agent, the number of node expansions; for a single-trajectory agent, the number of interaction steps.

**Tournament voting.** Selecting a final answer by pairwise comparisons between candidates in a bracket.

1. **Iterations.** Divide the budget into rounds. More budget means more rounds. Each round starts from the paths kept in the previous one.
2. **Path score.** Rank frontier nodes by

$$V_{\text{path}}(n)=\frac{\sum_{i=0}^{\ell(n)-1}\gamma^i\,v(p_i(n))}{\sum_{i=0}^{\ell(n)-1}\gamma^i},\qquad \ell(n)=\min(W,\mathrm{depth}(n)),$$

where $p_i(n)$ is the $i$-th ancestor of $n$ ($p_0(n)=n$), $v$ the node reward, $\gamma$ a discount and $W$ the window. Only the last $W$ rewards count, so early luck cannot sustain a path forever, and recent actions weigh more. Expansion is best-first with branching factor 2.
3. **Cross-path reconciliation.** At a round boundary, paths that reached the *same code state* (for example, two branches that only read different files) are merged: their findings are synthesized into a shared next action.
4. **Prune** to the top $k=4$ paths, which seed the next round.
5. **Deferred termination.** A proposed patch is recorded without ending search; stopping is checked only at round boundaries. **Automated solution augmentation** adds edited code states to the candidate pool even if the agent never submitted them.
6. **Convergence forcing.** In the final rounds, only paths with at least one edit are expanded.
7. **Recursive tournament voting** over up to $2k=8$ candidates picks the final patch.

### Why it works

The windowed path score replaces a noisy single-step signal with a smoothed recent trend, so one bad reward does not kill a good path, which the ablation supports as the largest single factor. Rounds with top-k pruning focus compute on a few promising lines while letting later rounds build on earlier progress. Reconciliation recovers information that pruning would otherwise discard, which matters in debugging where clues are spread across files. Deferred termination and augmentation widen the pool of candidate patches for the final selector. My read: most of the gain likely comes from better allocation (path scoring plus focus), with reconciliation a smaller extra.

### Evidence

The authors report on SWE-bench Verified with gpt-5-mini:
- Budget 30 → 50 (3 → 5 rounds): 54.6% → 61.4% (+6.8); mini-SWE-agent and SWE-Search gain only 1.6 and 0.6 over the same budgets.
- Versus five independent mini-SWE-agent runs with the same tournament selector: 61.4% versus 57.2%, at 0.137 USD versus 0.158 USD per task.
- Versus SWE-Search: 64.9% lower reported API cost and 32.2% lower average runtime.

Full SWE-bench Verified (500) and Multilingual (300) with three model families: +3.0 to +22.3 points over mini-SWE-agent; gpt-5-mini 61.4% versus 53.2%; DeepSeek-V4-Flash 65.4% on Verified and 49.33% on Multilingual; Qwen-2.5-7B 4.2% versus 1.0% (the authors draw no conclusion from this low range).

**Ablations** (Table 3, one run each, gpt-5-mini, full 61.4%): without path-level selection 55.2 (−6.2); without reconciliation 58.2 (−3.2); without deferred termination 58.2 (−3.2); without convergence forcing 58.4 (−3.0); without tournament voting 59.6 (−1.8); without solution augmentation 60.2 (−1.2).

### Limitations and open questions

Ablations are single runs, and the authors caution that differences are not additive and not established run-to-run effects. The reconciliation ablation removes its synthesis and scoring calls without reallocating that compute, so it does not isolate the benefit at matched cost (the authors say so). Comparisons to OpenHands and Claude Code use reported costs under different harnesses. Contamination of SWE-bench Verified in recent models is a general concern. Hyperparameters ($W$, $\gamma$) were not visible in what I read.

My read: solid engineering with honest caveats; expect smaller gains on a stronger base agent where a single trajectory already succeeds often.

### How to apply

Use this when you have budget for 30-50 expansions per issue and a single agent run plateaus.

1. Add a cheap step-reward model (a 7B judge is enough per the paper).
2. Rank frontier nodes by a windowed, discounted average of recent rewards instead of the last reward.
3. Run in rounds; keep the top 4 paths per round; merge branches whose repository diff is identical.
4. Never stop at the first patch; collect candidates and pick with pairwise tournament voting.

**Smallest experiment:** on 50 SWE-bench Verified issues, compare your agent with 5 independent runs plus tournament selection against 5 rounds of this search at equal cost. Switching node ranking from last-reward to path score is the single change to test first, since it gave the largest ablation drop.

Assessment: Watch. Useful search heuristics with good scaling, but incremental over existing tree-search agents and backed by single-run ablations.

### Connections

The framework explicitly builds on SWE-Search (tree search for SWE agents), on the iterative-refinement and recursive tournament voting work of Kim et al. (2026), and on SWE-Replay's reuse of earlier findings. What is new is the combination: round-based budget scaling with top-k carryover, the windowed discounted path score, and same-state reconciliation. Each piece is incremental; the scaling behavior (gains that keep growing with rounds where baselines plateau) is the useful result.

**Connections:** It is a search-side counterpart to idea 2: both depend on a cheap evaluator, and a better small verifier would directly improve path scores. Idea 7's Pass^k warning applies: search can hide brittle single-run behavior. Combines with idea 8's pointer-based evidence: reconciliation is a form of sharing evidence across branches.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search](https://arxiv.org/abs/2612.44936) — Iterated best-first tree search over SWE-bench Verified with gpt-5-mini lifted resolve rate from 54.6% to 61.4% when the budget grew from 30 to 50 expansions, versus 57.2% for five independent runs with the same tournament selector; ablations show path-level selection (61.4% to 55.2%) and same-state reconciliation (−3.2) carry the gain.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#9).
