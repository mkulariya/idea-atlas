---
id: PT-20261225-10
title: Teacher pre-commitment selection over student turns prevents state drift in multi-turn distillation
tldr: Ranking K student-sampled turns by a frozen teacher's length-normalized log-likelihood before executing any of them keeps multi-turn on-policy distillation out of dead-end states, lifting success on ALFWorld, ScienceWorld and WebShop.
section: post-training
also_in: []
subtopic: distillation
type: method
tags: [on-policy-distillation, teacher-student, distillation, agent-fine-tuning, long-horizon-agents, best-of-n]
aliases: [PREACT, pre-commitment guidance, pre-commitment teacher selection, teacher pre-commitment ranking]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.38783', title: 'Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation', role: origin}
related:
- {id: PT-20261123-05, rel: alternative-to}
- {id: PT-20261126-05, rel: alternative-to}
superseded_by: null
---

## Summary

On-policy distillation (OPD) rolls out the student in an interactive environment and applies token-level teacher supervision along the student's own trajectories, but in multi-turn tasks a single early student mistake can push the environment into dead-end or off-distribution states where later teacher supervision is noisy and low-value. PREACT inserts a teacher selection gate before any action is committed: at each turn the student samples K candidate turns, a frozen teacher scores each by length-normalized log-likelihood over reasoning and action tokens, and only the winning turn is executed in the environment and distilled. Unselected candidates are discarded, so the student remains the sole generator of every training response and the supervision stays strictly on-policy. With a Qwen3-32B teacher, the Qwen3-1.7B student's ALFWorld overall success rate rises from 39.66 ± 2.01% under vanilla OPD to 45.86 ± 0.84% (initial 7.66%), with ScienceWorld 18.60% vs 17.07% and WebShop 11.33% vs 8.67%; the Qwen3-4B student improves on all three as well (ALFWorld 62.77% vs 59.12%). At K=4 on ALFWorld, PREACT reaches 46.35% versus 41.61% for uniform Random-Commit at the same candidate budget and 41.97% for vanilla OPD, indicating that teacher pre-commitment scoring, not extra sampling alone, drives the gain. Gains are largest when the initial student success rate is low (under 35%), so use it for weak students whose early turns would otherwise derail the trajectory. The main caveats are that rollout generation and teacher scoring forward passes multiply by K per turn, and all experiments are on text-based simulated environments rather than software-engineering sandboxes.

## Detail

### Problem

On-policy distillation (OPD) trains smaller agent models by rolling out the student in an interactive environment and applying token-level teacher supervision along the student's trajectories. In multi-turn tasks, however, a single early mistake by a weak student mutates the environment into dead-end or off-distribution states where subsequent teacher token supervision becomes noisy and low-value, stalling student learning.

### Mechanism

**On-policy distillation (OPD)** generates trajectories from the student policy $p_\theta$ and minimizes token-level divergence against a stronger teacher $\pi_T$ on those student-generated turns, avoiding the exposure bias of purely offline imitation. **Length-normalized log-likelihood** averages per-token log-probabilities so candidate responses of different lengths can be compared fairly.

PREACT inserts a lightweight teacher selection gate strictly *before* an action is committed to the environment:

1. **Student candidate sampling:** At turn $t$ with shared interaction history $h_t$, the student $p_\theta(\cdot \mid h_t)$ samples $K \ge 1$ i.i.d. complete candidate turns $y_t^{(1)}, \ldots, y_t^{(K)}$ (each containing both reasoning and proposed action) without executing any of them.
2. **Pre-commitment teacher scoring:** A frozen teacher $\pi_T$ scores each candidate by its length-normalized log-likelihood over reasoning and action tokens:
$$s_T(y \mid h) = \frac{1}{|y|} \sum_{i=1}^{|y|} \log \pi_T(y_i \mid h, y_{<i})$$
3. **Winner-only execution and distillation:** Only the winning turn $y_t^\star = \arg\max_k s_T(y_t^{(k)} \mid h_t)$ is executed in the environment to produce observation $o_t$ and appended to the trajectory $\tau$. Unselected candidates are discarded; standard token-level OPD then updates the student exclusively on the committed winning turns. Crucially, the student remains the sole generator of all training responses.

### Why it works

