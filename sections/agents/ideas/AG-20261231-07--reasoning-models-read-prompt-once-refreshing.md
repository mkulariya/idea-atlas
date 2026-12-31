---
id: AG-20261231-07
title: Reasoning models read the prompt once; refreshing mentioned rows repairs most misreads
tldr: Accuracy on multi-hop lookups falls with the number of candidate facts, not input length, because prefill keys are frozen; re-encoding only the rows the trace mentions repairs 86.6% of misreads.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [kv-cache, memory-systems, context-folding, long-horizon-agents]
aliases: [sparse K+V refresh, trace-conditioned re-encoding, sparse trace-conditioned KV refresh, candidate-count dilution, 'Think Long, Read Once']
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 4}
power: 75
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.46915', title: 'Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input', role: origin}
related:
- {id: AG-20261218-08, rel: combines-with}
superseded_by: null
---

## Summary

Agents stuff large tables, tool outputs and retrieved documents into context and rely on a reasoning model to work through them, but on multi-hop questions the facts for later hops only become relevant mid-trace, after prefill has already frozen their keys. Expanding a fact table from 60 to 1,000-2,000 rows cuts multi-hop accuracy by 10.4-24.0 points, while equal-length controls that keep 60 unique facts with the target pinned at the same position recover 9.4-15.9 points, so the cost driver is candidate count rather than token length; in misreads, ordinary background rows take 56.0% of table attention while the target keeps 14.3%. The proposed repair takes the partial trace at the failing lookup token, re-encodes the table conditioned on it, overwrites only the rows whose entities the trace mentioned (mean 2.56 rows, 0.23% of the table), rotates keys back to their original positions and replays the reasoning prefix, without growing the cache. Full stateful refresh lifts four-model accuracy from 79.2% to 94.5% and cuts hop-2+ misreads from 6.91% to 1.08% on held-out tables, and the sparse all-layer K+V version repairs 86.6% of 97 frozen misreads (94.4% of what full refresh achieves), whereas in-place overwrite without prefix replay repairs 3.1%, early-layers-only 23.7% and masking to the top 1.5% of rows 16.5%. Until serving-stack support exists, treat candidate count as the cost driver, filter or rank before stuffing context, and re-issue the relevant subset as a fresh tool result once the bridge entity is known; a temperature change or more thinking tokens will not fix the lookup. The main caveats are that the causal surgery covers four dense 8B-32B models in two families, most suites use templated relation tables (on non-templated MuSiQue full refresh repairs 51.9% of hop failures), the repair is an external diagnostic wrapper with trigger lag and replay cost, and a sparse online variant broke 37 previously solved items.

## Detail

### Problem

Agents increasingly stuff large tool outputs, tables and retrieved documents into context and rely on a reasoning model to "think it through". On multi-hop questions, the facts needed for later hops only become relevant after earlier hops are resolved, mid-trace. This paper shows that accuracy falls with the *number of candidate facts* in the input, not its length, and that thinking longer cannot recover it. For agent builders this means: more retrieved context is not neutral, and a reasoning budget does not substitute for re-reading.

### Mechanism

In a transformer, the prompt is processed once at **prefill**, producing a **KV cache** (keys $k$ and values $v$ per token, per layer). During decoding, each new token's **query** $q$ attends over those frozen keys. **Multi-hop** questions chain lookups $A\to B\to C\to D$; only $A$ is known at prefill. **Softmax dilution** is the effect where many moderately relevant items each take a little attention mass, so the target's share falls. **Retrieval heads** are attention heads that copy facts from context. **RoPE** encodes position by rotating keys and queries.

The paper diagnoses, then intervenes.

1. **Controls.** Expand a fact table from 60 to 1,000-2,000 rows and compare with equal-length controls that keep 60 unique facts (padding or cycled rows) with the hop-2 target pinned at the same position.
2. **Attribution.** Measure attention mass inside retrieval heads on the target, the strongest rival and all ordinary background rows. A zero-parameter Gaussian scaling law models how cumulative background dilution grows with candidate count; a corollary shows that uniformly sharpening attention (a temperature change) cannot help once a distractor already leads.
3. **Sparse K+V refresh.** At the failing lookup token, take the partial reasoning trace, re-encode the table conditioned on it, overwrite only the rows whose entities were mentioned in the trace (mean 2.56 rows, 0.23% of the table), rotate keys back to their original positions, and replay the reasoning prefix so the query state updates. The cache does not grow.
4. **Ablations.** Keys only vs values only, early layers vs late layers, masking instead of rewriting, and random rows instead of mentioned rows.

