---
id: AG-20261228-06
title: Invoking coding-agent memory only after solo retries fail bounds worst-case harm
tldr: Run coding-agent memory only after all memory-free attempts fail tests, in a clean context, with a prepaid loss account that caps worst-case net loss and preserves solo wins.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, coding-agents, verifier, repair-loops, budget-forcing, agent-evaluation]
aliases: [last-place memory rule, last-place memory, prepaid loss account, bounded net loss memory gating]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.41406', title: 'Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss', role: origin}
related:
- {id: AG-20261217-08, rel: alternative-to}
- {id: AG-20261231-03, rel: alternative-to}
superseded_by: null
---

## Summary

Coding agents routinely retrieve records of past issues and patches into their initial prompt, and a stale or subtly wrong record can derail a task the agent would have solved on its own; existing memory policies offer expected-value improvements but no per-run guarantee against unbounded regressions. The last-place memory rule runs the normal solo attempt budget with no retrieved records, and only if all solo attempts fail the fixed verifier tests does it retrieve a single stored record into a clean context for one final attempt, accepted only if it passes those tests. A prepaid loss account shared across issues reserves the attempt cost plus the worst-case harm M ≥ L of a test-passing bad patch until hidden tests or human review settle the true outcome, and skips memory entirely when the available budget cannot cover the reserve. Under correct eventual settlement, bounded cost/harm and independent issues, the paper proves that an accepted solo solution is never overwritten, that cumulative net loss never exceeds B on any sample path, and that the bound needs no distributional assumption on retrieval accuracy. On 274 faulty MBPP+ functions with Qwen3.5-4B, the last-place rule gains +0.461 net solved per failed task over another memory-free retry (95% CI 0.346–0.576), while fault-description-only records with Qwen2.5-1.5B show no significant gain. In a worst-case replay of 400 streams containing test-passing incorrect patches, unbudgeted max net loss reached 30.8 functions versus 4.0 with B=5. Use it in coding agents that already run fixed test suites and retrieve issue/PR records, accepting extra latency on tasks that fail solo first. The limits are small models and function-level benchmarks rather than multi-file repository benchmarks, plus the requirement of a fixed trustworthy test suite and accurate eventual settlement.

## Detail

### Problem

Coding agents routinely retrieve records of past issues and patches into their initial prompt to speed up bug fixing. When retrieval returns an irrelevant, stale, or subtly wrong record, it can derail the agent on a task it would have solved cleanly on its own. Existing memory-augmented agent policies offer only expected-value or high-probability improvements—never a per-run guarantee that bad memories cannot cause unbounded regressions.

### Mechanism

**Test-based verification** evaluates a candidate patch against a fixed suite of pre-existing tests (plus a user-supplied reproduction test if available), strictly excluding tests written by the agent itself. Even fixed suites are imperfect: they have a **false rejection rate $\varphi$** (rejecting a genuinely correct patch) and a **false acceptance rate $\psi$** (passing an incorrect patch).

**Net reward** counts $+1$ for a truly correct returned patch, $0$ for an incorrect patch flagged as failed, and $-L$ (user-chosen penalty $L \ge 0$) for an incorrect patch that slips past tests, minus the compute cost of attempts.

The **last-place memory rule with a prepaid loss account** enforces two deterministic guards around retrieval:

1. **Memory-free first**: run the agent's normal solo attempt budget without any retrieved records. Let $S_i \in \{0,1\}$ indicate whether the memory-free solution passes the fixed verifier tests.
2. **Fallback-only clean-context retry**: only if $S_i = 0$ (all memory-free attempts fail tests) AND the prepaid loss account can cover the attempt, retrieve a single stored record $s_i$ into a **clean context** for one last attempt. Let $Q_i \in \{0,1\}$ indicate whether this last attempt passes the tests. The final returned solution reward $x_i$ combines solo reward $o_i$ and last-attempt reward $y_i$ as:
$$x_i = h_i\, y_i + (1 - h_i)\, o_i, \qquad h_i = \mathbf{1}\{S_i = 0\}\,\mathbf{1}\{s_i \neq \varnothing\}\, Q_i.$$
Here $h_i = 1$ only when the solo solution failed, a record was admitted, and the last attempt passed verification.
3. **Prepaid loss account**: maintain a shared budget $B$ across issues. Before admitting a memory-assisted last attempt, reserve its attempt cost plus the worst-case harm $M \ge L$ of an accepted bad patch until hidden tests or human review settles the true outcome. Once settled, the account credits or debits the realized net outcome. If the available budget cannot cover the worst-case reserve, set $s_i = \varnothing$ and skip memory.

