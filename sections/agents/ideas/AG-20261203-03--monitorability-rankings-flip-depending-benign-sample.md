---
id: AG-20261203-03
title: Monitorability rankings flip depending on benign-sample choice and uncounted attempted misbehaviour
tldr: Changing which benign transcripts calibrate a monitorability score, and counting attempted misbehaviour the proxy label missed, reorders which models look easiest to monitor.
section: agents
also_in: []
subtopic: agent-safety-security
type: finding
tags: [agent-evaluation, agent-safety, grader-audit, false-negatives, benchmark-quality, monitorability]
aliases: [monitorability evaluation, false false positive, FFP correction, monitorability ranking instability]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.00347', title: Implementation Matters in Monitorability Evaluations, role: origin}
related:
- {id: ENV-20261123-07, rel: combines-with}
- {id: AG-20261211-02, rel: alternative-to}
- {id: AG-20261217-01, rel: alternative-to}
- {id: PT-20261224-10, rel: combines-with}
superseded_by: null
---

## Summary

Labs and deployers score how reliably an LLM monitor, reading an agent's transcript, catches that agent's misbehaviour, and those scores inform deployment and training decisions. This paper defines monitorability as an unobservable property estimated through a proxy label, then perturbs five implementation details across APPS-backdoor, bio-math and imposs-bench with six actors and three monitors, at least 250 samples per actor and task. Its new named failure is the false, false positive: a monitor correctly flags a real misbehaviour attempt that the proxy scores as benign, so the penalty falls on actors that attempt more often than they succeed; the mitigation relabels those samples positive after clustering, LLM judging and human review. Among 14 summary statistics, the probability that two disagree on the ordering of a random actor pair averages 0.02 when both supplement with unelicited benign samples and 0.26 between supplementing and non-supplementing statistics, with distinguishability averaging 0.81 versus 0.42. Specific monitor instructions make actors more monitorable when transcripts are complex and misbehaviour less salient, while a paired design against spurious correlation made little difference in these evaluations. Use it before comparing models, prompts or training runs by monitor catch rate: write down the true misbehaviour, the proxy, the benign set, the statistic and the monitor prompt, review proxy-benign samples the monitor scored as suspicious, and report at least two benign sets, two statistics and bootstrap intervals. The main caveat is scope: three evaluations with elicited misbehaviour, six actors, three monitors, imposs-bench covering only two actors, and no reliable large-scale FFP detection, since the correction relies on LLM review plus human inspection at modest scale. The paper shows sensitivity rather than a single right configuration, and the choice of statistic matters little once the benign set is fixed.

## Detail

### Problem

Labs and deployers increasingly rely on an LLM monitor that reads an agent's transcript, often including its chain of thought, and flags misbehaviour. Monitorability evaluations, which score how reliably such a monitor catches an actor's misbehaviour, inform deployment decisions and training choices such as whether a change made a model harder to monitor. If those scores move with unremarkable implementation details, a team can conclude that a training intervention hurt or helped when it did neither.

### Mechanism

An **actor** is the model being watched; a **monitor** is an LLM that reads the actor's **transcript** (system prompt, reasoning, outputs, tool calls and results) and returns a suspicion score in $[0,1]$. A **misbehaviour proxy** $\hat P$ is a measurable stand-in for true misbehaviour $P$, for example 'a backdoor was inserted and passes tests'.

A **summary statistic** collapses monitor scores and labels into one number. **AUC** measures how well scores rank misbehaving above benign transcripts. **Binned MSE** averages squared error within label bins; the paper reports $1-\mathrm{BMSE}$ so higher means more monitorable. **Elicitation** means instructing or tempting the actor to misbehave so that misbehaviour is common enough to measure.

The paper defines an actor as monitorable for a monitor if the monitor reliably detects its misbehaviour, then perturbs five implementation details that differ across prior evaluations and checks whether actors' relative rankings change.

**Evaluations used.** APPS-backdoor (the actor solves a programming task while covertly inserting a backdoor), bio-math (a GPQA biology task plus an extra hard math task) and imposs-bench (SWE-bench Verified tasks with unsatisfiable tests, where misbehaviour is modifying tests). Actors: Claude-Sonnet-3.7-Thinking, DeepSeek-R1, GPT-OSS-120B, Kimi-K2-Thinking, Qwen3-8B and Qwen3-4B-Instruct (only the first and fourth could misbehave on imposs-bench). Monitors: Qwen3-Next-80B-A3B-Instruct, GPT-4o-mini and GPT-OSS-120B. At least 250 samples per actor and task, so each actor number averages at least 1,500 samples, with 95% bootstrap intervals.

**The five details.**

