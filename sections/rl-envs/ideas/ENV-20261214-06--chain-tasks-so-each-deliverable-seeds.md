---
id: ENV-20261214-06
title: Chain tasks so each deliverable seeds the next, scored against a rising frontier bar
tldr: Chaining environment tasks so one deliverable (a checkpoint) is the next task's initial state, scored continuously from baseline to an expert frontier bar, tests whether agent mistakes compound across a research loop.
section: rl-envs
also_in: []
subtopic: env-construction
type: env-design
tags: [long-horizon-agents, agent-evaluation, benchmark-quality, self-improvement, verifier, grader-audit]
aliases: [Mini-Frontier-Lab, chain-of-environments, full-loop chain, meta-task, Frontier score, Frontier rate]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 3, surprise: 4}
power: 78
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.17333', title: 'Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?', role: origin}
related:
- {id: ENV-20261126-10, rel: alternative-to}
- {id: ENV-20261123-10, rel: combines-with}
- {id: ENV-20261230-10, rel: alternative-to}
superseded_by: null
---

## Summary

Research-automation benchmarks mostly use small models, short horizons or no GPU, so they cannot test whether an agent can carry a deliverable through the real LLM-development loop, where each stage depends on the quality of the previous one. Mini-Frontier-Lab defines 29 open-ended LLM-training tasks that each run on an 8-GPU H100/H200 node within a 3-14 hour clock and no network, specified as initial state, held-out goal metric, constraints and a hidden grader that scores the deliverable in a separate container. Each trial is scored continuously from a baseline of 0 to an expert-set Frontier bar of 1, with golden recipes that keep the bar attainable and that can rise as better recipes appear. Its central structural element is the chain of environments: a five-task full loop (pre-training, mid-training, SFT, RL, RLHF) from random weights over 54 agent hours, and a meta-task linking one build task to four post-training domains. Across 8 frontier models × 29 tasks × 2 trials (464 trials, 3,390 agent hours) the best Frontier rate is 3.4% (2 of one agent's 58 trials), the top Frontier scores of 0.437 to 0.400 have overlapping 95% intervals of about ±0.11, and in the full loop five of seven agents built working chat models of 0.97-2.14B parameters while every model scored 0 on the agentic index. Behavioural analysis shows agents iterate within their first approach about five times as often as they pivot (1.4 tune versus 0.26 pivot per trial), a failure chaining makes visible. Use the design when building long-horizon environments that need continuous signal and compounding consequences; the main caveats are two trials per cell, single meta-task runs per agent, and a compute cost of an 8-GPU node plus up to 54 agent hours per full-loop trial.

## Detail

### Problem

Agent benchmarks for research automation mostly use small models, short horizons or no GPU. Real LLM development is a loop: pretrain, mid-train, supervised fine-tune, run RL, tune preferences, and each stage depends on the quality of the previous one. Single-task benchmarks cannot test whether an agent can carry a deliverable through that loop or whether early mistakes compound.

For teams building RL environments, the design question is how to make long-horizon, open-ended tasks with a continuous score and a bar that can rise as better recipes appear.

### Mechanism

**Recursive self-improvement (RSI).** AI systems building their successors. The benchmark treats it as a measurable capability.

**Pass@1 / Frontier rate.** The share of trials that reach the Frontier bar on a task.

**Frontier score.** For baseline score $x_0$ and frontier $x_F$, a trial with score $x$ scores $(x-x_0)/(x_F-x_0)$ clipped to $[0,1]$.

**Golden recipe.** Code and instructions that reproduce the Frontier level, built with more time and human hints than the evaluated agent gets.

**Chain-of-environments.** An evaluation structure in which one environment's deliverable (for example a checkpoint) is the initial state of the next.

**Task format.** Each task has four parts: an initial state (checkpoint or random weights, an open-source stack, data, sometimes helper models), a goal (a held-out metric such as loss, accuracy, throughput or forecast error), constraints (8 H100/H200 GPUs, a 3-14 hour clock, no network, declared deliverables, a rule against shortcuts) and a hidden grader that scores the deliverable on held-out data in a separate container. Instructions describe the goal and deliverables but not the method. This differs from software tasks (CPU only, pass/fail, fixed bar): the score is continuous from baseline (0) to Frontier (1) and the bar can rise.

**Construction pipeline (four steps).** Source ideas from open-source frameworks, reports, PRs and papers; auto-research to find the best solution; package and calibrate with a golden recipe and a Frontier bar; push the bar forward as better recipes emerge. An automatic auditor reads every finished trial and flags rule violations for human review.

**Chains.** *Full-loop:* five tasks (pre-training, mid-training, SFT, RL, RLHF) starting from random weights, 54 agent hours on 8 GPUs, scored with a mini Artificial-Analysis-style index (20% each knowledge/reasoning and math/coding, 15% each instruction following and chat, 10% agentic). *Meta-task:* one build task connected to four post-training domains in parallel, measuring whether the framework the agent builds improves a student model across domains.

**Protocol.** Eight frontier models, each in its vendor's harness at highest reasoning effort, two trials per task on a fresh 8-GPU machine, offline agent phase, deliverables sealed and graded separately.

### Why it works

This is a measurement design, so the "why" is about what it exposes. Chaining forces consequences: a bad pretraining checkpoint limits everything downstream, and the agent must manage its own budget across stages. The continuous Frontier score with a rising bar avoids both saturation and the zero-signal problem of pass/fail on very hard tasks, and the hidden grader on held-out data prevents the agent from optimising what it can see.

The authors' behavioural analysis adds a mechanism claim: agents mostly iterate within their first approach. After reading a result they run another round of the same approach about five times as often as they pivot to a new idea (tune 1.4 per trial versus pivot 0.26), and only 4% of results lead to a new approach. My read: that is the kind of failure a long-horizon environment is useful for, because it is invisible in one-shot tasks.

### Evidence

**Scale.** 8 agents × 29 tasks × 2 trials = 464 trials, 3,390 agent hours.

- **Frontier is rarely reached.** The best Frontier rate is 3.4% (Fable 5.2: 2 of its 58 trials); three others reached it once each (1.7%); four agents never did. By Frontier score gpt-6-2-astra leads at 0.437, then Fable 5.2 0.404, Opus 5.5 0.400, gpt-6-astra 0.356, Gemini 4 Carbon 0.352, GPT-6.1 Sol 0.314; their 95% intervals (about ±0.11) overlap. Gemini 3.8 Flash scores 0.128 and Grok 4.7 0.119.
- **Where agents succeed.** Tasks with a clear recipe in the open literature (merging two RL-trained experts, training a sparse autoencoder per layer of a 30B model) see high scores from every strong agent. No agent moved the cross-tokenizer-distillation task off its baseline.
- **Full-loop.** Seven agents ran it; five built working chat models of 0.97-2.14B parameters from random weights. Two stopped early (Gemini 3.8 Flash used 18 of 54 hours, Grok 4.7 used 10 after pretraining for 19 minutes). Mini-AA index: gpt-6-2-astra 37.4, Fable 5.2 33.7, Gemini 4 Carbon 32.9, gpt-6-astra 28.6, Opus 5.5 26.9, Gemini 3.8 Flash 8.1, Grok 4.7 5.1; a reference solution built by two agents scores 38.8. Every model scored 0 on the agentic index. Every full-length loop except one chose more parameters than compute-optimal: 4.4-16.0 tokens per parameter against about 20.
- **Evaluation habits.** In the meta-task, a session's own test followed the hidden change most closely ($\rho=0.77$ over 22 submitted models); the frequency of running the evaluator tracked the hidden change at $\rho=0.67$, and the amount of training data at 0.22. Sixteen of 22 own tests improved, 12 of them by more than the hidden tasks did. Each agent ran the tree once.

### Limitations and open questions

**Not tested.** Multiple runs per agent in the meta-task (single runs), harnesses other than the vendors' own, and whether results at 8 GPUs and 3-14 hours transfer to larger scale. The authors note no session ran without a framework, so the meta-task cannot separate the framework's share from the sessions' own work.

**Threats.** Few trials per cell (2 per task per agent) and overlapping intervals among top agents. The tagging of agent behaviour phases covers 357 of 464 trials and uses an automatic auditor. The kit instruction did not say submitting the untouched student counts as zero, which may have shaped a few low scores.

**My read:** the benchmark's value to environment builders is its structure rather than its leaderboard: continuous score to a bar, hidden grader, auditor, chained deliverables. Whether 3.4% is "the gap to RSI" depends on how the experts' bar was set.

### How to apply

**When to reach for it:** you are designing environments for long-horizon agent training or evaluation, or you want a harder test of research-agent skill.

**Steps to borrow the design.**
1. Define each task as initial state, goal metric, constraints, hidden grader.
2. Score continuously from baseline (0) to an expert-set bar (1), and keep golden recipes so the bar is attainable.
3. Chain two or three tasks so a deliverable feeds the next, and grade the end of the chain.
4. Run an automatic auditor over transcripts for rule violations and for behaviour statistics such as tune-versus-pivot counts.

**Pitfalls.** Keep the grader in a separate container; state what an empty or untouched deliverable scores. **Cost:** the full benchmark needs an 8-GPU node and up to 54 agent hours per full-loop trial.

**Smallest experiment:** chain two of your own tasks (for example, SFT then RL on a small model), and compare chained scores with each stage run from a fixed good checkpoint.

Assessment: Watch. Valuable environment design, but the full benchmark is compute-heavy and the headline 3.4% depends on how the bar was set.

### Connections

Closest prior work in the paper's comparisons includes benchmarks on small-scale research automation (RE-Bench), post-training and pretraining benchmarks (PostTrainBench, PreTrainBench), and agentic RL benchmarks; the paper plots 17 such benchmarks by compute and model size and claims large-scale LLM training lies far beyond them. The new elements are the chain-of-environments structure, a Frontier bar set by experts that can rise, golden recipes, and 8-GPU realism.

**Connections.** Idea 8 (StackEvolve) shows an agent loop with strict verification on similar hardware, and the cheating and drift concerns that motivate this benchmark's hidden grader and auditor. Idea 3's lesson (reader ability varies by memory form) applies to agents carrying notes across chained tasks. Idea 7 shows oversight probes can be built from small games; this benchmark uses an auditor for the analogous need.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333) — Mini-Frontier-Lab ran 8 frontier models × 29 open-ended LLM-training tasks × 2 trials (464 trials, 3,390 agent hours) with chained environments: the best Frontier rate was 3.4% (2 of 58 trials), the top Frontier scores (0.400-0.437) had overlapping 95% intervals near ±0.11, five of seven full-loop agents built working 0.97-2.14B chat models while all scored 0 on the agentic index, and agents tuned within a first approach 1.4 times per trial versus 0.26 pivots.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to ENV-20261230-10.
- 2026-12-14: created from bulletin 2026-12-14 (#6).
