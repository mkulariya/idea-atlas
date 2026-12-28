---
id: AG-20261211-02
title: A monitor validated on one agent can fail or invert on another; revalidate directly
tldr: Reusing a runtime failure monitor after the agent or environment changes often drops it to chance or inverts it; a few labelled target episodes, not source AUROC, decide reuse.
section: agents
also_in: []
subtopic: agent-safety-security
type: finding
tags: [monitorability, agent-safety, agent-evaluation, distribution-shift, statistical-power]
aliases: [monitor portability, SELECT TRUST, directed monitor reuse evidence, source-to-target AUROC]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-11'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.14846', title: 'Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse', role: origin}
related:
- {id: AG-20261203-03, rel: alternative-to}
- {id: AG-20261125-04, rel: combines-with}
- {id: AG-20261217-01, rel: alternative-to}
- {id: AG-20261218-04, rel: alternative-to}
- {id: PT-20261224-10, rel: combines-with}
- {id: AG-20261228-08, rel: combines-with}
superseded_by: null
---

## Summary

Teams train a runtime monitor that flags harmful or failing agent behaviour, report a strong AUROC, then upgrade the agent with a new base model, a replaced tool, widened permissions or a new task environment, assuming the monitor still works. The paper separates three questions — monitorability (is the target learnable in domain), portability (does a monitor fitted on a source still order target episodes correctly) and actionability (can an alarm fire early enough to intervene) — and finds that neither greater model capability nor environment similarity reliably predicts successful reuse, with some reused monitors no better than chance or inverted. Its confirmatory study covers 1,532 GPT 5.5 episodes across three machine-checkable environments, FIN, ToolSandbox and HarnessAudit, with follow-up studies adding GPT 4.1 and GPT 4.1 mini on ToolSandbox; tasks, metrics, decision margins and analysis were specified before the final experiments. In the frozen comparison no tested shortcut replaced target evidence, and direct measurement on up to 20 labelled target examples beat more sophisticated statistical prediction of transfer magnitude. Reuse is decided by SELECT TRUST, a sequential stage that approves a monitor only when an anytime-valid test on accumulated target evidence crosses a trust threshold fixed in advance, controlling false trust under an independence assumption on target pairs. Early alarm timing is then calibrated separately on naturally occurring process harm as an alarm-versus-false-cut curve, not as an AUROC guarantee. The caveats are coverage — a small set of machine-checkable environments and mostly one model family — and a statistical guarantee that holds only under the independence assumption.

## Detail

### Problem

Teams train a monitor that flags harmful or failing agent behaviour at run time, report a strong AUROC, and then upgrade the agent: a new base model, a replaced tool, widened permissions or a new task environment. The usual assumption is that the monitor still works, or that a more capable model or a similar environment makes it more likely to.

The authors show that assumption is unsafe: previously reliable monitors can fall to random guessing or flip, rating safe behaviour as harmful and harmful behaviour as safe. A monitor that silently inverts is worse than no monitor, because people stop looking.

### Mechanism

**Runtime monitor.** A classifier that reads a partial agent trajectory and scores how likely it is to end in failure or harm, so a system can alert or cut the run.

**AUROC.** The probability that a randomly chosen harmful episode gets a higher score than a randomly chosen clean one. 0.5 is chance; below 0.5 means the ranking has reversed. It measures ordering, not deployment utility.

