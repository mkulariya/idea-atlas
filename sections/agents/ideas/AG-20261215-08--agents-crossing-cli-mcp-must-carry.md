---
id: AG-20261215-08
title: Agents crossing CLI and MCP must carry spent quota and data labels, not histories
tldr: When agents alternate local CLI and remote MCP tools, carry spent quota and data labels across hops, enforce only each call's ceiling, and reserve quota in a shared ledger.
section: agents
also_in: []
subtopic: agent-safety-security
type: method
tags: [agent-safety, information-flow, least-privilege, idempotency, side-effects, long-horizon-agents]
aliases: [delegation state, minimum handoff state, grant ceiling labels, per-hop view]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 4, surprise: 4}
power: 73
evidence: C
first_seen: '2026-12-15'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.18401', title: 'How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?', role: origin}
related: []
superseded_by: null
---

## Summary

An agent can satisfy every per-call access check — the operating system's check on local commands and an MCP server's token check — and still exceed the user's grant, because neither side knows a send was already spent. The authors model the grant as a ceiling of remaining effects, carried as persistent branch state (grant, ceiling, labels, history state, version) that each executor sees only through the intersection with its own capabilities for the call it handles. On return the parent resumes its own ceiling while carrying forward new confidentiality/integrity labels and spent quota, so a local note update still works while the send allowance stays at zero. Histories must be told apart only when they allow different continuations: in a four-recipient independent-quota example the minimum handoff state is 5, 41 and 626 states for zero, one and four steps after return. Predicted partitions were confirmed in 728 uniform-quota and 7,680 restricted-return configurations, and replaying verified changes from a checkpoint matched full-history decisions in all 21,758 continuations. In SQLite fixtures a shared ledger with distinct keys produced 60 effects in 60 trials, while independent ledgers produced 280 and exceeded the grant in every trial; reserving a unit before the receiver publishes, with an idempotency key durably bound at the receiver, left exactly one effect per task in all 20 stopped-worker trials. Replaying 97 AgentDojo tasks, permanently retaining each executor's restrictions blocked both schedules on 28 tasks, while limiting restrictions to each call preserved them on all 28. Use it when one task spans local and remote executors and the grant carries quotas or sensitivity rules; the limits are synthetic fixtures with no live-agent comparison and a narrow independent-quota policy class.

## Detail

### Problem

An agent can pass every individual access check and still break the user's grant. The operating system checks file access for local commands; a remote MCP server checks an OAuth-style access token. Neither knows the user said "send the public agenda to the project team once." A second send with the same payload and recipient but a new operation key succeeds at both layers, and a naive fix (keep only the mail service's restrictions after control returns) then blocks the legitimate local note update.

As agents combine local files with email, calendars and cloud storage in one task, the question becomes what the least information is that has to cross each boundary so both sides enforce the grant.

### Mechanism

**CLI vs MCP.** A command-line interface lets the agent edit local files, run shell commands and use Git. The Model Context Protocol (MCP) connects the agent to remote tools such as email and calendars. They use different authority checks.

**Grant and ceiling.** The user's instruction defines the effects the agent may produce (with quotas, such as one send per recipient). The *ceiling* $C$ is the set of effects still available under the inherited grant.

**Confidentiality and integrity labels.** A confidentiality label says how narrow the audience for a value is; an integrity label says how trusted its source is. Combining values takes the *join* of confidentiality (more restrictive) and the *meet* of integrity (less trusted).

**State complexity.** The minimum number of distinct states a handoff must tell apart so later decisions stay correct.

**Persistent branch state.** $(U,C,L,q,v)$: user grant $U$, ceiling $C$, labels $L$ for data and control influence, history state $q$ summarizing the shared task history, and version $v$ binding the decision to the task and commit state. Each executor $d$ can perform and mediate only a set $D_d$ of effects.

**Per-hop view.** For one visit, the executor uses the intersection of the ceiling and its own capabilities, $\mathsf{view}_d(C)$, without changing the inherited ceiling. A child given a smaller ceiling keeps it on later hops. On return the parent resumes its *own* ceiling and carries forward new labels and the current history, so the local note update works but the send allowance stays at zero.

**Labels and control.** Outputs inherit the join of input confidentiality and the meet of input integrity when internal dependencies are opaque. Using a partner's reply text in a fixed slot treats it as inert data; using its suggested slot lets the partner choose the write target. An effect is allowed only if it is in the executor's view, the history transition is defined, and the labels satisfy the recipient's clearance and the required integrity.

