---
id: AG-20270101-03
title: Harness self-improvement should credit edits against measured per-task pass rates, not diaries
tldr: Crediting harness edits against per-task estimated pass rates, with reruns and strict two-reversal fix labels, beats proposer diaries on OfficeQA (64.8% vs 58.5% Meta-Harness).
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [scaffold-search, self-improvement, agent-evaluation, harness-coupling, statistical-power, multiple-testing]
aliases: [EviMap, measured-evidence harness memory, per-task pass-rate baseline, confirmed fix crediting]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.48915', title: 'EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses', role: origin}
related:
- {id: AG-20261211-06, rel: alternative-to}
- {id: AG-20261127-06, rel: alternative-to}
- {id: AG-20261218-10, rel: alternative-to}
superseded_by: null
---

## Summary

An LLM optimizer that repeatedly edits an agent's prompts, tools and control code keeps the edits that score better, and existing systems steer later rounds with the proposer's own diary of what each edit fixed. Because agents are stochastic, a diary mistakes one lucky outcome for a cause: when 63 retained apparent fixes on OfficeQA were retested six more times each, in the 23 cases where all prior attempts had failed the parent still passed 31.9% of the time against 50.0% for the edited harness, and the edit won only 12 of 23 comparisons. EviMap instead keeps a shared memory of every run per task, estimates each task's pass rate with a Jeffreys prior over runs of the current harness and up to two ancestors, and labels each task stable pass, stable failure or unstable. Edits are scored as their outcome minus the estimated baseline on a sample mixing all three groups, and the leading edit must win again on a rerun before acceptance. A task counts as a confirmed fix only after two agreeing prior outcomes that both runs of the edit reverse, and the proposer is given a success-failure pair from one unstable task with the first divergent tool call highlighted. With a fixed 27B executor over 12 rounds, EviMap reaches 64.8 ± 0.5 on OfficeQA versus 58.5 ± 2.4 for Meta-Harness and 41.7 versus 33.1 on BrowseComp-Plus, while on AppWorld every optimizer including EviMap overfits the selection split and trails the starting harness on the Normal split. The main caveat is cost: at least two extra runs per screened task, and only three searches per method were run.

## Detail

### Problem

**Harness optimization** (a form of recursive self-improvement) lets a language model repeatedly edit an agent's harness, meaning its prompts, tools and control code, keeping edits that score better. Systems such as Meta-Harness keep a *diary*: the proposer's notes on what each edit fixed, which guide the next proposals.

Agents are stochastic, so "the edit made the agent solve task X" is often false. The authors retested 63 apparent fixes from edits retained on OfficeQA: each pairs an edit with a question the parent harness missed and the edited harness solved. Running each version six more times, in the 23 cases where *all prior attempts had failed*, the parent still passes 31.9% of the time on average, the edited harness 50.0%, and the edit wins only 12 of 23 comparisons (Table 4). A diary that records these as fixes steers later rounds away from failures that are not actually solved and toward extending edits that did nothing. Errors compound across rounds.

### Mechanism

**Selection bias (winner's curse):** if you try several edits and keep the best-scoring one on a noisy evaluation, its measured score is biased upward.

**Jeffreys prior** $\mathrm{Beta}(1/2, 1/2)$: a standard uninformative prior for a success probability; with $k$ successes in $n$ trials the posterior mean is $(k + 1/2)/(n+1)$.

**Stable pass / stable failure / unstable task:** a task that has succeeded on every recorded run, failed on every run, or both.

EviMap is a shared memory $\mathcal{M}_t$ holding, for every task $i$, all runs (harness version, success flag, trace), and for every evaluated edit the components changed, the failure modes it claimed to address, its scores and its confirmed fixes and regressions.

1. **Estimate per-task pass rates.** Pool runs of the current harness and up to two ancestors. With $k_{it}$ successes in $n_{it}$ runs,
$$p_{it} = \frac{k_{it} + 1/2}{n_{it} + 1}.$$
Label each task stable pass ($k = n$), stable failure ($k = 0$) or unstable.
2. **Propose from contrasts.** For unstable tasks, obtain one success and one failure on the current harness (rerunning tasks with $p_{it}$ nearest 0.5), highlight the first tool call where the two traces diverge, and give these pairs to the proposer. Three edits are drafted per round. The third is steered: pick the failure mode $m^\star$ (wrong answer, timeout, no answer) maximizing expected failures $D_t(m) = \sum_{i \in \mathcal{I}_{mt}} (1 - p_{it})$, and target it through the two harness components with the fewest prior attempts on $m^\star$.
3. **Screen with a baseline.** Evaluate all edits on a shared task sample $S_t$ drawn from all three groups. The gain is
$$G_r(e) = \sum_{i \in S_t} \big(s^{(r)}_{it}(e) - p_{it}\big),$$
where $s^{(r)}_{it}(e) \in \{0,1\}$ is the edit's outcome on run $r$. A success on a task the parent usually passes adds little.
4. **Confirm.** Rerun the leader with $p_{it}$ fixed. Require $G_1 > 0$, $G_2 > 0$ and $(G_1+G_2)/2 \ge \sigma_t/2$, a heuristic threshold of half the standard deviation of the success count under independent Bernoulli trials (built from $\sum_i p_{it}(1-p_{it})$).
5. **Credit fixes strictly.** Task $i$ counts as a confirmed fix only if it has at least two prior outcomes that all agree (say, all failures) and both runs of the edit reverse them. Successes on unstable tasks add to the gain but never count as fixes.
6. **Gate.** Compare the edited harness with its parent on a separate selection set, rerun disagreements, and reject an edit that trails the best accepted rate by more than 3 points and 3 tasks.

### Why it works

The diary confuses *what happened once* with *what the edit caused*. Subtracting $p_{it}$ turns each outcome into an estimate of improvement over the parent's expected behaviour, and the rerun averages away half of the selection bias (the paper's Proposition 3.1, under its screening assumptions). Requiring two agreeing prior outcomes and two reversals makes a "fix" label rare but trustworthy, so the memory that guides later proposals stops carrying false beliefs forward. Pairing a success with a failure on the same task and pointing at the first divergent tool call gives the proposer a concrete, contrastive diagnosis rather than a single failed trace.

