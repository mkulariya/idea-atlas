---
id: ENV-20270101-09
title: Stacking related features mined from repository history makes coding tasks compositionally hard
tldr: Recovering multi-PR features from repository history and stacking related ones into one executable task cuts the best agent from 43.22% on the parts to 16.34% jointly.
section: rl-envs
also_in: []
subtopic: env-construction
type: recipe
tags: [task-synthesis, coding-agents, long-horizon-agents, verifier, grader-audit, benchmark-quality, rlvr]
aliases: [FIRE, FAST, EvoStackBench, feature stacking, feature stack tasks]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.47838', title: 'Scaling by Stacking: From Repository History to ML System Design Tasks', role: origin}
related: []
superseded_by: null
---

## Summary

Coding-agent benchmarks built from single issues or self-contained PRs are nearing saturation, while 45.03% of the features found in the authors' catalogs span multiple pull requests. FIRE recovers features from PR history by restricting dependency analysis to overlapping time windows, building candidate dependency graphs with cheap static analysis (AST def-use, type resolution, patch applicability), letting agents prune chore PRs and non-semantic links, assigning PRs to subsystem groups, and merging repeated discoveries across windows into a catalog. Within each subsystem an agent proposes stacks of related features, a refinement agent revises them with diffs, and a separate agent audits coherence. FAST turns each feature or stack into an executable task: a drafting agent infers behavioural requirements and public interfaces, an auditing agent checks for over-constraint and gaps stubs could exploit, build agents write Dockerfiles for a start commit 30 days before the earliest constituent PR and for a reference snapshot, and agents write correctness and performance tests plus divergence tests from candidate implementations, keeping only tests that pass on the reference and survive a two-stage qualification gate. Across vLLM, SGLang and DeepSpeed the catalogs hold 1,943 features and 711 stack candidates, and FAST validated 186 of 224 feature candidates (83.04%): 86.02% span multiple PRs, averaging 4.62 PRs, 2,975.11 changed lines and 25.47 files per task. Among six agent configurations, Copilot with GPT-6.1 Sol scores highest at 49.42% mean feature-task score with 58.60% fully correct tasks, and on stacks it drops from 43.22% on constituent features to 16.34% when implementing them jointly. Use it when you need harder realistic coding tasks and have a repository with rich PR history; the main caveats are three Python ML-systems repositories, GPU-dependent environments (38 of 224 candidates halted), heavy reliance on agents auditing agents, small manual audits of 20-30 items, and stack results from only three configurations.

## Detail

### Problem

Issue-level coding benchmarks in the SWE-bench style are approaching saturation, and RL pipelines for coding agents need a growing supply of harder, verifiable tasks. Feature-level tasks are the natural next step, but real features rarely live in one PR: in this paper's catalogs, 45.03% of discovered features span multiple PRs. Benchmarks built from one repository snapshot or from self-contained PRs miss those, and they offer no knob for making tasks harder in a controlled way. Hand-authoring system-level tasks (with environments and tests) does not scale.

### Mechanism

