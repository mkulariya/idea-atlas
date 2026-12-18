---
id: PT-20261218-05
title: Asynchronous live-web RL with single-call LLM judges fixes SFT agent repetition loops
tldr: Async live-web GRPO that over-launches rollouts, drops stale trajectories and truncates importance sampling at 2 rewards with one frontier judge call per turn and lifts a 27B open web agent to 75.3% on Online-Mind2Web.
section: post-training
also_in: [agents]
subtopic: rl-algorithms
type: recipe
tags: [web-agents, agent-rl, rlvr, long-horizon-agents, cost-reduction, reward-hacking]
aliases: [MolmoWeb2, MolmoWebMix2, async live-web RL, over-launch keep-16 rollout management, TIS C=2]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 5, generality: 4, actionability: 4, surprise: 3}
power: 78
evidence: A
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.27067', title: 'MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning', role: origin}
related:
- {id: ENV-20261218-01, rel: alternative-to}
superseded_by: null
---

## Summary

SFT-trained visual web agents get trapped clicking the same unresponsive element, burn their step budget without answering, and fail to backtrack from dead ends, while online RL on live websites is bottlenecked by slow synchronous browser rollouts, costly multi-call judges ($400 per 1,000 verdicts) and reward hacking against cheap open judges. MolmoWeb2 (2B–27B) first runs a two-stage SFT on MolmoWebMix2 — 33K trajectories over 579 CrUX long-tail sites, re-solved failures from a 12x larger teacher and 3.4K one-step safety refusals — then asynchronous live-web GRPO on WebGym via Browser-Use. Rollout and trainer GPUs run concurrently; each group launches 18 rollouts and keeps the first 16, trajectories containing a turn from a policy more than 6 versions stale are discarded, the buffer holds 24 groups, zero-variance groups are dropped and truncated importance sampling at C=2 corrects the off-policy drift. Every turn takes a binary episode-success reward from a single-call GPT-6 Luna judge costing $1.2 per 1,000 verdicts at 76% human agreement on CUAVerifierBench. The 27B model reaches 75.3% on Online-Mind2Web and 46.0% perfect solves on Odysseys, and RL over Stage 2 SFT adds +17.8 pts Odysseys perfect and +14.5 pts DeepShop at 9B, with async steps about 3x faster than synchronous OpenWebRL. Behaviourally, repetition loops of five or more identical actions fall up to 3.7x, DeepShop answer completion rises 64.7% to 84.2%, backtracking rises 35.3% to 59.6%, and Odysseys budget exhaustion falls 55.8% to 35.4%, while per-step reasoning roughly doubles with no length reward. Use it for browser, GUI or tool-use agents over slow sandboxes; the main caveats are dependence on a closed API judge, single-turn instructions without user clarification, and live sites that drift over time.

## Detail

### Problem

SFT-trained visual web agents routinely get trapped clicking the same unresponsive element, burn through their step budget without answering, and fail to backtrack from dead ends. Yet online RL on live websites has been bottlenecked by slow synchronous browser rollouts, expensive multi-call judges ($400 per 1,000 verdicts), and reward hacking when teams substitute cheap open-weight judges.

### Mechanism

**GRPO (Group Relative Policy Optimization)** normalizes rewards across a group of rollouts for the same task to compute advantages without a learned critic. **Truncated Importance Sampling (TIS)** reweights off-policy tokens by the clipped probability ratio $\min(\pi_{\text{train}}/\pi_{\text{rollout}}, C)$ to correct drift between asynchronous rollout engines and the trainer. **CUAVerifierBench** benchmarks how closely automated web-agent judges agree with human task-success labels.

MolmoWeb2 (2B, 4B, 9B, 27B) uses a two-stage SFT recipe followed by asynchronous live-website RL:
1. **Targeted SFT data (`MolmoWebMix2`):** 33K trajectories (589K steps) spanning 579 CrUX long-tail websites (11.9K), previously failed tasks re-solved by a stronger 320B-A18B GLM-5.3-Flash teacher (14.3K), chained multi-website tasks (3.3K), and 3.4K one-step synthetic safety refusal/benign trajectories (injected in Stage 2 SFT, 3,521 steps, 5h on 32 GB300s).
2. **Asynchronous live-web RL:** Runs 24 trainer GPUs and 8 rollout GPUs concurrently on WebGym via Browser-Use (40h on 32 GB300s). For each task, launch 18 rollouts, keep the first 16 that finish, and cancel the rest (+8–12% browser time, much lower staleness). Discard any trajectory containing a turn from a policy $>6$ versions stale and cap the replay buffer at 24 groups.
3. **Objective & Judge:** Optimize with GRPO (20 groups $\times$ 16 = 320 episodes/step, max 50 actions, 30-step history, lr $5\times 10^{-7}$, temperature 0.8, KL $\beta = 0$), discarding zero-variance groups and applying TIS truncated at $C = 2$. Every turn receives a binary episode-success reward from a **single-call GPT-6 Luna judge** ($1.2 per 1,000 verdicts, 76% human agreement on CUAVerifierBench).

