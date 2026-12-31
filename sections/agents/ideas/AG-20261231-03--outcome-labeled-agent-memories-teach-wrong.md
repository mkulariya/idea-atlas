---
id: AG-20261231-03
title: Outcome-labeled agent memories teach the wrong lessons in noisy-reward domains
tldr: Storing raw returns as memory labels records trades that beat nothing as successes; correcting labels to counterfactual contribution fixes formation but still leaves half of reuses harmful.
section: agents
also_in: []
subtopic: memory-context
type: finding
tags: [memory-systems, credit-assignment, agent-evaluation, skills, distribution-shift]
aliases: [experience mirage, Experience Mirage, outcome misattribution, historical action contribution, reuse value]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-31'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.45911', title: 'Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents', role: origin}
related:
- {id: AG-20261217-08, rel: alternative-to}
- {id: AG-20261228-06, rel: alternative-to}
superseded_by: null
---

## Summary

Agent memory systems that write lessons from raw outcomes can learn the environment instead of the agent's decision. In portfolio management the paper defines the historical action contribution as the score of the action taken minus a reference action on the same market path, and the reuse value of a memory as the return with the memory minus the return without it. Return and contribution have opposite signs in 52.2%-59.2% of records where both exceed 50 basis points under every reference, and on PortBench 58 of 93 qualifying profitable trades earned less than leaving holdings unchanged. Replacing return feedback with contribution feedback improved later returns in only 18 of 36 comparisons, so fixing formation does not settle reuse. LLM selection of experiences beat using no memory in only 5 of 9 settings even though a beneficial choice existed in all 9. Use it on any agent that writes lessons from outcomes partly outside its control: store a reference-action counterfactual, the state conditions of the episode, and running reuse value. The main caveat is historical replay in one domain, with the memory systems adapted inside one shared framework.

## Detail

### Problem

Memory is now a default component of agents: Reflexion-style reflections, Mem0-style fact stores, skill libraries and "lessons learned" files. They work well where feedback is clean, such as code with unit tests. Many real deployments are different: the outcome mixes the agent's action with everything else that happened (market moves, user behaviour, other systems). This paper shows, in portfolio management, that even *real* experiences can be harmful memories, and that the obvious fix (better credit assignment) is not enough on its own. Anyone building agents that learn from logs in ops, sales, ads or finance faces the same trap.

### Mechanism

**Credit assignment** is deciding how much of an outcome an action caused. In portfolio evaluation, **performance attribution** compares the action taken with a **reference action** (for example leaving holdings unchanged) on the same market path. The paper defines the **historical action contribution** $C_s = J_s(a_s) - J_s(a_s^{\mathrm{ref}})$: the score $J_s$ of the action actually taken at time $s$ minus the score of the reference action, from the same starting holdings. The **reuse value** of an experience $m$ at a later time $t$ is $U_t(m) = R_t(a_t^{m}) - R_t(a_t^{0})$: the return after costs when acting with the memory minus the return of the reference action without it.

The paper is a diagnosis with controlled interventions, not a new method. It separates two failure points.

1. **Memory formation (outcome misattribution).** The realized return $Y_s = R_s(a_s)$ is what most memories store as success or failure. When $Y_s$ and $C_s$ have opposite signs, a profitable action that underperformed the reference is stored as a success, or a losing action that beat it as a failure. The authors audit 1,572 trades from deterministic strategies against four references (unchanged holdings, constrained equal weight, neutral mean-variance, inverse volatility).
2. **Feedback intervention.** In rolling monthly evaluations (2022-2025, 48 decision points), they replace return feedback with contribution feedback relative to a neutral allocation and check whether later returns improve.
3. **Memory reuse (contextual reversal).** A lesson from a trade that genuinely beat its reference ($C_s>0$) can still hurt when reused ($U_t(m)<0$) because the market state differs. They test whether LLMs can choose useful experiences at decision time when given contribution-based evaluations, current context and past reuse outcomes.
4. Six memory methods are adapted to one portfolio framework (FinMem, Reflexion, Mem0, AgeMem, MemHarness, Experience-Following) with three LLMs (GLM-5.3-Flash, Hy3, Doubao-Seed-2.0-Pro) on three datasets (PortBench, 50 S&P 500 stocks, 49 Fama-French industry portfolios). A shared optimizer turns signals into allocations, so differences come from memory.

