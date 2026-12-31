---
id: PT-20261210-07
title: Predicting ordered state changes of successful rollouts is a cheap auxiliary agent-RL loss
tldr: 'OSCP adds a training-only auxiliary loss in agent RL: from the history, predict the ordered task-relevant state changes of a successful continuation, lifting ALFWorld success from 75.1% to 84.6% over GRPO.'
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: method
tags: [agent-rl, world-models, long-horizon-agents, auxiliary-loss]
aliases: [OSCP, ordered state-change prediction, state-diff auxiliary loss]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.13675', title: 'OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents', role: origin}
related:
- {id: PT-20261210-01, rel: alternative-to}
- {id: AG-20261207-05, rel: alternative-to}
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261211-03, rel: alternative-to}
- {id: PT-20261211-08, rel: alternative-to}
- {id: PT-20261231-02, rel: alternative-to}
superseded_by: null
---

## Summary

Agent RL such as GRPO learns from a single scalar reward at the end of a trajectory, so the intermediate observations and the way the environment actually changed are never part of the objective, which wastes information already present in the collected rollouts. OSCP adds a second, training-only loss: from the history so far, the same policy predicts the ordered list of task-relevant state changes that a successful trajectory went on to produce. Targets come from a deterministic per-environment projection over the structured state the environment already exposes (TextWorld facts, WebShop session state, ScienceWorld object tree) plus a diff between steps, written as a JSON list and capped at 1,024 tokens, so no learned model or annotation is needed. Only successful rollouts are used, with weighting so that tasks the policy already solves do not dominate, and the model is trained on L_GRPO + lambda * L_OSCP with teacher-forced cross-entropy; at inference nothing extra runs. On ALFWorld with Qwen2.5-7B-Instruct, success goes from 75.1% for GRPO and 78.1% for GRPO+PaW to 84.6% for GRPO+OSCP, with smaller gains on WebShop and ScienceWorld and about 40.6% fewer samples to reach 40% training success on ScienceWorld. The ablations locate the gain in the target design: full snapshot sequences reach 74.6%, unordered changes 79.1%, and adding failed trajectories 76.1%. Use it when you train an agent with RL in an environment that exposes structured state or a log of what changed; the main caveat is that it needs a hand-written projection per environment and does not directly cover environments with no structured state, such as agentic coding, and gains shrink where the baseline is already at ceiling.

## Detail

### Problem

Agent RL (GRPO and relatives) learns from one scalar reward at the end of a trajectory. Intermediate observations are context, but the objective never asks the policy to anticipate how the environment will change. When environment interactions are limited, that wastes information already sitting in the rollouts. Prior auxiliary methods predict the next textual observation, which carries incidental content and covers only one transition of a long-horizon task.

### Mechanism

**GRPO.** Samples a group of rollouts per task and uses each rollout's reward minus the group mean as its advantage.

**Auxiliary loss.** An extra training objective on the same parameters that is dropped at inference.

**State projection.** In each environment the authors use a deterministic program $\phi_e$ over the structured state the environment already exposes (TextWorld facts in ALFWorld, the session state in WebShop, the object tree and goal objects in ScienceWorld) to keep only task-relevant facts $F_t$. A change operator $\Delta_e$ yields the change $\delta_t$ between steps.

**PaW.** The auxiliary environment-prediction baseline the paper compares with.

**ALFWorld, WebShop, ScienceWorld.** Text-based household, shopping and science-lab agent benchmarks.

Each policy-update iteration:

1. Collect $G$ rollouts per task with the current policy and compute the usual GRPO loss on all of them.
2. From the **successful** rollouts only, take several interaction steps $t$ as starting points. For each, build a query $q_t=\text{Format}(h_t, I_{trace})$: the history so far plus a fixed prediction instruction.
3. The target is the ordered list of changes from step $t$ to the end of the successful trajectory:
$$Y_t^\tau=\text{Serialize}\big(\text{Events}[\delta_t,\ldots,\delta_{T-1}]\big)$$
Steps with no recorded change are dropped; the rest stay in the order they occurred and are written as a JSON list. For "put a cool apple on the counter", the target from step 0 lists picking up, cooling and placing the apple.
4. Weight candidates so tasks the policy already solves in most rollouts do not dominate; sample at most $M$ eligible samples per iteration.
5. Train the same model with teacher-forced cross-entropy on the target tokens only, and minimise $\mathcal L_{GRPO}+\lambda\mathcal L_{OSCP}$. If no eligible samples exist the auxiliary term is zero.
6. At inference the policy acts as normal; no extra computation.

Targets come from programs over the environment's own state, so no learned model or annotation is needed. Targets are capped at 1,024 tokens.

### Why it works

