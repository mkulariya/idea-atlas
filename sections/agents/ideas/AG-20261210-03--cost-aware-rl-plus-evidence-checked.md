---
id: AG-20261210-03
title: Cost-aware RL plus evidence-checked chunk supervision teaches GUI agents when to look again
tldr: Pricing each GUI model call above each dispatch in RL, atop evidence-checked chunk supervision that forbids using later screenshots, cut OSWorld model calls 31% at higher strict success.
section: agents
also_in: []
subtopic: computer-web-agents
type: method
tags: [gui-agents, agent-rl, cost-reduction, long-horizon-agents, agent-fine-tuning, reward-shaping]
aliases: [LookAgain-CUA, BoundaryTrace, observation boundary learning, boundary supervision, cost-aware RL]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.12163', title: 'When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents', role: origin}
related:
- {id: AG-20261126-07, rel: alternative-to}
- {id: PT-20261210-01, rel: combines-with}
- {id: AG-20261210-02, rel: combines-with}
- {id: PT-20261215-07, rel: alternative-to}
superseded_by: null
---

## Summary

A screenshot-based computer-use agent normally makes one model call per GUI operation, re-reading the whole growing history and a new screenshot each time, even though many consecutive operations are already determined by the current screen; the authors measured multi-operation calls at 2.43% to 6.06% of calls in three open-weight agents and found 35.4% of eligible observation boundaries on 50 OSWorld tasks removable without changing the executed operations. LookAgain-CUA attacks this in three stages. BoundaryTrace builds chunk supervision from existing single-operation AgentNet demos with four language-model roles and a deterministic program, accepting a chunk only when every operation cites checkable evidence available at the chunk start, so hindsight from later screens can justify keeping a boundary but never removing one. The target model then rewrites each chunk in its own style, kept only on exact operation match, and is fine-tuned. Finally, cost-aware RL rewards the task score plus a merge surplus priced by the call cost, minus a dispatch price, both scaled by the score and with a bonus large enough that every strict success outranks every failure. On Qwen3.5-27B over OSWorld, strict success rises from 48.20% to 55.03% with 31.3% fewer model calls and 45.9% lower inference cost, while dispatches per task barely change, so the savings come from fewer observations. Use it when the bill for a screenshot agent is dominated by repeated screenshot-plus-history calls; the pipeline is heavy and only one model size and one desktop benchmark are tested, and the accuracy gain is largely attributable to RL itself.

## Detail

### Problem

A screenshot-based computer-use agent usually makes one model call per GUI operation. Each call re-reads the whole growing history plus a new screenshot, so cumulative input grows superlinearly with the number of calls. Yet many consecutive operations do not need a new look: click a visible search field, type a known query, press Enter. The authors measured that open-weight agents (Qwen3.5-27B, OpenCUA-32B, EvoCUA-32B) issue several operations in only 2.43%, 2.91% and 6.06% of their calls, and stay low even when prompted to batch.

On 50 OSWorld tasks, 35.4% of eligible observation boundaries in Qwen3.5-27B trajectories could be removed without changing the executed operations. Doing so would reduce model calls by 32.7% and input tokens by 42.2%.

### Mechanism

**Computer-use agent (CUA).** An agent that acts on a GUI through mouse and keyboard from screenshots. OSWorld is a benchmark of desktop tasks; *strict success* means the task score $q$ reaches a threshold $\tau_s$.

**Observation boundary.** The point where one response ends and a new screenshot comes back. A *chunk* is the set of operations executed from one response. A *dispatch* is one tool call sent to the executor, so a drag may be two dispatches.

**SFT and RL.** Supervised fine-tuning imitates demonstrations; RL optimises a reward from rollouts.

**Pre-execution support.** An operation has it when the task, history, the starting screenshot and deterministic effects of earlier operations in the chunk suffice to decide it.

**Stage 1: BoundaryTrace (supervision from single-step demos).** Starting from single-operation GUI trajectories (AgentNet), decide for each boundary whether it can be removed, using four language-model roles plus a deterministic program:
1. Boundary Verifier: can this boundary go?
2. Span Proposer: propose longer chunks and re-check support from the chunk's own start screenshot.
3. Evidence Adjudicator: accept or reject each candidate claim by claim. Every operation must cite checkable facts whose sources are the task, a step before the chunk, the start screenshot, or an earlier action in the chunk. Hindsight evidence from later screens can justify *keeping* a boundary but never removing one.
4. Plan Renderer: write thought and action text from the evidence, plus a stop record saying why the chunk ends.

A chunk is supported only if each operation (i) serves the task with arguments justified by the evidence, (ii) has its preconditions met, (iii) would be the same under every plausible outcome of earlier operations, and (iv) does not read or overwrite an output that earlier operations produced and the task still needs.

**Stage 2: self-refined SFT.** The target model (Qwen3.5-27B) rewrites each chunk in its own style, given the history and the plan, without seeing the demonstrated tool calls. A rewrite is kept only if it matches the demonstrated operations one to one with the same material arguments. SFT on the kept rewrites gives BoundaryTrace-SFT.

