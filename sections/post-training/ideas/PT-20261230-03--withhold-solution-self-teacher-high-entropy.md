---
id: PT-20261230-03
title: Withhold the solution from the self-teacher at high-entropy reasoning forks
tldr: In on-policy self-distillation, routing supervision by teacher entropy — solution-conditioned teacher only at confident lock tokens, softened solution-free teacher at uncertain forks — turns accuracy loss into gains.
section: post-training
also_in: []
subtopic: distillation
type: method
tags: [on-policy-distillation, teacher-student, distillation, reasoning-training, entropy, exploration-exploitation, privileged-information, kl-divergence]
aliases: [FS-OPSD, fork-lock self-distillation, fork/lock routing, entropy-gated self-teacher]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 75
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.42611', title: 'When to Use the Solution: Preserving Exploration in On-Policy Self-Distillation for Reasoning Models', role: origin}
related:
- {id: PT-20261228-01, rel: alternative-to}
- {id: PT-20261123-05, rel: alternative-to}
- {id: PT-20261203-07, rel: alternative-to}
superseded_by: null
---

## Summary

On-policy self-distillation gives dense token-level supervision from a frozen copy of the same model shown a worked solution, but it lowers accuracy on thinking models: in Table 1 it falls below base on all five tested models, by up to 6.67 points, because the solution-conditioned teacher pushes every uncertain step onto the solution's path and removes the exploration thinking models rely on. Measuring 60 Qwen3-4B thinking rollouts (92,160 positions), the authors find that adding the solution changes the teacher's top-1 token at 43.5% of high-entropy forks but only 0.86% of low-entropy locks. FS-OPSD classifies each position by the top-3 entropy of the solution-free teacher: at forks it uses the solution-free teacher softened with temperature 1.5, at locks the solution-conditioned teacher, at neutral states the solution-free teacher, then truncates the target to the top 20 tokens and trains with JSD. Lock-only admission covers 69.3% of positions while admitting only 6.5% of top-1 disagreements between the two teachers. FS-OPSD beats vanilla OPSD and the base model on all 15 model-benchmark pairs across five models (Qwen3-4B three-benchmark average 61.39 vs base 59.65 and vanilla OPSD 53.13) on AIME 2024, AIME 2025 and HMMT 2025 at avg@16, and a science transfer run shows the same ordering. Use it when self-distilling into a thinking model with reference solutions, paying one extra teacher forward pass per rollout; thresholds were tuned on Qwen3-4B, gains over base are modest (up to 2.36 points), and the benchmarks are small.

## Detail

### Problem

On-policy self-distillation (OPSD) is an attractive post-training recipe: the student samples its own reasoning, and a frozen copy of the same model that has also been shown a worked solution provides token-level targets. It gives dense supervision without a bigger teacher and without the train-inference mismatch of off-policy distillation. But several groups, and this paper, find that vanilla OPSD **lowers** accuracy on thinking models. In Table 1 it lowers average accuracy on all five models tested, by up to 6.67 points. Thinking models rely on exploring alternatives, verifying and self-correcting. A teacher that already knows the answer pushes every uncertain step toward the solution's path, which removes that exploration.

### Mechanism

**On-policy distillation.** The student generates trajectories; a teacher scores the student's own prefixes and the student is trained to match the teacher's next-token distribution at those prefixes.

**Privileged self-teacher.** The same frozen checkpoint, given extra information (here the worked solution $z$) that the student does not see.

**Top-3 entropy $H_3$.** Entropy of the teacher's next-token distribution renormalized over its three most likely tokens. It measures how strongly the leading candidates compete. $N_{\text{eff}}=\exp(H_3)$ is the effective number of competing candidates.

**JSD.** Jensen-Shannon divergence, a symmetric mix of forward and reverse KL.

**avg@16.** Accuracy averaged over 16 samples per problem.

At every student-visited prefix $s_t$ the frozen self-teacher produces two distributions: $q_0(\cdot\mid s_t)$ from problem and prefix only, and $q_z(\cdot\mid s_t, z)$ with the solution $z$ added. Vanilla OPSD minimizes

$$\mathcal{L}_{\text{OPSD}}=\mathbb{E}\Big[\tfrac{1}{T}\textstyle\sum_t D\big(\mathrm{sg}[q_z(\cdot\mid s_t,z)]\,\|\,p_\theta(\cdot\mid s_t)\big)\Big],$$

where $p_\theta$ is the student, $D$ a divergence and $\mathrm{sg}$ stop-gradient. FS-OPSD changes the target per token.

1. **Classify the state** with $h=H_3(q_0)$: **fork** if $\exp(h)>2$ (more than two effective candidates), **lock** if $h\le\tau_{\text{lock}}=0.22$, **neutral** otherwise.
2. **Source selection.** Use $q_0$ at forks and neutral states; use $q_z$ only at locks.
3. **Target reshaping.** At forks apply temperature $T_f=1.5$ to soften the target so competing candidates stay competitive; use temperature 1 elsewhere. Temperature keeps the ranking, so $q_0$'s preferred token stays first.
4. **Truncate.** Keep the top $k=20$ tokens of the chosen source and renormalize, to stop softening from moving mass to the vocabulary tail.
5. **Train** with JSD between this target $q_t^\star$ and the student.

Training data: 15,000 math problems with worked solutions from an OpenThoughts math subset.

### Why it works

