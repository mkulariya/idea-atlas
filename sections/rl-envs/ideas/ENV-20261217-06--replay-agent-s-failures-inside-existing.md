---
id: ENV-20261217-06
title: Replay an agent's failures inside existing tasks, keep the verifier, and train on them
tldr: TraceGym distils an agent's logged terminal failures into reusable failure contracts, reinstates each misleading situation inside an existing verified task, and trains with GRPO on the unchanged verifier.
section: rl-envs
also_in: []
subtopic: env-construction
type: env-design
tags: [task-synthesis, rlvr, agent-rl, verifier, replay]
aliases: [TraceGym, failure contracts, failure-conditioned environments]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-17'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.23755', title: 'TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents', role: origin}
related:
- {id: AG-20261203-09, rel: alternative-to}
superseded_by: null
---

## Summary

Terminal agents repeat the same kinds of mistake across unrelated tasks, and common remedies use failures as inference-time feedback, fine-tune on corrected or injected-error trajectories, or synthesise new tasks with new rewards. TraceGym instead distils an agent's failed terminal runs into failure contracts, each pairing a wrong decision with its correct alternative, the preconditions under which the contrast arises and the invariants construction must keep. For each contract it picks a compatible task from the TMax-15K pool and adds one bounded misleading artifact, such as an unverified log or an outdated configuration note, while keeping the instruction and the verifier byte-identical. Static, runtime and diagnostic checks filter the results: from 120 Qwen3.6-27B failures the pipeline built 2,110 statically validated environments and retained 225 in which the model failed with the intended failure code. Training with seven rounds of curriculum GRPO on each task's original verifier lifted Qwen3.6-27B on Terminal-Bench 2.1 from 48.8% to 56.2% and on TerminalWorld-Verified from 44.5% to 50.0%. The main caveat is that RFT-only and unmodified-source-task controls reached 51.9%, single-trial base success ranges from 46.1% to 55.1%, and the authors call the gaps consistent in direction rather than individually significant.

## Detail

### Problem

Terminal agents repeat the same kinds of mistake across unrelated tasks, such as declaring success without checking the output. Common remedies either use failures as inference-time feedback, fine-tune on corrected trajectories written by a stronger model, or generate new tasks around a missing capability. None makes the agent revisit the *situation* in which it erred and learn the right choice by itself.

Generic environment scaling also has a cost: building a new task and a trustworthy reward for each capability is expensive, and reward bugs get exploited. TraceGym reuses verified tasks and their verifiers, so the reward design problem disappears.

### Mechanism

**Verifier:** an executable check that maps an agent trajectory to success (1) or failure (0), such as a task's tests. **RLVR with a verifier** uses that bit as the reward.

**Terminal-Bench 2.1 (TB2.1):** 89 terminal tasks run in a container; the agent (here the Terminus-2 harness) types shell commands and the verifier checks the final state.

**TMax-15K:** a pool of terminal tasks spanning 9 domains used by prior RL work (Tmax) and as the source pool here, disjoint from TB2.1.

**GRPO and RFT:** GRPO standardises rewards within a group of rollouts; RFT (rejection fine-tuning) fine-tunes on the model's own verifier-passing rollouts.

A **failure code** is a label from a 30-code taxonomy induced from the failed traces, e.g. "verification omission" or "overclaim".

Three stages, using an LLM (GPT-5.6-Sol) for diagnosis and construction.

1. **Diagnose.** Run Qwen3.6-27B on TB2.1 and label each failed trajectory's failure points with codes. For the ten codes with evidence in the most distinct tasks, freeze a *contract* $c = (d_{\text{err}}, d_{\text{alt}}, \phi_{\text{pre}}, \mathcal{I}_{\text{inv}})$: the erroneous decision, the correct alternative, the preconditions under which the contrast arises, and the invariants (objective and verifier) that construction must keep.
2. **Synthesise.** For each contract, pick a compatible source task $x_s = (u_s, e_s, v_s)$ (instruction, environment state, verifier) from the TMax-15K pool. A generator proposes one bounded informational intervention $b$, such as an unverified log, an ambiguous comment or an outdated configuration note, added to the filesystem. It must not reveal the solution, break executability or force failure. The original task is kept as a matched control.
3. **Validate.** Static checks (only $b$ changed; $u_s$ and $v_s$ bitwise preserved; reference solutions still pass), a runtime check (no infrastructure faults) and a diagnostic match (failed attempts re-diagnosed against the intended code).
4. **Train.** Start from an RFT checkpoint, then run seven rounds of curriculum GRPO over the 225 retained environments with reward $r \in \{0,1\}$ from the verifier, no teacher demonstrations and a success-adaptive schedule.

