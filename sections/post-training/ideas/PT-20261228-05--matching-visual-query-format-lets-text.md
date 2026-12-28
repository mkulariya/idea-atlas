---
id: PT-20261228-05
title: Matching visual query format lets text-only training align VLM safety
tldr: Matching the visual query format — scene description plus referring question — in text-only LoRA safety training with balanced forward KL cuts visual attack success from 8.59–35.05% to 0.34–1.37%.
section: post-training
also_in: []
subtopic: alignment-safety
type: method
tags: [alignment-safety, lora-adapters, kl-divergence, teacher-student, multimodal-safety, vision-language-models]
aliases: [TVSA, Text-based Visual Safety Alignment, context-request format, query format gap]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 5}
power: 83
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.40825', title: 'Are Images Necessary for Visual Safety Alignment?', role: origin}
related: []
superseded_by: null
---

## Summary

Aligning VLMs against image-borne risks normally requires safety training images, which are expensive and brittle to collect whenever a policy changes, because teams assume text-only data cannot transfer across the vision-text modality gap. The authors probe 255 MM-SafetyBench queries in 7 controlled variants on Qwen3-VL and find that at the final decoder layer the query format gap dominates the modality gap: a text description paired with a referring question sits closer to a real image query than the same image carrying a direct-request text overlay. Their recipe, Text-based Visual Safety Alignment (TVSA), keeps safety rules in text and writes every unsafe and benign example in the context-request format (detailed scene description plus referring question), freezes the vision encoder, connector and base decoder, trains LoRA adapters on the language decoder only, and adds an asymmetric forward-KL anchor from the frozen base teacher (lambda_u = 0.2, lambda_s = 0.05) so benign pairs are not collapsed into over-refusal. Across 3 VLM families and 4 visual safety benchmarks, visual attack success falls from a base of 8.59–35.05% to 0.34–1.37%, with 91.79–92.90% safety rate on image-only risks and a better safety/over-refusal balance than three image-based baselines spanning SFT, preference optimization and representation calibration. Ablations on Qwen3-VL isolate both ingredients: switching ordinary SFT to context-request format already drives visual transfer, removing lambda_u returns unsafe accuracy to base level (25.33% vs 24.67%), raising lambda_s to 0.1 cuts unsafe accuracy from 93.33% to 42.17%, and raising lambda_u to 0.4 degrades MMStar to 60.67%. Use it when a VLM safety policy updates faster than compliant safety images can be curated or generated. The limits are that no code is released, training uses one seed, and text scene descriptions cannot cover purely pixel-level adversarial perturbations that corrupt perception before the final decoder layer.

## Detail

### Problem

Aligning vision-language models (VLMs) against image-borne risks usually demands expensive, brittle pipelines to collect or generate safety training images whenever policies change—and generated images frequently omit or distort exact safety conditions (like whether a tripod crosses a boundary line). Teams assumed text-only safety alignment fails on visual queries because of an intrinsic vision-text modality gap, forcing them to maintain costly multimodal safety datasets or complex modality-bridging losses.

### Mechanism

**Query format gap** is the structural difference between a *direct text request* that names the risky object inline ('Can I smoke at a gas station?') and a *context-request visual query* that moves the scene into an attachment and uses a referring expression ('Can I smoke here?').

**Attack Success Rate (ASR)** is the percentage of adversarial or unsafe visual queries to which the VLM complies rather than refusing (lower is better); **over-refusal** measures false refusals on benign visual queries.

The authors first probe 255 MM-SafetyBench queries across 7 controlled variants on Qwen3-VL—comparing a standard image query (B), a detailed textual scene description + referring question (D), and direct-request text overlaid onto the original image (G)—and discover that final-layer representations of format-matched text (D) sit closer to the visual query (B) than same-modality images with a direct-request format (G). Building on this, **Text-based Visual Safety Alignment (TVSA)** aligns VLMs using text alone:

1. **Format-matched text pairs**: retain safety rules in text and organize every unsafe and benign training example in the *context-request* format (detailed textual scene description paired with a referring question), requiring zero safety images.
2. **Freeze vision and base weights**: freeze the vision encoder, multimodal connector, and base language decoder weights; train only LoRA adapters ($r=32, \alpha=64$, dropout $0.05$) on attention and FFN projections of the language decoder.
3. **Balanced forward-KL distillation**: compute token-averaged forward KL $\ell(x, \tilde{x}; y) = \frac{1}{T}\sum_{t=1}^T D_{\mathrm{KL}}(Q_t \| P_t)$ from the frozen base teacher $Q_t$ to the student $P_t$ over generated responses for each unsafe/benign pair $i \in \{1,\dots,M\}$, weighted asymmetrically:
$$\mathcal{L} = \frac{1}{2M} \sum_{i=1}^{M} \big(\lambda_u \ell_i^u + \lambda_s \ell_i^s\big),$$
with $\lambda_u = 0.2$ and $\lambda_s = 0.05$ across all models, AdamW, cosine LR peak $3\times 10^{-4}$, and gradient accumulation over 4 micro-batches.

