---
id: PT-20261231-02
title: Give the PPO critic the grader's rubric, tests or verification script
tldr: Feeding the PPO critic the rubric, tests or verification script that computes the terminal reward, while the actor sees only its history, raises five agent benchmarks and cuts rollouts to target 10-19%.
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: method
tags: [privileged-information, agent-rl, credit-assignment, long-horizon-agents, rlvr]
aliases: [privileged critic, PrivilegedPPO, asymmetric critic with evaluation criteria, grader-aware critic]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 66
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.46772', title: A Deep Dive into Privileged Critics for Agentic RL, role: origin}
related:
- {id: PT-20261210-07, rel: alternative-to}
- {id: PT-20261125-09, rel: alternative-to}
- {id: PT-20261231-09, rel: extended-by}
superseded_by: null
---

## Summary

Long-horizon agents are usually trained with one reward at the end, and PPO's per-token feedback then depends on a critic that must guess from the interaction history whether the agent is on track — but the prompt rarely says how the result will be graded. This paper trains the critic as V(h_t, z), where z is the evaluation criteria already in the task definition (grading rubric, test command and test patch, or verification script), while the actor never sees z at training or deployment. Advantages stay standard: A_t = R - V(h_t, z), with the reward and everything else fixed. With the same 9B model, reward and rollout budget, five agent benchmarks rose 0.76 to 3.37 points over Standard PPO (JobBench +3.02, Terminal-Bench 2.1 +3.37, SWE-bench Pro 46.2 to 47.6) and rollouts to Standard PPO's reward target fell 10.37-18.71%. Critic explained variance rose only 0.013-0.048 while within-task ranking accuracy went from 63.5% to 78.4%, which the authors use to argue EV is a poor measure of critic quality. Use it whenever you train an agent with PPO or any actor-critic and the environment already has a grader, appending the spec to the critic input only and ensuring it does not reveal this rollout's verdict. The main caveat: one model size, one configuration and one run per method per domain, no seeds or confidence intervals, so gains of about one point may be noise.

## Detail

### Problem

Long-horizon agents (knowledge work, coding, terminal tasks) are usually trained with a single reward at the end. GRPO needs several rollouts of each task to compare, and each rollout may involve many slow tool calls; in asynchronous training one slow rollout can stall a whole group. PPO can learn from one rollout per task, but only if its critic can tell, mid-trajectory, whether the agent is on track. From the interaction history alone that is hard: the prompt rarely says how the result will be graded, a patch can pass the agent's own tests and still miss an edge case, and a server can be fully installed and still fail to start. A critic that guesses badly gives the actor noisy per-token feedback.

### Mechanism

**PPO** (proximal policy optimization) trains a policy (the *actor*) with a learned value model (the *critic*) $V(h_t)$ that predicts the expected final reward from history $h_t$. The **advantage** of a token is how much better the outcome was than the critic expected; with discount and **GAE** (generalized advantage estimation) parameters set to 1 and one terminal reward $R$, the advantage of the token at step $t$ is simply $\hat A_t = R - v_t$. **Explained variance (EV)** $= 1 - \mathrm{Var}(R - v_t)/\mathrm{Var}(R)$ measures how much of the reward variation the critic predicts. **Asymmetric actor-critic** methods let the critic see information the actor cannot, because the critic is only used during training.

1. For each training task, take the evaluation criteria $z$ that already exist in the task definition: the grading rubric (Work General), the test command and test patch (Code), or the test command and verification script (Terminal). No new annotation is needed.
2. Train the critic as $V_\phi(h_t, z)$ instead of $V_\phi(h_t)$. The actor $\pi_\theta(a_t\mid h_t)$ is unchanged and never sees $z$, at training or deployment time.
3. Compute advantages exactly as in standard PPO: $\hat A_t^{\mathrm{priv}} = R - V_{\phi_{\mathrm{old}}}(h_t, z)$, where $R\in[0,1]$ is the terminal reward from the same evaluator. The reward itself does not change.
4. Keep everything else fixed. In the paper: separate actor and critic models initialized from MiMo-V2.6-Distill-Qwen-9B, $\gamma=\lambda_{\mathrm{GAE}}=\lambda_{\mathrm{target}}=1$, a critic bounded to $(0,1)$ as in BPCO, and a 10-step critic warm-up. The specification $z$ is fixed before the episode and excludes the evaluator's verdict on the rollout, so the critic is not told the answer.

### Why it works