From 120 Qwen3.6-27B failures, the pipeline built 2,110 statically validated environments, 231 in which the model failed with the intended code, and a final pool of 225.

### Why it works

The authors' argument is that the learning signal sits at the decision point: the same task now contains a tempting wrong move, so rollouts that take it fail and rollouts that check first pass, giving GRPO within-group contrast on exactly the targeted behaviour. Keeping the verifier fixed avoids rewarding the wrong thing, and a matched control (the unmodified task) lets them test whether the added file matters.

Evidence for the mechanism is partial. Attempts that finish but fail the verifier fell from 23.0% to 14.0%, and targeted codes fell 4.2 points on average against 2.1 for non-targeted codes, but the authors call the difference within noise. My read: some benefit probably comes simply from RFT plus GRPO on these tasks, as the controls suggest.

### Evidence

**Main result (Table 2).** Qwen3.6-27B on TB2.1 (89 tasks, five trials, Terminus-2): 48.8% to 56.2% (+7.4 points). Tmax-27B, RL on the same task pool from the same base without failure conditioning, reaches 50.3% under the same protocol. On the out-of-distribution TerminalWorld-Verified (200 tasks): 44.5% to 50.0%. Qwen3.5-4B, whose failures were not used, rose by +3.0 points to 20.2% on TB2.1.

**Controls (Table 3; separate evaluation batch).** RFT only 51.9% (TW 46.0%); unmodified source tasks with the same training 51.9% (TW 47.0%); uniform instead of success-adaptive curriculum 53.9%; Tmax-27B 50.3% (TW 47.0%). The authors note single-trial base success ranges from 46.1% to 55.1%, so these gaps are "consistent in direction rather than individually significant".

**Pipeline yield (Table 1).** Static pass rate 84.4% overall; fail rate on valid interactions 22.5%; diagnostic match 52.7%, with wide variation by code (12.2% for invalid strategy to 89.6% for invalid oracle).

**Pool difficulty.** Over eight rollouts, the base model solves 131 of 225 environments on seven or eight and none of 41, so the pool is easy on average.

### Limitations and open questions

The authors flag no empirical comparison with the failure-driven synthesis methods above, and the diagnostic match is described as an observational consistency check, not causal proof. Control comparisons come from a separate evaluation batch and are within base-run variability.

My read: the pipeline relies on a strong LLM (GPT-5.6-Sol) for every diagnosis and construction step, so "no teacher demonstrations" is true but the teacher still shapes the environments. Only 225 environments from 120 failures of one model were used; whether it scales or yields diminishing returns is not shown. The wins on 4B transfer may reflect general RL on terminal tasks.

### How to apply

**When to reach for it:** you have an agent with logged failures, a pool of verifiable tasks with solvable reference solutions, and an RL loop.

1. Cluster your failures into a small taxonomy; pick the 5-10 most frequent codes.
2. Write each contract (wrong move, right move, preconditions, invariants).
3. For each contract, search your task pool for tasks where the precondition arises, and add one bounded artifact; keep the verifier byte-identical.
4. Validate: reference still passes, runtime clean, control task retained.
5. Train with the verifier only, with a curriculum that favours tasks the model solves sometimes but not always.

**Pitfalls:** the added artifact must be plausible; avoid leaking the answer.

**Smallest experiment:** train on the unmodified source tasks versus the modified ones at equal rollouts, as the authors do, and compare targeted failure rates.

Assessment: Try in an experiment. A cheap way to convert logged failures into RL environments with a trusted reward, though the gains are within noise on the controls.

### Connections

Named prior work: TRACE, which contrasts successful and failed trajectories to find capability deficits and synthesises an environment with a new reward per capability; WebRL, which generates tasks from failed instructions with a learned outcome reward model; AgentRefine and TermiGen, which fine-tune on corrected or injected-error trajectories; and Tmax, RL on the same pool. TraceGym differs by recreating the *decision situation* inside an existing task with a verifier unchanged, and by learning from the agent's own rollouts instead of teacher corrections. The authors explicitly do not compare empirically against WebRL- or TRACE-style methods.

**Connections:** Idea 4 and idea 5 attack sparse terminal reward through the algorithm; this idea attacks it through the data. It combines naturally with idea 9, which also builds environments from existing artifacts.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents](https://arxiv.org/abs/2612.23755) — From 120 Qwen3.6-27B failures TraceGym built 225 validated failure-conditioned environments with unchanged instructions and verifiers, lifting TB2.1 from 48.8% to 56.2% and TerminalWorld-Verified from 44.5% to 50.0%, with RFT-only and unmodified-task controls at 51.9% inside single-trial base variance.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: created from bulletin 2026-12-17 (#6).
