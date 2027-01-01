---
id: ENV-20270101-06
title: Wrong answers that pass verification alone make more samples lower cascade accuracy
tldr: In a fast-to-slow verifier cascade, raising sample count can lower accuracy because wrong passers block the fallback; splitting blockage from dilution and a first-hit label audit locate the gate fix.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: finding
tags: [verifier, best-of-n, test-time-compute, test-time-action-selection, model-routing, grader-audit, agent-evaluation, statistical-power]
aliases: [FH-Audit, First-Hit Maclaurin Audit, false-stop blockage, selection dilution, fixed-gate reranker ceiling, blockage-dilution decomposition]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 5}
power: 83
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.48338', title: 'Better Pass@k, Worse Decisions: Identifiability and Auditing of Verifier-Guided Selection', role: origin}
related:
- {id: ENV-20261225-01, rel: variant-of}
superseded_by: null
---

## Summary

In a fast-to-slow cascade a cheap model draws k samples, a verifier accepts one or escalates to a slower model, and people compare such setups by pass@k, which credits a batch whenever any correct candidate appears. On LiveCodeBench task 3469, going from k=1 to k=32 raises gold pass@k from 4.0% to 79.2% while cascade accuracy falls from 88.0% to 25.1%, and even an oracle reranker reaches only 79.3%. The authors split the k-sample error into blockage, where wrong candidates pass and no correct one does so the cascade stops early, and dilution, where wrong passers out-rank a correct one; only dilution is fixable by a better reranker, exact (visible pass, gold pass@k) curves leave deployed accuracy only partially identified, and they derive the exact accuracy ceiling of any fixed-gate reranker. A First-Hit Maclaurin Audit shuffles the accepted candidates and reveals gold labels until the first correct one, certifying the sign of best-reranker-minus-single-draw in finite samples, cutting expected gold labels by 71-96% and issuing 248 of 336 certified signs with zero errors. When blockage dominates, the fix is at the gate: requiring a parsed final answer alongside a PRM threshold of 0.90 cut blockage E_32 from 11.25 to 1.15 points and raised 32-draw accuracy by 21.5-23.0 points at no extra model calls. Use it when you run best-of-k with a verifier or an escalation fallback, or plan to train a reranker; the theory covers fixed-gate first-accept cascades on code and math with automatic gold labels.

## Detail

### Problem