The authors give a simple argument: if the criteria change the conditional expected reward beyond what the critic's representation of the history captures, the correction $\Delta_t = V_t^{Z} - V_t$ predicts part of the reward that was left unexplained, since $\mathbb{E}[(R - V_t)\Delta_t] = \mathbb{E}[\Delta_t^2] \ge 0$. In plain terms, the critic now knows what the grader checks, so it can judge partial progress ("this requirement is met, that one is not"). Their replay analysis (idea 9) shows that the practical effect is mostly a per-trajectory shift: failed attempts get more negative advantages, so the actor is pushed harder away from what did not work.

### Evidence

Same model, same reward, same rollout budget; only the critic input differs (Table 3, Figures 3-6).

| Benchmark | Gain over Standard PPO |
|---|---|
| JobBench (Work General) | +3.02 |
| OfficeQA Pro v1 | +0.76 |
| SWE-bench Verified | +1.00 |
| SWE-bench Pro | 46.2 → 47.6 (+1.4) |
| Terminal-Bench 2.1 | +3.37 |

Rollouts needed to reach Standard PPO's reward target fell by 13.25% (Work General), 18.71% (Code: 16,128 vs 19,840) and 10.37% (Terminal). Mean critic EV rose by 0.035, 0.013 and 0.048. Within-task ranking accuracy (does the critic score the better of two attempts at the same task higher?) rose from 63.5% to 78.4% over 384 pairs (Table 5). Interestingly, Code had the smallest EV gain but the largest ranking gain (+21.9 points), which the authors use to argue that EV alone is a poor measure of critic quality.

### Limitations and open questions

One model size (9B), one PPO configuration and one training run per method per domain, as the authors state. No seeds or confidence intervals, so gains of about one point (OfficeQA Pro, SWE-bench Verified) may be within run-to-run noise. Critic compute is larger (longer inputs), and the trade-off against rollout savings is not quantified. The comparison is only against Standard PPO; GRPO appears only as a training-reward baseline for Work General.

My read: the idea is nearly free to try and the direction is consistent across all five benchmarks and three domains, which is more convincing than any single number. Treat the size of the gain as unknown until replicated.

### How to apply

Use it whenever you train an agent with PPO (or any actor-critic) and your environment already has a grader: unit tests, rubric, checker script, target state.

1. Append the grader specification to the critic's input only, behind a clear delimiter. Leave the actor prompt untouched.
2. Make sure nothing in $z$ reveals the outcome of this specific rollout (no cached test results).
3. Keep the critic bounded to the reward range and warm it up for a few steps.
4. Track within-task ranking accuracy of the critic, not only EV.

Pitfalls: long test patches can blow up critic context; truncate to the asserted behaviour. **Smallest experiment:** two PPO runs on 200-500 tasks from your environment that differ only in critic input, with the same seed; compare rollouts-to-target and critic ranking accuracy on held-out pairs.

Assessment: Try in an experiment. It costs one change to the critic prompt and showed consistent gains, but rests on single runs at one scale.

### Connections

Asymmetric critics go back at least to Pinto et al. (2017). For LLMs, BPCO and Le Critique gave critics reference answers, solved Sudoku grids or other rollouts; BPCO found that rubrics raised EV without raising reward on single-response tasks, and Wei et al. used grading tests for terminal agents without isolating their effect. This paper isolates evaluation criteria (rubrics, tests, verification scripts) as critic inputs in three long-horizon agent domains with a controlled comparison and an analysis of how advantages change.

**Connections:** idea 9 explains the mechanism (negative feedback on failures). Idea 4's mutation-tested verifiers are exactly the kind of criteria a privileged critic could read. It is an alternative to GRPO's multi-rollout baseline when rollouts are expensive.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [A Deep Dive into Privileged Critics for Agentic RL](https://arxiv.org/abs/2612.46772) — Giving the PPO critic the grading rubric, test patch or verification script while the actor never sees it lifted five agent benchmarks by 0.76-3.37 points over Standard PPO (SWE-bench Pro 46.2 to 47.6), cut rollouts to the standard-PPO reward target by 10.37-18.71%, and raised critic within-task ranking accuracy from 63.5% to 78.4% over 384 pairs.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: Link the companion replay analysis filed as PT-20261231-09, which is the 'idea 9' cited in the text.
- 2026-12-31: +relation extended-by PT-20261231-09.
- 2026-12-31: created from bulletin 2026-12-31 (#2).
