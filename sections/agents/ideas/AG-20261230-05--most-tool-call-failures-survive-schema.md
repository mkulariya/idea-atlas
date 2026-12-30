---
id: AG-20261230-05
title: Most tool-call failures that survive schema enforcement are wrong argument values
tldr: Once grammar-constrained decoding guarantees schema-valid tool calls, most remaining failures are type-correct arguments with the wrong value, and accepted fixes like activation steering can repair format without fixing values.
section: agents
also_in: []
subtopic: tool-use
type: finding
tags: [tool-failure, agent-evaluation, benchmark-quality, grader-audit, constrained-decoding]
aliases: ['Right Format, Wrong Value', schema validity versus value correctness, per-parameter argument grading, value-only errors]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 5, generality: 4, actionability: 5, surprise: 4}
power: 86
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.41743', title: 'Right Format, Wrong Value: Diagnosing Argument Failures in LLM Tool Use', role: origin}
related:
- {id: ENV-20261204-08, rel: alternative-to}
superseded_by: null
---

## Summary

Agent teams track one number for tool use, the share of correct calls, and reach first for constrained decoding, so they cannot tell format errors from value errors. The authors hold tool choice fixed, compare unconstrained with grammar-constrained decoding, and extend BFCL's first-violation checker to grade every argument independently on 1,598 single-call queries across eight instruction-tuned models from five families (25 models in total). Structure is easy: constrained decoding removes 96.84% of structural failures on GTA, and schema validity on BFCL rises to 99.84% while pooled AST acceptance rises only 2.56 points, with the gain coming from two models and losses for the other six. Among schema-valid rejected calls, 72.21% contain only value errors and 82.66% contain at least one type-correct argument matching no accepted reference, and this holds for every model; on scalar-only arguments, all pass the type check yet 8.55% fail the value check. In a Llama-3.1-8B-Instruct case study, probes before a value is generated predict errors but transfer poorly across argument structures, and steering gains come from type repairs with no net improvement in value-only failures. Use it to split your tool-call metric into selection, schema validity and per-parameter value correctness before trusting any fix. Caveats: single-call settings with the correct tool given, reference-based value grading that counts acceptable alternatives as errors, open-weight models and one 8B model for probing and steering.

## Detail

### Problem

Agent teams usually track one number for tool use: the share of calls that are correct. When it is low, the first fix is often structured output or constrained decoding, which guarantees the call matches the tool's JSON schema. This paper shows that the fix and the metric hide the real bottleneck. A weather call with a correctly typed but wrong city executes successfully and still fails the user. If you cannot separate "wrong format" from "wrong value", you cannot tell whether an intervention made the agent better at understanding requests or just better at formatting, and you will over-invest in format guarantees.

### Mechanism

**Schema validity.** The call uses the right keys, types and structure for the tool's schema.

**Semantic value correctness.** The values satisfy the user's intent (right city, right date, right ID).

**Grammar-constrained decoding (G).** Restricting generation at each step to tokens the schema's grammar allows, so outputs are always schema-valid. "U" denotes unconstrained decoding.

**BFCL AST check.** The Berkeley Function Calling Leaderboard evaluator, which parses the call and compares each argument against accepted reference values.

**Probing / activation steering.** Probing trains a small classifier on hidden states to predict a property; steering adds a direction to hidden states at inference to change behavior.

The study is a controlled diagnosis in four steps.

1. **Isolate structure (RQ1).** Hold tool selection fixed, then compare unconstrained and grammar-constrained decoding, so any accuracy change comes from structure alone. 25 models are evaluated in total.
2. **Attribute residual errors (RQ2).** On BFCL, give each model only the reference function's documentation (removing tool choice) for 1,598 single-call queries from three categories, across eight instruction-tuned models from five families (12,784 calls per condition). The authors extend BFCL's checker, which stops at the first violation, to grade **every parameter independently**. Each schema-valid but rejected call is classified as value-only, value-plus-other (omitted or extra parameters) or non-value. To rule out hidden nested errors, they repeat the analysis on scalar arguments only.
3. **Probe (RQ3).** In Llama-3.1-8B-Instruct, train probes on the hidden state just before a value is generated to predict whether that value will be wrong, and test transfer across argument types.
4. **Steer (RQ4).** Push activations toward the "correct argument" direction and attribute any accuracy change to type repairs versus value repairs.

