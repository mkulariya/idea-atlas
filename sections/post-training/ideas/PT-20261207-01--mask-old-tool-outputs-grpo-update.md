---
id: PT-20261207-01
title: Mask old tool outputs at the GRPO update, and skip the next response's loss
tldr: Sample GRPO trajectories with full context, then hide each earlier tool result at update time and drop the loss on the response that followed it, so agents work under truncated history.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, rlvr, harness-coupling, distribution-shift, credit-assignment, agent-fine-tuning]
aliases: [VeilGRPO, observation-masked GRPO, C10, mask-and-filter GRPO]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 78
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.05497', title: 'VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents', role: origin}
related:
- {id: AG-20261123-06, rel: alternative-to}
- {id: PT-20261204-09, rel: combines-with}
- {id: PT-20261218-07, rel: alternative-to}
superseded_by: null
---

## Summary

Production agents usually run on a compressed view of their own history, because context managers truncate long tool outputs or drop old turns, yet multi-turn GRPO trains the policy with every tool result visible. VeilGRPO leaves rollouts unchanged and changes only the update: each earlier tool observation is independently replaced with a placeholder with probability 0.1 when the training prompt is built, and the loss is zeroed on the response that immediately followed each hidden observation, because that action was produced from evidence the model can no longer see. On WebShop with Qwen3.5-4B, keeping only the latest turn's observation gives 4.60% success under full-observation GRPO and 43.87% under the masked-update method (3-seed mean), with turn-limit exhaustion falling from 86.87% to 15.47% and adjacent repeated calls from 59.40% to 13.20%. ALFWorld under a setting that also deletes older responses moves from 16.42% to 63.43%. Masking alone lifts WebShop but drops below the baseline on all eight ScienceWorld conditions, and adding the filter beats masking alone by 41.66-42.33 points there, so the two parts are needed together. Full-observation performance also improves slightly: 1.40 points on WebShop, 2.33 on ScienceWorld and 0.22 on DeepSearch-MH. Use it when you train with GRPO-style outcome RL and will deploy behind truncation, summarisation or a token budget on tool outputs, and evaluate under at least three degraded settings rather than clean context only. The caveats are scope: Qwen3.5 4B and 9B, 100 updates, few environments, programmatic perturbations rather than real context managers, and a 4.60% baseline that looks like a degenerate looping policy, so part of the headline gain is a removed pathological failure.

## Detail

### Problem

Production agents rarely see their full history. Context managers truncate long tool outputs, drop old turns, or replace them with summaries. Standard multi-turn GRPO (Group Relative Policy Optimization, which scores each sampled trajectory against the other trajectories drawn for the same task) trains the policy with every tool result visible. At deployment the same policy is run on a degraded view of its own history, and it was never optimised for that.

The authors measure how bad this is. Under full-observation GRPO on WebShop (a simulated shopping task), a Qwen3.5-4B agent that keeps only the latest turn's observation succeeds on 4.60% of tasks (3-seed mean). It loops: 86.87% of its episodes exhaust the turn limit and 59.40% contain adjacent repeated calls. A team that trains an agent and then ships it behind a context-compression layer can lose almost all of its success rate without noticing, because the usual evaluation uses full context.

### Mechanism

**Multi-turn agent RL.** The policy produces a response (reasoning plus a tool call), the environment returns an observation, and this repeats until the episode ends with a reward (task success).

**GRPO advantage.** For each task the policy samples a group of trajectories (8 here). A trajectory's advantage $A$ is its reward relative to the group, so successful trajectories get positive $A$ and failed ones negative $A$. Every response token in a trajectory is pushed up or down by that one trajectory-level number.

**Observation masking.** Replacing a tool result in the prompt with a placeholder, as if the context manager had dropped it.

**Likelihood ratio and gradient.** The update raises $\log \pi_\theta(y\mid c)$ for response $y$ given context $c$, weighted by $A$. If $c$ is changed after the fact, the update teaches the model to produce $y$ from the changed context.

The method has two changes to GRPO. Rollouts are unchanged and need no extra environment interaction.

