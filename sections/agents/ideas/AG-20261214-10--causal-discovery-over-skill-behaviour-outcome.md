---
id: AG-20261214-10
title: Causal discovery over skill-behaviour-outcome graphs finds harmful and neutral skill chunks
tldr: SACD learns a causal graph from interventional rollouts linking skill chunks to agent behaviours to success, then flags harmful or neutral chunks in a skill document.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [skills, credit-assignment, agent-evaluation, scaffold-search]
aliases: [SACD, skill chunk causal attribution, Agentic Skill Attribution via Causal Graph Discovery]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 3, generality: 3, actionability: 3, surprise: 3}
power: 65
evidence: C
first_seen: '2026-12-14'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.15898', title: Agentic Skill Attribution via Causal Graph Discovery, role: origin}
related:
- {id: AG-20261210-09, rel: alternative-to}
- {id: AG-20261217-08, rel: alternative-to}
- {id: AG-20261225-04, rel: alternative-to}
superseded_by: null
---

## Summary

Skill documents inserted into an agent's context can contain redundant or harmful chunks, and correlational methods or end-task ablations cannot say which chunk is responsible because a chunk acts on success only through the behaviours it induces. SACD runs interventional rollouts that switch skill chunks on and off and force, suppress or reorder primitive behaviours, fits a two-stage causal graph (chunks to behaviours to outcome) with DCDI, and computes post-hoc and pre-hoc attributions for each chunk. On ALFWorld, removing chunks it diagnosed as harmful raises success by 22% and deleting chunks diagnosed as helpful lowers it by 26%, versus a 16% drop for the correlation baseline Corr-L; neutral-chunk pruning removes 35.4% of skill text with success change within 2.4% (ContextCite 24.8%). Across four benchmarks the abstract reports a 20.3% average success improvement from harmful-chunk removal and 31.5% skill-text compression with negligible loss, and pre-hoc outcome accuracy stays about 0.95 with 85% of behaviour interventions missing. Use it when a skill document or system prompt has grown by accretion and you suspect some chunks hurt: segment it, enumerate detectable behaviours, run random chunk subsets over many seeds, fit the graph, and validate removals on held-out tasks with fresh seeds. The caveats are a hand-defined finite behaviour layer, one Qwen2.5-32B ReAct agent, author-written skill documents, and heavy rollout cost (ground-truth chunk effects use 50 seeds), with a simple leave-one-chunk-out ablation as the baseline to beat.

## Detail

### Problem

