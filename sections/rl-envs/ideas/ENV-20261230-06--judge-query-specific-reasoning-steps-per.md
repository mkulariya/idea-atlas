---
id: ENV-20261230-06
title: Judge query-specific reasoning steps per segment to stop rubric-reward length inflation
tldr: Averaging judge verdicts per query-specific reasoning step across the segments that address it removes the reward for padding, cutting response length 38-56% with no significant accuracy change.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: method
tags: [rubric-reward, process-reward, reward-shaping, reward-hacking, verifier, entropy, rlvr]
aliases: [per-key rubric averaging, query-specific step rubrics, entropy-segmented process reward, segment-to-key routing]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.41847', title: Rethinking Rubric-Based Reinforcement Learning through Process Supervision, role: origin}
related:
- {id: ENV-20261230-02, rel: alternative-to}
superseded_by: null
---

## Summary

Outcome-level rubric rewards pay for coverage, so the policy learns long checklist-style answers with many bullets and headings, even when the rubric holds few formatting criteria and cleaning the rubric does not stop it. The authors split each response at smoothed per-token entropy peaks snapped to paragraph, list, line or sentence boundaries, route segments with an LLM selector to query-specific step-rubric keys, judge each matched pair, and average each key's verdict over all segments where that key fired, with a never-fired key scoring 0 and the final reward a 50/50 mix with an overall rubric. Adding a low-information segment that touches an already-covered step can only hold or lower that key's mean, so the best strategy is to address each required step once and well. On a 500-example HealthBench subset (judged by DeepSeek-V4-Pro), response length fell from 3,300 to 1,461 tokens for Qwen3-4B-Instruct-2507 (paired reduction 1,838 tokens, 95% CI 1,650-2,045) and from 1,717 to 1,066 for the Base model, with accuracy at 42.7 versus 42.2 and 33.1 versus 31.2, no significant overall difference; median structure fell from about 83 to 37 bullets and 15 to 6 headings. The ablation separates the two levers: process-only is shortest (1,246 tokens) but drops to 37.0 accuracy, while outcome reward on the regenerated rubric reaches 43.4 but stays long at 3,066 tokens. Per-axis analysis shows the flat overall number hides a trade-off: higher accuracy and communication quality, significantly lower completeness. Use it when a rubric-RL policy is getting longer and more bulleted without real quality gains; caveats are one medical domain, one model size, apparently a single seed, all-LLM judge and grader, and an unreported increase in judging cost.

## Detail

### Problem

Rubric-based RL is how teams post-train on open-ended tasks such as medical advice. The standard reward is outcome-level: a judge reads the whole response and reports the fraction of rubric points satisfied. That reward pays for coverage, so the policy learns checklist-style answers: very long, heavily bulleted, many headings. The authors show this happens even when the rubric contains few formatting criteria, and that cleaning the rubric does not stop it. Users get answers that are hard to read, serving costs rise, and extra content brings extra chances for inaccuracies.

### Mechanism

**Process reward.** A reward assigned to intermediate steps of a response rather than only to the final output. Classic process reward models (PRMs) score every step with one uniform scorer.

**Token entropy.** $H_t=-\sum_v \pi_\theta(v\mid y_{<t},q)\log \pi_\theta(v\mid y_{<t},q)$, the policy's uncertainty at token $t$. High-entropy spots often mark transitions between reasoning steps.

**DAPO.** A GRPO-style group-relative policy-gradient algorithm with asymmetric clipping ("clip-higher") and token-level loss.

**Rubric construction (offline).** For each query an LLM writes 4-7 *step rubrics*, each a tuple (key, definition, 1-3 binary criteria), for example differential_diagnosis or red_flag_assessment, and 5-10 *overall* criteria (coherence, audience fit), consolidated from the original RubricHub criteria. Step criteria must test reasoning or knowledge, never tone or format. All points are set to 1.

**Reward computation (per rollout).**
1. **Segment.** Record per-token entropy, smooth it with a moving average, combine a peak z-score and a jump z-score into a boundary score, and snap candidate cuts to the nearest paragraph, list, line or sentence boundary, keeping cuts at least $g_{\min}$ tokens apart. Segments scale with length.
2. **Route.** An LLM selector maps each segment $u_j$ to the subset of step keys it addresses, $\mathcal{K}(u_j)$, which may be empty or multiple.
3. **Judge.** For each matched pair the judge gives partial-credit binary verdicts on that step's criteria; $\sigma(u_j,k)$ is the share satisfied.
4. **Aggregate per key by averaging** over all segments where key $k$ fired: $\bar\sigma_k=\frac{1}{|\mathcal{S}_k|}\sum_{j\in\mathcal{S}_k}\sigma(u_j,k)$. A key that never fires gets 0.
5. Step score $R_{\text{step}}=\sum_k |C_k|\bar\sigma_k / \sum_k |C_k|$; final reward $r=0.5R_{\text{step}}+0.5R_{\text{overall}}$.

