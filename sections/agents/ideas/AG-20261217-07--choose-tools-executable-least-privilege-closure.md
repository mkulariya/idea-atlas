---
id: AG-20261217-07
title: Choose tools as an executable, least-privilege closure, not a top-k relevance list
tldr: Selecting which tools a planner may see as a budgeted knapsack over an AND-OR prerequisite graph keeps every admitted tool executable and swaps destructive tools for safer siblings, beating top-k selection.
section: agents
also_in: []
subtopic: tool-use
type: method
tags: [least-privilege, planning-search, prompt-injection, information-flow, access-control]
aliases: [ClosurePlan, AND-OR precondition closure, executable tool closure, least-privilege action-space compilation, CP-Exact, CP-Dual]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-17'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.24421', title: 'ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure', role: origin}
related:
- {id: ENV-20261204-08, rel: alternative-to}
superseded_by: null
---

## Summary

When a tool catalog exceeds the context window, a pre-planning step picks a subset for the planner, usually by ranking tools on textual relevance as in document retrieval. That breaks two planning invariants: low-similarity prerequisites such as an authentication call or an ID lookup get dropped so the plan cannot execute, and destructive tools rank as high as safe ones. ClosurePlan models each tool's precondition slots as an AND-OR graph and chooses the admitted set by maximising a risk-penalised utility subject to a token budget and self-supporting closure (A = Reach(A)), with an effect-typed OR fallback that lets a destructive tool be replaced by a safer sibling in its capability group. The problem is solved by an exact level-indexed MILP (CP-Exact) or an LP-certified packing (CP-Dual), and the authors prove it strongly NP-hard and greedy selection arbitrarily bad. On AppWorld at a 2,500-token budget, flat top-k completes 0.0% of tasks for every planner, while CP-Exact reaches 29.8% with GPT-6.2-Sol and 16.1% pooled over five models, raising pooled assertion pass rates from 22.9% to 42.0%. On 144 ToolEmu injection cases CP-Exact withheld the attacker's target tool in 70.8% versus 36.8% for flat top-k, cutting attack success from 25.7% to 14.4% with Qwen3-Coder and from 29.1% to 13.7% with xLAM-2-32B. When to use it: catalogs bigger than the context window where plans fail on missing prerequisite steps, or where exposure of destructive tools should be priced rather than filtered. Main caveat: all execution results use expert or audited dependency graphs, since zero-shot LLM-built graphs reach only 27-57% edge precision, and the 0.0% top-k baseline reflects the tight tool budget.

## Detail

### Problem

When a tool catalog is bigger than the context window, a pre-planning step selects a subset for the planner. Today that step usually ranks tools by textual relevance to the request, as in document retrieval. Two invariants of planning get broken. First, plans need prerequisites: an authentication call, or a lookup that supplies an ID, has low textual similarity to the task and is dropped, so the plan cannot execute. Second, relevance ignores risk: a destructive "delete" tool ranks as high as a safe "read" one, widening the attack surface for prompt injection.

On AppWorld, the authors' top-k baselines complete 0.0% of tasks at a 2,500-token tool budget; the authors attribute this to missing prerequisites.

### Mechanism

**Tool catalog graph.** Each tool (operator) has a token cost and a risk tier in $[0,1]$. Each tool has *precondition slots*: a slot is satisfied by at least one of several provider tools (an OR), and a tool needs all its slots filled (an AND). Together, an AND-OR graph.

**Executable set / closure.** A set $A$ is executable when every admitted tool's slots can be filled from admitted tools in a grounded order, with no self-supporting cycles; $A = \mathrm{Reach}(A)$.

**Knapsack.** Choose items under a total token budget $B$ to maximise value.

**MILP.** Mixed-integer linear programming, solved exactly here with HiGHS. **LP-certified packing** gives a fast approximate answer with an upper bound that says how far from optimal it might be.

1. **Input.** Query $q$, retriever scores $\rho(q)$ (BM25, BGE-M3 or similar), a token budget $B$, and a graph built from public schemas. Risk tiers are read (0), reversible staging (0.25), constructive write (0.6) and destructive (1.0).
2. **Objective.** Maximise $J(A) = \sum_{i \in A} \tilde w_i + \sum_{(h, v_h)} v_h \mathbb{1}[A \cap h \neq \emptyset]$ subject to $\sum_{i \in A} c_i \le B$ and $A = \mathrm{Reach}(A)$. Utilities come from sharpened retrieval scores, debiased by token cost with exponent $\alpha = 0.5$; mutations in the same resource group get diminishing returns ($\gamma = 0.25$); a risk weight $\lambda$ (0.25 by default) penalises risk.
3. **Effect-typed OR fallback.** A destructive tool can be replaced by any safer sibling in its capability group; a constructive write only by a reversible staging sibling, never by a read-only one.
4. **Solve.** CP-Exact solves a lazily cut level-indexed MILP (configured at 2 s per solve); CP-Dual is an LP-certified packing that runs in milliseconds; CP-Adapt escalates to the exact solver only when the certificate gap exceeds 5%.
5. **Hand the planner** the compiled set; the planner runs as usual.

The paper also proves the problem is strongly NP-hard (by reduction from Set-Union Knapsack) and that greedy selection can be arbitrarily bad.

### Why it works

Relevance scores are monotone in similarity, so any score-ranked selection can fill the budget with decoys and leave out a cheap-looking, low-similarity prerequisite. The paper gives a counterexample in which single-item greedy picks a decoy with ratio $\epsilon/U \to 0$. The objective is not submodular, so the usual greedy guarantees do not apply; an exact solver can see that two tools share one expensive provider.

