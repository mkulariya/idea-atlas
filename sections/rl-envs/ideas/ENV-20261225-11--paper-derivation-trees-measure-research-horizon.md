---
id: ENV-20261225-11
title: Paper derivation trees measure research horizon and enable bottom-up Curriculum RL over flat batches
tldr: Decomposing fresh theory papers into height-ordered derivation trees yields a threshold-free research horizon metric and a bottom-up curriculum RL that beats flat batch RL on unseen papers.
section: rl-envs
also_in: [post-training]
subtopic: task-suites-benchmarks
type: method
tags: [benchmark-quality, decontamination, difficulty-labels, reasoning-rl, task-synthesis, verifier, rubric-reward]
aliases: [ResearchTree, research horizon, H50, decomposition deficit, ResearchTree curriculum RL]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.39702', title: 'ResearchTree: Measuring the Research Horizon of Language Models', role: origin}
related:
- {id: ENV-20261127-02, rel: alternative-to}
superseded_by: null
---

## Summary

Static reasoning benchmarks saturate and become contaminated, single-question math tests cannot show whether a model sustains multi-step research synthesis across a paper, and flat RL on hard composite problems stalls because models rarely stumble onto full derivations from scratch. ResearchTree turns 40 fresh September 2026 theoretical papers (combinatorics, computational complexity, statistical mechanics, high-energy theory) into trees of self-contained problems down to atomic steps, with reference solutions extracted from the papers, giving 2,065 problems. A model answers every node blind and a judge scores it against the atomic reference solutions, from which the paper fits a research horizon H50 (the node size where fitted expected score drops to 0.5) and a decomposition deficit D that integrates 1 - R(x) across levels. Across 10 frontier models H50 runs from under 1 step to about 30 steps and doubles every ~4 months for the three latest releases, and the gap is a composition gap: models solve atomic steps individually but fail whole papers mostly by omitting intermediate derivations. Curriculum RL trains Qwen3.5-9B (LoRA, 256 updates) bottom-up by node height (176 updates at height 0, then 40, 24, 16), beating mixed-batch RL over the same 1,139 problems from 20 papers with +0.100 vs +0.054 over base on 22 unseen papers (lead +0.046, [0.037, 0.056], 20/22 papers). The lead survives an independent Sonnet 5 judge (+0.021, [0.014, 0.030]) and transfers to PRL-Bench, HARDMath2, RealMath and ArXivMath. Batch RL plateaus near update 160 at roughly where curriculum RL stood after its height-0 stage alone, and the composite stages add +0.037. Use it for height-ordered curricula on fresh post-cutoff papers and to audit RL gains with a second judge family; it covers only theoretical derivation papers, relies on LLM judges, and trained one 9B model once per method.

## Detail

### Problem

Static reasoning benchmarks saturate quickly and get contaminated into pretraining corpora, while single-question math tests fail to measure whether an LLM can actually sustain multi-step research synthesis across a full paper. At the same time, flat reinforcement learning on hard composite problems stalls because models rarely stumble onto full multi-step derivations from scratch.

### Mechanism

The **research horizon ($H_{50}$)** is the problem size—measured in number of atomic derivation steps—at which a model's fitted logistic expected score drops to 0.5. The **decomposition deficit ($D$)** integrates $1 - R(x)$ across all levels of paper decomposition, capturing the average share of a paper a model still misses without choosing an arbitrary pass threshold.

ResearchTree turns newly posted theoretical arXiv papers into both a dynamic, contamination-resistant benchmark and a structured RL environment:

1. **Automatic paper-to-tree decomposition:** Starting from 40 September 2026 theoretical papers (10 each in combinatorics, computational complexity, statistical mechanics, and high-energy theory), the pipeline decomposes each paper's main result into a tree of self-contained problems down to atomic steps (height 0), with reference solutions extracted from the paper itself.
2. **Blind evaluation and horizon fitting:** A model answers every node independently, and a judge scores each answer against the atomic reference solutions beneath it. Fitting score against node size yields $H_{50}$ and decomposition deficit $D$.
3. **Bottom-up Curriculum RL:** Exploiting the tree's natural difficulty ordering, Curriculum RL trains Qwen3.5-9B (LoRA, 256 total updates) bottom-up by node height—176 updates on height-0 atomic steps, followed by 40, 24, and 16 updates on heights 1, 2, and 3—rewarded by a local Qwen3.8-27B judge, compared against mixed-batch RL over the exact same 1,139 problems from 20 training papers.

