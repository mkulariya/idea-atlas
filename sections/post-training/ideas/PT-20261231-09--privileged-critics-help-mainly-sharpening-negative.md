---
id: PT-20261231-09
title: Privileged critics help mainly by sharpening negative feedback on failed attempts
tldr: Replaying the same rollouts under standard and privileged critics shows the gain is mostly a per-trajectory advantage offset, pushing failed attempts down harder and raising within-task ranking accuracy more than explained variance.
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: finding
tags: [credit-assignment, agent-rl, privileged-information, long-horizon-agents]
aliases: [privileged critic replay analysis, failure share of gradient, within-task ranking accuracy, per-trajectory advantage shift]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 3, generality: 3, actionability: 4, surprise: 3}
power: 62
evidence: C
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.46772', title: A Deep Dive into Privileged Critics for Agentic RL, role: origin}
related:
- {id: PT-20261231-02, rel: builds-on}
superseded_by: null
---

## Summary

Critic quality is usually judged by explained variance, with better value estimates assumed to help by reducing variance; this analysis isolates a different pathway for privileged critics in long-horizon agent RL. The authors fix the actor and its rollouts at step 150 in three domains, score the same trajectories with a standard and a privileged critic, and decompose the advantage change into a trajectory mean and within-trajectory variation. Trajectory-mean shifts explain 76.2% (Work General), 83.5% (Code) and 76.5% (Terminal) of the mean squared change in raw advantages, so the effect is mostly a per-trajectory offset that pushes the average log-probability of a whole rollout up or down. In gradient replay before any optimizer step, the zero-reward share of the batch gradient projection rises from 61.51% to 83.54% (Work General), 58.44% to 85.27% (Code) and 72.73% to 95.93% (Terminal), with the mean gradient norm of failed attempts up 28.5% in Code and 35.1% in Terminal while gradients on successful attempts weaken. Within-task ranking accuracy rises from 63.5% to 78.4% over 384 pairs, and Code shows the smallest EV gain (+0.0129) but the largest ranking gain (+21.9 points); larger EV gains did not translate into larger reward gains. Use the two diagnostics on their own: log the share of batch gradient from zero-reward rollouts and add within-task ranking accuracy to critic dashboards. The main caveat is that the link from gradient share to better policies is correlational, from one model, one PPO configuration and one checkpoint per domain, so the causal claim needs an intervention such as reweighting failed attempts by a constant factor.

## Detail

### Problem

Critic quality is usually judged by explained variance, and better value estimates are assumed to help because they reduce variance. This paper shows a different and more specific pathway in long-horizon agent RL: the useful change is in *how much each failed trajectory is pushed down*. That changes what you should monitor (per-trajectory advantage shifts, failure share of the gradient, within-task ranking) and suggests why some critic improvements raise EV without raising reward.

### Mechanism

With one terminal reward $R$ and $\gamma=\lambda=1$, the PPO advantage of token $t$ is $\hat A_t = R - v_t$, where $v_t$ is the critic's prediction before that token (see idea 2). The **policy gradient** for a rollout $i$ averages $\hat A_{it}\, s_{it}$ over its tokens, with $s_{it} = \nabla_\theta \log \pi_\theta(a_{it}\mid h_{it})$ the **score function** (the gradient of the log-probability of the sampled token). A **zero-reward attempt** is a failed rollout ($R=0$). **Explained variance (EV)** measures how much reward variance the critic predicts.

1. **Fix the actor and trajectories.** Take rollouts sampled by the standard-PPO actor at step 150 in each domain, without filtering by reward.
2. **Score them with both critics.** Since the reward is the same, the change in advantage is $d_{it} = \hat A^{\mathrm{priv}}_{it} - \hat A^{\mathrm{std}}_{it} = v^{\mathrm{std}}_{it} - v^{\mathrm{priv}}_{it}$.
3. **Decompose** $d_{it} = \bar d_i + (d_{it} - \bar d_i)$ into the trajectory mean $\bar d_i$ and within-trajectory variation. The mean part changes the gradient by $\bar d_i\, \bar s_i$, which pushes the average log-probability of the whole trajectory up (if $\bar d_i > 0$) or down (if negative).
4. **Gradient replay.** Before any optimizer step, compute each rollout's projection on the batch gradient and the share contributed by zero-reward attempts, under each critic.
5. **Ranking test.** For 128 pairs of attempts at the same task per domain, check whether the critic scores the higher-reward attempt higher (at the final turn, at a matched turn, and averaged over tokens).

