---
id: AG-20261211-07
title: A learned world model can pick which agent-harness edit is worth testing for real
tldr: A LoRA world model predicts the behaviour and score after each candidate harness edit, plans several edits ahead, and runs only the best path's first edit, cutting scored executions 62.5%.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [world-models, scaffold-search, self-improvement, cost-reduction, planning-search, agent-evaluation]
aliases: [HarnessWorld, harness-edit world model, learned edit lookahead]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-11'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.15249', title: 'HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses', role: origin}
related:
- {id: AG-20261210-10, rel: alternative-to}
- {id: AG-20261211-06, rel: combines-with}
- {id: AG-20261218-09, rel: combines-with}
superseded_by: null
---

## Summary

Harness recursive self-improvement usually decides whether to keep an edit by running every candidate on real tasks, which costs model calls and environment steps in interactive settings, and a one-step score can undervalue an edit whose payoff comes from a later edit. HarnessWorld treats a harness edit as the action and the state as the harness plus a behavioural description of the agent plus its task performance; a proposer generates up to four candidate edits per round, the world model predicts each successor state, follow-up edits are proposed from that predicted state up to a lookahead depth of four on AppWorld and three on ScienceWorld, and paths are scored by a weighted average of predicted task scores. Only the first edit of the highest-scoring path is run for real, and it is kept only if it matches or beats the current harness on each split and strictly improves at least one. Transitions from both accepted and rejected edits train the world model's LoRA adapter online while the backbone, task agent, proposer and behaviour describer stay frozen. On AppWorld, Task Goal Completion rises from 33.0% for the initial harness to 63.6%, against 61.9% for full evaluation, while scored task executions fall 62.5% (8,634 to 3,234) and GPU hours fall from 162.6 to 90.7; on ScienceWorld GPU hours drop 42.9%. Ablating the predicted behaviour drops AppWorld TGC to 49.7% against 63.6% for the full model. Use it when real evaluation dominates the cost of your harness-improvement loop and you already log behaviour summaries and before/after scores for every edit, accepted or not. Selection is only weakly accurate in absolute terms (mean within-pool Spearman 0.22, first-step prediction error 8.39 points) and HarnessWorld is slightly below full evaluation on held-out AppWorld tasks, so the claim is equal or better overall at much lower cost, from two environments with one setup.

## Detail

### Problem

Agent builders increasingly let a model rewrite its own harness (prompts, memory, skills, tools, workflow code) and keep an edit only if it scores better. The standard way to decide is to run each candidate on real tasks. In interactive environments that costs model calls and environment steps even for edits that are thrown away, and the cost repeats for every candidate, task and round.

Two things make cheap selection hard. A one-step score can undervalue an edit that exposes a failure a later edit would fix. And as the harness changes, the distribution of states shifts, so a frozen predictor goes stale. HarnessWorld targets both.

### Mechanism

**Harness.** The software layer around a model that manages prompts, memory, skills and tools and orchestrates the workflow. In recursive self-improvement (RSI) of a harness, an agent proposes edits to it while the model weights stay fixed.

**World model.** A model that predicts the consequence of an action from the current state. Here the "action" is a harness edit, and the state is made of three things: the harness itself, a description of the agent's behaviour with it, and its task performance.

**Regret.** In a pool of candidate edits, how much worse the chosen edit's real score is than the best candidate's real score.

**LoRA adapter.** A small set of trainable low-rank weights added to a frozen backbone, so the world model can be updated online cheaply.

Each of $T=10$ evolution rounds works like this:

1. A **Proposer** generates up to $K=4$ candidate edits to the current harness.
2. For each candidate, the **World Model** predicts the resulting agent behaviour and task performance (a successor state).
3. From that predicted state the Proposer proposes follow-up edits, and the World Model predicts again. This repeats to a maximum lookahead depth $D$ ($D=4$ on AppWorld, $D=3$ on ScienceWorld), shrinking near the end so paths do not run past the last round.
4. Each path is scored by a weighted average of the predicted task scores across its steps.
5. Only the **first edit of the highest-scoring path** is run on real tasks. It is accepted only if it matches or beats the current harness on each split and strictly improves at least one; otherwise the current harness is kept.
6. The observed transitions, from both accepted and rejected edits, train the World Model's LoRA adapter online. The backbone, the task agent, the Proposer and the behaviour describer stay fixed.

The jointly predicted behaviour is not decoration: it is the part that lets the model see *why* an edit might help later.

