---
id: PT-20261211-03
title: A search agent's best stop is usually inside its rollout, not at its end
tldr: Forcing an answer at every tool prefix finds the earliest correct, confident stop; penalising only later calls and distilling that answer on-policy lifts accuracy 47.9% to 52.9% with 21.8% fewer calls.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, rlvr, cost-reduction, credit-assignment, on-policy-distillation, teacher-student]
aliases: [ParetoPush, prefix probing, guided prefix distillation, dominated endpoint, oracle best stop]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-11'
last_updated: '2026-12-11'
sources:
- {arxiv: '2612.14034', title: 'ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts', role: origin}
related:
- {id: PT-20261126-05, rel: alternative-to}
- {id: PT-20261210-07, rel: alternative-to}
superseded_by: null
---

## Summary

Search agents trained with GRPO get one advantage per rollout, computed at the policy's natural stopping point, so the objective cannot say which call was redundant on a given question, and global call penalties are weak: Tool-Light, the only agent trained with one, has the largest redundant share (25.8%). The paper first diagnoses this: across four existing search agents, confidence in the gold answer peaks at an intermediate stop and then declines on more than 60% of trajectories, 21-29% of eligible natural stops are dominated by an earlier stop on the same path, and in 3-7% of trajectories the agent searched its way out of a correct answer. A hindsight Oracle Best Stop raises exact match by 4.2-13.6 points and cuts calls 23-29% (SearchGym-Instruct goes 46.7 to 53.9 EM and 2.75 to 2.08 calls), an upper bound that uses the gold answer. ParetoPush turns this into training signal: re-answer each sampled rollout under an answer-now instruction at every tool boundary, mark the earliest prefix that is correct, complete, format-valid and at least delta more confident in the gold answer than the endpoint, penalise only the calls made after that prefix, and add a cross-entropy loss that teaches the policy to give the earlier answer from that prefix without the stop instruction, merged with the GRPO gradient using a lambda set from the gradient-norm ratio. On Qwen2.5-7B over four multi-hop QA sets, average accuracy rises from 47.9% to 52.9% over the SFT start while calls fall 21.8% (2.53 to 1.98), and average Pareto hypervolume is 21.1% above the strongest baseline. Use it when you train a tool-calling agent with GRPO-style RL and can verify answers against a gold label; probing 200 training questions for dominated endpoints tells you cheaply whether it is likely to pay off, since the paper's four models showed 21-29% and a figure under about 10% argues against the full method. The caveats are one 7B base model, a single retrieval tool, gold answers needed at training time, an uncalibrated confidence heuristic, 120 RL steps, 200-question test sets and an LLM judge for accuracy.

## Detail

### Problem

RL-trained search agents are usually tuned for accuracy and for the number of tool calls, but both signals are computed on the policy's *natural* endpoints, the place where it chose to stop. If the agent routinely searches past the point where it already had a reliable answer, a global call penalty cannot fix that: it cannot say *which* call was redundant on *this* question. The authors measure how common this is, and the answer is that it is very common.

The cost is concrete. Every extra call adds latency and tokens, and the authors report that extra calls sometimes remove a correct answer the agent already had. A training signal that is defined relative to each path's own best stop is therefore worth having.

### Mechanism

**GRPO** (Group Relative Policy Optimization) samples a group of rollouts for each prompt and gives each rollout an advantage equal to its reward minus the group mean, divided by the group standard deviation. It needs no value network, but it only ever reinforces rollouts the policy actually sampled.

**Search agent.** A language model that alternates reasoning with calls to a retrieval tool (here a dense retriever over Wikipedia, at most $N=5$ calls) before it gives a final answer.

**Prefix-forced answer.** Take a rollout, cut it after the $k$-th tool call, and add an instruction (the paper calls it $I_{\mathrm{stop}}$) that tells the model to answer now. The result is what the agent would have answered had it stopped at call $k$.

**Gold-conditioned confidence $c_k$.** The model's own confidence in the *gold* answer at that prefix. The paper calls it a diagnostic score, not a calibrated probability. It needs the gold answer, so it exists only at training time.

The method has three parts.

**1. Prefix probing.** For each sampled natural rollout (a "root") with $n$ tool calls, re-answer it under $I_{\mathrm{stop}}$ at every tool boundary $k$. Score every rollout, natural or forced, by its call count $n_i$, its confidence $c_i$ and a qualified-success indicator $G_i = C_i D_i F_i (1-H_i)$, where $C,D,F$ mark a correct, complete and format-valid answer and $H$ marks a hard failure. The guided path is the earliest qualified prefix that beats the endpoint:

$$\hat{k}=\min\{k:\ 0\le k<n,\ G_k=1,\ c_k\ge c_n+\delta\}.$$

Here $\delta$ is a confidence margin. Guided paths are kept *out* of the GRPO group.

**2. Reliability-efficiency reward.** For a natural rollout $i$ the reward is a sum of correctness (1 if correct, token-level F1 otherwise), a weighted confidence term $w_c c_i$, a format term, and an efficiency term $\Delta_i=\alpha\,G_i(\bar e_q-e_i)$. Here $e_i = n_i - n_i^*$ counts only the calls made after $n_i^*$, the fewest calls on the same path that already give a comparably reliable answer, and $\bar e_q$ is the mean redundancy over qualified rollouts of question $q$. Necessary search has $e_i=0$, so it is never penalised.

**3. Joint gradient.** On the guided prefix $\tau_{\le \hat k}$, *without* the stop instruction, train the policy to emit the guided answer $y$ with cross-entropy:

