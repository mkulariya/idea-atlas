---
id: ENV-20261203-06
title: Lock the route and deliverable before phrasing browser tasks, and grade the trajectory
tldr: Locking a cross-site route, deliverable and trajectory-checkable steps before any wording makes browser tasks gradable, and answer-only grading overstates frontier success by 18 to 33 points.
section: rl-envs
also_in: [agents]
subtopic: env-construction
type: method
tags: [web-agents, long-horizon-agents, benchmark-quality, verifier, harness-coupling, grader-audit, information-flow, agent-fine-tuning, task-synthesis, process-verification]
aliases: [WebRelay, LH-LiveWeb, BrowseHarness, plan-first task synthesis, three-layer trajectory grading]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 3, leverage: 4, novelty: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.02298', title: 'WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents', role: origin}
related:
- {id: ENV-20261123-07, rel: alternative-to}
- {id: ENV-20261126-01, rel: combines-with}
- {id: AG-20261125-10, rel: combines-with}
- {id: ENV-20261203-10, rel: alternative-to}
- {id: ENV-20261204-03, rel: alternative-to}
- {id: ENV-20261231-04, rel: alternative-to}
superseded_by: null
---

## Summary

Long-horizon browser tasks need agents to read live pages, carry values across steps and produce a structured artifact, but two things break: an agent can fill in plausible values from its own memory that an answer-only grader cannot see, and LLM-written tasks give no guarantee that each step is checkable. WebRelay addresses both by plan first, phrase last: a typed information-flow graph over 517 sites defines which outputs of one site can feed another, and a deterministic planner locks the cross-site route, entity constraints, deliverable and trajectory-checkable requirements before a language model chooses concrete entities and writes the goal; constraint, dependency and intent checks filter candidates, yielding 3,549 tasks each with a rubric. LH-LiveWeb is a 100-task human-audited benchmark across 100 hosts with page-grounded, drift-tolerant keys, graded from recorded trajectories and screenshots on three layers: artifact, process and answer. BrowseHarness is the shared browser infrastructure, and its grounding gates drop teacher trajectories that read page content by in-page script without navigating to it. Seven frontier models score 45.0% to 70.0% strict success (mean 56.7%), answer-only grading overstates by 18 to 33 points, removing process verification raises the frontier mean by 23.6 points, and for every frontier model 33% to 50% of failures report correct values without completing the whole workflow. SFT on 733 accepted trajectories lifts strict success from 10.3% to 35.0% (9B) and 14.7% to 57.3% (27B), with turns per solved task falling from 532 to 200 and 340 to 89, and pooled gains hold over 742 external tasks. Use it when you build or evaluate long-horizon agent tasks or filter teacher trajectories for SFT; the caveats are that tasks target structured-artifact workflows rather than free-form work, training uses a single teacher, acceptance and grading rely on LLM judges, and live-site keys need periodic refreshes.

## Detail

### Problem

Long-horizon web tasks need agents to read live pages, carry values across steps and produce a structured artifact such as a table. Two things break. An agent may fill in plausible values from its own memory instead of the pages, and an answer-only grader cannot see it. And tasks written by an LLM from scratch have no guarantee that each step is checkable, so neither evaluation nor RL reward can be trusted. Both problems get worse as horizons grow.

### Mechanism

A **trajectory** is the recorded sequence of an agent's actions and observations. **Process verification** checks that intermediate values were actually read from live pages and passed on correctly, not just that the final answer matches. **Strict success** here means all layers pass: artifact, process and answer. **Drift-tolerant answer keys** accept changes to live sites within tolerance. **SFT** is supervised fine-tuning on demonstrations; here the demonstrations are trajectories from a stronger teacher model.

**1. Plan first, phrase last.** A typed information-flow graph over 517 sites (each a 'site card') defines which outputs of one site can feed another. A deterministic planner locks the cross-site route, entity constraints, deliverable and trajectory-checkable requirements. Only then does a language model choose concrete entities and write the goal. Constraint, dependency and intent checks filter the candidates, and the plan yields the grading rubric. This gives 3,549 tasks.

**2. LH-LiveWeb.** From the pool, 100 human-audited live-web tasks across 100 distinct hosts, with page-grounded, drift-tolerant keys, are graded from recorded trajectories and screenshots on three layers: artifact, process and answer.

**3. BrowseHarness** is the shared browser infrastructure for execution, training and evaluation. Grounding gates audit tool-call logs and drop teacher trajectories that read page content by in-page script without navigating to it.

**4. Training data.** One teacher rollout for each of 3,468 tasks; a majority panel of three judge models accepts 1,005 that satisfy all rubric items; grounding gates remove 223; excluding evaluation sets leaves 733 clean trajectories. These are split at context-compaction boundaries into 1,201 segments, plus 468 summary-writing samples, giving 1,669 rows for SFT of Qwen3.5-9B and Qwen3.5-27B.