**Verifier-guided selection** is a standard way to spend test-time compute: draw $k$ candidates, check them with public unit tests, a **process reward model (PRM)** (a model that scores a solution's steps) or a judge, return a passing one, and if none passes, escalate to a slower, stronger fallback model. People compare setups by **pass@k** curves. That number credits a batch whenever any correct candidate appears; deployment needs a correct candidate to *pass the verifier and win selection*, and needs wrong candidates not to stop the cascade early.

On LiveCodeBench task 3469, going from $k = 1$ to $k = 32$ raises gold pass@k from 4.0% to 79.2%, while cascade accuracy falls from 88.0% to 25.1%, and even an oracle reranker reaches only 79.3%, below the 88.0% of a single draw. Teams tuning $k$ or training rerankers off pass@k curves can be optimizing the wrong quantity.

### Mechanism

**Fast-to-slow cascade:** cheap model samples first; a verifier decides whether to stop or escalate to an expensive model.

**Selection dilution** (paper's term): wrong passers out-rank a correct passer in the same batch. A better reranker can fix this.

**False-stop blockage:** wrong passers pass while no correct candidate does, so the cascade stops early and never reaches a fallback that would have been right. No reranker that keeps the same exit gate can fix this. The paper calls rerankers with a fixed accept rule **fixed-gate rerankers**.

**E-values:** test statistics that allow valid stopping and evidence accumulation at any time; the audit uses them for finite-sample guarantees.

Three pieces, from diagnosis to audit.

1. **Separate visible and hidden rates.** Let $W_k$ be the visible pass rate (at least one candidate passes the verifier) and $P_k$ the gold pass@k. The authors prove that exact $(W_k, P_k)$ curves leave deployed accuracy only partially identified: two policies can swap order in both directions, and on LiveCodeBench at $k = 100$ all 30 within-mode policy pairs are unorderable from aggregate curves. What is missing is the per-task overlap between "passes the verifier" and "is correct".

2. **Decompose error at $k$** into blockage $E_k$ (gate-only, unfixable by reranking) and dilution $D_k$ (rerankable), and derive the exact accuracy ceiling $A_{\text{best}}(k)$ of any fixed-gate reranker.

3. **First-Hit Maclaurin Audit (FH-Audit).** Querying one gold label per task cannot decide whether any reranker could beat $k = 1$ (the paper shows minimax sign error at least 1/2). Instead, per audited task: shuffle the accepted candidates and reveal gold labels one by one until the first correct one. Because the verifier flags fix the hypergeometric distribution of correct passers, the first-hit position gives an unbiased estimate of the ceiling, and the first slot estimates single-draw accuracy for free. Combining these across tasks with Maclaurin e-values gives a finite-sample certificate of the sign of "best reranker at $k$ minus cascade at $k = 1$", valid under within-task noise and reusable across passes with cached labels. Expected cost is at most two accepted labels per task per pass when verifier precision is at least 1/2.

### Why it works

Pass@k is a coverage statistic; a cascade's accuracy depends on the *joint* event "correct and accepted" versus "wrong and accepted alone". As $k$ grows, the chance that at least one wrong candidate slips through grows too, and in a first-accept cascade a lone wrong passer ends the episode. Coverage gains can therefore be outweighed by blockage. Once you measure blockage separately, the remedy is obvious: change what the gate accepts, not the reranker. The first-hit trick works because you only need to know whether *some* accepted candidate is correct, which typically takes one or two labels, not a full grading of all 32.

### Evidence

**Setup.** LiveCodeBench (713 tasks, $N = 100$ candidates, 36 Qwen3-8B/14B fast-to-slow pairs), MATH-500 ($N = 64$, PRM verifier, Gemma-4 fallback), EvalPlus (HumanEval+ and MBPP+ with Ministral-3 and Qwen3). Utility $U = 100\,\mathrm{Acc} - \lambda\,\mathrm{cost}$ with $\lambda = 1.5$ per 1,000 completion tokens.

**Unfixable regimes.** On LiveCodeBench, going from 1 to 32 fast draws degrades log-probability reranking on all 36 pairs; on 27 of 36, even the fixed-gate oracle falls below a single draw at zero token cost (Figure 4). On EvalPlus, replacing curated tests with LLM-generated tests degrades scaling on all six suites.

**The gate matters.** On MATH-500, at PRM ≥ 0.90 top-score reranking keeps a +2.19-point gain (ceiling +4.14); tightening to 0.95 turns reranking to −3.17 and the ceiling to −1.41, because the stricter threshold discards correct passers faster than wrong ones.

**A zero-call gate repair.** 3,279 of 3,695 wrong passers at PRM ≥ 0.90 had no parsed final answer. Requiring a parsed answer alongside the PRM threshold cuts blockage $E_{32}$ from 11.25 to 1.15 points and dilution $D_{32}$ from 12.04 to 0.60, raising 32-draw accuracy by 21.5–23.0 points at 0.90 and 14.7–15.6 at 0.95, with almost no effect at 0.99 (+0.37).

**Audit efficiency.** FH-Audit cuts expected gold labels by 71–96%, rules out every fixed-gate reranker on 22/42 zero-price and 38/42 priced configurations, and issues 248 of 336 certified signs with zero errors. At $\lambda = 1.5$, 50 tasks (258 labels) give 81.0% power versus 20.0% for the comparison test. Selecting among existing priced policies with 80-label calibration improves held-out utility by +5.7 to +81.2 points.

### Limitations and open questions

The theory covers fixed-gate cascades with first-accept semantics; rerankers that also change the gate, or systems that aggregate rather than select, are outside the ceiling. Experiments are on code and math with automatic gold labels. The MATH-500 parsing repair is specific to that PRM setup, though the lesson (inspect wrong passers) transfers.

My read: the paper is dense and heavily theoretical, and many numbers live in appendix tables I did not read. The practical takeaways, measure blockage and repair the gate before building a reranker, are robust even if you skip the e-value machinery.

### How to apply

**When:** you run best-of-k with a verifier, especially with an escalation fallback, or plan to train a reranker or PRM for selection.

**Steps.**
1. On a labeled slice, log per sample: verifier pass, gold correct, final-answer parsed.
2. Compute blockage (tasks where only wrong candidates pass) and dilution (correct passer out-ranked) at your $k$.
3. If blockage dominates, change the gate first: require a parsed answer, add a second cheap check, or escalate when passers disagree.
4. Before training a reranker, run the first-hit audit: shuffle accepted candidates, label until the first correct one, and compare with the first slot.

**Smallest experiment:** take 100 labeled tasks at $k = 1$ and $k = 16$, plot cascade accuracy (not pass@k) and inspect 20 wrong passers. An hour of analysis often finds a format-level gate fix like the paper's.

Assessment: Adopt now. Measuring blockage and inspecting wrong passers is cheap, and the paper shows it can be worth 15–23 points with zero extra model calls.

### Connections

Prior work studied resampling ceilings, verification traps and oracle gaps under imperfect verifiers; sample-efficient evaluators (active testing, prediction-powered inference, betting-based estimation) target fixed-policy estimands. The new parts are the blockage/dilution split with an exact ceiling for all fixed-gate rerankers, and an audit that certifies that ceiling's sign with first-hit labels.

**Connections.** It is the verifier-side twin of idea 3: aggregate scores hide per-task overlap, and targeted labels fix that. It warns anyone using self-verification as a reward (idea 5): a verifier that accepts wrong answers alone poisons both selection and training signal. For RL environment builders it says to log verifier-pass and gold-correct jointly per sample, not just pass rates.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [Better Pass@k, Worse Decisions: Identifiability and Auditing of Verifier-Guided Selection](https://arxiv.org/abs/2612.48338) — On LiveCodeBench raising k from 1 to 32 lifts gold pass@k from 4.0% to 79.2% while cascade accuracy falls from 88.0% to 25.1%, requiring a parsed answer alongside PRM>=0.90 cuts blockage E_32 from 11.25 to 1.15 points and raises 32-draw accuracy by 21.5-23.0 points, and the first-hit audit cuts expected gold labels 71-96% while certifying 248 of 336 signs with zero errors.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#6).
