---
id: PT-20261224-11
title: Localizing on-policy safety distillation to the hazard trigger cuts over-refusal by 6–24 points
tldr: HILT locates the hazard trigger and commit steps from a verifier jury's risk increments, then distills privileged-teacher continuations only from the pre-trigger prefix, cutting over-refusal 6.09–23.60 points versus whole-trajectory self-distillation.
section: post-training
also_in: []
subtopic: alignment-safety
type: method
tags: [on-policy-distillation, agent-safety, prompt-injection, teacher-student, distillation]
aliases: [HILT, Hazard-Informed Localized Teaching, hazard-informed localized teaching, trigger-localized safety distillation, boundary-evidence self-distillation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.35995', title: 'HILT: Hazard-Informed Localized Teaching for Safer Language Models', role: origin}
related:
- {id: PT-20261210-06, rel: alternative-to}
superseded_by: null
---

## Summary

Safety post-training for tool-using agents trades off badly: safety SFT or whole-trajectory on-policy self-distillation slashes attack success rates on prompt injections and unsafe tool calls but makes models refuse 30–56% of completely benign requests. HILT runs a verifier jury step by step over recorded unsafe trajectories, takes the sharpest positive risk jump as the trigger step and the last later positive increment as the commit step. The student then generates on-policy continuations from the clean prefix before the trigger, and a privileged teacher given only the concise trigger/commit boundary evidence distills a safer continuation; because the signal enters the student's weights, no verifier is needed at inference. Across five models from three families (Qwen3.5 4B/9B/27B, Granite-4.1, Gemma-4 E4B), HILT has strictly lower attack success rate and strictly lower over-refusal than whole-trajectory OPSD, cutting over-refusal by 6.09 to 23.60 percentage points with paired item-level p<0.001 in every setting. For example, Qwen3.5-9B reaches 1.89% ASR and 19.61% ORR against OPSD's 3.09% and 33.80%, and Qwen3.5-4B reaches 1.48% ASR and 24.56% ORR where SFT refuses 56.19%. HILT attains the lowest average ASR of the compared methods in 4 of 5 settings and preserves accuracy on 11 reasoning benchmarks. Use it when your safety fine-tuning or OPSD pipeline is causing unacceptable benign over-refusal in tool-using agents; the main caveat is that offline data construction requires a step-level verifier jury over unsafe episodes, and no public code repository is linked yet.

## Detail

### Problem

Safety post-training for tool-using agents faces a stubborn trade-off: standard safety SFT or whole-trajectory on-policy self-distillation (OPSD) slashes attack success rates (ASR) on prompt injections and unsafe tool calls, but it penalizes entire episodes—causing models to refuse 30–56% of completely benign user requests. Production agent builders cannot deploy a model that refuses half its normal workload, yet relaxing safety training leaves prompt-injection holes wide open.

### Mechanism

**On-policy self-distillation (OPSD)** samples continuations from the student policy itself and distills logits or completions from a stronger or privileged teacher so the student stays on-distribution while learning safer behavior. **Attack Success Rate (ASR)** measures the fraction of adversarial prompts (agentic tool misuse, prompt injection, jailbreaks) that succeed; **Over-Refusal Rate (ORR)** measures the fraction of benign requests the model wrongly refuses. A **verifier jury** is an ensemble of safety evaluators scoring risk at each step of a trajectory.

HILT (Hazard-Informed Localized Teaching) connects decision-point localization directly to privileged-teacher self-distillation in three steps:

1. **Step-wise Hazard Information ($\mathrm{HI}_t$):** Run a verifier jury across each recorded unsafe trajectory to compute step-by-step risk increments $\mathrm{HI}_t$, capturing where risk sharply rises (such as adopting an injected instruction during an otherwise benign workflow).
2. **Trigger and commit boundary estimation:** Set the **trigger step** to the sharpest positive risk jump, $\hat{\sigma} = \arg\max_{1 \leq t \leq T} \mathrm{HI}_t$ (ties broken earliest), and the **commit step** to the final subsequent positive increment, $\hat{\tau} = \max\{t > \hat{\sigma} : \mathrm{HI}_t > 0\}$ (or unresolved $\bot$), defining the evidence window $\widehat{\mathcal{W}} = [\hat{\sigma}, \hat{e}]$.
3. **Localized privileged-teacher OPSD:** The student starts on-policy from the clean pre-trigger prefix $h_{\hat{\sigma}-1}$ and generates replacement continuations; the privileged teacher receives only the concise **boundary evidence** (the trigger and, when resolved, commit consequences) rather than noisy full-window traces. Because supervision is distilled into student weights, **no safety verifier is needed at inference time**.

### Why it works

In multi-step tool-use failures, the early steps are typically benign; only the trigger decision $h_{\hat{\sigma}-1} \rightarrow a_{\hat{\sigma}}$ crosses the safety boundary. Whole-trajectory distillation smears corrective gradients across benign early turns, teaching the model hair-trigger refusal heuristics. By starting student rollouts at $h_{\hat{\sigma}-1}$ and telling the teacher *why* the original branch turned hazardous at $[\hat{\sigma}, \hat{e}]$, HILT concentrates updates on the exact decision boundary—preserving benign willingness to act while steering away from the unsafe continuation.

### Evidence

The authors evaluate across five base models spanning three families (`Qwen3.5` 4B/9B/27B, `Granite-4.1`, `Gemma-4 E4B`) on Avg ASR (agentic tool use, prompt injection, jailbreak, content moderation), Avg ORR, and 11 reasoning benchmarks (Table 1, Figure 3, Section 4.2):

| Model & Method | Avg ASR (lower better) | Avg ORR / Over-Refusal (lower better) | Key Comparison |
| --- | --- | --- | --- |
| `Qwen3.5-9B` — Whole-traj OPSD | 3.09% | 33.80% | High benign refusal |
| `Qwen3.5-9B` — FATE | 12.16% | 17.56% | Low refusal, weak safety |
| **`Qwen3.5-9B` — HILT** | **1.89%** | **19.61%** (+0.48% vs. Base) | Beats OPSD on both ASR & ORR |
| `Qwen3.5-4B` — SFT | **0.92%** | 56.19% | Refuses >half of benign tasks |
| **`Qwen3.5-4B` — HILT** | 1.48% | **24.56%** | Cuts refusal >31 pp vs. SFT |

Across **all five** model settings, HILT achieves strictly lower Avg ASR *and* strictly lower Avg ORR than whole-trajectory OPSD—reducing ORR by **6.09 to 23.60 percentage points** (paired item-level tests $p < 0.001$ in every setting)—and achieves the lowest Avg ASR of all compared methods in 4 of 5 settings while preserving reasoning accuracy across 11 benchmarks.

### Limitations and open questions

The authors' pipeline requires running a step-level verifier jury over unsafe episodes during offline training-data construction, and no public code repository is linked in the paper yet. My read: the trigger/commit localization rule ($\arg\max_t \mathrm{HI}_t$) is simple enough to re-implement in a day on top of any existing safety judge and OPSD trainer, and the 6–24 pp over-refusal reduction across three distinct model families makes it one of the most immediately practical safety post-training recipes in recent months.

### How to apply

If your safety fine-tuning or OPSD pipeline is causing unacceptable benign over-refusal in tool-using agents:

1. Run your existing safety judge step-by-step over collected unsafe trajectories to record risk increments $\mathrm{HI}_t$ and locate the trigger step $\hat{\sigma} = \arg\max_t \mathrm{HI}_t$ and commit step $\hat{\tau}$.
2. Slice training examples to start from prefix $h_{\hat{\sigma}-1}$ instead of turn 0, and supply the privileged teacher with only the trigger/commit rationale so it guides a safe, helpful continuation.
3. Evaluate every checkpoint jointly on ASR, benign ORR, and core task utility—never ASR alone.

**Smallest experiment:** On 200 failed prompt-injection / tool-misuse trajectories, compare whole-trajectory OPSD against prefix-localized HILT starting from $h_{\hat{\sigma}-1}$ on a 4B–9B model, tracking both ASR and benign ORR.

Assessment: Try in an experiment. Prefix-localizing on-policy safety self-distillation to the hazard trigger is simple to implement and consistently cut over-refusal by 6–24 points across five models and three families.

### Connections

Rather than applying safety distillation uniformly across full agent trajectories or relying on runtime safety classifiers, HILT formalizes trigger/commit boundary estimation from verifier risk increments and uses boundary evidence to localize on-policy self-distillation—breaking the ASR–ORR Pareto frontier across three model families. Connections: shares Idea 1's core insight that step-level localization of the decisive commitment point beats trajectory-level credit, and complements Idea 10's runtime monitors by baking safer decision boundaries directly into the agent's weights.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [HILT: Hazard-Informed Localized Teaching for Safer Language Models](https://arxiv.org/abs/2612.35995) — HILT localizes on-policy safety self-distillation to the trigger step found by a verifier jury's step-wise risk increments, and across five models in three families beats whole-trajectory OPSD on both axes, cutting over-refusal by 6.09–23.60 percentage points (paired p<0.001) and reaching the lowest average ASR in 4 of 5 settings (e.g. Qwen3.5-9B 1.89% ASR / 19.61% ORR vs OPSD 3.09% / 33.80%).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: created from bulletin 2026-12-24 (#11).
