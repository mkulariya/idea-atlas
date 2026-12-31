---
id: ENV-20261210-04
title: One executable rule spec certifies synthetic tasks and scores gated RL rollouts
tldr: Writing each file-editing task as executable rules over the saved document lets one deterministic scorer certify synthetic tasks on a gold file and serve as the RL reward, with integrity checks zeroing the score.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: method
tags: [verifier, rlvr, reward-hacking, task-synthesis, agent-rl]
aliases: [OfficeRL, OOXML rule certificates, fail-on-input pass-on-gold certification, integrity-gated rule reward, verified task synthesis]
status: emerging
scores: {actionability: 4, evidence: 3, generality: 3, leverage: 4, novelty: 4, surprise: 3}
power: 72
evidence: C
first_seen: '2026-12-10'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.13448', title: 'OfficeRL: Training Office-Editing Agents via Verified Task Synthesis', role: origin}
related:
- {id: ENV-20261123-10, rel: alternative-to}
- {id: ENV-20261125-11, rel: alternative-to}
- {id: ENV-20261123-07, rel: combines-with}
- {id: ENV-20261210-08, rel: combines-with}
- {id: ENV-20261231-04, rel: alternative-to}
superseded_by: null
---

## Summary

Training office-editing agents with RL needs tasks at scale and an automatic grader, but existing Office benchmarks are fixed test sets whose checks are written once per task, and LLM graders add noise and can be gamed. OfficeRL writes each Word, Excel or PowerPoint editing task as k goals, each wrapping one executable rule over the saved file, drawn from 675 rules covering formatting, structure, computed values, cross-object references and layout. Five whole-file integrity checks relative to the initial document (original content preserved, parseable XML parts, no duplicated or redirected main parts, no imitation markup, clean LibreOffice recalculation when a rule reads computed values) zero the score when any of them fails. Tasks are synthesised by drawing rules by catalog weight, having an LLM plan one goal per rule, running two build-repair loops to produce the input document and a gold document, and requiring deterministic code to see every rule fail on the input and pass on the gold before an LLM auditor reviews it, yielding OfficeRL-500 and a 525-task training set. Training is group-centred RL with 8 rollouts per task and 32 non-degenerate groups per step for 32 steps on Qwen3.5-9B, rewarding the gated goal pass rate minus capped per-turn penalties. From synthetic tasks only, SpreadsheetBench Verified rises from 42.0 to 60.8 percent and PPT-Eval from 32.5 to 52.5 percent over the base model, and the trained 9B surpasses Qwen3.5-35B-A3B on each benchmark's primary metric, while validation integrity failures fall from 19.5 to 2.1 percent at step 16 and 1.0 percent at step 32. Use it when the agent's deliverable is a file or structured artifact you can parse, so a single specification can both certify new tasks and score rollouts. The main caveats are that no ablation in the text separates the integrity gate from the certification step, the Generator and Auditor are a proprietary LLM, results are single-run, and gains on WordEval and OmegaUse-OfficeVal are small (6.7 and 2.1 points).

## Detail

### Problem

Training editing agents with RL needs two things at scale: tasks with realistic input files and a grader that can score the result automatically. Existing Office benchmarks are fixed test sets whose checks are written once per task, so they cannot produce new verified tasks. LLM graders add noise and can be gamed. Without whole-file checks, an agent can score by rebuilding a document from scratch or adding markup that looks right but is not displayed.

### Mechanism

**RLVR.** RL with verifiable rewards: the reward comes from deterministic code, not a learned reward model.

**GRPO.** A policy-gradient method that samples a group of rollouts per task and uses each rollout's reward minus the group mean as its advantage. Groups where all rollouts get the same score give zero advantage and are filtered out.

**OOXML.** The zipped XML format behind .docx, .xlsx and .pptx. A saved file can be parsed and checked directly.

**Gold document.** A reference output $d^\star$ that satisfies every goal.

**Task and score.** A task has an application, an initial document $d_0$, an instruction and $k$ goals. Each goal wraps one executable rule $g_j(d)\in\{0,1\}$ over the candidate document $d$ (675 rules: formatting, structure, computed values, cross-object references, layout). Five whole-file integrity checks run relative to $d_0$: original content preserved, parseable XML parts, no duplicated or redirected main parts, no fake markup mimicking a requested effect (anti-imitation), and clean recalculation in LibreOffice when a rule reads computed values. The gated score is

$$S(d)=\begin{cases}\frac1k\sum_j g_j(d)&\text{if all five checks pass}\\0&\text{otherwise}\end{cases}$$

**Task synthesis.** Rules are drawn by catalog weight. An LLM Generator sees only the rule schemas and plans one goal per rule. Two build-repair loops produce $d_0$ (a real document from Common Crawl, or a synthetic one with a persona) and a gold $d^\star$. Deterministic code verifies the rendered file; every rule must fail on $d_0$ and pass on $d^\star$. Only then does an LLM Auditor review a read-only copy. At most five repair attempts per stage, then the candidate is dropped. This gives OfficeRL-500; the authors describe their training set as 525 tasks.

