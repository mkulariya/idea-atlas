---
id: PT-20261225-02
title: Late-layer arithmetic emergence creates structural lower bounds on which steps must stay in CoT
tldr: Exact arithmetic only emerges in a Transformer's final layers, so intermediate numbers needed by later steps cannot stay latent; steps in three classes must remain written in the chain of thought.
section: post-training
also_in: [agents]
subtopic: reasoning-training
type: finding
tags: [monitorability, reasoning-training, distillation, test-time-compute, synthetic-reasoning-data]
aliases: [Reversal Blocking, E/A/T CoT step taxonomy, Class E Class A Class T steps]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.38583', title: 'Reversal Blocking: Which Steps Must Stay in a Transformer''s Chain of Thought?', role: origin}
related: []
superseded_by: null
---

## Summary

Teams compressing chain-of-thought traces into fewer tokens or latent recurrent passes lack a mechanistic rule for which steps can vanish into hidden states, and safety teams cannot tell which reasoning steps are structurally forced to stay readable. Using exact-trajectory two-step tasks that traverse the same numerical path in opposite orders (dictionary lookup then modular addition mod 23, versus addition then lookup) evaluated without CoT, the authors find exact arithmetic converges only in the final quarter of layers in non-looped Transformers, or fails to enter a reusable cross-pass Core state in looped ones. Across 31 Transformers from 13 families and a 250-fold parameter range, all 31 block on at least one operation, with reversed-order accuracy at 16.0% versus 76.5% forward on varloop and 14.5% versus 82.0% on Qwen3.8-27B (chance 12.5%). Invoking the frozen Coda between Core passes restores serial composition with zero intermediate tokens once a candidate key ranks first at entropy <= 1.35 nats. The authors derive a three-class taxonomy: Class E steps (early or re-entrant) can vanish into latent passes, Class A steps (late or Coda-bound) must write their intermediate answer token, and Class T steps must unfold autoregressively. With a matched six-token CoT budget on 3-step chains, keeping Class A arithmetic gives 100.0% versus 37.5% when it is replaced by Class E lookup. In practice, teams distilling shorter CoTs should keep Class A bottlenecks and omit re-entrant lookup steps, and looped architectures should be probed with matched lookup-then-add versus add-then-lookup tasks; the main caveat is that causal localization relies on synthetic two- and three-step tasks and the authors cannot rewind pretraining to prove why arithmetic settles in late layers.

## Detail

### Problem

Teams are actively compressing chain-of-thought (CoT) traces into fewer tokens or latent recurrent passes to cut inference latency, while safety teams worry that silent latent reasoning destroys CoT monitorability. Without a mechanistic rule for which operations can vanish into hidden states and which cannot, post-training teams waste compute trying to compress incompressible steps and safety teams cannot tell which reasoning steps are structurally forced to stay readable on the page.

### Mechanism

A **looped Transformer** (such as varloop or Inkling 2 Mini) splits its depth into a **Prelude**, a middle **Core** executed for multiple recurrent passes, and a final **Coda** that produces output logits. **CoT monitorability** is the degree to which a model's written reasoning tokens expose the actual intermediate computations required to reach its answer.

The authors design **exact-trajectory two-step tasks** that traverse the identical numerical path (e.g., $4 \to 17 \to 0$) in opposite orders: a dictionary lookup followed by modular addition (mod 23) versus modular addition followed by a dictionary lookup, evaluated without CoT.

1. **Diagnosing the asymmetry:** Across 31 non-looped and looped Transformers spanning 13 families and a 250-fold parameter range, they test both orders and inspect layer-wise activations.
2. **Locating the bottleneck:** In non-looped Transformers, dictionary lookup resolves early, leaving ample depth for arithmetic, whereas exact arithmetic converges only in the final quarter of layers—after lookup circuits have already run. In looped Transformers, arithmetic either finishes in the Coda (after all Core loops exit, with no backward edge) or fails to enter a reusable cross-pass Core state, so extra passes stagnate.
3. **Causal restoration:** For looped models, the authors invoke the frozen Coda between Core passes: once a candidate key ranks first with entropy $\le 1.35$ nats, they average token embeddings under the predicted distribution and have the Prelude re-encode it into the next pass (skipping stale residual mixing once). This restores serial composition with zero intermediate tokens.
4. **CoT compression taxonomy:** They classify steps into **Class E** (early/re-entrant, can vanish into latent passes), **Class A** (late/Coda-bound, must write their intermediate answer token), and **Class T** (must unfold multi-step working autoregressively), and test minimal-trace LoRA fine-tuning (0.0047% of varloop parameters) on 3-step chains.

