---
id: AG-20261207-06
title: Measure recursive self-improvement by editor advantage on a fixed target, not benchmark curves
tldr: Comparing an evolved agent and its parent as editors of the same fixed target under equal budgets separates skill at improving from headroom; evolved editors were not reliably better across five models.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [agent-evaluation, benchmark-quality, statistical-power, scaffold-search, harness-coupling, agent-safety]
aliases: [editor advantage, matched-target editor comparison, Waiting for Gödel, fixed-target RSI measurement]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-07'
sources:
- {arxiv: '2612.06167', title: 'Waiting for Gödel: Do Self-Improving Agents Improve at Improving?', role: origin}
related:
- {id: ENV-20261126-10, rel: alternative-to}
superseded_by: null
---

## Summary

Recursive self-improvement is usually diagnosed from accelerating benchmark scores, which is neither necessary nor sufficient: shrinking headroom can hide a better improver, and changes in what is left to improve can fake acceleration. The paper defines gain g(B;A) as the reward change when editor A edits target B, and editor advantage e(B;A,C) as the gain difference against a comparison editor. Its loop keeps an archive from A0, selects parents on editor advantage, task reward and child count, and has each child edit a fresh copy of the same parent under the same editing budget and evaluation history, so child and parent are compared as editors of one identical target. Benchmarks are Polyglot, Terminal-Bench 2.0 and ARC-AGI-3 (ARC-Interactive corpus), with Kimi-K3, Kimi-K3.1-Pro, GLM-5.3-Flash, Claude Sonnet 5.5 and Claude Opus 5.5 as editor models. Self-modification improves validation task performance for all models and stronger models score higher as editor and solver, yet evolved editors are not reliably better editors than the initial editor even with explicit selection for editor advantage, post-edit reward differences are small, and evolved editors write fewer tokens per edit, which the authors read as efficiency rather than quality. The authors also reproduce a Hyperagents advantage under the original prompt, but the gap narrows substantially once the starting prompt states where the evaluation logs live. Caveats: harness edits only with fixed weights, three benchmarks, finite editing budgets, and three edits per comparison make estimates noisy; the authors note a null result does not rule out recursive self-improvement at larger scale.

## Detail

### Problem

Recursive self-improvement (RSI) is a loop where improvements make the system better at producing further improvements. Safety frameworks and regulation lean on measuring it, but the usual signal, accelerating benchmark scores, is neither necessary nor sufficient: shrinking headroom can hide better improvers, and changes in what is left to improve can fake acceleration. Self-improving-agent papers that report rising reward do not show the agent became a better improver.

### Mechanism

**Editor and target.** Each self-edit has two roles: the editor makes a modification and the target is modified. In self-modification, one agent plays both.

**Harness self-modification.** The agent edits its own harness (prompts, tools, control flow); model weights are fixed.

**Gain.** $g(B;A)=r(B^{[A]})-r(B)$: the reward change when editor $A$ edits target $B$, where $r$ is mean benchmark reward.

**Editor advantage.** $e(B;A,C)=g(B;A)-g(B;C)$.

1. Keep an archive of agents, starting from $A_0$.
2. Select a parent $A_{i_n}$ (favouring high editor advantage, high task reward and few children).
3. The parent edits a copy of itself, producing child $A_{n+1}$; evaluate $r(A_{n+1})$.
4. The child edits a fresh copy of the same parent under the same editing budget and evaluation history, giving $A_{i_n}^{[A_{n+1}]}$.
5. Compute $e_{n+1}=r(A_{i_n}^{[A_{n+1}]})-r(A_{n+1})$, which compares child and parent as editors of the same target. Archive child with $r$ and $e$.
6. At the end, compare a selected evolved editor with the initial editor on shared targets with three independent edits each.

Benchmarks: Polyglot, Terminal-Bench 2.0, ARC-AGI-3 (ARC-Interactive corpus). Five editor models: Kimi-K3, Kimi-K3.1-Pro, GLM-5.3-Flash, Claude Sonnet 5.5, Claude Opus 5.5.

### Why it works

Holding the target fixed removes the confound that each self-edit changes both who edits next and what is left to edit. Selecting parents on task reward alone can raise performance while leaving editing ability unchanged. The authors give no further mechanism; my read: the matched-target design is the whole contribution, and it works because the gain difference isolates editor skill.

### Evidence

**Authors report:** self-modification improves validation task performance across all models; stronger models reach higher scores as editor and solver; but evolved editors are not reliably better than the initial editor even with explicit selection for editor advantage, differences in post-edit reward are small, and evolved editors write fewer tokens per edit, which the authors read as efficiency, not quality.

**Reproduction of Hyperagents.** The authors reproduce the advantage reported by Zhang et al. (2026c) under the original prompt, but the gap substantially narrows when the starting prompt states the location of the evaluation logs. The per-benchmark numbers are in tables I did not extract fully, so I give no figures beyond these.

### Limitations and open questions

Harness edits only, no weight updates; three benchmarks; finite editing budgets. The authors state a positive instance would not show persistent feedback, and a null result does not rule it out at larger scale. I did not read all appendices, so this card is a skim of the main text.

My read: the prompt-ablation finding is the most actionable; it suggests several 'learned' advantages in self-improving agents may be recoverable by telling a fixed agent where logs live.

### How to apply

**When:** you evaluate self-improving agents or agent-evolution loops.

**Steps:** for each new agent, have it and its parent edit the same copy of the parent under identical budgets; log editor advantage; add a fixed-editor control with an informed prompt.

**Pitfalls:** noise from three edits is large; compare distributions.

**Smallest experiment:** take one evolved agent and the initial agent, run three edits each on the same target, and compare post-edit rewards.

Assessment: Watch. A clean measurement design with a null result at small scale; wait for larger-budget replication.

### Connections

Closest prior work: Hyperagents (Zhang et al., 2026c), which reports a meta agent that becomes better at improving by comparing it with a fixed-editor ablation, and Gödel-machine-style self-modification. The difference is the matched-target editor comparison and the prompt confound.

**Connections.** Idea 2 shows harness details alter cost and little else; this paper finds harness self-edits help scores but not editing skill. Idea 3 (hacking) is a reminder that rising reward needs a control.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167) — Across three benchmarks and five editor models, harness self-modification raised task scores everywhere, but evolved editors were not reliably better editors of the same target than their parents, and a reproduced Hyperagents advantage shrank once the prompt named the location of the evaluation logs.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-07: created from bulletin 2026-12-07 (#6).
