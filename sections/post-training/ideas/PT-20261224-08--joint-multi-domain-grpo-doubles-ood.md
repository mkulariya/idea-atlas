---
id: PT-20261224-08
title: Joint multi-domain GRPO doubles OOD planning generalization over compute-matched experts and distillation
tldr: Pooling eight verifiable planning domains into one GRPO run nearly doubles out-of-distribution size generalization over per-domain experts at matched samples, FLOPs and updates, while multi-teacher distillation recovers only half the gap.
section: post-training
also_in: []
subtopic: rl-algorithms
type: finding
tags: [rlvr, reasoning-rl, distillation, on-policy-distillation, teacher-student]
aliases: [joint multi-domain GRPO, generalist vs expert RL post-training, Gen vs Exp vs Dist, MOPD expert consolidation]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 72
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.36734', title: 'Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning', role: origin}
related:
- {id: PT-20261224-09, rel: alternative-to}
superseded_by: null
---

## Summary

Post-training verifiable reasoning models across several domains forces a choice between per-domain RL experts, distilling those experts into one model, or one joint RL run, and without controlled comparison it is easy to credit generalist gains to extra compute or updates. The authors compare five recipes from the same base reasoning models (Gemma 4 E4B and Ministral) on 8 IPC2023 PDDL domains, scoring 480 test tasks: 240 in-distribution and 240 out-of-distribution larger problem sizes, with a binary validator reward. Eight per-domain GRPO experts (`Exp`) reach 51% overall and 23% OOD; extending them to 30 epochs with more FLOPs than the generalist (`Exp+`) gives 56% overall, 83% ID and 28% OOD, and equalizing optimizer updates (`ExpUpd`, ~1,400 per expert) leaves OOD at 23%. One joint 8-domain GRPO run (`Gen`) reaches 64% overall and 47% OOD, about twice the expert OOD rate, and on Ministral lifts overall avg@3 from 43% (`Exp`) to 62% with 11.5% fewer training FLOPs. Multi-teacher reverse-KL distillation of 7 saturated experts (`Dist`) matches `Exp+` in-distribution and adds 6 pp OOD (34%) but inherits the teachers' systematic bugs: on Miconic OOD, `Dist` produces 61/90 invalid plans from inapplicable actions versus 21/90 for `Gen`. Use joint pooling when designing multi-domain verifiable RL pipelines, but SFT-warm-start any domain with near-zero base solve rate and expect delayed phase transitions, since Spanner stays flat until epochs 19-20 before reaching 100% pass@3. The evidence covers two small open-weight models on symbolic STRIPS planning with binary rewards rather than open-ended coding or agentic tool suites, and `Gen` emits longer traces than `Dist` (14.3k vs 10.3k tokens).

## Detail

### Problem

When post-training open-weight reasoning models with verifiable RL across multiple task domains (math, coding, planning, tool use), teams face a core architectural choice: train modular per-domain experts, distill those experts into one deployment model, or train a single generalist jointly with RL. Without compute- and update-controlled comparisons, it is easy to assume generalist gains are merely extra optimizer steps or that multi-teacher distillation gives you generalist generalization for free.

### Mechanism

**PDDL** (Planning Domain Definition Language) defines symbolic classical planning problems where an external validator deterministically checks whether a generated action sequence reaches the goal (binary reward). **GRPO** updates a policy only on **mixed groups**—prompts where sampled rollouts contain both valid and invalid plans—so once a domain saturates near 99% training accuracy, binary-reward GRPO stops receiving learning signal. **MOPD** (multi-teacher on-policy/reverse-KL distillation) consolidates multiple specialized teachers into one shared LoRA adapter without requiring the validator reward.

The authors evaluate five RL post-training recipes starting from the same base reasoning models (**Gemma 4 E4B** and **Ministral**) on 8 IPC2023 PDDL domains (480 test tasks: 240 in-distribution + 240 out-of-distribution larger problem sizes, plus 5 newly created unseen adversarial domains):

1. **Exp (Equal Samples):** Eight separate per-domain experts, each trained for 20 epochs of GRPO on its own domain.
2. **Gen (Joint Generalist):** One single model trained for 20 epochs of GRPO on the union of all 8 domains.
3. **Exp+ (Equal Compute):** Continue all Gemma experts to 30 epochs so their combined training FLOPs exceed Gen's by 6.5%.
4. **ExpUpd (Equal Updates):** Train each Gemma expert with 1 prompt per update instead of 11–14 so every expert receives ~1,400 optimizer updates—matching Gen's update count.
5. **Dist (Distilled Generalist):** Distill the 7 solving `Exp+` teachers (excluding Floortile, where Base/Exp score near 0%) into a fresh LoRA adapter via reverse-KL over full vocabulary for 10 epochs (+16% compute, no validator reward).

### Why it works

