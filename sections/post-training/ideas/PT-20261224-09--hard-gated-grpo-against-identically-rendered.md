---
id: PT-20261224-09
title: Hard-gated GRPO against identically rendered reference anchors doubles tool-planning accuracy over trace SFT
tldr: Constraint-gated GRPO that compares each rollout against an identically rendered reference plan lets a 4B tool agent trained from final outputs only reach 80.1% Final Surpass, nearly doubling trace-imputation SFT (43.7%).
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: recipe
tags: [agent-rl, rlvr, reward-shaping, rubric-reward, verifier, reward-hacking]
aliases: [Anchored GRPO, anchored comparative feedback, hard-gated anchored reward, Final Surpass]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.36912', title: 'Learning to Surpass: Training Tool-Using Agents with Anchored Feedback', role: origin}
related:
- {id: PT-20261224-08, rel: alternative-to}
- {id: PT-20261224-05, rel: combines-with}
- {id: PT-20261230-04, rel: alternative-to}
superseded_by: null
---

## Summary

Enterprise datasets often hold human-authored final plans and reports but no logs of the intermediate tool calls that produced them, and the usual workaround is prompting a teacher to impute synthetic tool traces for SFT, which caps the student at imitating the reference. The authors instead train tool-using agents (Qwen3-4B and Gemma-4-E4B-it) with Anchored GRPO: the candidate JSON plan and the dataset's reference plan are rendered in identical templates, a judge scores both on a 1-5 rubric to yield loss, tie or win, and a multiplicative gate zeroes the preference reward whenever a deterministic constraint checker rejects the plan. The policy thus discovers its own tool-call trajectories online without any ground-truth intermediate traces. On TripTailor (703 tool-augmented travel-planning requests), Anchored GRPO reaches 80.1% Final Surpass (valid constraints and an LLM or reward-model win) versus 43.7% for imputed-trace SFT, 34.1% for the base model and 52.6% for the Gemini-3.0-Pro teacher. Unanchored pointwise Score GRPO instead reaches 97.9% macro rationality but only 38.5% LLM win rate, and imputed-trace SFT's LLM win rate (39.5%) falls below the base model's 45.4%. Human reference anchors beat synthetic Gemini anchors mainly on holistic preference (61.6% vs 43.2% LLM wins), and the recipe transfers to Gemma-4-E4B-it, raising validity from 46.7% to 84.6% and independent reward-model win rate from 60.9% to 81.2%. Use it when you have outcome-only gold examples, a sandboxed tool environment and deterministic validators for every hard constraint; the main caveats are the single-pass, non-interactive travel benchmark and reliance on an LLM judge during training.

## Detail

### Problem

Real-world enterprise datasets (travel itineraries, SQL reports, configuration plans, financial memos) routinely contain thousands of human-authored final outputs but zero logs of the intermediate tool calls that produced them. The standard workaround—prompting a frontier teacher to impute synthetic tool traces and running SFT—is brittle and structurally capped at imitating the reference rather than beating it. Conversely, naive RL with a pointwise LLM judge often hacks hard constraints at the expense of holistic quality.

### Mechanism

In **tool-augmented planning**, a policy $\pi_\theta$ interleaves database/API tool calls $a_t$ and observations $o_t$ to emit a structured final plan $y(\tau)$ that must satisfy both **verifiable hard constraints** $\mathcal{C}(\tau) \in \{0, 1\}$ (valid entities, budget limits, no duplicate venues, realistic durations) and soft holistic preferences. **Pointwise LLM judges** score a single output on a 1–5 scale, which is vulnerable to calibration drift and formatting bias; **pairwise/anchored comparative judges** compare a candidate against a fixed reference $\tilde{y}$ rendered in the exact same schema.

The authors train tool-using agents (Qwen3-4B and Gemma-4-E4B-it, with thinking tokens disabled so the agent emits tool calls and JSON plans directly) using **Anchored GRPO**:

1. **Identical rendering:** Both the agent's generated JSON plan $y$ and the dataset's reference plan $\tilde{y}$ are rendered into identical text templates so surface formatting biases cancel out.
2. **Anchored comparative preference:** A judge $J(x, y, \tilde{y})$ scores both plans on a 1–5 scale under a fixed rubric, yielding $s \in \{\text{loss}, \text{tie}, \text{win}\}$ (win strictly when candidate score exceeds reference score).
3. **Hard-gated reward:** Constraint satisfaction gates the preference reward multiplicatively: $R(\tau) = \mathcal{C}(\tau) \cdot (r_{\text{pref}}(s) + r_{\text{rule}}(\tau))$. Any plan violating a hard constraint receives zero preference credit, forcing the policy to satisfy all verifiable rules *and* surpass the reference anchor.
4. **GRPO optimization:** The policy discovers its own multi-step tool-use trajectories online without ever needing ground-truth intermediate tool traces.

