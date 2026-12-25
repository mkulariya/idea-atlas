---
id: PT-20261225-09
title: Muon's continual-learning retention tracks weaker adaptation while format drift inflates measured forgetting
tldr: Across 36 LoRA specialists, Muon's apparent resistance to forgetting tracks weaker target-domain adaptation, and most measured code forgetting comes from output-format parse failures; additive adapter merging beats sequential training.
section: post-training
also_in: []
subtopic: merging-continual
type: finding
tags: [catastrophic-forgetting, lora-adapters, model-composition, benchmark-quality, grader-audit, distribution-shift]
aliases: [Muon forgetting confound, matched-adaptation forgetting comparison, parse-failure decomposition, additive LoRA adapter merging]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 5, surprise: 4}
power: 75
evidence: C
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.38495', title: 'Continual Learning Without Forgetting? An Empirical Study of Optimizer Choice', role: origin}
related:
- {id: PT-20261126-06, rel: alternative-to}
superseded_by: null
---

## Summary

Post-training teams have adopted the Muon optimizer partly on continual-learning reports that it preserves out-of-domain capability, but a controlled LoRA study on Llama-3.2-3B-Instruct shows that comparison is confounded. Comparing AdamW, Whole Muon and Per-Head Muon across four ranks on Medical, Legal and Code domains, the authors find Muon's smaller OOD drop comes with much less target-domain progress: at rank 32 the Legal specialist reduced validation loss by 0.126 nats versus 0.431 for AdamW while its OOD accuracy changed by -0.9 versus -9.3 points. Across all 36 specialists, adaptation strength and OOD forgetting are strongly anti-correlated (pooled Spearman rho = -0.92), so "forgets less" largely means "learns less". In a sequential Medical -> Legal -> Code run, decomposing AdamW's 26.9-point KodCode drop shows 24.0 points are answer-extraction failures caused by reserved-token formatting wrappers taught by the earlier corpora, not lost coding skill. Training the three specialists independently and additively averaging their LoRA updates beat sequential training in all 24 optimizer-rank-prompting comparisons, preserving 6.1 to 11.5 points more general capability. Use matched-adaptation curves, parse-rate reporting and independent-adapter merging when comparing optimizers or chaining corpora with distinct formatting tags. The caveats are one 3B model, one training seed, and a single shared learning rate rather than per-optimizer sweeps; unparseable solutions were not re-scored after reformatting.

## Detail

### Problem

Recent continual-learning claims have led post-training teams to adopt the Muon optimizer (which orthogonalizes weight updates) expecting it to preserve general capabilities for free during sequential domain fine-tuning. If that apparent retention simply comes from taking smaller effective steps—and if much of the reported 'catastrophic forgetting' in coding benchmarks is actually output-format drift breaking parsers—teams risk adopting a slower-adapting optimizer while missing the true cause of regressions.

### Mechanism

**Muon** orthogonalizes momentum updates via Newton–Schulz iterations so updates spread across singular directions rather than concentrating along dominant ones. **Catastrophic forgetting** is the drop in out-of-domain (OOD) performance after fine-tuning on a new domain. **Additive adapter merging** averages independently trained LoRA weight updates rather than training one adapter sequentially.

The authors run a controlled LoRA continual-learning study on **Llama-3.2-3B-Instruct** comparing **AdamW**, **Whole Muon**, and **Per-Head Muon** (orthogonalizing query/key/value $B$ factors per attention head across 84 of 392 LoRA tensors) at four ranks (4, 8, 16, 32) using a shared learning rate and zero weight decay.

1. **Specialist trade-off audit:** They train 36 single-domain specialists (3 optimizers $\times$ 4 ranks $\times$ 3 domains: Medical-O1, Domaino1s Legal, KodCode-V1) and compare target-domain validation-loss reduction against OOD accuracy change on MedMCQA, 18 LegalBench tasks, 1,000 unit-tested KodCode problems, Commonsense (ARC-C, BoolQ, HellaSwag, PIQA), and MATH-500.
2. **Sequential adaptation + parse-failure decomposition:** They train one adapter sequentially across Medical $\to$ Legal $\to$ Code, decomposing KodCode accuracy drops into true execution failures versus answer-extraction/parsing failures caused by domain-specific formatting tags.
3. **Merging control:** They compare sequential training against simple additive averaging of the three independently trained specialists across all 24 optimizer-rank-prompting combinations.

