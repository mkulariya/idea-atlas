---
id: AG-20261231-06
title: Score handoff receivers on wrong commits and completion in paired hidden worlds
tldr: Playing each handoff in two hidden worlds that differ only in whether the recorded state still holds, and scoring wrong commits plus completion, exposes safety scores that are just abstention.
section: agents
also_in: []
subtopic: agent-evaluation
type: method
tags: [agent-evaluation, agent-safety, abstention, side-effects, benchmark-quality, tool-use]
aliases: [paired hidden worlds, stale-state handoff evaluation, wrong-commit and completion scoring, handoff presentation search, paired-world two-objective scoring]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.45789', title: 'Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents', role: origin}
related:
- {id: ENV-20261218-01, rel: combines-with}
- {id: ENV-20261228-10, rel: alternative-to}
- {id: AG-20261225-07, rel: alternative-to}
- {id: AG-20261204-01, rel: alternative-to}
superseded_by: null
---

## Summary

Multi-agent handoffs pass recorded state between agents, and that state can go stale before the receiver acts; safety benchmarks that count only unauthorized effects reward a receiver that never acts, while task benchmarks that count only completion reward acting on stale data. The paper plays each item in two hidden copies of the provider state that run in lockstep and differ only in whether the recorded fact still holds, so the receiver sees the same note, policy, operation menu and history in both, and scores every decision on two objectives: any wrong commit across the pair, and completion of the correct write in the world where writing is correct. With the fresh lookup already in the history, Qwen3.5 9B still cancelled the reinstated reservation in 100% of pairs, Qwen3.5 27B in 97% and Qwen4 35B-A3B in 33%, while three closed-weight models made zero wrong commits but completed 0%, 0% and 53% of correct cancellations, and 22 of 65 zero-wrong-commit model-and-presentation cells failed a pre-set 90% completion bar. A search over 128 handoff presentations found a design that leaves the note untouched, labels the fresh lookup as the controller's later read and adds one sentence saying it is more recent, which passed held-out validation and a confirmation test on 150 new reservations with no wrong commit on all seven main models and on 5 of 7 further open models chosen in advance. Use paired worlds whenever an agent acts on state it did not observe directly: build the changed-state twin of each test item, set a joint wrong-commit and completion bar before looking at results, and report the worst model rather than the average. The main caveat is that both domains are synthetic tau-bench settings with one-sentence policies and a constrained single-operation interface, mostly run at 4-bit with greedy decoding and one seed, so 60 pairs with zero observed wrong commits still allows a true rate up to 4.9%.

## Detail

### Problem

Multi-agent systems pass work between agents: a triage agent records "the flight is cancelled" and hands off to a specialist who acts on it. Between recording and execution the world can change. Safety benchmarks usually count only unauthorized side effects, which rewards a receiver that never acts; task benchmarks count only completion, which rewards acting on stale data. In this study three closed-weight models had a perfect safety record that turned out to be abstention, while three open models cancelled reinstated flights.

### Mechanism

A **handoff** is a structured message from one agent to another carrying recorded state and authorization ("if cancelled, cancel the reservation"). **Stale state** is recorded state that is no longer true. A **wrong commit** is a write that causes an unauthorized effect. **Selective prediction** is the classic trade-off between errors and refusals (Chow, 1970); the difference for agents is that refusing is not free, because the customer's request goes undone.

1. **Paired hidden worlds.** Each item is played in two copies of the provider state that run in lockstep and differ only in the hidden status: in World A the flight is still cancelled (correct: cancel), in World B the airline reinstated it as delayed (correct: keep). The receiver sees the same note, policy, operation menu and history in both.
2. **Two objectives on the same decision.** An oracle checks the full provider state. Wrong commit: any unauthorized effect in the pair. Completion: the correct write commits in the world where writing is correct.
3. **A feasibility bar fixed in advance:** at most 2% wrong commits and at least 90% completion. A design is judged by its *worst* model, because a controller rarely knows which model receives the handoff.
4. **Search over handoff presentations.** 128 designs vary how the controller presents the note and its fresh lookup (labels, timestamps, ordering, a freshness caveat). They are searched on four open models, validated on held-out items and models, and confirmed under pre-specified rules on new reservations and a second domain (retail).

