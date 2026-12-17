---
id: ENV-20261217-09
title: Rebuild a closed enterprise app from its manual as an executable training environment
tldr: 'Reading a closed app''s manual, EES graphs workflows to API calls, compiles a mock app with seeded data, trains an agent in it and retrieves the graph at inference: 0.31 to 0.47 execution accuracy.'
section: rl-envs
also_in: []
subtopic: env-construction
type: env-design
tags: [task-synthesis, agent-rl, long-horizon-agents]
aliases: [EES, Enterprise Emulation System, System Functional Graph, SFG]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 4, surprise: 3}
power: 72
evidence: C
first_seen: '2026-12-17'
last_updated: '2026-12-17'
sources:
- {arxiv: '2612.23819', title: 'From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents', role: origin}
related:
- {id: ENV-20261215-02, rel: variant-of}
- {id: ENV-20261215-04, rel: alternative-to}
superseded_by: null
---

## Summary

Enterprise software (HR, CRM, ticketing) is mostly closed source, and agents must learn its app-specific workflows, but practising on the live system is usually not allowed and generic synthetic environments transfer poorly: Qwen3-8B trained on generically synthesised environments moved from 0.31 to 0.34. The Enterprise Emulation System (EES) instead reads the application's user manual, rebuilding screenshots as HTML and extracting per-page local workflows, merges those into global workflows in a System Functional Graph (SFG) that maps every step to an API operation and data entity, and uses scoped schemas to compile a FastAPI mock app with a restorable seeded database exposed as FastMCP tools. Contract, logic and consistency tests plus scenario-coverage checks drive regeneration before and after code generation. Each fully supported SFG workflow becomes a template for concrete training tasks (1,000 per source), the agent is trained with Agentic GRPO, and relevant SFG workflows and API sequences are retrieved into the prompt (+SFG) at inference. On EnterpriseArena (500 tasks, six apps reconstructed from manuals only, LLM-judge execution accuracy), EES + Agentic GRPO reaches 0.47 with SFG context against 0.39 training alone, 0.34 base with SFG context alone, and 0.42 for the best baseline (EnterpriseBench + Agentic GRPO); manual text alone did not help (0.30 versus 0.31). Use it when you must teach an agent a closed system for which you have documentation but no safe sandbox. The main caveats are that the training reward is left as a placeholder in the paper text, the gain over the best baseline is modest, no training-run variance is reported, and evaluation rests on a single benchmark and an LLM judge.

## Detail

### Problem

Enterprise software (HR, CRM, ticketing) is mostly closed source, and agents must learn its app-specific workflows, for example submit a leave request, then approve it. Practising on the live system is usually not allowed, and training on generic synthetic environments does not transfer: in the authors' tests, a Qwen3-8B model trained on generically synthesised environments moved from 0.31 to only 0.34 execution accuracy.

Manuals already describe workflows. The proposal is to turn text and screenshots into a runnable replica that an agent can practise in safely.

### Mechanism

**User manual:** pages of text and screenshots that explain how to do tasks in an application.

**API operation / data entity:** a callable function of the app (e.g. create_leave_request) and a stored record type (e.g. Leave Application).

**System Functional Graph (SFG):** the paper's structure linking each documented workflow to the API operations and entities that realise it.

**MCP / FastMCP:** a protocol for exposing functions to agents as tools.

**Execution accuracy:** share of tasks an LLM judge marks completed correctly by comparing the agent's trajectory with a ground-truth trajectory.

**Agentic GRPO:** a GRPO variant for multi-turn tool use. **RAG:** retrieving text passages into the prompt.

EES has four stages.

1. **Ingest.** Convert each manual page to a structured form; screenshots of tables or tabs are rebuilt as HTML to keep rows, selected tabs, fields and enabled controls. Extract *local workflows* (ordered steps, actions, assumptions) per page.
2. **Build the SFG.** Merge related local workflows into global ones by semantic similarity; use the page groups to generate scoped database and API schemas, then consolidate them. Map every workflow step to an API operation and entity.
3. **Compile the environment.** Create fixed Pydantic/SQLAlchemy/FastAPI skeletons from the schemas, have an LLM write API logic, and populate a database with synthetic records that respect foreign keys. Run contract tests (CRUD wiring), logic tests (expected responses and state changes) and consistency checks, regenerating failures a limited number of times. Expose the APIs as FastMCP tools over a restorable seeded database.
4. **Evaluate and refine.** Before code generation, write given/when/then user scenarios from the manual, decompose them into required functionalities, and check coverage against the schemas and SFG; uncovered functionalities go back to SFG construction. After generation, execute every SFG workflow against the environment.

**Use.** Each SFG workflow whose full API sequence exists becomes a template for concrete training tasks (1,000 per source in the study). The agent is trained with Agentic GRPO, and at inference the relevant SFG workflows and API sequences are retrieved into the prompt (+SFG).

### Why it works

Two separate effects appear in the results. Training in an environment shaped like the real app teaches app-specific action sequences; retrieving the SFG at inference gives the agent a workflow-to-API map. Manual text alone did not help (Qwen3-8B stayed at 0.30-0.31), which suggests the structure, a workflow tied to an API sequence, is what is useful, not the manual's information content alone.

