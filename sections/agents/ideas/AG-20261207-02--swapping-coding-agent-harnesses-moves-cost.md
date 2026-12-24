---
id: AG-20261207-02
title: Swapping coding-agent harnesses moves cost up to 5.1x with no detectable success gap
tldr: Fixing the model and pairing tasks, three coding harnesses differ in cost by up to 5.1x while success gaps rarely survive correction; tool definitions and subagents carry most of the bill.
section: agents
also_in: []
subtopic: coding-agents
type: finding
tags: [harness-coupling, cost-reduction, agent-evaluation, coding-agents, benchmark-quality]
aliases: [HarnessTax, harness tax, harness cost decomposition, model-harness confound]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.05657', title: 'HarnessTax: How Much Does the Harness Matter for Coding Agents?', role: origin}
related:
- {id: AG-20261126-02, rel: combines-with}
- {id: AG-20261123-06, rel: combines-with}
- {id: AG-20261218-02, rel: combines-with}
- {id: AG-20261224-04, rel: combines-with}
superseded_by: null
---

## Summary

Teams pick a coding-agent harness — the runtime that supplies tools, prompts and context management — by brand or habit, and compare models across harnesses, so a "model A beats model B" result can really be a harness result. The study fixes the model and runs eight models in Claude Code, Codex CLI and Pi (open source, four tools: read, write, edit, bash, short instructions, no built-in subagents) on SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 and Terminal-Bench Science 0.1, comparing harnesses pairwise with tasks paired. In 36 of 72 same-model comparisons success rates are similar (gaps within 5%) while cost differs by up to 5.1x (median 1.33x). On Terminal-Bench 4.0 with Claude Fable 5 there is no detectable success gap but Claude Code costs 2.1x as much as Pi with 1.3x as many turns; on SWE-bench Lite it costs twice as much for 1.1% higher success. Pi reaches the cost-success Pareto frontier on all four benchmarks and stays on it in over 99% of 10,000 task resamples. The cost breakdown explains it: tool definitions and instructions are 94% of Claude Code's extra cost over Pi in one setting and subagent calls 72% in another, and enabling subagents in Codex costs 3.0x more on Terminal-Bench 2.0 without a success gain. Use it when you pay for coding runs at volume or compare models across harnesses; the caveat is that "no success difference" means none detected at these small benchmark sizes, and the one 17.5% Pi-deficit with Opus 4.8 shows the harness can matter.

## Detail

### Problem

Teams choose a coding-agent harness (the runtime around the model: tool definitions, prompts, context management, subagents) by brand or habit, and pay per token. If the harness leaves success unchanged but multiplies the bill, that is a direct, recurring cost, and it also muddies model comparisons: a "model A beats model B" result can really be "harness A is better tuned for model A". The study asks how much the harness matters and where the money goes.

### Mechanism

**Harness.** The software around a model that provides its tools, instructions and context management. The paper's three: Claude Code, Codex CLI and Pi (open source, four tools: read, write, edit, bash; short instructions; no built-in subagents).

**Subagent.** A separate model call launched by the main agent to do a sub-task, with its own context.

**Pareto frontier.** The set of (cost, success) points that no other point beats on both axes.

**Paired sign-flip test and Holm correction.** A paired test compares two harnesses on the same tasks, so task difficulty cancels; Holm correction guards against false positives when many comparisons are made.

This is an empirical study, so the "mechanism" is the experimental design.

1. Pick eight models and run each in each of three harnesses on SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 and Terminal-Bench Science 0.1.
2. For each model and benchmark compare harnesses pairwise, paired by task. Two success rates count as "similar" when the 90% interval of their gap lies within $\pm 10\%$. A gap is "detectable" under a paired sign-flip test at the 5% level.
3. Report cost per run, main-agent turns and where tokens go: the prefix (tool definitions and instructions), accumulated context, and output.
4. Control checks: the median "harness tax" stays 1.30x when both harnesses use the provider's native API format, and 1.30x when both success rates lie between 10% and 90%.
5. Decompose cost by component (for example, enabling subagents in Codex).

### Why it works