### Why it works

The authors' explanation is that predicting behaviour along with score gives the model something richer than a scalar, and that online updates on both accepted and rejected edits keep the predictor matched to the shifting edit distribution. Their ablation supports the first claim (below).

My read: lookahead helps with exactly the case where an edit has a small immediate gain but unlocks a later one, since the path score aggregates several predicted steps. The authors do not isolate lookahead depth in the part of the paper I read, so I cannot say how much of the gain comes from depth versus online learning versus behaviour state.

### Evidence

**Setup.** AppWorld (metric: Task Goal Completion, TGC) and ScienceWorld (Mean Final Score), 10 rounds, up to 4 candidates per round, nine baselines including Full Evaluation (run every candidate), random, direct selection by the Proposer, self-reflection, frozen world models (pointwise, listwise, multi-step), an in-context memory model and an online single-step model.

**AppWorld.** Overall TGC rises from 33.0% (initial harness) to 63.6%, against 61.9% for Full Evaluation. Held-in TGC is higher and held-out slightly lower than Full Evaluation. Among the baselines that evaluate at most one candidate per round, the best overall is Online WM (Single-Step) at 55.8%; on held-out tasks HarnessWorld has 71.1% against that baseline's 57.0%.

**Cost.** Scored task executions fall 62.5% (8,634 to 3,234) and GPU hours fall from 162.6 to 90.7 (-44.2%). On ScienceWorld: 3,960 executions and 48.1 GPU hours against 10,440 and 84.2 for Full Evaluation (-42.9% GPU hours). The paper reports a higher overall ScienceWorld score than Full Evaluation as well.

**Selection quality.** The first edit chosen is the best held-in candidate in 6 of 10 AppWorld pools (5 for the frozen multi-step model). Mean regret is 3.78 versus 4.11 held-in TGC points; mean within-pool Spearman correlation is only $\rho=0.22$ and first-step prediction error is 8.39 points.

**Ablation (AppWorld overall TGC).** Full 63.6%; without predicting successor behaviour 56.8%; without current behaviour as input 54.4%; without behaviour state at all 49.7%.

### Limitations and open questions

Only two environments, one set of backbones, and the selection signal is weak in absolute terms (Spearman 0.22, 8.39-point error). The authors' own regret curve shows no benefit before the first update and a slightly negative effect after one observed transition; gains appear only after more transitions.

HarnessWorld is slightly below Full Evaluation on held-out AppWorld TGC, so the claim is "equal or better overall at much lower cost", not "better generalisation". My read: with a 10-round budget and four candidates per round, the savings come from skipping three of four evaluations; with a bigger candidate pool the savings could be larger, but the paper does not test it.

### How to apply

Use it if you already run an agent-improves-its-own-harness loop and real evaluation dominates cost.

1. Log, for every evaluated edit, a short behaviour summary and the score before and after. Rejected edits are as valuable as accepted ones.
2. Fine-tune a small LoRA model to predict (behaviour, score) from (current state, edit).
3. Rank candidates by predicted path score and run only the top first edit for real.
4. Keep an unmodified "evaluate everything" run on a small number of rounds to measure regret.

Smallest experiment: replay your existing logged candidate pools and compute whether a pointwise predictor trained on earlier rounds ranks later pools better than random. Expect modest correlation; the paper's best was 0.22.

Assessment: Watch. The cost saving is large and plausible, but selection accuracy is modest and the evidence is two benchmarks with one setup.

### Connections

Execution-driven harness RSI (the paper cites Lee et al. and Zhang et al., 2026) evaluates edits by running them. Language world models (the paper cites work on text-based world models and trained agent world models) simulate consequences of actions. HarnessWorld's difference is to treat a *harness edit* as the action, to predict behaviour jointly with score, to plan multi-step edit paths, and to keep updating the model online from accepted and rejected edits.

**Connections:** idea 6 (SearchEvo) attacks the same expensive loop from the other side, by making each real evaluation trustworthy; the two compose naturally: use a world model to choose, a locked evaluator to judge.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.15249) — Predicting behaviour and score for each candidate harness edit and planning edit paths lifted AppWorld TGC from 33.0% to 63.6% (vs 61.9% for full evaluation) while cutting scored executions 62.5% and GPU hours 44.2%, with the ablation without behaviour state at 49.7%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation combines-with AG-20261218-09.
- 2026-12-11: created from bulletin 2026-12-11 (#7).
