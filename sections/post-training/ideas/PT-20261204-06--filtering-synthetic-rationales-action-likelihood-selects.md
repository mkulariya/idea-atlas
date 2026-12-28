---
id: PT-20261204-06
title: Filtering synthetic rationales by action likelihood selects hindsight leaks; hide the action's arguments instead.
tldr: Rationales written with the action visible pass an action-likelihood filter about thirty times as often as action-blind ones; giving the writer only the action's kind removes most of the gap.
section: post-training
also_in: []
subtopic: sft-data
type: finding
tags: [synthetic-reasoning-data, privileged-information, teacher-student, coding-agents, agent-fine-tuning]
aliases: [sufficiency-score filtering, action-grounded rationale synthesis, hindsight leak, Trajector-SWE-20K]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 3, leverage: 3, novelty: 3, surprise: 4}
power: 67
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.02919', title: 'Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories', role: origin}
related:
- {id: PT-20261228-07, rel: alternative-to}
superseded_by: null
---

## Summary

Real coding-agent trajectories record actions with almost no reasoning: in 20,000 sessions and 775K assistant turns only 17.6 non-empty reasoning blocks appear per 100 turns, and provider-side full chains are unavailable. The paper asks a model to write the missing rationale for each empty position and considers filtering candidates by a sufficiency score s(r), the increase in the frozen student's log-probability of the true action given the rationale. Measuring that filter, rationales written with the action visible pass a 3.0-nat threshold 49.6% of the time versus 1.6% of rationales written without it, about thirty times as often, and 28.2% of checkable full-action rationales contain a literal entity leak versus 1.0% under coarse conditioning. The proposed repair is to give the writer the context and only the kind of the next action, discard candidates that name entities absent from the context, and select the highest-scoring candidate only among those at the same position. Training a 7B student with LoRA on about 140 sessions leaves held-out real-thinking perplexity at 7.773 versus 7.741 when native reasoning is kept, and raises the log-probability of held-out true actions by 3.9% over that baseline across four seed pairs, a gain that disappears in a format-aligned variant. Use it when you synthesize reasoning for logged behavior: never threshold an action-likelihood score on rationales written with the action visible. The main caveat is that task completion is never measured, the selection step is not ablated, and the scorer sees the true action.

## Detail

### Problem

Trajectories from deployed coding agents are an attractive source of post-training data, but they record actions with little reasoning: in 20,000 sessions and 775K assistant turns the authors find only 17.6 non-empty reasoning blocks per 100 turns, so more than 82% of turns carry no reasoning supervision. The full chains are held by providers and recent models return only a summary, so the reasoning cannot be recovered. The obvious repair is to ask a model to write a rationale for each action and keep those under which a student assigns the true action a high probability. The paper shows this filter is dominated by *hindsight*: rationales written with the action visible score far higher than honest ones, so the filter rewards copying. Training on such rationales gives supervision that cannot be reproduced at inference time, when the action is not yet known.

### Mechanism

**Reasoning (thinking) block.** Text a model writes before acting; here, per assistant turn in a coding-agent session.

**Sufficiency score.** $s(r)=\log P(a_t\mid c_t,r)-\log P(a_t\mid c_t)$ under a frozen student model, where $c_t$ is everything visible before step $t$, $r$ is the rationale and $a_t$ is the true action. It measures how much the rationale raises the probability of the true action, in nats (natural-log units).

**Hindsight leak.** A rationale that uses information only available once the action is known (file names, line numbers, content).

**Perplexity.** The exponential of mean negative log-likelihood; lower means the model predicts the text better.

**LoRA.** Low-rank adapters for cheap fine-tuning.

The method takes only context $c_t$ and action $a_t$, so it works on sessions with no thinking blocks.

1. **Coarse conditioning.** The writer (a frozen, untuned prompt; DeepSeek-V3.2 in the experiments) sees $c_t$ and the *kind* of $a_t$ (read a file, run a command, edit a file), but not its arguments.
2. **Several candidates** per empty position.
3. **Leak check.** Search for entities (paths, identifiers, line numbers) that appear in the rationale and in $a_t$ but not in $c_t$, and discard those candidates.
4. **Selection within position.** Keep the candidate with the highest $s(r)$ under the frozen student, comparing candidates only with others at the same position. No absolute threshold is used.
5. **Insert** the selected rationale only at empty positions; native thinking is kept.

The reason for the design: the rationale with the highest sufficiency is the one that states the target of the action, so sufficiency and *derivability* from the context are in tension. Restricting the writer's input handles this at the source, instead of filtering after the fact.

### Why it works

