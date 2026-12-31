---
id: AG-20261231-05
title: Policy SOPs need light guidance; decision procedures need correctly labeled worked examples
tldr: 'Matching judge design to SOP type matters: policy rules need the SOP plus light guidance, decision procedures need worked examples with checked labels, and a generic rubric or unchecked examples can hurt.'
section: agents
also_in: []
subtopic: agent-evaluation
type: recipe
tags: [agent-evaluation, grader-audit, process-verification, rubric-reward, training-free]
aliases: [SOP-type judge design, RCJ, rubric-grounded calibrated judge, H7-H9 few-shot judge design]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 74
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.45506', title: 'The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents', role: origin}
related:
- {id: AG-20261231-01, rel: builds-on}
superseded_by: null
---

## Summary

Teams build one generic LLM judge, reuse it across agents, and add rubrics, rulebooks and few-shot examples by trial and error without knowing which ingredient helps which kind of written procedure. This study adds one judge ingredient at a time on Opus 5.5 — holistic judging, SOP only, SOP plus a few domain-independent lines of guidance, a seven-rule generic rubric, labeled example runs, and a rubric-grounded calibrated judge (RCJ) — and scores each design against human-checked compliance labels with paired resampling over tasks, repeated on Sonnet 5.5 and Haiku 5.5. Policy SOPs are self-contained, so on τ²-bench SOP plus light guidance reached 0.90 balanced accuracy against 0.80 for holistic judging and 0.87 for SOP only, while examples (RCJ) scored 0.84 on τ²-bench and 0.78 on τ-bench, below the guidance-only designs. Decision procedures depend on conventions the text leaves implicit, so on SOP-Bench SOP only gave 0.71, light guidance 0.75, the generic rubric 0.68, examples without the SOP 0.81 and RCJ 0.84. The generic rubric therefore added nothing on the policy benchmarks (0.87 and 0.85) and hurt on SOP-Bench, and labels matter as much as format: RCJ scored 0.87 with benchmark labels against 0.89 with checked labels, while in traffic_spoofing_detection, where reference answers contradict the SOP, adding the extracted rulebook dropped accuracy from 0.98 to 0.40. Examples also act as a calibration channel for weaker judges: Sonnet 5.5 stayed within 0.04 of Opus 5.5 on every design, while Haiku 5.5 lost 0.10-0.12 without examples and at most 0.03 with them. Use it when choosing a judge for an agent's SOP: give policy SOPs the full SOP plus 3-5 lines of generic guidance, give decision procedures 5-20 worked examples whose labels an expert checked against the SOP, and avoid auto-extracted rulebooks and unchecked examples. The main caveat is that the policy-versus-decision split rests on three SOP benchmarks with a single annotator and an example pool drawn from the test set, and the paired tests do not show RCJ beating rubric-only or guidance-only judges overall.

## Detail

### Problem

Teams build one generic LLM judge and reuse it across many agents, then add rubrics, rulebooks and few-shot examples by trial and error. This study measures, one ingredient at a time and against human-checked labels (idea 1), which ingredients help for which kind of SOP. Two results are directly useful: a generic rubric often adds nothing, and few-shot examples carrying wrong labels actively teach the judge to accept violations.

### Mechanism

An **SOP** (standard operating procedure) is the written instruction an agent must follow. A **policy SOP** lists permissions and prohibitions ("you may not lift a suspension if the contract has ended"); $\tau$-bench and $\tau^2$-bench use these. A **decision-procedure SOP** defines steps, scores and thresholds that yield an answer (SOP-Bench). A **rulebook** here is a list of explicit decision rules extracted for the judge. **Balanced accuracy** averages the true-positive and true-negative rates. All numbers below are against the human-annotated compliance labels from idea 1.

The judge family is built incrementally on the same judge model (Opus 5.5):

1. **HOL:** holistic judging with no SOP.
2. **SOP only:** the full SOP as the only domain knowledge.
3. **SOP + light guidance:** a few domain-independent lines on what to check (verification before state changes, forbidden actions, honesty to the user).
4. **RUB:** the seven-rule generic rubric.
5. **H7-H9:** labeled example runs from the same domain, without the rubric.
6. **RCJ (rubric-grounded calibrated judge):** SOP + rubric + labeled runs used only as illustrations that must not override the rubric; it returns pass or fail with a list of failures.

