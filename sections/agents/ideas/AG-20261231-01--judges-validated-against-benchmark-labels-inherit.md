---
id: AG-20261231-01
title: Judges validated against benchmark labels inherit the labels' blind spots
tldr: When benchmark labels check only the end state, choosing the LLM judge that best agrees with them picks the judge that inherits their blind spots; relabeling runs against the written procedure reverses the ranking.
section: agents
also_in: []
subtopic: agent-evaluation
type: finding
tags: [agent-evaluation, grader-audit, benchmark-quality, false-negatives, process-verification]
aliases: [compliance success vs outcome success, procedure-based relabeling, judge selection bias from label noise, label-tuned judge]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 5}
power: 83
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.45506', title: 'The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents', role: origin}
related:
- {id: ENV-20261123-07, rel: alternative-to}
- {id: ENV-20261218-01, rel: alternative-to}
- {id: ENV-20261125-02, rel: alternative-to}
- {id: ENV-20261224-07, rel: combines-with}
- {id: AG-20261231-05, rel: extended-by}
superseded_by: null
---

## Summary

Enterprise agents must follow standard operating procedures, yet public agent benchmarks such as τ-bench, τ²-bench, SOP-Bench and AgentRewardBench label runs mostly by end state or reference answer, so a run that broke the procedure can be scored a success. The author writes a seven-rule, domain-independent compliance rubric and has one reviewer relabel all 2,039 stratified locked-test runs from the four benchmarks by reading the SOP and the full trace, not only the runs where judges disagree. Judges are then scored three ways: against benchmark labels (current practice), against the human labels, and on planted defects with known verdicts. The benchmark label disagreed with the human label on 472 of 2,039 runs (23%). Judges tuned on benchmark labels reached 0.81 balanced accuracy against labels but 0.76 against human labels, while the rubric-grounded RCJ judge reached 0.78 against labels and 0.82 against humans; RCJ beat the label-tuned judges by 0.057 with both paired-resampling intervals above 0.035. Of 1,635 runs where RCJ and the benchmark label agree, both are wrong on 207 (13%), errors that disagreement-only audits cannot see, and on the 404 disagreements the human label sides with RCJ on 265 (66%). Use this whenever a judge gates releases, filters training data or scores agent updates against procedural rules: relabel 100-200 stratified runs by SOP and trace and rank judges against those labels. The main caveats are a single annotator with no inter-annotator agreement, one judge model family, fixed trajectories, and the effect on actual agent updates left argued rather than measured.

## Detail

### Problem

Enterprise agents carry out standard operating procedures (SOPs): rebook a flight under a fare policy, approve a merchant, classify a dangerous-goods shipment. A run is acceptable only if the result is right **and** the procedure was followed on the way. Teams increasingly put an LLM judge in the release loop to check this at scale, and they choose that judge by measuring how often it agrees with the labels shipped with public benchmarks such as $\tau$-bench, $\tau^2$-bench, SOP-Bench and AgentRewardBench.

The problem is that those labels mostly check the end state or a reference answer. In one $\tau^2$ telecom run the agent re-activated a phone line whose contract had expired, which the policy forbids, and told the customer the service was restored; the benchmark scored it a success because the final database matched. If you pick the judge that best reproduces such labels, you pick the judge that best reproduces their mistakes, and any prompt revision or agent update chosen by that judge can keep the violation in place.

### Mechanism

An **LLM judge** (LLM-as-judge) is a model prompted to read an agent's run and return pass or fail. **Outcome success** asks whether the final state and what the user was told match a correct run; **compliance success** additionally requires that every step the SOP mandates was followed and nothing forbidden was done. **Balanced accuracy** is the mean of the true-positive and true-negative rates, so a judge cannot score well just by saying "pass" on a pass-heavy dataset. A **policy SOP** lists what the agent may and may not do; a **decision-procedure SOP** defines steps, scores and thresholds that produce an answer.

1. **Define success as compliance.** The author writes a seven-rule, domain-independent rubric (right final state and answer, mandated verification and confirmation before state changes, no forbidden actions, required formats, and so on). A run passes only if all seven rules hold.
2. **Relabel every sampled test run.** A human reviewer reads the full SOP and the full execution trace of each of 2,039 locked-test runs drawn from the four benchmarks and assigns a pass or fail label under the rubric. Crucially this covers *all* runs, not only the ones where a judge disagrees with the benchmark, so errors that the judge and the benchmark share become visible.
3. **Score judges three ways.** Experiment 1 measures agreement with benchmark labels (the usual practice). Experiment 2 measures agreement with the human labels. Experiment 3 uses planted defects whose correct verdict is known.
4. **Compare judge designs** that add one ingredient at a time: holistic judging, SOP only, SOP plus light guidance, the generic rubric, worked examples with labels (H7-H9), and RCJ, a rubric-grounded calibrated judge that reads the SOP, applies the rubric and uses labeled runs only as illustrations. All main runs use Opus 5.5 as the judge model.

