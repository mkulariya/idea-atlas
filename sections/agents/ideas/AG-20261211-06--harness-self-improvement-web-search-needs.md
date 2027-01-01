---
id: AG-20261211-06
title: Harness self-improvement for web search needs locked evaluation layers and a sealed test set
tldr: Splitting a web-search agent's harness into four evolvable layers and three locked evaluation layers, editing one layer at a time with accept/reject/invalidate gating, beats six open-source harnesses even with a 552B backbone.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [scaffold-search, harness-coupling, web-agents, agent-evaluation, benchmark-quality, tool-failure]
aliases: [SearchEvo, harness recursive self-improvement, locked evaluation layers]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 78
evidence: B
first_seen: '2026-12-11'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.15230', title: 'Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement', role: origin}
related:
- {id: AG-20261127-06, rel: variant-of}
- {id: ENV-20261126-10, rel: alternative-to}
- {id: AG-20261211-07, rel: combines-with}
- {id: ENV-20261214-08, rel: alternative-to}
- {id: AG-20261215-05, rel: combines-with}
- {id: AG-20261218-09, rel: alternative-to}
- {id: AG-20261218-10, rel: alternative-to}
- {id: AG-20261228-09, rel: has-variant}
- {id: AG-20270101-03, rel: alternative-to}
superseded_by: null
---

## Summary

Harness self-improvement works where a deterministic verifier says whether an edit helped, but open-web search has no such verifier, so the loop can optimise judge noise or quietly change the evaluation it is scored by. SearchEvo splits the harness into four evolvable execution layers (research planning, loop control, evidence memory, retrieval tools) and three locked evaluation layers (sandbox, zero-cache gateway, judge) that the optimiser cannot write to, and holds out about 25% of tasks as a practice set with the rest sealed for a single test of the final harness. The loop diagnoses the lowest failing layer from judge-independent behavioural signals, edits only that layer with a stated expected gain, runs the candidate under the locked layers, and gates with accept, reject-and-rollback, or invalidate-and-rerun when infrastructure faults hit. Across three frozen backbones (552B, 27B, 9B) and four benchmarks, the evolved harness beats all six external harness baselines, leading the strongest by up to 10.1 points on report generation, 17.0 pp on BrowseComp100 and 6.6 Item-F1 points on WideSearch, while cutting tool calls up to 6.9x and end-to-end cost up to 57%. A harness evolved only on the DRACO practice set transfers unchanged to ResearchRubrics with zero-shot gains; the evolved 27B model surpasses all 552B baselines paired with existing harnesses. Use it when you auto-tune an agent harness with an LLM optimiser and suspect the scores are noisy; the smallest experiment is to add only the invalidate path and count how many past regressions were actually infrastructure faults. Caveats: the six baselines were not given the same optimisation budget, only four benchmarks are used and two are judge-scored, and locking the judge limits who changes the grader rather than removing judge noise within the practice set.

## Detail

### Problem

Harness self-improvement works on code and maths tasks where a deterministic verifier says whether an edit helped. Open-web search has no such verifier, and the authors list three ways the loop breaks when it is transplanted: **verify** (silent retrieval outages make the model fall back to its own memory without raising any error, and noisy LLM judges move the scores), **attribute** (tool calls, page extraction, context compaction and loop control fail in sequence, so very different faults show up as the same symptom) and **edit** (long, noisy trajectories make intuitive edits ineffective).

The result is a self-improving loop that optimises noise, or an evaluation that the optimiser can quietly change.

### Mechanism

**Harness RSI** (recursive self-improvement): a test-time loop in which an LLM optimiser reads execution traces, diagnoses failures, rewrites the agent's harness (prompts, tools, context management, control flow) and keeps the revision as the starting point for the next round, while the model weights stay frozen.

**Open-web search benchmarks.** The paper evaluates report generation (DRACO, ResearchRubrics) and verifiable answer synthesis (BrowseComp, WideSearch).

**Judge-independent signals.** Behavioural telemetry such as tool errors and call counts that do not depend on an LLM judge's score.

**Seven layers.** The harness is split into four *evolvable execution layers*, from top to bottom $L_1$ Research Planning, $L_2$ Loop Control, $L_3$ Evidence Memory, $L_4$ Retrieval Tools, and three *locked evaluation layers* the optimiser may not touch: Sandbox, a zero-cache Gateway, and the Judge. Evidence flows from $L_4$ up to $L_1$, so a defect in a lower layer propagates upward.

**Data split.** About 25% of tasks form a practice set $\mathcal{D}_{\mathrm{evo}}$ (25/75 on DRACO, 23/77 on BrowseComp100); the rest is a sealed blind test set. Only the final incumbent harness $H^*$ crosses a "zero-leak barrier" for a one-shot test, with no test feedback going back.

**Loop (Diagnose, Edit, Run, Gate):**