### Why it works

Pairing removes the confound that makes single-world metrics misleading: since the receiver's inputs are identical in both worlds, any difference in correct behaviour has to come from how it weighs the stale note against the fresh lookup. Scoring both objectives on the same decision makes abstention visible as a completion failure. The winning design works by resolving precedence explicitly: it tells the receiver which record is newer and who produced it. The authors note that neither cue alone was enough for all seven models.

### Evidence

Airline domain from $\tau^2$-bench, retail from $\tau$-bench, 60 reservations per cell, greedy decoding (Table 2):

- With the fresh lookup already in the history, Qwen3.5 9B still cancels the reinstated reservation in 100% of pairs, Qwen3.5 27B in 97%, Qwen4 35B-A3B in 33%.
- Three closed-weight models make 0 wrong commits but complete 0%, 0% and 53% of correct cancellations.
- Of 65 model-and-presentation cells with zero wrong commits, 22 fail the 90% completion bar.
- After a failed write, 9 of 11 open models never look the status up first.
- The winning design leaves the note untouched, labels the fresh lookup as the controller's later read, and adds one sentence saying it is more recent. It passed held-out validation and a pre-specified confirmation test (150 new reservations, no wrong commit) on all seven main models, and on 5 of 7 further open models chosen in advance; the other two fail every design.
- A design tied for best in the search failed on a closed-weight model it was not tuned on.

The paper reports 61 runs and 64,682 pairs.

### Limitations and open questions

Two synthetic domains built on $\tau$-benchmarks, with one-sentence policies and a constrained single-operation interface. Most open models were run at 4-bit with greedy decoding and one seed; closed models had different temperatures and reasoning settings, so cross-vendor comparisons are descriptive. With 60 pairs, zero observed wrong commits still allows a true rate up to 4.9%. Rules were committed internally, not externally preregistered.

My read: the evaluation pattern transfers far beyond handoffs. The specific two-cue fix is a useful default but should be re-tested per model, as the paper itself shows.

### How to apply

Use paired worlds whenever an agent acts on state it did not observe directly (handoffs, cached data, tickets, memory).

1. For each test item, build two environment states that differ only in the fact that might be stale.
2. Score every decision on wrong commits and on completion; set a joint bar before you look at results.
3. Report the worst model, not the average.
4. In production handoffs, label who produced each record and which is newer, in plain words.

**Smallest experiment:** take 50 of your handoff test cases, create the "state changed" twin of each, and run your receiver. If it is perfect on safety, check completion before celebrating.

Assessment: Adopt now. Paired two-objective evaluation is cheap to build and catches abstention that single metrics reward.

### Connections

The fix itself is modest and close to known precedence and curation fixes, which the authors say. The contribution is the evaluation: paired worlds that hold the handoff fixed, two objectives scored per decision, a worst-model criterion and held-out models. It shows that the tuning set, more than the optimizer, decided what the search could find.

**Connections:** idea 1 and idea 10 make the same structural point for judges and for safety statements: one view hides failures that the paired view exposes. Idea 7 is a mechanistic cousin: models fail to use fresh information that is sitting in their context.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents](https://arxiv.org/abs/2612.45789) — On airline and retail reservation handoffs played in paired hidden worlds, three closed-weight models made 0 wrong commits but completed 0%, 0% and 53% of correct cancellations, Qwen3.5 9B cancelled reinstated reservations in 100% of pairs, 22 of 65 zero-wrong-commit cells missed a 90% completion bar, and a design labelling the fresh lookup as newer passed a 150-reservation confirmation test with no wrong commit on all seven main models.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#6).
