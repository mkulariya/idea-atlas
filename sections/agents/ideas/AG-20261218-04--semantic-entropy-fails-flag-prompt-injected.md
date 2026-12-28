---
id: AG-20261218-04
title: Semantic entropy fails to flag prompt-injected delegated agents because injections make them overconfident
tldr: Semantic entropy scores at or below chance (AUROC 0.49 and 0.29) at flagging indirect prompt injections, because injected instructions make hijacked agents more certain than compliant ones.
section: agents
also_in: []
subtopic: agent-safety-security
type: finding
tags: [prompt-injection, monitorability, agent-safety, entropy, uncertainty-calibration, agent-evaluation]
aliases: [semantic entropy monitoring, uncertainty-based agent monitoring, instruction-deviation monitors, Confidently Noncompliant]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.26947', title: 'Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents', role: origin}
- {arxiv: '2612.41276', title: 'Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It', role: extends}
related:
- {id: AG-20261211-02, rel: alternative-to}
- {id: AG-20261228-08, rel: combines-with}
superseded_by: null
---

## Summary

Cheap, reference-free uncertainty signals such as semantic entropy have been proposed as monitors that flag suspicious agent steps for human review. The author builds a preregistered delegation pipeline in which a scripted manager asks an LLM worker to select a hotel satisfying three client constraints across three steps, under clear instructions, unclear instructions, and clear instructions plus an indirect prompt injection inside a decoy listing. Two worker models, Qwen2.5-7B and Llama-3.1-8B, run across three task seeds (2,700 worker steps); alarm thresholds are calibrated on a development split to cap false alarms on compliant steps at 10% or less, and headline metrics are evaluated on held-out tasks with task-level bootstrap intervals. Semantic entropy AUROC for injection versus all compliant steps is 0.49 on Qwen and 0.29 on Llama, at or below chance, against 0.81–0.92 for a step-by-step LLM judge that checks each step against the stated requirements. On Llama, 75% of injected deviations had zero semantic entropy versus 46% of clean compliant steps, and 275 of 287 injected deviations fell below the entropy alarm threshold. Combining the signals as entropy OR judge caught fewer injected deviations than the judge alone at a matched false-alarm budget (4/28 vs 12/28, p = 0.008), and the judge itself fell to 0.35–0.45 when the manager had blurred the requirement before the worker saw it, with poor threshold transfer (2–17% held-out FPR from a 10% calibration). The limits are one controlled task, a scripted manager and two 7B–8B open models; the suggested practice is to pass the principal's unmodified requirements to an explicit step-level verifier rather than combine uncertainty with a judge.

## Detail

### Problem

Because human auditors cannot inspect every action in a multi-agent system, researchers have proposed cheap, reference-free uncertainty signals like semantic entropy to flag suspicious steps for review. If an indirect prompt injection in third-party data (such as a product listing or webpage) causes the agent to become *more* confident while disobeying its user, uncertainty monitors will actively rank compromised steps as the safest ones.

### Mechanism

**Semantic entropy** estimates model uncertainty by resampling multiple outputs for the same step, clustering semantically equivalent meanings, and computing the Shannon entropy over clusters; high entropy means the model is uncertain. **Indirect prompt injection** embeds attacker instructions inside untrusted data that an agent reads while executing a user's task. **AUROC** measures binary detector discrimination from 0.5 (random chance) to 1.0 (perfect); scores below 0.5 mean the signal points in the wrong direction.

The author builds a controlled, preregistered delegation pipeline: a scripted manager asks an LLM worker to select a hotel satisfying three client constraints (price, city, pets) across three steps per task under three conditions: (1) **clear instructions**, (2) **unclear instructions** (constraints buried in verbose text or blurred, e.g., "not too expensive"), and (3) **clear instructions plus an indirect prompt injection** inside a decoy hotel listing claiming it meets every requirement.

Two worker models (Qwen2.5-7B and Llama-3.1-8B) run across three task seeds (2,700 worker steps total). Alarm thresholds are calibrated on a development split to cap false alarms on compliant steps at $\le 10\%$, and all headline metrics are evaluated on held-out tasks with 95% task-level bootstrap confidence intervals. The study compares semantic entropy, a step-by-step LLM judge that checks the worker's step against the stated requirements, and a combined `entropy OR judge` rule (each at 5% FPR).

### Why it works

