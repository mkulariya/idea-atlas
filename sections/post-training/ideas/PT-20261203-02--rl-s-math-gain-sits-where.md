---
id: PT-20261203-02
title: RL's math gain sits where the base is unsure; RL picks the token
tldr: Entropy locates GRPO's token changes no better than a same-size random weight change, yet GRPO's tokens at the base's most uncertain positions recover 67-85% of its math gain.
section: post-training
also_in: []
subtopic: reasoning-training
type: finding
tags: [reasoning-rl, token-logprobs, rlvr, entropy]
aliases: [RLVR location analysis, entropy-gated decoding control, fork injection test]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 3, leverage: 3, novelty: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-03'
sources:
- {arxiv: '2612.00364', title: Separating Base-Model and RL Contributions to Math Reasoning Gains, role: origin}
related: []
superseded_by: null
---

## Summary

A common reading of RLVR is that it reweights behaviour the base already has at the few points where solutions branch, with high base token entropy as the evidence — but that concentration is partly true of any small weight change, so it does not establish what RL contributes. The paper adds controls: a random Gaussian weight change of the same norm, an entropy gate where the RL model writes only at the base's most uncertain positions, an injection test at forks comparing GRPO's token with the base's best other token, and rejection-sampling fine-tuning matched on training questions. Base entropy finds GRPO's top-10% changed positions with AUC 0.85-0.95, but finds a same-size random weight change's positions with AUC 0.92-0.97, so entropy does not separate RL from noise. Taking GRPO's tokens at the base's top-20% entropy positions recovers 67-85% of its GSM8K gain, against 25-38% at random positions of matched token share. Forcing GRPO's token at the first ten forks fixes 85-88% of the base errors GRPO corrects, against 34-52% for the base's best other token, and RFT gains at most a third as much as GRPO. Use the gate and a same-norm random-weight control when you need to know whether an RL run taught anything beyond the base, or want a cheap decode-time stand-in for the gain. The main caveat is scope: models up to 3B, GSM8K and Countdown only, one author, and fork counts that change about five-fold with the KL penalty setting.

## Detail

### Problem

A common reading of RL with verifiable rewards (RLVR) is that it reweights behaviour the base model already has, at the few points where solutions branch. If true, it tells you what to expect from RL (sharpening, not new skills) and how to imitate it cheaply. But the usual evidence, that RL's changes concentrate on tokens where the base is uncertain, is partly true of any small weight change, so on its own it says little about what RL contributes. This paper adds the missing controls.

### Mechanism

**GRPO** (Group Relative Policy Optimization) samples a group of responses per prompt and weights each by how far its reward is above the group mean. **RLVR** means the reward is a programmatic check such as a correct final answer.

**Token entropy** measures how spread out the model's next-token distribution is; high entropy means the model is unsure. **KL divergence** measures how different two distributions are. **pass@k** is the chance that at least one of k samples is correct.

**RFT** (rejection-sampling fine-tuning) fine-tunes the base on its own correct samples. A **fork** here is the first position where the greedy decodes of the base and the GRPO model differ.

This is an analysis, so the 'method' is the set of controls.

**Training.** GRPO for one epoch on GSM8K (small Qwen, Gemma-3-1B-IT and Llama-3.2-1B-Instruct models) and on Countdown (those plus Qwen2.5-3B-Instruct). Evaluation uses 869 GSM8K-Platinum questions with 20 samples each (temperature 0.7, top-p 0.9). RFT is matched to GRPO in training questions.

**Control 1: where do outputs change?** Score how well base entropy predicts the 10% of positions where GRPO's next-token distribution differs most (by KL), using AUC. Repeat for a random Gaussian weight change with the same norm as GRPO's update (also scaled by 30x and 100x).

**Control 2: gate.** Let the base and GRPO write one answer together; GRPO picks the token only where base entropy is in its top 20% (so GRPO writes 17 to 20% of tokens), against giving GRPO the same share of tokens at random positions. Report the share of GRPO's gain recovered, $(\text{condition}-\text{base})/(\text{GRPO}-\text{base})$.

