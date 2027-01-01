---
id: AG-20270101-04
title: Treating websites as virtual SQL tables gives web agents an expressive, succinct action space
tldr: Describing a website once as virtual relational tables bound to its HTTP requests lets a web agent act only by writing SQL, cutting cost and latency while raising success.
section: agents
also_in: []
subtopic: computer-web-agents
type: method
tags: [web-agents, tool-use, long-horizon-agents, cost-reduction, context-folding]
aliases: [SQLAct, SQL action space, web-as-database, virtual relational tables, web SQL engine]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 5, generality: 3, actionability: 4, surprise: 4}
power: 81
evidence: A
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.47759', title: 'SQLAct: SQL as the Action Space for Web Agents', role: origin}
related: []
superseded_by: null
---

## Summary

Web tasks are often easy to state but long to execute, and existing web agents are either expressive (one UI click at a time, dozens of steps, accumulating errors) or succinct but brittle (site-specific tools mined from past trajectories that miss unseen tasks; WALT falls back to basic UI actions in 78-96% of tasks). SQLAct describes each database-backed site once, offline, as a set of virtual relational tables plus bindings to the site's HTTP requests, built by a coding agent that explores the live site and refines the spec through its own test tasks (100 tables across the benchmark sites). A web SQL engine translates each statement into requests and page extractions, applying predicate and order pushdown and incremental replay so it stops once a LIMIT is filled, and two semantic operators call a cheap LLM for fuzzy predicates such as "is this item food?". The agent's only action is a SQL statement and its observation is the result table, so intermediate data (40 prices, paging state) stays in the engine rather than in the model's context. On all 812 WebArena and 532 WebChoreArena tasks with five models, SQLAct configurations are the only ones on the Pareto frontier of success versus cost and latency: up to 18 points higher success than the strongest baseline on the same model, at 2.5-9x speed and 1.5-13x lower cost. Giving Codex the same site knowledge as Python functions closes part of the gap, but SQL stays 2-4 points more accurate, 1.5-1.6x faster and 2x cheaper. Use it when an agent repeatedly works on a small set of structured web apps such as admin panels, CRMs, ticketing or e-commerce back offices; the main caveats are that the gains depend on a per-site spec maintained for relatively regular database-backed sites, and that fuzzy-match grading uses one LLM judge for all methods.

## Detail

### Problem

A web task is often easy to state and long to execute. "How much did I spend on food in March 2023?" requires finding March orders, opening each, checking which items are food and summing prices. Existing web agents pick an action space that is either **expressive** (can express almost anything the site supports) or **succinct** (task intent maps to a few actions), but not both. UI agents click one element at a time, so trajectories run to dozens of steps and errors accumulate. Coding agents write scripts but rediscover each site from scratch every task. Tool agents and compiled programs are succinct, but their site-specific tools are mined from past trajectories and miss unseen tasks; WALT falls back to basic UI actions in 78% to 96% of tasks in this paper's runs. Long trajectories mean low success, high latency and high cost.

### Mechanism

**Virtual table (mediator view):** a relational table that is not stored anywhere; a query engine answers queries over it by fetching from underlying sources. The database community has queried the web this way since WebSQL (1997) and mediator systems, but mainly for single-lookup retrieval, not multi-page reads and stateful writes.

