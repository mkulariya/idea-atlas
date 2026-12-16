---
id: PT-20261215-06
title: Rewarding lessons by the next attempt's verified progress teaches agents to learn from failure
tldr: VEL rewards the lesson tokens written after each attempt by the verifiable progress gained on the next attempt of the same task, normalized per transition, lifting p@3 over outcome-rewarded reflection baselines.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, rlvr, reward-shaping, credit-assignment, verifier, iterative-refinement, long-horizon-agents]
aliases: [VEL, Verifiable Experiential Learning, EGAR, experience-guided advancement reward, transition-wise advantage normalization]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 4}
power: 75
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.18128', title: 'VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents', role: origin}
related:
- {id: PT-20261211-10, rel: variant-of}
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261215-07, rel: combines-with}
- {id: PT-20261215-10, rel: alternative-to}
superseded_by: null
---

## Summary

Agents that retry a task should improve with each attempt, but RL methods that train the reflection reward it with the next attempt's final outcome, a coarse signal that gives no credit to a lesson that moved the agent from 20% to 80% of the task without finishing. VEL makes up to N=3 attempts at the same instance, passes only the written lesson to the next attempt, and gives lesson tokens the experience-guided advancement reward v^{n+1} - v^n, where v is a verifier's progress score in [0,1] read from environment state; action tokens keep a binary success reward. Advantages for lessons are normalized only among lessons written at the same transition n to n+1, since early and late lessons have different reward scales, and the objective is a masked GRPO sum with lambda=1. On MineSweeper p@3 reaches 88.3% (13.9 points above LaMer, 29.7 above RetroAgent) and on WebShop 94.5% against 89.1% for LaMer; ScienceWorld has the highest p@1 at 55.5% while some baselines lead VEL at p@1 elsewhere. Ablating the progress reward (binary difference) drops MineSweeper p@3 to 73.4%, using the next attempt's score alone drops it to 72.7%, and dropping transition-wise normalization drops it to 53.9%. Use it when you can retry tasks and score partial progress from environment state, and your deployment allows more than one attempt. The gains are multi-attempt gains on one 4B model in text environments with deterministic progress verifiers, and the authors report cross-task experience distillation as only an initial test.

## Detail

### Problem

Agents that retry a task should get better with each try, because a lesson from the last attempt tells them what to avoid. Reflexion-style prompting does this without training, and RL methods that train the reflection usually reward it with the final outcome of the next attempt: a coarse, binary signal that says nothing about whether *this* lesson helped, and gives zero credit to a lesson that moved the agent from 20% to 80% of the task without finishing.

For anyone training long-horizon agents on tasks with a progress measure (cells revealed, items bought, subgoals done), VEL offers a denser and more attributable signal.

### Mechanism

**GRPO** (group relative policy optimization): sample a group of $G$ attempts per task, and score each by how far its reward sits from the group mean, divided by the group's standard deviation. This relative score is the *advantage*.

**Experiential learning:** distilling reusable knowledge from past attempts. **p@k:** the share of task instances solved within $k$ attempts. **Verifier:** code that reads the environment state and returns a progress score, not an LLM judge.

**Credit assignment:** deciding which tokens in a trajectory deserve the reward. Here the tokens of the written lesson need credit that is separate from the action tokens.

**Cross-episode trial.** For a task $x$ the agent makes up to $N$ attempts at the same instance. Attempt $n$ is conditioned on the previous lesson, and after each attempt the same policy writes the next lesson:
$$\tau^n\sim\pi_\theta(\cdot\mid x,e^{n-1}),\qquad e^n\sim\pi_\theta(\cdot\mid x,\tau^n).$$
Here $\tau^n$ is the trajectory of attempt $n$ and $e^n$ the lesson, the *only* information passed to the next attempt, which makes it an information bottleneck and makes improvement attributable to it.

**Reward for the lesson (EGAR).** A verifier gives each attempt a progress score $v^n=\mathcal{V}(x,\tau^n)\in[0,1]$ computed from environment state. The experience-guided advancement reward is the change between consecutive attempts:
$$r^n_{\mathrm{EGAR}}=v^{n+1}-v^n\in[-1,1].$$
Positive means the lesson helped the next attempt advance; negative means it may have misled it. Action tokens get a binary success reward with the standard GRPO advantage.

**Transition-wise advantage.** Lessons written after the first attempt have less evidence but more room to improve than lessons written later, so the advantage is normalized only within lessons at the same transition $n\rightarrow n+1$ among the $G$ sampled trials:
$$A^n_{\mathrm{exp},g}=\frac{r^n_{\mathrm{EGAR},g}-\mu^n_{\mathrm{EGAR}}}{\sigma^n_{\mathrm{EGAR}}+\epsilon}.$$

**Objective.** A masked GRPO sum, $\mathcal{J}_{\mathrm{VEL}}=\mathcal{J}_{\mathrm{GRPO}}(\mathcal{Y}_{\mathrm{act}},A_{\mathrm{act}})+\lambda\sum_{n=0}^{N-2}\mathcal{J}_{\mathrm{GRPO}}(\mathcal{Y}^n_{\mathrm{exp}},A^n_{\mathrm{exp}})$, with $\lambda=1$.

**Setup values.** Qwen3-4B for all methods, $N=3$ attempts, group size $G=8$ (baselines use $G=24$ to match trajectories per update).

### Why it works

