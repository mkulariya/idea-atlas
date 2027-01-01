---
id: PT-20261211-08
title: Drafting the action before choosing it rescues GRPO groups where all rollouts fail
tldr: On a fraction of training rollouts, let the policy draft the action, then re-decide with the draft in context, and train GRPO only on the final action, so all-fail groups become mixed.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, rlvr, credit-assignment, distribution-shift, long-horizon-agents]
aliases: [TRACE, TRajectory Shaping via in-context self-guidance, draft-then-refine action, self-guided rollout]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 78
evidence: B
first_seen: '2026-12-11'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.14890', title: 'One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning', role: origin}
related:
- {id: PT-20261210-07, rel: alternative-to}
- {id: ENV-20261207-04, rel: alternative-to}
- {id: PT-20261211-10, rel: alternative-to}
- {id: PT-20261230-04, rel: alternative-to}
- {id: PT-20270101-05, rel: alternative-to}
superseded_by: null
---

## Summary

GRPO needs a mix of successes and failures within the group of rollouts drawn for a prompt; when every rollout fails they share one reward, every advantage is zero, and the group teaches nothing, which is common on hard multi-turn tool tasks where one early mistake zeroes the reward (about 40% of prompts under plain GRPO in a FrozenLake run). TRACE makes one change to the rollout procedure: at the start of each training trajectory it draws u uniformly and, if u < rho (0.4), the trajectory is guided at every step — the policy first writes a draft action from the observation, then produces the final action with the observation plus its own draft in context, and only the final action is sent to the environment. The trajectory is scored with the task's original terminal reward and GRPO's group-normalised advantage, and the loss covers only final-action tokens with the usual clipped ratio and KL; draft tokens are context only. No teacher, reference solution or step-level labels are used, and at evaluation each action is generated in a single pass with no draft. The authors' argument is that raising per-step success probability p raises the chance a group sees both outcomes, 1 - (1-p)^G - p^G; all-failed prompts fell from about 40% to 25% near step 150 in one FrozenLake run. Evidence: on FrozenLake (5 seeds) final validation is +12.8 absolute points over GRPO (p < 0.01) and still 9.2 points higher under a one-hour budget; on BFCL v4 (40 tasks per split) TRACE solved 21 tasks on each split, 7.5 to 12.5 points over GRPO, and on tau2-Bench Retail scored 50.0 vs 35.0, Telecom 42.5 vs 30.0 and Airline 30.0 vs 15.0. Use it when your GRPO runs on multi-turn tool tasks show many all-fail groups, logging the same-reward fraction, masking the loss to final actions, keeping evaluation single-pass and comparing time-matched rather than step-matched. The main caveats are small evaluation sets with no seed averaging on BFCL or tau2, small and mid-size models, slower steps from drafting, and a train-time context (the draft) that the evaluation policy never sees, tested only through the proposal-free validation.

## Detail

### Problem

With a binary terminal reward, GRPO needs a mix of successes and failures in each group. When all rollouts for a prompt fail, they all get the same reward and zero relative advantage, so the whole group teaches nothing. In multi-turn tool use a single early mistake, such as the wrong tool or a missing argument, is enough to zero the reward, and it is common on hard prompts.

The authors measure it in a FrozenLake run: near step 150 about 40% of prompts under plain GRPO had all 16 rollouts fail.

### Mechanism

**GRPO** estimates each rollout's advantage by normalising its reward within a group of rollouts for the same prompt. If every reward is equal, every advantage is zero.

**RLVR.** RL where the reward is a programmatic check, here task success.

**Rollout.** One sampled trajectory of the agent interacting with the environment over several turns.

**Importance ratio.** The ratio $w_k$ between the current and the sampling policy's probability of token $k$, used in PPO/GRPO clipping.

TRACE (TRajectory Shaping via in-context self-guidance) adds one extra decision step during training only.

1. At the start of each training trajectory draw $u\sim\mathrm{Uniform}(0,1)$ once. If $u<\rho$ the trajectory is "guided" at every step; otherwise it is a normal rollout. The paper uses $\rho=0.4$.
2. On a guided trajectory, at each step the policy first writes a *draft* action from the current observation $o_t$. It then produces the final action conditioned on $o_t$ plus its own draft. Only the final action is sent to the environment.
3. The trajectory is scored with the original terminal reward and GRPO's group-normalised advantage $\hat A_i$.
4. The loss covers only the final-action tokens (mask $m_k$), with the usual clipped ratio and KL penalty. Draft tokens serve as context only.

