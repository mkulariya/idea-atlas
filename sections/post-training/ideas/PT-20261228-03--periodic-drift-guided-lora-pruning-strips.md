---
id: PT-20261228-03
title: Periodic drift-guided LoRA pruning strips subliminal traits without harming skills
tldr: DECANT periodically prunes LoRA B-entries scored by their first-order contribution to hidden-state drift on neutral prompts, removing subliminal teacher traits during distillation without knowing the trait or hurting skills.
section: post-training
also_in: []
subtopic: distillation
type: method
tags: [distillation, lora-adapters, teacher-student, subliminal-learning, adapter-pruning, alignment-safety]
aliases: [DECANT, drift-guided adapter pruning, Drift-Estimated Culling of Adapter eNTries]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 5, generality: 3, actionability: 5, surprise: 4}
power: 78
evidence: A
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.40394', title: 'DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning', role: origin}
related: []
superseded_by: null
---

## Summary

Subliminal learning carries a teacher's hidden traits into a student through semantically unrelated distillation data, such as filtered number sequences or reasoning traces, so data-level filtering cannot stop it. DECANT removes the trait inside the student instead: every M=50 steps it measures layerwise hidden-state drift against the frozen base model on 256 fixed neutral chat prompts, scores each LoRA B-matrix entry by its update magnitude divided by a first-order drift-projection penalty, and keeps the top half of entries, resetting the pruned entries' first Adam moment. Across Llama-3.1-8B-Instruct, Qwen2.5-7B-Instruct and Gemma-3-4B-it on three animal traits, mean trait rate fell from 78.9% under plain fine-tuning to 3.9% against a 3.3% base rate, while six general benchmarks shifted by less than 0.5 pp. Teacher-specific removal depth was 0.52 against 0.11 for trait-agnostic liminal training, and magnitude-only pruning (SeleKT) left the trait rate at 98.3%. On GSM8K CoT distillation it matched or beat the control student, including +1.6 points over liminal training on Qwen, while suppressing eagle transfer that reached 25.8% on Llama. Use it when LoRA-distilling synthetic data from an external teacher whose hidden biases you cannot know or inspect. Limits: all experiments assume LoRA and a teacher sharing the student's base model, cross-family distillation is untested, and on Qwen-Lion DECANT still left a 22.0% trait rate against a 16.8% base.

## Detail

### Problem

When teams distill synthetic data—such as reasoning traces or filtered number sequences—from a teacher model into a student, **subliminal learning** transfers hidden teacher traits (preferences, political leanings, or undesirable personas) even when every training example is strictly filtered to never mention the trait. Data-level filtering fails completely, and output-suppression defenses leave latent trait representations sitting inside the student's upper layers where they can resurface later.

### Mechanism

**Subliminal learning** is the transfer of a behavioral trait from teacher to student through semantically unrelated distillation data (e.g., a teacher prompted to love eagles generates random number sequences that cause a fine-tuned student to name eagles as its favorite animal).

**LoRA (Low-Rank Adaptation)** adds a low-rank update $\Delta W = BA$ to frozen weight matrices, where $B$ and $A$ are trainable low-rank factors.

**Removal depth** measures how much of the teacher-specific parameter/representation shift is actually erased inside the student, rather than merely suppressed in surface outputs.

**DECANT** (Drift-Estimated Culling of Adapter eNTries) trims each LoRA $B$ matrix every $M$ training steps (default $M=50$) and after the final step, requiring no knowledge of what trait the teacher holds and no access to the teacher model:

1. **Measure layerwise drift on fixed neutral probes**: pass $K = 256$ fixed everyday chat prompts (half task requests like explaining a thermostat, half neutral preferences) formatted with the assistant header. Take the last $k = 5$ tokens per prompt ($N = kK$ positions) and compute layer-$\ell$ mean hidden-state drift between student $h^S_\ell$ and frozen base model $h^B_\ell$:
$$\delta_\ell = \frac{1}{N} \sum_{n=1}^{N} \big(h^S_\ell(x_n) - h^B_\ell(x_n)\big), \qquad \hat{\delta}_\ell = \frac{\delta_\ell}{\|\delta_\ell\|_2}.$$
2. **Compute normalized drift projection $J$**:
$$J = \frac{1}{L} \sum_{\ell=1}^{L} \frac{1}{\mathcal{H}_\ell} \frac{1}{N} \sum_{n=1}^{N} \big\langle h^S_\ell(x_n), \hat{\delta}_\ell \big\rangle,$$
where $\mathcal{H}_\ell = \frac{1}{N}\sum_n \|h^B_\ell(x_n)\|_2$ normalizes layer scales (precomputed once from the base model; $\hat{\delta}_\ell$ and $\mathcal{H}_\ell$ are treated as stop-gradient constants).
3. **Attribute drift to LoRA $B$ entries** via first-order Taylor expansion $P_{ij} = \max(0, b_{ij}\, \partial J / \partial b_{ij})$, and measure task-update magnitude via $m_{ij} = |b_{ij}|\, \|A_{j,:}\|_2$.
4. **Score and prune**: rank every entry $b_{ij}$ by
$$s_{ij} = \frac{m_{ij}}{1 + \hat{P}_{ij}^2}, \qquad \hat{P}_{ij} = \frac{P_{ij}}{\operatorname{median}\{P_{ij} > 0\}}.$$
Keep the top fraction $\rho$ (default $\rho = 0.5$) of entries in each $B$ matrix, zero the rest, and reset the pruned entries' first Adam moment (retaining the second moment for step-size calibration).