### Why it works

The authors' argument is that verifiability should be designed in, not recovered afterwards: because the route, deliverable and checks exist before the wording, every task has a rubric that refers to observable steps, and structure precedes phrasing ('Long-horizon web tasks become verifiable when structure precedes phrasing'). The grounding gates matter for training because an LLM judge can accept trajectories that got the right values by a shortcut.

On summaries, the paper reports that training on summary-writing samples stabilises long runs: without them mean 9B success changes by only 1.7 points, but the range over three rollouts widens from 1.0 to 12.0 points and summaries with fabricated turns rise from 2.7 to 4.0% up to 15 to 22%. My read: the process layer works as a hallucination detector; the gain from filtering shortcuts is not isolated by an ablation in what I read.

### Evidence

**Benchmark.** Seven frontier models score 45.0% to 70.0% strict success on LH-LiveWeb, averaging 56.7%. Answer-only grading overstates by 18 to 33 points. Removing process verification raises the frontier mean by 23.6 points and shrinks the spread across models from 25 to 21; removing answer checking raises it by 7.7. For every frontier model, 33 to 50% of failures report correct values without completing the whole workflow. Mean success falls from 69.4% to 40.7% as breadth grows from 3 to 4 entities up to 15 to 20.

**Harness.** Four harnesses across five shared frontier models vary by nearly 20 points in mean success, 39.0% to 58.8%; BrowseHarness is highest in mean delivery (78.9%) and on par for strict success.

**Fine-tuning.** Strict success on LH-LiveWeb rises from 10.3% to 35.0% (9B) and from 14.7% to 57.3% (27B) after SFT on the 733 trajectories (paired sign tests $p<10^{-4}$). The 27B student also reaches 72.7% delivery and 81.7% answer match. Turns per solved task drop from 532 to 200 (9B) and from 340 to 89 (27B). Pooled over 742 external tasks (Online-Mind2Web, WebBench, Odysseys), gains are significant: $p=7.7\times10^{-5}$ (9B), $p=0.022$ (27B). Model names are given as in the paper.

### Limitations and open questions

Tasks target structured-artifact workflows, not free-form writing, subagent use or open exploration; answer keys on live sites need periodic refreshes. Training uses a single teacher, so mixed-teacher effects are unknown. Judging relies on LLM judges (gpt-5.5 for grading, a three-model panel for acceptance), and frontier rollouts are judged once. Evaluation is at maximum reasoning effort with a 150-step budget. I read the introduction, results and limitations closely and the method and appendices only briefly.

My read: the 18 to 33 point overstatement is the most transferable result; the SFT result is strong but comes from one teacher on tasks built by the same pipeline as the evaluation, though the external benchmarks help.

### How to apply

**When:** you build or evaluate long-horizon agent tasks, or filter teacher trajectories for SFT.

**Steps:** (1) define a graph of sources and the typed values that move between them; (2) fix route, deliverable and the checks before generating text; (3) store the rubric with each task; (4) grade artifact, process and answer separately from recorded trajectories; (5) when collecting teacher data, reject runs whose tool logs show content pulled by script without navigation.

**Pitfalls:** answer keys need drift tolerance; process checks need page-grounded evidence, not only an LLM opinion.

**Smallest experiment:** add a process layer to your current web benchmark: for 50 runs that passed answer-only grading, check whether every reported value appears in a visited page. The share that fails tells you how much answer-only grading overstates your numbers.

Assessment: Try in an experiment. The grading-layer lesson is cheap to apply now; the full synthesis pipeline is heavy and tested with one teacher.

### Connections

Existing browser benchmarks are largely single-site or short, and are graded on the answer. WebRelay's new elements are the typed information-flow graph with a deterministic planner (route and rubric fixed before the language model writes anything), the three-layer grading from trajectories, and anti-shortcut gates on teacher data. The paper names Online-Mind2Web, WebBench and Odysseys as external benchmarks and compares harnesses against Hermes, Browser Use and OpenClaw.

**Connections.** Idea 3 makes the same point for monitors: a measurement that looks only at part of the evidence ranks things differently. Idea 10 does it for math verifiers. Its rubrics could be used as RL rewards, which the authors list as future work; idea 9 is the kind of RL loop that could use them. It is an alternative to answer-only synthetic task sets.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents](https://arxiv.org/abs/2612.02298) — Seven frontier models score 45.0%-70.0% strict success on LH-LiveWeb against answer-only grading that overstates by 18 to 33 points, and SFT on 733 filtered teacher trajectories lifts strict success from 10.3% to 35.0% (9B) and 14.7% to 57.3% (27B).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to ENV-20261231-04.
- 2026-12-04: +relation alternative-to ENV-20261204-03.
- 2026-12-03: +relation alternative-to ENV-20261203-10.
- 2026-12-03: created from bulletin 2026-12-03 (#6).
