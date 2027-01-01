---
id: PT-20261203-01
title: Self-written problems with majority-preserving hints lift zero-data training by 1.5–3.3 points
tldr: A GRPO-trained synthesizer writes math problems plus hints that preserve and strengthen the model's own majority answer; distilling on the lowest-divergence pairs raises four-benchmark mean accuracy 1.5–3.3 points across three models.
section: post-training
also_in: []
subtopic: distillation
type: recipe
tags: [on-policy-distillation, teacher-student, synthetic-reasoning-data, reasoning-rl, verifier]
aliases: [OPSE, zero-data on-policy self-evolution, problem-hint synthesis, majority-preserving hint gating]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 2, actionability: 4, surprise: 3}
power: 68
evidence: B
first_seen: '2026-12-03'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.00577', title: Zero-Data On-Policy Self-Evolution of Large Language Models, role: origin}
related:
- {id: PT-20261123-05, rel: combines-with}
- {id: PT-20261211-10, rel: has-variant}
- {id: PT-20270101-05, rel: alternative-to}
superseded_by: null
---

## Summary

Post-training on a model's own outputs still needs problems, and curated sets run out while self-written ones tend to be ones the model already solves or carry hints that are wrong. The recipe trains a synthesizer, initialised from the target model, with GRPO to write a single-answer problem plus a hint that does not reveal the answer; the reward fires only when the student's majority answer already appears at least twice, the hint raises that majority's vote share, and the teacher's majority answer matches the student's, scaled by the mean forward KL between hinted and unhinted predictions. About 8,000 deduplicated pairs are then ranked by mean forward KL over the first 512 tokens of unhinted student responses, the lowest 20% (about 1,600) are kept, and 200 steps of on-policy self-distillation follow with the frozen pre-round model as teacher. On Qwen3-4B, OLMo-3-7B and Ministral-3-8B the four-benchmark mean (AMC23, AIME24, AIME25, HMMT25, avg@16) rose by 3.3, 1.5 and 2.2 points, against a best zero-data baseline gain of 0.7 and DeepMath on-policy self-distillation at -0.1, -0.1 and -4.5. Three rounds on Qwen3-4B gave 55.7, 59.0, 61.3 and 62.6. Ablations matter for cost: an untrained synthesizer still reaches 57.6 versus 59.0 full, dropping the KL term gives 57.7, the strengthening gate 58.2 and the preserving gate 58.3, lowest-KL selection beats random (56.7), and full solutions as teacher context fall to 53.5, below the 55.7 start. Use it for an instruction-tuned model in a verifiable-answer domain with no fresh problems, starting from the untrained-synthesizer version (1.9 points in the paper); the evidence is competition math only, three 4B-8B models, and the reported checkpoint is the best on AMC23, which is also inside the reported mean.

## Detail

### Problem

Post-training on a model's own outputs needs problems. Curated sets run out and human-written ones cost money. In the authors' comparison, the zero-data baselines R-Zero and G-Zero moved the four-benchmark mean by between -1.1 and +0.7 points across three models, and on-policy self-distillation (defined below) on curated DeepMath problems moved it by -0.1, -0.1 and -4.5. A model asked to write problems tends to write ones it already solves, or hints that are wrong. The question is what makes a self-written problem useful, and how to pick good ones without a ground-truth answer.

### Mechanism

**GRPO** (Group Relative Policy Optimization) samples several responses per prompt, scores them, and uses each score minus the group mean as the **advantage** (how much better a response is than its siblings) in a policy-gradient update.

**On-policy distillation (OPD)** trains a student on its own sampled responses while a teacher gives a next-token distribution at each position. In **on-policy self-distillation (OPSD)** one model plays both roles: the student sees the problem only; the teacher also sees privileged information such as a reference solution. The signal is dense (a target at every token).

A **majority answer** is the most frequent final answer among k sampled responses; its **vote share** is its count over completed responses. **avg@16** is mean per-sample accuracy over 16 samples.

**1. Train a synthesizer** $G_\phi$ (initialised from the model $\pi_{\theta_0}$) to emit a self-contained single-answer problem $x$ and a hint $c$ that does not reveal the answer. For each pair, the frozen model draws $k$ student responses $\pi_{\theta_0}(\cdot\mid x)$ and $k$ teacher responses $\pi_{\theta_0}(\cdot\mid x,c)$. Two gates compare answers: $g_{\mathrm{cons}}$ requires the student's majority answer to appear at least twice and the hint to raise its vote share; $g_{\mathrm{same}}$ requires the teacher's majority answer to be the student's own majority answer. The reward is

$$R_{\mathrm{core}}(x,c)=g_{\mathrm{cons}}\,g_{\mathrm{same}}\,D(x,c),$$

where $D$ is the mean forward KL from hinted to unhinted next-token predictions over full student responses. A hint earns reward for changing predictions only if it keeps and strengthens the model's own consensus. Validity, completion and diversity terms are in Appendix A.2, which I did not read in full. GRPO runs for 30 steps.

