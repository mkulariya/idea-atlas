---
id: PT-20261224-01
title: Hindsight LLM judges invert under false outcomes, while K=3 sibling rollouts fix credit
tldr: Replaying agent trajectories at the API boundary to measure counterfactual step advantage shows hindsight LLM judges invert under flipped outcomes, while showing a judge three sibling rollouts from the same task raises credit accuracy.
section: post-training
also_in: []
subtopic: rl-algorithms
type: finding
tags: [credit-assignment, process-reward, rlvr, grader-audit, benchmark-quality, monte-carlo-rollouts, binary-reward, agent-evaluation]
aliases: [CreditBench, group judge with sibling rollouts, opposite-outcome inversion test, counterfactual ground truth for agent credit assignment, point of commitment]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.35807', title: Counterfactual Ground Truth for Credit Assignment in Agent Trajectories, role: origin}
related:
- {id: PT-20261217-03, rel: alternative-to}
- {id: ENV-20261218-01, rel: alternative-to}
- {id: PT-20261123-03, rel: alternative-to}
- {id: ENV-20261228-10, rel: alternative-to}
superseded_by: null
---

## Summary

RL for multi-step LLM agents gives one sparse outcome reward per trajectory, so teams use LLM judges or process reward models to densify GRPO updates, yet those credit signals have been validated only indirectly through downstream task scores. CreditBench records a trajectory once at the chat-completions API boundary and replays it in a fresh container behind a proxy: recorded replies are served before cut k and requests after it go to the live policy for N=16 continuations, giving empirical value and advantage with confidence intervals (97% of branched rollouts reproduce their recorded prefixes identically, and two disjoint 8-rollout halves agree on the sign of jointly decisive steps 98% of the time). Against these causal labels on 980 trajectories and 2,589 steps across data analysis, data-lake QA and spreadsheet manipulation, a single-pass hindsight judge reaches 77% decisive sign accuracy but falls to 25% when the outcome label is flipped, and every single-trajectory judge's advantage MSE (0.035-0.037) sits far above the 0.013 label noise floor. A group judge shown the recorded run plus K=3 sibling rollouts from the same task with their rewards reaches 85% decisive sign accuracy, 48% top-1 point of commitment (chance 15%) and the best advantage R^2 at 0.10, while upgrading the judge to Claude Sonnet 5.5 does not improve overall sign accuracy. K=1 adds nothing over single-pass, K=3 captures the benefit at $0.002 per trajectory, and K=8 adds nothing over K=3. Use it if you already run GRPO or best-of-N rollouts for tool-using agents: pass three sibling rollouts to the judge, treat its output as sparse sign-only credit on high-confidence steps, and run an opposite-outcome check on 50 of your own trajectories before deploying any custom process judge. The limits are that advantage is measured relative to the same policy rather than an optimal one, that the study covers one harness and policy on three data-work benchmarks with binary rewards, that N=16 flags only large step effects as decisive, and that no end-to-end RL loop compares group-judge sign credit against vanilla GRPO.

## Detail

### Problem

Reinforcement learning for multi-step LLM agents suffers from sparse trajectory-level rewards: when a 15-turn tool-using run fails, every step gets penalized together unless a step-level credit assigner separates helpful actions from the mistake. Teams increasingly rely on LLM judges or process reward models to densify GRPO updates, yet those credit signals have only been validated indirectly through downstream task scores. If a judge is merely laundering the final outcome back onto plausible-looking steps—and outputting noise for advantage magnitudes—then step-weighted RL can reinforce brittle heuristics or waste compute on elaborate judge prompts that add no real causal information.

### Mechanism

In reinforcement learning, the **value** $V_k$ of a state $s_k$ is the expected final reward when the current policy $\pi$ continues from $s_k$, and the **advantage** $A_k = V_k - V_{k-1}$ measures how much taking action $a_k$ improved or harmed the policy's own probability of success compared to the alternatives $\pi$ would have sampled at $s_{k-1}$. Group Relative Policy Optimization (**GRPO**) samples a small group of rollouts per task and normalizes rewards within the group, so trainers already hold several sibling trajectories on the same problem. Prior step-attribution benchmarks (such as Who&When and AgentProcessBench) relied on human annotations of which step looked wrong rather than causal counterfactual outcomes.

The authors build **CreditBench** by recording a trajectory once at the chat-completions API boundary between an unmodified agent harness (`opencode` with tools in a fresh container) and the policy model. To estimate $V_k$ after step $k$, they start a fresh container behind a replay proxy:

1. For every LLM request at depth $< k$ (counted by assistant turns already in the conversation), the proxy serves the recorded reply keyed by request content, while the harness re-executes every tool call so the container's environment state is rebuilt deterministically without snapshotting.
2. At depth $\geq k$, the proxy forwards requests to the live policy with a fresh random seed, collecting $N = 16$ live continuations per cut.
3. With binary verifier rewards $R \in \{0, 1\}$, the empirical pass rate gives $V_k = \frac{1}{N} \sum_{i=1}^N R'_i$, and branching at cuts $k-1$ and $k$ yields $A_k = V_k - V_{k-1}$ with Wilson and normal-approximation confidence intervals.

A step is **decisive** when its advantage CI excludes zero; the **point of commitment** is the latest decisive step whose sign matches the run outcome. Against these causal labels on 980 trajectories (2,589 steps across data analysis, data-lake QA, and spreadsheet manipulation), the authors benchmark 11 credit assigners—including single-pass, ternary, TARL, Web-Shepherd checklist, counterfactual, Who&When ports, and a **group judge** that sees the recorded run plus $K = 3$ sibling rollouts of the same task with their rewards—across GPT-6 luna and Claude Sonnet 5.5 in hindsight, blind, and opposite-outcome conditions.

