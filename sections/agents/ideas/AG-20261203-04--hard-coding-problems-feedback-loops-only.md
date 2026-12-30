---
id: AG-20261203-04
title: On hard coding problems, feedback loops only recover what best-of-N sampling already finds
tldr: 'Across six feedback types at matched call budgets on coding problems, refinement loops recover only what best-of-N sampling finds: on hard problems parallel sampling beat every feedback type.'
section: agents
also_in: []
subtopic: agent-evaluation
type: finding
tags: [agent-evaluation, coding-agents, best-of-n, iterative-refinement, test-time-compute]
aliases: [feedback vs parallel sampling, When Does Feedback Help, iterative refinement vs best-of-N]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 2, leverage: 3, novelty: 3, surprise: 3}
power: 63
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.02313', title: 'When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents', role: origin}
related:
- {id: AG-20261224-04, rel: combines-with}
- {id: AG-20261224-06, rel: alternative-to}
- {id: AG-20261230-09, rel: alternative-to}
superseded_by: null
---

## Summary

Refine-and-retry agent loops assume execution feedback lets a model solve problems beyond its one-shot ability, so teams spend sequential calls that cannot be parallelised and accumulate context. This study compares six feedback types on 40 LiveCodeBench-Pro problems (15 easy, 15 medium, 10 hard) with gpt-oss-120b, where every type starts from the same first program and the same 10-call budget. The feedback ranges from detailed failing-test reports, aggregate scores, self-reflection and external LLM review to LLM-written test failures and ground-truth hints written from a human reference strategy. Best-of-N parallel sampling with the same 10 calls beats every feedback type on hard problems, and with the detailed report 77% of hard trajectories are still unsolved after 10 rounds. On medium problems ground-truth hints gain 40.4% over the initial attempt and LLM-generated test failures 24.1%; on hard problems the best type is LLM-generated test failures at 20.4%, with hints at 5.3%. The authors explain this as refinement acting like conditional resampling: gain tracks the gap to the best parallel sample, and over 50 rounds on two hard problems scores drift rather than converge. Use the matched-budget comparison when choosing between more rounds and more samples; the main caveat is a small, mostly single-model testbed whose predefined tests are exposed to the model.

## Detail

### Problem

Many agent harnesses assume that running code, reading the result and revising will let a model solve problems beyond its one-shot ability. That assumption underlies self-refinement and reflection-style agents and the 'autoresearch' loops used for discovery. If, on hard problems, such loops merely resample, teams are paying for sequential calls (which cannot be parallelised and accumulate context) to get what parallel sampling gives more cheaply.

### Mechanism

**Iterative refinement:** the model writes a program, receives feedback, and writes a revised program, for up to N rounds, with its weights fixed. **Best-of-N parallel sampling:** draw N independent programs from the original prompt and keep the one that scores highest on the tests. Here both use the same budget of N=10 model calls.

**Feedback types compared.** (1) A detailed execution report listing the failed test cases. (2) An aggregate score (number of tests passed). (3) Self-reflection (the model critiques its own code). (4) An external LLM code review. (5) Failures on test cases written by an external LLM. (6) Ground-truth hints written from a human reference strategy.

**Testbed.** 40 competitive-programming problems from LiveCodeBench-Pro, stratified by difficulty: 15 easy, 15 medium, 10 hard (chosen so test cases fit in the context window). The main model is gpt-oss-120b; gpt-5.4-nano, gpt-oss-20b, gemma-4-E4B-it and gemma-4-31B are in Appendix B.1, which I did not read. Where an external LLM is needed (review, generated tests), a separate instance of the same model with a fresh context is used.

**Protocol.** For each problem the model writes an initial program $c_1$. Each later round is $c_n \sim f(\cdot\mid x, c_{n-1}, z_{n-1})$, where $x$ is the problem and $z_{n-1}$ the feedback on the previous program. All feedback types start from the same $c_1$ and the same decoding settings. A program's score is the fraction of the predefined test cases it passes, and the loop stops early on a full pass. The score at the last round is reported, relative to the shared initial attempt. Each problem and feedback type is repeated 10 times.

The detailed report and the other feedback types expose the same predefined tests to the model, a deliberately favourable setting.

**The key comparison.** Best-of-N parallel sampling with N=10, using the same number of calls as the refinement loop.