**2. Build a bank.** Sample about 8,000 pairs, deduplicate, score each by mean forward KL over the first 512 tokens of unhinted student responses, and keep the **lowest** 20% (about 1,600).

**3. Distil.** Run OPSD for 200 steps, 8 student rollouts per problem; the frozen teacher (the pre-round model given the hint) scores the student's tokens by teacher forcing. No reward term is used. The best checkpoint on AMC23 starts the next round.

### Why it works

The authors give two reasons. Writing and solving are asymmetric: a synthesizer can build a problem around a strategy the student must recover alone; with the synthesizer left untrained, the pipeline still gains 1.9 points. And reward and selection work at different levels: the reward shapes what is generated, while selection among unchecked pairs favours low divergence because a large divergence can also come from a hint that adds an assumption absent from the problem.

They explain hints beating full solutions by saying a full solution commits the teacher to one route, so a student on another route is pushed toward steps whose prerequisites it lacks. My read: plausible, but untested, for example by giving a different valid route.

### Evidence

**Setup.** Qwen3-4B-Instruct-2507, OLMo-3-7B-Instruct, Ministral-3-8B-Instruct-2512; AMC23, AIME24, AIME25, HMMT25; avg@16, three evaluation seeds. The reported checkpoint is the best on AMC23, which is also in the four-benchmark mean; the other three are held out. Baselines: R-Zero, G-Zero, and OPSD and GRPO on curated DeepMath.

| Four-benchmark mean | Start | One round | Gain |
| --- | --- | --- | --- |
| Qwen3-4B | 55.7 | 59.0 | +3.3 |
| OLMo-3-7B | 48.6 | 50.1 | +1.5 |
| Ministral-3-8B | 38.7 | 40.9 | +2.2 |

The authors report a best baseline gain of 0.7, DeepMath OPSD at -0.1, -0.1 and -4.5, and GRPO within 0.5 of the start (Table 1). Exceptions: G-Zero leads by 0.5 on HMMT25 for OLMo, and OPSE is 0.5 below start on AMC23 for Ministral. Three rounds on Qwen3-4B: 55.7, 59.0, 61.3, 62.6.

**Ablations (Qwen3-4B).** Untrained synthesizer 57.6; full 59.0; no KL term 57.7; no strengthening gate 58.2; no preserving gate 58.3. Selection at 20% kept: random 56.7, highest-KL 57.9, lowest-KL full-response 59.6, lowest-KL prefix 59.0. Teacher context at step 200: hint 58.1, full solution 53.5 (below the 55.7 start). Mean pass@256: 83.6% versus 82.7% for the base.

### Limitations and open questions

Only competition math and three 4B-8B models. The headline mean includes the checkpoint-selection benchmark. Gains shrink each round and the paper does not show saturation or drift. I found no code URL in the text, and did not read Appendix C.5 (compute), so cost against GRPO on curated data is unknown.

My read: the untrained-synthesizer result (57.6) means much of the gain over baselines comes from prompting for problem-hint pairs and distilling, so replicate that first.

### How to apply

**When:** an instruction-tuned model, a verifiable-answer domain, and no fresh problems.

**Steps:** (1) prompt for problems with hints; (2) sample student and teacher responses and apply the majority-answer gates; (3) optionally GRPO-train the synthesizer; (4) generate about 8,000 pairs, deduplicate, keep the lowest-KL 20% over the first 512 tokens; (5) 200 OPSD steps, 8 rollouts, then repeat.

**Pitfalls:** do not use full solutions as teacher context; do not select checkpoints on a benchmark you report; decontaminate against test sets.

**Smallest experiment:** skip synthesizer training; generate 2,000 pairs, filter on the strengthening gate and low early KL, run OPSD, and compare with an equal-compute run on your existing data. If you see a gain near the paper's 1.9 points, add the GRPO step.

Assessment: Try in an experiment. Consistent gains across three model families with informative ablations, but math-only, selected on one benchmark, and cost unknown.

### Connections

Closest prior work: OPSD (Zhao et al., 2026), which needs a problem and reference per example, and R-Zero and G-Zero, which generate their own problems. R-Zero rewards agreement with the majority answer; G-Zero uses self-written hints without checking that they preserve it. New here is the combination: a synthesizer rewarded for hints that keep and strengthen the majority answer while moving the teacher, plus lowest-divergence selection.

**Connections.** Idea 7 attacks a different weakness of on-policy distillation and could be combined (untested). Idea 2 suggests RL mostly reweights what the base already does, in line with hints being safer than full solutions. It is an alternative to GRPO on curated data.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Zero-Data On-Policy Self-Evolution of Large Language Models](https://arxiv.org/abs/2612.00577) — Gating self-written problems on majority-answer preservation and strengthening, then distilling on the lowest-KL 20% of pairs, raised the four-benchmark avg@16 mean by 3.3, 1.5 and 2.2 points on Qwen3-4B, OLMo-3-7B and Ministral-3-8B, where the best zero-data baseline gained 0.7.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation alternative-to PT-20270101-05.
- 2026-12-11: +relation has-variant PT-20261211-10.
- 2026-12-03: created from bulletin 2026-12-03 (#1).