The authors' account: an action changes only a few task-relevant facts, so predicting the *changes* removes the redundancy of next-observation text and of full snapshots; predicting them *in order* captures how the task progresses (an object must be held before it is cleaned, transformed before it is placed); and using only successful trajectories means every target describes a continuation that actually completes the task.

The ablations are consistent with this account: the full snapshot sequence copies much of the previous snapshot and its long targets can exceed the 1,024-token limit, so the changed facts become a small part of the loss.

My read: this is a long-horizon, goal-directed supervision signal that is nearly free, since the environment already tells you which facts changed.

### Evidence

**Setup.** Qwen2.5-7B-Instruct and Qwen3-8B; GRPO, with GiGPO and PPO in a separate comparison; baselines GRPO and GRPO+PaW, plus training-free Direct Prompt, ReAct and Reflexion. ALFWorld success on 134 unseen tasks.

| Qwen2.5-7B-Instruct, ALFWorld | Success |
| --- | --- |
| GRPO | 75.1% |
| GRPO + PaW | 78.1% |
| GRPO + OSCP | 84.6% |
| GiGPO / + OSCP | 90.3% / 92.5% |
| PPO / + OSCP | 66.4% / 76.9% |

WebShop (Qwen2.5-7B): OSCP improves score and success over GRPO by 6.6 and 5.8 points. ScienceWorld: over GRPO by 3.9 and 10.3 points in score and success. With Qwen3-8B, OSCP is best on ScienceWorld (62.1 score, 71.8% success) and WebShop (87.8, 79.3%); on ALFWorld all three methods are near ceiling (96.8%, 97.3%, 97.5% for GRPO, PaW, OSCP).

**Sample efficiency (ScienceWorld, three seeds).** 40% training success reached at update 79 for OSCP vs 133 for GRPO, 40.6% fewer samples.

**Ablations (ALFWorld, Qwen2.5-7B).** Complete snapshot sequence (FullStates) 74.6%. Sorting changes so order is lost (Canon) 79.1%, 5.5 points below OSCP. Net change only 76.4%. Horizon: $H=1$ 71.4%, $H=3$ 76.9%, $H=5$ 79.1%, full 84.6%. Adding failed trajectories 76.1%, 8.5 points below success-only OSCP.

**Overhead.** Auxiliary batch build and update take about 7% of the mean OSCP iteration (153.2 s); that iteration is 14.4% shorter than GRPO's 178.9 s.

### Limitations and open questions

**Authors' limits.** Needs an environment-specific projection from structured state into task-relevant facts; it does not apply directly to environments that expose no structured state (they name agentic coding as future work).

**My read.** Evaluated on three text environments, two models of one size class. Gains are small where the baseline is at ceiling (Qwen3-8B on ALFWorld). A tuning of $\lambda$ appears only in an appendix I did not read. A single success-only target means tasks with no successful rollouts in a batch get no auxiliary signal.

### How to apply

**When:** you train an agent with RL in an environment that exposes structured state or logs of what changed.

**Steps.**
1. Write a projection that maps environment state to the few facts the task cares about, and a diff over steps.
2. After each rollout batch, keep successful trajectories; sample several start steps from each.
3. Serialise the ordered diffs from each start to success as the target; cap the target length.
4. Add a cross-entropy term on the same model with weight $\lambda$ (tune it); weight tasks so easy ones do not dominate.
5. Do not include failed trajectories.

**Pitfall.** Full snapshots or unordered changes weaken the gain.

**Smallest experiment.** On a small text environment, run GRPO with and without the auxiliary term for three seeds and count rollouts to reach a fixed training success.

Assessment: Try in an experiment. Cheap auxiliary loss with consistent gains on three environments and a clear ablation of target design, limited to environments with structured state.

### Connections

Closest named prior work: PaW and related next-observation or world-model auxiliary prediction methods. The difference: targets are task-relevant *changes*, kept in *temporal order*, covering the whole continuation to success, built only from successful rollouts.

**Connections.** Idea 1 (ForeAct) is an independent group's answer to the same question: use training-time prediction of the future to shape agent representations, with no inference cost. ForeAct predicts future action sketches with teacher-sampled branches; OSCP predicts environment state changes from the agent's own successful rollouts. They combine in principle (action-side and state-side future signals). Idea 4 (OfficeRL) is the pattern of using environment-side structure for training signal. An alternative to process reward models, which supervise steps instead.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](https://arxiv.org/abs/2612.13675) — Adding an ordered state-change prediction loss to GRPO raises ALFWorld success from 75.1% to 84.6% (Qwen2.5-7B), with smaller gains on WebShop and ScienceWorld, while full-snapshot (74.6%) and unordered-change (79.1%) targets fall well short.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to PT-20261231-02.
- 2026-12-11: +relation alternative-to PT-20261211-08.
- 2026-12-11: +relation alternative-to PT-20261211-03.
- 2026-12-10: created from bulletin 2026-12-10 (#7).
