---
id: AG-20261214-02
title: Adapting retrieved skills to an explicit belief state beats injecting them raw
tldr: Before acting on a retrieved skill, the agent writes its current belief about task state and rewrites the skill for that state, raising ALFWorld success from 72.9% to 82.1% over raw insertion.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [skills, memory-systems, agent-rl, long-horizon-agents]
aliases: [B-Mem, B-MEM, belief-grounded skill adaptation, belief-grounded procedural knowledge use]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 73
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.16400', title: 'B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents', role: origin}
related:
- {id: AG-20261127-08, rel: combines-with}
- {id: AG-20261210-09, rel: alternative-to}
- {id: AG-20261214-03, rel: combines-with}
- {id: AG-20261217-08, rel: alternative-to}
superseded_by: null
---

## Summary

Agents that reuse procedural knowledge usually retrieve the top-k skills and paste them into the prompt, but a skill describes a whole procedure while the agent is partway through a task, so it may redo finished steps, follow an infeasible branch, or apply a procedure for a different object. B-Mem has the agent write a natural-language belief of the task state at each step, decide whether to retrieve, then make a second model call that uses the belief to assess each retrieved skill and output task-specific guidance that keeps, modifies or omits its content before acting. Averaged over three models on ALFWorld, belief-grounded adaptation reaches 82.1% success in 21.3 steps against 72.9% in 24.4 steps for raw skill insertion (ExpRAG), and on WebShop 33.6% against 26.0%. The ablation is the clean part: removing the belief from the adaptation call while leaving it in the policy's context drops WebShop success from 33.6% to 25.1%, below the 29.7% of no adaptation at all, so the belief must be visible while the skill is being rewritten rather than only at the action step. Use it when an agent with a retrieval-backed skill or memory store sometimes follows irrelevant or already-completed procedures; the cost is one extra model call per retrieval, near offset by fewer steps for the fine-tuned 7B agents. The evidence is from two text benchmarks with author-tuned prompts and differently built baseline banks, and the RL variant (98.8% average ALFWorld success) does not beat Skill1 on WebShop success rate.

## Detail

### Problem

Agents that reuse procedural knowledge (skills distilled from earlier runs or expert demonstrations) usually retrieve the top few skills and paste them into the prompt, as in standard retrieval-augmented generation. The failure is that a skill describes a whole procedure, while the agent is partway through a task. It may redo finished steps, follow a branch that is infeasible in the current room or page, or apply a procedure that fits a different object. The result is wasted steps and lower success.

Methods that refine retrieved memories from only the goal and recent observations help inconsistently. In this paper's tables two such baselines sometimes score below plain insertion.

### Mechanism

**Skill bank.** A store of entries, each with a name, description and content (a procedure), distilled from past trajectories. Retrieval here is top-$k$ by cosine similarity between a query embedding and the skill description embeddings (BGE-M3).

**POMDP / belief state.** The agent cannot see the full environment state. A belief is a summary of what it has inferred so far. The authors do not compute a probabilistic posterior; the belief is a natural-language note the model writes and updates itself.

**ALFWorld / WebShop.** ALFWorld is a text household-task benchmark (find, clean, heat, place objects). WebShop is a simulated shopping site where the agent must buy a product matching attributes.

**GRPO.** Group-based policy-gradient RL where each episode's advantage is its return normalised within a sampled group.

At every environment step $t$ a single model $\pi_\theta$ does four things in order (their Algorithm 1):

1. **Belief update:** $b_t\sim\pi_\theta(\cdot\mid g,h_t,b_{t-1})$, from the goal $g$, history $h_t$ and previous belief. The belief covers estimated state, completed and remaining work, and unverified facts, and keeps observations apart from hypotheses.
2. **Query:** $q_t\sim\pi_\theta(\cdot\mid g,h_t,b_t)$. An empty query means act without retrieval.
3. **Belief-grounded adaptation** (a second call to the same model): given the instruction $p_{adapt}$, goal, current observation, belief and the retrieved skills $M_t$, it assesses each skill's applicability and utility and outputs guidance $u_t$ that retains, modifies or omits skill content. Example from the paper: a "clean the knife" skill becomes "you already hold spatula 2; examine it first, clean it if needed, then place it", skipping the search and pickup steps.
4. **Act:** $a_t\sim\pi_\theta(\cdot\mid g,h_t,b_t,u_t)$.

**Training variant.** Cold-start SFT on successful demonstrations collected with B-Mem, then GRPO with

$$\hat A_i=\frac{R_i-\mathrm{mean}(\{R_j\})}{\mathrm{std}(\{R_j\})}.$$

All outputs of an episode (beliefs, queries, actions and adaptation responses) are trained with the same episode advantage. An optional penalty $R_i=R_{base,i}-\lambda\mathbf{1}\{N_{q,i}\notin[n_{min},n_{max}]\}$ controls how often the agent retrieves.

### Why it works

The authors' explanation is that adaptation is only useful when it is grounded in the agent's present state. Their ablation supports a specific version of this: removing the belief from the adaptation call, while leaving it in the policy's context, wipes out the benefit. So the belief must be visible while the skill is being rewritten; having it available to the final action step is not enough.

My read: the belief acts as an explicit filter that converts a generic procedure into "what is left to do". That is a smaller, more local instruction than the original skill, so there is less for the policy to misapply. In RL, the same guidance makes early successes more frequent, which gives GRPO more positive signal. The authors report that as training proceeds the agent queries the bank less and less, which they read as the skills being absorbed into the weights.

### Evidence