Under correct eventual settlement, bounded cost/harm, and independent issues, the paper proves three deterministic properties for *any* record quality: (i) an accepted solo solution is never overwritten, (ii) cumulative net loss never exceeds $B$ on any sample path, and (iii) the bound requires no distributional assumptions on retrieval accuracy.

### Why it works

Placing memory strictly *after* solo test verification eliminates the entire failure mode where misleading retrieved context breaks tasks the base model already knows how to solve. Using a clean context prevents failed solo reasoning traces from contaminating the retrieved repair, while the prepaid loss account acts as a deterministic circuit breaker against the one remaining risk: bad retrieved patches that fool weak unit tests ($\psi > 0$).

### Evidence

The author evaluates the rule offline on outputs of Qwen3.5-4B and Qwen2.5-1.5B across 274 faulty MBPP+ functions and 108 HumanEvalFix functions, plus 400 replayed streams of 16 HumanEvalFix functions with test-passing incorrect patches.

| Test / Regime | Baseline / Unbudgeted | Last-Place Rule + Account | Location |
| --- | --- | --- | --- |
| Gain test: MBPP+ (Qwen3.5-4B, repair records) | Another memory-free retry | **+0.461 net solved** per failed task (95% CI 0.346–0.576) | Abstract, Sec. 3.3 |
| Fault-description-only records (Qwen2.5-1.5B) | Another retry | No significant gain | Abstract, Sec. 3.3 |
| Harm test: incorrect patches (mostly caught by tests) | Stopping / another retry | Loss **<0.05** vs stop; **0.082** vs retry | Abstract, Sec. 3.5 |
| Worst-case replay (400 streams, test-passing bad patches) | Unbudgeted max net loss: 30.8 | Budget $B=5$: max net loss **4.0 functions** | Abstract, Sec. 3.5 |

The author also notes that on repository-level public data (Sec. 3.6, 4), methods that gained did not rely on copying an entire repair verbatim from a single record, underscoring that record granularity matters for upside even while the last-place rule protects downside.

### Limitations and open questions

Experiments use small models (1.5B and 4B) and function-level benchmarks (MBPP+, HumanEvalFix) rather than full multi-file repository benchmarks like SWE-bench. The guarantee requires a fixed, trustworthy pre-existing test suite and eventual accurate human or hidden-test settlement to replenish the account. My read: in production CI/CD where tests already exist and human code review settles PRs, the prepaid account maps cleanly onto real workflows, though teams should expect extra latency on tasks that fail solo first.

### How to apply

Drop this pattern into any coding agent that already runs unit tests and retrieves past issue/PR records.

1. Remove retrieved memory from the initial prompt; run your normal solo pass(es) and fixed test suite first.
2. Only when all solo attempts fail tests, open a fresh context with the top-1 retrieved record (preferring concrete repair patterns over vague fault descriptions) and accept the patch only if it passes the fixed tests.
3. Add a simple loss-account counter with budget $B$ (e.g., $B = 5$) that pauses memory-assisted retries whenever unreviewed test-passing fallback patches exceed $B$, releasing budget as PRs pass review or hidden CI.

**Smallest experiment:** Replay 100 failed coding-agent runs from your logs comparing upfront memory retrieval versus solo-first + clean-context last-place memory, tracking both solo tasks broken and failed tasks recovered (code at `github.com/PhiniteLab/codex-issue-memory`).

Assessment: Adopt now. Trivial to implement, backed by deterministic worst-case guarantees and open code, and immediately eliminates memory-induced regressions in test-verified coding agents.

### Connections

Prior coding-agent memory systems (RAG over past PRs, episodic skill libraries, learned memory policies) inject memory upfront and rely on average-case improvements. This work contributes a dead-simple execution order—memory strictly in the last place—plus a prepaid loss-accounting mechanism that converts an unguarded heuristic into a deterministic worst-case bound.

**Connections:** Pairs with **#4 (ATLAS-Scope)** on the security side (ATLAS blocks unauthorized tool arguments from memory; Last-Place Memory blocks accuracy regressions from unhelpful memory) and with **#9 (RSI-Galaxy)**, whose Memory module could adopt last-place gating whenever executable tests exist.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406) — Solo-first, clean-context fallback memory with a prepaid loss account gains +0.461 net solved per failed MBPP+ task (95% CI 0.346–0.576) over another memory-free retry, caps worst-case replay loss at 4.0 vs 30.8 unbudgeted with B=5, and proves deterministic bounds on solo wins and cumulative net loss for any record quality.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to AG-20261231-03.
- 2026-12-28: created from bulletin 2026-12-28 (#6).
