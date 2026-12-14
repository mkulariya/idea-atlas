---
id: PT-20261214-01
title: Rewarding rollouts from small LLM-judged pattern groups keeps RL exploration alive
tldr: A bonus growing with how rare a correct rollout's solution pattern is — patterns grouped by a small task-conditioned judge — keeps RLVR exploration alive and raises pass@k.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [rlvr, reward-shaping, reasoning-rl, teacher-student, reward-hacking]
aliases: [CaIR, Context-Aware Intrinsic Reward, context-aware intrinsic reward, pattern-group novelty bonus]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 3}
power: 79
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-14'
sources:
- {arxiv: '2612.16560', title: Context-Aware Intrinsic Reward for LLM Exploration, role: origin}
related: []
superseded_by: null
---

## Summary

RLVR tends to collapse onto a few solution patterns per prompt: pass@1 keeps rising while pass@k stalls, so extra RL compute buys less new capability. CaIR samples the usual GRPO group of rollouts, has a small distilled judge answer whether each pair follows the same solution pattern given the task, and repairs inconsistent verdicts into a partition by solving a correlation-clustering integer programme. Each correct rollout then earns a bonus (N - |C_p|)/(N-1), which is 0 when all rollouts share a pattern and 1 when all are unique, integrated multiplicatively as r_ex (1 + beta r_in) so incorrect rollouts get no bonus. On AIME2025 with Qwen3-8B, CaIR reaches pass@1 42.2 and pass@256 81.6 against GRPO's 36.5 / 67.8, and on Codeforces pass@16 40.5 vs GRPO's 25.5. Replacing the judge with K-Means on embeddings drops AIME2025 to 35.9 / 70.2, and an AST-based check on Codeforces counts 1.69 distinct correct solution patterns per prompt vs 0.69 for GRPO. Use it in RLVR runs where pass@1 still rises but pass@k has flattened, on tasks with a verifiable correctness reward. Caveats: single seed per setting, no variance reported, DAPO stays higher on MATH pass@1, and the judge is itself a reward-hacking surface that required strict output-format filtering.

## Detail

### Problem

RL with verifiable rewards (RLVR: the reward is a programmatic check such as unit tests or answer matching) tends to collapse. After a few hundred steps the policy keeps producing the same few solution patterns for each prompt. Pass@1 (the chance that one sample is correct) keeps rising, but pass@k for larger k stalls, because the model no longer proposes different approaches. For anyone training reasoning or coding models this means the extra RL compute buys less and less new capability.