**Inference-only setup (Table 1).** Models: GPT-6-luna and Qwen3-235B-A22B (prompted), and Qwen2.5-7B-Instruct fine-tuned on GPT-6-luna trajectories. Skill banks extracted by Qwen3-235B-A22B from expert trajectories (AgentTraj-L) and fixed. Baselines: ReAct (no skills), ExpRAG (insert retrieved skills), ReMem, MemHarness.

| Average over 3 models | ALFWorld SR % / steps | WebShop SR % / steps |
| --- | --- | --- |
| ReAct | 53.3 / 30.4 | 20.9 / 12.4 |
| ExpRAG | 72.9 / 24.4 | 26.0 / 11.5 |
| ReMem | 68.6 / 25.8 | 22.5 / 11.9 |
| MemHarness | 68.6 / 25.3 | 16.7 / 13.7 |
| B-Mem | 82.1 / 21.3 | 33.6 / 10.8 |

Per model on ALFWorld, B-Mem scores 90.7 (GPT-6-luna), 72.9 (Qwen3-235B) and 82.9 (Qwen2.5-7B). On Qwen3-235B, ReMem (55.7) and MemHarness (52.9) fall below ExpRAG (66.4).

**Ablation (Table 2, average over the 3 models, SR / steps).** ALFWorld: without adaptation 79.3 / 22.5; adaptation without belief 78.8 / 23.2; full 82.1 / 21.3. WebShop: 29.7 / 11.7; 25.1 / 12.1; 33.6 / 10.8. Inference cost on ALFWorld with the fine-tuned 7B agents: 390 TFLOPs per episode versus 382 for no adaptation.

**RL (Table 3, Qwen2.5-7B-Instruct).** ALFWorld average SR 98.8 (Skill1 97.5, GiGPO 90.8, SkillRL 89.9, PPO 80.4, GRPO 77.6). WebShop score 90.3 (Skill1 89.7), and WebShop SR 82.0, slightly below Skill1's 82.9.

**Real-world check.** Codex CLI on SkillsBench (84 tasks, top-5 skills retrieved from 34k real-world skills, no hand-written skills): adding the B-Mem prompt via a PostToolUse hook gave the highest mean reward for both models: 34.8% (GPT-6-luna) and 51.3% (GPT-6-sol). I could not read the no-skill and plain-retrieval bars, which are in a figure.

### Limitations and open questions

**Not tested.** Anything beyond text environments (GUI, vision), skill banks that change during use, and untrusted skills: the authors note skills may contain injected instructions or private data and that B-Mem does not filter them.

**Threats.** The belief is whatever the model says it is; wrong beliefs can mis-adapt skills and the paper gives no error analysis in the text I read. WebShop baselines vary a lot across models (e.g. ExpRAG 6.0 vs 40.0 SR), so some gaps are model-specific. Baselines other than ExpRAG use differently built banks (MemHarness uses its own released bank). The RL result does not beat Skill1 on WebShop SR.

**My read:** the clean result is the belief-conditioning ablation: same belief in context, only the adaptation call changes, and the gain disappears. The RL numbers show headroom but the comparison set mixes training recipes.

### How to apply

**When to reach for it:** an agent with a retrieval-backed skill or memory store that sometimes follows irrelevant or already-completed procedures.

**Steps.**
1. Add a short belief scratchpad the agent rewrites each step: state, done, remaining, unverified.
2. Let the agent decide when to retrieve; default to retrieving only when uncertain.
3. After retrieval, make a separate call whose input includes the belief and whose output is task-specific guidance (keep, modify, omit). Do not paste the raw skill into the action prompt.
4. For RL, include the adaptation tokens in the loss with the episode advantage, and add a query-count penalty if you want retrieval to persist.

**Pitfalls.** Do not skip the belief in the adaptation prompt (the ablation shows that removes the benefit). Retrieved skills are untrusted input; sanitise them. **Cost:** one extra model call per retrieval; the authors measured near-equal total compute because fewer steps were needed.

**Smallest experiment:** in an existing agent with skill retrieval, add the belief note and the adaptation call, then compare success and step count against raw insertion on 50-100 tasks.

Assessment: Try in an experiment. A cheap prompt-level change with a clean ablation, but the evidence is on text benchmarks and prompts are author-tuned.

### Connections

Closest prior work in the paper: ExpRAG (insert retrieved skills directly), ReMem and MemHarness (refine or reconstruct retrieved memory from the goal, recent history or latest observation), and skill-based RL such as SkillRL and Skill1, which co-evolve the skill library during training. The difference is that B-Mem conditions adaptation on a persistent, self-written belief of task progress, and, in its RL version, trains with a fixed skill bank.

**Connections.** Idea 3 measures a failure B-Mem partly sidesteps (models that cannot infer a rule from cases still follow explicit guidance), so adapting skills into explicit instructions fits its finding that form matters. Idea 10 tries to identify which skill chunks help; B-Mem instead makes the model decide chunk relevance online. Idea 4's latent channel is an alternative route to getting more context to an agent without text bloat.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400) — Averaged over three models on ALFWorld and WebShop, belief-grounded adaptation of retrieved skills reached 82.1% and 33.6% success against 72.9% and 26.0% for raw skill insertion (ExpRAG), removing the belief from the adaptation call erased the gain (WebShop 25.1%), and the GRPO training variant reached 98.8% average ALFWorld success against 97.5% for Skill1.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: +relation alternative-to AG-20261217-08.
- 2026-12-14: +relation combines-with AG-20261214-03.
- 2026-12-14: created from bulletin 2026-12-14 (#2).