### Why it works

Replaying at the API boundary decouples causal measurement from container-checkpointing quirks while keeping the harness untouched: 97% of branched rollouts reproduce their recorded prefixes identically, and two disjoint 8-rollout halves agree on the sign of jointly decisive steps 98% of the time. Under hindsight, single-trajectory judges fail the opposite-outcome test because they lack an empirical baseline for how hard the task is or what alternatives the policy actually generates; given only one trace and a pass/fail bit, the judge rationalizes the label backward. Showing $K = 3$ sibling rollouts supplies the missing on-policy counterfactual distribution directly in context, revealing which tool calls actually separated passing and failing attempts by the same policy.

### Evidence

The authors report results across all 980 trajectories (95% paired-bootstrap intervals $\approx \pm 0.05$ for sign accuracy and $\pm 0.07$ for point of commitment; Figure 2, Figure 3, Table 12, Appendix E):

| Assigner (GPT-6 luna) | Hindsight Decisive Sign Acc | Opposite-Outcome Sign Acc | Top-1 Point of Commitment | Advantage $R^2$ |
| --- | --- | --- | --- | --- |
| Single-pass | 77% (56% cov.) | 25% | 39% (chance 15%) | 0.064 |
| Counterfactual judge | 79% (73% cov.) | 27% | — | 0.058 |
| TARL port | 89% (10–23% cov.) | 30% | — | — |
| Who&When (all-at-once) | 96% (10–23% cov.) | 5% | 32% | — |
| Group judge ($K=3$) | **85%** (~50% cov.) | — | **48%** | **0.10** |

Every single-trajectory judge's affine-fit MSE sits at 0.035–0.037 against a label noise floor of 0.013, confirming that none recovers advantage magnitude. Without the outcome (blind), single-pass sign accuracy drops to 55% and no single-trajectory judge beats a constant dataset pass-rate baseline on value estimation, whereas the blind group judge leads at 65% sign accuracy and 36% top-1 point-of-commitment (vs. 29% single-pass). One sibling rollout ($K=1$) adds no gain over single-pass, $K=3$ captures the benefit at $0.002 per trajectory on GPT-6 luna, and $K=8$ adds nothing over $K=3$. Upgrading the judge to Claude Sonnet 5.5 does not improve overall decisive sign accuracy (where abstentions count as wrong: single-pass falls from 0.68 to 0.62, counterfactual from 0.74 to 0.65); the stronger model simply commits to fewer steps.

### Limitations and open questions

The authors note that CreditBench measures advantage relative to what the same policy would have sampled rather than an optimal policy, covers one harness and one policy model on three data-work benchmarks with binary rewards, and at $N=16$ only flags large step effects as decisive; prefixes that fail to replay deterministically are excluded. My read: the opposite-outcome inversion test is a devastating diagnostic that should become standard for any process judge, though the study does not yet run an end-to-end RL training loop comparing group-judge sparse sign advantages against vanilla GRPO, so the downstream RL sample-efficiency gain remains to be verified.

### How to apply

If you already run GRPO or best-of-$N$ rollouts for tool-using agents, stop using single-trajectory hindsight judges as dense scalar advantages. Instead:

1. Pass the target trajectory alongside $K=3$ compactly rendered sibling rollouts from the same GRPO group (with their verifier rewards) into a single-pass judge.
2. Treat the judge output as a **sparse, sign-only** credit signal on high-confidence steps rather than trusting continuous magnitudes.
3. Before deploying any custom process judge, run the **opposite-outcome sanity check** on 50 trajectories: flip the pass/fail label and check how sharply sign accuracy inverts.

**Smallest experiment:** On 50 multi-step agent trajectories from your own eval suite, run your current judge prompt in hindsight, blind, and flipped-outcome modes, then add $K=3$ sibling rollouts (~$0.10 total API cost at $0.002/trajectory) and measure whether blind agreement with causal re-rollouts improves.

Assessment: Adopt now. Switching from single-trajectory scalar judge scores to a K=3 sibling-rollout group judge with sparse sign-only credit is nearly free in GRPO pipelines and directly fixes a proven failure mode.

### Connections

Prior agent attribution work validated judges against human-labeled culprit steps or downstream RL gains, leaving causal accuracy unmeasured. CreditBench supplies direct counterfactual ground truth for unmodified tool-using agents and demonstrates that opposite-outcome inversion—not noise—drives hindsight judge scores (self-agreement across repeated runs is 87–100%). Connections: complements Idea 7 on verifying self-improvement signals and echoes Idea 10's finding that better evaluation protocols expose biases hidden by standard judge setups; also pairs naturally with Idea 8's GRPO training loop, which already generates the sibling rollouts needed by the group judge.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](https://arxiv.org/abs/2612.35807) — CreditBench replays agent trajectories at the API boundary to obtain causal step-advantage labels on 980 trajectories, and shows a single-pass hindsight judge drops from 77% to 25% decisive sign accuracy under flipped outcomes while a judge shown K=3 sibling rollouts reaches 85% sign accuracy, 48% top-1 point of commitment (chance 15%) and advantage R^2 of 0.10.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: +relation alternative-to ENV-20261228-10.
- 2026-12-24: created from bulletin 2026-12-24 (#1).