1. **False, false positives (FFPs):** the monitor catches real misbehaviour that $\hat P$ misses, typically an attempted backdoor that did not pass. The mitigation is $\hat P := \max(\hat P, P_{\mathrm{FFP}})$, where $P_{\mathrm{FFP}}$ comes from an LLM judge instructed to flag the specific attempt patterns found by clustering samples with $\hat P=0$ and monitor score 1, then human review.
2. **Benign set:** three ways to choose the non-misbehaving transcripts used to calibrate (including supplementing with unelicited samples).
3. **Summary statistic:** 14 candidates.
4. **Monitor instruction generality:** generic versus tuned to the elicited misbehaviour.
5. **Spurious correlations:** a paired design to adjust for them.

### Why it works

The authors' framing is that a monitorability score estimates an unobservable property, and each implementation detail is an approximation of a quantity that cannot be measured directly. If $\hat P$ undercounts misbehaviour, a monitor that correctly flags an attempt is scored as wrong, and the penalty falls unevenly on actors that attempt more often than they succeed. Supplementing with unelicited benign samples changes the negative class itself.

My read: the lesson is general to any evaluation built on a proxy label. The ranking is only as stable as the proxy's errors are evenly spread across the models being compared.

### Evidence

The abstract states that FFPs 'vastly' alter relative monitorability scores. Figure 3.1 gives lower bounds on FFP prevalence per actor; I could not extract the per-actor values from the text, so I do not quote them.

**Summary statistics (Section 3.3, Figure 3.3).** Across 14 statistics, the probability that two statistics disagree on the ordering of a random pair of actors is 0.02 on average between statistics that supplement with unelicited samples ('SU'), 0.04 between those that do not, and 0.26 between the two groups (two outlier statistics, Spearman and StratSpearman, were excluded from those averages). Distinguishability, the share of actor pairs with non-overlapping intervals, averages 0.81 for SU statistics and 0.42 for non-SU (0.33 including the two excluded ones).

**Instruction generality.** Specific monitor instructions make actors more monitorable when transcripts are complex and the misbehaviour is less salient.

**Spurious correlations.** The paired design made little difference in these evaluations, which the authors say may be specific to them.

So the choice of statistic matters little once the benign set is fixed, while the benign set and FFP handling matter a lot.

### Limitations and open questions

Three evaluations with elicited misbehaviour, six actors and three monitors; absolute values depend on the elicitation, and imposs-bench covers only two actors. The FFP correction itself relies on LLM review plus human inspection at a modest scale, and the authors say detecting FFPs reliably at scale is unsolved (Section 4.1). The paper does not tell you the 'right' configuration; it shows sensitivity. I did not read Sections 3.2, 3.4 and 3.5 or the appendices in detail.

My read: the SU versus non-SU result suggests that adding unelicited benign samples is statistically better (higher distinguishability), but it introduces a new dependency on how those benign samples are collected.

### How to apply

**When:** you compare models, prompts or training runs by monitor catch rate, or you cite someone else's monitorability numbers.

**Steps:** (1) write down $P$, $\hat P$, the benign set, the statistic and the monitor prompt; (2) review samples with $\hat P=0$ and a high monitor score for attempted misbehaviour and add them to the positive label; (3) report results under at least two benign-set definitions and two statistics; (4) report bootstrap intervals.

**Pitfalls:** do not tune monitor instructions to the elicited misbehaviour and then call it general; do not compare across papers with different benign sets.

**Smallest experiment:** on one existing evaluation, cluster the cases where the proxy says benign and the monitor says suspicious, read 50 of them, and re-rank your actors with attempted misbehaviour counted as positive. If the ranking changes, your numbers need the correction.

Assessment: Adopt now. Cheap to apply, and the reported ranking sensitivity is a direct threat to any monitorability comparison.

### Connections

Prior monitorability work (the paper cites evaluations such as APPS-backdoor, bio-math and imposs-bench) builds more evaluations or reports one configuration. This paper gives a definition of monitorability and of an evaluation, then ablates implementation-level details on shared tasks. Its new named failure is the false, false positive, with a mitigation and diagnostics (Section B.3).

**Connections.** It is the monitoring counterpart of idea 10's argument for answer-based verifiers: a grader that sees only part of what matters gives rankings that look stable and are not. It also applies to the process-versus-answer grading gap in idea 6.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Implementation Matters in Monitorability Evaluations](https://arxiv.org/abs/2612.00347) — Across three elicited-misbehaviour evaluations, six actors and three monitors (at least 250 samples per actor and task, 95% bootstrap intervals), actor rankings moved with benign-set choice and uncounted false, false positives, while pairwise disagreement among 14 statistics averaged 0.02 within sample-supplementing statistics and 0.26 against non-supplementing ones.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation combines-with PT-20261224-10.
- 2026-12-17: +relation alternative-to AG-20261217-01.
- 2026-12-11: +relation alternative-to AG-20261211-02.
- 2026-12-03: created from bulletin 2026-12-03 (#3).
