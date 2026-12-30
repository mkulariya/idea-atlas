---
id: PT-20261203-07
title: Soften teacher pressure on tokens the student already gets right during on-policy distillation
tldr: Selective Self-Anchoring caps the teacher's negative reward at conflicting tokens inside the student's correct rollouts, so on-policy distillation stops erasing problems the student already solved.
section: post-training
also_in: []
subtopic: distillation
type: method
tags: [on-policy-distillation, teacher-student, kl-divergence, catastrophic-forgetting, rlvr, credit-assignment]
aliases: [SSA, Selective Self-Anchoring, bounded teacher penalty, self-anchored on-policy distillation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 2, actionability: 5, surprise: 3}
power: 75
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.01081', title: Student Decisions Also Matter in On-Policy Distillation, role: origin}
related:
- {id: PT-20261123-05, rel: alternative-to}
- {id: PT-20261126-06, rel: alternative-to}
- {id: PT-20261210-06, rel: has-variant}
- {id: PT-20261228-01, rel: alternative-to}
- {id: PT-20261230-03, rel: alternative-to}
superseded_by: null
---

## Summary

On-policy distillation trains a student toward the teacher on its own rollouts by minimising token-level reverse KL, whose implicit per-token reward log(pi_T/pi_S) is unbounded below, so a token the teacher dislikes can be suppressed without limit even when it contributed to a correct answer. The paper reports an overlooked cost: the fraction of questions the student solved before distillation and fails afterwards is non-zero and persists as the teacher grows, with a Qwen3-1.7B student showing lower benchmark accuracy from a 32B RL teacher than from an 8B one. Selective Self-Anchoring (SSA) adds a trajectory gate, applying anchoring only when the verifiable reward is positive, and a token conflict test, delta_t = log pi_S(y_t) - log pi_T(y_t) > 0, which flags tokens the student rates above the teacher. On at-risk tokens it replaces the reward with -tau*delta_t/(delta_t+tau), a penalty that grows with conflict but never exceeds tau in magnitude, while every other token keeps its plain on-policy distillation reward; the update uses the stop-gradient of this reward. Across seven math benchmarks, teacher scaling (4B/8B/32B) and student scaling (4B/8B), SSA gives the highest average accuracy on avg@12 and modal@12 against OPD, ExOPD, Uni-OPD and OPDVR, and its degradation rate falls faster over training than OPD's. Ablations show the trajectory gate matters most and that a fixed coefficient of 1, which fully blocks the teacher at any conflicting token, also hurts. Use it when you distil from an RL-trained teacher with a verifiable reward and the student already solves a meaningful share of problems, tracking solved-before/failed-after next to accuracy; the caveats are math-only, Qwen3-only evidence, a single sampling temperature, and per-benchmark table values the source does not quote.

## Detail

### Problem

On-policy distillation (OPD) is popular as a way to transfer an RL-trained teacher's behaviour to a smaller student. The paper reports an overlooked cost: the fraction of questions the student solved before distillation but fails afterwards is non-zero, and it persists as the teacher gets larger (Qwen3-1.7B student, RL-enhanced teachers of 4B, 8B and 32B). Distillation is meant to add capability, so silently erasing existing capability is a real regression, and a bigger teacher does not fix it: the authors observe diminishing returns, with the 32B teacher giving lower benchmark accuracy than the 8B one.

### Mechanism

In **on-policy distillation** the student $\pi_S$ samples a response $y$ and is trained to minimise the token-level **reverse KL** (a divergence that heavily penalises putting probability where the teacher $\pi_T$ puts little) to the teacher on its own rollouts:

$$\mathcal{L}_{\mathrm{OPD}}=\mathbb{E}_{y\sim\pi_S}\Big[\sum_t \mathrm{KL}\big(\pi_S(\cdot\mid c_t)\,\|\,\pi_T(\cdot\mid c_t)\big)\Big],$$

where $c_t$ is the prompt plus tokens before position $t$. Its gradient is a policy gradient with an implicit per-token reward $r_t=\log\frac{\pi_T(y_t\mid c_t)}{\pi_S(y_t\mid c_t)}$: positive where the teacher likes the sampled token more than the student does, negative where less. **avg@12** is mean accuracy over 12 samples; **modal@12** is the accuracy of the most frequent answer.

The negative reward is unbounded: $r_t\to-\infty$ as $\pi_T(y_t\mid c_t)\to0$. On a trajectory the student solved, every token contributed to a correct outcome, so suppressing a token the teacher dislikes can erode competence. SSA adds two selectors.

**Trajectory gate.** Let $R\in\{0,1\}$ be the verifiable reward. Anchoring applies only if $R>0$. Incorrect trajectories use plain OPD.

**Token conflict.** On gated trajectories define $\delta_t=\log\pi_S(y_t\mid c_t)-\log\pi_T(y_t\mid c_t)$. A token is at risk if $\delta_t>0$ (the teacher assigns it lower probability than the student does).

**Adaptive anchoring.** With temperature $\tau>0$ (default 1),

$$\beta_t=\frac{\delta_t}{\delta_t+\tau},\qquad \tilde r_t=r_t+\beta_t\delta_t=-\frac{\tau\,\delta_t}{\delta_t+\tau}.$$

The penalty on an at-risk token saturates: it grows with conflict but never exceeds $\tau$ in magnitude, and the direction is never reversed. Other tokens keep $\tilde r_t=r_t$. The policy-gradient update uses $\mathrm{sg}(\tilde r_t)$ (stop-gradient) in place of $r_t$.