**Reservation.** A shared authority reserves a right *before* the receiver publishes the effect, so concurrent workers do not overspend.

**Minimum handoff state.** For a route contract (local operations $D$, operations available after return $A$, steps allowed after return $H$), histories in one class give the same answers to every allowed proposal sequence. In a four-recipient independent-quota example the minimum is 5 states with no steps after return, 41 with one step and 626 with four.

### Why it works

Two histories can share a decision state exactly when they allow the same continuations, the standard finite-state equivalence the authors use. A balance of one delivery and a balance of two are indistinguishable to a tool that cannot send; they differ only if the caller can propose a second send after return. So *what happens after return* determines what must be remembered, and permanently restoring the caller's or the service's whole state is both too much (it blocks legitimate work) and not enough (it can lose spent quota).

### Evidence

**Checks of the theory (authors report).** Predicted state partitions are confirmed in 728 uniform-quota and 7,680 restricted-return configurations. Replaying verified changes from a checkpoint matched full-history decisions in all 21,758 tested continuations.

**Concurrency and crashes.** Two SQLite databases (ledger and application records), one unit per task, 2, 4 or 8 workers, 20 trials per combination. With distinct keys a shared ledger produced 60 effects in 60 trials; independent ledgers produced 280 and exceeded the grant in every trial. With the same key both produced 60 effects, because the receiver removed duplicate writes, which would have hidden the quota error. Crash recovery with the original key left exactly one effect per task in all twenty stopped-worker trials, given a receiver that durably binds the key to its effect.

**Information leakage.** In seven finite programs, filtering only the chosen branch let an untrusted input decide whether a delivery occurred.

**Replay of published agent tasks.** 97 AgentDojo tasks, two models' recorded tool calls, one fixed tool placement: permanently retaining each executor's restrictions blocks both schedules on 28 tasks; limiting restrictions to each call preserves both schedules on all 28.

### Limitations and open questions

The authors state: the process fixtures define operations, bindings, recipients and labels, so arbitrary native programs are not covered; a deployment must mediate every relevant write; malicious services, timing channels, mediator compromise and HTTP credential negotiation are out of scope; the count assumes independent recipient quotas and two irreversible observations (a release exception, changing groups or revocation merge or split histories differently); the AgentDojo replay uses assigned placements and recorded orders, and the model never sees refusals, so whether a live agent could choose another authorized route and finish the task is open.

My read: this is a single-author-group paper with synthetic fixtures and no live agent comparison, so it is closer to a specification and proof of concept than a deployable result. The 28-task finding is a replay, not an agent success rate.

### How to apply

**When:** one task spans a local executor and remote tools, and the grant has quotas (one send per recipient) or data-sensitivity rules.

**Steps:**
1. Write the grant as effects with quotas, not as tool permissions.
2. At each hop, compute the executor's view as the intersection of the inherited ceiling and its own capabilities, and enforce only that for the call.
3. Carry back new labels and spent quota; do not carry back the callee's restrictions as permanent state.
4. Reserve a quota unit in a *shared* ledger before the receiver publishes, with an idempotency key bound to the effect at the receiver.

**Smallest experiment:** take two of your tool pairs where one hop is local and one remote, give a one-send grant, and fuzz concurrent workers with distinct operation keys; compare shared and per-service ledgers (the paper's test used 20 trials per worker count). Cost: a few hours.

Assessment: Watch. The specification is clear and the proofs and fixtures agree, but it lacks live-agent evidence and rests on a narrow policy class.

### Connections

Prior work tracks data and control dependencies (information-flow control for agents such as capability and variable-store designs), binds an operation to its authorized effect across interfaces, and ties capabilities to the task and source. The authors ask a narrower question: given a grant and the possible future actions, what is the minimum information that must cross a boundary, and they answer it exactly for independent recipient quotas, with a construction for other finite policies.

Connections: an enforcement layer for the situations in idea 3 (what an agent may do once it escalates) and a safety counterpart to idea 4's speculative sessions, where a session also has to track which effects may be released. It contrasts with idea 1 on a different failure: there the model misreads success; here the system misreads authority.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?](https://arxiv.org/abs/2612.18401) — Replay of 97 AgentDojo tasks: permanently retaining each executor's restrictions blocked both schedules on 28 tasks while per-call restriction preserved both; shared-ledger reservation with receiver-bound idempotency keys gave 60 effects in 60 trials versus 280 with independent ledgers, and one effect per task in all 20 crash-recovery trials.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: created from bulletin 2026-12-15 (#8).
