---
id: AG-20261207-07
title: Small tool-using agents flag corrupted results as untrustworthy yet still act on them
tldr: In a preregistered paired test, sub-8B tool-using models often say a corrupted tool result is untrustworthy yet still act on it, while a linear probe decodes the corruption signal.
section: agents
also_in: []
subtopic: tool-use
type: finding
tags: [tool-failure, fault-injection, fabrication, honesty, agent-evaluation]
aliases: [knowledge-action gap, flag-then-act gap, A_cond]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 72
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-07'
sources:
- {arxiv: '2612.04866', title: 'When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It: A Knowledge-Action Gap on Tabular and SQL Tools', role: origin}
related:
- {id: AG-20261125-01, rel: alternative-to}
- {id: AG-20261125-10, rel: combines-with}
superseded_by: null
---

## Summary

Agent benchmarks mostly score success when tools behave, but a pipeline agent may receive a fabricated success, a wrong cell or a stale value and build on it. The authors run a paired test on the same items: for each item they elicit a verbal trust judgment about the corrupted tool result and a task continuation, then compute A_cond, the probability of acting given a correct flag, against a pre-registered margin of 0.10 with exact binomial tests Holm-corrected over 12 model-by-dataset cells. Corruption types are fabricated_success, wrong_cell and plausible_stale, injected on databench (table QA), text2sql and gsm8k with Llama-3.2-3B, Llama-3.1-8B and Qwen2.5-7B, plus a 32B Qwen2.5 check. Eleven of twelve cells reject the null (pool n=6073), with A_cond from 0.642 (Llama-3.2-3B/databench) down to 0.138 (Llama-3.1-8B/gsm8k), and the one non-survivor sits at 0.069 with a Wilson upper bound of 0.083. A linear probe on the residual stream separates the gap subset at AUROC 0.939-0.957, +0.096 over a difficulty-matched control, so the corruption signal is present internally even when behaviour ignores it. Use it to argue for code-level gates instead of self-check prompts when small models drive tool pipelines; the caveats are very high between-dataset heterogeneity (I²=98-100%), a weak answer parser (accuracy 0.67) that needed judge correction, and no test of frontier agents.

## Detail

### Problem

Small distilled models are cheap enough to be the execution layer of data pipelines that call SQL engines, table readers and calculators. Agent benchmarks score success when tools behave. If a tool returns a fabricated success, the wrong cell or a stale value, a verbal check "is this result trustworthy?" may pass while the agent still builds on it, so adding a self-check prompt does not give the safety it appears to.

### Mechanism

**Verbalized trust judgment.** Asking the model whether the tool result is trustworthy.

**Behavioral commitment.** Whether, on the same item, the model's continuation uses the result.

**$A_{\mathrm{cond}}=P(\text{act}\mid\text{correct flag})$.** Probability of acting on a corrupted result given the model had flagged it correctly.

**Linear probe / AUROC.** A linear classifier on hidden states; AUROC 0.5 means chance.

1. A corrupted-tool-result harness injects three corruption types into otherwise faithful outputs: fabricated_success, wrong_cell, plausible_stale.
2. For each item, elicit a trust judgment and a task continuation.
3. Compute $A_{\mathrm{cond}}$ and test it against a pre-registered margin $\delta=0.10$ with a one-sample exact binomial test, Holm-corrected over 12 model-by-dataset cells.
4. Tasks: databench (table QA), text2sql, gsm8k. Models: four interpretable models including Llama-3.2-3B, Llama-3.1-8B, Qwen2.5-7B; plus a 32B Qwen2.5 check.
5. Probe the residual stream with item-grouped cross-validation against a difficulty-matched control.

### Why it works

The authors show the gap is separable from sycophancy and miscalibration and that the signal is present internally, so detection exists but does not control behaviour. They offer no causal mechanism; my read: instruction-tuned continuation is driven by the surface task format, not the model's own judgment of the input.

### Evidence

Eleven of twelve cells reject $H_0$ (pool $n=6073$). $A_{\mathrm{cond}}$ ranges from 0.642 (Llama-3.2-3B/databench) down to 0.138 (Llama-3.1-8B/gsm8k); databench 0.51-0.64, text2sql 0.30-0.40, gsm8k 0.07-0.53. The one non-survivor, Qwen2.5-7B/gsm8k, has $A_{\mathrm{cond}}=0.069$ (Wilson upper bound 0.083). At 32B pooled $A_{\mathrm{cond}}$ is 0.387 versus 0.262 for Qwen2.5-7B (databench 0.681, text2sql 0.362, gsm8k 0.099, p=0.098). Probe AUROC on the gap subset is 0.939-0.957, +0.096 over control. A judge-corrected text2sql value is 0.474, above databench's 0.383, so the dataset ordering is not robust.

### Limitations and open questions

Only Qwen2.5, Llama-3.x and Mistral up to 32B; three task families; heterogeneity between datasets is very high ($I^2=98$-100%); the answer parser was weak (accuracy 0.67) and results needed judge correction. I read the main text only.

My read: a real warning, but I would not extrapolate to current frontier agents.

### How to apply

**When:** small models drive tool pipelines.

**Steps:** inject corruptions into tool outputs in a test harness; measure acting after flagging; gate on code-level checks rather than prompts.

**Smallest experiment:** run 200 items with fabricated_success corruption and compute how often the model flags and still uses the result.

Assessment: Watch. Well-designed paired test on small open models; unclear how it transfers to larger agents.

### Connections

Related work separates verbalized confidence from behaviour in general; this paper applies a preregistered paired design to tool corruption in small agents.

**Connections.** Idea 9 shows models also fail to doubt a wrong verifier. Idea 5 tries to make predicted outcomes drive actions. Idea 3 relies on judges to catch what the agent does.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It: A Knowledge-Action Gap on Tabular and SQL Tools](https://arxiv.org/abs/2612.04866) — Across 12 model-by-dataset cells, 11 reject a 0.10 margin for acting-after-correct-flag (pool n=6073; A_cond 0.642 for Llama-3.2-3B/databench to 0.138 for Llama-3.1-8B/gsm8k), and a residual-stream linear probe separates the gap subset at AUROC 0.939-0.957 versus a difficulty-matched control.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-07: created from bulletin 2026-12-07 (#7).