```
for each rollout y with reward R:
  for t in tokens:
    delta = log pS(y_t) - log pT(y_t)
    if R > 0 and delta > 0: r_t = -tau*delta/(delta+tau)
    else: r_t = -delta
  update student with sum_t r_t * grad log pS(y_t)
```

**Setup.** Teachers are Qwen3 models first RL-trained with GRPO for 3 epochs; students are Qwen3-Instruct models; 3 epochs of distillation on DAPO-Math-17K (or DeepMath Level-6) with thinking mode off.

### Why it works

The authors' framing is credit assignment: on correct trajectories, the distillation reward splits into a beneficial signal (teacher steers to better choices) and a threatening signal (teacher suppresses choices the student handles well). SSA localises the second kind by comparing the teacher with the student's current policy, then bounds it. The visualisations show strong conflicts at reasoning decision points such as the token 'Let' that introduces variable assignments.

The ablations support the design: removing the trajectory gate hurts most (anchoring on incorrect trajectories resists useful correction); a fixed coefficient of 1, which fully blocks the teacher at any conflicting token, also hurts; pulling back to the original model ('KL-to-orig') underperforms because it ignores capability gained during distillation. My read: the saturating form is a smooth version of clipping the negative advantage, and the paper's ablation, not theory, is the evidence.

### Evidence

**Setup.** Seven benchmarks: AIME 2024, AIME 2025, AIME 2026, HMMT 2025, MATH-500, AMC 2023 and OlympiadBench (proofs excluded). Samples: 12 per problem at temperature 1.0. Baselines: OPD, ExOPD, Uni-OPD and OPDVR; the concurrent SPOD (Zhong et al., 2026) is adapted into the ablation.

The authors report that SSA gives the highest average accuracy among baselines on avg@12 and modal@12 across the teacher-scaling setting (Qwen3-1.7B student; 4B, 8B and 32B RL teachers) and the student-scaling setting (Qwen3-8B-RL teacher; 4B and 8B students), with larger gains for the same-architecture 8B student. Degradation rate starts similar to OPD but falls faster over training, and the acquisition rate (questions failed before and solved after) is also tracked. SSA is insensitive to $\tau$ across a wide range; very large $\tau$ drops performance.

The per-benchmark numbers sit in Tables 1 to 3, which came through without values in the text I had, so I cannot quote exact gains. Treat the size of the effect as not verified here.

### Limitations and open questions

Math reasoning only, Qwen3 models, teachers RL-trained by the authors, and reported tables I could not read numerically. The method needs a verifiable reward to gate trajectories, so it does not apply to unverifiable domains. 'Degradation' is measured at a single sampling temperature and avg@12. The idea that larger teachers hurt more is the authors' interpretation (distribution gap produces more at-risk tokens) and was not isolated.

My read: the update rule is cheap, but the case that bounded anchoring beats hard masking rests on one family and seven math benchmarks.

### How to apply

**When:** you run OPD from an RL-trained teacher with a verifiable reward, and the student already solves a meaningful fraction of problems.

**Steps:** (1) log per-token $\log\pi_S$ and $\log\pi_T$ on sampled rollouts; (2) compute $\delta_t$; (3) on correct rollouts, replace the reward on $\delta_t>0$ tokens with $-\tau\delta_t/(\delta_t+\tau)$; (4) track degradation (solved before, failed after) alongside accuracy.

**Defaults:** $\tau=1$. **Pitfalls:** very large $\tau$ hurt in the paper; do not anchor on incorrect rollouts.

**Smallest experiment:** on an existing OPD run, count the questions the student solved at step 0 and fails at the end; then rerun with the three-line change and compare that count and the final avg@12.

Assessment: Try in an experiment. A tiny change with sound motivation and a useful degradation metric, but I could not verify the headline numbers from the text.

### Connections

Closest prior work: OPD variants that refine the objective (reward extrapolation, reference models: ExOPD, Uni-OPD) or gate by outcome (OPDVR's ReLU gating of reward sign; counterfactual advantage weighting by Sabbaghi et al.; SPOD's masking of conflicting turn-level supervision in multi-turn agents). The authors say these either hard-clip, discarding useful signal, or do not target the student's own correct behaviour. SSA's difference is a soft, bounded, conflict-proportional attenuation applied only on correct trajectories.

**Connections.** Idea 1 uses a stronger on-policy self-distillation signal and could suffer the same erosion; SSA is a candidate add-on. My read: idea 2's finding that RL mainly chooses among tokens the base already offers hints that teacher-student conflicts sit at shared decision points, though neither paper tests this. It is an alternative to adding a KL-to-original penalty.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Student Decisions Also Matter in On-Policy Distillation](https://arxiv.org/abs/2612.01081) — SSA bounds the teacher's negative reward to -tau*delta/(delta+tau) on conflicting tokens inside correct rollouts and reaches the highest avg@12 and modal@12 among OPD, ExOPD, Uni-OPD and OPDVR on seven math benchmarks across 4B/8B/32B teachers and 4B/8B students, with degradation rate falling faster than OPD and a sensitivity to tau; per-benchmark values were not readable in the source text.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to PT-20261230-03.
- 2026-12-28: +relation alternative-to PT-20261228-01.
- 2026-12-10: +relation has-variant PT-20261210-06.
- 2026-12-03: created from bulletin 2026-12-03 (#7).
