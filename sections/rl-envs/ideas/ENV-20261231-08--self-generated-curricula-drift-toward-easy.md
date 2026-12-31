---
id: ENV-20261231-08
title: Self-generated curricula drift toward easy tasks while pass rates look healthy
tldr: In proposer-solver self-play RL, pass rates can rise while the curriculum drifts toward all-pass tasks; tracking the mixed-outcome share per round reveals the lost gradient.
section: rl-envs
also_in: []
subtopic: curricula-open-endedness
type: failure-mode
tags: [rlvr, difficulty-labels, agent-rl, self-improvement, verifier, reward-shaping]
aliases: [curriculum drift, mixed-outcome share, proposer-solver RL drift]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 3, generality: 4, actionability: 5, surprise: 4}
power: 73
evidence: C
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.46397', title: Continual Self-Improvement for Personal Agents, role: origin}
related:
- {id: ENV-20261207-04, rel: alternative-to}
superseded_by: null
---

## Summary

Data-free self-play loops, where a model proposes and solves its own tasks, are usually monitored by training reward or solver pass rate, yet those curves can rise while the learning signal disappears. In GRPO, a task contributes nothing when all rollouts in its group tie, so all-solved and all-failed tasks carry zero advantage, and nothing in the proposer-solver loop forces difficulty to rise because easy tasks are cheaper to verify. The authors propose tracking, per round, the share of verified tasks with 8 recorded outcomes that are all-solved, partly mixed and none solved, and separating three explanations of a rising pass rate: solver improvement, an easier proposed curriculum, or a lenient verifier. In historical runs of one system, all-solved tasks rose from 34.2% to 55.3% of the pool while mixed-outcome tasks fell from 55.3% to 32.1% (at 4B), and at 8B all-solved tasks went from 24.7% to 57.8%; the same 4B run improved MATH500 and OlympiadBench while MinervaMath and HumanEval declined. Two evaluations of the same starting weights differed by 0.50 points on average and by 1.77 points on AIME'24, more than one run's 1.66-point AIME gain, so benchmark deltas below that noise should be treated as zero. Use the outcome-share plot, the noise measurement and a verifier spot-check on all-pass tasks in any auto-curriculum or generated-environment RL loop; the counter-measures the final system adds (a difficulty reward peaked at 20% success, a novelty multiplier, an eligibility range on solver successes) are plausible but untested. The main caveat is that the evidence comes from earlier, partly superseded single runs of one system with no controlled comparison, and the categories inherit the verifier's own errors.

## Detail

### Problem

Data-free self-improvement loops are attractive because they need no curated tasks. Their main dashboard is usually training reward or solver pass rate. This paper's failure analysis, unusually candid for a technical report, shows that those curves can look good while the learning signal disappears: tasks solved on all attempts give GRPO no gradient, and the loop can quietly fill up with them. Anyone running proposer-solver RL, auto-generated environments or curriculum learning can hit this.

### Mechanism

In **GRPO**, a task's rollouts are compared with their group mean; if all 8 attempts succeed (or all fail), every advantage is zero and the task contributes nothing. A **mixed-outcome task** has both successes and failures in its group. **KL divergence** to the initial policy is often used as a stopping or penalty signal. **Curriculum drift** is a change in the distribution of training tasks driven by the training loop itself.

This is a documented failure mode with diagnostics, from the same system as idea 4.

1. **Track outcome categories per round.** For each verified task with 8 recorded solver outcomes, bucket into all-solved, 1-3 solved, other mixed, and none solved, and plot shares per round with a five-round moving window.
2. **Separate three explanations** of a rising pass rate: the solver improved, the proposer chose easier tasks, or the verifier accepts incomplete solutions. The authors examine all three in earlier runs.
3. **Measure evaluation noise** by evaluating the same starting weights twice, so benchmark deltas can be compared to it.
4. **Audit sample admission:** count how many trajectories survive batching and filtering per round.
5. **Counter-measures in the final system:** a difficulty reward peaked at 20% success (two of eight), a novelty multiplier, and an eligibility range $[n_{\min}, n_{\max}]$ on solver successes for a task to enter solver training.

### Why it works

The proposer is rewarded for tasks the solver can do, and the solver improves on what the proposer produces; nothing in that loop forces difficulty to rise. Easy tasks are also cheaper to verify and less likely to fail construction, so they are over-represented among accepted tasks. My read: the shifted-Gaussian reward helps by paying almost nothing for six-of-eight tasks (0.186) and nearly full reward for two-of-eight (0.986), but the paper has no ablation that proves it stops drift.

### Evidence

From the authors' historical runs (Section 4, Figure 6, Table 5):

- Run B (4B): tasks solved on all eight attempts rose from 34.2% (rounds 1-5) to 55.3% (rounds 26-30), while tasks solved on one to three attempts fell from 8.8% to 4.6%. Mixed-outcome tasks, the only ones carrying gradient, fell from 55.3% (252 of 456) to 32.1% (175 of 546), then recovered to 41.8% by rounds 36-40.
- In the same run, MATH500 and OlympiadBench improved while MinervaMath and HumanEval declined.
- Run A: mean over twelve benchmarks rose from 68.16 to 68.89, yet HumanEval+ fell from 73.17 to 71.95. Two evaluations of the same starting weights differed by 0.50 points on average and by 1.77 points on AIME'24, more than Run A's 1.66-point AIME gain.
- At 8B, all-solved share rose from 24.7% (round 1) to 57.8% (round 16); at 14B it fell then rose to 50.5%.
- Batching dropped whole groups: at 8B only 72 of 238 trajectories (30.3%) were kept in round 11.

### Limitations and open questions

Evidence comes from earlier, partly superseded runs of one system, single runs per configuration, and no controlled comparison of counter-measures. The categories depend on the verifier's correctness, which is itself uncertain.

My read: the value is in the diagnostics, not the cure. The cure (shifted difficulty reward plus eligibility range) is plausible but unproven.

### How to apply

For any self-play, auto-curriculum or generated-environment RL loop:

1. Plot per round the share of tasks that are all-pass, all-fail and mixed. Alert if mixed falls below about 40%.
2. Evaluate your starting checkpoint twice before training and treat deltas below that noise as zero.
3. Spot-check verifiers on all-pass tasks for leniency.
4. Count trajectories dropped by batching and length filters.
5. Pay proposers for tasks below 50% success, not at it.

**Smallest experiment:** add the outcome-share plot to your existing run logs and look back over the last run; it costs nothing and tells you whether your reward curve meant anything.

Assessment: Adopt now. The monitoring is free and catches a failure that reward curves hide.

### Connections

Zero-advantage groups in GRPO and the need for difficulty filtering are well known (several RLVR recipes filter all-correct and all-wrong prompts). New here is a longitudinal record of how a self-generated curriculum itself drifts, with numbers on the mixed-outcome share and an explicit comparison of benchmark deltas against measured evaluation noise.

**Connections:** idea 4 is the construction method of the same loop. Idea 9 says that failed attempts carry much of the useful gradient in PPO; a curriculum with no failures removes it. Idea 1's lenient-label problem is one of the three explanations for a rising pass rate here.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [Continual Self-Improvement for Personal Agents](https://arxiv.org/abs/2612.46397) — Historical self-play runs showed all-solved tasks rising from 34.2% to 55.3% of the pool while mixed-outcome tasks fell from 55.3% to 32.1%, and evaluation noise of 1.77 points on AIME'24 exceeded a run's 1.66-point AIME gain.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#8).
