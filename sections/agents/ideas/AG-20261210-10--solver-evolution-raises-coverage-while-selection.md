---
id: AG-20261210-10
title: Solver evolution raises coverage while selection lags; execution evidence trains a cheap selector
tldr: When a self-evolving agent's coverage outruns its selector, distilling a 38M LoRA selector from post-execution evidence with abstention and a gated accept recovers missed candidates.
section: agents
also_in: []
subtopic: architectures-scaffolds
type: method
tags: [verifier, best-of-n, test-time-action-selection, abstention, agent-evaluation, self-improvement]
aliases: [RVD, Retrospective Verifier Distillation, verification gap, coverage-selection gap]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-11'
sources:
- {arxiv: '2612.12902', title: When Solver Progress Outruns Selection in Self-Evolving Agents, role: origin}
related:
- {id: AG-20261123-01, rel: alternative-to}
- {id: AG-20261211-07, rel: alternative-to}
superseded_by: null
---

## Summary

Self-evolving agents rewrite prompts, skills, memories or workflows to produce better candidates, but a single reported success rate mixes whether a correct candidate exists in the pool with whether the selector commits to it. Separating the two via coverage (at least one of k candidates correct) and realised accuracy gives a verification gap; evolving a Qwen3-8B solver with GEPA for ten rounds widens the gap between oracle coverage and realised accuracy from 8.7 to 23.8 points on AppWorld, passing a paired bootstrap test on AppWorld and LiveCodeBench. Frozen-pool replay, which keeps candidates and labels fixed and swaps only the verifier, isolates the selection loss. Retrospective Verifier Distillation labels all k post-execution candidates with a prespecified evidence policy that abstains unless a state or test check covers the committed claim, forms within-pool preference pairs, trains a rank-16 LoRA adapter with 38M trainable parameters on a frozen base, and replaces the current verifier only when the paired 95% bootstrap lower bound of its gain on a fresh 40-task gate slice is positive. On identical pools it improves realised accuracy by 4.7 points on AppWorld and 4.1 on LiveCodeBench over a pairwise prompted selector without changing coverage, coming within 0.6 to 1.2 points of a closed GPT-5.5 judge. Recovery grows with selection headroom and with the fraction of candidates the evidence policy can label, and a routing rule on those two quantities picked the better route in 8 of 9 prospective settings. Use it when the agent samples several candidates and an auditable post-execution signal exists; it recovers missed candidates but cannot create absent ones, each benchmark needs its own hand-written evidence policy frozen before testing, and the SWE-bench Verified gain is not statistically significant.

## Detail

### Problem

Self-evolving agents rewrite prompts, skills, memories or workflows to generate better candidates. Evaluations report one success rate per checkpoint, which mixes two things: whether a correct candidate exists in the pool, and whether the selector commits to it. If the selector stays fixed, solver progress may not reach task success.

### Mechanism

**Coverage $C$.** Probability that at least one of $k$ candidates is correct. **Realised accuracy $R$.** Probability that the selected candidate is correct. The **verification gap** is $VG=C-R$.

**Verification Plateau.** An evolution interval where coverage rises while realised accuracy lags.

**GEPA.** A prompt-evolution method the authors use to evolve the solver. **LoRA adapter.** A small trainable low-rank update on a frozen model.

**Pairwise prompted selector.** An LLM prompted to compare two candidates and pick the better.

**AppWorld, LiveCodeBench, SWE-bench Verified.** Stateful app-use, code generation and repository-repair benchmarks.

**Diagnosis.** Evolve a Qwen3-8B solver with GEPA for ten rounds; at rounds 0, 2, ..., 10 sample $k=8$ candidates per task, save every ordered pool, and score it with one fixed self-verifier. Five seeds. Compute $C_r$, $R_r$ and $VG_r$. Then *frozen-pool replay*: keep candidates, labels and $C$ fixed and swap only the verifier, so any change in $R$ is due to selection.

**Retrospective Verifier Distillation (RVD).**
1. At task time the current verifier commits to one candidate before any outcome is visible.
2. After execution on development tasks, all $k$ candidates are run and their execution, test, state and tool records are logged. An evidence policy $\Phi$ labels each candidate using prespecified evidence only: 1 if a state or test check covers the committed claim and all checks pass; 0 if a failure on the claim is never recovered; abstain otherwise. For AppWorld the evidence is API validity, execution errors, audited state transitions and goal checks; for LiveCodeBench, compile and runtime outcomes and frozen development tests; for SWE-bench Verified, patch and build outcomes and development tests.
3. Labelled candidates from the same pool form preference pairs and are added to an evidence buffer.
4. Train a candidate verifier (a rank-16 LoRA adapter with 38M trainable parameters on the frozen base) on the buffer.
5. **Gate.** Evaluate it once on a fresh gate slice of 40 labelled development tasks; replace the current verifier only if the lower bound of the paired 95% bootstrap interval for the selection-accuracy gain is positive. Otherwise keep the old one.
6. After $T$ rounds, freeze the verifier and evaluate once on untouched test pools. The solver stays frozen.

