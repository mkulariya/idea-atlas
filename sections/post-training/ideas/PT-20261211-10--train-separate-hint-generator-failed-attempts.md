---
id: PT-20261211-10
title: Train a separate hint generator on failed attempts, rewarded by hinted retries
tldr: A second model writes a reflective hint from the agent's failed attempt, is rewarded by whether the hinted retry succeeds, and keeps useful hints in memory; Search-QA rises 40.6% to 43.7% over RLSD.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, on-policy-distillation, teacher-student, rlvr, memory-systems, long-horizon-agents]
aliases: [EvoHint, learnable hint generator, reward-driven hint generator, reflective hint retry]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2026-12-11'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.15347', title: 'EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator', role: origin}
related:
- {id: PT-20261203-01, rel: variant-of}
- {id: PT-20261211-08, rel: alternative-to}
- {id: PT-20261215-06, rel: has-variant}
superseded_by: null
---

## Summary

Natural-language hints can steer an agent during RL, for example as extra privileged context for an on-policy self-distillation teacher, but fixed or LLM-written hints are not tuned to the agent's current mistakes and go stale as the policy changes, and on hard tasks no rollout succeeds so a teacher has nothing successful to condition on. EvoHint trains a separate hint generator that reads the task, the agent's own hint-free failed attempt and retrieved hints from a memory, and writes a short reflective hint that says what went wrong without giving the answer. The agent then retries the same task with the hint, and the generator is rewarded by the outcomes of those hint-conditioned attempts, so it is optimised for hints that help rather than hints that read well; effective hints are stored in a persistent memory and retrieved for later tasks, and generator and agent updates alternate. For the agent the paper supports reward-only GRPO over hint-conditioned and hint-free trajectories, or on-policy self-distillation in which a self-teacher sharing the agent's sampling-time parameters scores the agent's tokens given the hint, with optional rollout reuse that keeps the sampled probabilities and hint context. With RLSD as the agent objective, Search-QA average accuracy rises from 40.6% to 43.7% and WebShop from 75.2 to 83.2 Score and 57.0% to 62.6% accuracy for Qwen3-1.7B, and six maths benchmarks average 46.3% and 61.6% at 1.7B and 8B, +3.1 and +1.8 points over RLSD. Conditioning the generator on the attempt adds 3.4 Score and 1.6 accuracy points on WebShop, extending it to teacher scoring adds a further 7.4 and 4.0, and the learned generator beat a GPT-5.5 hint generator in a single run. Reach for it when many training tasks have no successful rollout and you already use a self-distillation objective, and test inference-time memory retrieval per task because frozen retrieval helped WebShop (+1.6 Score, +3.6 accuracy) but lowered Search-QA from 43.6% to 41.3% with six of seven datasets down. The main caveats are few-point gains, single-run ablations, models up to 8B, and no compute-matched comparison against longer GRPO or RLSD training.

## Detail

### Problem

Natural-language hints can steer an agent during RL training, for example as extra context for a "self-teacher" in on-policy self-distillation (OPSD). But a hint that helps a weak early policy may be useless or misleading for the same policy later, and fixed or LLM-written hints are not tuned to the agent's current mistakes. The agent also often has *no* successful rollout on hard tasks, so methods that use successful rollouts as teacher context have nothing to distil from.

The practical cost is wasted rollouts on tasks where nothing is learned. EvoHint tries to make the hint source adapt as the policy does.

### Mechanism

**RLVR / GRPO.** RL with verifiable rewards; GRPO compares rewards across a group of rollouts for the same task.

**On-policy self-distillation (OPSD).** The model acts as its own teacher: the same weights, given privileged extra context (such as a successful rollout or a hint), produce token-level targets for the student version that does not see that context. The paper uses RLSD and SDAR as such objectives.

**Reflective hint.** Guidance conditioned on the agent's own attempt: it says what went wrong and what to try, without giving the answer.

**Agent harness (as the paper uses the term).** The coupled system of an agent policy $\pi_\theta$, a separately trained hint generator $G_\phi$ and a persistent memory $\mathcal{M}$ of hints.

Three components are trained or maintained together.

1. The agent $\pi_\theta$ makes a hint-free attempt $\tau$ on task $x$ with outcome reward $R(\tau)$.
2. The hint generator $G_\phi$ takes the task, that hint-free attempt and retrieved hints from memory, and writes a reflective hint.
3. The agent retries the *same task* with the hint. The generator is rewarded by the outcomes of these hint-conditioned attempts, so it is optimised for hints that help, not hints that look good.
4. Effective hints are stored in the persistent memory $\mathcal{M}$ and retrieved for later tasks.
5. Generator and agent updates alternate. For the agent, the paper supports reward-only GRPO (hint-conditioned and hint-free trajectories both get ordinary outcome-based policy optimisation) or OPSD, where a self-teacher that shares the agent's sampling-time parameters and receives no gradients scores the agent's tokens given the hint. With "rollout reuse", the hint-conditioned attempts that evaluated the hint also join the agent's training batch, keeping their sampling-time probabilities and hint contexts.