Skill documents (reusable procedural notes inserted into an agent's context) can contain redundant or harmful chunks that lower success. Today there is no good way to know which chunk is responsible. Correlational methods confuse chunks with behaviours that co-occur, and end-task ablations ignore the mechanism: a chunk affects success only through what it makes the agent do.

### Mechanism

**Interventional data.** Data from runs where a variable is forced to a value ($do(\cdot)$), which identifies causal effects that observational data cannot.

**DCDI.** Differentiable Causal Discovery from Interventional Data: learns a DAG and neural mechanisms jointly by maximising likelihood across intervention regimes with a sparsity penalty.

**ReAct.** A prompting style that interleaves reasoning and tool actions.

**Benchmarks.** ALFWorld and BabyAI (embodied/navigation), $\tau$-bench (customer service tool use), AppWorld (app tool use).

**Graph.** Nodes: the task context $\mathcal T$ (text embedding); one binary node $\mathcal S_j$ per skill chunk; behaviour nodes for each primitive behaviour $i$ (existence $x_e^i$, pairwise order $x_p^{ij}$, success $x_s^i$); and a binary outcome $\mathcal Y$. The search is restricted to DAGs with no edges from behaviours or outcome into skills or task, and none from skills directly to the outcome, so chunks act only through behaviours.

**Two interventional datasets.** *Skill-level:* sample subsets $A$ of chunks and run the agent with only those present. *Behaviour-level:* from collected rollouts force, suppress or reorder behaviours subject to feasibility.

**Two-stage learning.** Learn the skill-to-behaviour graph from skill interventions and the behaviour-to-outcome graph from behaviour interventions with DCDI, each with an $\ell_0$ edge penalty $\lambda_G=10^{-3}$ (Adam, learning rate $10^{-3}$), then combine them.

**Attribution.** Post-hoc (a trajectory exists): $\hat v_c^{post}=\sum_i\hat\delta^X_{ci}\hat\delta^Y_i$, where $\hat\delta^X_{ci}$ is how much adding chunk $c$ changes the probability of observed behaviour $i$ and $\hat\delta^Y_i$ how much flipping behaviour $i$ changes predicted success. Pre-hoc (no trajectory): $\hat v_c^{pre}=\hat\mu(A\cup\{c\};t)-\hat\mu(A;t)$, with $\hat\mu$ the model-predicted success rate. Chunks are labelled neutral when $|v_c|\le0.1$ against ground truth from 50 seeds.

### Why it works

By construction the model enforces that a chunk can only matter through behaviour, and uses intervention data to separate chunk effects from rollout confounding. The authors' stated reason correlation baselines fail is that they "memorize seen configurations" and degrade when intervention coverage is sparse; the causal mechanisms are modular, so they extrapolate better to unseen chunk subsets.

My read: the behaviour layer is hand-defined and finite, which makes the graph tractable but limits the method to environments where behaviours can be enumerated.

### Evidence

**Setup (authors).** Agent: Qwen2.5-32B, temperature 0.5, ReAct prompt. Four benchmarks, each with task-category skill documents split into semantic chunks. Training rollouts use ten seeds each; ground-truth chunk effects use 50 seeds. Baselines: ContextCite and Direct (graph-free), Corr-L and Corr-NL (correlation), GIES and UT-IGSP (causal discovery with separate mechanism estimation). The numerical tables are in an appendix and most results are in figures; I quote only what the text states.

- **Harmful and helpful chunk diagnosis (ALFWorld).** SACD gives the highest precision with strong recall: removing diagnosed harmful chunks raises success by 22%, and deleting diagnosed helpful chunks lowers it by 26%. Corr-L's harmful-chunk deletion lowers success by 16%, because its precision is low. GIES finds about 30% of harmful chunks and yields a 6% gain.
- **Neutral-chunk pruning (ALFWorld).** 35.4% compression with success change within 2.4%; ContextCite removes only 24.8% at a similarly small loss.
- **Across benchmarks.** The abstract reports a 20.3% average success improvement from harmful-chunk removal and 31.5% skill-text compression with negligible loss.
- **Pre-hoc prediction.** Outcome accuracy stays almost perfect with up to 50% of behaviour interventions missing, and about 0.95 at 85% missing; correlation baselines degrade as coverage drops. SACD generalises better to unseen tasks of the same type.

### Limitations and open questions

**Not tested.** Open-ended action spaces (the behaviour layer must be enumerated), agents other than Qwen2.5-32B, and automated skill-library management (future work).

**Threats.** The method needs many interventional rollouts (ground truth uses 50 seeds per configuration), and the authors list a more sample-efficient design as future work. Skill documents were authored per task category by the authors. Results are single-agent, and numbers are mostly in figures.

**My read:** the practical gain (about a third of skill text removable with little loss) is attractive, but verify on your own agent: a simple leave-one-chunk-out ablation is the baseline to beat, and the paper's Direct baseline is close to that.

### How to apply

**When to reach for it:** a skill document or system prompt grew by accretion and you suspect some chunks hurt.

**Steps.**
1. Segment the document into semantic chunks.
2. Enumerate the primitive behaviours you can detect in a trajectory (did it open the drawer, check the policy, call tool X).
3. Run the agent under random chunk subsets, 10 seeds each, logging behaviours and success.
4. Fit the two-stage graph (DCDI or another interventional causal learner) and compute $\hat v^{post}$ for each chunk on failing runs.
5. Remove harmful chunks and prune neutral ones; verify on held-out tasks with fresh seeds.

**Pitfalls.** Too few seeds make "neutral" noisy. **Cost:** many rollouts.

**Smallest experiment:** a 10-chunk document, leave-one-out ablation with 20 seeds each, versus SACD on the same rollouts.

Assessment: Skeptical. Plausible and tidy, but evidence is one 32B agent with hand-built behaviour sets and heavy rollout cost, versus a simple ablation baseline.

### Connections

Closest prior work named by the authors: prompt attribution methods (gradient, attention, perturbation-based, ContextCite), step-level credit assignment and failure attribution benchmarks (Who&When), counterfactual replay, and DCDI as the solver. Those attribute to tokens or steps; the difference is attributing skill chunks to outcomes through learned behaviour mediators, with both post-hoc and pre-hoc modes.

**Connections.** Idea 2 (B-Mem) adapts skills online instead of auditing them offline; SACD could tell you which chunks B-Mem should be allowed to drop. Idea 3 shows how memory form changes use; SACD tells you which chunk helps once the form is fixed.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [Agentic Skill Attribution via Causal Graph Discovery](https://arxiv.org/abs/2612.15898) — Two-stage DCDI causal graph over skill chunks, behaviours and outcome flags harmful and neutral skill chunks: on ALFWorld, removing diagnosed harmful chunks raises success 22% and removing diagnosed helpful ones lowers it 26%, with 35.4% skill-text compression at success change within 2.4% (ContextCite 24.8%).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: +relation alternative-to AG-20261225-04.
- 2026-12-17: +relation alternative-to AG-20261217-08.
- 2026-12-14: created from bulletin 2026-12-14 (#10).
