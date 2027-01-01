---
id: PT-20270101-05
title: Blind thinking-mode self-audits replace gold labels as RLVR rewards and rescue all-fail groups
tldr: Reward fast-mode rollouts by agreement with a blind thinking-mode audit of their own candidates, and inject the audited derivation into all-fail groups, giving label-free RL that beats gold-label GRPO.
section: post-training
also_in: []
subtopic: reasoning-training
type: method
tags: [rlvr, reasoning-rl, reasoning-training, self-improvement, verifier, monte-carlo-rollouts]
aliases: [C2W, Compute-to-Weights, blind deliberative audit, Self-LUFFY]
status: emerging
scores: {novelty: 5, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 82
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.48423', title: 'Can Deliberative Thinking Replace Ground-Truth Verifiers? Compiling Verification Compute into Weights for Zero-Label Self-Evolution', role: origin}
related:
- {id: PT-20261211-08, rel: alternative-to}
- {id: PT-20261228-01, rel: alternative-to}
- {id: PT-20261203-01, rel: alternative-to}
superseded_by: null
---

## Summary

Reinforcement learning with verifiable rewards needs a gold answer or test per prompt, and label-free substitutes such as majority voting (TTRL), self-certainty (Intuitor) or low entropy (RENT) reinforce wrong pluralities on capable models, lowering pass@N by 1.29 to 2.68 points on Qwen3-4B and 8B. Compute-to-Weights (C2W) instead uses the same model's slower mode as the verifier: it samples 8 fast-mode rollouts, skips unanimous groups (44-48% of prompts), and asks the model in thinking mode to audit up to 3 shuffled, vote-stripped candidate answers, producing a derivation and answer that become the pseudo-label. Rollouts are rewarded by answer equivalence to the audit, and when at most 3 of 8 agree a clean audited derivation replaces the longest failed rollout under a bounded p/(p+0.1) off-policy weight, so all-fail groups that give gold-label GRPO zero gradient still teach. With no gold labels this beats supervised GRPO-GT by 2.24 (4B) and 2.22 (8B) on a five-benchmark math average, lifting 4B from 41.95 to 45.98 and 8B from 44.10 to 46.59, and raises pass@N by 7.27 points on 4B. The pre-training measurement behind it: the blind thinking-mode audit gives correct pseudo-labels 89.26% (4B) and 89.08% (8B) of the time, 9.59 and 11.08 points above majority voting, whereas fast non-thinking self-judging is worse than voting. Use it when you have many unlabeled reasoning prompts and a hybrid thinking/non-thinking model whose verification is stronger than its generation; on weaker bases the audit may not beat voting. The main caveats are one model family at two sizes, LoRA only, a single seed with no variance reported, and a canonical checkpoint chosen among two steps.

## Detail

### Problem

**Reinforcement learning with verifiable rewards (RLVR)** trains a model on prompts whose answers can be checked automatically: a gold answer for math, unit tests for code. It drives most recent reasoning gains, but every prompt needs a label, a test suite or a teacher. Label-free alternatives, called **RL from internal feedback (RLIF)**, reward agreement with the majority vote (TTRL), self-certainty (Intuitor) or low entropy (RENT). The authors show that on capable models these reinforce wrong pluralities: on Qwen3-4B and 8B they lower **pass@N** (the probability that at least one of N samples is correct, a measure of how much the model can still reach) by 1.29 to 2.68 points. Unlabeled prompts are plentiful; a label-free method that does not collapse onto wrong consensus would unlock them.

### Mechanism

**GRPO** (group relative policy optimization) samples $G$ responses per prompt, rewards each, and uses the **advantage** $A_i = (r_i - \bar r)/\mathrm{std}(r)$, how much better response $i$ did than its group's average, to push up good responses. If all $G$ rewards are equal, every advantage is zero and the prompt teaches nothing.

**DAPO** is a GRPO variant with asymmetric clipping ($\epsilon_{\text{low}} = 0.20$, $\epsilon_{\text{high}} = 0.28$) and no KL penalty.

**LUFFY** mixes off-policy traces, normally from a stronger teacher, into the group when on-policy rollouts fail, with a bounded weighting that keeps gradients from exploding on tokens the policy finds unlikely.

**Fast versus thinking mode:** Qwen3 models can answer directly or produce a long hidden reasoning block first.

Compute-to-Weights (C2W), per training step, per unlabeled prompt $x_b$:

1. Sample $G = 8$ fast-mode rollouts and cluster their final answers. If all 8 agree, set rewards to 0 and skip (44–48% of prompts; unanimous groups are 97.5% and 96.9% correct on 4B and 8B).
2. **Blind deliberative audit.** Take up to 3 of the shortest representatives of distinct answer clusters, strip vote counts, shuffle their order, and ask the *same* model in thinking mode to audit and repair them, producing a derivation $y^\star_b$ and answer $a^\star_b$. Discard the prompt if the audit is truncated or unparsable.
3. Reward $r_{b,i} = \mathbb{I}[\text{MathEquiv}(\hat a_{b,i}, a^\star_b)]$, where $\hat a_{b,i}$ is rollout $i$'s answer; $k_b = \sum_i r_{b,i}$.
4. **Same-weight Self-LUFFY rescue.** If $k_b \le 3$ and $y^\star_b$ passes a clean-solution gate (at least 250 characters, no audit phrases like "Candidate A", no raw think tags, 100–4,096 tokens, boxed answer equals $a^\star_b$), overwrite the longest failed rollout with $y^\star_b$, reward 1, marked off-policy ($m = 1$).
5. Advantages $\hat A_{b,i} = (r_{b,i} - \bar r_b)/(\mathrm{std}(r_b) + 10^{-4})$, scaled by $\min(2.5, \sqrt{B/B_{\text{act}}})$ so skipped prompts do not shrink gradients ($B$ = batch size, $B_{\text{act}}$ = groups with mixed rewards).
6. Loss: on-policy tokens use the clipped DAPO objective with $\beta = 0$; rescued tokens use
$$\ell^{\text{off}} = -\frac{p}{p+\gamma}\,A\,\log\pi_\theta(y_t \mid x, y_{<t}),\quad p = \mathrm{sg}\big(\pi_\theta(y_t\mid x,y_{<t})\big),\ \gamma = 0.1,$$
where sg is stop-gradient. The weight $p/(p+\gamma) \in (0,1)$ caps the multiplier at $1/\gamma$ and keeps the advantage sign. Two epochs per batch; LoRA rank 64, alpha 128.

### Why it works

The authors' core measurement: verification is already inside the policy but unused in fast mode. On 300 held-out prompts, before any training, the blind thinking-mode audit gives correct pseudo-labels 89.26% (4B) and 89.08% (8B) of the time, 9.59 and 11.08 points above majority voting, while fast non-thinking self-judging is *worse* than majority voting (79.67 to 77.36 on 4B) with 20–24 harmful flips versus 2–4 for the thinking audit. Hiding vote counts matters: exposing them pulls the auditor toward popular wrong answers (majority-wrong recoveries 17/58 blind versus 12/58 vote-exposed on 4B).

Training then "compiles" the slow, expensive verification into fast-mode weights. The rescue step fixes GRPO's dead zone: when all 8 rollouts fail, a gold-label GRPO gets zero gradient, whereas C2W injects a verified derivation (the thinking audit solves up to 22.6% of prompts where every fast rollout failed, 7/31 on 8B). The unanimity skip spends the audit budget only where the model is uncertain.

### Evidence

**Setup.** Qwen3-4B and 8B; unlabeled OpenThoughts-30k for math (gold stripped), unlabeled KodCode-10K for code. Baselines: supervised SFT, offline self-think SFT, OPSD, OP²SD, RENT, Intuitor, TTRL and Oracle GRPO with gold labels. Evaluation: Avg@12 on AIME24/25 and HMMT25, Avg@4 on MATH500, AMC23, HumanEval+, MBPP+, GPQA-Diamond; temperature 1.0, seed 42.

**Main results** (Table 1, non-thinking, 8k tokens). C2W is first on 8 of 9 columns at both scales. Math 5-benchmark average: 4B 41.95 to 45.98; 8B 44.10 to 46.59. It beats Oracle GRPO-GT by 2.24 (4B) and 2.22 (8B); zero-label 4B C2W (45.98) beats supervised 8B GRPO-GT (44.37). Pass@N rises 7.27 points (4B, to 66.46) and 5.82 (8B, to 67.17), versus TTRL's 2.68-point drop on 8B. GPQA-Diamond 8B: 50.51%.

**Generalization** (Table 3). In 16k thinking mode, 8B math rises 3.99 to 69.09 and OOD code by 5.07, with mean length down 12.7% (10,648 to 9,295 tokens).

**Ablations** (Table 4, 4B). Removing Self-LUFFY: −5.16; removing thinking from the audit: −4.68; exposing votes: −3.61. Replacing mixed-policy RL with token-level KL distillation on the same audited traces: reverse KL −7.04 (to 38.94), forward KL 42.63; adding a KL penalty: −4.75. Rescue cap $k_{\max} = 0 \to 1 \to 3$: 40.82 to 45.98. Cost: 8B training 17.01 GPU-hours versus 14.55 for TTRL.

### Limitations and open questions

One model family (Qwen3) at two sizes, LoRA only, a single evaluation seed (42), no variance reported. It needs a model with a usable thinking mode whose verification beats its generation; on weaker bases the audit may not be better than voting. One canonical checkpoint per setting is reported, chosen among steps 50 and 75 (full grid in Table A3).

My read: beating gold-label GRPO is plausible given the rescue mechanism (GRPO gets nothing from all-fail prompts), but with a single seed and checkpoint selection, margins of about 2 points need replication before I would call it better than supervised RL.

### How to apply

**When:** you have many unlabeled reasoning prompts and a hybrid thinking/non-thinking model.

**Steps.**
1. Sample 8 fast rollouts; skip unanimous groups.
2. Audit with the same model in thinking mode, with up to 3 distinct candidates, no counts, shuffled.
3. Reward by equivalence to the audit's answer; if at most 3 of 8 agree and the audit passes a clean gate, replace the longest failure with the audit trace under the $p/(p+0.1)$ weighting.
4. DAPO clipping 0.20/0.28, no KL.

**Pitfalls:** leaking audit scaffolding ("Candidate B is...") into training traces; forgetting the vote-count blinding; using KL distillation instead of RL on the audited traces.

**Cost:** about 17% above TTRL in GPU-hours in the paper.

**Smallest experiment:** before training anything, measure pseudo-label accuracy on 300 labeled held-out prompts: majority vote versus blind thinking audit. If the audit is not clearly better, C2W will not help.

Assessment: Try in an experiment. A strong mechanism with clean ablations, but single-seed results on one model family need replication before replacing labeled RLVR.

### Connections

TTRL, Intuitor and RENT score rollouts with statistics from the same fast regime being trained; C2W scores them with the model's *slower* mode, debiased by blinding. LUFFY rescues all-fail prompts with an external teacher (DeepSeek-R1); C2W uses the policy's own audited derivation. The combination, a generation-verification gap inside one model exploited online with a bounded off-policy loss, is the new part.

**Connections.** Idea 6 is the warning label: a self-verifier that accepts wrong answers can make more samples hurt, so C2W's unanimity gate and clean-solution gate are doing real work. Idea 7 is another way to get learning signal cheaply from a judge. It is an alternative to gold-label RLVR and to TTRL, and it builds on DAPO and LUFFY.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [Can Deliberative Thinking Replace Ground-Truth Verifiers? Compiling Verification Compute into Weights for Zero-Label Self-Evolution](https://arxiv.org/abs/2612.48423) — With zero gold labels, rewarding 8 fast-mode rollouts by agreement with a blind thinking-mode self-audit (89.26%/89.08% pseudo-label accuracy on 4B/8B, 9.59 and 11.08 points above majority vote) and rescuing all-fail groups with the audited derivation lifts five-benchmark math average 41.95 to 45.98 (4B) and 44.10 to 46.59 (8B), beating gold-label GRPO by 2.24 and 2.22 points and raising 4B pass@N 7.27 points; removing Self-LUFFY costs 5.16 and exposing vote counts costs 3.61.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#5).
