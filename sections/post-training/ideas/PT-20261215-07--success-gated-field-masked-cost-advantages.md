---
id: PT-20261215-07
title: Success-gated, field-masked cost advantages teach memory agents to save tokens without losing accuracy
tldr: A GRPO cost advantage that compares only successful rollouts, applies with probability equal to the group success rate, and masks onto memory-control tokens cuts tokens 32-64% at near-flat accuracy.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [agent-rl, rlvr, reward-shaping, cost-reduction, long-horizon-agents, credit-assignment, memory-systems]
aliases: [ActiViM, success-gated cost advantage, field-masked efficiency advantage]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.18158', title: 'ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents', role: origin}
related:
- {id: AG-20261210-03, rel: alternative-to}
- {id: PT-20261126-08, rel: alternative-to}
- {id: PT-20261215-06, rel: combines-with}
- {id: AG-20261215-09, rel: combines-with}
- {id: PT-20261217-04, rel: alternative-to}
superseded_by: null
---

## Summary

Task-only GRPO on a long-horizon memory agent teaches it to succeed but also to spend: in this paper it raises token use 17.9-101.2% over the SFT starting point, while a flat cost penalty risks compressing at the expense of answers. ActiViM adds a cost advantage to GRPO that is centred only among successful rollouts of the same task, relative to a fixed reference cost taken from the SFT policy, and left unnormalized so cost differences keep their magnitude. The term is switched on by a Bernoulli gate with probability equal to the group's success rate, so cost pressure stays rare until the policy can solve the task, and it is multiplied by a field mask that is 1 only on tokens choosing the action, archive boundaries and recall targets and on the compressor's summary and directory topic. The combined token advantage adds the task advantage to lambda times gate times mask times this efficiency advantage. On 4B, the full objective uses 32.0-64.3% fewer tokens than task-only GRPO with accuracy change between -1.49 and +1.31 points, whereas applying efficiency feedback to all output tokens saves only 1.1-7.9% more tokens but loses 4.48-6.66 accuracy points. Prefix-reuse FLOPs fall 29.8-60.6% against task-only GRPO. Use it when you run GRPO on a long-horizon agent whose per-episode cost varies a lot and you want accuracy preserved. Ablations are on 4B only, no seeds or confidence intervals are reported, lambda is hand-set, and the gate turns the cost term off entirely when groups have fewer than two successes.

## Detail

### Problem

If you train an agent with GRPO on task success alone, it learns to succeed but also to spend: in this paper task-only GRPO raises token use by 17.9-101.2% over the SFT starting point. Adding a flat cost penalty has the opposite risk, teaching the policy to compress at the expense of answers. For a long-horizon agent, the choices that drive cost (what to archive, when to recall, how long a summary is) are made in a handful of tokens that alter many later model inputs, so the credit must land on them.

### Mechanism

**GRPO and advantage.** GRPO samples $G$ rollouts for a task and scores each against the group's mean, giving an advantage per rollout that scales every token's gradient in that rollout.

**Cumulative token cost.** $C_i=\sum_{d\in\mathcal{T}_i}(P_{i,d}+O_{i,d})$: summed input tokens (including visual tokens) and output tokens over all agent and compressor calls in episode $i$. Retained text and recalled images count each time they appear in an input.

**Prefix-reuse FLOPs.** Compute that accounts for cached prompt prefixes, attention cost that grows with sequence length, and visual encoding. **Dual-role SFT:** supervised fine-tuning of one model to act as the agent and as the compressor (summary writer).

**Rollouts.** For each task, a frozen rollout policy generates $G$ independent complete episodes with separate memory states. The agent and the compressor share parameters and get feedback from the final outcome.

**Task advantage.** With $s_i\in\{0,1\}$ for success, group mean $\bar s$ and standard deviation $\sigma_s$:
$$A^{\mathrm{task}}_i=\frac{s_i-\bar s}{\sigma_s+\epsilon}.$$

**Efficiency advantage.** The paper calibrates a reference cost $C_0$, the median successful cost of the starting SFT policy on training tasks, maps each episode's cost to an efficiency score $e_i$ relative to it, and centers the scores *within the successful subset only* (needs $n\ge2$ successes), with no standard-deviation normalization so differences keep their magnitude:
$$A^{\mathrm{eff}}_i=e_i-\tfrac1n\sum_{j:s_j=1}e_j\quad(s_i=1).$$
Failed episodes get no efficiency term, so cost is a preference only among executions that did the job.

**Success-dependent gate.** Draw $z\sim\mathrm{Bernoulli}(p)$ with $p=0$ if $n<2$ and $p=n/G$ otherwise. When few rollouts succeed, the gate rarely applies cost pressure; the agent and compressor share the same draw within an update.

**Field mask.** The combined token advantage is
$$\tilde A_{i,d,k}=A^{\mathrm{task}}_i+\lambda\,z\,m_{i,d,k}\,A^{\mathrm{eff}}_i,$$
with $m=1$ for tokens that choose the action, archive boundaries and recall targets, and for the compressor's summary and directory topic; $m=0$ for task arguments, reasoning and final answers.

