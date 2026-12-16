---
id: PT-20261214-09
title: A weak committee recovering labels from reasoning prefixes yields step rewards without annotation
tldr: Reward each reasoning step by whether a committee of three small models, shown only the steps so far and not the answer, recovers the ground-truth label; +1.5 to +4.8 points over outcome-only GRPO.
section: post-training
also_in: []
subtopic: reward-models
type: method
tags: [process-reward, rlvr, verifier, reward-shaping, reasoning-training]
aliases: [WISE-GRPO, answer-recovery process reward, weak-committee process reward]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 2, actionability: 3, surprise: 3}
power: 66
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.16666', title: 'Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance', role: origin}
related:
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261203-08, rel: alternative-to}
- {id: PT-20261215-10, rel: alternative-to}
superseded_by: null
---

## Summary

Outcome-only RL in classification-like tasks can reach the right label through lexical shortcuts without an evidence chain, while process reward models normally need step-level annotation. WISE-GRPO has the policy write its answer first and its reasoning after (Post-CoT), then parses the reasoning into K steps and feeds each prefix, with the policy's answer masked, to M=3 small evaluator models that continue reason-first (Pre-CoT) and must produce the ground-truth label; a step's reward is the committee's recovery accuracy. The evaluators are SFT-trained on disjoint subsets of the pool of examples the base model always solves, so their errors are complementary and they do not share the policy's harder-case habits, and weights on step rewards increase with step index so integrative steps count more. The total reward adds outcome and format terms and is optimised with GRPO. Across four e-commerce relevance benchmarks and two backbones, WISE-GRPO has the best accuracy in all eight settings, +1.5 to +4.8 points over outcome-reward GRPO, while GRPO with a static supervised reward model underperforms outcome-only GRPO. Progressive step weights beat uniform weighting in all eight settings by 1.48 points on average, and gains concentrate in low lexical-overlap bins, which the authors read as evidence the chain carries weight rather than keyword matching. Use it for classification-style RL tasks with ground-truth labels where the policy can reach correct labels with weak reasoning and no step annotations exist. Caveats: single-seed results, three of four benchmarks are proprietary, only categorical labels were tested, and the method still needs the task's ground-truth labels plus an evaluator with headroom between no-prefix and full-prefix accuracy.

## Detail

### Problem

In classification-like tasks with a small label space, outcome-only RL can reach the right label through lexical shortcuts or by fabricating a plausible link ("forced association") without an evidence chain. A process reward model (PRM) that scores each step would help, but PRMs usually need step-level human annotation and can mis-score reasoning that differs from their training data. For teams without annotation budget this blocks process supervision.

### Mechanism

**Outcome vs process reward.** An outcome reward scores only the final answer; a process reward scores intermediate steps.

**GRPO.** Group-relative policy optimisation: advantages are rewards normalised within a group of samples of the same input.

**Pre-CoT / Post-CoT.** Pre-CoT emits reasoning before the answer; Post-CoT emits the answer first, then the reasoning.

**pass@N.** Used here to route training data by difficulty: instances the base model always solves are trivial; those solved sometimes are frontier; those never solved are intractable.

**Weak evaluator.** A deliberately small model whose answers depend on the evidence it is shown.

**Policy format.** The policy writes Post-CoT: `<answer> y </answer><think> steps </think>`. The answer-first anchor avoids mid-trace drift.

**Answer-recovery reward.** During RL, parse the policy's reasoning into $K$ steps. For each $k$ form the prefix $p_k=[x,\texttt{<think>},s_1,\dots,s_k]$, mask the policy's answer, and give it to $M$ evaluators that continue in Pre-CoT form (reason, then answer). The step reward is the committee's recovery accuracy

$$R_k(c)=\frac1M\sum_{j=1}^M\mathbf 1[\hat y_{k,j}=y^\star].$$

**Total reward.**

$$R(c)=\lambda_{acc}R_{acc}+\lambda_{fmt}R_{fmt}+\lambda_{proc}\sum_{k=1}^K\alpha_kR_k(c),\quad 0<\alpha_1\le\dots\le\alpha_K,$$

with outcome reward $R_{acc}=\mathbf 1[\hat y=y^\star]$, a format reward, and non-decreasing step weights so later, integrative steps count more. Optimise with GRPO.

**Committee.** $M=3$ evaluators, each SFT-trained from the policy's base model on a disjoint subset of the *trivial* pool; disjoint subsets give complementary errors for majority voting, and easy-only training stops the evaluators from sharing the policy's harder-case habits.

**Data.** About 90k RL examples. Oracle-generated $K$-step CoT traces are routed by pass@N: trivial ones train the committee, frontier ones initialise the policy by SFT, intractable ones are regenerated with oracle hints.

### Why it works

The authors replace the subjective question "is this step correct?" with the checkable question "does this prefix carry enough evidence for a capacity-limited reader to finish the task?". Three probes support the mechanism. (1) A prefix from the policy's own correct trajectory raises recovery with $k$, while a fluent but unrelated prefix stays near chance, so the reward tracks evidence, not style. (2) The evaluator must have headroom and stable sensitivity: a flagship model (Qwen3.5-Plus) leaves little headroom because it solves from its own priors, a task-agnostic 0.8B model shows negative partial-prefix gains on two tasks, and the committee sits between. (3) On 20,000 human-verified error-free CoTs versus 80,000 erroneous ones (four flaw types), the committee reward on errors shifts down to 0.0-0.4, while a supervised PRM's high-score mode persists across all error types, giving a wider within-group advantage for GRPO.

