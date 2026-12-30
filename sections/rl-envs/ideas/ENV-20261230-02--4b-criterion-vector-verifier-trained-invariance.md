---
id: ENV-20261230-02
title: A 4B criterion-vector verifier trained for invariance nearly matches a 120B judge
tldr: Training a 4B verifier to emit one verdict per rubric criterion with agreement-first RSFT and flip-penalised RL yields an auditable reward within 0.42 points of a 120B judge at 27% of its tokens.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: method
tags: [verifier, rubric-reward, cost-reduction, reward-hacking, teacher-student, reward-shaping]
aliases: [RubricVerifier-STEM, criterion-vector verifier, agreement-first RSFT, preference-changing flip penalty, surface-invariant rubric judge]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.43851', title: 'RubricVerifier-STEM: Auditable Criterion-Level Rewards for STEM Reasoning', role: origin}
related:
- {id: ENV-20261125-11, rel: alternative-to}
- {id: PT-20261214-05, rel: alternative-to}
- {id: ENV-20261230-06, rel: alternative-to}
superseded_by: null
---

## Summary

Rubric RL for long-form answers needs a judge that is accurate, stable and cheap, because a large general judge is slow at rollout time, shifts with surface form so policies learn verbosity, and sometimes emits unparseable scores. The authors treat the verifier as a reward interface with three requirements — per-criterion verdict correctness, surface-form invariance under rewording or added verbosity, and always-parseable short criterion vectors — and train a 4B verifier that outputs one verdict per criterion. Training is diverse-source SFT over more than 100K examples rebalanced across generators and satisfied-ratio bins, agreement-first rejection-sampled fine-tuning that keeps the shortest of the best-agreeing outputs, then GSPO on unstable hard cases whose reward penalises a single flipped verdict only when that flip would reverse which of two answers is preferred. On Rubric-Hard-STEM the verifier reaches 83.94 per-example macro accuracy against 56.71 for its initialization, with valid criterion vectors on 496 of 500 examples at 836.6 tokens versus 3,133.8 for GPT-OSS-120B. Its verbose-minus-concise false-credit shift falls to +1.55 points from +4.22 for the instruction baseline, and removing agreement-first selection costs 6.8 accuracy points. Downstream RL on Qwen3-4B-Thinking lifts the average over 17 STEM benchmarks from 38.26 to 47.52, 0.42 points below GPT-OSS-120B criterion-vector rewards, while the same verifier with scalar output gives 41.5. Limits: STEM only, one policy model, training targets and benchmark labels largely from LLM teachers, invariance measured on 300 rewrite pairs, and complete-vector accuracy of 43.80% means systematic false credit should be monitored during training rather than only at verifier evaluation.

## Detail

### Problem

Rubric rewards are the standard way to run RL on long-form answers that have no single checkable final answer: an LLM judge reads the response and marks each rubric criterion as met or not. The policy only gets better if the judge is right, stable and cheap. Today teams typically use a large general model as judge. That has three costs. It is slow and expensive at rollout time (thousands of judge calls per step). It is sensitive to surface form, so the policy learns that longer, more elaborate answers earn more credit (a classic reward hack). And its outputs sometimes cannot be parsed into a score, which silently corrupts the reward.

### Mechanism

**Rubric reward.** A per-question list of short binary criteria ("states the correct unit", "derives the boundary condition"). The reward is usually the fraction of criteria a judge marks as satisfied.

**Criterion vector.** The verifier's output as one verdict per criterion, rather than one overall score. It keeps credit assignment visible and auditable.

**False credit.** The judge marks a criterion as satisfied when the reference says it is not. In RL this is what the policy learns to exploit.

**RSFT (rejection-sampled fine-tuning).** Sample several outputs from the current model, keep those that pass a filter, and fine-tune on the kept ones.

**GSPO.** A group-based policy-optimization algorithm in the GRPO family that uses sequence-level importance ratios; here it trains the verifier itself.

The authors define three requirements: **R1** criterion-verdict correctness, **R2** surface-form invariance (same verdicts when only wording or verbosity changes), **R3** servable output (always a complete, parseable, short criterion vector). Training runs in three stages.

1. **Diverse-source SFT.** More than 100K verifier examples built from RaR-Science and RubricHub seeds, with answers from multiple student generators, open-weight teacher judgments and filtered hard negatives. Examples are rebalanced by subject, by the fraction of criteria satisfied, by which model wrote the answer and by which verifier judged it. The aim is to stop correctness from being confounded with one generator's style.
2. **Agreement-first RSFT.** Sample verifier outputs, parse each into a criterion vector, rank by agreement with the target vector, and among outputs with the best or near-best agreement keep the **shortest**. This builds a 30K+ pool that is both accurate and compact.
3. **Interface-aware RL (GSPO).** Train on hard examples where sampled verdicts are unstable or disagree with the target. The verifier's reward combines (a) parsed criterion accuracy, (b) hard-case sampling of surface-sensitive pairs plus a targeted penalty, and (c) coverage and format penalties for missing or malformed verdicts. The targeted penalty flips one sampled verdict while holding all others at the teacher's reference and charges the verifier only if that single flip would reverse which of two answers is preferred. So it punishes the errors that would actually change a policy update.

At policy-training time, the verifier's criterion vector is turned into the reward (fraction of criteria met) for Qwen3-4B-Thinking.

### Why it works

Each stage targets one failure channel. Source diversity breaks the shortcut "this generator's style means correct". Choosing the shortest agreeing output teaches the verifier that long justifications are not needed, which cuts serving cost and removes a place where verbosity can leak into verdicts. RL then optimizes the behavior actually used during rollouts (sampled outputs), not teacher-forced likelihood. The flip-based penalty focuses gradient on verdict errors that change preferences, which is what the policy sees. My read: the criterion-vector format matters downstream because it gives the policy a denser, decomposed signal. The scalar-output control supports this (same verifier, scalar output, much lower policy score).