### Why it works

The method works because it removes confounds that aggregate metrics bundle together: tool choice, format and value. My read on why values dominate: schema compliance is a local, syntactic property that grammars enforce for free, while choosing the right value requires grounding the request (resolving references, units, implicit defaults, picking among acceptable alternatives). Constrained decoding can even hurt values, because forcing tokens into the grammar can push the model off its preferred continuation. The steering result shows the same trap at the representation level: a direction correlated with "correct call" mostly encodes format features, so pushing along it fixes types, not meaning.

### Evidence

The authors report:

- **Structure is easy.** On GTA, constrained decoding removes 96.84% of structural failures and raises mean argument accuracy by 5.08 points with tool selection unchanged. Yet pooled conditional argument accuracy under G is only 28.65%, so 71.35% of correct-tool predictions still have argument failures (exact-match grading).
- **Format fixes do not raise acceptance much.** On BFCL, schema validity rises to 99.84% under G, but pooled AST acceptance rises by only 2.56 points. The gain comes from OLMo 2 7B and Ministral 3 8B; for the other six models, schema enforcement introduces more errors than it corrects.
- **Values dominate the residue.** Among schema-valid, rejected, diagnosable calls, 72.21% contain only value errors and 82.66% contain at least one type-correct argument whose value matches no accepted reference. Value-only errors are the majority for every model.
- **Not a nesting artifact.** All scalar arguments pass the type check under G, yet 8.55% fail the value check.
- **Probes and steering.** Pre-value probes predict errors but transfer poorly across argument structures; steering-induced accuracy gains can come from type repairs without net improvement in value-only failures (Llama-3.1-8B-Instruct case study).

### Limitations and open questions

Single-call settings with the correct tool given; multi-step agent trajectories, where wrong values compound, are not studied. Value errors are judged against reference answers, so acceptable alternatives missing from the references count as errors (BFCL accepts listed alternatives; GTA uses exact match). The probing and steering analysis covers one 8B model. Models are open-weight and mostly small, so frontier API models may behave differently.

My read: the claim that constrained decoding hurts six of eight models deserves a check in your stack. It may depend on the grammar engine and prompt format. The main finding (values dominate residual errors) is robust across every model tested.

### How to apply

Use this when you debug or evaluate an agent's tool calls.

1. Split your tool-call metric into three: tool selection, schema validity, per-parameter value correctness. Grade each parameter separately instead of stopping at the first mismatch.
2. Before adopting constrained decoding, A/B it on value accuracy, not just validity; it can lower value accuracy.
3. Target value errors directly: add value-focused training data (hard negatives with right type and wrong value), require the model to quote the source span for each argument, or add a cheap value-check step (re-read the request and confirm each argument).
4. When an intervention raises accuracy, attribute the gain to type versus value fixes before claiming progress.

**Smallest experiment:** take 200 logged tool calls from your agent, grade every argument against intent, and compute the value-only error share. If it is above 50%, as in every model here, shift effort from format guarantees to grounding.

Assessment: Adopt now. Per-parameter grading costs little and shows whether your tool-use fixes improve understanding or only formatting.

### Connections

Prior benchmarks (BFCL, GTA and others) report call-level accuracy, and several papers name argument construction as a remaining failure source. The new contribution is the controlled separation (tool fixed, structure enforced, per-parameter grading) and the demonstration that apparent repairs (constrained decoding, steering) can raise accuracy without fixing values. It is a measurement contribution, not a method.

**Connections:** Same lesson as idea 7 (WebVariants) and idea 1: an aggregate success number hides *which* capability fails. Combined with idea 4 (FAPO), it suggests a training design: treat schema validity as the hard feasibility gate and value correctness as the graded objective, so RL cannot earn credit for format alone. It also argues against relying on constrained decoding as the main tool-use fix, a common default in structured-output libraries.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Right Format, Wrong Value: Diagnosing Argument Failures in LLM Tool Use](https://arxiv.org/abs/2612.41743) — Across 25 models, constrained decoding removes 96.84% of structural failures on GTA and lifts BFCL schema validity to 99.84% for only +2.56 AST acceptance points, while 72.21% of schema-valid rejected calls contain only value errors and 82.66% contain a type-correct argument with no accepted reference value.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#5).
