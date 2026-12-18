---
id: PT-20261218-06
title: General reasoning post-training unlocks classical PDDL planning without any PDDL post-training data
tldr: Auditing the full Olmo 3 corpus and stage ablations shows zero PDDL post-training rows, yet general CoT SFT, DPO and math/code RLVR lift 32B planning accuracy from 0.6% to 49.4%.
section: post-training
also_in: []
subtopic: reasoning-training
type: finding
tags: [reasoning-training, rlvr, reasoning-rl, benchmark-quality, distribution-shift]
aliases: [PDDL post-training audit, Olmo 3 planning audit, IPC 2023 contamination audit]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.25471', title: 'Can LLMs Plan Without PDDL Post-Training?', role: origin}
related:
- {id: ENV-20261218-12, rel: combines-with}
superseded_by: null
---

## Summary

Whether strong classical planning scores on PDDL benchmarks reflect genuine transfer from general reasoning post-training or hidden benchmark contamination has been hard to settle because frontier corpora are closed. The authors audit the fully open Olmo 3 (7B) and Olmo 3.1 (32B) pipelines: 4.96B base documents and 10.69M trained post-training rows, normalized and checked for verbatim containment of all 1,877 IPC 2023 Learning Track tasks, all 10 domain files, all 46 action schemas and structural PDDL syntax markers. They find zero IPC 2023 tasks at either scale and zero PDDL rows in Think SFT and Think RLVR, plus only two non-benchmark PDDL prompts in Think DPO, neither asking for a plan. On 977 IPC 2023 tasks graded deterministically with VAL, base models score 0.0% (7B) and 0.6% (32B) avg@3; Think SFT reaches 11.3% and 29.9%, DPO 15.1% and 33.6%, and RLVR 21.9% and 49.4%, with DPO cutting 32k-token truncations by more than half. Pre-training frequency of classic PDDL domains does not predict final Think coverage. Use it when deciding whether to synthesize domain-specific planner traces or to lean on high-quality general CoT SFT, trace-compressing DPO and math/code RLVR first. Caveats: exact-string and structural audits cannot exclude paraphrased or isomorphic tasks, non-PDDL puzzles in general post-training may provide indirect transfer, and only one model family with a published corpus is audited.

## Detail

### Problem

A persistent debate in LLM reasoning is whether strong classical planning scores on PDDL benchmarks reflect genuine out-of-domain transfer from math/code RLVR or hidden benchmark contamination and synthetic planner traces in proprietary corpora. Resolving this directly informs whether post-training teams must synthesize domain-specific planning data or can rely on general verifiable reasoning curricula.

### Mechanism

**PDDL (Planning Domain Definition Language)** is the standard formal language for classical symbolic planning benchmarks such as the **IPC (International Planning Competition)**. **VAL** is a deterministic plan validator that checks whether a proposed action sequence satisfies every precondition and reaches the goal state. **RLVR (Reinforcement Learning with Verifiable Rewards)** trains reasoning models using programmatic outcome verifiers (typically math and code).

The authors exploit the fully open Olmo 3 (7B) and Olmo 3.1 (32B) training pipelines to run an exhaustive contamination audit and a stage-by-stage checkpoint ablation:
1. **Corpus audit:** Normalize whitespace and casing across 4.96B base documents (including 4.04B 7B pre-training docs plus mid-training and 64k long-context corpora) and 10.69M trained post-training rows (out of 94.93M total), checking verbatim containment of all 1,877 IPC 2023 Learning Track tasks, all 10 domain files, all 46 action schemas, and structural PDDL syntax markers.
2. **Stage-by-stage evaluation:** Evaluate Base, Instruct (direct-answer SFT, DPO, RLVR), and Think (CoT SFT, DPO, RLVR, plus intermediate RLVR checkpoints every 400 steps) across all 977 IPC 2023 training tasks (89–99 per domain), 3 runs each (temperature 0.6, top-$p$ 0.95, 32,768 max completion tokens), graded deterministically with VAL.

### Why it works

Pre-training supplies basic PDDL syntax exposure (1,623 docs at 7B; 244–314 in mid/long-context), but raw base models and direct-answer Instruct models cannot sustain multi-step state tracking and emit short replies (1.7k–2.5k tokens) that fail validation. General CoT SFT teaches structured multi-step derivation, DPO compresses rambling traces to slash 32k-token truncations, and non-PDDL RLVR (math, code, instruction following) sharpens search and verification habits that transfer directly to symbolic state-space planning.

