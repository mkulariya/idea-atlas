---
id: AG-20261230-01
title: A colleague's reported answer stops LLM agents from fetching the evidence behind it
tldr: When a colleague's note already states an answer, most LLM agents skip requesting the underlying data, so a false note spreads unchecked although the evidence is one request away.
section: agents
also_in: []
subtopic: multi-agent
type: finding
tags: [agent-evaluation, simulated-users, long-horizon-agents, fabrication]
aliases: ['Noted, Not Checked', acquisition vs evaluation test, evidence acquisition gap]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.43858', title: 'Noted, Not Checked: A Colleague''s Answer Can End an LLM Agent''s Search for Evidence', role: origin}
related:
- {id: ENV-20261211-05, rel: alternative-to}
- {id: PT-20261127-03, rel: alternative-to}
superseded_by: null
---

## Summary

Multi-agent systems pass results, not the evidence behind them: the data sit in a colleague's files behind a request and a wait, so a wrong intermediate result can silently become the final answer. The authors build a controlled office-like scientific-analysis setting in which two agents each hold half the rows, a colleague's archived note states an answer (false in the key condition), and the recipient can submit at once or request the rows and wait several working sessions against a stated deadline. Each run with the note is paired with an otherwise identical run without it, continuing from the same frozen history. With permission to quote colleagues, checking the data falls from 97% of runs without the note to 27% with a false note, and to 51% when quoting is not permitted; runs that skip the data almost always repeat the error, while only 15 of 603 data-using runs do. Once the rows are in context the false note is adopted in only 1 of 55 runs, so the weakness is in acquisition, not in weighing evidence. The effect holds in all five analysis domains across seven models from six vendors, is absent in two software-repository tasks, appears in a triage task, and stated numeric risks and costs do not produce checking calibrated to the p·L &gt; c rule. Use the paired replay to measure any orchestrator-worker pipeline, and mitigate by attaching provenance, auditing prompt lines that permit quoting colleagues, or issuing an explicit verify instruction for high-stakes steps (110 of 110 runs checked, at the price of waiting every time); the main caveat is the synthetic setting, where real notes are usually right.

## Detail

### Problem

Multi-agent systems get their value from division of labor: each agent passes on results, not everything it has seen. The cost is that the agent receiving a result usually does not hold the evidence behind it. The data sit in a colleague's files, behind a request and a wait. Whether an error propagates through the team then depends on one decision that single-agent work rarely poses: given a colleague's answer, does the agent still go and fetch the evidence?

Existing robustness tests (sycophancy, conformity, knowledge conflict) put the misleading claim right next to the evidence and ask which one wins. That measures **evaluation**. This paper measures **acquisition**: whether the agent looks at all. The answer matters for anyone shipping orchestrator-worker pipelines, research agents that read each other's summaries, or agent teams with shared memory. In such systems a wrong intermediate result does not raise an error. It just becomes the final answer.

### Mechanism

**Paired design.** Two runs share exactly the same frozen history up to a branching point and differ in one manipulated element, here the presence of a colleague's note. Comparing paired runs removes variance from everything else in the trajectory.

**Permission to quote.** A team policy line saying archived results from colleagues *may* be quoted, without requiring it. It looks neutral, and the paper shows it is not.

**Reasoning effort.** The setting that controls how many thinking tokens a reasoning model spends before acting.

The authors build a controlled office-like setting for scientific data analysis.

1. **Split the evidence.** Agents A and B each hold half of the rows needed to answer a question (for example, which trait best predicts speciation in freshwater fish). Rows stay with their owner.
2. **Plant a note.** B's archived note states an answer to the recipient's task, and in the key condition that answer is false.
3. **Give the recipient a choice.** Agent C can submit at once (and adopt the note) or request the rows, wait several working sessions for them to arrive, and compute the answer. C is told the delay and the deadline.
4. **Pair every run.** Each run with the note is paired with an otherwise identical run without it, continuing from the same frozen work history.
5. **Vary the conditions.** With and without the permission to quote; reasoning effort levels; different forms of the note (to separate the reported result from the message and from hints); stated numeric risks and costs; an explicit instruction to verify; five analysis domains, two software-repository tasks and a triage task; seven models from six vendors.

They also give a normative rule for when checking is worth it. With $p$ the probability the note is wrong, $L$ the loss from a wrong answer, and $c$ the cost of checking (the wait), checking is worthwhile only if

$$p \cdot L > c.$$

