---
id: AG-20261225-06
title: Execute agent experience as symbolic programs so past failures bind pre-action
tldr: Compiling past agent experience into executable symbolic constraint-and-value programs that filter candidate actions cuts prior-conflict repeated errors from 30.6% to 1.2% and lifts WebArena success to 68.7%.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, web-agents, test-time-action-selection, reward-shaping, exploration-exploitation]
aliases: [MemAP, Memory as Program]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-25'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.38570', title: 'Memory as Program: Should Agents Run Their Experience Instead of Rereading It?', role: origin}
related:
- {id: AG-20261217-08, rel: alternative-to}
- {id: AG-20261225-12, rel: alternative-to}
- {id: AG-20270101-08, rel: alternative-to}
superseded_by: null
---

## Summary

Most LLM agent memory systems retrieve past trajectories or tips and paste them into the prompt, which leaves memory advisory: when the model's pretrained prior disagrees with a recorded past failure, the agent often ignores its own notes and repeats the mistake, and text retrieval degrades while crowding the context as the bank grows. MemAP stores interaction traces as structured records pairing decision context and action with return and metadata, then executes them through a fixed-structure symbolic program of four modules: structural retrieval, hard action-admissibility constraints, return-grounded value scoring, and a novelty fallback that hands control back to the base LLM on unseen states. Interaction feedback updates only the program state (transferability weights, valuations, active constraints) while program definitions stay fixed, so control logic remains auditable. Because constraints and values act on the candidate action set rather than on the prompt, a recorded failure blocks or down-weights the bad action even when the base policy prefers it. On WebArena with GPT-4o, MemAP reaches 61.9% against 27.7–36.7% for text-memory baselines, and 68.7% with GPT-5; on WebArena-Lite, removing scoring, constraint, evolution or retrieval costs 17.0–26.1 pp from the 57.9% full system, and presenting the same experience as text scores 22.7%. Across 62 GitLab decision points with recorded failures, repeated-error rate falls from 26.8% without memory and 10.6% with A-MEM to 0.3%, and on the 17 prior-conflict points from 30.6% to 1.2%. Use it for structured-action agents where state and actions can be symbolized; the main caveat is that free-form coding or open-ended tool arguments need domain-specific state schemas.

## Detail

### Problem

Most LLM agent memory systems retrieve past trajectories or tips and paste them into the prompt. That leaves memory purely advisory: when the model's strong pretrained prior disagrees with a recorded past failure, the agent frequently ignores its own notes and repeats the exact same mistake. As memory banks grow, text-based retrieval also degrades and crowds the context window.

### Mechanism

**Advisory (in-context) memory** supplies retrieved experience as prompt text for the LLM to interpret softly. **Action admissibility** is a hard filter that removes actions known to fail or violate constraints in the current state before the agent selects its next move.

MemAP stores interaction traces as structured records $m_i = \langle s_i, q_i, a_i, r_i, \ell_i \rangle$ pairing decision context $(s_i, q_i)$ and action $a_i$ with return $r_i$ and metadata $\ell_i$, exposed via a programmable symbolic interface.

1. **Executable control policy:** Instead of stuffing text into the prompt, MemAP runs a fixed-structure symbolic program $\mathcal{F}_{\Phi_t}$ composed of four linked modules: a **retrieval program** $\mathcal{F}_R$ that matches structurally transferable precedents, a **constraint program** that enforces hard admissibility over candidate actions, a **value program** that scores candidates from empirical returns, and a **novelty module** that guides exploration when return support is sparse.
2. **Program-state evolution:** Interaction feedback updates the program state $\Phi_t$—revising transferability weights, return-grounded valuations, and active constraints—while keeping program definitions fixed so control logic stays auditable and composable.
3. **Binding decision control:** Because constraints and values act directly on the candidate action set, a recorded failure blocks or down-weights the bad action even when the base LLM prefers it.

### Why it works