The authors' diagnosis is measured, not assumed. On 60 Qwen3-4B thinking rollouts (92,160 positions), adding the solution changes the teacher's top-1 token at 43.5% of forks, 19.5% of neutral states and only 0.86% of locks. So at locks the privileged teacher agrees on *what* to say and mostly sharpens *how much*, which is safe dense signal. At forks the solution overrides genuine branching decisions: the student is trained to jump to the solution's branch instead of considering alternatives, which over training collapses the exploration that thinking models depend on. Lock-only admission still covers 69.3% of positions while admitting only 6.5% of all top-1 disagreements between $q_0$ and $q_z$, so most of the dense signal is kept and most of the harmful overrides are dropped.

### Evidence

Five thinking models (Qwen3-4B, Qwen3-8B, DeepSeek-R1-Distill-Qwen-7B, DeepSeek-R1-Distill-Llama-8B, GLM-Z1-9B), AIME 2024, AIME 2025 and HMMT 2025, avg@16 in thinking mode (Table 1). Average across the three benchmarks:

| Model | Base | Vanilla OPSD | FS-OPSD |
|---|---|---|---|
| Qwen3-4B | 59.65 | 53.13 | 61.39 |
| Qwen3-8B | 62.78 | 56.11 | 63.19 |
| DS-R1-Distill-Qwen-7B | 38.40 | 36.94 | 40.76 |
| DS-R1-Distill-Llama-8B | 30.21 | 29.52 | 32.36 |
| GLM-Z1-9B | 55.69 | 51.60 | 57.29 |

FS-OPSD beats vanilla OPSD and the base model on all 15 model-benchmark pairs. Vanilla OPSD falls below base by 25% of training and stays there; FS-OPSD checkpoints almost all stay above base, so the gain does not depend on checkpoint picking.

**Ablations** on Qwen3-4B (Table 3, average): using $q_z$ at forks 56.88; $q_0$ everywhere 59.03; $q_0$ at forks and $q_z$ at neutral and locks 58.68; random routing with the same per-sequence counts 57.15; full FS-OPSD 61.39. JSD beats forward and reverse KL, though all three beat base. A science transfer run (Qwen3-4B on 10,000 MegaScience examples; GPQA-Diamond, MMLU-Pro, UGPhysics) shows the same ordering: vanilla OPSD below base, FS-OPSD above both on average.

### Limitations and open questions

Math and science only, models up to 9B, and gains over base are modest (up to 2.36 points average). Thresholds ($\tau_{\text{lock}}=0.22$, $T_f=1.5$, $k=20$) were tuned on Qwen3-4B traces; the paper reports sensitivity studies but transfer to very different models is not guaranteed. Results are averages of 16 samples on small benchmarks (AIME has 30 problems per year), so a 1-point change is a few problems. Comparisons to RL baselines such as GRPO with the same compute are not in the main table.

My read: the most solid result is the negative one: vanilla OPSD hurts thinking models. The positive gains over base are small; the main practical value is making self-distillation safe to use, then combining it with RL.

### How to apply

Use this if you do on-policy (self-)distillation into a thinking model with access to reference solutions.

1. Compute $q_0$ and $q_z$ with the frozen teacher on each student rollout (two forward passes; cache them).
2. Route per token by $H_3(q_0)$: fork if $\exp(H_3)>2$, lock if $H_3\le 0.22$.
3. Use $q_0$ softened to $T=1.5$ at forks, $q_0$ at neutral, $q_z$ at locks; truncate to top-20 and renormalize; train with JSD.
4. Log the fraction of positions per regime and the top-1 disagreement rate; expect roughly two-thirds locks.

Cost: one extra teacher forward pass per rollout versus vanilla OPSD. **Smallest experiment:** run vanilla OPSD and FS-OPSD for a few hundred steps on 2-5K solved problems with a 4B thinking model and compare avg@16 on a held-out set at several checkpoints. If vanilla drops below base and FS-OPSD does not, adopt it.

Assessment: Try in an experiment. A cheap, well-diagnosed fix that turns harmful self-distillation into a small consistent gain across three model families.

### Connections

OPSD with a solution-conditioned self-teacher is recent prior work that the paper builds on, and the fork/lock vocabulary is credited to earlier work on high-entropy "forking" tokens in RL for reasoning. The novelty is (a) measuring *where* privileged information changes the teacher's preference and (b) routing the supervision source per token by uncertainty, plus fork-only softening and top-k truncation. It is a targeted fix to a known failure, so the novelty is moderate, but the analysis-to-method link is clean and the gains replicate across three model families.

**Connections:** It shares a theme with idea 4 (FAPO): in group or distillation objectives, the sign and source of the training signal must respect the structure of the problem, or the update pushes the wrong way. It contrasts with idea 6, which uses entropy to *segment* responses for judging, while this idea uses entropy to decide *whether privileged knowledge should speak*. Known methods it relates to: on-policy distillation (GKD-style), and RL work that restricts updates to high-entropy forking tokens.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [When to Use the Solution: Preserving Exploration in On-Policy Self-Distillation for Reasoning Models](https://arxiv.org/abs/2612.42611) — Routing the solution-conditioned self-teacher only to low-entropy lock states and a softened solution-free teacher to high-entropy forks raised three-benchmark math avg@16 above base on all 15 model-benchmark pairs across five thinking models (Qwen3-4B 61.39 vs base 59.65 and vanilla OPSD 53.13; Qwen3-8B 63.19 vs 62.78 and 56.11), where vanilla OPSD fell below base on all five.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#3).
