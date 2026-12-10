---
id: PT-20261210-01
title: Training agent states to forecast branch-consistent future action sketches cuts dead-end entry
tldr: Training-only heads make each agent action's hidden state forecast distributions over the next eight action sketches, tied across steps; dropping the heads at serving time cuts dead-end entry from 9.7% to 3.4%.
section: post-training
also_in: [agents]
subtopic: other
type: method
tags: [agent-fine-tuning, world-models, long-horizon-agents, planning-search, teacher-student, test-time-compute]
aliases: [ForeAct, latent future-action prediction, LAP, plan-consistency regularization, PCR, effective lookahead depth, ELD, action myopia]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 4}
power: 75
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-10'
sources:
- {arxiv: '2612.12987', title: 'ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching', role: origin}
related:
- {id: AG-20261207-05, rel: alternative-to}
- {id: AG-20261204-05, rel: alternative-to}
- {id: AG-20261210-03, rel: combines-with}
- {id: PT-20261210-07, rel: alternative-to}
superseded_by: null
---

## Summary

Agents fine-tuned with next-token prediction on demonstrations learn actions that are plausible given the history, but nothing in that loss asks whether the task is still reachable afterwards, so a plausible early step such as cancelling a ticket before checking fare rules can leave no valid completion; the authors call this action myopia. ForeAct keeps the plain single-pass ReAct loop and adds training-only losses: a frozen Qwen3-32B teacher samples K=8 continuations of up to H=8 future actions per prefix, failed and dead-end continuations kept on purpose, and one two-layer MLP head per horizon on the last-token state of each action predicts the branch-averaged distribution over coarse action sketches under a horizon curriculum. A plan-consistency term (PCR) pulls each step's forecast of a future action toward the forecast made one step later, with entropy-based weights that relax the tie where teacher branches disagree. Fine-tuning Qwen3-8B on tau2-Bench Airline and Retail, AppWorld and SWE-bench Verified from the same demonstrations beats ReAct-SFT by 8.6 macro-average points and cuts dead-end entry on tau2-Bench from 9.7% to 3.4%, while at deployment all heads are deleted so latency matches ReAct-SFT. The ablation says the tie is the part that matters: without PCR the macro gain is -0.2 points, within a +0.4-point noise floor, and dead-end entry rises to 12.4%. Use it when you fine-tune a tool-calling agent on demonstrations and see irreversible mistakes; the main caveats are a single backbone (Qwen3-8B), a hand-designed sketch map per benchmark, and roughly 120 GPU-hours of teacher sampling plus 190 GPU-hours of fine-tuning across four benchmarks.

## Detail

### Problem

Agents that call tools one action at a time are trained with next-token prediction on demonstrations. That loss rewards an action that is plausible given the history. It never asks whether the rest of the task is still reachable afterwards. Refunds, cancellations and file deletions cannot be undone, so a plausible early step can leave no valid completion. The authors call this *action myopia*. In their flight example, an agent cancels a ticket before checking the fare rules, finds the fare is non-refundable, and the task is lost several actions before any error appears.

Test-time search (Tree of Thoughts, LATS) multiplies inference cost, and multi-token prediction spends capacity on surface tokens rather than decisions.

### Mechanism

**ReAct loop.** The agent alternates actions (tool calls) and observations, decoding one action at a time.

**Boundary state.** The final-layer hidden state at the last token of action $a_t$, before the observation $o_t$ arrives. Call it $s_t$.

**Action sketch.** A coarse label for an action, such as tool name plus primary argument slot, with values that do not change the decision dropped. The sketch map $\zeta$ also separates reversible from irreversible operations of the same tool (41 labels for tau2-Airline, 58 for Retail, 132 for AppWorld, 96 for SWE-bench Verified).

**Effective lookahead depth (ELD).** The authors' probe of how far ahead a policy's state carries decision-relevant information: remove a linear probe's subspace for horizon $h$ from $s_t$, measure the shift in the next-action distribution minus the shift from removing a random subspace; ELD is where that difference first stops being positive.