### Why it works

The authors' explanation is that on hard problems the agent cannot turn even highly informative feedback into steady progress, so refinement behaves like conditional resampling. They support it with three observations. Refinement gain is proportional to the gap between the initial program and the best parallel sample (Figure 5, a strong negative relation). Over 50 rounds on two hard problems, scores fluctuate and only occasionally reach the parallel-sampling best (Figure 7). And in embedding space, the distance from each revised program to the nearest known solution stays flat for unsolved hard runs but decays for solved medium runs (Figures 8 and 9).

My read: this fits a picture where feedback helps when the needed insight is already reachable, and the loop's value is variance reduction. It does not show that better-trained models would behave the same.

### Evidence

**Per difficulty (gpt-oss-120b; the paper reports percent improvement over the initial attempt):**

| Difficulty | Result |
| --- | --- |
| Easy | Nearly every feedback type reaches full accuracy on problems the initial attempt failed |
| Medium | Ground-truth hints +40.4%; LLM-generated test failures +24.1%; others smaller |
| Hard | Ground-truth hints +5.3%; LLM-generated test failures +20.4% (best) |

Aggregate scores, external reviews and self-reflection add little on hard problems. Under the same budget, ground-truth hints beat parallel sampling on easy and medium problems, but on hard problems best-of-N parallel sampling outperforms every feedback type (Figure 3). With the detailed report, 77% of hard-problem trajectories are still unsolved after 10 rounds (Figure 6). Almost all easy problems are solved within the first two iterations.

### Limitations and open questions

40 problems, 10 hard, one main model; the other four models are in an appendix I did not read, so I cannot say how general the pattern is. Test cases are exposed to the model and the same tests score the final program, so these numbers measure refinement on a known test suite, not generalisation. Only one budget (N=10) is analysed in the main text, with a 50-round extension on two problems. Feedback types vary in how much extra compute they use, which the paper's equal-call budget partly hides.

My read: 'feedback does not help on hard problems' is better phrased as 'prompted feedback loops with this model did not outperform resampling'. A trained refiner (as in idea 9) was not tested.

### How to apply

**When:** you run a coding or research agent in a refine-and-retry loop and are deciding between more rounds and more parallel samples.

**Steps:** (1) classify tasks by initial pass rate; (2) for easy and medium tasks, use detailed failing-test reports, and if available, hints; (3) for hard tasks, spend the budget on parallel samples and generate extra tests with a second model to select among them; (4) track whether later rounds move toward a known solution or just wander.

**Pitfalls:** feedback from the model's own reflection adds little information; do not read an easy-set improvement as evidence of discovery.

**Smallest experiment:** take 30 of your failing tasks, run a 10-round feedback loop and 10 independent samples on each with the same model, and compare best scores. If parallel sampling matches or beats the loop on the hard third, move that third to parallel sampling.

Assessment: Try in an experiment. A cheap, decisive comparison to run on your own tasks, even though the study is small and mostly single-model.

### Connections

Self-refine (Madaan et al., 2023), Reflexion (Shinn et al., 2023) and execution-feedback methods are widely used and typically evaluated against single-shot generation. The paper's contribution is a controlled comparison of six feedback types, matched on initial program and call budget against parallel sampling, plus the trajectory-level evidence that refinement on hard problems drifts rather than converges.

**Connections.** Idea 9 trains a policy to choose where to revise and what to change, and its control (concrete replacement beats rerunning the same position) addresses exactly what this paper says prompted loops lack. Idea 8 is a learned scorer that could rank parallel samples. It is an alternative to ideas that fold feedback into context, and the finding that generated tests help most on hard problems relates to verifier design in idea 10.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents](https://arxiv.org/abs/2612.02313) — On 40 LiveCodeBench-Pro problems with gpt-oss-120b at a matched 10-call budget, best-of-N parallel sampling beat all six feedback types on hard problems, where the best loop (LLM-generated test failures) gained 20.4% over the initial attempt and ground-truth hints only 5.3%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to AG-20261230-09.
- 2026-12-24: +relation alternative-to AG-20261224-06.
- 2026-12-24: +relation combines-with AG-20261224-04.
- 2026-12-03: created from bulletin 2026-12-03 (#4).