**Stage 3: cost-aware RL.** For an episode with $M$ model calls and $L$ dispatches, let $B=\sum_j\max(k_j-1,0)$ be the merge surplus (dispatches beyond the first in each response) and $E$ the calls that dispatch nothing. The reward is

$$R=q+\kappa S+q\,a\,(B-E)-q\,(a+b)\,L$$

with $S$ strict success, call price $a$ and dispatch price $b$, $a\gg b$. Merging two non-empty responses raises $R$ by $qa$; adding an unnecessary dispatch lowers it by $qb$, which blocks padding. Efficiency terms are scaled by the score $q$, so failing fast earns nothing; the bonus $\kappa=aM_{max}+bL_{max}$ makes every strict success outrank every failure.

### Why it works

The paper gives two reasons. First, supervision must not use future information: if two states compatible with the current input require different next operations, no open-loop policy can be right in both, and a labeller that picks targets from later screens teaches the student a mixture of incompatible continuations. Requiring evidence available at the chunk start keeps targets a function of what the student sees. Second, the task reward does not change when the same operations are regrouped, so a reward with no call price cannot favour fewer observations; and a call price alone invites padding, hence the dispatch price.

My read: it separates *what can be decided now* (supervised from checkable evidence) from *how much it is worth* (a priced reward).

### Evidence

**Setup.** Qwen3.5-27B on OSWorld; baselines include the base model, task-reward RL (Task-RL) and cost-aware RL without BoundaryTrace supervision (Cost-RL).

**Headline.** Strict success rises from 48.20% to 55.03% for LookAgain-CUA, with 31.3% fewer model calls at 45.9% lower inference cost; dispatches per task barely change, so the savings come from fewer observations.

| Variant | Result |
| --- | --- |
| BoundaryTrace-SFT vs base | 47.00% vs 48.20% strict success, 38.6% fewer calls, under half the cost |
| SFT on original single-op demos | 43.95%, no grouping |
| Plan Renderer text instead of self-rewrites | 36.75% vs 47.00% with self-rewrites; chunk ratio more than doubles |
| RL from BoundaryTrace-SFT, task reward | 55.12% (51.16% from base); chunk ratio falls 66.67% to 26.36% |
| RL from BoundaryTrace-SFT, cost-aware reward | 55.03%; chunk ratio 39.74%; 16.49 vs 18.66 calls; 18.9% lower cost |

Rewards with the full call price make about 16.5 calls per task; those without it about 18.5 (chunk ratios 26% to 28%). The authors also report a browser transfer test; I did not extract its numbers.

### Limitations and open questions

**Authors' limits.** Only desktop screenshot agents, with one browser transfer test; mobile and accessibility-tree agents untested. All trained systems use Qwen3.5-27B; larger agents untested because of compute.

**My read.** The supervision builder uses four LLM roles whose identity and cost I did not extract. The accuracy gain comes largely from RL itself (task-reward RL from BoundaryTrace-SFT reaches the same 55.1%), so the distinct contribution is efficiency, which the paper does show. The reward constants were not extracted. No code link found in the text.

### How to apply

**When:** you run or train a screenshot agent and the bill is dominated by repeated screenshot-plus-history calls.

**Steps.**
1. Log trajectories with per-step screenshots and check which boundaries could be removed using only the start-of-response screenshot, task and history.
2. Build chunk targets with a verifier that must cite pre-chunk evidence; keep a stop reason per chunk.
3. Have your own model rewrite each chunk, and filter rewrites by exact operation match.
4. Fine-tune, then run RL with a call price larger than the dispatch price, both multiplied by the task score.
5. Sweep price scales (0.5x to 4x in the paper) and pick the success-cost point you can afford.

**Pitfall.** A reward that charges only calls teaches padding; a reward with only the task score teaches nothing about batching.

**Smallest experiment.** Without training: prompt your agent with a rule to batch only when operations are determined by the current screen, measure the share of multi-operation calls and the success rate on 50 tasks, then compare with the paper's 2% to 6% baseline rates.

Assessment: Try in an experiment. Large call and cost savings at higher success on OSWorld, but the pipeline is heavy and tested on one model size.

### Connections

Named prior work: OSWorld-Human (annotates groupable human actions to measure efficiency), OpenCUA (one operation per call), ActionEngine (programmatic workflows from application knowledge), batching of feedback-independent actions, and CUA-Gym (grouping can emerge from a call budget). The difference: boundary supervision built from existing demos with an evidence check that forbids using later screenshots, then self-rewritten and followed by a priced RL reward.

**Connections.** Idea 2 (Context Bookmarking) manages the history growth that this idea reduces by taking fewer steps; they stack. Idea 1 (ForeAct) is the training-time counterpart for lookahead: both teach an agent what the *next several actions* are before observing. Related to action chunking in robotics and temporal abstraction in RL.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents](https://arxiv.org/abs/2612.12163) — Evidence-checked boundary supervision plus cost-aware RL raised Qwen3.5-27B strict success on OSWorld from 48.20% to 55.03% while cutting model calls 31.3% and inference cost 45.9%, with dispatches per task roughly unchanged.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: +relation alternative-to PT-20261215-07.
- 2026-12-10: created from bulletin 2026-12-10 (#3).