No teacher, reference solution or step-level labels are used. At evaluation the agent generates each action in a single pass, with no draft.

### Why it works

The authors' argument: a guided step is more likely to produce an action in the set of good actions, which raises the probability $p$ of eventual success. With $G$ independent rollouts and binary rewards, the chance that every rollout fails is $(1-p)^G$ and the chance of seeing both outcomes is $1-(1-p)^G-p^G$, which rises as $p$ rises from a low value. More mixed groups means more non-zero advantages. They back this with the observation that all-failed prompts fell from about 40% to 25% in one FrozenLake run.

My read: this is a reasoned but indirect argument; the action the final step produces is trained on-policy but from a context (the draft) the evaluation policy does not see, a mismatch the authors accept and test only through the proposal-free validation.

### Evidence

**Setup.** Qwen3-0.6B on FrozenLake (Gymnasium), Qwen3-8B on four BFCL v4 sub-benchmarks and on $\tau^2$-Bench, versus vanilla GRPO. Validation uses the same direct-action path for both. Trained on nodes of 8 A6000 GPUs.

**FrozenLake (5 seeds each).** Final validation score +12.8 absolute points over GRPO ($p<0.01$, Welch's t-test). Under a one-hour training budget TRACE was still 9.2 points higher, averaged over five seeds. About 25% of prompts had all 16 rollouts fail under TRACE versus 40% under GRPO near step 150 (one run).

**BFCL v4 (40 tasks per split).** TRACE solved 21 tasks on each split, 7.5 to 12.5 percentage points over GRPO; the largest gain was on Missing Parameter, where GRPO solved 16.

**$\tau^2$-Bench.** Retail 50.0 vs 35.0, Telecom 42.5 vs 30.0, Airline 30.0 vs 15.0.

**Ablation on $\rho$ (3 seeds, FrozenLake, proposal-free validation averaged over checkpoints):** 0.424, 0.447, 0.422, 0.394 for $\rho=0.2, 0.4, 0.6, 1.0$; the final scores at 0.4 and 1.0 were similar (0.620 vs 0.617).

### Limitations and open questions

Small evaluation sets (40 tasks per BFCL split and per $\tau^2$ domain, so one task is 2.5 points), small and mid-size models, and the BFCL and $\tau^2$ rows read from final raw validation points, not averaged over seeds. Drafting makes training slower per step; the authors only claim a win under a one-hour budget on FrozenLake.

My read: the $\tau^2$ gains of 12.5-15 points on 40 tasks are suggestive but within the range that a few tasks flipping could produce. I would want seeds there before trusting the size of the effect.

### How to apply

Reach for it when your GRPO runs show many all-fail groups on multi-turn tool tasks.

1. Log the fraction of prompts whose whole group gets the same reward.
2. Add the draft-then-refine step to a fraction $\rho\approx0.4$ of trajectories in your rollout code. Mask the loss to final-action tokens only.
3. Keep evaluation single-pass.
4. Compare time-matched, not step-matched, since drafting costs time.

Smallest experiment: FrozenLake-style toy or one BFCL split with a 0.6B-8B model, 3 seeds, and report both the all-fail fraction and validation score.

Assessment: Try in an experiment. It is a few lines of rollout code with consistent gains across three task families, although the evaluation sets are small.

### Connections

Closest prior work in the paper: SCoRe, which rewards correcting an initial wrong answer on a second attempt, and Re-ReST, which turns environment feedback on a failed first output into revised self-training examples. In TRACE, the draft is part of an ongoing rollout, only the refined action reaches the environment, and the outcome reward stays the task's own.

My read: this is a small modification of the rollout procedure rather than a new objective, which is exactly why it is cheap to try.

**Connections:** idea 10 (EvoHint) tackles the same zero-signal-group problem with a second model; idea 3 adds on-policy teaching signals on top of GRPO too; all three keep the outcome reward.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning](https://arxiv.org/abs/2612.14890) — Guiding a rho=0.4 fraction of training trajectories through a draft-then-final action step with GRPO loss on final tokens only raises FrozenLake final validation 12.8 points over GRPO (5 seeds) and BFCL v4 by 7.5-12.5 points, with tau2-Bench 50.0 vs 35.0 on Retail; all-fail prompts drop from about 40% to 25%.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation alternative-to PT-20270101-05.
- 2026-12-30: +relation alternative-to PT-20261230-04.
- 2026-12-11: +relation alternative-to PT-20261211-10.
- 2026-12-11: created from bulletin 2026-12-11 (#8).