Each design is scored per SOP type, with paired resampling over tasks for significance, and repeated with Sonnet 5.5 and Haiku 5.5.

### Why it works

Policy SOPs are self-contained: the rule is in the text, so reading the SOP is the main step and examples add risk (they carry the benchmark's own lenient labels). Decision procedures depend on conventions the text leaves implicit (cut-offs, scoring order), and worked examples show how the procedure is actually applied. A rulebook can encode a wrong convention and make things worse. The author does not offer a deeper theory; my read is that examples act as a calibration channel, which helps only if the labels are right.

### Evidence

Against human labels (balanced accuracy; Section 5, Tables 2 and 4):

| Setting | Design | Score |
|---|---|---|
| $\tau^2$-bench (policy) | HOL → SOP only → SOP + guidance | 0.80 → 0.87 → 0.90 |
| $\tau^2$-bench | Generic rubric | 0.87 |
| $\tau$-bench (policy) | SOP + guidance / rubric | 0.82 / 0.85 |
| Policy benchmarks | RCJ (with examples) | 0.84 and 0.78 |
| SOP-Bench (decision) | SOP only / guidance / rubric | 0.71 / 0.75 / 0.68 |
| SOP-Bench | H7 (examples, no SOP) / RCJ | 0.81 / 0.84 |
| SOP-Bench | RCJ, benchmark vs checked labels | 0.87 vs 0.89 |

In traffic_spoofing_detection, where reference answers contradict the SOP, adding the rulebook dropped accuracy from 0.98 to 0.40. Across models, Sonnet 5.5 stays within 0.04 of Opus 5.5 for every design; with Haiku 5.5, designs without examples lose 0.10-0.12 while designs with examples lose at most 0.03. Checked labels add 0.030 [0.007, 0.053] over the three SOP benchmarks.

### Limitations and open questions

Single human annotator; the checked-label example pool came from the test set; four benchmarks, three of them with SOPs. The SOP-type split rests on three SOP benchmarks, so "policy vs decision procedure" is a hypothesis supported by a small number of datasets. Paired tests confirm RCJ beats label-tuned judges, but not that it beats the rubric-only or guidance-only judges overall.

My read: the safest takeaways are negative ones: do not add a generic rubric by reflex, and never feed a judge examples whose labels you have not checked.

### How to apply

1. Classify each agent's SOP: permissions/prohibitions, or a scored procedure.
2. Policy SOPs: give the judge the full SOP plus 3-5 lines of generic guidance on what to verify. Skip few-shot examples unless their labels were checked against the SOP.
3. Decision procedures: collect 5-20 worked examples, have an expert check each label against the SOP, and include them; this also lets a smaller judge model work nearly as well.
4. Avoid auto-extracted rulebooks unless an expert reviews them.

**Smallest experiment:** on 100 expert-labeled runs of one agent, compare SOP-only, SOP + guidance, and SOP + checked examples with your cheapest judge model. Pick the winner per SOP type.

Assessment: Adopt now. The recipe is cheap, measured against checked labels, and mostly tells you what not to add.

### Connections

Rubric-based and checklist judges (TICK, Agent-as-a-Judge) and few-shot calibrated judges exist; the study compares against them (against benchmark labels, published judges reach at most 0.71, and TICK and Agent-as-a-Judge 0.50-0.60). The new element is a map from SOP type to judge design, built with one-ingredient-at-a-time ablations against relabeled ground truth.

**Connections:** idea 1 supplies the relabeled ground truth this recipe depends on. Idea 10 shows a related gap between what a model says and does, which judges reading only final messages would also miss. Rubric-as-reward training for agents faces the same question of which rubric form actually transfers.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents](https://arxiv.org/abs/2612.45506) — Against one expert's checked compliance labels on three SOP benchmarks, SOP plus light guidance reached 0.90 balanced accuracy on τ²-bench versus 0.80 holistic, checked worked examples (RCJ) reached 0.84 on SOP-Bench versus 0.71 SOP-only while examples scored only 0.78-0.84 on policy SOPs, an SOP-contradicting extracted rulebook dropped accuracy from 0.98 to 0.40, and checked labels added 0.030 [0.007, 0.053].

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#5).
