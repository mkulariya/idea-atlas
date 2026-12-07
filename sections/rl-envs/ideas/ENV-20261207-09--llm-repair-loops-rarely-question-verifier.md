---
id: ENV-20261207-09
title: LLM repair loops rarely question a verifier that computes from the wrong column
tldr: In a repair pipeline whose speed checker read the wrong column, six models complied with the phantom alerts, doubting the value in at least 0.38% of repairs and never refusing.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: failure-mode
tags: [verifier, grader-audit, false-negatives, rlvr, repair-loops]
aliases: [Garbage In Verified Out, phantom constraint compliance, value-locus doubt, verifier-doubt coding scheme]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 3, generality: 3, actionability: 4, surprise: 4}
power: 68
evidence: C
first_seen: '2026-12-07'
last_updated: '2026-12-07'
sources:
- {arxiv: '2612.05155', title: 'Garbage In, Verified Out When the Verifier Is Wrong', role: origin}
related:
- {id: ENV-20261123-07, rel: alternative-to}
- {id: ENV-20261203-10, rel: alternative-to}
superseded_by: null
---

## Summary

Propose-then-verify designs, RL reward verifiers and agent self-checks all assume the verifier is right, though a verifier bug creates phantom constraints: alerts asserting a violation the data cannot support. This retrospective case study documents what models do when that happens: a data-loading defect made a speed verifier compute from a column that did not hold trip distance, and six models (GPT-4o down to a local 7B, including Qwen3-32B variants, Qwen3.5-9B and Qwen2.5-7B) repaired records under the resulting alerts. Responses were coded into classes, and those questioning the faulty distance value, called value-locus doubt, were counted, with a 95% completion threshold applied before mining. Across 10,090 encounters spontaneous doubt appeared in 308 (3.05%), corrected to 1.33%, and value-locus doubt in at least 0.38% (95% CI 0.26-0.51); GPT-4o produced one such case in 1,688 encounters (0.06%) and Qwen3.5-9B eighteen in 1,663 (1.08%). No encounter contains a refusal to repair (upper bound 0.18% per model, 0.030% pooled), while the faulty alerts hit 93.6% of 4,136 walk trips with a computable speed. The bulletin's explanation is untested: models treat the alert as authoritative evidence, so the cheapest response is to edit the field the alert names. Use it when you build propose-and-verify loops or RL with checker rewards: unit-test the verifier on known-good records, track the alert rate per rule as a smoke signal, and allow the model to dispute an alert. The caveats are one pipeline, one defect, a retrospective design, a coding rubric that gives a floor, and models that were never prompted to audit the checker.

## Detail

### Problem

Propose-then-verify designs assume the verifier is right. Reward verifiers in RL, repair loops in data pipelines and agent self-checks all share this. A verifier bug creates phantom constraints (violations the data cannot support), and the model may bend correct data to satisfy them.

### Mechanism

**Verifier.** An external checker that approves or rejects LLM output.

**Phantom constraint.** An alert asserting a violation the data cannot support.

**Rule of three.** With zero events in $n$ trials, the 95% upper bound on the rate is about $3/n$.

A retrospective case study. A data-loading defect made the verifier compute speeds from a column that did not hold trip distance. Six models (GPT-4o down to a local 7B, including Qwen3-32B variants, Qwen3.5-9B and Qwen2.5-7B) repaired records under these alerts. Responses were coded into classes, and responses that questioned the faulty distance value ("value-locus doubt") were counted, with a completion threshold of 95% applied before mining.

### Why it works

Not tested. My read: models treat the alert as authoritative evidence, so the cheapest response is to edit the field the alert names.

### Evidence

10,090 encounters. Spontaneous doubt (raw) 308 encounters (3.05% [2.70, 3.41]); corrected 1.33% [1.10, 1.56]. Value-locus doubt appeared in at least 0.38% of repairs (95% CI [0.26, 0.51]). GPT-4o produced one value-locus case in 1,688 encounters (0.06%); Qwen3.5-9B eighteen in 1,663 (1.08%). No encounter contains a refusal to repair (upper bound 0.18% per model; 0.030% pooled).  The faulty speed alerts hit 93.6% of 4,136 walk trips with a computable speed.

### Limitations and open questions

One pipeline, one defect, retrospective, a coding rubric that gives a floor, and models were not prompted to audit the checker. Evidence is weak (grade C); it is a failure-mode report, not a method.

### How to apply

**When:** you build propose-and-verify loops or RL with checker rewards.

**Steps:** unit-test the verifier on known-good records; track the alert rate per rule (a 93.6% alert rate is a smoke signal); allow the model to dispute an alert.

**Smallest experiment:** replay your verifier over a clean sample and review any rule that fires on more than a few percent.

Assessment: Watch. A credible single case showing a real failure mode; evidence is narrow.

### Connections

A single case study with six models; the contribution is a documented instance and a coding scheme for doubting the verifier.

**Connections.** Idea 3 (judge plus verifier) also concerns a checker that is not ground truth.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [Garbage In, Verified Out When the Verifier Is Wrong](https://arxiv.org/abs/2612.05155) — In a repair pipeline whose verifier computed speed from the wrong column, value-locus doubt of the faulty value appeared in at least 0.38% of repairs (95% CI 0.26-0.51) across 10,090 encounters, with no refusal to repair (pooled upper bound 0.030%) and the faulty alerts hitting 93.6% of 4,136 walk trips.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-07: created from bulletin 2026-12-07 (#9).