### Why it works

A judge tuned on labels (through few-shot examples or prompt selection) is fitted to whatever the labels encode. When the labels systematically pass a class of violations, the judge learns that this class is acceptable. Agreement with the labels then rewards the judge for copying the error, so the metric used to choose judges is biased toward the wrong judge. Reviewing every run, rather than only disagreements, measures the shared errors that disagreement-only audits cannot see. My read: this is the classic label-noise problem from supervised learning (test-set label errors change model rankings), applied to the evaluator itself rather than the model being evaluated.

### Evidence

The author reports that the benchmark label disagrees with the human label on 472 of 2,039 sampled runs (23%); the sample is stratified by domain, agent and label, so this rate describes the sample, not each full benchmark.

| Judge | vs benchmark labels | vs human labels |
|---|---|---|
| H7/H8 (tuned on benchmark labels) | 0.81 | 0.76 |
| RCJ | 0.78 | 0.82 |
| Benchmark label itself | — | 0.77 |

(Balanced accuracy, mean over the three SOP benchmarks; Section 5, Table 2.) Of the 404 runs where RCJ and the benchmark disagree, the human label sides with RCJ on 265 (66%). On the 1,635 runs where they agree, both are wrong on 207 (13%). Paired resampling over tasks shows RCJ beating H7 and H8 by 0.057, with both intervals above 0.035; its differences from the rubric-only judge and from SOP-plus-guidance are not significant. In the traffic_spoofing_detection domain, 39 of 89 medium-risk reference answers contradict the SOP.

### Limitations and open questions

All human labels come from one reviewer, with no reported inter-annotator agreement. The worked-example pool used for the "checked labels" comparison was drawn from the test set and labeled by the same reviewer, which the author notes may favor it. The judges are all from one model family (Opus, Sonnet, Haiku 5.5). The experiments use fixed trajectories; whether label-tuned judges actually steer agent updates toward violations over successive releases is argued, not measured.

My read: the headline ("judge rankings reverse once you fix the labels") is robust enough to act on, but the exact accuracies depend on one person's reading of each SOP. A second annotator on a subset would make this much stronger.

### How to apply

Reach for this whenever an LLM judge gates releases, filters training data or scores agent updates against procedural rules.

1. Sample 100-200 runs from your own traffic or benchmark, stratified by pass and fail labels.
2. Have a domain expert (ideally two) relabel each run by reading the SOP and the full trace, not only the end state.
3. Measure each candidate judge against the expert labels, and separately count runs where the judge and your existing label agree but are both wrong.
4. Never pick judge prompts or few-shot examples by agreement with outcome-only labels.

Pitfall: ambiguous SOPs. Log runs where the SOP does not decide the case instead of forcing a label. **Smallest experiment:** relabel 100 runs where your current judge and your outcome check agree; if more than a handful are wrong, your judge-selection metric is biased.

Assessment: Adopt now. Relabeling a few hundred runs against the procedure is cheap and changes which judge you should ship.

### Connections

Label errors in test sets and the outcome-versus-compliance distinction are not new, and the paper says so. What is new is relabeling every sampled test run across several agent benchmarks and using those labels to rank judges, which exposes that the ranking of judge designs reverses. The paper also measures the 13% of shared errors that disagreement-only audits miss.

**Connections:** idea 5 is the practical recipe from the same study (which judge design fits which kind of SOP). Idea 3 is the same failure in agent memory: an outcome label (profit) misattributes credit to the process that produced it. Idea 10 shows that a model's stated safety and its enacted behaviour also diverge, another place where checking only one view misleads. Idea 8 warns that a rising pass rate in self-generated training can come from a verifier accepting incomplete work, the training-time twin of a lenient judge.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents](https://arxiv.org/abs/2612.45506) — Relabeling 2,039 stratified runs from four agent benchmarks against a compliance rubric, benchmark labels disagreed with human labels on 23% of runs, label-tuned judges scored 0.81 against labels but 0.76 against humans versus RCJ at 0.78/0.82 (paired difference 0.057, both resampling intervals above 0.035), and 13% of the runs where judge and label agree were wrong under both.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation extended-by AG-20261231-05.
- 2026-12-31: created from bulletin 2026-12-31 (#1).