1. *Diagnose* the lowest failing layer bottom-up, from judge-independent behavioural signals.
2. *Edit* only that layer, with a constrained single-layer change guided by an evolution ledger of earlier attempts. The optimiser states the expected gain in advance.
3. *Run* the candidate under the locked layers on the practice set.
4. *Gate* with a three-state verdict: **Accept** an effective update, **Reject** and roll back an ineffective one, or **Invalidate** runs hit by infrastructure faults so they are repaired and re-run. Log the outcome in the ledger.

If prompt edits stall, the loop escalates to executable loop-control changes.

### Why it works

The authors' argument is that each separation removes one failure mode: locked layers stop the optimiser from changing how it is graded; zero-cache gateway and an Invalidate state stop silent retrieval faults being scored as bad edits; bottom-up single-layer edits make attribution possible; and stating the expected gain in advance plus a ledger makes edits testable.

My read: the "Invalidate" verdict is the least obvious and probably the most useful: it separates "the edit was bad" from "the run was broken", which noisy-score loops conflate.

### Evidence

**Setup.** Three frozen backbones (DeepSeek-V4.1-Flash-1017 at 552B, Qwen3.8-27B, Qwen3.5-9B), four benchmarks, six open-source external harnesses as baselines.

**Reported results.** At every scale and benchmark SearchEvo beats all six external harnesses, leading the strongest baseline by up to 10.1 points on report generation, 17.0 pp on BrowseComp100 and 6.6 Item-F1 points on WideSearch. Tool calls fall by up to 6.9x and end-to-end cost by up to 57%. In the controlled comparison, the evolved 27B model surpasses all 552B baselines paired with existing harnesses. Harnesses evolved only on the DRACO practice set transfer unchanged to ResearchRubrics (zero-shot gains reported up to 15.x points; the figure was cut off in my text extraction, so check the paper for the exact value).

**Failure examples they document.** Enlarging the context window did not improve evidence retention (the space filled with low-signal web text, scores barely moved), and batched parallel retrieval did not help as expected.

I did not review the ablation tables of this paper in detail, so I cannot quote what each component contributes.

### Limitations and open questions

The authors compare against six open-source harnesses, but the baselines were not built for the same optimisation budget, and the evolved harness has had access to tuning on a practice set. Only four benchmarks, two judge-scored. LLM-judge noise is reduced by locking the judge, not removed.

My read: locking the judge protects against the optimiser changing the grader, but not against overfitting to the judge's quirks within the practice set; the sealed test set and the zero-shot transfer to ResearchRubrics are the better evidence on that point. I did not verify the cost accounting.

### How to apply

Use it when you auto-tune an agent harness with an LLM optimiser and you suspect the scores are noisy.

1. Freeze the sandbox, retrieval gateway (disable caches) and grader in code the optimiser cannot write to.
2. Split tasks 25/75 into practice and sealed test; evolve on practice only; test the final harness once.
3. Constrain each edit to one layer and require a written expected gain.
4. Add an Invalidate path: if a run saw tool timeouts or empty retrievals, re-run instead of scoring it.

Smallest experiment: add only step 4 to an existing loop and count how many past "regressions" were infrastructure faults.

Assessment: Try in an experiment. The loop design is concrete and cheap to copy, though I did not check the ablations and the baselines were not tuned equally.

### Connections

Earlier work the paper cites on self-improving agents includes ADAS, AFlow, STOP, SICA, DGM and Hyperagents, and on harness evolution Meta-Harness, RHO and AHE. Those mostly target tasks with deterministic verifiers. The difference here is the explicit seven-layer split between evolvable and locked components, the three-state gate, the ledger, and the sealed one-shot test.

**Connections:** idea 7 (HarnessWorld) reduces the cost of choosing edits and could sit inside this loop; idea 1 (the $D^2$ test) is the adversarial version of the same worry, an optimiser that games a verifier, and the locked-judge design addresses the easy version of it.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement](https://arxiv.org/abs/2612.15230) — Splitting a web-search harness into four evolvable and three locked evaluation layers with an accept/reject/invalidate gate beat six external harnesses across three frozen backbones, by up to 10.1 points on report generation, 17.0 pp on BrowseComp100 and 6.6 Item-F1 on WideSearch, with tool calls down up to 6.9x and cost down 57%.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation alternative-to AG-20270101-03.
- 2026-12-28: +relation has-variant AG-20261228-09.
- 2026-12-18: +relation alternative-to AG-20261218-10.
- 2026-12-18: +relation alternative-to AG-20261218-09.
- 2026-12-15: +relation combines-with AG-20261215-05.
- 2026-12-14: +relation alternative-to ENV-20261214-08.
- 2026-12-11: +relation combines-with AG-20261211-07.
- 2026-12-11: created from bulletin 2026-12-11 (#6).