### Why it works

Evaluating the same paper at every granularity exposes a sharp composition gap: frontier models solve almost every atomic leaf step individually, yet fail on the whole paper mostly by *omitting* necessary intermediate derivations rather than making local algebraic errors. In RL, mixing all heights together wastes early updates on unsolvable root problems, causing Batch RL to plateau around update 160; climbing the tree bottom-up builds reliable leaf mastery first so composite stages add another +0.037 gain.

### Evidence

The authors release 40 trees (2,065 problems, 20,650 answers across 10 frontier models, 62,540 judgments) and report both scaling trends and RL gains:

| Measurement / RL Comparison | Result | Notes |
| --- | --- | --- |
| Research horizon $H_{50}$ across 10 models | $<1$ step to ~30 steps | Differs several-fold across fields |
| Frontier progress rate (3 latest releases) | $H_{50}$ doubles every ~4 months | Deficit $D$ halves every ~8 months |
| Curriculum RL vs. Batch RL (22 unseen papers, local judge) | **+0.100** vs. +0.054 over base | Leads by **+0.046** ([0.037, 0.056], 20/22 papers) |
| Curriculum RL vs. Batch RL (independent Sonnet 5 judge) | Leads by **+0.021** ([0.014, 0.030]) | Confirms gains are not judge-hacking |
| Outside research benchmark transfer | Transfers to PRL-Bench, HARDMath2, RealMath, ArXivMath | Table 2 (22.3 / 29.7 / 36.8 / 23.1) |

Batch RL stalls after ~160 updates at roughly where Curriculum RL already stood after its height-0 atomic stage alone, while Curriculum RL's composite stages add an extra +0.037 ([0.028, 0.046]).

### Limitations and open questions

The authors note that ResearchTree currently covers only theoretical derivation papers (empirical papers require execution sandboxes and datasets), relies on LLM judges to grade derivations against reference steps, and ran Curriculum RL once per method on a single 9B model with LoRA. My read: the automatic fresh-paper tree pipeline is an excellent template for any team building domain-specific RL curricula—even outside physics/math, decomposing complex workflows into height-ordered verifiable subproblems beats flat mixed-batch RL.

### How to apply

1. **Decompose complex RL tasks into height-ordered trees:** Instead of training RL on mixed easy-and-hard prompts from step 0, spend ~65–70% of early updates on height-0 atomic skills before stepping up height by height.
2. **Track $H_{50}$ on fresh post-cutoff papers:** Run the public ResearchTree builder on new arXiv drops after each model release to measure genuine composition horizon without contamination.
3. **Always audit RL gains with an independent held-out judge:** Re-grade checkpoints with a second model family (as done here with Sonnet 5) to verify improvements are not local-judge reward hacking.

Assessment: Try in an experiment. Public code, 2,065 fresh problems, and a clean bottom-up Curriculum RL gain verified by an independent judge make ResearchTree immediately useful for both horizon evals and RL curriculum design.

### Connections

Prior math and research benchmarks provide flat problem lists that saturate and cannot cleanly separate atomic skill from long-horizon composition. ResearchTree unifies fresh-paper contamination-free evaluation, a continuous $H_{50}$ horizon metric, and automatic tree-height Curriculum RL with public code and data. Connections: Idea 2 (Reversal Blocking) explains mechanically why long serial compositions fail when intermediate steps are omitted; Idea 1 (Goodhart mirage) underscores why validating Curriculum RL under an independent judge (Sonnet 5) was essential.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [ResearchTree: Measuring the Research Horizon of Language Models](https://arxiv.org/abs/2612.39702) — ResearchTree decomposes 40 fresh theory papers into 2,065 height-ordered derivation problems, fits a research horizon H50 spanning <1 to ~30 steps across 10 frontier models, and shows bottom-up height-ordered Curriculum RL on Qwen3.5-9B beats batch RL on 22 unseen papers by +0.046 ([0.037, 0.056], independent-judge lead +0.021, [0.014, 0.030]).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#11).