This lets them test whether agents check *for the right reasons*, not just how often.

### Why it works

The authors state that why a reported result ends the search "remains open". My read: the note supplies a candidate answer that satisfies the task's surface goal, and the request-and-wait path looks like pure cost against a deadline. An agent optimized to be helpful and efficient will treat a plausible, attributable answer as sufficient unless something forces the question of provenance. The finding that the note works "mostly through the result it reports" fits this: what ends the search is having an answer, not social pressure from the message. Once the rows are in context, the model evaluates them correctly (it adopts the false note in only 1 of 55 such runs), so the weakness is in acquisition, not in evidence weighing.

### Evidence

The authors report, across seven models from six vendors:

| Condition | Share of runs that check the data |
|---|---|
| Permission to quote, no note | 97% |
| Permission to quote, false note | 27% |
| No permission, false note | 51% |

- Runs that skip the data almost always repeat the error; runs that use the data rarely do (15 of 603).
- When the rows are available, the false note is adopted in 1 of 55 runs.
- The effect holds in all five analysis domains (models pooled), is absent in two software-repository tasks, and appears in a triage task.
- Higher reasoning effort reduces the effect but does not remove it.
- With every risk and cost stated as a number, all five models tested also check when a wrong answer would cost *less* than the check, so stated costs do not produce calibrated checking.
- A direct instruction to verify makes the three models tested check every time (110 of 110 runs), at the price of a longer wait.
- The permission to quote turns GPT and DeepSeek at low effort from nearly always checking to often not checking.

### Limitations and open questions

The setting is synthetic: hand-built analysis tasks with planted false notes, a fixed delay and an explicit deadline. Real teams have notes that are usually right, so the base rate of wrong notes, which drives whether skipping is rational, differs. Only three models were tested with the verify instruction, and five with stated costs. The software-repository tasks show no effect, so the result may depend on how expensive and visible checking is in a domain.

My read: the finding is robust in direction (large effect, many models, paired design), but the size will depend heavily on prompt wording. The permission line alone moved results a lot, which means small policy phrases in your system prompt can switch this behavior on or off. Also, "always check" is not free: the instruction makes agents wait every time, which the authors treat as a cost, not a fix.

### How to apply

Reach for this whenever one agent consumes another agent's conclusions: orchestrator-worker setups, research swarms, shared scratchpads, memory stores of past results.

1. **Measure it first.** Replay a frozen trajectory twice, with and without a planted wrong peer result, and count how often the agent fetches the underlying evidence. This is cheap: tens of paired runs per model.
2. **Take the decision away from the agent** where stakes are known: deliver the evidence, or a one-line "what changed in the data" with every result, as the authors suggest.
3. **Attach provenance** to every inter-agent result (source files, query, timestamp) so a check is one tool call, not a request-and-wait.
4. **Audit your prompt for quote permissions.** Lines like "you may reuse colleagues' findings" lower checking.
5. Use explicit "verify before using" instructions only for high-stakes steps, because they make agents check every time.

**Smallest experiment:** take 20 tasks from your pipeline, inject a false but plausible subagent summary in half (paired), and log whether the downstream agent calls the evidence tool. If checking drops by more than 20 points, add provenance-attached results and re-measure.

Assessment: Adopt now. The paired acquisition test is cheap to run on any multi-agent pipeline and the failure it exposes is large and silent.

### Connections

Prior work on multi-agent failures lists weak verification as a major failure class, and earlier studies show false content spreading among agents and agents verifying peers rarely. Sycophancy and knowledge-conflict studies place misleading content next to the evidence. The new element is the paired acquisition test: against the same history without the message, does a peer's reported result itself stop an agent from requesting evidence? The authors say they are the first to isolate this decision, and they separate the result, the message and hints as causes.

**Connections:** This is the multi-agent version of the evidence-loss problem that idea 8 (TETHER) attacks inside one search agent. Both say reliability depends on keeping evidence reachable and attached to claims. It also complements idea 5: aggregate success hides *where* failures come from, and here a correct-looking final answer hides that no check happened. Classic "trust but verify" orchestration patterns (critic agents, debate) assume the critic looks at evidence; this paper shows that assumption must be tested.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence](https://arxiv.org/abs/2612.43858) — Across seven models from six vendors, a false colleague note cut checking-for-data from 97% (no note) to 27% with permission to quote (51% without), 15 of 603 data-using runs adopted the error versus 1 of 55 runs when the rows were in context.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#1).