The usual remedies are entropy bonuses, a higher clipping bound (DAPO's "clip-higher"), or novelty rewards computed from embeddings. The authors argue the last of these rewards the wrong thing: two answers can be far apart in embedding space and still be the same algorithm with different wording, while two answers that look similar can be different algorithms.

### Mechanism

**GRPO** (Group Relative Policy Optimization): for each prompt the policy samples a group of $N$ answers (rollouts), each gets a reward, and each answer's advantage (how much better than the group average it was) is its reward normalised within the group. No value network is needed.

**pass@k**: the probability that at least one of $k$ samples is correct. The unbiased estimator is $1-\binom{n-c}{k}/\binom{n}{k}$ with $n$ samples drawn per prompt and $c$ of them correct. Large $k$ measures whether a correct solution is reachable at all, which is the quantity exploration is meant to protect.

**Intrinsic reward**: a bonus added to the task reward to encourage visiting new behaviour, independent of correctness.

**Correlation clustering**: given pairwise "same / different" judgements that may be inconsistent, find the partition that disagrees with the fewest judgements.

For each prompt the policy samples $N$ rollouts $R=\{r_1,\dots,r_N\}$ (the paper notes $N\le 16$ is typical).

1. **Pairwise judging.** A small auxiliary LLM receives the task and two responses and answers [YES] if they follow the same pattern given the task, [NO] otherwise. The authors distil a Qwen3-0.6B judge ("Qwen3-0.6B-AUX") from Qwen3-32B judgements, keeping only judgements that strictly follow the required output format. They state this filter is crucial: without it, the policy learned to elicit an early [NO] and only then justify it, which earned false reward.
2. **Consistent grouping.** The judge can violate transitivity (i~j, j~k, but i≁k). The authors solve an integer linear programme directly: choose binary $x_{ij}$ (1 = same group) minimising $\sum_{i,j} w_{ij}\,|x_{ij}-y_{ij}|$, where $y_{ij}$ is the judge's answer and $w_{ij}\in\{0,1\}$ marks whether the judge produced a valid answer, subject to reflexivity, symmetry and the triangle constraint $x_{ij}+x_{jk}-x_{ik}\le 1$. The result is a partition $\mathcal{C}=\{C_1,\dots,C_K\}$.
3. **Bonus from group size.** For a rollout in group $C_p$:

$$r_{in}(r_i)=\frac{N-|C_p|}{N-1}$$

   This is 0 when all rollouts share one pattern and 1 when every rollout is unique.
4. **Multiplicative integration.** The ablation section defines the final reward as $r=r_{ex}\,(1+\beta\,r_{in})$, where $r_{ex}$ is the usual verifiable reward. An incorrect rollout therefore gets no bonus. Main experiments use $\beta=1.0$.
5. Train with GRPO as usual.

Cost control: comparing all pairs is $O(N^2)$, but the authors suggest comparing each rollout with $k$ random others ($O(kN)$) and note the judge calls are parallelisable.

### Why it works

The bonus changes the learning signal in two ways. Inside a group of rollouts, a correct answer from a rare pattern now has a higher reward than a correct answer from the dominant pattern, so the group-normalised advantage pushes probability toward minority correct strategies instead of only toward the majority. The multiplicative form means the bonus can only amplify rewards that were earned, so the policy cannot raise reward by being weird and wrong.

The authors' explanation for why a judge beats embeddings is that embeddings capture surface similarity rather than functional difference. Their evidence is the ablation below, where the embedding variant learned to append long generic explanations after the code, which looked novel to the embedding model but added no new solution. My read: the judge sees the task, so "same pattern" can be defined relative to what matters for that task (the algorithm), which is the property an embedding of the concatenated text cannot encode.

### Evidence

**Setup (authors' report).** GRPO backbone in verl. Qwen3-8B trained on DAPO-Math-17k (evaluated on MATH and AIME2025), Qwen2.5-Coder-7B-Instruct on Codeforces, Llama-3-8B-Instruct on SuperGPQA. Baselines: GRPO, DAPO (clip-higher, $\epsilon_{high}=0.28$) and i-MENTOR (embedding-novelty intrinsic reward). Evaluation: max 8192 tokens, temperature 0.6, top-p 0.9; $n=1024$ samples per problem for AIME2025 and $n=64$ elsewhere. Single training run per setting (no variance reported).

| Table 1 | MATH P@1 / P@16 | AIME25 P@1 / P@256 | Codeforces P@1 / P@16 | SuperGPQA P@1 / P@16 |
| --- | --- | --- | --- | --- |
| Base model | 74.3 / 85.8 | 14.6 / 28.9 | 6.2 / 17.3 | 2.2 / 17.9 |
| GRPO | 88.6 / 93.2 | 36.5 / 67.8 | 17.0 / 25.5 | 32.8 / 52.0 |
| DAPO | 89.5 / 93.1 | 41.3 / 77.4 | 22.3 / 34.0 | 34.1 / 49.3 |
| i-MENTOR | 88.4 / 93.2 | 35.5 / 68.6 | 16.1 / 22.4 | 33.0 / 52.6 |
| CaIR | 89.3 / 93.5 | 42.2 / 81.6 | 24.1 / 40.5 | 35.5 / 54.2 |

CaIR is not best on everything: DAPO has the higher MATH pass@1 (89.5 vs 89.3). The large gains are at large $k$ and on Codeforces (pass@16 40.5 vs GRPO 25.5, +15.0 points).

**Scale (Table 2, AIME2025, pass@1 / pass@256).** 1.7B: 24.3 / 60.3 vs GRPO 23.4 / 50.6. 4B: 37.5 / 78.1 vs 36.5 / 66.8. 8B: 42.2 / 81.6 vs 36.5 / 67.8.

**Embedding clustering vs judge (Table 3).** Replacing the judge with K-Means ($K=3$) on Qwen3-Embedding-8B embeddings gave pass@1 35.9 and pass@256 70.2, against CaIR's 42.2 and 81.6 (GRPO 36.5 / 67.8). Embedding novelty raised pass@256 slightly but lowered pass@1.

**Independent diversity check (Table 4, Codeforces, 8 rollouts, correct responses only).** Distinct correct solution patterns per prompt (by program AST): 1.69 vs GRPO 0.69. Pattern entropy 0.298 vs 0.126. Distinct 4-gram ratio 0.586 vs 0.288. Correct responses per prompt out of 8: 1.88 vs 1.36.

**Ablation (Table 5, Codeforces, pass@1 / 16 / 64).** GRPO 17.0 / 25.5 / 27.5. Additive reward $r_{ex}+\beta r_{in}$: 17.8 / 31.0 / 36.3. Judge replaced by embedding similarity ("w/o Context"): 21.4 / 34.8 / 39.5. Full CaIR: 24.1 / 40.5 / 46.4.

**Sensitivity (Table 6).** $\beta=0.2$ gives AIME2025 43.2 / 81.2 versus 42.2 / 81.6 at $\beta=1.0$, so the authors report little need to tune $\beta$.

### Limitations and open questions

**Not tested.** Larger policies than 8B, agentic or multi-turn RL, tasks without crisp correctness (the multiplicative bonus needs a verifiable $r_{ex}$), and long training horizons beyond the reported runs. Judge accuracy is not reported as a standalone number in the text I read; the paper relies on downstream gains and on AST-based diversity.

**Threats.** Single seeds and no confidence intervals on Table 1. DAPO is competitive on MATH pass@1. The judge is itself a reward-hacking surface: the authors needed format filtering to stop one exploit, and a policy trained long enough might find others. The authors claim the judge overhead is marginal but I did not find a number in the text.

**My read:** the Codeforces ablation (judge vs embeddings, 24.1 vs 21.4 pass@1) is the most convincing piece, because it isolates the claim that task-aware grouping matters. The AIME gains scale up with model size, but with three sizes and one seed each, treat that trend as suggestive.

### How to apply

**When to reach for it:** RLVR runs where pass@1 still rises but pass@k has flattened, or where per-prompt rollouts show near-duplicate solutions.

**Steps.**
1. Sample $N=8$-16 rollouts per prompt as usual.
2. Prompt a small instruct model (or distil one, as the authors did, from a larger judge with strict output-format filtering) with the task plus two responses and ask for a same/different verdict with a fixed final tag.
3. Cluster with a small ILP or any correlation-clustering solver; for $N\le 16$ an exact solve is cheap.
4. Compute $r_{in}=(N-|C_p|)/(N-1)$ and reward $r_{ex}(1+\beta r_{in})$ with $\beta\in[0.2,1]$.
5. Log the average $r_{in}$ per step; the paper's Figure 3 uses a falling $r_{in}$ as the collapse signal.

**Pitfalls.** Reject malformed judge outputs rather than defaulting them; hold out a diversity metric that does not use the judge (the AST pattern count for code works). **Cost:** extra generations scale with $N^2$ pairs (or $kN$ with sampling) on a 0.6B model.

**Smallest experiment:** take a 1.5B-7B model on one coding or math RLVR set, run GRPO with and without the bonus for the same steps, and compare pass@16 and AST-distinct correct patterns.

Assessment: Try in an experiment. Cheap to bolt onto GRPO, with ablations showing the judge matters, though results are single-seed.

### Connections

Closest prior work named by the authors: entropy and clipping fixes such as DAPO's clip-higher, and embedding-based novelty intrinsic rewards such as i-MENTOR (and DARLING, referenced for the embedding-similarity variant). The classic intrinsic-motivation literature (count-based bonuses, Random Network Distillation) rewards novelty of states. The precise difference here is that novelty is defined by a task-conditioned judge over whole responses and converted into a count-style bonus over groups within one prompt's rollouts, then gated by correctness.

**Connections.** Idea 9 (answer-recovery process reward) also uses small models as reward machinery, but to grade steps rather than diversity; the two could share a judge. Idea 5 shows what happens when reward machinery has a stylistic loophole, which is the same failure the format-filtering step guards against here. Compared with entropy regularisation it targets function rather than token statistics, and it complements DAPO's clip-higher rather than replacing it.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560) — GRPO RLVR with a judge-grouped pattern-rarity bonus, gated by correctness, lifts AIME2025 pass@256 from 67.8 to 81.6 and Codeforces pass@16 from 25.5 to 40.5 over GRPO (single seed per setting), and beats an embedding-similarity grouping variant 24.1 vs 21.4 Codeforces pass@1.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-14: created from bulletin 2026-12-14 (#1).