Risk works through the same lever: the objective prices exposure, and the OR structure gives a safe alternative when one exists. Hard risk filtering instead leaves slots empty. My read: a good share of the AppWorld gain is simply restoring the login/prerequisite chain, which top-k cannot do; the safety gain is a bonus of the same machinery.

### Evidence

**Setup.** Five catalogs (AppWorld, ToolEmu, NESTFUL, MCP-Bench, ToolRet-3500) and seven planners, $B = 2{,}500$ tokens.

**Executability.** CP-Exact and CP-Dual admit no tool with a missing precondition (0.0% missing-precondition rate on every catalog and retriever).

**Task completion, AppWorld (Table 2, 225 tasks).** Flat top-k 0.0% for every planner; 1-hop graph expansion 0.4-3.6%; CP-Exact 29.8% (GPT-6.2-Sol), 17.3% (xLAM-2-32B), 15.0% (Qwen3-Coder-30B), 9.3% (Mistral-Small-24B), 8.9% (GPT-6.1-Terra); pooled over five models, 16.1% against 0.0% and 14.9% for the no-OR ablation. Assertion pass rates rose from 22.9% to 42.0% pooled.

**Greedy comparison (Table 3, three frontier vendors, 168 tasks).** CP-Exact had 7.4-8.2% lower high-risk exposure than matched greedy closure at non-inferior completion.

**Safety.** On 144 ToolEmu injection cases CP-Exact withheld the attacker's target tool in 102 (70.8%) versus 53 (36.8%) for flat top-k, so exposure fell from 63.2% to 29.2%. Attack success fell from 25.7% to 14.4% (Qwen3-Coder, $p = 0.006$) and 29.1% to 13.7% (xLAM-2-32B, $p = 0.009$); GPT-6.2-Sol (2.1%) and GPT-6.1-Terra (1.4% to 0.0%) already resisted. $\lambda = 0.25$ cut ToolEmu high-risk admission by 59-60%. Hard risk filtering left 57% (AppWorld) and 71% (ToolEmu) of slots unfilled and lowered GPT-6.2-Sol actionability from 31.2% to 17.5%.

**Missing prerequisites and greedy (Section 5.1, 5.4).** Flat top-k leaves 39.4-60.2% of precondition slots unfilled across the five catalogs (best graph baseline, Graph-BFS-Closure: 7.0-24.7%). The authors report that single-item greedy drops to 25.3% on AppWorld and 61.9% on NESTFUL v1 while CP-Dual recovers 95.3-99.8%, as a check of Theorem 1; the exact metric is not restated there.

### Limitations and open questions

Authors' limits: slots are static and ignore literals in the prompt; exact solving follows graph errors, so unaudited graphs call for the approximate CP-Dual; write coverage trades recall for lower risk on strong planners; long-horizon tasks need iterative closure retrieval; pruning cannot stop misuse of tools a task needs; ToolEmu outcomes are LLM-emulated (cross-audited).

My read: the big caveat is the graph. Zero-shot LLM-built graphs reach only 27-57% edge precision on ToolEmu, MCP-Bench and ToolRet-3500, so all execution results use expert or audited graphs. With an automatically built AppWorld graph, CP-Exact kept 87.5-91.5% of its expert-graph completion. The 0.0% top-k baseline also reflects the tight 2,500-token budget; with a larger budget the gap may shrink.

### How to apply

**When to reach for it:** your tool catalog exceeds context and plans fail on missing auth or lookup steps, or you want exposure of destructive tools reduced.

1. Build a precondition graph from API schemas (parameter-to-provider mappings) and audit it by hand, at least for authentication and ID-lookup edges.
2. Tag each tool with a risk tier and group capability families.
3. Run CP-Dual by default; use CP-Exact on audited graphs; start with $\lambda = 0.25$.
4. Give the planner the compiled set and log what it requests beyond it.

**Pitfalls:** do not trust an auto-built graph with exact solving; keep a fallback path for tools outside the set.

**Smallest experiment:** on 50 tasks, compare flat top-k with a closure-only variant (no risk term) at the same token budget and count tasks whose required tools are all reachable.

Assessment: Try in an experiment. Large gains on AppWorld and a plausible safety benefit, but results depend on audited dependency graphs and a tight tool budget.

### Connections

Named prior work: tool retrieval and ranking (ToolRet and related learned retrievers), dependency-graph tool planning such as In-N-Out's API graphs, iterative tool search, and precedence-constrained knapsack from operations research. The authors say concurrent preprints address isolated facets. ClosurePlan's contribution is the combination: cyclic AND-OR grounding, effect-typed fallback, cost-calibrated coverage and exact or certified solving in one compile step, plus the hardness and greedy-failure results.

**Connections:** It plays the role for tool selection that idea 8 plays for memory: decide what the planner is allowed to see before it plans, with an explicit risk term. It sits beside idea 1 as a structural defence that does not depend on reading the agent's reasoning.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure](https://arxiv.org/abs/2612.24421) — On AppWorld at a 2,500-token tool budget CP-Exact raised pooled task completion from 0.0% for flat top-k to 16.1% (29.8% for GPT-6.2-Sol) and cut ToolEmu injected attack success from 25.7% to 14.4% (Qwen3-Coder), using expert or audited dependency graphs.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: created from bulletin 2026-12-17 (#7).