The authors' cost breakdown explains most of the effect. On SWE-bench Lite with Fable 5, tool definitions and instructions account for 94% of Claude Code's extra cost over Pi (Table 27). With GPT-5.6 Luna on SWE-bench Lite, subagent calls account for 72% of Claude Code's extra cost over Pi. Accumulated context and output make up most of every harness's cost on Terminal-Bench 4.0, with Claude Code's first call mostly tool definitions (Figure 6).

My read: success is capped by the model's ability on the task, and all three harnesses give the model a bash-capable loop. Extra machinery spends tokens but rarely changes which tasks get solved.

### Evidence

**Setup.** Eight models, three harnesses, four benchmarks, 95% paired-bootstrap intervals, Holm correction.

**Numbers (authors report).**
- In 36 of 72 same-model comparisons, success rates are similar (gaps within 5%) but cost differs by up to 5.1x (median 1.33x).
- Terminal-Bench 4.0, Claude Fable 5: no detectable success gap, but Claude Code costs 2.1x as much as Pi with 1.3x as many turns (Figure 1).
- SWE-bench Lite, Claude Fable 5: Claude Code costs twice as much as Pi for 1.1% higher success (Figure 2).
- Long tasks: only 2 of 42 same-model comparisons show a detectable success gap on TB4 and TB-Science, and neither survives Holm correction. One is Pi trailing Codex by 17.5% with Opus 4.8.
- Pi reaches the cost-success Pareto frontier on all four benchmarks, with both the cheapest model (GPT-5.6 Luna) and frontier models, and stays on the frontier in over 99% of 10,000 task resamples.
- Codex with subagents enabled costs 3.0x more on Terminal-Bench 2.0 without a success gain.
- Opus 5.5 on TB2: Codex 85.6% vs Claude Code 78.9% (Table 2), but outcomes differ on only 4 of 30 tasks.

### Limitations and open questions

Authors' caveats include benchmark difficulty and API-format differences, which they test. Coding benchmarks are small (for example, 30 tasks on TB2), so a gap of one or two tasks is noise; the paper handles this with paired tests, but many "similar" verdicts are bounded only to within 10%. Only three harnesses are studied and each has a different default configuration, so "harness" and "default prompts and tools" are entangled. Pricing is time-specific. Codex retries refused requests in their setup, which changes pass counts in a few runs.

My read: the strongest claim is about cost, which is measured directly. The claim "harness does not affect success" is really "no gap detected at this sample size", and the 17.5% Pi/Codex gap shows it can matter.

### How to apply

**When:** you pay for coding-agent runs at volume, or you compare models across harnesses.

**Steps:** (1) log per-run tokens split into prefix, context and output; (2) test a minimal four-tool harness against your current one on 30-100 of your own tasks; (3) toggle subagents off and compare cost and success; (4) trim tool definitions and instructions, since they dominate the first call.

**Pitfalls:** pair by task and do not read small gaps as real; keep the model fixed.

**Smallest experiment:** run your current harness and a stripped read/write/edit/bash harness with the same model on 50 tasks, record cost per run and success, and keep the cheaper one if the paired success difference is within your tolerance.

Assessment: Adopt now. Cost measurements are direct and actionable; treat the 'no success difference' claim as 'none detected' on small benchmarks.

### Connections

Prior harness work is mostly benchmark leaderboards that fold the harness and model together, plus vendor guidance on subagents. The study separates the two with a fixed model, pairs tasks, and breaks cost into prefix, context and output.

**Connections.** Idea 1 (VeilGRPO) trains for a world where the harness compresses context; HarnessTax shows why harnesses do so, since accumulated context dominates cost. Idea 5 and idea 6 both evaluate agents whose scaffold is part of the system under test, so both inherit this study's warning that harness effects can be large on cost and small on success.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657) — Holding the model fixed across Claude Code, Codex CLI and Pi on four benchmarks, 36 of 72 same-model comparisons had similar success but cost gaps up to 5.1x (median 1.33x), and enabling Codex subagents cost 3.0x more on Terminal-Bench 2.0 with no success gain.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation combines-with AG-20261224-04.
- 2026-12-18: +relation combines-with AG-20261218-02.
- 2026-12-07: created from bulletin 2026-12-07 (#2).
