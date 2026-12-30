---
id: ENV-20261204-08
title: Tool selection errors track missing documentation, and doc repair needs record-revealing tools
tldr: With synthetic tools whose docs hide known constraints, frontier models select tools about as well as a heuristic using only disclosed information, so most residual errors come from missing documentation, not capability.
section: rl-envs
also_in: []
subtopic: env-construction
type: finding
tags: [information-flow, benchmark-quality, agent-evaluation, task-synthesis, tool-failure]
aliases: [disclosure level, heuristic ceiling, documentation refinement, record-revealing tools]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.03203', title: On Tool Use and Selection Under Ambiguity, role: origin}
related:
- {id: ENV-20261204-03, rel: combines-with}
- {id: ENV-20261126-01, rel: combines-with}
- {id: AG-20261217-07, rel: alternative-to}
- {id: AG-20261230-05, rel: alternative-to}
superseded_by: null
---

## Summary

Public tool-use benchmarks are near saturation (the paper cites 99.1% on tau2-bench and 77.47% on BFCLv4), yet performance falls on internal tools with sparse documentation, and it is unclear how much of that gap is model weakness versus information no model could infer. The authors build a testbed of 8 generated tools over two databases, where each tool's hidden constraints are documented independently at a set disclosure level (Low at probability 0.25, High at 0.55, Full being everything), and compare models against a heuristic ceiling that uses only disclosed information, proved optimal under the paper's assumptions. Across 13 disclosure levels, the top third of evaluated models reaches at least 95% of the heuristic's accuracy at 9 of the 13 and never falls below 90%; at Low disclosure 10 of 15 models are statistically tied with the heuristic, and none are at High. Giving an example for every tool lifts gpt-5.6-sol from 43.1% to 91.0% at Low and from 67.6% to 94.9% at High, though it still sits 9.0 points below a raised generous bound. Hiding constraints matters little unless the query offers both sides of a mutually exclusive parameter pair (60% versus 1% accuracy), and a privileged prompt stating that some parameters cannot be used together raises accuracy to 95% when constraints are shown and 91% when hidden. Documentation refinement works only with record-revealing tools and high reasoning effort: a REPL exploration agent reaches 92.6% at high disclosure and 90.5% at low, whereas DRAFT and ToolObserver stay at or below the zero-shot baseline. Use it when you ship agents on internal APIs with weak docs; caveats are synthetic data-retrieval tools over two databases, refinement run with one backbone and evaluated with another, and write-heavy tools or tool sets beyond eight untested.

## Detail

### Problem

Public tool-use benchmarks are near saturation (the paper cites 99.1% on tau2-bench and 77.47% on BFCLv4), yet teams find performance falls on internal tools with sparse documentation and unwritten tacit knowledge. The question is how much of that gap is model weakness and how much is simply missing information that no model could infer. If the gap is information, then better prompting or a stronger model will not close it, and the fix is on the tool side: better docs, examples, or an automated way to discover what the docs omit. The paper builds a controlled testbed so these cases can be separated and the value of documentation repair measured against a ceiling.

### Mechanism

**Tool selection / tool calling.** Choosing which of several tools fits a query, then filling its arguments correctly.

**Disclosure level.** The probability that each hidden constraint of a tool is mentioned in its documentation: Low ($p=0.25$), High ($p=0.55$), Full (everything, from a fixed template).

**Heuristic ceiling.** The expected accuracy of a rule that picks, at random, one of the tools whose documentation matches the most constraints in the query, excluding tools that contradict it. The authors prove when this is optimal (their appendix C.2).

**Documentation refinement.** An agent explores the tools, infers undocumented behavior and rewrites the docs.

**REPL agent.** An exploration agent in a Python environment, where tool responses stay out of the model's context unless printed.

**Testbed.** Two databases (a synthetic Zoo and a downloaded FRED subset). Each is partitioned by constraints over its schema, and each partition gets its own tool for an operation (count, aggregate, update, delete) or a function interface with inter-parameter dependencies. A set has $n=8$ tools. Queries have a gold tool, typed parameters and an answer. For each tool a random subset of its partition's constraints is hidden and a second model pass documents the rest, with each constraint disclosed independently at the level's probability. Because tools are generated, a model cannot know which tool holds an answer from training.

**Experiments.** (1) Tool selection and calling at Low, High and Full, against the heuristic ceiling, with 800 questions per level and ten further random levels with the heuristic's prediction registered before any model call. (2) Interface complexity: parameter constraints such as mutual exclusion or deep constraint trees. (3) Refinement: agents explore tools that return, besides the normal result, the records the result was computed over, then rewrite the documentation. Compared agents are DRAFT, ToolObserver, a "free" agent (all tools in context, batching calls) and a REPL agent. Hyperparameters swept: reasoning effort, truncation of returned records (default 50) and tool-call budget (default 40).

### Why it works