An LLM rereading text memory must weigh a few retrieved tokens against billions of pretrained weights; under prior conflict, pretrained habits win. Turning memory into executable code separates *storage and retrieval* from *control enforcement*: structural matching preserves precision as the memory bank scales, and programmatic constraint/value checks make past failures binding rather than optional suggestions.

### Evidence

The authors evaluate MemAP on WebArena (full and Lite) with GPT-4o and GPT-5 backbones, plus held-out real-world websites:

| Variant / Baseline (WebArena & WebArena-Lite) | Success Rate | Key Comparison |
| --- | --- | --- |
| WebArena (GPT-4o): Text-memory baselines (A-MEM, AWM, CER, ASI, SkillWeaver) | 27.7%–36.7% | Advisory prompt memory |
| WebArena (GPT-4o): NesyProAct / MemAP | 58.2% / **61.9%** | MemAP +11.7 pp Admin, +10.4 pp Cross-site |
| WebArena (GPT-5): MemAP | **68.7%** | Exceeds GPT-5 multi-agent WALT even with GPT-4o |
| WebArena-Lite Ablation: MemAP (Full) | **57.9%** | Baseline for Table 3 ablations |
| w/o Scoring / w/o Constraint / w/o Evolution / w/o Retrieval | 40.9% / 34.5% / 33.5% / 31.8% | Drops of 17.0 to 26.1 pp |
| Memory as Context (same experience as text) | 22.7% | **$-35.2$ pp** vs executing it |

Across 62 WebArena GitLab decision points with recorded failures, repeated-error rate drops from 26.8% (no memory) and 10.6% (A-MEM) to **0.3%** for MemAP. On the 17 prior-conflict points where the memory-free agent persistently prefers the failed action, A-MEM still repeats it **30.6%** of the time versus **1.2%** for MemAP. At the largest tested memory scale, MemAP retains twice A-MEM's Hit@5.

### Limitations and open questions

The authors evaluate primarily on web navigation domains where candidate actions and state features can be represented symbolically; extending the programmable interface to free-form coding or open-ended tool arguments requires domain-specific state schemas. My read: the 35.2 pp gap between executing memory and pasting the same memory into context (Table 3) is one of the strongest empirical arguments yet that production agents should move failure memories into deterministic pre-action filters rather than system-prompt tips.

### How to apply

1. **Move known-failure memories out of the prompt and into a pre-action gate:** Store structured (state_signature, action, outcome) records and filter or penalize inadmissible actions programmatically before the LLM commits.
2. **Keep program structure fixed and update only state parameters:** Updating weights, applicability scopes, and constraint flags from feedback is far safer and more auditable than letting the LLM rewrite its own control code.
3. **Use novelty fallback on unseen states:** Fall back smoothly to base LLM exploration whenever no structurally transferable precedent exists.

Assessment: Try in an experiment. The +35.2 pp ablation over in-context memory and 30.6% to 1.2% drop in prior-conflict errors make programmatic failure constraints well worth prototyping for any structured-action agent.

### Connections

Prior work mostly improved how text memories are summarized or retrieved. MemAP directly tests executing experience versus rereading the exact same experience in context (+35.2 pp on WebArena-Lite) and isolates prior-conflict obedience (30.6% vs 1.2% repeated errors) as the key mechanism. Connections: Idea 7 (SMASH) similarly replaces advisory prompt warnings with deterministic tool-boundary write guards; Idea 4 (PAWL) ensures that only genuinely helpful experience survives in long-lived agent libraries.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://arxiv.org/abs/2612.38570) — MemAP compiles agent experience into executable symbolic constraint-and-value programs, reaching 61.9% (GPT-4o) and 68.7% (GPT-5) on WebArena, cutting prior-conflict repeated errors from 30.6% to 1.2%, and beating the same memory shown as text by 35.2 pp.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation alternative-to AG-20270101-08.
- 2026-12-25: +relation alternative-to AG-20261225-12.
- 2026-12-25: created from bulletin 2026-12-25 (#6).