Single-domain experts quickly saturate their training sizes (reaching ~99% training reward), at which point binary-reward GRPO runs out of mixed groups and reinforces domain-specific shortcuts rather than general algorithmic reasoning—even when given 1,400 updates (`ExpUpd`) or 30 epochs (`Exp+`). Pooling diverse domains in `Gen` forces shared representations to solve heterogeneous state transitions simultaneously, sustaining mixed-group gradient signal longer and inducing size-generalizable reasoning traces. Consolidating experts via `Dist` adds a multi-task regularization bonus (+6 pp OOD over `Exp+`) and preserves shorter traces, but because reverse-KL pulls the student toward each teacher's exact output distribution, it inherits their systematic OOD bugs.

### Evidence

The authors report test-set solve rates (avg@3 over 480 tasks: 240 ID + 240 OOD; Tables 1–3, Figures 2–4):

| Recipe (Gemma 4 E4B) | Overall (480) | In-Dist (240) | Out-of-Dist (240) | Notes |
| --- | --- | --- | --- | --- |
| Base | 15% | — | — | Starting checkpoint |
| `Exp` (20 ep, equal samples) | 51% | — | 23% | 8 separate models |
| `Exp+` (30 ep, +6.5% FLOPs vs Gen) | 56% | **83%** | 28% | Saturates ID, stalls OOD |
| `ExpUpd` (~1,400 updates/expert) | — | Saturates | 23% | Extra single-domain updates do not help OOD |
| `Dist` (MOPD from 7 `Exp+`, +16% FLOPs) | — | Matches `Exp+` | 34% | Beats `Exp+` 63 vs. 39 OOD tasks; 10.3k tokens |
| **`Gen` (joint 8-domain GRPO)** | **64%** | 82% | **47%** | **2x OOD** vs `Exp`/`ExpUpd`; 14.3k tokens |

On **Ministral**, `Gen` raises overall avg@3 from 10% (Base) and 43% (`Exp`) to **62%** while using **11.5% fewer training FLOPs** than `Exp` ($5.07 \times 10^{19}$ vs. $5.73 \times 10^{19}$ token-level; 13.5% fewer including attention) and beating `Exp` on 96 vs. 16 OOD tasks. On Miconic OOD tasks, `Exp+` produces 55/90 invalid plans from inapplicable actions, `Dist` worsens to 61/90, while `Gen` drops sharply to **21/90**. Two caveats emerge in training dynamics: `Gen` can cause temporary negative interference (Spanner stays flat until epoch 19–20 before jumping to 100% pass@3), and domains with near-zero base solve rate (Floortile) cannot be rescued by cross-domain GRPO alone without an SFT warm-start.

### Limitations and open questions

The authors evaluate two small open-weight models on symbolic STRIPS/PDDL planning with binary validity rewards rather than open-ended coding or agentic tool suites, and `Gen` generates longer test traces on Gemma (14.3k vs. 10.3k tokens for `Dist`). My read: the controlled `Exp+` / `ExpUpd` / `Dist` / `Gen` matrix is a textbook experimental design whose core lesson—do not split verifiable RL domains into siloed experts unless you must, and expect delayed phase-transitions on harder domains—transfers directly to multi-task RLVR pipelines.

### How to apply

When designing a verifiable RL post-training pipeline across multiple reasoning or tool domains:

1. **Pool verifiable domains into a single joint GRPO run** rather than training separate domain experts, even if individual domains show early negative interference—run long enough for delayed-rise domains to break through.
2. **Check base pass@k before RL:** any domain with near-zero initial solve rate (like Floortile) needs a small SFT kickstart before joint GRPO can produce mixed groups.
3. **Use MOPD distillation** only when you already have sunk-cost experts and need a cheap (+16% FLOPs) unified model with shorter test-time traces—not as a replacement for joint RL when training from scratch.

**Smallest experiment:** On 3–4 verifiable internal tasks, compare 3 separate LoRA GRPO runs against 1 pooled-data GRPO run at matched total FLOPs, measuring both ID accuracy and held-out harder/larger OOD instances.

Assessment: Adopt now. Controlled against equal samples, FLOPs, and updates across two model families, joint multi-domain GRPO is clearly superior to per-domain experts or expert distillation for OOD generalization.

### Connections

While frontier reasoning labs pool verifiable tasks in RL post-training, this is one of the cleanest open-weight controlled ablations separating sample count, FLOPs, optimizer updates, multi-teacher consolidation (`Dist`), and joint RL (`Gen`), proving that pooling domains—not extra compute—drives OOD reasoning generalization. Connections: complements Idea 9's tool-using GRPO recipe and warns against over-relying on distillation alone when teachers have systematic OOD failure modes (compare Idea 10, where distillation beat RL for a classification/monitoring task rather than generative search).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning](https://arxiv.org/abs/2612.36734) — Across two base models on 8 PDDL domains, one joint GRPO run over pooled domains reached 64% overall and 47% OOD vs 51%/23% for equal-sample per-domain experts and 56%/28% for FLOP-matched extended experts, while multi-teacher reverse-KL distillation reached only 34% OOD and worsened invalid-action plans on Miconic OOD (61/90 vs 21/90).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation alternative-to PT-20261224-09.
- 2026-12-24: created from bulletin 2026-12-24 (#8).