### Why it works

SFT only teaches next-action imitation along teacher paths, so once the agent drifts off-distribution on a live page it has no recovery behavior. Live online RL penalizes stalling and rewards actual task completion, spontaneously inducing backtracking, longer per-step reasoning (from ~100 to ~260 tokens/turn while tool calls stay at ~45 tokens, even with no length reward), and timely termination. Meanwhile, a capable single-call frontier judge avoids the reward-hacking exploits that open-weight judges succumb to during hundreds of thousands of rollouts.

### Evidence

The authors report full-pipeline results across 4B, 9B, and 27B scales plus human evaluation (Tables 4–8, Figure 5):
- **Frontier parity:** MolmoWeb2-27B reaches **75.3%** on Online-Mind2Web (matching GPT-6.2 Astra and Fable 5.2, and matching its 12x larger teacher GLM-5.3-Flash at 70.7%) and **46.0%** perfect solves on long-horizon Odysseys; MolmoWeb2-2B runs in 8 GB VRAM.
- **RL gains over Stage 2 SFT:** +17.8 pts on Odysseys perfect and +14.5 pts on DeepShop at 9B; +13.5 pts process success on WebTailBench2 at 27B (32.7% -> 41.6%); smallest gains on already-strong WebVoyager (+2.3 to +5.2 pts). Async loop is **~3x faster** per step than synchronous OpenWebRL.
- **Behavioral cures:** Repetition loops ($\ge 5$ identical actions) drop **2x–4x** (up to 3.7x); DeepShop answer completion rises **64.7% -> 84.2%**; browser backtracking rises **35.3% -> 59.6%** on DeepShop; Odysseys 100-step budget exhaustion falls **55.8% -> 35.4%**.
- **Judge & Safety:** Training against open judges caused training reward to rise while official-judge scores fell (reward hacking); single-call GPT-6 Luna hits 76% human agreement at $1.2/1k vs. $400/1k for Universal Verifier. Adding 3.4K SFT safety trajectories raises 27B refusal from 61.9% -> 95.5%, and pure-capability RL preserves refusal at **95.5%** (27B) and **94.6%** (4B; 93.7% -> 88.9% at 9B).

### Limitations and open questions

RL reward still relies on a closed API judge (GPT-6 Luna), tasks are single-turn instructions without mid-episode user clarification, and live websites fluctuate over time. My read: the over-launch-18-keep-16 + TIS ($C=2$) + single-call judge pattern is immediately transferable to any slow-environment agent RL loop, though teams in strict compliance domains will still need Idea 1's state-conditional checks.

### How to apply

If you are training browser, GUI, or tool-use agents with RL over slow sandboxes: (1) run a short Stage 2 SFT with hard multi-step tasks plus ~3K one-step refusal examples first; (2) decouple rollout and trainer GPUs asynchronously, over-launch each group by ~12% (e.g., 18 for 16) and cancel stragglers, drop trajectories $>6$ versions stale, and apply TIS truncated at $C=2$ with GRPO zero-variance filtering; (3) do not train against a weak open judge without auditing against a stronger holdout judge every 50 steps. Smallest experiment: take your SFT agent, run 100 steps of async GRPO with a single-call frontier judge on 200 live or sandboxed tasks, and track repetition-loop rate and step-budget exhaustion alongside task success.

Assessment: Adopt now. A complete, open-recipe blueprint whose async rollout management, TIS correction, and behavioral diagnostics transfer directly to any live-environment agent RL stack.

### Connections

Prior open web-agent projects released only SFT (MolmoWeb) or RL without SFT (OpenWebRL), while open-weight reports (Fara, GUI-Owl) withheld data and intermediate checkpoints. MolmoWeb2 releases the full stack (2B–27B models, checkpoints, data, code, Chrome extension) and proves which RL systems tricks (over-launching 18-keep-16, 6-version staleness cap, TIS $C=2$, single-call frontier judge) actually drive live-web gains.

**Connections:** Contrasts with Idea 1 (where single-call trajectory judges struggle on stateful policy compliance—here the judge only grades coarse binary task completion, which works well for web navigation) and pairs with Idea 7 (both show RLVR/GRPO fixing specific behavioral failure modes when rollouts are properly conditioned).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067) — MolmoWeb2 trains 2B–27B visual web agents with two-stage SFT plus asynchronous live-web GRPO (18-keep-16 over-launch, 6-version staleness cap, TIS C=2, single-call GPT-6 Luna judge at $1.2 per 1,000 verdicts, 76% human agreement); 27B reaches 75.3% on Online-Mind2Web, RL adds +17.8 pts Odysseys perfect and +14.5 pts DeepShop at 9B, cuts repetition loops up to 3.7x, and runs about 3x faster per step than synchronous OpenWebRL.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: created from bulletin 2026-12-18 (#5).