**Feature** (paper's definition): a coherent addition to or extension of a system capability, organized around a common functional or performance objective, possibly spread across many PRs.

**Feature stack:** several related features from the same subsystem implemented jointly, so their interactions matter.

**Divergence test:** a test written specifically where a candidate implementation behaves differently from the historical reference, to catch requirement violations the specification-driven tests missed.

Two agentic pipelines.

**FIRE (feature discovery and stacking).**
1. *Progressive dependency filtering.* Exhaustive pairwise PR analysis is $O(P^2)$ semantic judgments over histories of 20K+ PRs. FIRE restricts analysis to overlapping time windows, builds candidate dependency graphs with cheap static analysis (AST def-use, pyright type resolution, patch applicability), and uses agents to drop chore PRs and prune syntactic links that are not semantic dependencies.
2. *Feature boundary recovery.* Assign PRs to subsystem groups (for example LoRA or KV caching in a serving engine), have agents recover features within each group, and merge repeated discoveries across windows into a catalog.
3. *Stacking.* Within each subsystem, an agent proposes stacks from compact feature summaries, a refinement agent revises them with diffs, and a separate agent audits coherence.

**FAST (executable tasks).**
1. *Specification:* a drafting agent infers behavioural requirements and public interfaces from the historical implementation, leaving internal design open; an auditing agent checks for over-constraint and for gaps that stubs could exploit.
2. *Environment:* a build agent writes Dockerfiles for two historical snapshots: the start state (a commit 30 days before the earliest constituent PR) and a reference that includes all selected PRs.
3. *Tests:* agents write correctness and performance tests against the spec; separate coding agents produce candidate implementations so test agents can write divergence tests; an auditing agent keeps only tests that pass on the reference and pass validity checks. A two-stage qualification gate rejects submissions that satisfy black-box tests by delegating to pre-existing fallbacks. Stacks reuse and adapt component tests.

### Why it works

Repository history is a record of real engineering decisions at system scale, with a ground-truth implementation for every task, which solves the hardest part of task synthesis: a reference that is known to work. Stacking creates difficulty from *composition* rather than from obscurity: each component is a realistic feature, but implementing several that touch the same subsystem forces the agent to plan across interactions. The authors' case studies show agents introducing unintended cross-feature interactions and relying on narrow self-checks that reinforce mistaken interpretations, which is exactly the skill long-horizon coding agents lack.

### Evidence

**Catalogs.** vLLM v0.3.0–v0.21.0, SGLang v0.2.0–v0.5.10, DeepSpeed v0.6.3–v0.19.3: 1,943 features and 711 additional stack candidates (39.15% more distinct candidate PR sets).

**Benchmark (EvoStackBench).** FAST validated 186 of 224 feature candidates (83.04%): 78 vLLM, 90 SGLang, 18 DeepSpeed; 86.02% span multiple PRs; on average 4.62 PRs, 2,975.11 changed lines and 25.47 files per task. 35 of 36 stack candidates were graded; 33 stacks kept with complete audited suites over 93 component tasks.

**Quality checks.** Engineers audited 30 multi-PR features: all coherent, 25 with complete upstream PR sets. In 20 audited tasks, 19 specs preserve design freedom and 19 suites cover core mechanisms; 241 of 250 tests stick to the public surface, and removing the other 9 changes no outcome. Divergence tests caught 184 submissions that passed spec-driven checks alone; the qualification gate rejected 91 of 1,116 submissions (8.15%), and a manual audit of 20 gate decisions confirmed all 20 outcomes.

**Agent results.** Among six configurations, Copilot with GPT-6.1 Sol scores highest at 49.42% mean feature-task score, with full correctness on 58.60% of tasks, and its fully correct implementations still fall short of reference performance on average. Overlooked (22.62%) and deliberately omitted (26.50%) requirements together account for nearly as many confirmed defects as execution slips. On stacks, GPT-6.1 Sol drops from 43.22% on constituent features to 16.34% jointly.

### Limitations and open questions

Three ML-systems repositories in Python; GPU-dependent tasks limited the sample (38 of 224 candidates halted, mostly from environment or hardware incompatibility). Stack results cover only three configurations on 33 stacks. The pipeline leans heavily on agents auditing agents; the manual audits are small (20–30 items).

My read: running these tasks needs GPUs and heavy containers, which limits use as an RL environment for most teams today; the *construction recipe* (history mining plus stacking plus divergence tests) is the portable part.

### How to apply

**When:** you need harder, realistic coding tasks for evaluation or RL and have a repository with rich PR history.

**Steps.**
1. Window the PR history; build dependency graphs from static links; let an agent prune chores and non-semantic links.
2. Group by subsystem; recover multi-PR features; propose stacks of 2–4 related features.
3. For each, write a behavioural spec, start and reference containers, spec tests plus divergence tests from a few agent attempts, and keep only tests that pass on the reference.

**Pitfall:** tests that encode the historical implementation's internals; audit for public-surface-only checks.

**Smallest experiment:** on your own repo, mine 10 multi-PR features and 3 stacks by hand-guided agent runs, and measure your agent on components versus stacks. A large drop tells you where your agent's planning breaks.

Assessment: Watch. A scalable recipe for compositional coding tasks with careful validation, but expensive to run and tested on three repositories.

### Connections

Feature benchmarks so far extract functionality from one snapshot or rely on self-contained PRs; evolution benchmarks bundle changes across releases or milestones; commit-untangling tools split edits. FIRE recovers features *across* PR histories and composes them into controllable stacks, and FAST adds performance suites, divergence tests and a shortcut gate.

**Connections.** It is an environment-side counterpart to idea 4's lesson that structure, not raw interaction count, drives difficulty and cost. The requirement-omission failures echo idea 8's point that agents over-trust surface cues. For RL on coding agents, stacks give a difficulty curriculum knob, and idea 6's warning applies: generated tests must be audited for false passes, which FAST does explicitly.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [Scaling by Stacking: From Repository History to ML System Design Tasks](https://arxiv.org/abs/2612.47838) — Mines multi-PR features from repository history and stacks related ones into executable tasks: FAST validated 186 of 224 candidates across vLLM, SGLang and DeepSpeed (86.02% spanning multiple PRs), and the best agent's score dropped from 43.22% on constituent features to 16.34% when implementing stacks jointly.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#9).
