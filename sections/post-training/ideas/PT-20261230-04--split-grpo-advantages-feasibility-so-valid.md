---
id: PT-20261230-04
title: Split GRPO advantages by feasibility so valid outputs are never pushed down
tldr: Normalize GRPO advantages separately for feasible and infeasible samples so valid outputs always get positive advantage and invalid ones negative, raising feasibility on five combinatorial problems.
section: post-training
also_in: []
subtopic: rl-algorithms
type: method
tags: [rlvr, reward-shaping, reward-hacking, verifier, agent-rl]
aliases: [FAPO, Feasibility-Aligned Policy Optimization, dual-channel advantage, feasibility-first advantage normalization]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.43545', title: 'Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization', role: origin}
related:
- {id: PT-20261224-09, rel: alternative-to}
- {id: PT-20261211-08, rel: alternative-to}
superseded_by: null
---

## Summary

RL tasks with a hard constraint and a soft objective usually fold both into one scalar reward, and GRPO's group centering can then give a feasible output a negative advantage while a nearly feasible but invalid one gets a positive advantage, pushing the policy away from valid outputs. FAPO partitions each group into feasible and infeasible sets and normalizes each channel separately, giving every feasible sample a positive advantage ranked by its optimality gap and every infeasible sample a negative advantage ranked by violation severity, with channel means fixed at +1 and -1 and the per-channel losses combined half-half. When a group contains no feasible sample at all, parseable infeasible outputs are repaired and improved into verifier-confirmed targets, weighted by structural overlap with the source output so near-on-policy targets count more. On five NP-hard problems with a Qwen2.5-7B solver and three seeds, greedy feasibility beats the SFT+GRPO baseline LLMCoSolver on every problem — CVRP 85.33% vs 79.67%, MIS 92.67% vs 88% — and Best-of-8 sampling reaches 100% feasibility on all five. Optimality gaps are lower on TSP, CVRP and MVC but higher on orienteering (5.13% vs 4.43%) and MIS (2.96% vs 2.03%), which the authors describe as a feasibility-quality trade-off. Use it whenever outputs pass through a hard validity gate (parse, compile, constraint check, schema) plus a graded quality score. The caveats are that it is tested only on combinatorial optimization with one 7B model, test sets of a few hundred instances, a single baseline family, and the augmentation step needs a problem-specific repair operator.

## Detail

### Problem

Many RL tasks have a hard constraint and a soft objective: code must compile before it is fast, a plan must satisfy constraints before it is cheap, JSON must parse before it is useful. The usual trick is to fold both into one scalar reward (for example a penalty for infeasible outputs plus a quality score) and let GRPO normalize it within each group. The paper shows this can produce **sign-misaligned advantages**: if a group contains a mediocre feasible solution and a nearly-feasible infeasible one with high partial credit, group centering can give the feasible solution a negative advantage and the infeasible one a positive advantage. The policy is then pushed away from valid outputs. A second failure: when every sample in a group is infeasible, the update only says what to avoid and never shows what a valid output looks like.

### Mechanism

**Advantage.** How much better a sample is than the policy's typical sample; positive advantages raise its probability, negative ones lower it.

**GRPO.** Group Relative Policy Optimization: sample $G$ outputs per prompt, compute each output's advantage as its reward minus the group mean, divided by the group standard deviation, and apply a PPO-style clipped update. No value network.

**Feasibility versus optimality gap.** A solution is feasible if it satisfies all constraints. The optimality gap is how far a feasible solution's cost is from the best known, in percent.

For each problem instance, sample $G$ solutions and partition them into the feasible set $\mathcal{F}$ and the infeasible set $\mathcal{I}$ (unparseable counts as infeasible). Within a channel $\mathcal{J}$, the standardized score is $z_{\mathcal{J}}(r_i)=(r_i-\mathrm{mean}(r_{\mathcal{J}}))/(\mathrm{std}(r_{\mathcal{J}})+\epsilon)$.

**Feasible channel.** Reward $R^{O}_i=1/(\mathrm{Gap}_i+1)$. Then

$$u_i^{+}=1+\lambda_O\big(z_{\mathcal{F}}(R^O_i)-\min_{j\in\mathcal{F}} z_{\mathcal{F}}(R^O_j)\big),\qquad A_i^{+}=\frac{u_i^{+}}{\mathbb{E}_{j\in\mathcal{F}}[u_j^{+}]}.$$

Because $u_i^+\ge 1$, every feasible sample gets a positive advantage, and better ones get more. The channel's mean advantage is exactly $+1$.

**Infeasible channel.** Constraint-satisfaction reward $R^C_i\in[0,1)$ (problem-specific). Then

$$u_i^{-}=1+\lambda_C\big(\max_{j\in\mathcal{I}} z_{\mathcal{I}}(R^C_j)-z_{\mathcal{I}}(R^C_i)\big),\qquad A_i^{-}=-\frac{u_i^{-}}{\mathbb{E}_{j\in\mathcal{I}}[u_j^{-}]}.$$

Every infeasible sample gets a negative advantage, and worse violations get larger penalties; mean $-1$. $\lambda_O,\lambda_C\ge 0$ set within-channel contrast without changing channel strength. With both channels present, the loss is $\tfrac12(\mathbb{E}_{\mathcal{F}}\ell_i+\mathbb{E}_{\mathcal{I}}\ell_i)$.