$$\mathcal{L}_{\mathrm{CE}}=-\frac{1}{|y|}\sum_{t}\log \pi_\theta(y_t\mid q,\tau_{\le\hat k},y_{<t}).$$

The two gradients are computed at the same parameters and merged before one optimiser step: $g=\nabla\mathcal{L}_{\mathrm{RL}}+\lambda\nabla\mathcal{L}_{\mathrm{CE}}$, then clipped. $\lambda$ is set once before training from the ratio of the two gradient norms.

Setup values reported: Qwen2.5-7B-Instruct first fine-tuned on Tool-Star-SFT-54K, then 120 RL steps on the HotpotQA training split used by Search-R1.

### Why it works

GRPO gives one advantage per rollout, so it cannot tell the policy *at which call* it should have stopped. The cross-entropy term supplies that missing dense signal at exactly the stop step. Because the prefix and the target both come from the current policy, the supervision stays on-policy, which avoids the distribution shift of imitating external demonstrations.

The authors also report that reinforcing guided paths as extra GRPO rollouts broke the output format, whereas the joint update kept it intact (their Table 1; I did not record the numbers). My read: that is a sensible reason to treat "teacher" paths as a separate loss term instead of mixing them into the advantage computation.

### Evidence

**Diagnosis (four existing search agents: SearchGym-Instruct, Search-R1, Tool-Light, SAPO).**

- On more than 60% of trajectories, confidence in the gold answer peaks at an intermediate stop and then declines.
- 21-29% of eligible natural stops are dominated by an earlier stop on the same path (D1+D2: 21.0%, 24.2%, 23.1%, 29.0%); only 5-8% reflect a genuine trade-off. In 3-7% of eligible trajectories the agent had the correct answer earlier and then searched its way out of it.
- A hindsight "Oracle Best Stop" raises exact match by 4.2-13.6 pp and cuts tool calls by 23-29%, for example 46.7 to 53.9 EM and 2.75 to 2.08 calls for SearchGym-Instruct, and 34.2 to 47.7 EM for Search-R1. This is an oracle upper bound using the gold answer, not an online policy.
- Tool-Light, the only one trained with a global efficiency objective, has the largest redundant share (25.8%).

**Trained model (Qwen2.5-7B, four multi-hop QA sets, 200 test questions each, 125 for Bamboogle).** Against the SFT model it started from, average accuracy goes from 47.9% to 52.9% and calls fall 21.8% (2.53 to 1.98); average Pareto hypervolume rises 32.3% and is 21.1% above the strongest baseline (AdaSearch), with the best hypervolume on all four sets (average 1.60). Versus ReSearch it is 2.2 points more accurate with 38.5% fewer calls. The baselines that use fewer calls trail it by at least 15 points of average accuracy.

### Limitations and open questions

The authors state that guided paths need gold answers and a single retrieval tool. Other limits visible in the setup: one 7B base model, 120 training steps, small test sets (200 questions per benchmark), an LLM judge for accuracy, and a comparison against baselines whose training recipes differ.

The headline oracle numbers are hindsight bounds. My read: the confidence signal is a heuristic ("a diagnostic score, not a calibrated probability"), so the 60% figure depends on how that score behaves for each model. I could not see variance across training seeds for the main table.

### How to apply

Reach for it if you train a tool-calling or search agent with GRPO-style RL and you can verify answers against a gold label.

1. Sample $G$ natural rollouts per question as usual.
2. For each rollout, re-answer after every tool call with a short "answer now" instruction. Record correctness and the model's probability of the gold answer.
3. Mark the earliest prefix that is correct and at least $\delta$ more confident than the endpoint. Penalise only the calls after it.
4. Add a cross-entropy loss on that earlier answer, without the stop instruction, and set $\lambda$ from the gradient-norm ratio.

Cost: roughly one extra short generation per tool boundary per rollout during training only. Smallest experiment: take a checkpoint you already have, run only step 2 on 200 training questions, and measure how many endpoints are dominated. If it is under about 10%, the full method is unlikely to pay off; the paper's four models showed 21-29%.

Assessment: Try in an experiment. The diagnosis is cheap to replicate on your own agent and the reported gains come with fewer tool calls, though evidence is one 7B model and gold answers are required.

### Connections

Closest prior work named in the paper: Stop-RAG, which also re-answers prefixes but uses them to train a *separate* value-based stopping controller; OTC-PO and CARE-PO, which penalise tool calls globally; ParetoPO, which reinforces non-dominated natural rollouts; and LUFFY, SRFT and BRIDGE, which mix RL with *external* demonstrations.

The difference is that prefix probes are used only at training time, the stop decision is distilled into the policy itself (no controller, no stop instruction at inference), and the efficiency penalty is defined per path against its own best stop. My read: the novel piece is the "dominated endpoint" diagnosis plus using the policy's own earlier answers as on-policy teachers.

**Connections:** related to idea 8 (also fixes a GRPO blind spot by adding on-policy signal GRPO cannot see) and, as another use of a gold-answer signal, a different route from idea 10.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts](https://arxiv.org/abs/2612.14034) — Across four existing search agents confidence in the gold answer peaked mid-trajectory on over 60% of paths and 21-29% of natural stops were dominated by an earlier stop, and on Qwen2.5-7B the resulting training lifted average accuracy from 47.9% to 52.9% while cutting tool calls 21.8% (2.53 to 1.98).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-11: created from bulletin 2026-12-11 (#3).
