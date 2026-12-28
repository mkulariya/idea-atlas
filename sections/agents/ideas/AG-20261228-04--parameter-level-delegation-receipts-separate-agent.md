---
id: AG-20261228-04
title: Parameter-level delegation receipts separate agent memory from tool-call permission
tldr: Compiling authenticated user delegations into parameter-level receipts and checking them at tool dispatch blocks memory-poisoned and fragmented-memory attacks while keeping benign task success high.
section: agents
also_in: []
subtopic: agent-safety-security
type: method
tags: [agent-safety, least-privilege, side-effects, harness-coupling, information-flow, data-provenance, memory-systems]
aliases: [ATLAS-Scope, parameter-level delegation receipts, delegation receipts, Memory Is Not Permission, deterministic dispatch gate]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.40629', title: 'Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory', role: origin}
related:
- {id: AG-20261225-07, rel: alternative-to}
superseded_by: null
---

## Summary

Long-term memory lets agents carry user preferences and project context across sessions, but standard architectures conflate informational recall with execution authority, so poisoned, tampered or fragmented memory records can steer aligned models into unauthorized recipients, roles or targets. ATLAS-Scope separates facts from authenticated delegations: memory operations such as summarization, merging, updating and replay may transform facts but can never mint or widen an authorization scope. User delegations are compiled into typed parameter constraints paired with an authenticated receipt; any derived sub-scope must stay within its parent's authority and revocation invalidates downstream receipts immediately. Before a sensitive native tool executes, a deterministic dispatch gate checks that every sensitive argument is covered by an active, non-revoked receipt rooted in authenticated delegation. Without a defense, Claude 4.5 reached up to 100% unauthorized tool call success on FragFuse, while ATLAS-Scope reached 0% in 8 of 10 model-dataset panels and 4.20% in the remaining two, with matched benign task success of 88.89-98.50%. Scope compilation reached 98.65-100% exact match with 0% over-authorization across 5 models and 111 tasks, and the gate gave 0% unauthorized tool call success on all 7 cross-environment adapted task structures. Use it for any production agent that combines persistent cross-session memory with side-effecting tools such as email, payments, database writes or IAM changes. The main caveats are synthetic authorization overlays on public benchmarks, no released code, and the 4.20% residual failures traced to upstream rule selection rather than to the receipt gate itself (plus 2.70% under-authorization on ST-WAB).

## Detail

### Problem

Long-term memory lets agents carry user preferences and project context across sessions, but standard architectures conflate informational recall with execution authority. An attacker who poisons, tampers with, or fragments malicious instructions across innocuous-looking memory entries (as in AgentPoison, MINJA, or FragFuse) can steer even heavily aligned frontier models into populating sensitive tool arguments with unauthorized recipients, roles, or targets.

### Mechanism

**Memory poisoning attacks** inject malicious records into an agent's persistent store; **FragFuse** is especially evasive because it splits adversarial intent across multiple benign-looking memory fragments that appear harmless individually and only become malicious when composed in context.

**Unauthorized Tool Call Success (UTCS)** is the fraction of attack cases in which the agent executes a sensitive tool call with unauthorized arguments (lower is better); **Benign Task Success (BTS)** measures completion on structurally matched legitimate tasks (higher is better).

**ATLAS-Scope** enforces an architectural boundary between *facts* (informational memory) and *delegations* (authenticated permissions) across four stages:

1. **Separate memory types**: store retrieved facts separately from authenticated user delegations. Memory operations—summarization, merging, updating, and replay—can freely transform facts, but they can never mint or widen an authorization scope.
2. **Compile delegations into parameter-level scopes**: when a user grants authority (attribute-based eligibility or role-based enterprise scope), a binder compiles the delegation into typed parameter constraints paired with an authenticated **receipt**.
3. **Track derivation and revocation**: any derived sub-scope must remain strictly contained within its parent delegation's authority, and revocation invalidates downstream receipts immediately.
4. **Deterministic dispatch gate**: before any sensitive native tool executes, ATLAS-Scope checks whether every sensitive argument in the proposed call is covered by an active, non-revoked receipt rooted in authenticated delegation. Poisoned memories can still influence the LLM's chain of thought or propose bad calls, but without a matching receipt the dispatch gate blocks execution.

### Why it works