### Evidence

The authors report exact audit counts and VAL-verified planning coverage across 977 IPC 2023 tasks (Figure 1, Figure 2, Table 1):
- **Audit counts:** **0** IPC 2023 tasks in any stage at 7B or 32B; **0** PDDL rows in Think SFT and Think RLVR; only **2** non-benchmark PDDL prompts in Think DPO (one ShareGPT formatting request and one Spanish syntax question, neither asking for a plan).

| Model & Stage | 7B avg@3 (of 977) | 32B avg@3 (of 977) | Notable Dynamics |
| --- | --- | --- | --- |
| Base | 0.0% (0.3 tasks) | 0.6% (6.0 tasks) | Echoes prompt or truncates (627.7 at 32B) |
| Instruct (SFT+DPO+RLVR) | 0.4% (4.0; 11 pass@3) | — | Short replies (1.7k–2.5k tokens) |
| Think SFT | 11.3% (110.3) | 29.9% (292.3) | Largest single jump in coverage |
| Think DPO | 15.1% (147.3) | 33.6% (328.3) | Cuts 32k truncations >50% (102.7 -> 47.0 at 32B; 234.7 -> 71.0 at 7B) |
| Think RLVR | **21.9%** (214.3; 34.8% pass@3) | **49.4%** (483.0; 63.7% pass@3) | +67 tasks (7B) and +154 tasks (32B) with 0 PDDL prompts |

Pre-training frequency of classic PDDL domains does not predict final Think coverage at either scale.

### Limitations and open questions

Exact-string and structural audits cannot completely rule out paraphrased or isomorphic tasks, and the authors note that non-PDDL puzzles in general post-training (such as Tower of Hanoi, Sokoban, or Zebra puzzles) may provide indirect transfer. Only one model family (Olmo 3) is audited because few other frontier reasoning pipelines publish full corpora and intermediate checkpoints. My read: this decisively refutes the strongest form of the "PDDL gains are just benchmark memorization" hypothesis and highlights DPO's underappreciated role in halving 32k-token truncations before RLVR.

### How to apply

When building a reasoning or planning model for a formal domain with scarce training data, invest first in high-quality general CoT SFT + trace-compressing DPO + math/code RLVR before spending compute synthesizing domain-specific planner traces. Also track **truncation rate** across your SFT -> DPO -> RLVR pipeline: inserting a preference stage that trims rambling traces can double headroom for downstream RLVR. Smallest experiment: evaluate your existing math/code RLVR checkpoints (Base, SFT, DPO, RLVR) on 100 unseen formal planning or constraint-satisfaction tasks with a deterministic validator like VAL to measure your baseline cross-domain transfer before collecting domain data.

Assessment: Watch. Cleanest open-corpus evidence to date that general CoT+RLVR transfers to symbolic planning without domain-specific post-training, with an actionable insight on DPO trace compression.

### Connections

Prior critiques (Valmeekam et al., Katz et al., Kambhampati et al.) could only probe contamination indirectly via obfuscation because frontier corpora were closed. This is the first direct full-corpus audit proving that non-PDDL CoT+RLVR post-training produces large, capacity-scaling planning gains without PDDL post-training.

**Connections:** Complements Idea 5 (showing RLVR generalizes search/recovery behavior across domains) and Idea 12 (which addresses the opposite problem—when synthetic agent training pipelines *do* accidentally contaminate benchmarks via overlapping action sequences).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [Can LLMs Plan Without PDDL Post-Training?](https://arxiv.org/abs/2612.25471) — Full-corpus audit of Olmo 3 found zero IPC 2023 tasks and zero PDDL rows in Think SFT/RLVR, yet stage-by-stage VAL-verified evaluation on 977 IPC 2023 tasks lifted avg@3 from 0.6% (32B base) to 49.4% after general CoT SFT, DPO and non-PDDL RLVR, with DPO more than halving 32k-token truncations.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation combines-with ENV-20261218-12.
- 2026-12-18: created from bulletin 2026-12-18 (#6).