### Why it works

Two separate mechanisms are at work. First, outcome labels are confounded: the return includes the market's move, so the memory learns the market, not the decision. Second, agents generalize: decision traces show they turn an evaluation of one trade into a broad strategy recommendation and follow it in a new state. Fixing the label addresses only the first. My read: this is the agent-memory version of off-policy evaluation without a baseline; a lesson is only valid conditional on the state it came from, and current memory systems store lessons without their conditions.

### Evidence

The authors report (Section 3, Figure 2):

- Return and contribution have opposite signs in 52.2%-59.2% of records where both exceed 50 basis points, under every reference.
- On PortBench, 58 of 93 qualifying profitable trades earned less than leaving holdings unchanged, and 16 of 32 losing trades earned more.
- Among 870 memory-agent trades, switching the reference from unchanged holdings to inverse volatility adds only 12 positive contributions but reverses the sign of 306.
- Replacing return feedback with contribution feedback improves later returns in only 18 of 36 comparisons, a coin flip.
- LLM-based selection of experiences beats using no memory in only 5 of 9 settings, although a beneficial choice existed in all 9. Thinking-enabled models choose well when reuse rules are clear or learnable from enough examples, but make harmful choices in real markets even after stating reuse conditions.

### Limitations and open questions

Historical replay, not live trading; models may have seen the market history during pretraining, which the authors acknowledge. The memory systems are adaptations inside one shared framework and may not reflect their original capabilities. Reuse experiments use predefined reuse actions, so agents that compose new strategies from several memories are not tested. Finance is an extreme case of noisy outcomes.

My read: the formation-stage numbers are clean and transferable; the reuse-stage results are more domain-specific. The negative result (contribution feedback helps in only half the cases) is the most important and least comfortable finding.

### How to apply

Apply it to any agent that writes lessons from outcomes where the outcome is partly outside the agent's control.

1. Store each memory with a counterfactual: what would a reference policy (do nothing, default action) have achieved on the same episode? Label by the difference, not the raw outcome.
2. Store the conditions under which the lesson was formed (state features), and require a match before reuse.
3. Log reuse value: when a memory is used, compare against acting without it, and retire memories with negative running reuse value.
4. Do not assume a stronger reasoning model fixes reuse; measure.

**Smallest experiment:** replay one month of your agent logs, compute outcome-based and reference-based labels for each stored lesson, and count sign disagreements. Above 20%, your memory is learning the environment, not the agent.

Assessment: Try in an experiment. The audit is cheap and the failure is likely in any memory built from confounded outcomes, though fixes are not yet proven.

### Connections

Prior financial-agent work notes noisy feedback and shifting markets, and memory research assigns credit to memory operations. The new contribution is splitting the problem into formation and reuse, quantifying both with counterfactual reference actions, and showing that fixing formation does not fix reuse.

**Connections:** idea 1 is the evaluator-side version (outcome labels pass bad process). Idea 9 shows that strong negative feedback on failures helps RL; this paper warns that "failure" itself can be mislabeled when outcomes are noisy. It contrasts with skill-library approaches (Voyager-style) that assume verified success transfers.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-31 · origin · [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911) — Auditing 1,572 trades and 870 memory-agent trades in portfolio management, the paper shows outcome and counterfactual-contribution labels disagree in 52.2%-59.2% of records above 50bp, that contribution feedback improves later returns in only 18 of 36 comparisons, and that LLM experience selection beats no memory in only 5 of 9 settings.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: created from bulletin 2026-12-31 (#3).