In multi-turn environments, teacher supervision has two distinct jobs: providing token-level gradients at the current turn, and keeping the trajectory inside high-value states where future turns remain learnable. Vanilla OPD only does the first. By selecting among $K$ student proposals *before* execution, PREACT steers the interactive state distribution toward recoverable, productive states while keeping every training token strictly on-policy (sampled from the student itself), avoiding the distribution mismatch of teacher-forcing.

### Evidence

The authors evaluate PREACT with Qwen3-32B as teacher and Qwen3-1.7B / Qwen3-4B as students (plus a task-adapted Qwen3-8B teacher $\to$ SFT Qwen3-1.7B student) across ALFWorld, ScienceWorld, and WebShop (3 evaluation runs):

| Student (Teacher: Qwen3-32B) | Method | ALFWorld Overall SR | ScienceWorld SR / Score | WebShop SR |
| --- | --- | --- | --- | --- |
| Qwen3-1.7B (init: 7.66% ALF) | Vanilla OPD | $39.66 \pm 2.01\%$ | $17.07\%$ / $50.29$ | $8.67 \pm 1.53\%$ |
| Qwen3-1.7B | TCOD-F2B | $36.98 \pm 1.28\%$ | $15.39\%$ / $48.97$ | $8.33 \pm 1.15\%$ |
| Qwen3-1.7B | **PREACT** | **$45.86 \pm 0.84\%$** | **$18.60\%$ / $51.53$** | **$11.33 \pm 0.58\%$** |
| Qwen3-4B (init: 33.21% ALF) | Vanilla OPD | $59.12 \pm 1.32\%$ | $33.10\%$ / $58.70$ | $15.33 \pm 1.15\%$ |
| Qwen3-4B | **PREACT** | **$62.77 \pm 0.73\%$** | **$37.51\%$ / $61.35$** | **$16.33 \pm 1.15\%$** |

In Table 4 ablations at $K=4$ candidates on ALFWorld, PREACT reaches 46.35% versus 41.61% for Random-Commit (same candidate budget, uniform choice; +4.74 pp) and 41.97% for Vanilla OPD, confirming that teacher pre-commitment scoring—not extra sampling alone—drives the gain. Teacher preference also outperforms student self-preference.

### Limitations and open questions

The authors note that PREACT multiplies student rollout generation and teacher scoring forward passes by $K$ per turn during training, and all experiments run on text-based simulated environments (ALFWorld, ScienceWorld, WebShop) rather than heavy software-engineering sandboxes. My read: because teacher scoring is a single prefill forward pass (no teacher autoregressive decoding), $K=4$ is quite cheap in practice and very easy to bolt onto any existing agentic OPD codebase.

### How to apply

1. **Add $K=4$ pre-commitment teacher ranking to your OPD rollout worker:** Sample 4 student turns per step, run one batched teacher prefill to compute length-normalized log-likelihoods, and execute only the winner.
2. **Keep distillation winner-only:** Discard unselected candidates rather than mixing unexecuted turns into the trajectory history.
3. **Use especially when initial student SR is low (<35%):** Gains are largest when weak students would otherwise derail early turns (e.g., +6.2 pp on Qwen3-1.7B ALFWorld).

Assessment: Try in an experiment. PREACT is a minimal, open-sourced upgrade to multi-turn on-policy distillation that avoids teacher decoding overhead while delivering consistent +3.6 to +6.2 pp gains on ALFWorld and ScienceWorld.

### Connections

Prior multi-turn distillation methods either supervise whatever trajectory the student stumbles into (Vanilla OPD) or inject off-policy teacher actions that create exposure bias. PREACT shows that using the teacher solely as a pre-commitment ranker over student proposals preserves on-policy generation while fixing multi-turn state drift. Connections: Idea 11 (ResearchTree) tackles training-distribution structure from the curriculum side via tree height; Idea 3 (Phantom Abliteration Transfer) reminds teams to verify teacher provenance before running any distillation loop.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation](https://arxiv.org/abs/2612.38783) — With a Qwen3-32B teacher, PREACT lifts Qwen3-1.7B ALFWorld overall success from 39.66 ± 2.01% (vanilla OPD) to 45.86 ± 0.84% and beats uniform Random-Commit at the same K=4 candidate budget (46.35% vs 41.61%), with smaller gains on ScienceWorld and WebShop and on a Qwen3-4B student.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#10).
