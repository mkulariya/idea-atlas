---
id: ENV-20261204-03
title: Turning programmatic benchmarks into GUI workbenches exposes a 56.17% to 9.17% API-to-screen completion drop.
tldr: Generate screenshot workbenches from an API benchmark's schemas while keeping its tasks and graders, giving a paired interface comparison in which DeepSeek's full completion falls from 56.17% to 9.17%.
section: rl-envs
also_in: []
subtopic: env-construction
type: method
tags: [gui-agents, agent-evaluation, verifier, benchmark-quality, task-synthesis, harness-coupling]
aliases: [CUAnything, AutomationBench-GUI, OfficeQA-GUI, semantic contract, API-to-screen workbench generation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 3, actionability: 4, surprise: 4}
power: 73
evidence: C
first_seen: '2026-12-04'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.02927', title: 'CUAnything: Turning Programmatic Workflows into Computer-Use Environments', role: origin}
related:
- {id: ENV-20261203-06, rel: alternative-to}
- {id: PT-20261204-02, rel: combines-with}
- {id: ENV-20261204-08, rel: combines-with}
- {id: AG-20261230-07, rel: alternative-to}
superseded_by: null
---

## Summary

Programmatic workflow benchmarks are cheap to verify because graders assert on resulting state, whereas computer-use benchmarks are slow to extend since they need real applications, hand-built tasks and bespoke validators, and without a shared task set you cannot separate interface weakness from task difficulty. CUAnything derives a specification from the source state schema and typed tool or REST signatures, renders record views and operation forms that execute on the source backend, and enforces a semantic contract covering operation reachability, state transitions and visible evidence. Screenshot agents act at 1920x1080 through OSWorld's reset-predict-step loop under an unprivileged user isolated from task files, APIs and scoring, and are graded by the unchanged source grader. Fidelity is checked by replaying 4,744 recorded API calls from 60 tasks, 141 operations and 26 apps: the 4,025 successful calls and 316 source error responses agreed in response and state, the 403 unrealizable calls had all failed in the source run, and form replays gave identical grader scores on all 60 tasks. On 600 AutomationBench workflows with DeepSeek V4.1 Flash, full completion falls from 56.17% through the API to 9.17% through the GUI, a paired difference of 47.0 points (95% CI 42.8 to 51.2), while partial completion falls from 85.30 to 29.62. The GUI run's 400-step limit stopped 432 of 600 episodes, and a rerun of 60 workflows at 800 steps raised full completion from 8.3 to 15.0 and partial from 23.5 to 48.3. Best reported configuration, Gemini 4 Argon, reaches 65.50 full and 91.08 partial on AutomationBench-GUI and 78.05 exact accuracy on OfficeQA-GUI, and across four model runs 448 of 600 workflows were fully completed at least once. Use it when you have a verifiable API benchmark or internal tool suite and want GUI evaluation or verifiable training tasks without hand-built validators; the main caveat is that the headline drop mixes interface difficulty with the step cap and one model's 175k output tokens per task.

## Detail

### Problem

Programmatic workflow benchmarks (agents calling APIs or typed tools, graded by checking state) are plentiful and cheap to verify. Computer-use benchmarks that need real applications, hand-built tasks and bespoke validators are slow to extend, which limits both evaluation coverage and the supply of verifiable GUI tasks for RL. And without a shared task set you cannot say how much of a CUA's weakness is the interface rather than the work. If you can reuse the grading from the programmatic benchmark, the cost of a new GUI environment falls to building the front end.

### Mechanism

**Programmatic (API) benchmark.** Agents act through function or REST calls and are graded by assertions on the resulting state. AutomationBench is the paper's source: 600 scored cross-application workflows across sales, marketing, operations, support, finance and HR.

**Computer-use agent (CUA).** A model acting through screenshots, mouse and keyboard.

**Semantic contract.** The paper's name for a specification of which operations, state transitions and visible evidence a generated interface must preserve for the task to stay the same task.

**Full vs. Partial.** Full is the share of tasks with every assertion passing; Partial is the mean fraction of assertions passed.

1. **Derive a spec** from the source state schema and typed tool signatures (or REST endpoint schemas).
2. **Render with reusable components:** record views, specialised layouts and operation forms (inbox/thread/reply for mail, search and editing for customer records, row and sheet inspection for spreadsheets). Operations run on the *source backend*.
3. **Apply the semantic contract** for operation reachability, state transitions and visible evidence.
4. **Run screenshot agents** (1920x1080 observations) through the reset-predict-step loop of OSWorld; the host converts model actions to pointer, scroll and key inputs, blocks developer tools and the address bar, and records screenshots, responses and inputs.
5. **Grade with the source grader.** The agent runs under an unprivileged user with isolated mounts, so it cannot reach task files, APIs or scoring information.
6. **Check alignment** by replaying recorded source API calls through the forms and comparing responses, state and grader scores.

Two instantiations: AutomationBench-GUI (600 workflows) and OfficeQA-GUI (246 questions through a document library interface, scored with the official exact-answer scorer).