**Settings.** Qwen3.5-4B and 9B; two epochs of full-parameter dual-role SFT (lr $10^{-5}$, batch 128) then one epoch of online GRPO (lr $10^{-6}$, 8 tasks per batch), 128K context.

### Why it works

The authors' reasoning: outcome-only feedback cannot tell a cheap solution from an expensive one; comparing complete-trajectory costs among successes adds that distinction. Masking concentrates cost pressure on the fields that shape future inputs while reasoning and answers receive task feedback alone. The gate stops cost pressure from dominating when the policy is still learning to solve the task.

My read: the mask and the gate are both guards against one failure, compressing information the task needs. The reported pattern fits that reading: unmasked feedback saved only 1.1-7.9% more tokens but cost 4.5-6.7 accuracy points.

### Evidence

**Setup.** Five benchmarks: BrowseComp-Plus (BC+), NovelQA, InfiniteBench, LongMemEval-S, ALFWorld; training on BC+, NovelQA, ALFWorld, with InfiniteBench and LongMemEval-S held out. SFT demonstrations from Qwen3.5-397B-A17B (target 2,000 trajectories); GRPO on 1,080 tasks. Baselines: ReAct, FIFO truncation, LLMLingua-2, and the harnesses of ACM, AgentOCR and MemOCR.

**Objective ablations (4B; BC+, InfiniteBench, ALFWorld; authors report).**
| Variant | Effect |
|---|---|
| Task-only GRPO | accuracy up over SFT, tokens +17.9% to +101.2% |
| Full objective (ActiViM) | 32.0-64.3% fewer tokens than task-only, accuracy change -1.49 to +1.31 points |
| Efficiency feedback on all output tokens | saves 1.1-7.9% more tokens, accuracy -4.48 to -6.66 points |
| Always-on efficiency feedback (no gate) | accuracy -2.00 to -5.23 points relative to the gate, 3.9-24.4% fewer tokens |

Full objective lowers prefix-reuse FLOPs by 29.8-60.6% against task-only GRPO.

**Overall.** GRPO improves over SFT by 1.32-10.66 points and cuts tokens by 4.7-38.8% on all ten scale-task pairs. On 4B NovelQA accuracy goes 85.87% to 89.56% while tokens fall from 329.2K to 201.6K. ActiViM has the top accuracy on all five benchmarks at both scales; 9B BC+ 48.00% against 28.00% for ReAct and 42.00% for the ACM post-trained checkpoint.

### Limitations and open questions

The paper offers no separate limitations section that I found; ablations run on 4B only, and no seeds or confidence intervals appear in the text. The efficiency mapping from cost to score is only partly specified in the text I read.

My read: the numbers are within-benchmark at small model sizes and on small evaluation sets (percentages move in steps consistent with small test sets); the gate and mask are heuristics with hand-set $\lambda$. The cost reference $C_0$ depends on the SFT policy, so it does not transfer between datasets.

### How to apply

**When:** you run GRPO on a long-horizon agent where cost per episode varies a lot (context management, retrieval depth, tool-call count) and you want accuracy preserved.

**Steps:**
1. Compute a per-episode cost (tokens in plus out across *all* model calls, including helpers).
2. Set $C_0$ from the median successful cost of your SFT policy and keep it fixed.
3. Within each rollout group, center efficiency scores among successful rollouts only; skip when fewer than two succeed.
4. Multiply by a Bernoulli gate with $p=n/G$, and apply it only to the tokens that decide future context.

**Smallest experiment:** take an existing GRPO run, add steps 1-4 with a small $\lambda$, and compare accuracy and mean tokens per task against the task-only run on a held-out set. Keep all-output application as an ablation to confirm the mask matters in your setting.

**Pitfall:** if success rates in your groups are near zero the gate switches the cost term off entirely.

Assessment: Try in an experiment. The objective is simple and its ablations point the same way, but it is evidenced on small models with no variance reported.

### Connections

The paper's memory interface follows optical-memory work (AgentOCR, MemOCR, ACM); see idea 9 for that part. The new element in this idea is the *training objective*: a cost advantage defined only among successful rollouts, gated by group success, and masked onto memory-control tokens. Prior RL-for-agents recipes mostly add length or token penalties uniformly or optimize outcome only.

Connections: a close cousin of idea 6 (VEL), which also uses a second signal on a masked subset of tokens, and an alternative to the process reward of idea 10. Combines with any GRPO pipeline including the RL stage of idea 2.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.18158) — Adding a success-gated, field-masked cost advantage to GRPO cut tokens 32.0-64.3% against task-only GRPO at -1.49 to +1.31 accuracy points on 4B across BC+, InfiniteBench and ALFWorld, while unmasked all-token cost feedback lost 4.48-6.66 points for only 1.1-7.9% extra savings.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: +relation alternative-to PT-20261217-04.
- 2026-12-15: +relation combines-with AG-20261215-09.
- 2026-12-15: created from bulletin 2026-12-15 (#7).
