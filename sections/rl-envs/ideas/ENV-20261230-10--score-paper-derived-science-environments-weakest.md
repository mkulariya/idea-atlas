---
id: ENV-20261230-10
title: Score paper-derived science environments by their weakest metric, gated by validity
tldr: Compiling papers into offline science tasks with deterministic verifiers, it scores each metric from a trivial baseline to just past the paper's value, takes the minimum, and zeroes invalid outputs.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: method
tags: [rlvr, verifier, reward-hacking, reward-shaping, task-synthesis, long-horizon-agents]
aliases: [SciEnv-Paper, bottleneck score, min aggregation, validity-gated reward, paper-anchored metric reward]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 4, actionability: 4, surprise: 3}
power: 75
evidence: C
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.43247', title: 'SciEnv-Paper: Scaling Verifiable Scientific Environments from 10K+ Top-Tier Papers with Paired Code and Data', role: origin}
related:
- {id: ENV-20261214-06, rel: alternative-to}
superseded_by: null
---

## Summary

RLVR worked for math and code because answers can be checked automatically, but scientific agents lack that: real research means noisy data, domain software and approximately right results, and existing science suites are small, hand-built or graded by LLM judges. SciEnv-Paper screens 61,798 Nature-, Science- and Cell-family articles that link code or data, and converts 10,276 of them into tasks across 8 macro-disciplines using 56 pre-compiled open-source discipline images with open-source substitutes for licensed tools. Tasks withhold the method, author code and derived tables, the solver runs in a no-network container, and a physically separate verifier container scores outputs deterministically with zero LLM calls. Each metric is normalized between a trivial baseline (score 0) and a target slightly beyond the paper's value, so reproducing the paper scores in [0.8, 1.0] and headroom remains. The total reward is the minimum over metrics and over experiments or regimes, multiplied by a validity indicator that zeroes missing or contract-violating deliverables, so an agent cannot skip a hard part and still collect a good mean. The authors report 3,391 dual-container environments, 99.5% needing no packages beyond the base image, 83.9% refined through Reviewer-repair, 56.1 s median verification with zero LLM calls, and rollouts of median 61 tool calls and 72.6 minutes under a uniform harness. Use the reward pattern for any agent task with numeric outcomes where a trivial baseline and a reference result can be defined; the caveats are that no RL training run is reported, the infrastructure is heavy (229.4 GiB of inputs, hour-long rollouts), memorization of published papers cannot be blocked, and min aggregation makes early RL reward sparse and harsh.

## Detail

### Problem

RLVR (reinforcement learning with verifiable rewards) worked for math and code because answers can be checked automatically. Scientific agents lack that: real research means noisy data, domain software and results that are only approximately right. Existing science suites are either small and hand-built (the paper counts 4-113 tasks for expert-built suites), or they scale by grading text plans, using LLM judges or dropping execution, which invites reward hacking. Averaging scores across several experiments adds another hack: the agent can skip hard parts and still collect a decent mean.

### Mechanism

**RLVR.** RL where the reward comes from a programmatic check (unit tests, exact answers) rather than a learned or LLM judge.

**Air-gapped container.** A sandbox with no network access (net=none), so the agent cannot look up the paper or its code.

**Bottleneck (min) aggregation.** The total score is the lowest of several sub-scores, so every part must be done well.

1. **Curate.** Screen 61,798 Nature-, Science- and Cell-family articles that link code or data for single-node feasibility and claim-level asset completeness: 10,276 convertible papers across 8 macro-disciplines and 56 subdisciplines, 157,680 downloaded files.
2. **Shared base images.** 56 pre-compiled open-source discipline images, with open-source substitutes for licensed tools (MATLAB → GNU Octave; VASP/COMSOL → Quantum ESPRESSO/FEniCS).
3. **Four-role synthesis loop.** A read-only Planner, a Writer, a Reviewer applying 25 audit rules, and offline QA that confirms an empty submission scores 0 and the author's solution scores high. Tasks withhold methods, author code and derived tables.
4. **Isolation.** The solver runs in a no-network container; a physically separate verifier container scores outputs; four layers of anti-leakage.
5. **Reward.** Each metric is normalized between a trivial-baseline value $v_{\text{starter}}$ (score 0) and a target slightly beyond the paper's value $v_{\text{paper}}$. For higher-is-better metrics:

$$\text{sota}=\min\big(v_{\text{paper}}+a(v_{\text{paper}}-v_{\text{starter}}),\,B_{\text{upper}}\big),\qquad s=\mathrm{clip}\Big(\frac{x-v_{\text{starter}}}{\text{sota}-v_{\text{starter}}},0,1\Big),$$