### Why it works

The authors' account: on a failed attempt $R = 0$, so $\hat A_t = -v_t$, and the higher value estimates the privileged critic assigns along those trajectories give their tokens more negative weights (their Equation 10). Stronger negative feedback may discourage the actor from repeating unsuccessful strategies and leave more probability mass for alternatives. They connect this to prior findings in math reasoning that penalizing incorrect responses redistributes probability mass toward other plausible solutions and encourages exploration, and they word the causal claim cautiously ("may").

My read: a critic that can see what the grader checks recognizes partial progress toward the criteria, so it rates promising-but-failed attempts higher mid-trajectory and the failure is then penalized more sharply. This is a hypothesis, not something the paper tests.

### Evidence

Step-150 checkpoints, three domains (Section 5.3, Figure 8, Table 5):

- Shifts in trajectory means explain 76.2% (Work General), 83.5% (Code) and 76.5% (Terminal) of the mean squared change in raw advantages.

| Domain | Zero-reward share of gradient projection, standard → privileged |
|---|---|
| Work General | 61.51% → 83.54% |
| Code | 58.44% → 85.27% |
| Terminal | 72.73% → 95.93% |

- In Code and Terminal the share rises in every replay batch; the mean gradient norm of failed attempts rises by 28.5% (Code) and 35.1% (Terminal), while gradients on successful attempts weaken.
- Within-task ranking accuracy (mean over tokens) rises from 63.5% to 78.4% across 384 pairs. Code has the smallest EV gain (+0.0129) but the largest ranking gain (+21.9 points).
- Larger EV gains did not translate into larger reward gains: the EV gain in Work General is nearly three times that in Code, yet its training-reward gain is smaller.

### Limitations and open questions

One model, one PPO configuration, one checkpoint per domain for replay; the link from gradient share to better policies is correlational. The decomposition uses raw (unnormalized) advantages at the first step of an update, when clipping is inactive.

My read: the diagnostic metrics (failure share of gradient, within-task ranking) are useful on their own, whatever the mechanism. The specific claim that negative feedback causes the gains needs an intervention, such as reweighting failed attempts in standard PPO and checking whether that recovers the improvement.

### How to apply

1. Add within-task ranking accuracy of your critic to training dashboards: sample pairs of attempts at the same task and check ordering.
2. Log the share of the batch gradient from zero-reward rollouts; a sudden drop means you are losing negative signal.
3. When comparing critic variants, replay the same trajectories under both and decompose advantage changes into trajectory-mean and within-trajectory parts.

**Smallest experiment:** in an existing PPO run, upweight advantages of failed rollouts by a constant factor (for example 1.3) and compare against a privileged critic. If the simple reweighting matches it, you have learned the mechanism cheaply.

Assessment: Watch. A useful diagnostic lens with clean replay numbers, but the causal story still needs an intervention.

### Connections

Prior critic work (VAPO pretraining, BPCO bounded critics, SP3O against value flattening, EVPO switching on EV) focuses on how critics are trained or used. This analysis isolates *how a change in critic input changes the actor's signal*, and finds the effect is mostly a per-trajectory offset that amplifies negative feedback. It also argues that within-task ranking accuracy is a better critic diagnostic than EV.

**Connections:** idea 2 is the method this analysis explains. Idea 8 shows why it matters: a curriculum with few failures loses exactly this signal. Idea 3 adds a caution: in noisy-outcome domains a "failure" label can itself be wrong, and amplifying it would amplify the error.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [A Deep Dive into Privileged Critics for Agentic RL](https://arxiv.org/abs/2612.46772) — Replaying step-150 rollouts under standard and privileged critics showed trajectory-mean shifts explain 76.2-83.5% of the mean squared advantage change, the zero-reward share of the batch gradient projection rose to 83.54% (Work General), 85.27% (Code) and 95.93% (Terminal), and within-task ranking accuracy rose from 63.5% to 78.4% over 384 pairs while EV gains did not track reward gains.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#9).