Training: Qwen3-4B Base and Instruct-2507, 2,000 medical RubricHub queries, DAPO ($\epsilon_{lo}=0.2$, $\epsilon_{hi}=0.28$, no KL), 64 prompts × 8 rollouts per step, learning rate $10^{-6}$, 240 steps, 4,096-token responses; judge and selector Qwen3.5-122B-A10B.

### Why it works

The averaging in step 4 is what the authors call "the central anti-hacking choice". Under outcome rewards, every extra paragraph is another chance to tick a criterion, so length has positive expected value. Under per-key averaging, adding a low-information segment that touches an already-covered step can only keep or lower that step's mean, so the best strategy is to address each required step once and well. The overall rubric keeps holistic quality from collapsing. The ablation shows the split: rubric *content* drives accuracy, reward *granularity* drives length.

### Evidence

HealthBench (500-example subset, graded by DeepSeek-V4-Pro), Table 1:
- Accuracy: 33.1 vs 31.2 (from Qwen3-4B-Base) and 42.7 vs 42.2 (from Instruct-2507), process+overall vs outcome-only; no statistically significant overall difference.
- Length (Instruct): 3,300 → 1,461 tokens, a paired reduction of 1,838 tokens (95% CI 1,650-2,045). Base: 1,717 → 1,066.
- Median structure (Instruct): about 83 → 37 bullets, about 15 → 6 headings.
- Per-axis (Table 3, paired bootstrap): higher accuracy and communication-quality axes, lower completeness, all significant. The near-zero overall difference hides a trade-off.

**Ablation** (Instruct, Table 2): outcome reward on the regenerated overall rubric reaches 43.4 accuracy but stays long (3,066 tokens); process-only is shortest (1,246) but drops to 37.0 accuracy; the combination gives 42.7 at 1,461. Closed-form benchmarks (MedQA, GPQA, MATH-500, BBH) show small differences in both directions. For reference, II-Medical-8B scores 32.9 and Rubicon-Preview 38.7 on this HealthBench setup. Using generated (non-uniform) points lowers HealthBench by 1.5.

### Limitations and open questions

One domain (medical), one model size (4B), 2,000 training queries, 240 steps, and apparently a single seed per configuration. Training reward, judge and evaluation grader are all LLMs, so judge bias is a live threat even with different judge and grader models. The pipeline adds a selector call and several judge calls per segment, which multiplies judging cost; the paper does not report this cost. Completeness drops significantly, which matters in domains where omissions are dangerous.

My read: the per-key mean is a simple, portable idea even without the full pipeline. Expect the completeness trade-off; whether shorter-but-less-complete is better depends on your product.

### How to apply

Use this if your rubric-RL policy is getting longer and more bulleted without real quality gains.

1. Generate per-query step rubrics (keys, definitions, 1-3 criteria each) with an LLM, banning style criteria.
2. Segment responses (entropy peaks snapped to paragraph or sentence boundaries; a simpler paragraph split is a reasonable first try).
3. Route segments to keys with an LLM selector, judge per pair, **average per key**, and mix 50/50 with an overall rubric score.
4. Track length, bullets and per-axis scores, especially completeness.

Cost: roughly (segments × matched keys) extra judge calls per rollout; a compact verifier (idea 2) makes this affordable. **Smallest experiment:** re-score 200 existing rollouts with outcome and per-key-mean rewards and check whether the per-key reward ranks a padded variant of each answer below the original. If it does, run a short RL comparison.

Assessment: Try in an experiment. A principled anti-padding aggregation with a clean ablation, tested so far in one domain at one scale.

### Connections

Outcome-level rubric RL (RaR-style rewards and RubricHub) is the baseline. Standard PRMs score every step uniformly with one scorer. The new pieces are query-specific heterogeneous step rubrics, entropy-based segmentation snapped to text boundaries, segment-to-key routing, and per-key averaging as an explicit anti-padding device. The controlled design and the content-versus-granularity ablation are what make the claim credible.

**Connections:** Idea 2 fixes the judge itself; this idea fixes how the judge's verdicts are aggregated. Together they cover the two main rubric-RL hacks, verbosity bias in the judge and coverage incentives in the reward. Idea 3 also uses token entropy, but to gate privileged supervision rather than to cut segments. Classic length penalties are the blunt alternative; this approach reduces length without any length term.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Rethinking Rubric-Based Reinforcement Learning through Process Supervision](https://arxiv.org/abs/2612.41847) — Splitting responses at entropy peaks and averaging per-step rubric verdicts across the segments that touch each step cut HealthBench response length from 3,300 to 1,461 tokens (Qwen3-4B-Instruct) and 1,717 to 1,066 (Base) with accuracy flat (42.7 vs 42.2; 33.1 vs 31.2) but significantly lower completeness.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#6).
