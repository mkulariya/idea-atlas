---
id: AG-20261204-04
title: Updating a stored fact must also revise derived conclusions, using a dependency graph.
tldr: Treating stored answers as materialized views whose currentness propagates along dependency edges keeps memory consistent when a source fact changes, beating update-focused memory systems on derived answers.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, information-flow, agent-evaluation, benchmark-quality, long-horizon-agents]
aliases: [DUNE, derived memory maintenance, materialized-view memory, truth maintenance for agent memory, stale-conclusion propagation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 4, actionability: 5, surprise: 4}
power: 78
evidence: C
first_seen: '2026-12-04'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.03740', title: 'DUNE: Keeping Derived Memories Consistent with Changing Facts', role: origin}
related:
- {id: AG-20261127-11, rel: combines-with}
- {id: AG-20261225-07, rel: alternative-to}
superseded_by: null
---

## Summary

Long-term memory work has mostly studied replacing an obsolete fact with a new value, but agents also write their own answers, summaries and plans back to memory, and those derived items go stale when a source fact changes. In the paper's example memory holds a meeting at 16:00 and a 45-minute journey, the agent stores "leave at 15:15", and after the meeting moves 30 minutes earlier the stored answer still matches the question, so retrieval returns it instead of recomputing 14:45. DUNE parses utterances into proposition nodes (subject, predicate, object, effective time, source) linked by supports, contradicts, depends-on and supersedes edges, gives each node a validity and a currentness in [0,1], and solves a convex objective with squared hinge penalties so that a conclusion's currentness cannot exceed its premise's. Maintenance runs incrementally per session and is followed by full-graph propagation, freezing a snapshot for retrieval. On DRM-bench, 3,200 two-session scenarios over semantic, episodic and procedural memory, DUNE reaches 84.8% SourceUpdate and 73.6% DerivedUpdate, leading the strongest individual baseline per metric by 12.2 points on DerivedUpdate but only 0.3 on SourceUpdate. The cheapest version of the idea needs no graph solver: record which memory items fed each written-back item and mark every descendant stale on any update, then recompute on demand. Caveats are that the benchmark is synthetic and partly AI-generated, one answering model is used with an LLM judge and LLM-based extraction, the depends-on weight looks hand-tuned, and edge-type ablations and variance are not reported.

## Detail

### Problem

Long-term memory for agents has mostly studied replacing an obsolete fact with a new value. But agents also write their own conclusions back to memory. The paper's example: memory holds a meeting at 16:00 (E1) and a 45-minute journey (E2). The agent answers "leave at 15:15" and stores it as E3. The user then moves the meeting 30 minutes earlier. E1 is updated to 15:30, E3 stays 15:15, and because E3 matches the question directly, retrieval returns the stale answer instead of recomputing 14:45. Anything that retrieves instead of recomputing, such as assistants, planners and personal agents, can fail this way, and the failure is silent because the updated fact is correct.

### Mechanism