### Why it works

Imitation learning on imputed traces trains the model to mimic the reference distribution, which under a strict-win criterion produces ties or slight regressions rather than improvements (SFT's LLM win rate actually *fell* below the untrained base model). Unanchored pointwise Score GRPO gives the optimizer no moving target for holistic quality, so optimization pressure collapses onto the easy-to-verify constraints (97.9% macro rationality) while quality craters (38.5% LLM win rate). Anchoring each rollout against an identically rendered reference plan locks in a clear quality bar while neutralizing surface-level judge biases.

### Evidence

The authors evaluate on TripTailor (703 tool-augmented travel-planning requests; Table 1, Appendix J, Appendix S):

| Method (Qwen3-4B unless noted) | Macro Rationality | LLM Win Rate | Final Surpass (Valid $\wedge$ (LLM $\vee$ RM)) |
| --- | --- | --- | --- |
| Base Qwen3-4B | 47.5% | 45.4% | 34.1% |
| Imputed-trace SFT | 60.2% | 39.5% | 43.7% |
| Gemini-3.0-Pro (teacher) | — | — | 52.6% |
| Score GRPO (unanchored pointwise) | **97.9%** | 38.5% | — |
| Syn-Anchored GRPO (Gemini anchors) | — | 43.2% | 74.4% |
| **Anchored GRPO (human anchors)** | 94.5% | **61.6%** | **80.1%** |

Anchored GRPO more than doubles Base (34.1% $\rightarrow$ 80.1%), nearly doubles imputed-trace SFT (43.7% $\rightarrow$ 80.1%), and beats the Gemini-3.0-Pro teacher (52.6%) by 27.5 points. Replicating the exact recipe on a second model family (**Gemma-4-E4B-it**) raises validity from 46.7% to **84.6%** and independent reward-model win rate from 60.9% to **81.2%**. Human reference anchors outperform synthetic Gemini-generated anchors primarily on holistic preference (61.6% vs. 43.2% LLM wins).

### Limitations and open questions

The authors evaluate a single-pass, non-interactive travel-planning benchmark (no multi-turn user clarification) and rely on an LLM judge during training (though cross-checked with an independent reward model). My read: the stark contrast between Score GRPO (97.9% constraints, 38.5% LLM wins) and Anchored GRPO (94.5% constraints, 61.6% LLM wins) is the clearest empirical demonstration yet of why pairwise reference anchoring matters whenever you mix verifiable constraints with soft quality rubrics.

### How to apply

When you have outcome-only gold examples (reports, plans, itineraries, structured specs) and a sandboxed tool environment:

1. Skip trace-imputation SFT beyond a minimal format warm-start if needed; run GRPO directly in the tool sandbox.
2. Write deterministic validators for every hard constraint $\mathcal{C}(\tau)$ and gate the soft preference reward multiplicatively so invalid outputs never receive judge credit.
3. Render candidate and reference outputs through the **exact same canonical template** before passing them to a comparative judge (strict win > tie > loss).

**Smallest experiment:** On 200 outcome-only planning tasks with a deterministic constraint checker, compare 1 epoch of imputed-trace SFT against 1–2 epochs of Anchored GRPO on a 4B–8B model, evaluating both constraint pass rate and blind pairwise win rate on a held-out RM.

Assessment: Adopt now. Hard-gated, identically rendered anchored GRPO cleanly solves the outcome-only tool-training problem and avoids the constraint-overfitting trap of pointwise judge RL.

### Connections

Rather than imputing synthetic tool traces for SFT or using fragile pointwise judge rewards, this paper shows that outcome-only datasets can directly supervise tool-use RL via hard-gated, identically rendered anchor comparisons—outperforming both the teacher model and unanchored GRPO across two model families. Connections: pairs cleanly with Idea 5 (if your comparative judge exhibits nonmonotone tail misalignment, pool its scores) and Idea 8 (pooling multiple tool-planning domains under Anchored GRPO is a natural next step).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [Learning to Surpass: Training Tool-Using Agents with Anchored Feedback](https://arxiv.org/abs/2612.36912) — Anchored GRPO on 703 TripTailor tool-planning requests reaches 80.1% Final Surpass for Qwen3-4B versus 43.7% for imputed-trace SFT, 34.1% for the base model and 52.6% for the Gemini-3.0-Pro teacher, while unanchored pointwise Score GRPO hits 97.9% constraints with only 38.5% LLM wins; on Gemma-4-E4B-it validity rises 46.7% to 84.6% and reward-model win rate 60.9% to 81.2%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to PT-20261230-04.
- 2026-12-24: created from bulletin 2026-12-24 (#9).
