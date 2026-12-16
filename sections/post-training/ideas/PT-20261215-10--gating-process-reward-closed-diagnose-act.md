---
id: PT-20261215-10
title: Gating a process reward on a closed diagnose-act-execute loop improves RL-trained prompt optimizers
tldr: ProPO trains a small prompt-optimizing policy with GRPO and pays a process reward only when a judge confirms the failure diagnosis, chosen fix and rewritten prompt agree, plus outcome and rubric rewards.
section: post-training
also_in: []
subtopic: reward-models
type: method
tags: [process-reward, rubric-reward, rlvr, reward-shaping, credit-assignment]
aliases: [ProPO, gated process-logic reward, multi-dimensional reward prompt optimization]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 4, generality: 3, actionability: 3, surprise: 2}
power: 63
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.18356', title: 'Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards', role: origin}
related:
- {id: PT-20261215-06, rel: alternative-to}
- {id: PT-20261214-09, rel: alternative-to}
superseded_by: null
---

## Summary

Automatic prompt optimization rewrites a task prompt for a frozen model, but RL-trained optimizers get a sparse signal — whether the final prompt raised accuracy on a minibatch — which says nothing about whether the optimizer understood why the old prompt failed. ProPO first has GPT-4.1 diagnose contrastive success and failure traces of an initial prompt, write optimized prompts and instance-level rubrics offline, and a Qwen3-8B policy is SFT-trained on those pairs. In GRPO the policy emits a structured trajectory of failure diagnosis, rule summary, optimization action and new prompt, and the reward sums outcome accuracy under a Qwen3-8B surrogate, a Qwen3-32B rubric score, and a binary process term that is 1 only when judge checks confirm all three of: the diagnosis attributes the failures, the action removes the diagnosed defects, and the prompt implements the action. The full reward averages 70.24% over three seeds against 63.77% for outcome-only GRPO and 67.35% without the process term, and removing the diagnosis check gives 67.86%. Across four policy backbones the average gain over the zero-shot baseline ranges from 11.26 to 16.24 points. Use it when you train a small model to rewrite prompts or other text artifacts for a frozen model and have a cheap surrogate execution model plus a judge. The rubric comes from a teacher model, which caps the policy's exploration, judge cost scales with trajectory length, and all three reward terms rest on LLM judges or a same-family surrogate.

## Detail

### Problem

Automatic prompt optimization is a cheap lever for improving a frozen model, but RL-trained optimizers have sparse feedback: the only signal is whether the final prompt raised accuracy on a minibatch. That says nothing about whether the optimizer *understood* why the old prompt failed, so training can reward lucky rewrites. The general question, relevant to any RL on multi-step reasoning, is whether a gated check on the structure of the reasoning adds anything beyond outcome and rubric rewards.

### Mechanism

**Automatic prompt optimization (APO).** Rewriting a task prompt to raise a frozen model's accuracy.

**Surrogate execution model.** A stand-in model (here Qwen3-8B) that runs candidate prompts so the optimizer gets measurable feedback.

**Rubric reward.** A judge model scores output against instance-specific criteria written in advance. **Process reward:** a reward for the intermediate reasoning, not only the final result. **GRPO** scores each sampled output against its group's mean; see the previous GRPO ideas in this bulletin for the advantage formula.

**Seeds and mean +- std.** The paper reports means over seeds 1, 42 and 2026.

**Phase 1, offline data.** A teacher (GPT-4.1) takes contrastive execution trajectories of successes $e^+$ and failures $e^-$ of an initial prompt, diagnoses the failures and writes an optimized prompt, giving SFT pairs $\langle p_{init},p_{opt}\rangle$; it also writes instance-level rubrics.

**Phase 2, SFT.** The policy (Qwen3-8B-Instruct) minimizes the negative log-likelihood of $p_{opt}$ given $p_{init}$.

**Phase 3, GRPO.** In each step the policy outputs a first prompt, runs trials in the surrogate environment to see successes and failures, then reasons through a structured trajectory $\tau=(d,r,a,p_{opt})$: failure diagnosis $d$, rule summary $r$, optimization action $a$, new prompt. The reward is the sum of three terms:
$$\mathcal{R}_{\mathrm{total}}=\mathcal{R}_{\mathrm{out}}+\mathcal{R}_{\mathrm{rubric}}+\mathcal{R}_{\mathrm{proc}}.$$
- $\mathcal{R}_{\mathrm{out}}$: accuracy of $p_{opt}$ on a sampled minibatch under the surrogate.
- $\mathcal{R}_{\mathrm{rubric}}\in[0,1]$: a larger model (Qwen3-32B) scores $p_{opt}$ against the offline rubric, which keeps the rewrite faithful to the task intent.
- $\mathcal{R}_{\mathrm{proc}}=\mathbb{1}(s_{diag})\cdot\mathbb{1}(s_{act})\cdot\mathbb{1}(s_{exec})$: three binary judge checks: does $d$ correctly attribute the failures, does $a$ remove the diagnosed defects, does $p_{opt}$ actually implement $a$. The product is 1 only if all three hold, a *closed logical loop*.