1. **Sample with full context.** Roll out the group of trajectories as usual and compute group-relative advantages from task rewards.
2. **Mask at update time.** When building the training prompt for each response, hide each earlier tool observation independently with probability $p$ (the paper's main setting is $p=0.1$), replacing it with a placeholder. The target response tokens stay as they were sampled.
3. **Filter the next response.** If an observation was masked, the response that immediately followed it was produced *because of* that observation. With the observation hidden, a successful trajectory's positive advantage would reinforce an action that now has no visible basis, teaching the model to guess. So those responses are excluded from the loss.
4. **Update as usual** with the remaining tokens.

Settings reported: Qwen3.5-4B (and 9B on WebShop), 8 trajectories per task, 16 tasks per batch, 100 updates, learning rate $10^{-6}$, final checkpoint evaluated with temperature 0. The authors name the full method C10 (masking plus filtering at $p=0.1$).

A gradient decomposition in the paper splits the masked-view update into the full-context update plus a term driven by the score difference $\delta v_u=\nabla_\theta[\log\pi_\theta(y_u\mid\tilde c_u)-\log\pi_\theta(y_u\mid c_u)]$ between masked context $\tilde c_u$ and full context $c_u$. Responses whose basis was removed ("exposed" tokens) account for 6.5%-60.5% of nonzero-advantage retained tokens but cause a relative gradient change of 0.43-1.58, and the gradient cosine between the two views on those tokens is only 0.17-0.28. That is the quantitative reason to filter them.

### Why it works

Masking alone supplies the signal "act well when history is missing", but it also poisons the update: for the response right after a hidden observation, the advantage says "this was good" while the evidence for it is gone. Filtering removes exactly those targets. The two pieces are complementary: masking creates the degraded contexts, filtering keeps the reward credit pointed at actions that are justified by what the model can see.

The authors report that agents trained this way stop looping. My read: the policy is being trained on the distribution of contexts it will meet at inference (partial history), which is plain train-test matching, and the filtering step is the part that stops this from backfiring.

### Evidence

**Setup.** Four environments (WebShop, ALFWorld, ScienceWorld, DeepSearch multi-hop QA), Qwen3.5-4B, plus 9B on WebShop. Baseline A is full-observation GRPO. Evaluation perturbations are applied independently of training: E70H masks 70% of old observations; T3 and T1 keep only the latest three turns or one turn of observations; W1 also deletes older responses; B05K caps tool outputs at 500 tokens; S1 replaces old observations with summaries (a form never seen in training).

**Headline numbers (authors report).**
- WebShop T1, 3-seed mean success: 4.60% (A) to 43.87%. Difference interval $[36.00, 42.53]$ points; per-seed gains 39.8, 42.2, 35.8 points.
- ALFWorld W1: 16.42% to 63.43%, interval $[38.06, 55.97]$ points.
- Full observation: C10 exceeds A by 1.40 (WebShop), 2.33 (ScienceWorld) and 0.22 (DeepSearch-MH) points on 4B. On 9B WebShop, 45.20% to 52.40%, interval $[3.6, 10.8]$ points.
- On WebShop tasks that both A and C10 solve with full observation, under T1 A still solves 0.00%, 5.98%, 23.16% (three seeds) against 82.56%, 85.87%, 87.01% for C10, so the gap is not due to full-observation ability.

**Ablation (Figure 2, WebShop 4B).** Masking alone (M10) lifts T1 from 4.60% to 38.40%, but on ScienceWorld M10 falls below A in all eight conditions. Adding filtering (C10) reverses this: C10 beats M10 by 41.66-42.33 points on ScienceWorld. Filtering alone (S10) is beaten by C10 on WebShop T1, B05K, S1 by 27.60, 23.13, 24.14 points.

**Masking rate.** On WebShop seed 2, T1 success is 12.4%, 44.4%, 20.8% for $p=0.05, 0.1, 0.2$, so robustness is not monotonic in $p$.

**Behaviour.** On WebShop T1, turn-limit exhaustion drops from 86.87% to 15.47% and repeated adjacent calls from 59.40% to 13.20%.

### Limitations and open questions

The authors test Qwen3.5 4B and 9B only, 100 updates, and a few environments; ALFWorld full-observation performance has an exception noted in the paper. Perturbations are programmatic, not real production context managers. Training seeds are three on WebShop; other settings have fewer. The method gives a mild full-observation gain, but a masked-context specialist might lose some capacity on tasks where every old observation matters.

My read: the 4.60% baseline looks like a degenerate looping policy rather than a smooth degradation, so the headline gain is partly "removing a pathological failure". The more transferable evidence is the ablation (masking and filtering only work together) and the S1 result, because summaries were never in training. I would not trust the numbers on harder tasks until they are repeated on a larger model.

### How to apply

**When:** your agent will run behind truncation, summarisation or a token budget on tool outputs, and you train it with GRPO-style outcome RL.

**Steps:**
1. Keep rollout code as is. Store which turns each trajectory contains.
2. When tokenising the training batch, for each non-final observation draw $m\sim\text{Bernoulli}(p)$ with $p=0.1$ and replace it with a placeholder string.
3. Set the loss mask to zero for the response immediately after each masked observation.
4. Evaluate under at least three degraded-context settings (latest turn only, 500-token tool budget, summaries) plus clean.

**Pitfalls:** do not mask and still train on the following response; with high $p$ you remove many training targets (the paper shows $p=0.2$ is worse than $0.1$ on one seed). Roughly 27-29% of retained nonzero-advantage targets in the authors' runs sat in a degraded context.

**Smallest experiment:** take an existing GRPO config, add the two lines for masking and loss filtering, train 100 updates, and compare success under a "latest observation only" evaluation against the unmodified run on one environment.

Assessment: Try in an experiment. Cheap, well-ablated change with large reported gains under degraded context, though shown on small models and few environments.

### Connections

Closest prior work is ordinary GRPO for agents (the paper cites search-agent and tool-use RL work) and context-management methods that act at inference. Dropout-style or masked-context training is a familiar idea in general. The specific contribution is the pairing: sample once under full context, mask only at the update, and remove the response after each masked observation from the loss, with a gradient argument for why the second part is needed. No extra rollouts are required.

**Connections.** Idea 2 shows harness choice (tool-definition size, subagents) changes what agents see and cost; VeilGRPO is the training-side answer when a harness compresses history. Idea 5 (PreVision) writes forecasts into reasoning, which also reduces dependence on the latest raw observation. It combines naturally with any group-relative method, and contrasts with approaches that learn to summarise memory with RL.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents](https://arxiv.org/abs/2612.05497) — Masking earlier observations at GRPO update time plus dropping the loss on the response after each masked observation lifts WebShop success under latest-turn-only observation from 4.60% to 43.87% and ALFWorld from 16.42% to 63.43%, while masking alone falls below the baseline on all eight ScienceWorld conditions.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation alternative-to PT-20261218-07.
- 2026-12-07: created from bulletin 2026-12-07 (#1).