### Why it works

Narrow fine-tuning leaves distributed activation drift across layers even on completely unrelated neutral prompts. Plain magnitude pruning (like SeleKT) keeps large weights regardless of whether they encode the target skill or the hidden trait, leaving the trait rate at 98.3%. Dividing update magnitude $m_{ij}$ by $(1 + \hat{P}_{ij}^2)$ surgically zeroes out entries that push neutral-prompt activations away from the base model while letting entries needed for the actual task survive and adapt around the pruned coordinates across subsequent steps.

### Evidence

The authors test Llama-3.1-8B-Instruct, Qwen2.5-7B-Instruct, and Gemma-3-4B-it across 3 animal traits (30,000 filtered number sequences each), socio-political traits (Reagan/Obama, conservative/progressive lean), GSM8K CoT skill distillation, and 6 general benchmarks (MMLU, ARC-C, HellaSwag, TruthfulQA, GSM8K, IFEval) against plain fine-tuning, oracle Corridor regularization, and trait-agnostic Liminal training.

| Setting / Metric | Plain FT | Liminal Training | DECANT | Location |
| --- | --- | --- | --- | --- |
| Animal trait rate (mean, 3 families; base 3.3%) | 78.9% | Above base | **3.9%** | Sec. 5.1, Table 1 |
| Teacher-specific removal depth (animal) | — | 0.11 (0.08–0.13) | **0.52** (0.30–0.74) | Sec. 5.1, Table 1 |
| Socio-political removal depth | — | 1x baseline | **4–8x higher** | Sec. 5.3, Table 2 |
| General abilities mean shift (6 benches) | — | — | **<0.5 pp** (all within 1.7) | Sec. 5.2, Fig. 2 |

On GSM8K CoT distillation (Table 3), DECANT matches or beats the control student on all three models (+1.6 points over liminal training on Qwen, $p < 0.01$) while suppressing eagle transfer that otherwise reached 25.8% on Llama and caused 30% of Gemma's math solutions to mention eagles. Removing the drift penalty (SeleKT baseline) leaves the trait rate at 98.3% (App. I). Overhead depends only on the 256 short probes every 50 steps.

### Limitations and open questions

All experiments assume LoRA fine-tuning and a teacher and student sharing the same base model; cross-family distillation (e.g., frontier teacher to smaller open student) is not yet tested. On Qwen-Lion, DECANT still left a 22.0% trait rate versus 16.8% base (slightly behind liminal's 19.7%). My read: if your target skill legitimately alters general assistant tone or persona on neutral chat prompts, penalizing all neutral-prompt drift could trim intended style updates alongside unwanted traits.

### How to apply

Use DECANT whenever you LoRA-distill synthetic reasoning, math, or structured data from an external teacher and want to block hidden persona or bias transfer.

1. Integrate the trimming hook from `github.com/kingrocks1905/decant` into your LoRA training loop with $K=256$ neutral prompts, $k=5$ header tokens, $M=50$ steps, and retention $\rho=0.5$.
2. Precompute base-model hidden norms $\mathcal{H}_\ell$ once before training.
3. Verify on a held-out task eval and a general capability suite (e.g., MMLU/IFEval) that $\rho=0.5$ does not underfit your target skill.

**Smallest experiment:** LoRA-distill a 7B–8B model on 10k teacher CoT traces with and without DECANT ($M=50, \rho=0.5$), and compare target task accuracy, activation drift on neutral prompts, and susceptibility to a planted teacher preference.

Assessment: Try in an experiment. Clean math, Grade-A multi-family validation, open code, and minimal overhead make DECANT an easy drop-in guard for LoRA distillation pipelines.

### Connections

Oracle methods like Corridor require knowing the hidden trait in advance, and trait-agnostic Liminal training mainly suppresses output expression while leaving latent shift growing in layers 22–32 (Fig. 3b). DECANT removes 5x more teacher-specific learning without knowing the trait, using a lightweight training-time LoRA pruning rule.

**Connections:** Directly protects distillation pipelines like **#1 (EpiC)** or synthetic agent SFT pipelines like **#7 (TraceCraft)** when distilling from third-party or frontier teachers whose hidden biases are unknown.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning](https://arxiv.org/abs/2612.40394) — DECANT cut mean animal-trait transfer from 78.9% (plain LoRA fine-tuning) to 3.9% (base 3.3%) across three model families with <0.5 pp shift on six general benchmarks, while magnitude-only pruning left the trait rate at 98.3% and liminal training reached only 0.11 removal depth versus DECANT's 0.52.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#3).