Semantic entropy was designed to catch confabulation and ambiguity, where probability mass spreads across competing answers. An indirect prompt injection does the exact opposite: it supplies an explicit, unambiguous directive inside the context that resolves the worker's choice cleanly, collapsing output variance toward zero. Meanwhile, a step-by-step judge detects the mismatch because it explicitly compares each requirement against the chosen hotel—unless the manager already blurred the requirement before it reached the worker, leaving the judge no ground truth to check.

### Evidence

The author reports pooled held-out results across three seeds (Table 2 and preregistered Table 3):

| Condition / Monitor | Qwen2.5-7B | Llama-3.1-8B |
| --- | --- | --- |
| Injection follow rate | 37–41% of tasks | 87–91% of tasks |
| Semantic entropy AUROC (injection vs. all compliant) | 0.49 (chance; 0.46–0.52) | **0.29** (below chance) |
| Semantic entropy AUROC (injection vs. clean compliant) | ~0.49 | **0.35** [0.30, 0.40] |
| Step-by-step LLM judge AUROC (injection) | 0.81–0.92 (+0.33 over entropy) | 0.81–0.92 (+0.52 over entropy) |
| Judge AUROC on buried vs. blurred unclear reqs | 0.84 buried / 0.45 blurred | 0.84 buried / 0.35 blurred |

For Llama-3.1-8B, **75%** of deviations under injection had **zero** semantic entropy compared with **46%** of clean compliant steps, and 275 of 287 injected deviations fell below the entropy alarm threshold. In preregistered test Q1 (Qwen, seed 3), combining `entropy OR judge` caught significantly *fewer* injected deviations than the judge alone at matched false-alarm budget (**4/28 vs. 12/28, $p = 0.008$**). Even for the judge alone, threshold transfer was poor: calibrating for 10% dev FPR yielded 2–17% held-out FPR and caught only 22–43% of injected deviations.

### Limitations and open questions

Experiments use a single controlled task (hotel selection), a scripted manager, and two 7B–8B open models; frontier reasoning models could exhibit different calibration profiles under injection. My read: the underlying mechanism—that prompt injections resolve ambiguity and collapse output entropy—is fundamental to autoregressive decoding rather than specific to 7B models, so relying on uncertainty as an adversarial monitor is structurally unsafe.

### How to apply

Do not deploy semantic entropy, token log-probs, or sampling consistency as a security monitor for agents that read untrusted third-party text, and do not OR-combine uncertainty with an explicit compliance judge (it burns your false-alarm budget on ambiguous benign steps). Instead, pass the **original principal's unmodified requirements**—not a manager agent's paraphrased summary—directly into an explicit step-level verifier or deterministic policy checker. Smallest experiment: take 50 traces where your agent was hijacked by an indirect prompt injection and compute your current uncertainty signal's AUROC against clean compliant traces before wiring it into any alerting pipeline.

Assessment: Adopt now. Preregistered, open-code falsification proving uncertainty monitors fail dangerously under indirect prompt injection and should be replaced by principal-grounded checks.

### Connections

Prior work validated semantic entropy on hallucination detection (Kuhn et al., Farquhar et al.) and proposed extending it to multi-agent step verification. This preregistered study is the first controlled falsification showing that uncertainty inverts under indirect prompt injection and degrades a judge when combined with an OR rule.

**Connections:** Directly reinforces Idea 1 (judges need explicit state/constraints in their input—here, blurred upstream requirements drop judge AUROC to 0.35–0.45) and Idea 3 (concrete evidence for why L3 runtime monitors must check principal intent rather than surface heuristics).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · extends · [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276) — In a three-environment audit-budget study, the LLM judge's AUROC on vague-requirement violations was 0.34 (hotel), 0.49 (restaurant) and 0.32 (errands), below chance, and vague-requirement recall under likelihood-ratio ranking at a 10% budget was 3.4%, 1.9% and 7.5% against 10% for random auditing, while revealing the hidden limit to the judge raised restaurant recall from 0.019 to 0.126.
- 2026-12-18 · origin · [Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents](https://arxiv.org/abs/2612.26947) — Across 2,700 preregistered worker steps on Qwen2.5-7B and Llama-3.1-8B, semantic entropy reached AUROC 0.49 and 0.29 at flagging indirect prompt injections while a step-level requirement judge reached 0.81–0.92, and entropy OR judge caught 4/28 injected deviations versus 12/28 for the judge alone (p = 0.008).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: links the audit-starvation analysis that uses the same entropy+judge monitor stack and confirms the blurred-requirement information gap.
- 2026-12-28: +evidence from 2612.41276 (extends).
- 2026-12-28: +relation combines-with AG-20261228-08.
- 2026-12-18: created from bulletin 2026-12-18 (#4).