### Why it works

The authors argue that the source task already specifies the work, initial state and success criteria, so the GUI only needs to expose the same operations and evidence; changing the interface changes how the agent finds information and invokes operations while the requirements stay fixed. Because the grader is unchanged, comparisons across interfaces are about the interface and the agent.

My read: the paired design is the valuable part. Most GUI-vs-API comparisons across papers confound model version, harness and budget, whereas here the model, reasoning effort, initial states and grader are shared for the DeepSeek V4.1 Flash runs.

### Evidence

**Alignment checks.** On 4,744 recorded API calls (60 tasks, 141 operations, 26 apps), the 4,025 successful calls and 316 source error responses agreed in response and state; 403 calls had no realizable form and had all failed in the source run. Form replays gave identical grader scores on all 60 tasks. Browser replay with recorded arguments reproduced source scores on all 48 sampled tasks.

**Paired API vs. GUI (DeepSeek V4.1 Flash, 600 workflows).** Full completion drops from 56.17% (API) to 9.17% (GUI), a paired difference of 47.0 points (95% CI 42.8 to 51.2); Partial drops from 85.30 to 29.62. The GUI run has a 400-step limit that stopped 432 of 600 episodes; the API runner caps at 50 turns, reached on 105 tasks. In a rerun of 60 sampled workflows with an 800-step limit, Full rose from 8.3 to 15.0 and Partial from 23.5 to 48.3.

**Best configuration.** Gemini 4 Argon reached 65.50 Full and 91.08 Partial on AutomationBench-GUI and 78.05 exact accuracy on OfficeQA-GUI. Across four model runs, 448 of 600 workflows were fully completed at least once through the GUI. Of the 207 tasks below full success for that model, 64% satisfy at least three quarters of their assertions.

**Cost.** Mean output tokens per AutomationBench-GUI task: 175k for DeepSeek, 6.0k for Sol, 5.5k for Astra, 27.7k for Gemini. Median GUI agent steps per backend operation among full-credit episodes: 2.95 (Sol), 3.05 (Astra), 6.67 (Gemini), 10.94 (DeepSeek).

### Limitations and open questions

**Stated:** the API comparison across models is descriptive because versions, agents, reasoning effort and budgets vary across reports; only the DeepSeek runs share all of them. Realism of the generated interfaces versus real applications is checked separately and is not the same as semantic fidelity. The 400-step GUI cap stopped 432 of 600 episodes, so the GUI figure is partly a budget effect.

**Not tested:** whether training on these workbenches improves real-application computer use; generalization of the pipeline beyond typed tool and REST backends; contamination of the source benchmarks.

My read: a 47-point drop mixes interface difficulty, the step cap and one model's token-hungry behavior (175k tokens per task versus 39.8k in its API run), so treat it as an upper-bound indicator of GUI cost, not a clean estimate.

### How to apply

**When:** you have a verifiable API benchmark or internal tool suite and want GUI evaluation or verifiable training tasks without hand-built validators.

**Steps:**

1. Pick tasks with state-assertion graders and typed tool or REST schemas.
2. Generate record views and operation forms from the schemas and write the contract: which operations must be reachable and what evidence must be visible.
3. Replay recorded API calls through the forms and require identical grader scores before trusting the workbench.
4. Isolate the agent: screenshots and physical inputs only.
5. Report Full and Partial, steps per backend operation, and tokens per task, with the step budget stated.

**Pitfalls:** step caps dominate completion rates; renamed-entity variants help detect memorization.

**Smallest experiment:** wrap 20 tasks from one domain, run one model through API and GUI with equal budgets, and compare Full and Partial.

Assessment: Try in an experiment. A reusable way to get verifiable GUI tasks, but the headline drop is confounded by step budgets and one model.

### Connections

Closest prior work: OSWorld and OSWorld 2.0 (real applications, hand-built validators), WebArena/WorkArena (self-hosted sites), and MCPWorld and OSWorld-MCP (hybrid GUI plus API/MCP). CUAnything differs by *starting from tasks and graders that already exist* and building the GUI around them; fidelity to the source task is separated from similarity to real application UIs, which the authors say needs its own check (their section 3.3).

**Connections.** Idea 2 (GPL) gives a training recipe whose effect on grounding could be tested here. The same logic as idea 8 applies: the information the agent can see bounds what it can do, and here the interface shapes that information. Related: AppWorld and tau-bench as the programmatic side.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [CUAnything: Turning Programmatic Workflows into Computer-Use Environments](https://arxiv.org/abs/2612.02927) — On 600 AutomationBench workflows rebuilt as a screenshot workbench with unchanged tasks and graders, DeepSeek V4.1 Flash full completion fell from 56.17% (API) to 9.17% (GUI), a paired 47.0-point gap (95% CI 42.8-51.2), with 432 of 600 GUI episodes stopped by a 400-step cap.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to AG-20261230-07.
- 2026-12-04: +relation combines-with ENV-20261204-08.
- 2026-12-04: created from bulletin 2026-12-04 (#3).