**Derived memory.** A stored conclusion, answer or plan that depends on other stored facts (the paper's term).

**Materialized view / incremental view maintenance.** Database ideas the authors borrow: a precomputed query result must be refreshed when its base tables change.

**Semantic, episodic, procedural memory.** Facts about the world or user; events in time; and how-to knowledge such as tool pipelines.

**Projected gradient descent.** Gradient descent that clips variables back into an allowed range (here $[0,1]$) after each step.

**LLM judge.** A model used to grade free-text answers.

**Two stages, alternating:** incremental graph maintenance, then full-graph propagation, freezing a snapshot for retrieval. With $\mathsf{M}$ for maintenance, $\mathsf{P}$ for propagation, $S_1,S_2$ the sessions and $W_1$ the written-back answers, $G_1=\mathsf{P}(\mathsf{M}(\varnothing,S_1))$ and $G_2=\mathsf{P}(\mathsf{M}(G_1,W_1\cup S_2))$.

**1. Graph construction.** A parser splits utterances into proposition nodes (subject, predicate, object, effective time, source). Only pairs including a new node are examined when extending $G_1$ to $G_2$. Edge types: *supports* (compatible evidence), *contradicts* (same state, incompatible value or polarity), *depends-on* $(d,p)$ (a conclusion $d$ uses premise $p$, from provenance or question-answer lineage), *supersedes* $(u,o)$ (later replaces earlier).

**2. Propagation.** Each node has validity $v_i\in[0,1]$ (how well the evidence supports it) and currentness $c_i\in[0,1]$ (whether it still applies). Edge constraints are turned into squared hinge penalties:

$$\phi_{\mathrm{sup}}=[v_i-v_j]_+^2,\ \phi_{\mathrm{con}}=[v_i+v_j-1]_+^2,\ \phi_{\mathrm{dep}}=[c_d-c_p]_+^2,\ \phi_{\mathrm{sus}}=[v_u+c_o-1]_+^2$$

with $[x]_+=\max(0,x)$. Validity is solved first: $\mathcal{L}_v=\lambda_v\sum_i(v_i-\hat v_i)^2+w_{\mathrm{sup}}\sum\phi_{\mathrm{sup}}+w_{\mathrm{con}}\sum\phi_{\mathrm{con}}$, where $\hat v_i$ is a prior from extraction confidence and source type. Then currentness with validity fixed: $\mathcal{L}_c=\lambda_c\sum_i(c_i-1)^2+w_{\mathrm{dep}}\sum\phi_{\mathrm{dep}}+w_{\mathrm{sus}}\sum\phi_{\mathrm{sus}}$. The effect: a superseded premise lowers its own currentness, and every conclusion that depends on it is forced down with it.

**3. Retrieval** reads from the frozen snapshot.

**Hyperparameters:** $\lambda_v=\lambda_c=1$; $(w_{\mathrm{sup}},w_{\mathrm{con}},w_{\mathrm{dep}},w_{\mathrm{sus}})=(1,0.8,12,8)$; at most 200 iterations, stop when residual is below $10^{-5}$.

### Why it works

The authors' account: retrieval ranks by similarity to the question, so a stale written-back answer that directly matches the question wins unless something marks it obsolete. Encoding "conclusion depends on premise" as a hard-ish inequality $c_d\le c_p$ makes obsolescence transfer along edges, including to conclusions whose new value is never stated.

My read: this is truth-maintenance-system logic, relaxed into a convex objective so it can be solved globally. It places the burden on the edge extractor, since a missing depends-on edge leaves the stale answer unchanged.

### Evidence

**Setup.** DRM-bench: 3,200 two-session scenarios across semantic, episodic and procedural memory. Qwen-Flash generates answers and does extraction; GLM-5.3 judges. Retrieval returns the top $k=10$ items. Baselines include BM25 and hash-based RAG, A-MEM and Mem0. The authors disclose that generative AI tools were used to generate and diversify the synthetic benchmark data.

**Results.** DUNE reaches 84.8% SourceUpdate and 73.6% DerivedUpdate, the best among tested methods. Against the *strongest individual baseline for each metric*, it leads by 2.0 points on F1, 0.3 on SourceUpdate and 12.2 on DerivedUpdate. The abstract's larger figures (+9.6 F1, +14.8 judge, +22.2 source, +22.5 derived) are averaged improvements. On episodic data DerivedUpdate is 89.3%. On tool (procedural) memory it is 65.3%, only 4.8 points above the best RAG baselines (both 60.5% on the derived metric in the text). A-MEM averages 61.4% on DerivedUpdate, 12.2 points below DUNE.

**Reading.** Systems recover the updated source nearly as well as DUNE, but fail to revise dependent conclusions; the gap appears on the derived metric.

*Not reported in the parts I read:* ablations of individual edge types, and variance across runs.

### Limitations and open questions

**Stated by the authors:** node and edge extraction could be refined, and propagation parameterization could cover a broader range of scenarios.

**Not tested / threats:** the benchmark is synthetic and partly AI-generated; one answering model; the edge extractor is itself an LLM, so propagation quality is bounded by extraction; weights (12 for depends-on) look hand-tuned. The lead over the strongest baseline on SourceUpdate is 0.3 points, which is within plausible noise.

My read: the derived-update gains are the real signal, but I did not see a simple provenance-based invalidate-and-recompute baseline in the comparison.

### How to apply

**When:** your agent writes answers, summaries or plans back to memory and later retrieves them.

**Cheapest version:** record provenance (which memory items fed each written-back item) and, on any update to an item, mark every descendant as stale (lower currentness) before retrieval, then recompute on demand.

**Full version:** add supports, contradicts and supersedes edges and solve for validity and currentness over the graph, as above.

**Pitfalls:** extraction errors silently drop edges; propagate over the whole visible graph rather than the one-hop neighbourhood; log what was invalidated.

**Smallest experiment:** 100 scenarios where a stored premise changes and a stored conclusion depends on it. Compare (a) your current memory, (b) provenance-based invalidation plus recompute, and (c) DUNE, scoring derived answers only.

Assessment: Try in an experiment. The failure is real and cheap to guard against with provenance tracking, but evidence is one synthetic benchmark.

### Connections

Closest prior work: A-MEM and MemoryBank (memory evolution and revision of linked evidence), Mem0 (LLM-based memory updates) and similar update-oriented systems; all revise the evidence mentioned in new input. Different here: the *problem definition* (derived memory maintenance), a benchmark for it, and propagation as global optimization over typed edges, with separate validity and currentness.

**Connections.** Related to idea 1: both are about information losing a constraint across a boundary, but this paper's fix is explicit dependency structure. It stands as an alternative to recomputing everything from raw sources (which a plain LLM can do, as in the paper's Figure 1) and combines naturally with retrieval systems such as A-MEM.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740) — On a 3,200-scenario two-session derived-memory benchmark, graph propagation over typed dependency edges reached 84.8% SourceUpdate and 73.6% DerivedUpdate, 12.2 points above the strongest baseline on derived answers but only 0.3 on source updates.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: +relation alternative-to AG-20261225-07.
- 2026-12-04: created from bulletin 2026-12-04 (#4).