**Control 3: injection.** At each fork, force GRPO's token and let the base continue greedily; repeat for the first $k$ forks. Compare with forcing the base's best other token (the highest-ranked in its top three that is neither its argmax nor GRPO's token). The fix rate is the share of questions the base gets wrong and GRPO gets right that forcing turns right.

**Control 4: RFT** on the base's own correct answers, compared in weight space and token space.

### Why it works

For a small logit shift $\delta$, the KL from the base's distribution $p$ is about $\tfrac12\mathrm{Var}_p(\delta)$, which is near zero wherever the base puts almost all its mass on one token. So any small update changes the output most where the base is unsure, and 'RL acts at uncertain tokens' is expected by construction (the author cites Cantarero et al., 2026 for this point). What is specific to RL is the direction of the change at those positions.

The author also tests whether uncertainty alone attracts GRPO: adding a logit bonus to make the base uncertain at seven positions, GRPO mostly did not respond where the choice did not affect the reward (at most 1.2 times a random change of the same size in five such cases). My read: this supports 'reward-relevant and uncertain', not 'uncertain', as what RL selects.

### Evidence

**Location.** Base entropy finds GRPO's top-10% positions with AUC 0.85 to 0.95, but finds a same-size random weight change's positions with AUC 0.92 to 0.97 (Figure 1a). So entropy does not distinguish RL from noise.

**Gate.** Taking GRPO's tokens at the base's 20% most uncertain positions recovers 67 to 85% of GRPO's GSM8K gain, against 25 to 38% at random positions (Figure 1b).

**Injection.** The first ten forks, forced to GRPO's token, fix 85 to 88% of the base errors GRPO corrects, against 34 to 52% for the base's best other token (Figure 1c). Without the KL penalty (Qwen) there are about five times as many forks, and GRPO's tokens there do no better than a correct base answer.

**Resampling baseline (Qwen, Table 1).** GRPO fixes 85 questions and breaks 25, against 23 and 30 for a second base draw. Temperature 0.1 fixes 21 and breaks 75. With 40% of reward labels flipped, GRPO fixes 66 but breaks 85. GRPO gives answers the base never gave about as often as resampling does (7.5% vs 7.4% in Qwen, 17.0% vs 18.5% in Llama).

**RFT.** RFT gains at most a third as much as GRPO on either task and about a fifth or less on GSM8K; for a same-size weight change it moves outputs 11 to 19 times less.

**Gemma.** GRPO mostly changes one confident opening token (Okay to Let), switching to a LaTeX solution style the base already writes; forcing 'Let' alone gives 82% of the gain. GSM8K sample accuracy rose by 11 to 13 points.

### Limitations and open questions

Small models (up to 3B), GSM8K and Countdown only, one author, and results depend on the training setup: the number of forks changes about fivefold with the KL penalty. Gemma and Llama needed different learning rates and KL settings than Qwen to avoid collapse. The feature-level analyses are weak (no public sparse autoencoder reconstructs Llama well; Gemma's crosscoder explains 43 to 54% of variance at deep layers), so the paper cannot say whether GRPO creates new features. I read Sections 1 to 5 closely and Sections 6 to 8 more quickly.

My read: the findings are most secure for 'RL is not just sharpening by entropy' and least secure as a statement about frontier-scale models with long chains of thought.

### How to apply

**When:** you want to know whether an RL run taught anything beyond the base, or want a cheap approximation of an RL gain.

**Steps:** (1) compute the base's per-token entropy on your RL model's answers; (2) run the gate, letting the RL model write only at the top 20% of base-entropy positions, and measure the share of the gain recovered; (3) run a same-norm random weight change as a control; (4) find forks and test injection against the base's best other token.

**Pitfalls:** do not report entropy concentration without the noise control; report forks per run, because the KL penalty changes them.

**Smallest experiment:** take one GRPO checkpoint and its base, run the 20%-entropy gate and a random-position gate with matched token share on 500 held-out questions. If the entropy gate recovers most of the gain, a cheap decode-time mixture may serve as a stand-in for RL on that task.

Assessment: Watch. Well-controlled and clarifying, but small models and two tasks, so treat it as a lens rather than a recipe.

### Connections

Related work already reports that RLVR concentrates on high-entropy tokens (Wang et al., 2025), that inserting a few RL tokens into base generations recovers much of the gain (Meng et al., 2026), and that GRPO behaves like a conservative reweighting of the base (Ni et al., 2025). The author states that none of these compared location statistics with a random weight change of the same size, or RL's token with the base's best other token and with the token of a correct base answer. Those two controls are the contribution.

**Connections.** It sharpens idea 1, whose gains also come from reshaping what the model does at its own decision points, and it is a caution for idea 7: if RL mostly chooses among tokens the base already offers, protecting the student's existing choices matters more. It relates to the finding that RL models do not beat bases at large pass@k (Yue et al., 2025).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Separating Base-Model and RL Contributions to Math Reasoning Gains](https://arxiv.org/abs/2612.00364) — With a same-norm random weight change as control, base entropy locates GRPO's top-10% changed positions no better than noise (AUC 0.85-0.95 vs 0.92-0.97), yet an entropy gate at the base's top-20% positions recovers 67-85% of GRPO's GSM8K gain versus 25-38% at random positions, and forcing GRPO's token at the first ten forks fixes 85-88% of corrected errors versus 34-52% for the base's best other token.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-03: created from bulletin 2026-12-03 (#2).