### Evidence

**Setup.** A fixed 27B executor in thinking mode; a separate proposer model; three edits per round for 12 rounds; three independent searches per optimizer; each selected harness evaluated three times on held-out test questions. Benchmarks: OfficeQA Full (246 Treasury Bulletin questions), BrowseComp-Plus (retrieval over about 100,000 documents), AppWorld. Baselines start from the same harness in the VERSE framework: Meta-Harness, an edit ledger adapted from RRSI, and adapted AFlow, GEPA and Reflexion.

**Main results** (Table 1, mean ± SD over three searches). OfficeQA: EviMap 64.8 ± 0.5 versus Meta-Harness 58.5 ± 2.4 (+6.3 points); GEPA has the best single search (66.7) but a 62.9 mean. BrowseComp-Plus: EviMap 41.7 ± 3.9 versus Meta-Harness 33.1 (+8.6) and edit ledger 39.6 (overlapping ranges). AppWorld: all six optimizers beat the unoptimized harness on the Challenge split used for selection but trail it on Normal (Reflexion comes closest, 96.1% versus 96.2%).

**Ablations.** With evaluation rules held fixed, swapping the diary for the map raises OfficeQA mean accuracy from 62.6% to 64.8%, and the worst map search (64.3%) beats the best diary search (63.6%); against a ledger control the map adds 9.2 points on OfficeQA and 4.8 on BrowseComp-Plus. Adding the acceptance gate alone raises Meta-Harness from 58.5% to 61.5%; keeping the map but restoring Meta-Harness's rules costs 3.7 points.

### Limitations and open questions

Three searches per method is a small sample; BrowseComp-Plus ranges overlap with the edit ledger. On AppWorld every optimizer, including EviMap, overfits the selection split and underperforms the starting harness on Normal, so the method does not solve overfitting to the optimization set.

My read: the expensive part is reruns. The paper reports executor-episode counts (Table 3) broadly comparable to baselines, but teams with costly tasks should budget for at least two extra runs per screened task.

### How to apply

**When:** any automated prompt, tool or harness optimization loop (including DSPy- or GEPA-style searches) on a stochastic agent.

**Steps.**
1. Log every run per task with harness version; compute $p_i = (k_i + 0.5)/(n_i + 1)$.
2. Score candidate edits by $\sum_i (s_i - p_i)$ on a shared sample mixing stable passes (regression detectors), stable failures (fix detectors) and unstable tasks.
3. Rerun the winner once; accept only if both runs are positive and the mean clears about half a standard deviation.
4. Only call something a fix after two agreeing prior failures and two reversals; feed the proposer success/failure pairs with the first divergent tool call.

**Smallest experiment:** take the last 20 "fixes" your optimizer logged, rerun parent and child six times each, and count how many survive. If fewer than two thirds do, your loop is learning from noise.

Assessment: Try in an experiment. The audit finding alone justifies adding baseline-corrected scoring and reruns to any harness optimizer; the full system is a reasonable default to try.

### Connections

Meta-Harness exposes past candidates' code, scores and traces; RRSI records edits and their effects; HarnessBank uses paired score differences on sampled tasks; AHE checks predicted fixes in the next round; VERSE lets the optimizer replay failures. EviMap's difference is to use per-task *pass-rate histories* both to choose which tasks to screen on and to score outcomes against a baseline, and to separate aggregate gain from confirmed per-task fixes.

**Connections.** Idea 6 makes the same statistical point for test-time selection: aggregate numbers (pass@k, one-shot wins) hide per-task overlap, and cheap, targeted label queries can certify what matters. Idea 8 is its memory twin for experience sharing: store only what generalizes.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915) — Scoring harness edits against per-task Jeffreys pass-rate baselines with a confirmation rerun and two-reversal fix labels reached 64.8 ± 0.5 on OfficeQA versus 58.5 ± 2.4 for Meta-Harness and 41.7 versus 33.1 on BrowseComp-Plus, while an audit of 63 diary "fixes" found the edit won only 12 of 23 retested cases where all prior attempts had failed.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#3).
