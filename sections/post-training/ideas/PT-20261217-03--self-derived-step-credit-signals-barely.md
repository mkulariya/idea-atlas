---
id: PT-20261217-03
title: Self-derived step-credit signals barely track whether a reasoning step actually helps
tldr: Ten training-free self-derived step-credit signals correlate at best +0.246 with a Monte Carlo step-advantage oracle, sit at chance on direction, and do not beat plain likelihood at spotting wrong steps.
section: post-training
also_in: []
subtopic: rl-algorithms
type: finding
tags: [credit-assignment, rlvr, process-reward, token-logprobs, entropy, on-policy-distillation, benchmark-quality, reasoning-training]
aliases: [CA-VAL, step-advantage oracle, MC advantage oracle, self-derived credit signals]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-17'
last_updated: '2026-12-24'
sources:
- {arxiv: '2612.23691', title: 'CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?', role: origin}
related:
- {id: PT-20261224-01, rel: alternative-to}
superseded_by: null
---

## Summary

RLVR gives one outcome reward per response, so step-level credit methods read credit off the policy itself (entropy, on-policy self-distillation contrasts, answer-belief probes) and are justified mainly by end-to-end training gains. CA-VAL is a training-free harness that builds 1,330 states and 2,946 candidate steps from 173 bilingual math problems and estimates each step's true advantage Q−V with 512 on-policy completions, replicated in two independent rounds. The oracle itself replicates well: on OLMo the advantage estimate correlates 0.9580 between rounds and the rounds agree 99.3% of the time when both resolve a direction, so weak signal scores are not oracle noise. Against that oracle the best of ten signals reaches within-state Pearson +0.246 (DCSD-Margin, 95% CI +0.09 to +0.40), and direction accuracy at the signal's natural zero stays between 50.0% and 54.5%, indistinguishable from chance. On spotting wrong steps (204 pairs) specialised signals underperform plain likelihood (CPO-Traj 60.4%, with answer-belief signals on Qwen at 62.3-62.4%), and several signals have a badly skewed zero point (CPO-Traj outputs negative values for 98.2% of steps). Rankings do not transfer across models: on Qwen3-8B belief-probe signals become the top trackers (DCSD-Margin +0.254) while trajectory-privileged signals lose one-third to one-half of their correlation. Use it before adopting any "free" step-credit signal: pick 100-200 intermediate-difficulty problems, estimate Q−V with a few hundred rollouts per step, and if the signal does not beat likelihood treat any training gain as unexplained and shuffle the signal as an ablation. Main caveats: math only, two 7-8B models, 173 problems, LLM-judge semantic labels, and the paper does not train with these signals, so a weak signal could still help as a noisy reweighting.

## Detail

### Problem

RLVR (reinforcement learning with verifiable rewards) gives one reward for a whole response, so every token gets the same credit. A growing set of methods fixes this without a trained process reward model by reading credit off the policy itself: how surprised it is by a step, how its probabilities change when it is shown the gold answer, or how its belief in the answer shifts after a step. They are cheap, so teams adopt them.

The problem is that such methods are justified mostly by end-to-end training gains. If a gain can come from regularisation or a side effect, then adopting the method for its stated reason, better credit assignment, may be wrong, and you may tune the wrong knob. CA-VAL separates "is the signal accurate?" from "does training with it improve?".

### Mechanism

**Step-level advantage.** For a reasoning state $s$ (question plus prefix) and a candidate next step $a$, the advantage is $A(s,a) = Q(s,a) - V(s)$: the change in the probability of a correct final answer from committing to $a$ instead of sampling freely from $s$. With a binary outcome reward, both terms are pass rates of on-policy completions.

**Monte Carlo (MC) oracle.** Estimate $V$ and $Q$ by sampling many completions and averaging correctness. It is slow but unbiased, so it is the reference against which cheap signals can be judged.

**Self-derived credit signals** fall in three families: *intrinsic uncertainty* (token log-probability, entropy, relative surprisal), *on-policy self-distillation with privileged context* (compare the policy's log-probs when it is shown the gold answer or a reference solution with when it is not), and *belief probes* (change in the policy's own probability of the gold answer after a step).

CA-VAL is a training-free test harness with these steps.

1. **Build states and steps.** 173 bilingual (English 90, Chinese 83) math problems of intermediate difficulty, 1,330 states at clean step boundaries, and 2,946 candidate steps (2-4 semantically distinct siblings per state, filtered by a two-round LLM review).
2. **Oracle advantage.** For each state and each candidate step, draw $M = 512$ on-policy continuations and estimate $\hat{Q}$ and $\hat{V}$ as pass rates. Run two independent rounds with different seeds. Mark a step positive or negative only when both rounds' 95% Newcombe-Wilson intervals exclude zero and agree.
3. **Semantic labels.** Two LLM judges, blind to the MC results and signal scores, label whether each step introduces a new error or inherits one.
4. **Score ten signals** by averaging per-token values over the step tokens.
5. **Metrics.** Within-state centred Pearson correlation with $\hat{Q}-\hat{V}$; strict pairwise ranking accuracy; direction accuracy at the signal's natural zero (balanced accuracy, BA); and correct-versus-error pairwise ranking.

Models: OLMo-3-7B-Instruct as the primary model and Qwen3-8B (non-thinking) for transfer. Answers are graded by an LLM grader that agreed with blind reference grading on 491 of 500 rollouts (98.2%), better than a rule-based verifier at 92.2%.

