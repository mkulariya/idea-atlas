---
id: AG-20261203-09
title: Train agents to propose a revision position and replacement action from their own failures
tldr: 'Failed episodes become training tasks: the policy proposes where to revise and what action to substitute, and a restored-state rerun scored by the original reward trains one shared policy for acting and revising.'
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [agent-rl, rlvr, credit-assignment, replay]
aliases: [ReBranch, retrospective branching, revision tasks]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.01870', title: 'ReBranch: Self-Evolving Agents through Retrospective Branching', role: origin}
related:
- {id: ENV-20261217-06, rel: alternative-to}
superseded_by: null
---

## Summary

The terminal task reward tells an agent that an episode failed but not where to intervene or what to try instead, and standard RL throws away later observations that could expose an earlier mistake. ReBranch turns each failure into a training task: the policy reads the entire failed history and outputs a revision position k plus a replacement action, the environment restores the state before action k, and the replacement is executed with a policy-sampled continuation scored by the original task reward, invalid proposals earning zero. The branch reward updates only the proposal tokens, and one GRPO policy is trained on both direct and revision tasks (64 direct, 16 revision, loss weights 1 and 0.25), with new failures refreshing the revision set online. On Qwen3-4B averaged over WebShop, ALFWorld and ScienceWorld, it reaches 78.1% direct success, 1.7 points above GRPO, and 88.3% with one revision, 8.7 points above GRPO. One revision adds 7.0 points on WebShop and 23.7 on ScienceWorld, reaching 90.6% and 74.3%, while ALFWorld is already 100.0% direct. In fixed-failure controls of 200 failures, the learned replacement recovers 45.00% on WebShop versus 18.00% for resampling the action and 11.00% for keeping the original, and 32.00% versus 8.33% on ScienceWorld. Use it when the environment can reset to a past state and supplies an outcome reward; the caveats are extra branch interaction, a branch reward that depends on the continuation, no paired uncertainty estimates, and no isolation of task refresh from RL optimisation or of transfer between acting and revising.

## Detail

### Problem

When an agent fails, the terminal reward says only that something went wrong, not where to intervene or what to try instead. Reflection prompts and memory banks reuse failures as text, but they do not teach the policy to act on the lesson, and standard RL discards the later observations in a failed run that could expose an earlier mistake, such as a product that lacks the requested size. Using those observations needs a way to test a proposed fix cheaply.

### Mechanism

**GRPO** (Group Relative Policy Optimization) updates a policy using each sampled response's reward relative to its group. A **rollout** is one sampled episode. **Restorable environment:** an environment whose state can be reset to the point just before a chosen action, by snapshot or validated replay. **Direct execution** is the policy acting from the start; **one revision** means the policy gets one retrospective revision after a failure.

The benchmarks are **WebShop** (web shopping), **ALFWorld** (household instruction following) and **ScienceWorld** (scientific experimentation), each scored by task success rate (SR).

**1. Revision task.** Given a completed failed history, the policy must output a revision position $k$ and a replacement action $\tilde a$. The proposer sees the entire failed history, including observations after $k$.

**2. Retrospective branching.** The evaluator restores the state $z_k$ before action $a_k$ (snapshot or replay), executes $\tilde a$, and samples a continuation with the current policy over the original horizon. The continuation sees only the restored prefix, the inserted action and new observations, not the old suffix or rationale. The original task reward scores the resulting trajectory. Each proposal gets its own restored state. Invalid proposals get zero reward, and all completed candidates, including failures, form a comparison group for that history.

**3. Shared optimisation.** One policy is trained with GRPO on both direct tasks and revision tasks. The branch reward updates only the proposal tokens; the continuation tokens are excluded from the revision loss. A full batch of 64 direct and 16 revision tasks gives loss weights 1 and 0.25 (each task loss is averaged, and the sum is divided by the number of direct tasks); an empty revision set is plain GRPO.

**4. Online loop.** The updated policy collects fresh interactions; its new failures become the next revision tasks.

No annotations of correction position or replacement action are used during RL. The base model is Qwen3-4B.

### Why it works

The authors' account is that a retrospective view contains information the acting policy lacked: later observations reveal which earlier decision was unsuitable. Branch rewards then give a comparison between executable alternatives even when all direct rollouts from a history failed, which gives non-zero learning signal from failures. Position and action are coupled (an earlier position leaves more room to change the outcome but discards more progress), so the policy is trained to choose both.