The authors' hypothesis is that frontier tool-use performance is bounded by information, whether from documentation or interaction, not by capability, and the heuristic gives a ceiling that tests it. The exceptions come from default behaviours. Models over-supply arguments, which breaks mutually exclusive parameters. In refinement, evidence is usually collected but the agent fails to notice that something is missing or to write it down; the REPL agent gathers enough evidence to score the true constraints with roughly 85% probability, yet only documents it at high reasoning.

My read: the heuristic ceiling is a useful baseline for any tool-use evaluation, since it separates information-limited errors from model errors without human labels.

### Evidence

**Tool selection (Figure 3, Table 6).** Across 13 disclosure levels, the top third of the evaluated models reaches at least 95% of the heuristic's accuracy at 9 of the 13 and never falls below 90%. At Low, 10 of 15 models are statistically tied with the heuristic; none are at High, where the closest (gpt-6-astra) is 2.8 points below (95% CI -5.0 to -0.6). About 12% of predictions fall outside the top-matching group at both levels.

**Few-shot (Tables 8, 9).** With an example for every tool, gpt-5.6-sol goes from 43.1% to 91.0% at Low and from 67.6% to 94.9% at High, but still sits 9.0 points below the (generous) raised bound.

**Reasoning effort.** Mostly no effect on frontier models. gpt-5.4 and gpt-5.6-luna improve about 6 points at Low and 10 at High with high effort versus none, mainly in filling documented parameters.

**Interface complexity (Table 1).** Hiding constraints matters little unless the query offers both sides of a mutually exclusive pair: 60% versus 1% accuracy. A privileged prompt stating that some parameters cannot be used together raises accuracy from 60% to 95% (constraints shown) and from 1% to 91% (hidden).

**Refinement (Figures 6-8).** DRAFT underperforms the zero-shot baseline; ToolObserver stays at or below zero-shot. The REPL agent at high reasoning reaches 92.6% (high disclosure) and 90.5% (low disclosure); with a large call budget and no reasoning it gets 74.7% at low disclosure, 47.2 points above zero-shot. Without record-revealing tools, refinement fails (their appendix D.4).

### Limitations and open questions

**Stated:** synthetic data-retrieval tools over two databases; refinement agents run with one backbone (GPT-5.4) and are evaluated zero-shot with another (GPT-5.6-luna); variance was estimated only on a subset of experiments; DRAFT and ToolObserver were not re-run for variance.

**Not tested:** write-heavy tools, real enterprise APIs, tools where outputs do not expose records, and tool sets of more than eight.

My read: the "models are near the ceiling" result partly reflects that tools are generated and relatively uniform, and the 12% off-heuristic rate suggests some headroom. The heuristic is optimal only under the paper's assumptions.

### How to apply

**When:** you ship agents on internal APIs with weak documentation.

**Steps:**

1. Build a ceiling: for each query, count how many query constraints each tool's docs mention, and measure how often your agent picks a top-matching tool.
2. If you are near the ceiling, fix information (docs, examples, data-revealing tool outputs), not the model.
3. Add examples for every tool where you can: the biggest jump reported (43.1% to 91.0% at Low for one model).
4. Add an explicit note about mutually exclusive parameters.
5. To auto-repair docs, let a REPL agent call tools freely, return the underlying records, use high reasoning, and prompt it that tools may be constrained by field.

**Pitfalls:** one-tool-at-a-time exploration and overly specific probe calls return filtered results with little evidence.

**Smallest experiment:** 8 tools, 100 queries, hide half the constraints, then compare the agent to the ceiling heuristic with and without examples.

Assessment: Try in an experiment. The ceiling heuristic and the mutual-exclusion warning are directly usable, though the testbed is synthetic.

### Connections

Closest prior work: DRAFT, Play2Prompt and ToolObserver (documentation refinement), RoTBench (character and word-level noise in tool APIs), Li et al. 2026 (iteratively improving instructions and schema descriptions), and Kumar 2026 (few-shot examples help more than documentation). New: *semantic* missing information with a provable heuristic ceiling, a controlled disclosure dial, and a finding that earlier refinement gains likely depended on tools that leak information about their data.

**Connections.** It complements idea 3 (CUAnything): in both cases the interface determines what the agent can know. It is an alternative to training for tool use, and it combines with idea 10 (RACE), whose learned rules are one way to store recovered knowledge.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [On Tool Use and Selection Under Ambiguity](https://arxiv.org/abs/2612.03203) — With 8 synthetic tools over two databases and 800 questions per disclosure level, the top third of 15 models reach at least 95% of the disclosed-information heuristic ceiling at 9 of 13 levels, while REPL documentation refinement reaches 92.6%/90.5% only with high reasoning and record-revealing tool outputs.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to AG-20261230-05.
- 2026-12-17: +relation alternative-to AG-20261217-07.
- 2026-12-04: created from bulletin 2026-12-04 (#8).