The authors' reasoning: a filter on $s(r)$ with a fixed threshold measures how the rationale was written, not whether it is a reasonable thought. Their example: before writing a docs file, rationales written without the action score -5.43 nats and with only the kind -5.34 nats, while one written with the full action ("I will call the Write tool with content: ..." copying the file's opening) scores +199.28. Comparing candidates only within a position removes the dependence on how the candidates were written, because all share the same conditioning.

My read: this is the same hint-leak problem as in STaR's rationalization, handled by restricting inputs rather than by filtering outputs. The kind hint is itself information about the action, so some leakage remains; the authors say that no arm was trained on action-blind rationales.

### Evidence

**Hindsight measurement (Figure 2).** 250 positions; the writer here is the 7B student run locally. Threshold $s(r)\ge 3.0$ nats: 49.6% of rationales written with the action visible pass, versus 1.6% of those written without it, about thirty times as often. On a calibration sample of 400 positions, 25 of 2,400 candidates (1.0%) contain a literal leak under coarse conditioning, versus 28.2% of 124 checkable rationales from a different writer shown the full action.

**Training (Table 1).** Student: one 7B model with LoRA; four arms from the same 296 sessions and a 25M-token budget (B- on 150 sessions, B on 141, R on 140, R-dense on 138). Seed variation is 0.1-0.6% on M1 and 0.003-0.019 on M2. M1 is held-out real-thinking perplexity: 9.490 with native reasoning removed (B-) versus 7.741 when kept (B), an 18.4% reduction. Adding synthesized reasoning (R) leaves M1 unchanged (7.773). M2 is the log-probability of held-out true actions: R improves over B by 3.9% on average across four seed pairs (range 3.4-4.5%), but the gain is absent in a format-aligned variant (Appendix G), and R-dense (about 14,937 rationales versus about 10,632, including unscored first candidates) is within noise of R.

**Dataset.** Trajector-SWE-20K: 20,000 consented sessions, redacted, credential-screened, decontaminated, deduplicated.

### Limitations and open questions

**Stated by the authors:** task completion was never measured; both metrics are proxies, evaluated on one 7B student trained with LoRA on about 140 sessions. The selection step was not tested in isolation, and its scorer uses the true action, so the selected candidates may favor ones that commit to that action. The kind hint raises the selection score, and the leak check catches only named entities. The rationales and trajectories come from different model families.

My read: the 18.4% M1 gain comes from keeping *native* reasoning, not from the method. The method-specific evidence is the 3.9% M2 gain, which is small, partly circular (M2 uses the same quantity as the selector) and vanishes in one variant. The hindsight measurement (thirty-fold gap) is the sturdier finding.

### How to apply

**When:** you plan to synthesize reasoning or explanations for trajectories, tool calls or answers from logged behavior.

**Steps:**

1. Do not threshold a likelihood score of the true action on rationales written with that action visible.
2. If you need the action to ground the rationale, give the writer only its type.
3. Generate several candidates, discard those that name entities found only in the action, and pick the best within each position.
4. Keep native reasoning wherever it exists.
5. Evaluate on a downstream task, not only on action log-probability.

**Pitfalls:** the leak check misses hindsight that names nothing specific.

**Smallest experiment:** 250 positions, two prompt conditions (action hidden versus visible), same writer. Compute the pass rate at a fixed threshold to see if your own pipeline has the same gap.

Assessment: Watch. The hindsight pass-rate gap is a useful warning, but the training benefit is small and only measured on proxies.

### Connections

Closest prior work, as the authors name it: Context-CoT (Jin et al., 2026) finds that a teacher shown the answer writes post-hoc rationalizations and that hiding the answer fixes this; STaR keeps rationales leading to the correct answer, with an answer hint on failures; Quiet-STaR trains thoughts that help predict later text. Different here: the action cannot be hidden completely, since it is the only link between rationale and trajectory, so the authors give a coarse version of it and quantify with a thirty-fold pass-rate gap how strongly a likelihood filter prefers hindsight.

**Connections.** Related to idea 7: a score that can be gamed shifts what training rewards. It is an alternative to thresholding with a verifier, and it combines with outcome-verified filtering for coding agents.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories](https://arxiv.org/abs/2612.02919) — Rationales written with the action visible passed a 3.0-nat sufficiency threshold 49.6% of the time versus 1.6% for action-blind ones, and training on action-kind-conditioned rationales raised held-out true-action log-probability 3.9% over the native-reasoning baseline while leaving held-out perplexity at 7.773 versus 7.741.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: +relation alternative-to PT-20261228-07.
- 2026-12-04: created from bulletin 2026-12-04 (#6).
