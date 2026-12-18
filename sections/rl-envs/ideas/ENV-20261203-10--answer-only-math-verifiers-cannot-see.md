---
id: ENV-20261203-10
title: Answer-only math verifiers cannot see requirement changes that flip the correct grade
tldr: With reference and candidate answers byte-identical and only a grade-relevant question condition flipped, four learned judges get 0 of 84 pairs right; Math-Verify accepts a hex answer off by 48.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: finding
tags: [verifier, grader-audit, benchmark-quality, false-negatives, rlvr, reasoning-training]
aliases: [flip-pair verifier audit, paired question-condition benchmark, answer-only bound, base-aware numeral comparison]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 5, surprise: 4}
power: 75
evidence: C
first_seen: '2026-12-03'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.00605', title: 'When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers', role: origin}
related:
- {id: ENV-20261123-07, rel: alternative-to}
- {id: ENV-20261203-06, rel: alternative-to}
- {id: ENV-20261207-09, rel: alternative-to}
- {id: ENV-20261211-01, rel: combines-with}
- {id: ENV-20261218-01, rel: alternative-to}
superseded_by: null
---

## Summary

Verifiers decide the reward in RL with verifiable rewards and the score in math benchmarks, yet many compare only a reference answer with a candidate answer, sometimes with the question attached. The paper builds 42 blocks, each holding one reference and one candidate byte-identical across two question conditions and two wordings that change what counts as correct, giving 84 flip pairs and 84 paraphrase pairs. Because an answer-only judge returns the same grade in both prompts of a flip pair, exactly one of the two must be wrong; 112 extra prompts add, for 56 wordings, the unchanged reference and a genuinely wrong candidate so a wording-only rule cannot pass the check. All four learned judges score 0 of 84 flip pairs when the question is removed, and Qwen3-4B-Instruct-2507 graded 114 of 168 items correctly, accepting 83 of 84 valid and 53 of 84 invalid candidates at its default threshold. On 853 deduplicated VerifyBench math responses from 22 models, Math-Verify 0.9.0 accepted a base-4 to base-16 response giving 154C0 against reference 154F0 (values 87,232 and 87,280). Random hex changes produced 4.7% false acceptance (95% Wilson interval 2.8 to 7.7%), and a narrow radix adapter built after inspecting those errors corrected four false rejections and one false acceptance. Use the flip-pair probe when your verifier judges math with side conditions such as domain, required form or base; the caveats are hand-built English templates over small integers, single-turn quantised judges, and an exploratory error review.

## Detail

### Problem

Verifiers decide the reward in RL with verifiable rewards and the score in math benchmarks. A reward that accepts a wrong answer teaches the policy to produce it, and one that rejects a right answer penalises correct behaviour. Many pipelines compare a reference with a candidate and sometimes the question. This paper shows how a verifier can look accurate on aggregate while being blind to the condition that determines correctness, and gives a quick way to test your own.

### Mechanism

A **verifier** or **judge** decides whether a candidate answer matches a reference for a given question. A **learned judge** is an LLM prompted to answer Yes or No; its **Yes-minus-No score** is the difference of next-token logits for the two words, which can be thresholded. **Math-Verify** is an open-source algebraic answer comparer that parses both answers into mathematical objects. A **radix** is the numeral base, for example 10 or 16. **VerifyBench** is a public set of model responses with human correctness labels.

**Paired benchmark.** 42 blocks, each with one reference and one candidate and two question conditions that change the correct grade (for example, 'equality is required on all real numbers' versus 'the signed expression is valid on a half-line', or 'any representative modulo $m$ is allowed' versus 'the least nonnegative representative is required'). Each condition has two wordings. Reference and candidate are byte-identical across the four prompts of a block, giving 84 flip pairs (hold the wording fixed, change the condition) and 84 paraphrase pairs. Seven task families each use six parameter settings.

**Answer-only bound.** A deterministic judge that sees only reference and candidate gives the same grade in both prompts of a flip pair, so exactly one is wrong and no pair can be fully right. The judge must see the condition.

**Candidate controls.** To block a shortcut that only reads the wording, 112 extra prompts add, for 56 question wordings, the unchanged reference (acceptable) and a genuinely wrong candidate; a question-only rule cannot get a triplet right.

**Judges.** Qwen checkpoints (4-bit, run locally, voting by Yes versus No logits), with and without the question text, and the specialist xVerify-0.5B-I.

**Public audit.** 853 deduplicated VerifyBench math responses from 22 respondent models on 408 questions, graded with Math-Verify 0.9.0 and compared with the human labels; then a base-aware numeral comparison.

### Why it works