The authors' explanation: the difference term $v^{n+1}-v^n$ credits only advancement *beyond the previous attempt*, and the verifiable progress score credits partial progress even before the next attempt succeeds. Transition-wise normalization keeps the learning signal calibrated because early and late lessons have different reward scales.

They also observe that task execution and lesson writing improve together: on MineSweeper the share of lessons with positive EGAR rises from below 40% to about 75% and mean EGAR from nearly zero to around 0.5, even as p@1 improves. My read: this suggests the lesson channel is learning real content rather than leaning on weak first attempts.

### Evidence

**Setup.** Four text environments: MineSweeper, Sokoban, WebShop, ScienceWorld. Baselines: zero-shot, ReAct, Reflexion, PPO, RLOO, GRPO, GiGPO, and the experience-augmented RL methods LaMer and RetroAgent.

**Main results (authors report).**
- MineSweeper p@3 88.3%, which is 13.9 points above LaMer and 29.7 above RetroAgent. WebShop p@3 94.5% against 89.1% (LaMer) and 77.3% (RetroAgent). ScienceWorld has the highest p@1, 55.5%; on some benchmarks VEL slightly trails the leading baselines at p@1.
- Gain from first to third attempt (p@3 minus p@1): 40.6 (MineSweeper), 15.7 (Sokoban), 24.2 (WebShop), 21.1 (ScienceWorld) points, the largest on all four. Average relative improvement p@1 to p@3: 49.3% against 42.1% (LaMer) and 20.4% (RetroAgent).

**Transfer.** Trained only on MineSweeper and tested on ALFWorld: p@1 to p@5 gain of 33.6 points against 27.9 (GRPO) and 21.4 (RetroAgent); success rises from 35.7% at p@3 to 47.9% at p@5, beyond the three-attempt training horizon; cross-task experience transfer 37.18%, which is 7.69 above GRPO and 10.26 above RetroAgent.

**Ablations (MineSweeper p@3; full 88.3%).**
| Variant | p@3 |
|---|---|
| w/o verifiable progress (binary reward difference) | 73.4% |
| w/o difference term (next attempt's score alone) | 72.7% |
| w/o transition-wise advantage | 53.9% (gain 11.7; p@1 only 5.5 lower) |

The horizon analysis shows VEL keeping p@3 above 75% at every horizon; RetroAgent's gap to VEL widens from 1.7 points at horizon 2 to 60.4 at horizon 7.

### Limitations and open questions

The authors state three limits: training is primarily same-task cross-episode, and distilling experience across tasks is harder (cross-task transfer is only an initial test); multi-attempt training costs more than standard RL (they match the trajectory budget against baselines and let the agent stop once the task is solved); and experiments cover moderate-size models and a set of benchmarks, with no test of larger models, longer horizons or open-ended real-world tasks. Their ethics note adds that reusing experience can reinforce earlier errors.

My read: one 4B model and text-only environments with deterministic progress verifiers; a verifier of progress needs environment state, which many agent tasks lack. The normalization ablation is the most striking number (88.3 to 53.9) and deserves replication. VEL's p@1 is not always best, so gains are in multi-attempt settings only.

### How to apply

**When:** you train agents on tasks you can retry and can score partially (MineSweeper-like progress, shopping-cart completion, subgoal counts), and your deployment allows more than one attempt.

**Steps:**
1. Wrap the environment so one trial is $N=3$ attempts at the same instance, with a lesson as the only carried-over text.
2. Implement a verifier returning progress in $[0,1]$ from environment state.
3. Give action tokens binary success rewards and lesson tokens $v^{n+1}-v^n$.
4. Group-normalize lessons separately for each transition ($0\to1$, $1\to2$).
5. Start from $\lambda=1$ and the paper's $G=8$.

**Smallest experiment:** on one environment where you already have a partial-progress metric and a 4B model, compare (a) outcome-only GRPO with a lesson step, (b) the same with raw $v^{n+1}-v^n$ normalized across all positions, and (c) per-transition normalization; measure p@1 and p@3. Roughly the cost of one GRPO run per variant.

Assessment: Try in an experiment. The reward is simple and the ablations are large, but it rests on one 4B model, simple environments and a verifier you may not have.

### Connections

Closest prior work, as described by the authors: LaMer, which treats repeated attempts as meta-RL and optimizes the reflection with the outcome of the reflection-augmented episode, and RetroAgent, which stores hindsight reflections in memory and rewards them with a self-assessment derived from outcomes. Reflexion does the same loop without training. The new element is a *verifiable progress delta* as the reward for the lesson tokens, plus normalizing it per transition position.

Connections: shares the "verified progress, not final outcome" principle with idea 7's success-gated cost advantage and idea 10's gated process reward, but is the only one that credits a *lesson* by its downstream effect. It builds on GRPO and is an alternative to outcome-only rewards in idea 2's RLVR stage.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.18128) — Rewarding lesson tokens by the verified progress delta of the next attempt, normalized per transition, gave Qwen3-4B MineSweeper p@3 88.3% (13.9 points above LaMer) and WebShop p@3 94.5% (vs 89.1% LaMer); ablations fall to 73.4% without the progress verifier and 53.9% without transition-wise normalization.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: +relation alternative-to PT-20261215-10.
- 2026-12-15: +relation combines-with PT-20261215-07.
- 2026-12-15: created from bulletin 2026-12-15 (#6).
