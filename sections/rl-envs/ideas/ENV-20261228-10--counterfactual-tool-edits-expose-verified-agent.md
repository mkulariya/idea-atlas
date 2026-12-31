---
id: ENV-20261228-10
title: Counterfactual tool edits expose verified agent refusals with identical failed traces
tldr: Perturbing one unqueried tool output offline exposes verifier-approved agent refusals whose logged trace is identical to a failed run in a solvable world.
section: rl-envs
also_in: [post-training]
subtopic: verifiers-rewards
type: method
tags: [abstention, verifier, grader-audit, rlvr, agent-evaluation, information-flow]
aliases: [counterfactual witness search, single-entry counterfactual audit, 'Same Trace, Opposite Outcomes', lucky refusal audit, counterfactual tool edits]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 3, generality: 4, actionability: 4, surprise: 4}
power: 71
evidence: C
first_seen: '2026-12-28'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.40487', title: 'Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools', role: origin}
related:
- {id: ENV-20261126-01, rel: combines-with}
- {id: PT-20261224-01, rel: alternative-to}
- {id: PT-20261228-07, rel: alternative-to}
- {id: AG-20261231-06, rel: alternative-to}
superseded_by: null
---

## Summary

Rejection sampling fine-tuning (RFT) trains on every rollout an outcome verifier scores as fully correct, and when benchmarks include impossible tasks the verifier awards full credit whenever the agent declares UNSOLVABLE — even if it stopped without consulting a decisive tool, so training on such lucky refusals can teach early quitting on solvable tasks. The author builds paired deterministic Linux terminal worlds: four anonymous executables, three input-output examples, a target input and 16 permitted solution paths, with impossible counterparts made by changing one tool output so no path matches all three examples. The offline auditor freezes every tool input-output pair the agent actually queried, perturbs one unqueried tool return, re-enumerates all 16 paths, and reports the exact unqueried (tool, input) pair whenever the true verdict flips while the logged trace stays bit-identical. With Qwen3.5-9B fine-tuned on 47 selected trajectories across 24 worlds (one rollout per policy per world), correct first submissions rose from 2 to 15, including 7 correct refusals; 4 of those 7 refusals shared a bit-identical trace with a failed run in a paired solvable world, and the audit flagged 6 of 15 successes (5 refusals, 1 solution), including 2 from world pairs the agent solved on both sides. Use it when curating RFT or RLVR data that carries UNSOLVABLE or abstention rewards: keep the opening exploration turns, treat the final stopping turn separately, and flag verified refusals whose trace remains valid under a feasible counterfactual world. The main caveat is scale: one generator, one fine-tuned adapter, one rollout per world, no released code, the audit needs an executable tool model with an enumerable solution space, and whether retraining after revising flagged traces improves downstream accuracy is not measured.

## Detail

### Problem

Rejection Sampling Fine-Tuning (RFT) trains agents on every rollout that earns full credit from an outcome verifier. When benchmarks include impossible tasks to teach selective abstention, a verifier awards full credit whenever an agent declares `UNSOLVABLE` in an impossible world—even if the agent stopped prematurely without checking a decisive tool. Fine-tuning on such 'lucky' refusals teaches the model to give up early on solvable tasks.

### Mechanism

**Rejection Sampling Fine-Tuning (RFT)** collects agent rollouts, retains those verified as correct by an outcome checker, and fine-tunes the policy on the retained trajectories.

**Selective abstention (refusal)** is explicitly declaring a task `UNSOLVABLE` when no valid solution exists, distinct from running out of turns.

A **counterfactual witness** here is a single unqueried tool input-output change that preserves every interaction the agent actually observed while flipping the ground-truth feasibility of the world.

The author constructs a controlled deterministic Linux terminal environment and an offline trajectory auditor:

1. **Paired deterministic worlds**: each world exposes 4 anonymous deterministic executables with heterogeneous CLI interfaces (`stdin`, positional arg, `-i`, `--data`), 3 input-output examples $(x_i, y_i)_{i=1}^3$, and a target input. The permitted solution space $P$ has 16 paths (4 single-tool, 12 ordered two-tool pipelines). Every solvable world has exactly one feasible path; 8 impossible counterparts (L3) are created from solvable worlds (L1/L2) by changing a single tool output $g(v) \to g(v \|\texttt{!})$ so zero paths match all three examples.
2. **Offline counterfactual witness search**: given any verifier-approved trajectory (refusal or solution), freeze every tool input-output pair that the agent actually queried during the episode. Systematically perturb **one unqueried tool return**, re-enumerate all 16 permitted paths, and test whether the true verdict flips (e.g., turning an impossible world into a solvable one).
3. **Emit the distinguishing query**: whenever a single-entry counterfactual world flips the verdict while keeping the entire logged trace bit-identical, output the exact unqueried `(tool, input)` pair as a reviewable witness—telling a data curator precisely what question the agent failed to ask before stopping.