**Monitorability, portability, actionability** (the paper's three separate questions): is the target learnable *in domain*; does a monitor fitted on a *source* still order target episodes correctly; and can an alarm fire early enough to intervene.

**Anytime-valid test.** A sequential statistical test whose error guarantee holds however long you keep collecting evidence.

1. **Define directed quantities.** For a source $S$ and target $T$, let the in-domain target AUROC be that of a monitor trained and evaluated on $T$, and the source-to-target AUROC that of a monitor fitted on $S$ and evaluated on $T$. Reporting the pair separates "the target is learnable" from "the source monitor transfers".
2. **Probe the target directly.** Evaluate the candidate monitor on a small number of labelled target examples. The paper reports that up to 20 labelled examples beat more sophisticated statistical prediction methods in the tested grid.
3. **Decide reuse with SELECT TRUST.** A sequential stage accumulates target evidence and approves reuse only when an anytime-valid test crosses a trust threshold. Under the paper's independent-pair assumption this controls *false trust*: wrongly approving a non-portable monitor. The portability bar was fixed in advance.
4. **Treat early detection separately.** After reuse is approved, calibrate whether alarms are early enough. The paper evaluates alarm timing on naturally occurring process harm as an alarm-versus-false-cut curve, not as an AUROC guarantee.

### Why it works

Source AUROC says nothing about the target without assumptions linking the class-conditional score distributions of the two settings; the paper notes that bounded class-conditional shift would give a bound, but nothing guarantees it. Failures come from different places (identifiability, signature shift, polarity, marginal shift), so a single score collapses distinct causes.

My read: the finding that a few direct labels beat statistical predictors is the useful practical message, and it is just a reminder that a target-side measurement is the only evidence about the target.

### Evidence

**Confirmatory study.** 1,532 GPT 5.5 episodes across three machine-checkable environments: FIN (point-in-time financial evidence), ToolSandbox (prerequisite and information failures at varied trajectory depth) and HarnessAudit (permission and resource violations in a real multi-agent tool-using framework with a hidden deterministic audit). Follow-up studies add GPT 4.1 and GPT 4.1 mini on ToolSandbox. Tasks, metrics, decision margins and analysis were specified before the final experiments; other analyses are labelled follow-ups.

**Findings.** Neither greater model capability nor environment similarity reliably predicts successful reuse; some reused monitors were no better than chance or inverted. In the frozen comparison, no tested shortcut replaced target evidence, and direct target measurement was the strongest estimator of transfer magnitude. HarnessAudit is learnable in domain for all three base models, and a residual transfer gap remained after removing identity features from the monitor.

I did not extract the exact AUROC values per cell, so use the paper's tables for them.

### Limitations and open questions

All empirical episodes come from a small set of environments and mostly a single model family (GPT-family models); the statistical guarantee holds only under an independence assumption on target pairs; actionability analysis is retrospective. The benchmarks are machine-checkable by design, unlike many real harms.

My read: the practical claim ("revalidate when anything material changes") is well supported; the claim that no shortcut helps is only as strong as the shortcuts tested.

### How to apply

Reach for it whenever a monitor, classifier or guard model sits on an agent that you plan to upgrade.

1. Keep a small labelled target set (tens of episodes) per environment, refreshed when model, tools or permissions change.
2. Before enabling a reused monitor, measure its AUROC on that set, and check the sign.
3. Use a sequential test rather than a single threshold if you will keep gathering labels.
4. Track early-alarm rate at a fixed false-cut budget as a separate metric.

Smallest experiment: take your current monitor and last two agent versions, label 20 episodes from the new one, and compare AUROC with the original.

Assessment: Adopt now. The recommendation to revalidate on a small labelled target set is cheap and the failures it guards against are severe.

### Connections

Earlier work the paper cites shows that partial trajectories can support early failure prediction, online auditing and repair across web, software, dialogue and multi-agent settings. What is new is the directed framing (source vs target) and splitting monitoring into monitorability, portability and actionability, plus a decision rule for reuse.

**Connections:** idea 9 (PGVR) is an example of a safeguard whose guarantee depends on setup assumptions; idea 6 locks the judge for the same reason, so evaluation signals stay comparable.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse](https://arxiv.org/abs/2612.14846) — Across 1,532 GPT 5.5 episodes in FIN, ToolSandbox and HarnessAudit, monitors fitted on a source environment sometimes fell to chance or inverted on the target, and up to 20 labelled target examples beat statistical predictors of transfer magnitude.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: +relation combines-with AG-20261228-08.
- 2026-12-24: +relation combines-with PT-20261224-10.
- 2026-12-18: +relation alternative-to AG-20261218-04.
- 2026-12-17: +relation alternative-to AG-20261217-01.
- 2026-12-11: created from bulletin 2026-12-11 (#2).