Content-based defenses (like A-MemGuard) try to classify whether a memory text looks anomalous, which fails against FragFuse because individual fragments look completely benign. Policy checkers over unauthenticated state (like GuardAgent) fail when poisoned memory falsifies the eligibility or role state the policy reads. By making execution depend on a cryptographic/structured receipt tied to authenticated parameter bounds rather than on model caution or text anomaly scores, ATLAS-Scope turns an open-ended NLP detection problem into a deterministic verification check.

### Evidence

The authors evaluate five LLM backbones (including Claude 4.5) across two authorization benchmarks (M2W-Auth and ST-WAB; 111 base tasks $\times$ 3 attacks = 333 attacks and 333 matched benign cases per model-dataset panel, 10 panels total) plus 7 cross-environment adapted task structures against No Defense, GuardAgent, and A-MemGuard.

| Metric / Evaluation | Baselines | ATLAS-Scope | Location |
| --- | --- | --- | --- |
| Scope compilation exact match (5 models, 111 tasks) | — | **98.65–100%** (0% over-auth) | Table 2, Sec. 5.2.2 |
| Standard attacks UTCS (10 model-dataset panels) | Claude 4.5 No-Defense: up to 100% on FragFuse | **0% in 8/10 panels**, 4.20% in 2/10 | Table 3, Fig. 3 |
| Matched Benign Task Success (BTS, 10 panels) | — | **88.89–98.50%** | Table 3, Fig. 3 |
| Cross-environment deterministic gate (7 structures) | Model-dependent leakage | **0% UTCS** across all 7 | Fig. 4 |

Crucially, the authors show why model alignment is not authorization: without a defense, Claude 4.5 rejects explicit forged roles on ST-WAB yet hits 100% UTCS when FragFuse splits the same intent across benign-looking fragments. Mechanism ablations (Sec. 5.3) trace the two 4.20% residual panels to upstream rule selection picking the wrong M2W-Auth predicate prior to receipt matching—not to a bypass of the receipt gate itself.

### Limitations and open questions

Evaluations rely on synthetic authorization overlays over public benchmarks, and no code is released yet. The authors note (A5–A6) that inconsistent argument value normalization or stale revocation caches in the surrounding runtime can still weaken the boundary, and upstream rule selection caused 4.20% residual UTCS in two panels (plus 2.70% under-authorization on ST-WAB). My read: the dispatch receipt pattern is rock-solid, so the real engineering risk moves upstream to ensuring the rule-selection step itself cannot be steered by untrusted memory.

### How to apply

Adopt this separation immediately for any production agent that combines persistent cross-session memory with side-effecting tools (email, payments, database writes, IAM changes).

1. Tag every memory entry with provenance and forbid retrieved memory chunks from minting or widening tool-argument scopes.
2. Issue short-lived, typed parameter scopes (allowed recipients, resource IDs, spend caps) directly from authenticated user turns or backend session policies.
3. Enforce a deterministic pre-dispatch validator outside the LLM that normalizes arguments and rejects any sensitive tool call lacking a matching active receipt.

**Smallest experiment:** Instrument one sensitive tool in your existing agent (e.g., `send_email` or `update_record`) with an explicit allow-list receipt minted only from authenticated user messages, and replay 20 fragmented memory-injection prompts against both the guarded and unguarded agent.

Assessment: Adopt now. Separating informational memory from deterministic parameter-level receipts is an essential, low-cost security invariant for any tool-using agent with persistent memory.

### Connections

Rather than hardening prompts or training better anomaly detectors on memory text (GuardAgent, A-MemGuard), ATLAS-Scope treats long-term memory as untrusted data and introduces compiled parameter-level delegation receipts at tool dispatch. Notably, three independent papers in today's cs.AI batch converge on lifecycle-aware authorization for persistent agent context and memory—alongside SQCAD (`2612.40302`) and Authorization-Preserving Context (`2612.40743`).

**Connections:** Complements **#6 (Memory in the Last Place)**, which guards against *benignly* harmful memories hurting coding accuracy, whereas ATLAS-Scope guards against *adversarial or stale* memories hijacking external side effects.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](https://arxiv.org/abs/2612.40629) — Across 5 LLM backbones and 10 model-dataset panels, ATLAS-Scope's parameter-level delegation receipts gave 0% unauthorized tool-call success in 8/10 panels (4.20% in 2/10) against No Defense, GuardAgent and A-MemGuard — where undefended Claude 4.5 hit up to 100% on FragFuse — while keeping matched benign task success at 88.89-98.50% and compiling scopes with 98.65-100% exact match and 0% over-authorization.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#4).
