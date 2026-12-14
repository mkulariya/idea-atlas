---
id: PT-20261203-08
title: Split process rewards into plan reliability and step correctness
tldr: A process reward model that emits separate plan-reliability and step-correctness scores per step, labelled from repeated executions without annotators, improves best-of-8 accuracy by 1.7 points over majority voting.
section: post-training
also_in: []
subtopic: reward-models
type: method
tags: [process-reward, best-of-n, verifier, plan-step-factorization]
aliases: [Duet-PRM, plan-step factorization, dual-score PRM]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 2, actionability: 3, surprise: 3}
power: 66
evidence: B
first_seen: '2026-12-03'
last_updated: '2026-12-14'
sources:
- {arxiv: '2612.02167', title: 'Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models', role: origin}
related:
- {id: PT-20261123-03, rel: alternative-to}
- {id: PT-20261214-09, rel: alternative-to}
superseded_by: null
---

## Summary

A single step score in a process reward model (PRM) hides why a chain failed: the plan may be unsound, or a sound plan may be executed wrongly, so a search algorithm or training loss cannot choose between replanning and repairing one step; the authors call this plan-step conflation. Duet-PRM first has Qwen3-8B (non-thinking mode) write a plan and steps that each declare which plan stage they carry out, then samples several independent executions per plan. Labels are rule-based with no annotator: the plan label is the plan's empirical success rate across executions, step faithfulness compares the parsed code action with the declared stage against a fixed vocabulary, and step correctness comes from agreement across at least two verified-correct executions, with the first divergent step of a failing execution marked as the failure point; uncertain is kept as a third class. Qwen2.5-Math-7B-Instruct is fully fine-tuned to emit `<plan_score>` and `<step_score>` tags per step, and at inference mean-pooled chain scores are combined as 0.3·plan + 0.7·step. On OlympiadBench the combined score reaches AUC 0.7777, 0.1177 above Qwen2.5-PRM-7B, and best-of-8 averages 63.4, 1.7 points above majority voting and 14.0% of the gap to oracle versus 7.4% for the strongest competing PRM. Use it for best-of-N or search over explicit plans with checkable answers and repeated executions to label from. Caveats: all chains are math with code from a single policy family with a 7B PRM, baselines saw no explicit plan, Qwen2.5-PRM-7B still wins GSM8K (84.4 versus 83.8), labels are relative to the execution policy, and online-intervention results cover only accepted interventions.

## Detail

### Problem

A process reward model (PRM) scores each step of a reasoning chain, and the scores are used to pick the best of several candidates, to guide search, or to train. A single step score hides why a chain failed: the plan may be unsound, or a sound plan may have been executed wrongly. The consumer of the score (a search algorithm or a training loss) cannot tell which, so it cannot decide between replanning and repairing one step. The authors call this plan-step conflation.

### Mechanism

A **PRM** assigns a score to each step; an **outcome reward model** scores only the final answer. **Best-of-N selection** samples N chains and picks one; here candidates are grouped by final answer and the answer with the highest summed score wins (PRM-weighted voting), compared with **majority voting** where every chain counts as one vote. **Tool-integrated reasoning** means each step mixes natural-language rationale with executable code and its output. **AUC** measures how well chain scores rank correct chains above incorrect ones; **Cohen's d** measures how separated the two score distributions are.

**Data.** Qwen3-8B (non-thinking mode, chosen so it does not silently repair a flawed plan mid-execution) solves MATH training problems by first writing a plan, then steps that each declare which plan stage they carry out. For each plan, several independent executions are sampled.

**Labels (rule-based, no auxiliary LLM).**

- *Plan label:* the empirical success rate of the plan across its executions; high is good, low is bad, mixed or insufficient is uncertain. All prefixes and executions of one plan share this target.
- *Step faithfulness:* parse the code and compare its actual action with the declared stage against a fixed vocabulary of plan actions; faithful, deviated or uncertain. Only faithful steps can be labelled correct.
- *Step correctness:* agreement across at least two verified-correct executions at the same stage defines a reference value; in an incorrect execution, the first step that diverges from it is the failure point. If no consensus exists, the label is uncertain.

Three classes (bad 0.0, uncertain 0.5, good 1.0) are kept; uncertain is not discarded.

**Model.** Full-parameter SFT of Qwen2.5-Math-7B-Instruct to output two tags per step, `<plan_score>` and `<step_score>`, with loss only on those tag tokens.

**Inference.** Mean-pool step scores and plan scores over the chain, then

$$\text{final} = \alpha\cdot\text{chain\_plan} + (1-\alpha)\cdot\text{chain\_step},\quad \alpha=0.3,$$

with $\alpha$ chosen on a held-out set. The paper also uses the two scores to guide replanning and local step repair during generation.

### Why it works