### Why it works

An outcome verifier checks only whether the final answer matches the hidden world state; it is blind to *epistemic justification*—whether the agent's observed tool outputs actually ruled out all feasible solutions. In deterministic tool spaces, two worlds that agree on every queried input can disagree on an unqueried one. Searching for single-entry counterfactuals directly tests whether the logged trace logically entails the submitted verdict, cleanly separating justified abstention from lucky premature quitting.

### Evidence

Evaluated with Qwen3.5-9B fine-tuned on 47 selected trajectories across 24 synthetic worlds (16 solvable, 8 impossible; 8 paired solvable/impossible worlds), one rollout per policy per world.

| Metric / Audit Result | Count | Detail / Location |
| --- | --- | --- |
| Correct first submissions (Base $\to$ Fine-tuned) | 2 $\to$ **15** (of 24) | Includes 7 correct refusals (Abstract, Sec. 4.1) |
| Observed bit-identical trace collisions | **4 of 7** correct refusals | Matched a failed run in a solvable world (Abstract, Sec. 4.2) |
| Offline single-entry counterfactual audit flags | **6 of 15** successes | Recovers all 4 collisions + 2 more (5 refusals, 1 solution; Sec. 5) |

Notably, the two extra flagged successes came from world pairs where the agent solved *both* sides—showing that even paired evaluation sets miss premature or under-verified stopping decisions that single-entry counterfactual search catches.

### Limitations and open questions

Evidence is small-scale and proof-of-concept (Evidence grade C): 24 synthetic worlds from one generator, one fine-tuned adapter, one rollout per world, and no code released. The audit requires an executable model of the tools and an enumerable solution space, and the author has not yet measured whether retraining after revising flagged traces improves downstream accuracy. My read: the exact enumeration won't scale verbatim to open-ended web or SWE repos, but the *principle*—checking whether an agent's refusal actually probed all plausible candidates before RFT—transfers cleanly to any tool-use curation pipeline.

### How to apply

Use counterfactual witness auditing whenever you curate RFT or RLVR trajectories that include `UNSOLVABLE` / abstention rewards.

1. Do not blindly include every verified refusal trajectory in RFT; separate opening exploration turns (often useful) from the final stopping turn.
2. In sandboxed or mock-API environments, add a lightweight post-hoc check that perturbs one unqueried mock-tool output or checks whether the agent actually queried every candidate tool/endpoint that could satisfy the task.
3. Flag any verified refusal whose trace remains valid under a feasible counterfactual world for human review or targeted follow-up prompting.

**Smallest experiment:** Pull 30 verified `UNSOLVABLE` trajectories from your current agent eval or RFT pool and check how many failed to query at least one plausible tool or argument that could have solved a perturbed version of the task.

Assessment: Watch. Tiny synthetic proof-of-concept without retraining results yet, but a sharp failure mode worth checking immediately if you train agents on verified refusal trajectories.

### Connections

Standard RFT data curation trusts outcome verifiers unconditionally, and even process-reward or LLM-judge filters rarely test counterfactual world identifiability. This paper isolates bit-identical opposite-outcome traces in a concrete fine-tuned agent and introduces single-entry counterfactual witness search to turn opaque 'lucky' refusals into concrete missing-query diagnostics.

**Connections:** Directly complements **#7 (TraceCraft)** by adding an epistemic audit layer on top of executable verification (keep the valid opening tool-use turns, flag the premature stopping turn), and parallels **#8 (Audit Starvation)** in showing how outcome-only checks miss silent failure modes.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools](https://arxiv.org/abs/2612.40487) — In 24 synthetic terminal worlds with a Qwen3.5-9B policy fine-tuned on 47 verified trajectories, 4 of 7 verifier-approved refusals shared a bit-identical trace with a failed run in a paired solvable world, and single-entry counterfactual witness search flagged 6 of 15 verified successes (5 refusals, 1 solution), recovering all 4 collisions plus 2 from pairs solved on both sides.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to AG-20261231-06.
- 2026-12-28: created from bulletin 2026-12-28 (#10).