**1. Sample teacher continuations.** For each prefix and executed action, a frozen Qwen3-32B teacher produces $K=8$ independent continuations of up to $H=8$ future actions. On tau2-Bench the continuations resample both the teacher's actions and the simulated user's replies. Failed and dead-end continuations are kept on purpose: 18.6% of continuations reach a dead end within $H$ actions and 34.2% fail.

**2. Build per-horizon targets.** Map each future action to its sketch and average over continuations:

$$\hat p_t^{(h)}(z)=\frac{1}{|\mathcal K_{t,h}|}\sum_{k\in\mathcal K_{t,h}}\mathbf 1[\zeta(a^{(k)}_{t+h})=z]$$

Here $\mathcal K_{t,h}$ is the set of continuations that reach horizon $h$ and $z$ is a sketch label. If five of eight continuations check fare rules and three cancel the ticket, the next-action target puts 5/8 on the fare query and 3/8 on the irreversible cancel.

**3. Latent Future-Action Prediction (LAP).** One lightweight two-layer MLP head per horizon predicts $q_t^{(h)}$ from $s_t$ and is trained by cross-entropy against $\hat p_t^{(h)}$. A curriculum opens horizons $h\le2$ for the first 25% of updates, $h\le4$ until 60%, then all $h\le H$.

**4. Plan-Consistency Regularization (PCR).** The forecast made at step $t$ for action $a_{t+h}$ and the forecast made one step later (head $h-1$ at $s_{t+1}$) refer to the same action. PCR pulls the earlier forecast toward the later one with a stop-gradient on the later one:

$$\mathcal L_{cons}=\tfrac{1}{|\mathcal V|}\sum_{(t,h)}\tfrac{\alpha_t^{(h)}}{|\mathcal K_{t,h}|}\sum_k \mathrm{KL}\big(\mathrm{sg}[\tilde q_k]\,\|\,q_t^{(h)}\big),\quad \alpha_t^{(h)}=1-\mathrm{ent}(\hat p_t^{(h)})$$

$\mathrm{sg}$ is stop-gradient and $\mathrm{ent}$ is entropy normalised by $\log\min(|\mathcal K|,|\mathcal Z|)$. Where the teacher branches disagree, $\alpha$ is small and the tie relaxes instead of averaging distinct branches.

**5. Total loss and deployment.** $\mathcal L=\mathcal L_{NTP}+\lambda\mathcal L_{fut}+\mu\mathcal L_{cons}+\eta\mathcal L_{succ}$ with $\lambda=0.3$, $\mu=0.1$, $\eta=0.05$ ($\mathcal L_{succ}$ trains a success head used only in optional mode B). In mode A all heads are deleted and the agent is the plain single-pass ReAct loop.

### Why it works

The authors' account is that the boundary state must now encode which future actions remain likely, including irreversible ones. Their probes support part of this: ELD tracks task gain across every sweep, and controls without future targets or PCR stay at ELD 2.3 and 2.4.

Without PCR, adjacent boundary states fit independently sampled branches and encode conflicting commitments to the same future action; dead-end entry then rises above even the plain fine-tuned baseline.

My read: a demonstration shows one future; eight teacher continuations show a distribution, including the futures that fail.

### Evidence

**Setup.** Qwen3-8B fine-tuned separately on tau2-Bench Airline and Retail, AppWorld and SWE-bench Verified from the same demonstrations and the same update-token budget. Five seeds, three rollouts per task and seed, temperature 0.7, top-p 0.95. Baseline is ReAct-SFT (ReAct agent fine-tuned on the same demonstrations).

**Main results (Table 2, text).**

| Quantity | ReAct-SFT / control | ForeAct |
| --- | --- | --- |
| Macro-average success gain | baseline | +8.6 points |
| Deployment-matched multi-token-prediction control | +2.0 points | 4.3x that gain |
| SFT on the teacher continuations | +0.7 points | n/a |
| Dead-end entry, tau2-Bench | 9.7% | 3.4% |
| ELD, Airline / Retail | 2.1 / 2.2 | 6.5 / 6.1 |
| LATS started from mode A policy | 43.4% macro | 52.6% macro |

