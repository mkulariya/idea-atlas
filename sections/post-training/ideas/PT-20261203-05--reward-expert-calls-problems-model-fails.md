---
id: PT-20261203-05
title: Reward expert calls on problems the model fails alone, penalise them where it succeeds
tldr: Estimating each problem's difficulty from the model's own no-tool rollouts and flipping the sign of the expert-call reward makes delegation track difficulty, lifting AIME-2025 accuracy 5.0 points over DA-GRPO at the same call rate.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [rlvr, reward-shaping, difficulty-labels, model-routing, cost-reduction, agent-rl]
aliases: [difficulty-aware delegation RL, difficulty-conditioned expert-call reward, solve-rate-shaped call reward]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 3, leverage: 4, novelty: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-03'
sources:
- {arxiv: '2612.01473', title: 'Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence', role: origin}
related:
- {id: AG-20261126-02, rel: alternative-to}
- {id: AG-20261127-07, rel: alternative-to}
superseded_by: null
---

## Summary

A local-first agent that escalates to a stronger cloud model needs to know where its own competence ends, but the usual training signal counts every expert call as a cost, so a call can only lower the reward and the model learns to stay cautious even on problems it cannot solve alone. The paper shapes the reward of a GRPO-trained orchestrator (Qwen3-4B-Instruct-2507) by an online difficulty estimate: p_solve is the fraction of the same prompt's no-tool rollouts in the group that are correct, and a correct delegated rollout earns 1 - alpha*p_solve + beta*(1-p_solve) with alpha=0.25 and beta=0.50, so a call pays only when p_solve is below 2/3. Expert tokens are masked from the loss so the orchestrator cannot learn to imitate the expert, incorrect rollouts get no shaping, and training is RL only on about 180K problems with 8 rollouts per problem. On AIME-2025 (no-expert accuracy 0.49, always-expert 0.78) it delegates 31.9% of problems and reaches 72.3% accuracy, 5.0 points above DA-GRPO at a similar delegation rate while calling the expert less than half as often on easy problems. On GPQA it delegates 20.4% at 68.3% accuracy, the best of the compared methods, and on never-trained Claw-Eval it scores 57.0% while escalating 10.7% of tasks. Use it when a small model can call a stronger model as a tool and the aim is fewer expert calls without losing accuracy, reporting accuracy against delegation rate with Random and Oracle curves rather than accuracy alone. Caveats: training is on single-turn reasoning problems with one multi-turn benchmark and a different 120B expert, the Oracle bound is computed from the untrained orchestrator so exceeding it mixes better routing with a stronger model, and the cost metric counts only expert tokens.

Assessment: the mechanism is a one-line reward change with a clear incentive story, and the difficulty estimate comes from the model's own rollouts so it tracks training; the noisy 8-rollout estimate is not analysed in what was read.

## Detail

### Problem

A local-first agent setup runs a small model on-device and escalates to a stronger cloud model only when needed, saving cost, latency and data exposure. That requires the small model to know where its competence ends. The common training signal treats every expert call as a cost, so a call can only lower the reward, even on problems the local model cannot solve alone. The model then learns to be cautious about the expert, including on hard problems where it should call.

### Mechanism

**GRPO** (Group Relative Policy Optimization) samples a group of rollouts per prompt and updates the policy using each rollout's reward relative to the group. A **rollout** is one sampled attempt, here including any expert calls. The **expert** is a stronger model exposed to the orchestrator as a tool: its response is appended to the orchestrator's context.

**Delegation rate** $p$ is the fraction of problems on which the orchestrator consults the expert at least once. **No-expert accuracy** $a_0$ is the base orchestrator's accuracy with the expert disabled; **always-expert accuracy** $a_1$ is accuracy when the expert answers every problem.

**Reward.** For each rollout $i$, with $p_{\mathrm{solve}}$ the fraction of the same prompt's no-tool rollouts in the group that are correct (an online difficulty estimate):

$$ r_i = \begin{cases} 0 & \text{incorrect} \\ 1 & \text{correct, no expert call} \\ 1 - \alpha\, p_{\mathrm{solve}} + \beta\,(1-p_{\mathrm{solve}}) & \text{correct, with expert call} \end{cases} $$

with $\alpha = 0.25$ and $\beta = 0.50$. A correct delegated rollout beats a correct direct one only when $p_{\mathrm{solve}} < \beta/(\alpha+\beta)$, which is 2/3 with these values. Incorrect rollouts get no shaping. The expert's tokens are masked from the loss so the orchestrator cannot learn to imitate the expert; only its own decision tokens are updated.

**Setup.** Orchestrator Qwen3-4B-Instruct-2507; expert GPT-OSS-20B at medium reasoning effort (GPT-OSS-120B for GPQA and Claw-Eval evaluation). About 180K training problems from DAPO-Math-17k, SCP-116K, Reasoning Gym, DeepScaleR-Preview and the math subset of Nemotron-RL-Super. RL only, no SFT; 8 rollouts per problem, at most 4 turns, learning rate $10^{-6}$, batch of 512 trajectories, 12,288 maximum response tokens, on 16 H100s (8 for policy, 8 for expert serving).