### Why it works

Comparing optimizers at a fixed learning rate without matching target-domain loss reduction confounds *forgetting less* with *learning less*. Because Muon takes smaller effective update steps spread across more singular directions at a matched nominal learning rate, it moves less far from the base model—preserving OOD benchmarks mainly because it under-adapts to the new domain. Meanwhile, fine-tuning on structured medical and legal CoT corpora teaches the model domain-specific formatting wrappers that cause code-extraction regexes to fail, inflating apparent capability loss.

### Evidence

The authors report three clean empirical findings across 36 specialists and sequential runs (3 decoding seeds):

| Comparison (Llama-3.2-3B-Instruct, Rank 32) | AdamW | Whole Muon | Per-Head Muon |
| --- | --- | --- | --- |
| Legal Specialist: OOD accuracy change | $-9.3$ pp | $-0.9$ pp | Better OOD |
| Legal Specialist: Legal val-loss reduction | **0.431 nats** | 0.126 nats (29% of AdamW) | Lower adaptation |
| Adaptation vs. OOD forgetting (36 specialists) | Pooled Spearman $\rho = -0.92$ | — | Stronger learning = more forgetting |
| Sequential Med $\to$ Legal $\to$ Code: KodCode $\Delta$ (Direct) | $-26.9$ pp (after Med+Legal) | ~$-15$ pp (~20% parse fail) | $-15.1$ pp (Table 2) |
| Additive Merging vs. Sequential (24 comparisons) | Merging wins **24 / 24** (+6.1 to +11.5 pp general retention) | $-1.4$ pp vs $-9.7$ pp seq | Merging wins all ranks |

Crucially, decomposing AdamW's 26.9 pp KodCode drop after Medical and Legal training shows that **24.0 pp** comes from extraction failures where the adapter wraps code in reserved-token markers rather than lost coding skill.

### Limitations and open questions

The authors note that experiments use a single 3B model (Llama-3.2-3B-Instruct), a single training seed (three decoding seeds capture decoding variance only), and a shared learning rate rather than sweeping per-optimizer learning rates to match target validation loss exactly. Whether unparseable code solutions would pass unit tests after reformatting was not directly re-scored. My read: even with the single-LR caveat, the $\rho = -0.92$ curve and the 24.0/26.9 pp parse-failure breakdown are strong enough that no team should claim an optimizer 'prevents forgetting' without plotting OOD retention against matched in-domain loss reduction and reporting parse rates.

### How to apply

1. **Always compare continual-learning optimizers at matched adaptation strength:** Plot OOD retention versus target-domain validation-loss reduction across an LR sweep instead of comparing at one shared learning rate.
2. **Report extraction/parse-failure rates alongside accuracy:** Whenever sequential SFT mixes corpora with distinct XML/markdown/reasoning tags, separate formatting drift from capability loss before blaming forgetting.
3. **Prefer independent LoRA training plus additive merging over sequential chaining:** When multi-domain updates can be trained independently, simple merging preserved 6.1–11.5 pp more general capability in every tested configuration.

Assessment: Adopt now. Matched-adaptation curves, parse-rate reporting, and independent-adapter merging are cheap, high-leverage diagnostics that immediately prevent false conclusions in continual post-training.

### Connections

Prior Muon continual-learning reports highlighted OOD retention without controlling for adaptation strength or separating format-induced parse errors. This paper establishes the $\rho = -0.92$ adaptation-retention confound, isolates response-format interference as the dominant driver of measured code forgetting, and shows additive adapter merging beats sequential training in 24 of 24 comparisons. Connections: Idea 3 (Phantom Abliteration Transfer) similarly shows how subtle stylistic artifacts in synthetic SFT corpora alter downstream behavior unexpectedly; Idea 1 (Goodhart mirage) echoes how parser and grader artifacts distort benchmark scores.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Continual Learning Without Forgetting? An Empirical Study of Optimizer Choice](https://arxiv.org/abs/2612.38495) — Across 36 LoRA specialists on Llama-3.2-3B-Instruct, adaptation and OOD forgetting correlate at Spearman rho = -0.92, 24.0 of AdamW's 26.9-point sequential KodCode drop comes from response-format parse failures, and additive LoRA merging beats sequential training in 24/24 comparisons.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#9).