The policy loss is the clipped GRPO surrogate with a KL penalty to the SFT reference.

### Why it works

The authors' account: outcome rewards are sparse and say nothing about reasoning; the rubric reward gives denser, instance-specific feedback; and the process reward supervises the optimization process so the model learns *how* to derive a better prompt, not just what one looks like. They state that removing the diagnosis check hurts most.

My read: the product gate is a conservative filter. It avoids paying for correct prompts reached through an incoherent explanation, which would teach the policy to keep producing plausible but unused diagnoses. Whether the gain comes from the structure or from extra judge-model information leaking in through the rubric and checks is not separable in these experiments.

### Evidence

**Setup.** Policy Qwen3-8B-Instruct, surrogate Qwen3-8B; benchmarks SST-5, Subj, TREC (classification), AIME-2026 and LiveBench-Math (math), IFBench (instruction following); baselines zero-shot, SFT, plain GRPO, TextGrad, SPO, Trace, GEPA, StablePrompt, PromptR1; three seeds.

**Main (authors report).** ProPO improves on the zero-shot baseline by 25.70 points on Subj and 7.8 on TREC, and reaches 71.11% on AIME-2026. Across four policy backbones the average gain is 11.26 (Qwen3-8B), 15.13 (Qwen3-4B), 14.57 (Llama3.1-8B) and 16.24 (Llama3.2-3B) points.

**Reward ablation (average accuracy, three seeds).**
| Variant | Average accuracy |
|---|---|
| Full reward | 70.24% |
| Outcome-only GRPO | 63.77% (6.47 below full) |
| w/o outcome reward | 64.47% |
| w/o rubric reward | 66.54% |
| w/o process reward | 67.35% |

**Inside the process reward.** Removing the diagnosis check gives 67.86%, the action check 68.91%, the execution check 69.92%, against 70.24% for all three.

### Limitations and open questions

The authors state: the rubric comes from a teacher model, which caps the policy's exploration; large judge models add substantial training cost, especially for long trajectories.

My read: all three reward terms depend on LLM judges or a surrogate in the same model family as the target; gains are on public benchmarks and evaluated with seeds but small differences between ablation rows (for example 69.92 versus 70.24) are within what three seeds can resolve poorly. The process checks are judged by a model that sees the trajectory, so they may reward fluent explanations. I did not see an evaluation on a different target model than the surrogate.

### How to apply

**When:** you train a small model to improve prompts or other text artifacts for a frozen model and have a cheap surrogate execution model plus a judge.

**Steps:**
1. Generate SFT data by letting a stronger model diagnose contrastive success and failure traces.
2. Write instance rubrics once, offline, and reuse them.
3. Structure the policy's output as diagnosis, rule, action, prompt.
4. Add a binary process reward as the product of three checks, and sum with outcome and rubric rewards.

**Smallest experiment:** on one classification task, train with outcome-only reward and with outcome plus the gated process reward for equal steps; compare accuracy on a held-out set over three seeds, and spot-check 50 judged trajectories by hand for judge errors.

**Pitfall:** the judge cost scales with trajectory length; budget for it.

Assessment: Skeptical. Ablations are consistent but the evidence relies on judge-based rewards and narrow public benchmarks, and the gain from the process term alone is modest.

### Connections

Prior APO falls into training-free search (APE, TextGrad-style textual gradients, evolutionary methods such as GEPA) and RL-trained optimizers with outcome-based reward. The authors add a historical-trajectory reflection step (success and failure feedback inside the reasoning), instance-level rubric rewards, and the gated process-logic reward.

Connections: the gate follows the same "credit the intermediate step" thinking as idea 6 (reward the lesson by its effect) but uses a judge model rather than a verifier, so it inherits the bias risk that idea 5 warns about when a score is reused. Alternative to outcome-only RL pipelines, and a candidate extra signal inside idea 7's GRPO setup.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards](https://arxiv.org/abs/2612.18356) — ProPO trains a Qwen3-8B prompt optimizer with GRPO on outcome, rubric and a gated process reward (product of diagnosis, action and execution judge checks), reaching 70.24% average accuracy over three seeds versus 63.77% for outcome-only GRPO and 67.35% without the process term, with gains across four policy backbones and ablations removing each of the three checks.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: created from bulletin 2026-12-15 (#10).