### Why it works

At prefill the model encodes facts before knowing which bridge entities will matter, so their keys are not shaped for the later queries. Many ordinary rows together soak up attention: in misreads, background rows take 56.0% of table attention, nearly twice the worst single rival, leaving 14.3% on the target. Re-encoding the mentioned rows conditioned on the trace gives keys that match the current question. The authors decompose the logit gain into $q_{\mathrm{stat}}\cdot\Delta k$ (key shift alone, −4.15 nats), $\Delta q\cdot k_{\mathrm{stat}}$ (query shift alone, −4.33) and $\Delta q\cdot\Delta k$ (+10.35): each shift alone hurts, and only joint query-key co-alignment across layers helps. That is why updating one side or one half of the layers fails.

### Evidence

Four open reasoning models (Qwen3-8B, 14B, 32B and Magistral-24B), greedy decoding, 3,072-token budget; scaling across nine models (Table 1, Section 5, Table 2):

- Going from 60 to 1,000-2,000 facts cuts multi-hop accuracy by 10.4-24.0 points; equal-length, target-pinned controls recover 9.4-15.9 points of pooled accuracy.
- Full stateful refresh (every 128 tokens on Qwen3, at step boundaries on Magistral) lifts four-model accuracy from 79.2% to 94.5% and cuts hop-2+ misreads from 6.91% to 1.08% on held-out tables.
- Sparse all-layer K+V refresh of the mentioned rows repairs 86.6% of 97 frozen misreads (94.4% of what full refresh achieves); in-place overwrite without replaying the prefix repairs 3.1%.
- Keys or values alone fail; early-layers-only repairs 23.7%, late-only 11.3%. Masking to the top 1.5% of rows without rewriting repairs 16.5%. Reverting the mentioned rows destroys 67.4% of repairs, versus 0.75% for random rows.
- On non-templated MuSiQue, full refresh repairs 51.9% of hop failures, so stale caches are a major but not the only error source.

### Limitations and open questions

Causal surgery covers four dense 8B-32B models in two families; most suites use templated relation tables built from 2WikiMultiHopQA. The repair is an external diagnostic wrapper with trigger lag and replay cost; a native in-loop version does not exist yet. The sparse online variant (0.35% of rows) also broke 37 previously solved items.

My read: the diagnosis (candidate count, not length) is the transferable part for agent builders today. The refresh mechanism needs serving-stack work before it is practical, so it is most relevant to inference and architecture teams.

### How to apply

Now, without new infrastructure:

1. Treat the number of candidate items (rows, documents, tools) as the cost driver, not token count. Filter or rank before stuffing context.
2. For multi-hop agent steps, re-issue the relevant subset as a fresh tool result once the bridge entity is known ("re-read" by re-retrieval), which approximates refresh at the prompt level.
3. Do not expect a temperature change or more thinking tokens to fix lookup errors.

If you control the serving stack: prototype trace-conditioned re-encoding of the matched rows with prefix replay. **Smallest experiment:** on your own multi-hop task, compare 60-candidate and 1,000-candidate inputs at equal length; if accuracy drops, try the re-retrieval step.

Assessment: Watch. The diagnosis is solid and actionable for context design, but the refresh mechanism is not yet deployable.

### Connections

Prior work tied long-context decay to position and length ("lost in the middle") or to distractors, and proposed attention scaling, prompt re-reading or re-encoding conditioned on the trace (the paper adapts "Trace as State" as a baseline). New: equal-length controls that isolate candidate count; a proof that uniform sharpening fails once a distractor leads; and evidence that a tiny, cross-layer K+V update on mentioned rows is sufficient.

**Connections:** idea 6 shows agents ignoring fresh information that is in context; this paper gives one mechanism for why. Idea 3's memory-reuse failures are a higher-level relative: retrieved content is present but not used correctly.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](https://arxiv.org/abs/2612.46915) — Across four open reasoning models (Qwen3-8B/14B/32B, Magistral-24B), raising candidate facts from 60 to 1,000-2,000 cuts multi-hop accuracy by 10.4-24.0 points while equal-length target-pinned controls recover 9.4-15.9; sparse all-layer K+V refresh of the trace-mentioned rows (0.23% of the table) repairs 86.6% of 97 frozen misreads, and full stateful refresh lifts accuracy from 79.2% to 94.5% and cuts hop-2+ misreads from 6.91% to 1.08%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#7).