Neither the hint generator nor the baseline teachers receive reference solutions. At evaluation the agent uses standalone inference, with no hints.

### Why it works

The authors' stated reason is that usefulness of a hint depends on the agent's current policy, so the generator should be trained on the *returns* of hint-conditioned attempts, which carry exactly that dependence. Conditioning on the agent's own attempt gives the generator information about the specific mistake.

The ablations are consistent with this (below). My read: the paper does not separate "hint quality improves" from "more diverse, better-rewarded rollouts enter training", especially when rollout reuse is on, so the mechanism is plausible but not isolated.

### Evidence

**Setup.** Search-QA and WebShop at three model sizes, six maths benchmarks at two sizes, Qwen3 models. Baselines include RLSD and SDAR; Table 2 reports means and standard deviations over three runs, while the ablation tables (4-6) are single runs.

**Results with RLSD as the agent objective.** For Qwen3-1.7B: Search-QA average accuracy 40.6% to 43.7%; WebShop Score 75.2 to 83.2; WebShop accuracy 57.0% to 62.6%. It improves over RLSD at all three sizes on both tasks. On six maths benchmarks, EvoHint averages 46.3% (1.7B) and 61.6% (8B), which is +3.1 and +1.8 points over RLSD, with the largest gains on AMC23 (+6.8) and AIME25 (+4.0) at 1.7B.

**Ablations (single run, WebShop).** Adding attempt conditioning to generator learning improves Score by 3.4 points and accuracy by 1.6 points; extending it to teacher scoring adds a further 7.4 Score points and 4.0 accuracy points, reaching 85.6 and 63.2%. The learned generator beat a GPT-5.5 hint generator in the single-run WebShop comparison; storing the generator's hints directly was competitive with having GPT-5.5 write the memory entries (+0.2 Score, +1.4 accuracy on WebShop).

**Mixed result.** Using frozen memory retrieval at inference helps WebShop (+1.6 Score to 87.2, +3.6 accuracy to 66.8%) but lowers Search-QA average accuracy from 43.6% to 41.3%, with six of seven datasets down.

### Limitations and open questions

Gains over RLSD are a few points; most ablations are single runs; the benchmarks are Search-QA, WebShop and maths with small models (up to 8B). The retrieval-at-inference result is negative on Search-QA. The comparison against GPT-5.5 as hint generator is a single run.

My read: a second model plus memory adds training cost and moving parts, and the paper's headline compares against RLSD rather than against a simple strong baseline such as longer GRPO training with matched compute. I did not see a compute-matched comparison.

### How to apply

Reach for it when many of your training tasks have no successful rollout and you already use a self-distillation objective.

1. Start from your existing RL or OPSD agent loop.
2. For each failed attempt, ask a small generator for a hint, retry with the hint, and use the retry's reward as the generator's reward.
3. Keep hints that led to success in a retrievable memory.
4. Train with the hint-free policy at inference; test with and without memory retrieval, because the paper found it task-dependent.

Smallest experiment: freeze the agent, train only the generator for a few hundred steps, and measure whether hint-conditioned success on held-out training tasks exceeds a fixed-prompt hint from a strong LLM.

Assessment: Watch. The idea is reasonable and gains are consistent across sizes, but they are a few points with mostly single-run ablations.

### Connections

Closest prior work in the paper: RLSD and SDAR (self-distillation with successful rollouts as privileged context), RISE (synthetic teacher by extrapolating RL training), VPD (teacher trained by variational EM) and SEED (policy generates hindsight skills, trained by SFT from a stronger LLM).

The difference is a *separate* hint generator trained by RL on hint-conditioned returns, conditioned on the agent's own attempt, with persistent memory. My read: the closest conceptual neighbour is SEED; what differs is the reward-driven generator.

**Connections:** idea 8 (TRACE) also targets tasks where all rollouts fail, but with the agent's own draft actions instead of a second model; idea 3 supplies the other kind of on-policy teacher signal from earlier answers on the same path.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](https://arxiv.org/abs/2612.15347) — Training a separate hint generator on the returns of hint-conditioned retries raised Qwen3-1.7B Search-QA average accuracy 40.6% to 43.7% and WebShop Score 75.2 to 83.2 over RLSD, with maths means +3.1 and +1.8 points at 1.7B and 8B.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: +relation has-variant PT-20261215-06.
- 2026-12-11: created from bulletin 2026-12-11 (#10).