Their controls separate the pieces: with the position frozen, resampling the action or keeping the original action and rerunning only the continuation recovers far fewer failures than the learned replacement. My read: this shows the replacement action itself carries value, but the paper does not show that learning to revise makes the direct policy stronger than extra GRPO compute would.

### Evidence

**Setup.** Qwen3-4B on WebShop, ALFWorld and ScienceWorld. Baselines include memory and reflection methods (Mem0, ExpeL, MemP, SimpleMem, MemRL, EvolveR, SKILLRL), SFT variants, RLOO and GRPO. Two settings: direct execution, and execution with one revision.

**Averages (Table 1, equal weight over the three environments).** ReBranch reaches 78.1% direct and 88.3% with one revision. That is 1.7 points above GRPO on direct execution and 8.7 above GRPO with one revision. With revision it reaches 90.6% on WebShop and 74.3% on ScienceWorld; one revision adds 7.0 points on WebShop and 23.7 on ScienceWorld, and ALFWorld is already 100.0% direct.

**Fixed-failure controls (200 failures, same executor).** WebShop recovery is 45.00% with the learned replacement versus 18.00% when the action is resampled and 11.00% when the original action is kept. ScienceWorld recovery is 32.00% versus 8.33% and 8.33%. The authors also report repeatable recoveries, persistent failures and score regressions in a fixed pool.

### Limitations and open questions

Needs restorable environments, extra branch interaction, and histories that fit the context window. Branch rewards depend on both the proposal and the continuation. The training comparisons assess the full recipe without isolating task refresh, RL optimisation, extra compute or transfer between acting and revising. The authors state the main results lack paired uncertainty estimates, and the fixed-failure conclusions concern one controller and executor pair. Higher recovery need not preserve partial progress or improve mean score. Irreversible environments and prefix-only proposal ablations are open. I read the method, setup and mechanism sections but not the case studies in detail, and the table columns beyond the averages are not quoted.

My read: the +8.7 with one revision compares a trained reviser with GRPO's own revision behaviour, and I could not confirm from the text how GRPO's revision is produced, so the +1.7 on direct execution is the cleaner measure of what training on revision tasks does to the acting policy.

### How to apply

**When:** your agent environment supports resets to a past state and you have an outcome reward, as in web, shell or game tasks.

**Steps:** (1) collect rollouts; (2) for failed ones, prompt the policy to give a position and replacement action; (3) restore, execute, continue, score with the task reward; (4) add revision tasks (about 16 per 64 direct) to the GRPO batch with the branch reward on proposal tokens only; (5) evaluate both direct and one-revision success.

**Pitfalls:** exclude continuation tokens from the revision loss; give invalid proposals zero reward; budget the extra environment steps.

**Smallest experiment:** on 200 recorded failures from your agent, compare asking a model for a position and action against resampling from the same positions with the original actions; only then add the training loop.

Assessment: Watch. Good mechanism and controls on three environments, but one 4B model, no variance estimates, and a requirement for restorable environments.

### Connections

Reflexion-style reflection and memory methods (Shinn et al., 2023; Mem0; ExpeL) store lessons as text, and self-refinement and RL fine-tune on outcomes. ReBranch's new elements are the position-plus-action proposal as a trainable task, branch evaluation by restoring state and re-running with the original reward, and sharing one policy between acting and revising, with fresh failures refreshing the revision tasks.

**Connections.** Idea 4 finds that prompted refinement on hard coding problems mostly resamples; ReBranch's frozen-position controls suggest that a trained reviser can do better than resampling in these interactive tasks, but the settings differ (no direct comparison). Idea 8 could supply plan-level and step-level scores to choose the revision position. It combines with idea 6's verifiable tasks as reward sources.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [ReBranch: Self-Evolving Agents through Retrospective Branching](https://arxiv.org/abs/2612.01870) — On Qwen3-4B across WebShop, ALFWorld and ScienceWorld, ReBranch scored 78.1% direct (1.7 points over GRPO) and 88.3% with one revision (8.7 over GRPO), and learned replacements recovered 45% versus 18% for resampled actions on 200 fixed WebShop failures.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: +relation alternative-to ENV-20261217-06.
- 2026-12-03: created from bulletin 2026-12-03 (#9).