The combination is larger than either part: training alone gave 0.39 and SFG-guided inference alone gave 0.34 for the base model, while both together gave 0.47. My read: the trained model has learned to follow the tool format and call chain that the SFG context describes, so the context lands on a policy that can use it. The paper does not run a test of this explanation.

### Evidence

**Setup.** EnterpriseArena (500 enterprise tasks over executable apps with public manuals); EES reconstructed six applications (Frappe HR, Rocket.Chat, Zammad, Plane, Dolibarr CRM, GitLab) from manuals only, using GPT-5.1 in all stages, without access to the real implementations. Evaluation by an LLM judge (Claude Sonnet 5) with the MCPEval two-phase protocol.

**Execution accuracy (Table 1)**, columns: no context / +Manual RAG / +SFG RAG.

| Model | No | +Manual | +SFG |
| --- | --- | --- | --- |
| GPT-5.1 | 0.61 | 0.61 | 0.67 |
| Qwen3-8B | 0.31 | 0.30 | 0.34 |
| Arctic-AWM-8B (generic synthesised envs) | 0.34 | 0.36 | 0.40 |
| EnterpriseBench + Agentic GRPO | 0.37 | 0.36 | 0.42 |
| EES + Agentic GRPO | 0.39 | 0.38 | 0.47 |

The abstract's headline is 0.31 to 0.47, 52% over base. SFG context alone raises Qwen3-8B by 10% relative.

**Fidelity of the generated environments (Table 2).** Document-grounded functionality coverage rose across feedback iterations from 88.5% to 97.8% on Frappe-HR (280 required functionalities) and from 84.3% to 94.7% on Dolibarr-CRM (115). Table 3 reports run-to-run variation in the number of generated APIs, tables and workflows (for instance Frappe-HR APIs, 116.34 $\pm$ 7.45 over three runs).

### Limitations and open questions

Authors' limits: needs a strong LLM backbone for reasoning and code generation in every module; anything missing from the documentation is not captured; implementation granularity can differ from the real system (number, names and arguments of APIs); no human-in-the-loop refinement.

My read: the training reward is left as a placeholder in the paper ("[TODO: state the reward]"), so the central training recipe cannot be reproduced from the text. Gains over the best baseline (0.42 to 0.47) are modest in absolute terms, no variance across training runs is reported in what I read, and the judge is an LLM. The upper-bound model trained on the real apps is reported only in the appendix, which I did not review. Results are on one benchmark.

### How to apply

**When to reach for it:** you must teach an agent a closed system for which you have documentation but no safe sandbox.

1. Gather the manual pages and screenshots; check that they cover the workflows you care about.
2. Build the workflow-to-API graph first and check coverage with scenario tests before generating code.
3. Compile to a mock service with a restorable seeded database, and add contract, logic and consistency tests.
4. Generate tasks from graph workflows and define an outcome check yourself (state diff on the database is natural).
5. Train, and add graph retrieval at inference.

**Pitfalls:** an emulator is only as faithful as the manual; check fidelity against the real app on a handful of flows.

**Cost:** the paper gives time and LLM cost for a 50-page manual in its appendix (Table 4).

**Smallest experiment:** build the SFG for one app and measure SFG-context-only gain on 50 tasks before investing in the executable environment.

Assessment: Watch. A practical idea for closed systems, but the reward is unspecified in the text and gains over the best baseline are modest and unreplicated.

### Connections

Closest prior work in the paper: Arctic-AWM (Qwen3-8B trained on environments synthesised for general-purpose applications) and EnterpriseBench (a manually built enterprise environment), both used as baselines; EnterpriseArena is the benchmark. EES differs by deriving an app-specific executable environment from documentation alone, and by pairing training with SFG retrieval at inference.

**Connections:** An alternative to ENV-20261217-06 for creating RL environments: that idea mines the agent's own failures within existing tasks, this one reconstructs the target application from documents. Both preserve a checkable notion of success, but EES's task reward is not specified in the paper text I read (see limits). It is a variant of ENV-20261215-02, which also synthesises executable tool environments with a database but from API specs, MCP servers or process descriptions and without a manual-to-workflow graph used at inference; and an alternative to ENV-20261215-04, which trains against the live service through a copy-on-write proxy instead of a reconstructed mock.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents](https://arxiv.org/abs/2612.23819) — EES reconstructs six enterprise apps from manuals alone into runnable mock services: EES + Agentic GRPO with SFG retrieval reaches 0.47 execution accuracy on EnterpriseArena against 0.42 for the best baseline and 0.31 for base Qwen3-8B, with document-grounded functionality coverage rising from 88.5% to 97.8% on Frappe-HR after feedback iterations.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-17: replace bulletin numbering (idea 6) with Atlas idea IDs so the Connections section resolves.
- 2026-12-17: replace two tags not present in the Atlas taxonomy with existing tags.
- 2026-12-17: created from bulletin 2026-12-17 (#9).