My read: because GRPO learns from within-group differences, a reward that separates plausible-but-wrong from correct chains more sharply is more useful than a smoother but less discriminative one.

### Evidence

**Setup (authors).** Four e-commerce benchmarks: Amazon ESCI (public, four-way) and three industrial multimodal tasks (QGR, NSM, CGI); two backbones, Qwen2.5-VL-3B-Instruct and Qwen3-VL-4B-Instruct. Baselines: SFT, PC-DPO, outcome-reward GRPO (OR-GRPO) and GRPO with a static supervised reward model (MR-GRPO). **Single-seed results.**

- **Main result.** WISE-GRPO has the best accuracy in all eight backbone-benchmark settings, +1.5 to +4.8 points over OR-GRPO. By my reading of Table 1's columns (accuracy), Qwen2.5-VL-3B: QGR 77.38 vs OR-GRPO 72.54 and MR-GRPO 71.78; ESCI 78.95 vs 75.31; CGI 84.08 vs 81.51; NSM 87.85 vs 85.34. Qwen3-VL-4B: QGR 82.00 vs 80.42; ESCI 78.84 vs 77.24; CGI 88.77 vs 87.32; NSM 88.35 vs 86.35.
- **Static PRM does worse.** MR-GRPO consistently underperforms OR-GRPO.
- **Answer-first helps.** Post-CoT beats Pre-CoT overall accuracy in all eight settings (Table 2).
- **Progressive weights.** Improve on uniform weighting in all eight settings, average gain 1.48 points (Table 4).
- **Where it helps.** Gains over OR-GRPO concentrate in low query-product lexical-overlap bins: +2.8% (CGI) to +5.3% (QGR) in the lowest bin, peaking at +7.9% (QGR) in low-to-mid bins; in the highest-overlap bins the delta is slightly negative.
- **Ablation (Table 3).** SFT+RL beats either alone across tasks and backbones.

### Limitations and open questions

**Not tested.** Open-ended generation (the label is categorical), math or code reasoning, and larger policies than 3-4B. Three of four benchmarks are proprietary and the code link is not stated in the text I read.

**Threats.** Single seed. The committee relies on a pool of easy examples with ground truth; it is not annotation-free in the sense of needing no labels at all, it needs the task's own ground-truth labels. Evaluator choice interacts with headroom: too strong and the reward saturates, too weak and it is noisy. Oracle-generated CoT and hints are used to build training data.

**My read:** the reward-separation diagnostic (Perfect vs Error CoTs) is the strongest argument, but it is on the authors' own diagnostic set. Treat the +1.5 to +4.8 range as promising pending seeds.

### How to apply

**When to reach for it:** classification-style RL tasks with ground-truth labels where the policy reaches correct labels with weak reasoning, and you lack step annotations.

**Steps.**
1. Split your training data by pass@N under your SFT model; use the always-correct pool to SFT-train 3 small evaluators on disjoint subsets.
2. Make the policy answer first, then reason; make evaluators reason first, then answer.
3. For each rollout compute committee recovery at each step prefix; weight later steps more.
4. Add it to the outcome and format rewards and train with GRPO.
5. Check evaluator headroom: no-prefix accuracy should be well below full-prefix accuracy.

**Pitfalls.** An evaluator that solves the task without the prefix gives no signal; use a random-prefix control. **Cost:** $M\times K$ short evaluator generations per rollout.

**Smallest experiment:** one task, one backbone, $M=3$, $K=3$ steps, compare against outcome-only GRPO with matched compute and several seeds.

Assessment: Watch. Sensible mechanism with good diagnostics, but single-seed results on one task family.

### Connections

Closest prior work in the paper: step-annotated PRMs, progress-based rewards under a distinct evaluator (Setlur et al.), generative verifiers trained with next-token prediction, implicit PRMs from outcome data, and TaoSR variants for e-commerce relevance that use hand-crafted criteria or a trained PRM. The difference is that the step reward comes from the answer-recovery behaviour of a weak committee under asymmetric answer-first / think-first continuation, needing neither step labels nor a trained PRM.

**Connections.** Idea 5 shows RMs can prefer polish over correctness; the Random-prefix control here is a built-in check against the same failure. Idea 1 also uses small trained judges to shape RL, in its case to measure diversity. Alternative to a supervised PRM in math-style RLVR; combine with outcome rewards as the paper does.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance](https://arxiv.org/abs/2612.16666) — WISE-GRPO rewards each reasoning prefix by whether a committee of three small SFT evaluators recovers the ground-truth label from it, beating outcome-reward GRPO in all eight backbone-benchmark settings by +1.5 to +4.8 points (e.g. QGR 77.38 vs 72.54 on Qwen2.5-VL-3B) while a static supervised PRM underperforms outcome-only GRPO; single seed.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: +relation alternative-to PT-20261215-10.
- 2026-12-14: created from bulletin 2026-12-14 (#9).