### Why it works

The authors' reading is that the lost accuracy is *missed* rather than *missing*: the correct trajectory is already in the pool, so improving selection recovers it without changing generation. Within-pool pairs match the selection decision at test time (which of these eight), and post-commit evidence supplies labels that a verifier could not see at commit time. Abstention and the gate keep ambiguous or lucky updates out.

They also report a boundary: the gain requires selection headroom ($C-R$ large) and evidence determinability (the fraction of candidates the evidence policy can label). Recovery increases with both. A routing rule based on these picked the better route (evolve the solver or distil the verifier) in 8 of 9 prospective settings.

### Evidence

**Plateau (pilot, AppWorld).** The gap between oracle coverage and realised accuracy widens from 8.7 to 23.8 points over ten rounds; the widening passes a prespecified paired bootstrap test on AppWorld and LiveCodeBench.

**Frozen-pool replay.** On identical candidate pools (Table 2, Holm-adjusted significance), RVD improves realised accuracy over the pairwise prompted selector by 4.7 points on AppWorld and 4.1 on LiveCodeBench, without changing coverage, and comes within 0.6 to 1.2 points of a closed GPT-5.5 judge. Pairing RVD with solver evolution gives the highest realised accuracy on all three benchmarks, including SWE-bench Verified.

**Setup.** Qwen3-8B main solver and verifier base, with Qwen3-32B, Qwen3.6-35B-A3B and Gemma 3 12B IT as controls; panels of 240, 300 and 500 tasks; baselines include static self-verification, Weaver and V-STaR as selectors on the same pools. Ablations trace the gain to auditable evidence and within-pool ranking, and it persists at matched training-pair counts and without checker-derived labels.

**Not significant.** The SWE-bench Verified gain is not statistically significant, and one-shot training obtains most of the static-pool improvement.

### Limitations and open questions

**Authors' limits.** RVD recovers missed candidates and cannot create absent ones, so it needs pools with headroom and evidence that transfers to later tasks. It does not cover feedback without an auditable signal (for example subjective quality). Each benchmark needs its own evidence policy, validated on development data and frozen before testing. The routing test covers three benchmarks at three budgets and does not support general cost claims.

**My read.** The headline gains are 4 to 5 points over a prompted selector on pools of eight candidates from a small solver; the paper does not test whether a larger solver changes the gap. The evidence policies are hand-written per benchmark. No code link found in the text.

### How to apply

**When:** your agent samples several candidates and an execution or test signal exists after the fact.

**Steps.**
1. Log, for each task, all candidate trajectories and their pass/fail evidence.
2. Compute coverage (any correct), realised accuracy (selected correct) and the gap; if the gap is small, improve the solver instead.
3. Write an evidence policy that labels only when a check covers the committed claim; abstain otherwise.
4. Train a small LoRA selector on within-pool pairs; accept it only if it beats the current selector on a fresh gate slice with a positive paired bootstrap lower bound.
5. Re-measure the gap after each solver update.

**Pitfall.** A gate slice reused many times stops being a fair test; the paper uses each slice once.

**Smallest experiment.** Take 100 tasks, sample 8 candidates from your agent, and report $C$, $R$ and $C-R$ with your current selector; then replay the same pools through a prompted pairwise judge.

Assessment: Try in an experiment. The coverage-versus-selection diagnostic is cheap and useful now, though the distilled-verifier gains are modest and benchmark-specific.

### Connections

Named prior work: Weaver (aggregating weak verifiers; measures the generation-verification gap), V-STaR and LEVER (learned verifiers), and self-evolving systems that revise prompts, memories or agent programs (Reflexion, GEPA and others the paper cites). The difference: tracking $C$ and $R$ across *solver-evolution rounds* with frozen-pool replay, then building selection supervision from retrospective evidence with explicit abstention and a gated update.

**Connections.** Idea 4 (OfficeRL) and idea 8 (Rosetta) build exact execution verifiers; this idea is the case where a learned selector must be distilled from such evidence. Idea 9 (skills) is an example of a self-evolving artifact whose value is hard to attribute without a controlled comparison. It is an alternative to spending the same budget on more solver evolution, and it combines with it.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [When Solver Progress Outruns Selection in Self-Evolving Agents](https://arxiv.org/abs/2612.12902) — Over ten GEPA solver-evolution rounds on AppWorld the oracle-coverage-minus-realised-accuracy gap widened from 8.7 to 23.8 points, and on frozen candidate pools a distilled 38M LoRA selector beat a pairwise prompted selector by 4.7 points (AppWorld) and 4.1 (LiveCodeBench) without changing coverage, while the SWE-bench Verified gain was not significant.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-11: +relation alternative-to AG-20261211-07.
- 2026-12-10: created from bulletin 2026-12-10 (#10).