**RL.** The reward is $S(d_T)$ minus a capped penalty for flagged turns (0.02 each, up to 0.5 per rollout), a tiebreaker among equal scores. 8 rollouts per task, group-centred advantages, a 150-turn cap, DPPO-TV loss with no KL or entropy term, temperature 1.0. Each step keeps 32 non-degenerate groups; training ran 32 steps on Qwen3.5-9B (about 2 epochs after zero-variance groups are dropped). Multi-goal tasks are favoured because single-goal groups often have zero variance.

### Why it works

Because the rules are properties of the saved file, a single deterministic scorer can do three jobs: filter task candidates, define the reward, and evaluate. The gold-file check removes unsolvable or already-solved tasks, which would otherwise be zero-signal groups. Zeroing the score on integrity failure makes cheap shortcuts worth nothing.

The authors report that RL induces an iterative edit, render, inspect workflow across all four external benchmarks. My read: the integrity gate matters as much as the rules, since 19.5% of base-model validation episodes were zeroed by it; the reward first teaches the agent not to break files.

### Evidence

**Setup.** Qwen3.5-9B trained on synthetic tasks only; 96-task held-out validation; four external benchmarks; baselines are the base model and the larger Qwen3.5-35B-A3B under one sandbox protocol; one rollout per task.

| Benchmark | Qwen3.5-9B | OfficeRL-9B |
| --- | --- | --- |
| SpreadsheetBench Verified | 42.0% | 60.8% |
| PPT-Eval | 32.5% | 52.5% |
| WordEval | 13.1% | 19.8% |
| OmegaUse-OfficeVal | 5.3% | 7.4% |

OfficeRL-9B surpasses Qwen3.5-35B-A3B on the primary metric of each evaluation. On validation, whole-file integrity failures fall from 19.5% to 2.1% (step 16) and 1.0% (step 32); the goal pass rate rises from 40.0% to 59.3%. Epoch 1 delivers nearly 80% of the validation gain and cuts turn-cap hits from 8.2% to 1.0%. In epoch 2 turn-cap hits climb to 27.1% (34.4% on Word) because capped rollouts carry no discount.

The paper shows no ablation of the integrity gate or of the certification step in the text I read.

### Limitations and open questions

**Authors' limits.** OfficeRL scores conformance to the specification, not content or aesthetic quality; grading design would need a judge. One 9B policy and 525 tasks. Epoch-2 turn bloat. OOXML features without native Python write APIs are hardest.

**My read.** The task Generator and Auditor are a proprietary LLM, so the pipeline is not fully open. Gains on WordEval and OmegaUse-OfficeVal are small in absolute terms (6.7 and 2.1 points). Results are single-run per task. No code link found in the text.

### How to apply

**When:** you want RL on an agent whose output is a file or structured artifact that you can parse.

**Steps.**
1. Define rules as small functions over the saved artifact, each returning 0 or 1.
2. Add whole-artifact integrity checks (content preserved, parseable, no imitation markup) and zero the score if any fails.
3. Generate tasks by sampling rules, then require each rule to fail on the input and pass on a gold output before releasing the task.
4. Train with group-relative RL on tasks with several goals; drop zero-variance groups.
5. Discount or cap turn count to avoid late-epoch bloat.

**Smallest experiment.** Build 20 rules for one file type, synthesise 200 certified tasks, and measure base-model pass rate; if it is between 20% and 80% you have usable reward variance.

Assessment: Try in an experiment. A reusable verifier-plus-synthesis pattern with large gains on SpreadsheetBench and PPT-Eval, though missing an integrity-gate ablation.

### Connections

Named prior work: OfficeBench, OfficeEval (deterministic OOXML checks, closest to this scorer, but neither tasks nor code released), OmegaUse-OfficeVal, DocOps, DeckEdit-Bench, WordEval, SpreadsheetBench, plus LLM-judged rubric grading for open-ended design. The difference claimed: a single open environment across Word, Excel and PowerPoint where the same scorer certifies new tasks and supplies the reward, so tasks can be synthesised at scale rather than authored once.

**Connections.** Idea 8 (Rosetta) uses the same pattern in another domain: gate a secondary reward (readability) on correctness. Idea 10 (verification plateau) is the complement: here the verifier is exact; there it is learned. Compared with LLM-judge rewards (the alternative), this trades coverage of subjective quality for determinism.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](https://arxiv.org/abs/2612.13448) — Training Qwen3.5-9B on 525 certified synthetic Office tasks raised SpreadsheetBench Verified from 42.0 to 60.8 percent and PPT-Eval from 32.5 to 52.5 percent, with validation integrity failures falling from 19.5 to 1.0 percent by step 32, but no ablation separated the integrity gate from the certification step.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to ENV-20261231-04.
- 2026-12-10: link the Rosetta idea its Connections section already names, as the same gated-secondary-reward pattern in a decompilation verifier.
- 2026-12-10: +relation combines-with ENV-20261210-08.
- 2026-12-10: created from bulletin 2026-12-10 (#4).