with $x$ the agent's value, $B_{\text{upper}}$ the metric's theoretical maximum and $a\in(0.1,0.25]$. Reproducing the paper scores in $[1/(1+a),1]\subseteq[0.8,1.0]$ (0.8333 at $a=0.2$), leaving headroom to beat it and tolerance for seed noise. Then

$$S_k=\min_m s_{k,m},\qquad S_{\text{total}}=\mathbb{I}_{\text{valid}}\cdot\min_k S_k,$$

where $k$ indexes experiments or regimes, $m$ metrics within one, and $\mathbb{I}_{\text{valid}}$ zeroes the score for missing or contract-violating deliverables. Per-experiment averaging is allowed only when the Reviewer approves it.

### Why it works

Three choices close the usual hacking routes. Anchoring 0 at a trivial baseline and about 0.8 at the paper makes scores comparable across fields and makes doing nothing worth nothing. Min-aggregation removes the incentive to sacrifice hard or noisy regimes, which arithmetic averaging rewards. Air-gapping plus separate verifier containers stop lookup of the paper or tampering with the grader, and deterministic scoring removes judge bias. The authors' own example: ARI = 1.00 maps to 1.00 and AUROC = 0.914 maps to 0.833, giving a total reward of 0.833 (the weaker metric decides).

### Evidence

The authors report:
- 3,391 dual-container environments across 8 macro-disciplines and 55 subdisciplines, 92.2% outside information sciences, 229.4 GiB of primary inputs; 99.5% need no extra packages beyond the base image; 83.9% went through closed-loop Reviewer-repair refinement across 3,390 traced builds.
- Rollouts under a uniform harness: median 61 tool calls, 152.8k trajectory tokens and 72.6 minutes of active execution per task.
- Verification: median 56.1 s, zero LLM calls.
- Task difficulty is profiled with multi-run evaluations of one agent model (Sage-S2.1-Flash), binned as hard (mean < 0.3), medium and easy (> 0.8).
- The paper describes diagnostic comparisons of isolation against unisolated and closed-book controls and of bottleneck scoring against binary and mean aggregation; I did not extract those numbers.

No RL training run on these environments is reported in what I read, so the claim that they work for RLVR is about the reward's properties, not demonstrated policy gains.

### Limitations and open questions

Heavy infrastructure (56 images, 229 GiB data, hour-long rollouts), so few teams can reproduce it end to end. Memorization of published papers in model weights cannot be blocked by isolation, as the authors acknowledge. Open-source substitutes may shift numerical results. Min aggregation makes the reward sparse and harsh: one weak metric zeroes progress elsewhere, which can stall early RL. Difficulty is profiled with one agent model.

My read: the reward formula is the transferable part. The corpus is valuable if released, but its RL usefulness is not yet shown.

### How to apply

Use the reward pattern for any agent task with numeric outcomes (data analysis, simulation, ML training tasks).

1. For each metric, define a trivial baseline value (score 0) and a reference value (score about 0.83 with $a=0.2$), clipped at the theoretical bound.
2. Aggregate with min across required experiments; allow means only where sub-metrics are genuinely complementary.
3. Gate on a validity contract (files present, formats correct).
4. Run the verifier in a separate container with no shared filesystem write access.

**Smallest experiment:** take 10 of your analysis tasks, score past agent runs with mean versus min-anchored rewards, and inspect the runs where the two disagree most. If the mean rewards runs that skipped a required part, switch.

Assessment: Watch. A sound, reusable reward design and a large corpus, but RL gains on it are not yet demonstrated and the infrastructure is heavy.

### Connections

Paper-to-task pipelines exist for ML papers (replication benchmarks) and smaller hybrid-graded science suites (NatureBench with 90 tasks is cited). The differences are scale across non-AI sciences, blind offline tasks that withhold the method, physically separated deterministic verifiers, and the paper-anchored continuous reward with validity gating and min aggregation, which is a reusable reward-design pattern.

**Connections:** It is the deterministic-verifier alternative to idea 2's learned rubric verifier and idea 6's process rubric judge: where results are numeric, prefer anchored metric rewards. The min-aggregation logic parallels idea 6's per-key averaging; both remove the payoff for gaming easy parts. The validity gate echoes idea 4's feasibility-first principle: invalid outputs get no partial credit.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [SciEnv-Paper: Scaling Verifiable Scientific Environments from 10K+ Top-Tier Papers with Paired Code and Data](https://arxiv.org/abs/2612.43247) — SciEnv-Paper compiled 10,276 convertible papers into 3,391 dual-container offline science environments (8 macro-disciplines) with deterministic zero-LLM-call verifiers, scoring each metric between a trivial baseline (0) and slightly beyond the paper's value (0.8-1.0) and taking the min across metrics behind a validity gate; no RL training run is reported.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#10).