**Predicate pushdown:** evaluating a filter at the data source (here, using the website's own search or category filter) instead of fetching everything and filtering locally. **Order pushdown** does the same for sorting.

SQLAct has three parts.

1. **Table spec (built once per site, offline).** A builder coding agent explores the live site in a sandbox, without seeing benchmark tasks, and writes a spec: the data the site displays as relational tables (for example orders, order_product, product_categories) and bindings that map SQL over those tables to the site's HTTP requests and page extraction. SELECT answers questions; INSERT, UPDATE and DELETE map to actions that change the site (placing an order inserts a row). The builder loops: survey the site, propose its own test tasks, execute them through the engine, refine the spec, until no new gaps appear or the budget ends. Across the benchmark sites the specs contain 100 tables, from 3 (Wikipedia) to 38 (GitLab).

2. **Web SQL engine.** It translates each statement into requests, extracts rows from pages, and applies classic optimizations: predicate pushdown (use the site's own filter listing), order pushdown, and **incremental replay**, which evaluates the remaining clauses page by page and stops once a LIMIT is filled. Two semantic operators, semantic_like() and satisfy(), call a cheap LLM (DeepSeek) for fuzzy predicates such as "is this item food?".

3. **Agent loop.** A ReAct-style loop whose *only* action is a SQL statement and whose observation is the result table. The agent issues a query, sees the rows, corrects a misspelled category or a wrong join, and extends with further statements. Intermediate data stays inside the engine, not in the model's context.

The food example becomes a single query: join orders to order items to categories, filter March 2023 and the grocery category, sum the price.

### Why it works

SQL separates what a task asks for from how the data is reached, the same move databases made from navigational to relational models. The model does the part it is good at (mapping intent to a declarative query over a known schema) and the engine does the parts models do badly (paging, bookkeeping, aggregation, remembering 40 prices). Fewer model calls means fewer chances to err and fewer tokens.

The Codex control (below) shows both halves matter: giving a coding agent the same site knowledge as Python functions helps, but SQL still wins, because the agent no longer decides which pages to read, when to stop or how to combine results, and intermediate results never enter its context.

### Evidence

**Setup.** All 812 WebArena and 532 WebChoreArena tasks (1,344 total). Five models at low reasoning effort: Claude Opus 5.5, Claude Sonnet 5.5, GPT-6.1 Sol, GPT-6 Luna, DeepSeek-V4.1-Flash. Baselines: OpenAI computer use, Claude Code, Codex, WALT, agent JIT compilation (given a tool set built with SQLAct's own offline process).

**Results.** Only SQLAct configurations lie on the Pareto frontier of success rate versus cost and versus latency (Figures 1, 9). Against the strongest baseline on the same model, success rises 2 to 18 points on both benchmarks while running 2.5–9× faster at 1.5–13× lower cost; overall, up to 5.2 points over the strongest baselines at 2.5–3× speed and as little as 1/5 the cost. With GPT-6 Luna, SQLAct comes within 3 points of Claude Code with Opus 5.5 on WebArena at 2× speed and under 1/40 of the cost. From WebArena to the longer WebChoreArena tasks, SQLAct's model calls grow at most 9% versus up to 2.4× for baselines.

**Ablation** (Table 3, DeepSeek). A naive single statement fetching whole tables times out (over 2,800 pages for the products table). Predicate pushdown cuts HTTP requests by about 85% and latency by about 70%; incremental replay cuts requests a further 40–53% and halves latency; the agent loop adds the largest success gain, 14 points on both benchmarks, for 9–11 s more per task.

**SQL versus site knowledge** (Table 4, Sol): Codex with the table specs as Python functions becomes 1.8× faster, 33–40% cheaper and about 3 points more accurate, but SQLAct remains 2–4 points more accurate, 1.5–1.6× faster and 2× cheaper.

### Limitations and open questions

Only database-backed sites with structured pages; the six WebArena sites are self-hosted, open-source and relatively regular. Real production sites add authentication flows, rate limits, anti-bot defenses, infinite scroll and frequent layout changes that break bindings. Section 7.6 studies streaming spec self-refinement; I did not read it in detail. Fuzzy-match grading uses GPT-6.1 Sol for all methods.

My read: writes through INSERT/UPDATE/DELETE are powerful and therefore risky; an ambiguous WHERE clause on an UPDATE could change many records. A production version needs dry-run and row-count guards, which idea 1's effect-level guardrails would fit well.

### How to apply

**When:** your agent repeatedly works on a small set of structured web apps (internal admin panels, CRMs, ticketing, e-commerce back offices).

**Steps.**
1. For one site, have a coding agent write a table spec: table schemas plus, per table, the listing URL, pagination, filter parameters and row extraction; per write, the form or API call.
2. Implement a thin engine: push filters into the site's search parameters, stream pages, stop at LIMIT.
3. Give your agent one tool, run_sql, returning at most N rows.
4. Add row-count confirmation for writes.

**Pitfalls:** spec drift when the site changes; semantic predicates can be slow and costly if applied before pushdown.

**Smallest experiment:** pick 30 read-only tasks on one internal site, build the spec for 3–5 tables, and compare success, calls and latency with your current browser agent.

Assessment: Try in an experiment. Strong Pareto results and a clean ablation, but the gains depend on a per-site spec that real, messy sites will make harder to maintain.

### Connections

Versus tool agents (WALT, SkillWeaver-style) and compiled programs (agent JIT compilation): tools are procedural and trajectory-shaped; SQLAct's tables are declarative and compose freely through joins. Versus classic web-as-database systems (WebSQL, mediators, YQL): those were hand-written and read-only single lookups; here an agent generates the spec, reads span many pages and writes are multi-step site interactions. Versus text-to-SQL: there is no real database, only a virtual one over a live website.

**Connections.** Complements idea 2: both cut agent cost by giving the expensive model less to generate. It also suggests an RL-environment design in the spirit of idea 9: a table spec is a compact, verifiable interface that could host many generated tasks. The offline builder loop (propose own tasks, test, refine) is the same self-testing pattern EviMap (idea 3) formalizes for harness edits.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [SQLAct: SQL as the Action Space for Web Agents](https://arxiv.org/abs/2612.47759) — On 1,344 WebArena and WebChoreArena tasks with five models, a virtual-table SQL action space raised success up to 18 points over the strongest same-model baseline while running 2.5-9x faster at 1.5-13x lower cost, and still beat the same site knowledge given as Python functions by 2-4 points.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#4).