### Why it works

Computing an intermediate value inside a single forward pass is not enough for serial composition; the value must arrive *early enough* and in a *reusable representation* for downstream layers or subsequent loop passes to consume it. Because pretraining and architectural layering place exact arithmetic circuits near the output end of the network (and outside the Core in Prelude-Core-Coda looped models), reversing the order traps the intermediate number behind a one-way wall in the computation graph. Writing that single intermediate token into the CoT resets the forward pass so the next token's early layers can read it—explaining both why CoT helps and exactly which tokens cannot be compressed away.

### Evidence

The authors report consistent Reversal Blocking across architectures and scales:

| Experiment / Model | Forward Order (Lookup $\to$ Add) | Reversed Order (Add $\to$ Lookup) | Notes |
| --- | --- | --- | --- |
| varloop (looped) | 76.5% | 16.0% | Chance = 12.5%; chains 6 lookups in 1 pass |
| Qwen3.8-27B (non-looped) | 82.0% | 14.5% | Arithmetic emerges only in final quarter of layers |
| Breadth across 31 models (13 families) | All 31 block on $\ge 1$ op | 21 models (10 families) stall on same arithmetic | Spans 250$\times$ parameter range |
| Matched 3-step chains (6-token CoT budget) | 100.0% (retain Class A arithmetic) | 37.5% (replace with Class E lookup) | Identical token budget |

On GPQA Diamond (198 questions), raising varloop from 1 to 4 passes lifts accuracy from 64.6% to 83.8% while cutting mean thought length on 115 consistently solved items from 6,263 to 3,453 tokens. After minimal-trace LoRA tuning, looped models omit progressively more Class E lookups as pass count rises while maintaining accuracy, whereas untuned 4-pass varloop omits Class E values on 0/72 items.

### Limitations and open questions

The authors note that causal localization relies on synthetic two- and three-step tasks, and they cannot rewind pretraining or post-training to prove why arithmetic consistently settles in late layers. My read: the 31-model sweep and the exact-budget 3-step ablation (100% vs 37.5% on six tokens) make this one of the cleanest mechanistic reasoning papers in recent months. Practically, it tells teams building latent-reasoning architectures to check whether their recurrent Core actually houses arithmetic circuits before assuming extra passes will replace CoT.

### How to apply

1. **When distilling shorter CoTs, keep Class A bottlenecks:** Do not prune intermediate arithmetic or exact-state results uniformly; prioritize omitting re-entrant lookup/routing steps while preserving exact computed values.
2. **Test looped architectures for Reversal Blocking:** Run matched lookup-then-add vs. add-then-lookup probes; if reversed accuracy collapses despite extra passes, your loop boundary is trapping late-layer computations outside the recurrent Core.
3. **Use the E/A/T split for CoT monitoring audits:** Treat Class E omissions as expected under latent scaling, while expecting Class A and Class T steps to remain legible unless architecture changes add writeback.

Assessment: Try in an experiment. The E/A/T taxonomy gives post-training and latent-reasoning teams an immediately testable diagnostic for which CoT steps can be safely compressed and why looped models stall.

### Connections

Prior work treated CoT length reduction and latent reasoning largely as uniform compression problems. This paper identifies Reversal Blocking as a near-universal Transformer property, proves causally via Coda-between-passes writeback that arrival depth and representation reusability—not raw compute—block composition, and derives two nested structural lower bounds on CoT monitorability (Class A results vs. Class T derivations). Connections: Idea 11 (ResearchTree) measures how multi-step derivation horizons scale on full theoretical papers, where omissions—not errors—account for most lost score.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Reversal Blocking: Which Steps Must Stay in a Transformer's Chain of Thought?](https://arxiv.org/abs/2612.38583) — Across 31 Transformers from 13 families reversed add-then-lookup stalls while lookup-then-add succeeds (varloop 16.0% vs 76.5%, chance 12.5%; Qwen3.8-27B 14.5% vs 82.0%), an exact 6-token CoT budget gives 100% vs 37.5% on 3-step chains, and Coda-between-passes writeback restores serial composition with zero intermediate tokens.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#2).
