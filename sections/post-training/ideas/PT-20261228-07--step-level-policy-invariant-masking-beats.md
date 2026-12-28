---
id: PT-20261228-07
title: Step-level policy-invariant masking beats trajectory-level LLM filtering for agent SFT
tldr: In synthetic multi-turn agent SFT, discarding whole trajectories with an LLM judge costs 5.45 points, while deterministic rule checks plus static policy-invariant step masking keep hard trajectories in training.
section: post-training
also_in: []
subtopic: sft-data
type: finding
tags: [agent-fine-tuning, task-synthesis, verifier, simulated-users, synthetic-reasoning-data]
aliases: [TraceCraft, policy-invariant step masking, step-level loss masking for agent trajectories]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.40269', title: 'TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments', role: origin}
related:
- {id: ENV-20261218-01, rel: combines-with}
- {id: ENV-20261215-02, rel: alternative-to}
- {id: PT-20261204-06, rel: alternative-to}
- {id: ENV-20261228-10, rel: alternative-to}
superseded_by: null
---

## Summary

Post-training tool-using agents needs realistic multi-turn trajectories, but hand-labeling does not scale and naive synthesis produces hallucinated tool arguments and policy violations. TraceCraft decouples scenarios into three independent layers (skills/tools, user profile, environment profile), rolls them out with an adaptive user simulator against 227 executable environments, and verifies with deterministic rules, an LLM judge and static or dynamic invariants. On τ²-Bench with Qwen3-4B, cleaning raw synthetic data raises the score from 20.00% to 36.70%; deterministic rules add 1.82 points and static invariants 3.61 more, while adding LLM-judge trajectory filtering lowers it by 5.45 points through simplicity bias. Training on more than 8,000 trajectories reaches 34.94% (Qwen3-4B) and 39.34% (Qwen3-8B) on a four-benchmark average versus 31.75% and 35.21% for EnvScaler, and OOD ACEBench rises from 35.9% to 49.2% on 4B. Balancing all 227 environments by downsampling dominant domains gains 7.90 points over τ²-Bench-only training at a cost of 0.52 points in-domain. Use deterministic schema and grounding checks plus static domain-policy invariants that mask only the offending assistant turns instead of dropping whole trajectories. The main caveats are that trajectories were simplified to function calling with intermediate reasoning stripped, dynamic observation invariants gave inconclusive gains, and only SFT was evaluated.

## Detail

### Problem

Post-training tool-using agents depends on realistic multi-turn interaction trajectories, yet hand-labeling them does not scale and naive synthetic pipelines produce hallucinated tool arguments or policy violations. The standard fix—using an LLM judge to discard any trajectory that fails overall task completion—silently backfires: it throws away hard, multi-step interactions that contain rich valid tool calls and biases the training set toward trivial tasks.

### Mechanism

**Trajectory-level filtering** drops an entire multi-turn conversation from SFT whenever a verifier flags an error or incomplete goal.

**Step-level masking** retains the trajectory in the training set but masks out the loss on specific erroneous assistant turns (such as an unconfirmed state mutation or an ungrounded argument) while still supervising all valid turns.

**Static vs. dynamic invariants** distinguish domain-policy rules verifiable from dialogue history (e.g., 'obtain explicit user confirmation before submitting an exchange') from state/observation consistency checks (e.g., 'reported fee must match the dollar amount returned by the tool').

**TraceCraft** separates scenario composition from execution and applies a three-layer verification pipeline:

1. **Modular scenario composition**: decouple every synthetic scenario into three independent layers grounded in an executable environment—**Skills/Tools** (what the agent can do), **User Profile** (what the user wants), and **Environment Profile** (what domain policies permit)—jointly generating tasks and initial-state-grounded success specifications.
2. **Executable rollout**: an adaptive user simulator interacts with an interchangeable agent backbone (e.g., OpenClaw) against real executable tool state transitions across 227 environments ($\tau^2$-Bench, EnvFactory, EnvScaler, $\tau$-Banking).
3. **Three-layer quality control** (Table 1):
   - **Layer 1 (General Rule-based)**: deterministic checks for structural validity (role ordering, tool-response pairing), tool invocation validity (schema conformance and grounding of entity IDs in prior observations), and behavioral consistency (redundant calls, unsupported execution claims). Structural defects reject the trajectory; localized argument errors trigger step masking.
   - **Layer 2 (General Model-based)**: an LLM judge scores semantic task completion for trajectory-level filtering—which ablations reveal actually *hurts* downstream SFT.
   - **Layer 3 (Invariant-based)**: checks **static domain-policy invariants** and **dynamic observation invariants** to apply step-level masking rather than throwing away the whole trace.
4. **Balanced multi-environment SFT**: retain >8,000 trajectories (>90,000 trainable assistant turns) and downsample over-represented domains (like $\tau^2$-Bench) when mixing all 227 environments.

