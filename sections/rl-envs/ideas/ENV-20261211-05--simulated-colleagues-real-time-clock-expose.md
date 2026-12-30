---
id: ENV-20261211-05
title: Simulated colleagues and a real-time clock expose agents that never ask, wait or tell
tldr: An office environment with live, slow colleagues holding information the agent must request and a real-time clock shows no model solves half of tasks, failing by not asking, waiting or telling.
section: rl-envs
also_in: []
subtopic: simulated-users-tools
type: env-design
tags: [agent-evaluation, long-horizon-agents, abstention, simulated-users, benchmark-quality]
aliases: [Cooperation Bench, pass3, CooperationBench]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 4, surprise: 4}
power: 73
evidence: C
first_seen: '2026-12-11'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.15271', title: 'Cooperation Bench: Tools Are Easy, People Are Hard', role: origin}
related:
- {id: AG-20261215-03, rel: alternative-to}
- {id: AG-20261230-01, rel: alternative-to}
superseded_by: null
---

## Summary

Most agent benchmarks grade tool handling, but office work also requires asking the colleague who knows, waiting for the one who decides, and telling those affected. Cooperation Bench places the agent in an employee's accounts at a simulated property-management company with 11 office services and 287 tools, while colleagues are simulated live people who take minutes to reply and hold facts only they can supply. The clock runs at real speed so waiting costs time and acting early is possible, and the 75 tasks are long (median 217 tool calls, up to 2,449 in passing runs). A task counts as solved only if read-only judges find every positive rubric criterion met and no penalty criterion violated in each of three runs (pass3), with failure categories of not asking, not waiting and not telling. Across 22 models from 12 providers, no model solves half the tasks under pass3: the best passes 57.3% of single runs but solves only 38.7% of tasks in all three, and nine models solve none. Not asking is the most common failure in 69 of the 75 tasks, and the two leading models score almost the same while failing differently. Use the 25 public tasks to test an agent's ask/wait/tell behaviour, or borrow the design for training environments by putting a necessary fact behind a slow simulated person and penalising action before the answer arrives. The main limits are one simulated company, LLM-built rubrics and judges, and only 25 public tasks, so the strict pass3 rule may load part of the low scores onto rubric strictness rather than capability.

## Detail

### Problem

Most agent benchmarks grade whether an agent can use its tools. Real office work is done with other people: asking the colleague who knows, waiting for the one who decides, telling those affected. An agent can make every tool call correctly and still fail the job if it guesses instead of asking, acts before an approval arrives, or never reports what it did.

For anyone building enterprise agents, or training them with RL, an environment that does not contain slow, partially informed humans cannot teach or measure these behaviours.

### Mechanism

**Environment.** A simulated workplace: one property-management company with 11 office services and 287 tools (mail, records, documents and so on).

**Task setup.** An employee is away and leaves one request. The agent takes over their accounts and has to finish it.

**pass3.** A task counts as solved only if the agent meets every rubric criterion in each of three runs.

**Rubric with penalties.** The final state is graded by read-only judges against a list of criteria, some of which are penalties for bad behaviour.

The environment is built to make the three social behaviours unavoidable.

1. **Information only colleagues have.** Colleagues are simulated live people who take a few minutes to reply and hold facts the agent can learn only by asking.
2. **Real-time clock.** The clock runs at real speed and new messages arrive while the agent works, so waiting is a real cost and acting too early is possible.
3. **Long tasks.** 75 tasks (25 public, 50 private); median 217 tool calls, up to 2,449 in runs that pass, and 5,557 in the longest run.
4. **Grading.** Read-only judges check the final state against per-task rubrics with positive and penalty criteria. The failure categories are *not asking*, *not waiting*, *not telling*.
5. **Quality control.** Each task meets 17 task-level and 18 rubric-level quality criteria, checked by design review, pre-run checks, pilot-run review and an external validator. The authors report ruling out simulation flaws such as an out-of-character colleague, a reply that arrives too late to act on, or a rubric that expects something the records do not support.

### Why it works

This is an evaluation environment, so "why it works" is about measurement: because essential information is held only by simulated colleagues and replies arrive on a real clock, a model cannot reach a passing final state through tool skill alone, and the rubric penalties make ignoring people costly. My read: the strict pass3 rule makes the benchmark sensitive to consistency, which is probably why the best model's success falls from 57.3% of single runs to 38.7% of tasks.

### Evidence

**Setup.** Twenty-two models from twelve providers, three runs per task.

**Headline.** No model solves half the tasks under pass3. The best passes 57.3% of single runs and solves 38.7% of the tasks in all three runs; nine of the 22 models solve none.

**Failure modes.** Models fail by not asking, not waiting and not telling. Not asking is the most common failure in 69 of the 75 tasks. The two leading models score almost the same and fail differently: one mostly does not ask, the other mostly does not tell (the paper names them with its own model names, which I could not verify).

The 25 public tasks are released on Hugging Face. I did not check the per-model tables.

### Limitations and open questions

Only one simulated company; colleagues are simulated, so real-human variability is not captured; the rubric and judges are LLM-built (read-only judges grade the final state), so judge bias and rubric specification can matter, though the authors screen for it. Only 25 tasks are public, so most results cannot be reproduced by outsiders. The 38.7% figure is for a specific strict rule.

My read: a pass3 criterion with penalty items is harsh; part of the low scores could come from rubric strictness rather than agent capability, though the failure-type analysis points at real behaviour.

### How to apply

Use the public tasks to test your own agent, and borrow the design for training environments.

1. Run the 25 public tasks on your model, three runs each, and record which of ask/wait/tell it misses.
2. If you build your own environments, put a necessary fact behind a slow simulated person and add a penalty for acting before the answer arrives.
3. When training with RL, reward asking only when a fact is missing; the paper does not test this, so it is untested.

Smallest experiment: take five of your own tasks, add one fact only a simulated colleague knows, and measure the fraction of runs where the agent asks.

Assessment: Try in an experiment. The public tasks and the ask/wait/tell breakdown are directly usable, but only a small public set exists.

### Connections

The paper contrasts itself with benchmarks that grade tool handling alone. What is new is the setting: asynchronous human colleagues who must be consulted, a real-time clock with arriving messages, a pass3 rule, and rubric penalties targeted at three named social failure types.

**Connections:** idea 4 (CATCH) isolates memory failures in the same long-horizon regime; here the failure is in what the agent chooses to do. Together they suggest a long-task agent needs both good state retention and a policy for when to stop and ask.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [Cooperation Bench: Tools Are Easy, People Are Hard](https://arxiv.org/abs/2612.15271) — Across 22 models from 12 providers on 75 simulated-office tasks, no model solved half under pass3; the best passed 57.3% of single runs and solved 38.7% of tasks in all three, and not asking was the most common failure in 69 of 75 tasks.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to AG-20261230-01.
- 2026-12-15: +relation alternative-to AG-20261215-03.
- 2026-12-11: created from bulletin 2026-12-11 (#5).