### Why it works

This is a measurement paper, so "why" concerns the diagnostics. The MC oracle replicates well: on OLMo the advantage estimate $\hat{Q}-\hat{V}$ correlates 0.9580 between rounds, and whenever both rounds resolve a direction they agree 99.3% of the time. That makes the weak signal scores a statement about the signals, not about oracle noise.

The authors point to two failure patterns. First, calibration: several signals rank somewhat better than chance but have a badly skewed zero point. CPO-Traj outputs negative values for almost everything ($R_- = 98.2\%$, $R_+ = 8.2\%$), so using its sign as credit is useless. Second, validity versus utility: answer-belief signals follow outcome likelihood but not local correctness; on Qwen their error-ranking stays at chance (48.8-50.0%). My read: a step can be correct yet unhelpful for a weak policy, or wrong yet harmless, so a signal tuned to one notion of credit will not match the other, and the benchmark makes both visible.

### Evidence

All numbers are on OLMo-3-7B-Instruct over the strict common support (94 questions, 619 states, 1,367 candidates) unless stated.

**Alignment with the oracle (Table 3).** The best within-state Pearson correlation with $\hat{Q}-\hat{V}$ is +0.246 (DCSD-Margin; 95% CI +0.09 to +0.40), then CPO-Traj +0.216, DCSD-Gold +0.179, RLCSD-K1 +0.136, RLCSD +0.126, CPO +0.032. Plain likelihoods and uncertainty signals lie between -0.061 and -0.003. Pairwise ranking accuracy tops out at 57.1% (CPO-Traj); the rest sit near 47-53%.

**Direction at the natural zero.** Balanced accuracy ranges from 50.0% to at most 54.5% (RLCSD, CI 47.2-61.9), statistically indistinguishable from the 50% chance level.

**Spotting wrong steps (Table 4; 204 pairs).** Specialised signals underperform plain likelihood: CPO-Traj 60.4%, CPO 59.1%, RLCSD 58.1%, DCSD-Margin 57.7%; on Qwen, Ans-LogP and Ord-LogP score 62.3% and 62.4%.

**Transfer (Table 5).** On Qwen3-8B the belief-probe signals become the top trackers (DCSD-Margin +0.254, DCSD-Gold +0.244), RSI rises from -0.035 to +0.158, and trajectory-privileged signals lose roughly one-third to one-half of their correlation. Rankings are not stable across models.

### Limitations and open questions

The authors list four limits: only 173 problems because dual-round MC is expensive; only verifiable math; two 7-8B models, with Qwen scored on frozen OLMo-origin step texts; and LLM-judge labels for semantic correctness. Confidence intervals on the error-ranking subset are wide (204 pairs).

My read: the headline result is for signals as pure, frozen, per-step scorers. A weak signal can still help training as a noisy reweighting, which is exactly the "mechanisms other than accurate credit assignment" the authors suspect but did not test. The paper does not train with these signals.

### How to apply

**When to reach for it:** before adopting any "free" token- or step-credit signal in your RLVR stack, or when explaining why one worked.

1. Pick 100-200 problems at intermediate pass rate for your policy.
2. At sampled step boundaries, force 2-4 distinct next steps and estimate $\hat{Q}-\hat{V}$ with a few hundred rollouts each (the paper used 512; budget accordingly).
3. Compute within-state correlation and direction accuracy for the signal you plan to use.
4. If it does not beat likelihood, treat any training gain as unexplained and run an ablation with the signal shuffled across steps.

**Pitfalls:** exclude near-0%/100% pass-rate problems, and use independent replication rounds to confirm oracle noise is small.

**Cost:** the paper's full run was about 4.4 million continuations per model; a small audit is orders of magnitude cheaper.

**Smallest experiment:** one signal, 50 problems, 128 rollouts per step. Report correlation with a bootstrap interval.

Assessment: Adopt now. A reusable audit that should be run before trusting any self-derived credit signal, though it covers only math and two small models.

### Connections

The paper names prior self-derived credit methods it evaluates: entropy-based token weighting, relative surprisal (RSI), on-policy self-distillation variants (CPO, RLCSD) and answer-belief probes (DCSD). It also cites MC-based step advantage from VinePPO-style work and process reward models. What is new is a direct, training-free benchmark with an MC advantage oracle plus independent semantic error labels, which removes the training-dynamics confound that earlier validations used.

**Connections:** It is a caution for idea 5, which uses an internal model signal (hidden-state geometry) to weight turn credit; the same question, does the internal signal track true contribution, applies there. Idea 4 sidesteps self-derived signals by comparing real continuations from a shared history, which is closer to the MC oracle used here.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?](https://arxiv.org/abs/2612.23691) — CA-VAL scores ten training-free self-derived step-credit signals against a two-round Monte Carlo step-advantage oracle (round-to-round correlation 0.9580, 99.3% directional agreement) on 173 math problems and finds the best within-state correlation is +0.246 (DCSD-Margin, 95% CI +0.09 to +0.40), direction accuracy at most 54.5% versus 50% chance, and no edge over plain likelihood at spotting wrong steps (CPO-Traj 60.4%).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-24: +relation alternative-to PT-20261224-01.
- 2026-12-17: created from bulletin 2026-12-17 (#3).