### Why it works

In long-horizon multi-turn tool use, a 15-turn trajectory on a hard task may execute 13 valid tool calls and make one localized error on turn 14. Coarse trajectory-level LLM filtering discards all 13 good turns, systematically starving the student of complex multi-step planning examples and concentrating the dataset on short, easy tasks. Deterministic rule checks plus static domain-policy invariants localize the exact bad turn and mask only its loss, preserving hard-task supervision while removing toxic policy violations.

### Evidence

The authors evaluate Qwen3-4B and Qwen3-8B (non-thinking mode, matched training turn counts and hyperparameters) across 4 agent benchmarks ($\tau^2$-Bench, ACEBench Agent, AppWorld, and multi-turn/multi-step suites), comparing against EnvScaler and other synthetic datasets.

| Experiment / Ablation | Baseline | TraceCraft | Location |
| --- | --- | --- | --- |
| $\tau^2$-Bench QC ablation (Qwen3-4B): Raw synth | Base 20.00% | **36.70%** (+16.70 pp) | Sec. 3.2.1, Table 6 |
| + General Rules / + Static Invariants | Raw 36.70% | **+1.82 pp** (rules), **+3.61 pp** more (static inv.) | Sec. 3.2.1, Table 6 |
| + Model-based trajectory filtering | Rules alone | **$-5.45$ pp** (hurts via simplicity bias) | Sec. 3.2.1, Table 6 |
| Main Overall (4 benches): Qwen3-4B / Qwen3-8B | Base 27.26% / 33.43%; EnvScaler 31.75% / 35.21% | **34.94%** / **39.34%** (+3.19 / +4.13 vs EnvScaler) | Sec. 3.2.2, Table 7 |
| OOD transfer: ACEBench (4B) / AppWorld (8B) | Base 35.9% / 16.2% | **49.2%** / **20.0%** | Sec. 3.2.2, Table 7 |

Environment-coverage ablations (Fig. 5) show that balancing all 227 environments (downsampling $\tau^2$-Bench) gains +7.90 pp overall over $\tau^2$-Bench-only training at a cost of just 0.52 pp in-domain. Training peaks at epoch 4 (34.94%, Fig. 6). Dynamic invariants showed inconclusive gains over static invariants.

### Limitations and open questions

Trajectories were converted into a simplified function-calling format with intermediate reasoning stripped, leaving open how step-level masking interacts with long-CoT thinking traces. Dynamic observation invariants gave inconclusive gains, and only SFT (no downstream RL) was evaluated. My read: the $-5.45$ pp penalty from LLM trajectory filtering is a major practical warning, though teams should check whether it persists when filtering is used for on-policy RL rather than offline SFT.

### How to apply

Use TraceCraft's verification split whenever you build synthetic multi-turn tool-use SFT datasets.

1. Pull the open-source checkers (`DataCheck_Rule`, `DataCheck_MEC`) from the Ascend-SACT repo.
2. Replace whole-trajectory LLM-judge rejection with deterministic schema/grounding checks plus domain-specific static policy invariants that mask only offending assistant turns.
3. Downsample dominant easy environments so your SFT mix balances breadth across available sandboxes, and validate epoch checkpoints (peaking around epoch 4 here).

**Smallest experiment:** Take 2,000 existing synthetic multi-turn agent trajectories, fine-tune a 4B–8B model on (a) LLM-judge trajectory-filtered traces versus (b) rule + static-invariant step-masked traces with matched turn counts, and compare pass rates on both in-domain and OOD multi-turn benchmarks.

Assessment: Adopt now. Open-source pipeline with a high-leverage empirical finding—replacing trajectory-level LLM rejection with step-level policy-invariant masking immediately improves synthetic agent SFT.

### Connections

Prior synthetic trajectory suites (EnvScaler, EnvFactory) rely heavily on outcome or LLM-judge trajectory filtering. TraceCraft open-sources a modular executable synthesis + verification stack and provides a clean controlled ablation proving that trajectory-level model filtering harms SFT ($-5.45$ pp) compared to deterministic rule checks plus static-invariant step masking.

**Connections:** Directly complements **#10 (Counterfactual Tool Auditing)**, which audits outcome-verified trajectories for unqueried-tool ambiguity, and pairs with **#9 (RSI-Galaxy)** on scaling diverse executable environments for agent SFT.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](https://arxiv.org/abs/2612.40269) — On Qwen3-4B, deterministic rule checks plus static policy-invariant step masking added 1.82 and 3.61 points over raw synthetic τ²-Bench data (36.70% cleaned), while adding LLM-judge trajectory filtering cost 5.45 points; the full pipeline reached 34.94%/39.34% for 4B/8B on a four-benchmark average versus 31.75%/35.21% for EnvScaler.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: +relation alternative-to ENV-20261228-10.
- 2026-12-28: created from bulletin 2026-12-28 (#7).
