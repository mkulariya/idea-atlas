---
id: ENV-20261231-04
title: Build the artifact first, then a mutation-tested verifier, then write the task
tldr: Let the policy build an artifact, accept a verifier only if it passes that workspace, rejects an empty one and catches a mutation, then write the task statement.
section: rl-envs
also_in: [agents]
subtopic: env-construction
type: recipe
tags: [task-synthesis, verifier, rlvr, agent-rl, self-improvement, reward-shaping, grader-audit]
aliases: [artifact-first task synthesis, do-check-describe pipeline, mutation-tested verifier gate]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 3, generality: 3, actionability: 4, surprise: 3}
power: 67
evidence: C
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.46397', title: Continual Self-Improvement for Personal Agents, role: origin}
related:
- {id: ENV-20261203-06, rel: alternative-to}
- {id: ENV-20261210-04, rel: alternative-to}
- {id: ENV-20261207-04, rel: combines-with}
superseded_by: null
---

## Summary

RL with verifiable rewards needs tasks plus checkers, and in personal or domain-specific settings nobody has written them, while self-generated tasks tend to be impossible or underspecified and self-generated verifiers accept wrong or empty answers. Each round, one policy in tool-equipped sandboxes builds an artifact from a seed, then a verifier is accepted only if the declared output files exist in the built workspace, the verifier accepts that workspace, it rejects the empty workspace, and it rejects at least one mutation of the declared outputs. Only then is the task statement written, and the solver gets the statement with the workspace reset, earning reward 1 when the hidden verifier passes. The proposer is paid by a difficulty term peaked below 50% solver success times a within-group novelty factor, and the shared policy is updated with GRPO over proposer and solver groups. Without curated task-solution data, self-evolved Qwen3 instruct models gained on average +1.73 (4B), +0.94 (8B) and +0.75 (14B) percentage points over ten reasoning, knowledge and coding benchmarks, and a shared 4B adapter trained on other users improved a four-choice PersonalWAB-derived task by 2.35 points. Use it when you have tools and sandboxes but no task set, as in internal codebases, data pipelines or document workflows. The main caveats are that the verifier and statement are drafted by an external API model, there are no component ablations, and two evaluations of the same weights differed by 0.50 points on average (1.77 on AIME'24), so the general-capability gains are close to evaluation noise.

## Detail

### Problem

RL with verifiable rewards (RLVR) needs tasks plus checkers. For personal or domain-specific agents, nobody has written those tasks, and self-generated tasks have two classic failure modes: tasks that are impossible or underspecified, and verifiers that accept wrong or empty answers. A model asked to invent topics also gravitates to the same familiar themes (the authors call this "knowledge preference"). This paper gives a construction order and acceptance test that make self-generated tasks checkable by design.

### Mechanism

**RLVR** trains a model with rewards from programmatic checks rather than a learned reward model. A **proposer-solver** loop uses one policy to invent tasks (proposer) and to solve them (solver). **Mutation testing** checks a test suite by deliberately corrupting the code or output and verifying that at least one test fails; a test that passes on corrupted output is too weak. **GRPO** normalizes each rollout's reward against the mean and standard deviation of a group of rollouts for the same prompt.

Per round, one policy plays both roles inside isolated, tool-equipped sandboxes:

1. **Do.** From a seed (sampled from a coverage-oriented knowledge tree, local embedding-space sampling, or user materials), the proposer uses tools to build an artifact, giving a finished workspace $w^{P}$.
2. **Check.** A verifier $v$ (a Python script; in the reported runs drafted by an API model from the build history) declares output files $F_v$. It is accepted only if all of these hold: the files exist in $w^P$, $v$ accepts $w^P$, $v$ rejects the empty workspace $w_\emptyset$, and $v$ rejects at least one mutation $\delta(w^P)$ of the declared outputs. Failed checks can be revised within a retry budget.
3. **Describe.** Only now is the task statement $q$ written, stating which inputs are provided and which artifacts the solver must create.
4. **Solve.** The solver gets $q$ and a workspace reset to the initial state, attempts it $K=8$ times, and earns reward 1 when the hidden verifier passes.
5. **Reward the proposer** with a difficulty term peaked below 50%: $D = \exp[-(\hat p - 0.2)^2 / (2\cdot 0.3^2)]$ for $\hat p>0$, where $\hat p$ is the solver's success rate; two successes out of eight give 0.986, six give 0.186. Multiply by a novelty factor $\gamma + (1-\gamma)N$ with $\gamma=0.5$ and $N$ a within-group TF-IDF novelty score.
6. Update the shared policy with GRPO over proposer groups and solver groups; only policy-generated tokens get gradient.

### Why it works

Writing the task after the artifact exists guarantees the task is solvable (a solution exists in $w^P$) and that the statement describes what was actually built. The three-way acceptance test removes the two most common verifier bugs: always-pass (fails on empty workspace) and insensitive checks (misses every mutation). The shifted difficulty peak spends compute on tasks the solver gets right only sometimes, which is where GRPO has non-zero advantage. My read: the ordering is the key insight; prompting for a task first and a verifier second tends to produce statements that verifiers cannot fully check.

### Evidence

Without curated task-solution data, self-evolved Qwen3 instruct models gained on average +1.73 (4B), +0.94 (8B) and +0.75 (14B) percentage points over ten reasoning, knowledge and coding benchmarks; the 4B model improved on all ten (Table 1). On a four-choice task derived from PersonalWAB, a shared 4B adapter trained on other users improved accuracy by 2.35 points, and per-user fine-tuning gave a mean paired gain of 3.33 points over 100 users.

Caveat from the authors' own failure analysis: two evaluations of the same starting weights differed by 0.50 points on average and by 1.77 points on AIME'24, so the general-capability gains are close to evaluation noise. There are no component ablations (for example, verifier without mutation testing).

### Limitations and open questions

One main training run per scale and no controlled ablations, as the authors state. The verifier and task statement are drafted by an external API model, so the loop is not fully self-contained. Mutation testing shows sensitivity to at least one error, not completeness; the paper gives examples of verifiers that miss requirements. Gains are small relative to measured evaluation noise.

My read: judge this as an environment-construction recipe, not as evidence that data-free RSI improves general capability. The construction order is sound engineering regardless of the benchmark gains.

### How to apply

Use it when you need many verifiable tasks in a domain where you have tools and sandboxes but no task set (internal codebases, data pipelines, document workflows).

1. Run the agent to build an artifact from a seed.
2. Generate a verifier; reject unless it passes the built workspace, fails an empty workspace and fails at least one mutation (delete a file, perturb a value, truncate output).
3. Write the statement from the build history; reset the workspace for solvers.
4. Keep tasks with 1-3 successes out of 8.

Cost: one build rollout, a verifier call, a few mutation runs and $K$ solver rollouts per task. **Smallest experiment:** generate 200 tasks with and without the mutation check and have a human inspect 30 accepted verifiers from each; count the ones that accept wrong outputs.

Assessment: Try in an experiment. The construction order and acceptance test are cheap, sound and reusable, but their effect on training is not yet isolated.

### Connections

Data-free proposer-solver loops and proposer rewards that peak at 50% solver success already exist, and the authors cite them. New here: the artifact-first do-check-describe order, the three-condition acceptance test including mutation rejection, a difficulty reward shifted toward harder tasks, and an open implementation in Twinkle.

**Connections:** idea 8 documents what goes wrong in this same loop over time (easy-task drift). Idea 2: the accepted verifier is ready-made privileged information for a PPO critic. Idea 1 is a reminder that a verifier can still be lenient; mutation testing only proves sensitivity to one error.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [Continual Self-Improvement for Personal Agents](https://arxiv.org/abs/2612.46397) — Artifact-first proposer-solver synthesis with a mutation-checked verifier gate lifted self-evolved Qwen3 instruct models by an average of +1.73 (4B), +0.94 (8B) and +0.75 (14B) points on ten benchmarks, gains the authors' own reruns place near evaluation noise (0.50 points average difference) and with no component ablations.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#4).