**Cost.** Mode A has the latency of ReAct-SFT; training pays about 120 GPU-hours of teacher sampling plus 190 GPU-hours of fine-tuning across the four benchmarks. Mode B adds 4.8% tokens at 1.05x latency for a further 2.1 points.

**Ablations (Table 4).** Removing PCR costs the most, 8.8 points; surface-token targets 6.6; a single continuation 6.2; coarser operation-level sketches 4.4. Without PCR the macro gain is -0.2 points, within a +0.4-point noise floor, and dead-end entry is 12.4%. Without branch weighting the gain falls to 1.7 points. Predicting past sketches gains +0.7. A trunk-updating outcome loss on the same trajectories gains 1.4 points against 10.4 for ForeAct (averaged over Airline and Retail).

**Scale.** From 4B to 32B backbones the gain rises from 6.4 to 11.2 points.

### Limitations and open questions

**Authors' stated limits.** An audit of 200 external failures: 42% are horizon overflow (first irreversible action more than $H$ visible actions before the failure), 26% execution errors, 18% sketch aliasing (the sketch map merges actions with different effects), 14% teacher-support failures. The authors say it should still be paired with permission checks and rollback.

**Not tested / my read.** One base model (Qwen3-8B). The sketch map is hand-designed per benchmark; a schema-only map without the reversible/irreversible split kept 94% of the gain. The teacher is larger (Qwen3-32B), so some gain may be teacher knowledge; the controls (SFT on teacher continuations +0.7) argue against that but do not remove it. I found no code link in the text.

### How to apply

**When:** you fine-tune a tool-calling agent on demonstrations and see irreversible mistakes (cancel before check, delete before confirm).

**Steps.**
1. Define a sketch map: tool name plus primary argument slot, splitting reversible from irreversible variants.
2. Sample $K=8$ continuations of length $H=8$ per prefix from a teacher; keep failed ones.
3. Add one MLP head per horizon on each action's last-token state; train with cross-entropy plus PCR and the horizon curriculum, starting with $\lambda=0.3$, $\mu=0.1$ (the gain stays at 6.8 points or more when either is halved or doubled).
4. Drop the heads at serving time.

**Pitfall.** Skipping PCR or its entropy weight erases the benefit.

**Smallest experiment.** On one tool environment with a few irreversible actions, fine-tune twice from identical demonstrations (with and without LAP+PCR, $H=4$ to save compute) and compare dead-end rate on 100 held-out tasks over three seeds.

Assessment: Try in an experiment. Large, ablated gain from a training-only change with no serving cost, but it rests on one backbone and a hand-built sketch map.

### Connections

Closest prior work, as the paper names it: multi-token prediction (Gloeckle et al.), future summary prediction (Mahajan et al.), Semformer, and test-time search such as LATS. The difference is the target and its coupling: per-horizon *distributions* over action sketches estimated from several continuations, tied across consecutive steps with an entropy-based branch weight, then discarded at deployment. The paper's own ablation says the tie (PCR) is the part that matters.

**Connections.** Idea 7 (OSCP) reaches a similar place from another direction: an auxiliary prediction loss on shared policy parameters that predicts what happens next in the environment, with no inference cost. Two groups converging on "predict the structure of the future during training, not at inference" is the reason both are marked as converging. Idea 3 (LookAgain) attacks the cost of the observe-act loop at inference; ForeAct is the training-side counterpart. It composes with test-time search, as the LATS result shows, and is an alternative to action-level search such as LATS.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching](https://arxiv.org/abs/2612.12987) — Per-horizon heads on agent boundary states predict branch-averaged action-sketch distributions and are tied across steps, raising macro success 8.6 points over ReAct-SFT across tau2-Bench Airline/Retail, AppWorld and SWE-bench Verified and cutting dead-end entry on tau2-Bench from 9.7% to 3.4%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-10: +relation alternative-to PT-20261210-07.
- 2026-12-10: +relation combines-with AG-20261210-03.
- 2026-12-10: created from bulletin 2026-12-10 (#1).