**Feasible target augmentation (all-infeasible groups).** For each parseable infeasible output $y_k$, build $\bar y_k=\mathrm{Improve}(\mathrm{Repair}(y_k))$, keep it only if the evaluator confirms feasibility, give it a positive advantage via the feasible-channel transform, and weight its loss by structural overlap with the source output: $\kappa=(1+|T(y)\cap T(\bar y)|)/(1+|T(y)\cup T(\bar y)|)$ over edge multisets (routing) or vertex sets (graphs), with weights proportional to $\sqrt{\kappa}$. Targets close to what the policy produced count more, because they are nearly on-policy.

### Why it works

The change is to the learning signal's sign. Joint normalization measures each sample against a mean that mixes valid and invalid outputs, so the sign depends on the group's composition, not on validity. Channel-wise normalization makes the sign a function of feasibility alone and leaves magnitude to quality, encoding "feasibility before optimality" directly in the update. Augmentation fixes the zero-positive-signal problem in hard groups by supplying a nearby valid target, a form of verified self-correction; overlap weighting limits the off-policy mismatch. The paper isolates both components on CVRP (Figure 1 b-c) against the same GRPO-style baseline.

### Evidence

Setup: five NP-hard problems (TSP, orienteering OP, capacitated vehicle routing CVRP, maximum independent set MIS, minimum vertex cover MVC); one Qwen2.5-7B solver per problem with SFT then RL (LoRA); RL results averaged over three seeds; the closest baseline is LLMCoSolver, an SFT+GRPO solver on the same data and test sets. Greedy decoding, feasibility and gap (Table 1):

| Problem | LLMCoSolver fea. / gap | FAPO fea. / gap |
|---|---|---|
| TSP | 92% / 2.22% | 94% / 2.14% |
| OP | 95.67% / 4.43% | 98.67% / 5.13% |
| CVRP | 79.67% / 8.99% | 85.33% / 8.52% |
| MIS | 88% / 2.03% | 92.67% / 2.96% |
| MVC | 97.67% / 2.48% | 98.67% / 2.34% |

With Best-of-8 sampling FAPO reaches 100% feasibility on all five problems; LLMCoSolver reaches 99% on CVRP and 93% on MIS. Gaps are lower on TSP, CVRP and MVC and higher on OP and MIS, which the authors describe as a feasibility-quality trade-off. Average solve time is unchanged (8.6 s versus 8.7 s greedy).

### Limitations and open questions

Only combinatorial optimization, one 7B model, test sets that look like 100-300 instances (feasibility moves in steps of a few tenths of a percent), and a single baseline family. Feasibility gains over LLMCoSolver are 1-6 points. Gaps got worse on two of five problems. Augmentation needs a problem-specific repair operator, which many domains lack. The paper does not test whether the advantage-sign fix alone helps when no repair is possible on other tasks (code, tool calls).

My read: the advantage-sign argument is general and easy to verify on your own logs: count how often feasible samples receive negative advantages under your current reward. If that rate is non-trivial, this fix is worth a run.

### How to apply

Reach for it whenever outputs have a hard validity gate (parse, compile, constraint check, schema) plus a graded quality score.

1. Log your current GRPO advantages and compute the share of valid samples with $A<0$ and invalid samples with $A>0$.
2. Replace the scalar reward with two channels: positive, quality-ranked advantages for valid outputs; negative, violation-ranked advantages for invalid ones. Start with $\lambda_O=\lambda_C=1$ (tune).
3. Average the loss per channel, then combine half-half.
4. If you have a cheap repair (fix JSON, close brackets, drop a violating edge), add verified repaired targets for all-invalid groups, weighted by similarity to the original.

Cost: a few lines in the advantage function. **Smallest experiment:** on a structured-output RL task, run 200 steps of GRPO with your current penalty reward versus the dual-channel advantages, same seeds, and compare greedy validity rate and quality on held-out prompts.

Assessment: Try in an experiment. A few-line change to the advantage computation that removes a real sign error in any hard-constraint RL task.

### Connections

GRPO with scalarized constraint penalties is the standard recipe, used by the LLMCoSolver baseline. Separate handling of feasible and infeasible samples exists in classical constrained optimization (feasibility-first ranking in evolutionary algorithms), but applying it to group-relative advantages, with a guaranteed sign per channel and fixed channel means, is the new step here. Feasible target augmentation resembles repair-based self-correction, with the addition of verifier-checked targets and overlap weighting.

**Connections:** Like idea 3 (FS-OPSD), it argues that the training signal's direction must follow problem structure, not a single global normalization. It applies directly to the format-validity side of idea 5: schema-valid but wrong tool calls are the "feasible but low quality" channel, invalid calls the "infeasible" channel. It is an alternative to reward-shaping penalties and pairs with any GRPO/DAPO trainer.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization](https://arxiv.org/abs/2612.43545) — FAPO's dual-channel advantage normalization raises greedy feasibility over the SFT+GRPO baseline LLMCoSolver on all five NP-hard problems (CVRP 79.67% to 85.33%, MIS 88% to 92.67%) with 100% Best-of-8 feasibility on all five, at the cost of higher optimality gap on orienteering and MIS.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#4).