The failure follows from the inputs: if two prompts differ only in a condition that the judge does not read, their grades must coincide. For learned judges the issue is both reading the change and acting on it at a decision threshold. The paper separates three abilities: detecting the change, acting on it at a threshold, and interpreting the mathematical object, which an aggregate accuracy score blurs.

For the numeral case, Math-Verify parses the two hexadecimal strings as products equivalent to $154\times f\times 0$ and $154\times c\times 0$, so they compare as equal although their values in base 16 differ.

### Evidence

**Learned judges (Table 2).** All four learned judges score 0 of 84 flip pairs when the question is removed. A rule that always accepts when the condition is permissive and rejects when restrictive scores 84 of 84 flips but 0 of 56 candidate triplets. Qwen3-4B-Instruct-2507 gave the valid candidate a higher Yes-minus-No score in 77 of 84 pairs, but at its default threshold graded both sides correctly in only 30; a threshold chosen on the other six families raised this to 34. It graded 114 of 168 items correctly, accepting 83 of 84 valid and 53 of 84 invalid candidates. Qwen2.5-0.5B accepted only one of 84 valid pivot answers.

**Public audit.** The archived Qwen2.5-Math-7B-Instruct response converting a base-4 numeral to base 16 gave 154C0 against reference 154F0 (values 87,232 and 87,280, difference 48); the pinned pipeline accepted it. In the targeted numeral tests (405 cases sharing one mechanism), 270 were equivalent controls with a leading zero and a case change: Math-Verify accepted 216 of them and a radix comparator accepted all 270. For random hex changes, false acceptance was 4.7% (95% Wilson interval 2.8 to 7.7%). A narrow radix adapter applied to 41 of 853 completions, correcting four false rejections and one false acceptance, but it was built after inspecting those errors. On 291 unseen responses both pipelines agreed with 246 publisher labels. In a review of 32 disagreements, 22 had a primary extraction issue.

### Limitations and open questions

Paired items are English templates with small integers and explicit rules, so the authors say seven hand-built families cannot support model rankings. The radix repair was developed after inspecting base-split errors and the held-out split has few relevant questions, so the gain is descriptive. Judges are quantised models on CPU with a single-turn binary protocol, so scores depend on prompt, threshold and quantisation; the specialist xVerify was built for single-answer questions, while several families admit multiple valid answers. The disagreement review is exploratory, AI-assisted, and not independently adjudicated. The author team's AI-use disclosure notes AI tools helped write code and the manuscript.

My read: this is a small study, but its core arithmetic argument is sound and independent of the models tested.

### How to apply

**When:** you use an LLM or algebraic verifier as an RL reward or benchmark scorer for math with side conditions (domain, form, base, multiple valid answers).

**Steps:** (1) write a few dozen pairs where a condition flips the grade with reference and candidate fixed; (2) run your verifier with and without the question text; (3) add control candidates (the reference itself, and a wrong answer); (4) report flip-pair accuracy alongside aggregate accuracy; (5) for numerals, compare values in the requested base.

**Pitfalls:** a threshold tuned on aggregate data may not carry across condition types; do not infer ranking from a handful of families.

**Smallest experiment:** create 20 flip pairs and 20 control triplets for the question types in your reward set, and measure how many triplets your verifier gets entirely right. A low number says your reward is partly reading the wording.

Assessment: Try in an experiment. Cheap probes that expose a real blind spot in reward verifiers, though the benchmark is template-based and the evidence level is modest.

### Connections

Verifier benchmarks (VerifyBench by Yan et al., and xVerify) typically score agreement with human labels over questions with a single reference. The new element is the pair design: reference and candidate stay byte-identical while the grade-relevant condition changes, with a short argument that answer-only judges cannot succeed, plus candidate controls and a public-data repair with exact reproducibility artefacts.

**Connections.** Idea 6 shows the same pattern for web agents: grading only the answer misses what the process reveals. Idea 3 reports that evaluation details change monitor rankings. Idea 8 produces labels from verified-correct executions, which makes verifier blindness a direct risk for it. It is an alternative to reporting a single aggregate verifier accuracy.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers](https://arxiv.org/abs/2612.00605) — Holding reference and candidate answers byte-identical while a grade-relevant question condition changes, all four learned judges scored 0 of 84 flip pairs with the question removed, and Math-Verify 0.9.0 accepted 154C0 against 154F0 (difference 48, 4.7% false acceptance on random hex changes).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation alternative-to ENV-20261218-01.
- 2026-12-11: +relation combines-with ENV-20261211-01.
- 2026-12-07: +relation alternative-to ENV-20261207-09.
- 2026-12-03: created from bulletin 2026-12-03 (#10).
