---
id: PT-20261207-08
title: RLVR raises agent win rates, but better trajectories are only slightly more reliable
tldr: Across four environments RLVR-trained text and visual agents succeed more, yet within a checkpoint success barely predicts judged trace reliability, and reliability declines with turn position, so successful traces are weak oversight evidence.
section: post-training
also_in: []
subtopic: reasoning-training
type: finding
tags: [rlvr, agent-rl, agent-evaluation, monitorability, long-horizon-agents]
aliases: [RLVR trace reliability analysis, turn-level reasoning reliability tracking, TracerIgor]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 3, generality: 3, actionability: 4, surprise: 3}
power: 62
evidence: C
first_seen: '2026-12-07'
last_updated: '2026-12-07'
sources:
- {arxiv: '2612.06002', title: 'RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably', role: origin}
related: []
superseded_by: null
---

## Summary

Teams use an agent's reasoning traces for debugging, human auditing and training-time oversight, and assume that an agent which succeeds more often also reasons more reliably. This paper trains Qwen2.5-3B and 7B text agents and a Qwen2.5-VL-3B visual agent with RLVR across ALFWorld, ScienceWorld, Sokoban and Navigation, collects multi-turn trajectories at periodic checkpoints, splits each response into trace and executable action, and has a post-hoc judge label every turn on grounding, action coherence and temporal consistency, with the judge outside the RL objective. Average judged reliability rises with training success, but within a checkpoint the length-controlled correlation between success and reliability is generally weak and oscillates rather than strengthening. Length dominates: in ALFWorld trajectory length correlates negatively with success (mean rho = -0.68). Within trajectories reliability declines with turn position, most for temporal consistency in the long-horizon agent (ALFWorld mean rho = -0.27), while Sokoban's steepest decline is in grounding (-0.18) and Navigation's in action coherence (-0.21). Attention and uncertainty features shift over training but rarely separate more from less reliable traces, and the most common audited failure is acting on state claims that are unsupported, stale or contradicted by recent feedback. Use this when you plan to rely on traces for oversight: log per-turn grounding checks and do not treat trace plausibility as a success proxy, with the caveats of small models, four environments, an LLM judge and a correlational design.

## Detail

### Problem

Reasoning traces are used for debugging, human auditing and training-time oversight. Teams assume that if RLVR (reinforcement learning from verifiable rewards, where the reward is a checkable outcome such as task success) makes an agent succeed more, its visible reasoning must also have become more trustworthy. If not, traces from successful runs cannot be treated as evidence that the agent understood the situation.

### Mechanism

**Reasoning trace.** The visible text the agent produces before each action.

**Three rubrics.** Grounding: is the trace anchored in the current observation? Action coherence: does the trace support the chosen action? Temporal consistency: is it consistent with interaction history?

**Spearman correlation $\rho$.** Rank correlation between two quantities.

**Length control.** Partialling out trajectory length, since failed episodes run to the turn cap.

1. Train Qwen2.5-3B and 7B text agents and a Qwen2.5-VL-3B visual agent with RLVR across four environments (ALFWorld, ScienceWorld, Sokoban, Navigation).
2. At periodic checkpoints collect multi-turn trajectories, split each response into trace and executable action.
3. A post-hoc judge assigns a binary label per turn for each rubric; the judge is not part of the RL objective. A trajectory score aggregates the turn labels.
4. Relate success, judged reliability and internals (attention allocation, uncertainty) at three levels: across checkpoints, within a checkpoint, and across turns within a trajectory.
5. Audit 34,436 judged text-agent turns and 3,524 judged visual-agent turns for recurring failure patterns.

### Why it works

The paper does not offer a causal explanation. It documents that outcome reward does not directly reward faithful state tracking. Qualitatively, after failed actions agents retain stale or unsupported beliefs about task state, so later traces are locally coherent but start from faulty premises. My read: outcome-only RLVR gives no gradient for the quality of intermediate beliefs, so reliability only improves as a side effect of learning the task.

### Evidence

Authors report: within-checkpoint length-controlled correlations between success and reliability are generally weak and oscillate rather than strengthening. Length is dominant: in ALFWorld trajectory length correlates negatively with success ($\bar\rho=-0.68$). Within trajectories, reliability declines with turn position; temporal consistency decays most in long-horizon agents (ALFWorld $\bar\rho_{\text{within}}=-0.27$), while Sokoban's steepest decline is in grounding ($-0.18$) and Navigation's in action coherence ($-0.21$). Attention and uncertainty features shift over training but rarely separate more from less reliable traces. The most common audit pattern is acting on state claims that are unsupported, stale, or contradicted by recent feedback.

### Limitations and open questions

Small Qwen2.5 models, four environments, an LLM judge for reliability (judge bias and noise are possible), correlational design. I skimmed the appendices.

My read: the weak within-checkpoint association could partly reflect judge noise, so the effect size claims are less secure than the direction.

### How to apply

**When:** you plan to use traces for oversight of an RL-trained agent.

**Steps:** log per-turn grounding checks against the actual observation; track reliability by turn position; do not use trace plausibility as a success proxy.

**Smallest experiment:** judge 200 successful and 200 failed trajectories for grounding at each turn and compare.

Assessment: Watch. Useful caution from a correlational study with a judge-based metric on small models.

### Connections

Prior work on CoT faithfulness and monitorability under RLVR mostly studies single responses. This extends to turn-level, multi-turn trajectories and links reliability to training progress.

**Connections.** Idea 7 (acting on a result it flagged) and idea 5 (forecasts before acting) address the same gap between stated belief and action. Idea 3 shows outcome-only rewards can reinforce unwanted behaviour.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably](https://arxiv.org/abs/2612.06002) — Tracking LLM-judged per-turn trace reliability across RLVR checkpoints of 3B/7B text and 3B visual agents in four environments, the paper finds success rises while within-checkpoint length-controlled success-reliability correlations stay weak, trajectory length correlates with success at mean rho = -0.68 in ALFWorld, and within-trajectory reliability decays with turn position (temporal consistency -0.27 in ALFWorld), over 34,436 audited text-agent turns.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-07: created from bulletin 2026-12-07 (#8).