The authors' argument is that the two scores carry complementary information: the plan score reflects the shared reliability of a strategy across executions, the step score the local correctness of one execution, so the combination discriminates chains better than either alone. They show higher plan scores correspond to higher reasoning success rates and that plan evidence can correct selection errors.

My read: the plan label is a form of Monte Carlo value estimate (success rate under the execution policy), and the step label uses consensus as a cheap proxy for verification. The paper notes plan reliability is defined relative to the execution policy, so a valid but hard-to-execute plan may be labelled bad.

### Evidence

**Setup.** Candidate chains from Qwen3-4B; PRM backbone Qwen2.5-Math-7B-Instruct, the same as the three PRM baselines (Qwen2.5-Math-PRM-7B, Skywork-o1-Open-PRM-Qwen-2.5-7B, Qwen2.5-Math-7B-PRM800K); majority voting without a PRM. Benchmarks: MATH500, GSM8K, OlympiadBench, Gaokao2023EN. Baselines receive no explicit plan; Duet-PRM does (a controlled comparison is in Appendix H.1, not read).

**Discrimination.** Highest AUC and Cohen's d on MATH500, OlympiadBench and Gaokao2023EN. On OlympiadBench, AUC 0.7777, which exceeds Qwen2.5-PRM-7B by 0.1177 and Skywork-Qwen2.5-7B by 0.0397.

**Best-of-8 (Table 2).** Average accuracy 63.4, 1.7 above majority voting; it closes 14.0% of the remaining gap between majority voting and oracle accuracy, against 7.4% for the strongest competing PRM. On OlympiadBench it reaches 42.7, +2.5 over majority voting and +2.3 over the strongest competing PRM. On GSM8K, Qwen2.5-PRM-7B is ahead, 84.4 versus 83.8. Significance versus Qwen2.5-PRM-7B holds under a paired bootstrap (Appendix H.4).

**Ablations.** Mean aggregation of plan scores works best; a weighted sum beats a product; at $\alpha=0.3$ the MATH500 AUC is 0.8502. Online intervention (replanning and step repair) improves final-answer accuracy on trajectories with accepted interventions only, so it is a subset result.

### Limitations and open questions

All chains are math with code, generated by Qwen3-8B (training) and Qwen3-4B (evaluation); the PRM is 7B; gains on average are 1.7 points over majority voting, and Qwen2.5-PRM-7B wins on GSM8K (84.4 vs 83.8). Baselines were not given the plan. Labels depend on the execution policy and on consensus, which fails when too few correct executions exist, hence the uncertain class. Online-intervention results cover only accepted interventions, and one setting was used for controller development (marked with a dagger in Table 5). I read the method and main results closely and the appendices not at all.

My read: the factorisation is a cleaner interface than a scalar score; whether the plan score helps outside tool-integrated math is untested.

### How to apply

**When:** you do best-of-N or search over multi-step chains where a plan is explicit, and have problems with checkable answers.

**Steps:** (1) make the policy write a plan and tag each step with a stage; (2) sample several executions per plan; (3) label plans by success rate and steps by faithfulness and consensus, keeping an uncertain class; (4) fine-tune a generative scorer to emit both scores; (5) combine with $\alpha\approx0.3$ and mean pooling.

**Pitfalls:** non-thinking mode matters so plans are not silently revised; labels are policy-relative.

**Smallest experiment:** with an existing PRM and about 1,000 chains, compute the plan success rate per plan and check whether adding a plan-level term to the PRM score improves best-of-8 over the PRM alone.

Assessment: Watch. A sensible factorisation with a modest 1.7-point gain over voting and a narrow math-with-code setting.

### Connections

Automated process supervision (Math-Shepherd-style rollout estimation of step value) and generative PRMs already exist. What is new is factorising the reward into plan reliability and step correctness, with labels derived from plan success rate, action-plan faithfulness and cross-execution corroboration, and keeping uncertain as a third class.

**Connections.** Idea 9 also asks where a failure came from and what to change; Duet-PRM's two scores could serve as the proposer or judge in a retrospective loop. Idea 4 shows that selection among many samples is a strong baseline on hard problems, which is where a plan-aware scorer would be used. Idea 5 likewise uses a model-estimated difficulty score as a training signal.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-03 · origin · [Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models](https://arxiv.org/abs/2612.02167) — Duet-PRM scores plan reliability and step correctness separately with rule-based labels from repeated executions, reaching AUC 0.7777 on OlympiadBench (+0.1177 over Qwen2.5-PRM-7B) and best-of-8 average accuracy 63.4, 1.7 points over majority voting, though Qwen2.5-PRM-7B wins GSM8K 84.4 versus 83.8.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-14: +relation alternative-to PT-20261214-09.
- 2026-12-03: created from bulletin 2026-12-03 (#8).
