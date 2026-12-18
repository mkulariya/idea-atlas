---
id: PT-20261218-07
title: Screening clean-vs-draft continuations stops discarded wrong drafts from poisoning RLVR reasoning
tldr: A stop-gradient forward-KL screening loss, matching a policy's predictions with and without a failed same-problem draft in context, cuts draft-induced reasoning loss from 20.63 to 8.33 points at 9% extra compute.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [rlvr, reasoning-rl, auxiliary-loss, kl-divergence, distribution-shift, agent-rl]
aliases: [MPO, Markov-Consistent Policy Optimization, Route B, Unified MPO, draft-screening loss]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 74
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.26098', title: 'When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning', role: origin}
related:
- {id: PT-20261207-01, rel: alternative-to}
- {id: PT-20261126-08, rel: alternative-to}
superseded_by: null
---

## Summary

During multi-attempt math reasoning, self-correction or long-horizon agent execution, an abandoned earlier attempt often stays in the context alongside a corrected working state; even when explicitly marked obsolete, it shares the problem's variables and plausible steps and pulls GRPO-trained solvers back toward wrong arithmetic. MPO (Markov-Consistent Policy Optimization) adds to GRPO an asymmetric self-distillation loss built from existing rollouts at zero inference overhead: from each mixed group of 8 rollouts it splits one successful response at a balanced boundary into a working state s and a continuation suffix y, pairs them with a failed same-problem attempt h marked obsolete, and teacher-forces the same y under clean context (q, s) and draft-exposed context (q, h, s). The loss is the per-token full-vocab forward KL from the stop-gradient clean distribution to the draft-conditioned one, combined with the GRPO gradient under a cap of 0.2||g_R||_2 so a few mixed pairs cannot destabilise the main RL update (lambda = 0.05). In length-controlled testing on MATH-E10 with Qwen3-4B-Base, replacing an equal-length unrelated draft with a same-problem error drops GRPO by 20.63 points, and Route B (basic MPO) gains 12.70 points on the wrong-draft condition while changing the unrelated condition by only 0.40 points, shrinking the matched penalty to 8.33 points at ~9% extra GPU-hours. Across public benchmarks Route B reaches the highest macro Avg@8, +1.85 points over GRPO (Holm-adjusted p = 0.0132), while Unified MPO costs +23% GPU-hours and gains only +1.07 points (p = 0.821). Use it when you run GRPO/RLVR on multi-step reasoning or iterative agent trajectories where failed attempts remain visible in context, starting with Route B rather than the re-entry variant. The main caveats are a single training seed (42) and small paired development panels (63 and 50 questions), and when a harness knows the exact boundary, deleting the obsolete draft outright still beats leaving it in context.

## Detail

### Problem

During multi-attempt math reasoning, self-correction, or long-horizon agent execution, an abandoned earlier attempt often stays in the context window alongside a corrected working state. Even when explicitly marked obsolete, a failed same-problem draft shares the exact variables and plausible steps of the target problem, silently pulling GRPO-trained solvers back toward wrong arithmetic and costing over 20 percentage points of accuracy.

### Mechanism

A **Markov state** $s$ contains all information needed to finish a problem, making the continuation $Y$ conditionally independent of earlier discarded history $H$: $Y \perp H \mid (Q, S)$. **Stop-gradient** ($\operatorname{sg}[\cdot]$) treats a tensor as a fixed target during backpropagation so gradients update only the student branch. **Forward KL divergence** $D_{\mathrm{KL}}(\operatorname{sg}[p_t] \parallel u_t)$ pushes the draft-conditioned distribution $u_t$ to cover every token the clean distribution $p_t$ assigns probability to.

Markov-Consistent Policy Optimization (**MPO**) augments standard GRPO with an asymmetric self-distillation loss over existing rollouts, adding zero inference overhead:
1. **Pair construction:** Sample $G = 8$ rollouts per problem and grade final answers with a binary verifier. For any mixed group (containing both successes and failures), split a successful response at a balanced text boundary between 30% and 60% of its length into a working state $s$ and continuation suffix $y$ ($\ge 32$ tokens, scoring up to 1,024 tokens). Pair $(q, s, y)$ with a failed same-problem attempt $h$ (stripped of its final answer marker), forming clean context $c = (q, s)$ and draft-exposed context $w = (q, h, s)$ with $h$ explicitly marked obsolete (up to 2 pairs/group).
2. **Matched-position screening:** Teacher-force the same continuation $y$ under both contexts to obtain $p_t = \pi_\theta(\cdot \mid c, y_{<t})$ and $u_t = \pi_\theta(\cdot \mid w, y_{<t})$, and minimize
$$\mathcal{L}_S = \frac{1}{|\mathcal{P}|}\sum_{\mathcal{P}}\frac{1}{|y|}\sum_{t=1}^{|y|} D_{\mathrm{KL}}\!\left(\operatorname{sg}[p_t] \parallel u_t\right).$$
3. **Bounded gradient combination:** Combine the GRPO gradient $g_R$ (clip $[0.8, 1.2]$, ref KL $\beta = 0.01$) and screening gradient $g_S$ before global clipping via $g_{\text{total}} = g_R + a g_S$ with
$$a = \lambda \min\!\left(1, \frac{0.2\|g_R\|_2}{\lambda\|g_S\|_2 + 10^{-12}}\right), \quad \lambda = 0.05.$$
**Unified MPO** additionally queues saved states for up to 3/8 of the next batch (re-entry) and constructs 512-token screening pairs for all-correct and all-wrong groups.