### Evidence

**Verifier benchmark.** Rubric-Hard-STEM, 500 examples across five STEM domains with 4,149 criterion labels (Table 2):
- RubricVerifier-STEM: 83.94 per-example macro accuracy and 84.79 criterion accuracy, against 56.71 and 60.57 for its initialization, ahead of all four specialized verifiers tested.
- Complete-vector accuracy 43.80% versus 42.40% for GPT-OSS-120B.
- Agreement-first RSFT raises criterion accuracy from 70.88 to 83.73; RL adds 1.06 points and lowers grade MAE from 16.26 to 14.26.
- Valid vectors on 496 of 500 examples, 836.6 completion tokens on average versus 3,133.8 for GPT-OSS-120B (27%).

**Verbosity sensitivity** (300 validated concise/verbose pairs, four runs; Table 3a), verbose-minus-concise shift in grade / false credit, percentage points:

| Verifier | Δ grade | Δ false credit |
|---|---|---|
| Instruction baseline | +5.58 | +4.22 |
| Ours after SFT | +2.75 | +3.62 |
| Ours after RSFT | +2.44 | +3.40 |
| Ours after RL | +1.45 | +1.55 |
| GPT-OSS-120B | +2.23 | +1.81 |

**Ablations** (relative to RSFT, Table 3b): removing source diversity −2.2 accuracy, hard-case sampling −5.0, agreement-first selection −6.8 (false credit rises 0.5, 3.6 and 6.3 points). A matched-budget supervised continuation reaches 82.18 accuracy with no verbosity improvement (+2.5) versus RL's 83.94 and +1.5.

**Downstream RL** (Qwen3-4B-Thinking, average over 17 STEM benchmarks, Table 4): 38.26 → 47.52 with this verifier; 4.76 points above instruct-verifier rewards; 0.42 below GPT-OSS-120B criterion-vector rewards (47.9). The same 4B verifier with scalar output gives 41.5; GPT-OSS-120B with outcome scalar rewards gives 43.7. SFT, RSFT and RL verifier checkpoints give 43.1, 46.2 and 47.5.

### Limitations and open questions

Evaluated on STEM only, with one policy model (Qwen3-4B-Thinking) for downstream RL. The benchmark labels and many training targets come from LLM teachers, so "accuracy" partly means agreement with those teachers. Verbosity invariance was measured on 300 rewrite pairs where length is not itself graded; other surface attacks (format tricks, hedging, injected self-assessment) are not tested. Variance across policy-training seeds is not reported in what I read.

My read: complete-vector accuracy is still only 43.80%, so most examples have at least one wrong verdict. That is fine for a group-relative reward if the errors are unbiased, but an RL policy will find systematic ones over long training. Monitor false credit during training, not only at verifier evaluation.

### How to apply

Use this when you run rubric RL at scale and judge cost or verbosity hacking is a problem.

1. Make your verifier output a criterion vector, not a scalar. This alone was worth about 6 points downstream in their control.
2. Build SFT data from many answer generators and rebalance by satisfied-ratio bins and source.
3. Run agreement-first RSFT: sample 4-8 outputs per example, keep the best-agreeing, then the shortest.
4. Build a surface-invariance test set: concise/verbose rewrites with fixed labels. Track Δ false credit as a release gate.
5. Optionally add an RL stage with format and flip penalties (the released code helps).

Cost: one 4B model's SFT plus RSFT is modest; the RL stage needs a GSPO/GRPO setup. **Smallest experiment:** measure your current judge's verbose-minus-concise false-credit shift on 100 rewrite pairs. If it exceeds about 2 points, swap in a criterion-vector judge trained with agreement-first RSFT and rerun a short RL job to compare length and accuracy.

Assessment: Try in an experiment. Strong controls link verifier design to policy gains, and a compact criterion-vector judge cuts rollout cost by about 4x in tokens.

### Connections

Rubric-based RL (RaR, RubricHub-style pipelines) and generative reward models already exist, and compact verifiers exist for answer matching (CompassVerifier, RM-R1 are among the baselines). The new parts are treating the verifier as a reward *interface* with explicit invariance and servability requirements, the agreement-first/shortest-target RSFT rule, and an RL stage whose reward penalizes only preference-changing verdict flips. The downstream controls (scalar versus vector output; SFT versus RSFT versus RL verifier) tie verifier quality to policy gains, which most verifier papers do not show.

**Connections:** Idea 6 attacks the same rubric-RL length hack from the other side, by changing reward granularity instead of the judge. The two combine naturally: a compact criterion-vector verifier is exactly what makes per-segment judging affordable. Idea 10 avoids LLM judges altogether with deterministic verifiers; this idea is the best current option where that is impossible.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [RubricVerifier-STEM: Auditable Criterion-Level Rewards for STEM Reasoning](https://arxiv.org/abs/2612.43851) — A 4B criterion-vector verifier trained with diverse-source SFT, agreement-first shortest-target RSFT and flip-penalised GSPO reaches 83.94 per-example macro accuracy on Rubric-Hard-STEM (56.71 at initialization), cuts verbose-minus-concise false-credit shift to +1.55 points from +4.22, and as a reward lifts Qwen3-4B-Thinking from 38.26 to 47.52 across 17 STEM benchmarks, 0.42 below a 120B judge at 27% of its completion tokens; scalar output from the same verifier gives 41.5.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to ENV-20261230-06.
- 2026-12-30: created from bulletin 2026-12-30 (#2).