**Evaluation bounds.** With $q_e=(a_1-a_0)/(1-a_0)$ the expert's solve rate on problems the orchestrator gets wrong, a Random policy has accuracy $a_0+(a_1-a_0)p$, and an Oracle that delegates only the problems the untrained orchestrator fails reaches $a_0 + q_e\min(p,\,1-a_0)$.

### Why it works

The authors' explanation is about the sign of the incentive. With a flat penalty (tool-penalty) or none, nothing rewards a call on a hard problem, so the model stays cautious about the expert. The shaping term is positive when $p_{\mathrm{solve}}$ is low and negative when it is high, so the preference ordering among correct rollouts flips with difficulty. Because $p_{\mathrm{solve}}$ comes from the model's own no-tool rollouts, the difficulty estimate improves as the model trains.

My read: this is the same logic as curriculum-style reward shaping by group pass rate, applied to a tool-call decision. The estimate is noisy with only 8 rollouts per prompt, which the paper does not analyse in what I read.

### Evidence

Averages over three training runs. The orchestrator's difficulty buckets use its base no-expert solve rate (easy at least 0.7, hard below 0.3).

**AIME-2025** (orchestrator $a_0$=0.49, expert $a_1$=0.78, $q_e\approx0.569$): the method delegates 31.9% of problems and reaches 72.3% accuracy, with the highest benefit over Oracle (BOE) of 1.077 and the highest expert-difficulty correlation, 0.758. DA-GRPO delegates at nearly the same rate (30.6%); the method is 5.0 points more accurate and calls the expert less than half as often on easy problems. Tool-penalty, GAPG and DynaCollab delegate 9 to 18%; tool-penalty and DynaCollab have a high BOE but accuracy 9 to 11 points lower. Outcome-only reaches 83.0% by calling the expert on every problem.

**GPQA** ($a_0$=0.616, $a_1$=0.801): 20.4% delegation, 68.3% accuracy; highest accuracy and BOE of the compared methods.

**Claw-Eval (multi-turn assistant, never trained on):** the method scores 57.0% while escalating 10.7% of tasks, BOE 1.065, above the Oracle bound. On AIME-2025 all trained methods lie above the Oracle bound, which the authors attribute to RL also strengthening the orchestrator itself.

### Limitations and open questions

Training is on single-turn reasoning problems, and the multi-turn claim rests on one benchmark, Claw-Eval, with a different (120B) expert. The Oracle bound is computed from the untrained orchestrator and assumes the expert solves everything the orchestrator solves, so exceeding it mixes better routing with a stronger model, as the authors note. I did not read the code or appendices; the paper says code will be released soon. Compute is non-trivial (16 H100s).

My read: the cost metric counts only expert tokens and excludes on-device compute, which suits the stated setting but would not for settings where local compute is not cheap.

### How to apply

**When:** you train a small model that can call a stronger one as a tool, and you want fewer expert calls without losing accuracy.

**Steps:** (1) include no-tool rollouts in each group, or estimate $p_{\mathrm{solve}}$ from a pass-rate pre-pass; (2) add the shaping term only to correct delegated rollouts; (3) mask expert tokens; (4) report accuracy against delegation rate with Random and Oracle curves.

**Defaults:** $\alpha=0.25$, $\beta=0.5$, 8 rollouts. **Pitfalls:** the expert must be reliable on the problems that matter, since an expert error earns no reward.

**Smallest experiment:** take an RL setup that already has an expert tool and a flat call penalty, swap in the difficulty-aware term, and compare accuracy at equal delegation rate and the correlation between call rate and difficulty.

Assessment: Try in an experiment. A one-line reward change with a clear mechanism and good results, but trained on single-turn problems with one multi-turn test.

### Connections

Prior delegation work trains the small model to request help but treats each call as a cost: the paper compares against GAPG, DynaCollab and DA-GRPO, plus outcome-only and tool-penalty rewards. The difference is the difficulty-conditioned sign of the call reward, estimated online from the model's own no-tool solve rate, plus the Random and Oracle bounds, which compare policies at equal delegation rate.

**Connections.** It uses the same tool-calling-as-action framing as agents in idea 6 and idea 9, and shares with idea 4 the observation that spending extra calls only pays when the target is reachable. The reward shaping by group pass rate resembles difficulty-aware filtering in GRPO variants. It is an alternative to external routers and cascades.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence](https://arxiv.org/abs/2612.01473) — A difficulty-conditioned expert-call reward trains a Qwen3-4B orchestrator to delegate 31.9% of AIME-2025 problems at 72.3% accuracy, 5.0 points over DA-GRPO at a similar delegation rate, and 20.4% delegation at 68.3% on GPQA.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-03: created from bulletin 2026-12-03 (#5).