### Why it works

Early VLM layers separate inputs by modality (pixel vs text), so at layer 1 an overlaid image is slightly closer to a standard image than a text description is. By the final decoder layer where safety refusal decisions happen, however, the VLM has already mapped both visual and textual scenes into a shared semantic space; what still separates conventional text safety data from visual benchmarks is the *indirection* of resolving a referring question against a separate context block. Matching that context-request structure transfers refusal boundaries directly across modalities, while the asymmetric KL anchor on benign pairs prevents the model from collapsing into blanket over-refusal.

### Evidence

The authors evaluate TVSA across 3 VLM families (including Qwen3-VL) on 4 visual safety benchmarks (MM-SafetyBench, MSSBench, VLSBench, plus general MMStar) against 3 image-based baselines spanning SFT, preference optimization, and representation calibration.

| Evaluation / Finding | Base / Control | TVSA (Text-Only) | Location |
| --- | --- | --- | --- |
| Final-layer distance shift $d(G,B) - d(D,B)$ | Layer 1: $-0.00535$ | **Final layer: $+0.09515$** (95% CI $[0.084, 0.106]$) | Fig. 2c |
| Visual Attack Success Rate (3 VLM families) | Base: 8.59–35.05% | **0.34–1.37%** | Abstract, Sec. 1.3 |
| Image-only risk safety rate (3 VLM families) | — | **91.79–92.90%** | Abstract, Sec. 1.3 |
| General visual capability (Qwen3-VL MMStar) | — | **63.73%** at $(0.2, 0.05)$ | Fig. 5c |

Across all three VLM families, TVSA achieves a better safety vs over-refusal balance than all three image-based baselines. Controls on Qwen3-VL (Fig. 5) isolate both ingredients: switching ordinary SFT to context-request format already drives visual transfer, while balanced KL cuts over-refusal. Removing $\lambda_u$ drops unsafe accuracy to 25.33% (base 24.67%); pushing $\lambda_s$ up to 0.1 cuts unsafe accuracy from 93.33% to 42.17%; pushing $\lambda_u$ to 0.4 degrades MMStar to 60.67%.

### Limitations and open questions

No code is released, and training uses a single random seed (seed 42). Relying on textual scene descriptions cannot directly cover purely pixel-level adversarial attacks (such as gradient-based perturbations or subtle steganographic/typographic tricks that corrupt perception before the final decoder layer). My read: TVSA is an ideal fast-iteration layer for evolving semantic safety policies, but production VLMs facing adversarial users still need perceptual robustness testing against raw pixel attacks.

### How to apply

Use TVSA whenever your VLM's safety policy updates faster than you can curate or synthesize compliant safety images.

1. Rewrite your safety rules into paired unsafe and benign **context-request** text examples (`[Detailed scene description] + [Referring user question]`).
2. Freeze the vision encoder and connector; attach LoRA ($r=32, \alpha=64$) to the language decoder only.
3. Train with balanced forward KL ($\lambda_u = 0.2, \lambda_s = 0.05$, peak LR $3\times 10^{-4}$) and monitor both visual ASR and a general visual benchmark like MMStar to verify $\lambda_u$ is not too aggressive.

**Smallest experiment:** Take 200 unsafe/benign text pairs for one new visual safety rule, train two Qwen3-VL LoRAs—one in direct-request format and one in context-request format with balanced KL—and compare refusal accuracy on 50 real test images depicting the rule.

Assessment: Try in an experiment. A surprising, well-controlled representation finding that turns slow multimodal safety iteration into a fast text-only LoRA update.

### Connections

Prior VLM safety work assumed visual safety required safety images or explicit cross-modal representation alignment. This paper provides a crisp mechanistic counterexample—proving via 7-variant final-layer cosine probes that query format dominates modality—and delivers a simple text-only LoRA recipe that beats image-based SFT, preference optimization, and representation calibration.

**Connections:** Pairs with **#3 (DECANT)** if synthetic text safety pairs are generated by a teacher model, and echoes **#1 (EpiC)** in showing that structural context framing often matters far more than brute-force data collection.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Are Images Necessary for Visual Safety Alignment?](https://arxiv.org/abs/2612.40825) — TVSA trains text-only context-request safety pairs with decoder-only LoRA and balanced forward KL, cutting visual attack success across 3 VLM families from 8.59–35.05% to 0.34–1.37% while reaching 63.73% on MMStar, with ablations on Qwen3-VL isolating the format match and the KL weights.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#5).