### Why it works

Final-answer RLVR rewards cannot distinguish whether a solver made an arithmetic slip or got anchored to an obsolete variable assignment from an earlier draft. Teacher-forcing the identical continuation $y$ under $c$ and $w$ removes branching noise and supplies a dense token-level gradient ($u_t - p_t$ on logits) teaching the attention layers to ignore obsolete drafts. Bounding $a$ at $0.2\|g_R\|_2$ prevents a handful of mixed pairs from destabilizing the main RL update.

### Evidence

Trained on Qwen3-4B-Base (rank-32 LoRA, $\alpha=64$, AdamW $10^{-5}\to 10^{-6}$, 132,336 rollouts/arm on 16,542 DAPO-Math-17K questions), the authors compare GRPO, DAPO, RISE, MRT, SCoRe, VinePPO, Route B (basic MPO), and Unified MPO (Tables 1–3, Figure 3):
- **Length-controlled draft interference (MATH-E10, 63 paired questions, Avg@4):** Replacing an equal-length unrelated draft with a same-problem error drops GRPO by **20.63 points**. Route B gains **+12.70 points** on Wrong ($[4.37, 21.03]$) while changing Unrelated by only **+0.40 points**, shrinking the matched same-problem penalty from 20.63 to **8.33 points** ($-12.30$, $[-21.83, -2.78]$). On all 120 original questions, Route B gains +6.46 points ($[2.29, 10.63]$).
- **DAPO Dev (50 paired questions):** Unified MPO gains **+19.50 points** on Wrong ($[11.00, 28.50]$) and +9.50 on Clean ($[1.50, 17.50]$), though the gap-reduction CI spans zero ($[-22.00, 2.00]$).
- **Public transfer (MATH-500, Minerva, OlympiadBench, AIME 24–25, GPQA Diamond, Avg@8):** Route B achieves the highest macro Avg@8, beating GRPO by **+1.85 points** ($[1.01, 2.70]$, Holm-adjusted $p = 0.0132$) at only **~9%** extra GPU-hours (Unified MPO costs +23% GPU-hours and gains +1.07 pts, $p=0.821$). On 61 Minerva OOD-History problems, Route B improves Wrong by +6.35 points and Clean by +9.63 points, so the Clean-minus-Wrong gap actually widens by +3.28 points.

### Limitations and open questions

The main 4B comparison uses a single training seed (seed 42), and the paired development panels are small (63 and 50 questions). Crucially, the authors note that when a harness knows the exact boundary between an obsolete draft and a clean state, deleting the draft outright (the Clean view) still beats leaving it in context, and on Minerva OOD-History the Clean-minus-Wrong gap widened. My read: the discipline of controlling for draft length with an unrelated-problem insert is exemplary, and Route B's +1.85 macro public Avg@8 at +9% compute makes it a low-risk add-on to any GRPO math/code pipeline.

### How to apply

If you run GRPO/RLVR on multi-step reasoning or iterative agent trajectories where failed attempts remain visible in context: start with **Route B** (skip Unified MPO's re-entry first—it costs 23% extra compute for weaker public transfer). From each mixed group ($G = 8$), split one success at ~45% length, prepend a failed attempt from the same group marked obsolete, compute full-vocab forward KL on up to 1,024 suffix tokens with stop-gradient on the clean branch, and cap the screening gradient norm at $0.2\|g_R\|_2$ with $\lambda = 0.05$. Smallest experiment: evaluate your current RLVR checkpoint on 50 problems with (a) clean midpoint state, (b) unrelated draft + state, and (c) failed same-problem draft + state; if (b)-(c) exceeds 10 points, add Route B screening for 100 steps.

Assessment: Try in an experiment. Simple 9%-overhead GRPO add-on that measurably reduces same-problem draft poisoning and improves public math macro Avg@8 by +1.85 points.

### Connections

Self-correction RL methods (SCoRe, RISE, MRT) train models to revise answers using outcome rewards alone, while R-Drop and SPAR align symmetric views or perturb distant prefixes. MPO exploits natural mixed-outcome GRPO groups to construct asymmetric clean-vs-same-problem-error pairs at matched token positions.

**Connections:** Pairs with Idea 5 (both extend GRPO with lightweight auxiliary fixes to cure specific behavioral failure modes) and Idea 8 (which handles obsolete context at the *inference-system* level via context compaction and KV cache recovery, whereas MPO hardens the model's *weights* when obsolete drafts stay in the prompt).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning](https://arxiv.org/abs/2612.26098) — On Qwen3-4B-Base, MPO's clean-vs-draft forward-KL screening loss shrinks the length-controlled same-problem draft penalty on MATH-E10 from 20.63 to 8.33 points at ~9% extra GPU-hours and lifts macro public Avg@8 by +1.85 points over GRPO (Holm-adjusted p = 0.0132), with a single training seed and small paired panels.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: created from bulletin 2026-12-18 (#7).
