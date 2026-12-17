# AI Agents (AG)

> Systems in which a model takes multiple steps of action toward a goal, using tools, memory, environment feedback or other agents.

## State of the field
_Last revised: not yet. The agent rewrites this paragraph (at most 250 words, dated) when a day's ideas change the big picture: the main directions, what is settled, what is contested, what to watch._

## Ideas by subtopic

Generated from the idea files; highest power first.

<!-- BEGIN:GENERATED -->
_52 ideas filed here, 6 cross-listed from other sections._

### architectures-scaffolds
_Agent loops and system designs (planner-executor, reflection, routing, orchestration of a single agent)._

- [AG-20261123-01](ideas/AG-20261123-01--judge-visual-agent-s-candidate-actions.md) **Judge a visual agent's candidate actions by drawing them on the screenshot** — Sample several actions from a frozen visual policy, draw each on its own screenshot copy, score them with a probability-returning judge, and override greedy only on a clear lead; no training needed. · emerging · 81 · 2026-12-10
- [AG-20261127-08](ideas/AG-20261127-08--agents-enable-but-underuse-skills-distill.md) **Agents enable but underuse skills; distill paired-run differences into the skill text** — Agents given a relevant skill often do not open or apply it; revising the skill text from same-task natural-versus-supported run differences closes much of that underuse gap. · emerging · 80 · 2026-12-14
- [AG-20261127-06](ideas/AG-20261127-06--evolve-harness-interventions-success-failure-pairs.md) **Evolve harness interventions from success-failure pairs and gate them by replay selectivity** — TransHarness evolves a coding harness by authoring triggered interventions from success-failure pairs, keeping those a replay gate finds selective and a reviewer finds grounded, lifting DeepSWE from 73.2 to 76.4. · emerging · 76 · 2026-12-11
- [AG-20261210-10](ideas/AG-20261210-10--solver-evolution-raises-coverage-while-selection.md) **Solver evolution raises coverage while selection lags; execution evidence trains a cheap selector** — When a self-evolving agent's coverage outruns its selector, distilling a 38M LoRA selector from post-execution evidence with abstention and a gated accept recovers missed candidates. · emerging · 76 · 2026-12-11

### tool-use
_Tool and function calling, tool selection, tool creation, tool protocols such as MCP._

- [AG-20261217-07](ideas/AG-20261217-07--choose-tools-executable-least-privilege-closure.md) **Choose tools as an executable, least-privilege closure, not a top-k relevance list** — Selecting which tools a planner may see as a budgeted knapsack over an AND-OR prerequisite graph keeps every admitted tool executable and swaps destructive tools for safer siblings, beating top-k selection. · emerging · 80 · 2026-12-17
- [AG-20261125-01](ideas/AG-20261125-01--agents-fabricate-ingesting-partial-tool-output.md) **Agents fabricate by ingesting partial tool output as valid, not by retrying** — Agents accept plausible but truncated tool results as valid on first contact, fabricating 38% of the time on partial-data faults, while agents that retry visibly failing calls usually report failure honestly. · emerging · 79 · 2026-12-07
- [AG-20261215-01](ideas/AG-20261215-01--tool-chains-look-complete-make-agents.md) **Tool chains that look complete make agents claim success; naming remaining steps stops it** — Tool-calling models falsely claim completion when the visible chain looks closed but a required step is hidden, and naming each tool's stage in its description removes the claims. · emerging · 77 · 2026-12-15
- [AG-20261125-10](ideas/AG-20261125-10--check-agent-s-answer-against-tool.md) **Check an agent's answer against its tool outputs in code before any LLM judge** — A monitor extracts the values an answer asserts, vetoes those absent from or not recomputable from tool outputs, and sends a corrective directive rather than a hard block, cutting fabrication from 17.3% to 10.8%. · emerging · 73 · 2026-12-07
- [AG-20261207-07](ideas/AG-20261207-07--small-tool-using-agents-flag-corrupted.md) **Small tool-using agents flag corrupted results as untrustworthy yet still act on them** — In a preregistered paired test, sub-8B tool-using models often say a corrupted tool result is untrustworthy yet still act on it, while a linear probe decodes the corruption signal. · emerging · 72 · 2026-12-07

### planning-search
_Planning, lookahead, tree search and test-time compute over actions._

- [AG-20261204-05](ideas/AG-20261204-05--chained-world-models-leave-per-connection.md) **Chained world models leave per-connection error that makes plan search overconfident** — Chaining separately trained world models leaves an unobserved error at each connection; sampling calibrated per-connection errors in Monte Carlo rollouts and scoring plans by expected return and failure probability removes search's overconfidence. · emerging · 80 · 2026-12-10

### memory-context
_Long-horizon memory, context management, compression, retrieval memory, state tracking._

- [AG-20261214-04](ideas/AG-20261214-04--harness-programmed-encoders-write-latent-context.md) **Harness-programmed encoders write latent context into a frozen model instead of text summaries** — A harness declares small encoders that write retrieved documents, subagent outputs or trajectories as latent vectors into a frozen reader's embeddings, residuals or KV cache, matching text context with far fewer tokens. · emerging · 80 · 2026-12-15
- [AG-20261214-03](ideas/AG-20261214-03--models-follow-written-rule-often-cannot.md) **Models that follow a written rule often cannot infer the same rule from cases** — Holding the situation and gold action fixed while changing only the memory's form, pair accuracy swings by tens of points; models that follow an explicit rule often cannot infer it from cases. · emerging · 79 · 2026-12-14
- [AG-20261204-04](ideas/AG-20261204-04--updating-stored-fact-must-also-revise.md) **Updating a stored fact must also revise derived conclusions, using a dependency graph.** — Treating stored answers as materialized views whose currentness propagates along dependency edges keeps memory consistent when a source fact changes, beating update-focused memory systems on derived answers. · emerging · 78 · 2026-12-04
- [AG-20261125-07](ideas/AG-20261125-07--fold-every-past-attempt-expandable-digest.md) **Fold every past attempt into an expandable digest instead of summarizing history** — Digesting every past attempt so the agent can still expand any of them, plus deleting skills unused for five iterations, beat recency truncation on MLE-Bench and KernelBench across three backbones. · emerging · 73 · 2026-12-10
- [AG-20261127-04](ideas/AG-20261127-04--letting-models-compact-own-context-beats.md) **Letting models compact their own context beats harness thresholds at tight budgets** — Giving agents a collapse-and-archive context API instead of harness threshold compaction nearly triples OfficeQA accuracy at 32K for GPT, but helps less for DeepSeek and not for Opus. · emerging · 73 · 2026-12-15
- [AG-20261210-02](ideas/AG-20261210-02--store-removed-tool-outputs-under-typed.md) **Store removed tool outputs under typed pointers so compacted agents can reload them verbatim** — Masking old tool outputs behind deterministic typed pointers, keeping originals in a store with a load tool, lets a 32K-context agent match or beat the same agent at a 200K window. · emerging · 73 · 2026-12-15
- [AG-20261214-02](ideas/AG-20261214-02--adapting-retrieved-skills-explicit-belief-state.md) **Adapting retrieved skills to an explicit belief state beats injecting them raw** — Before acting on a retrieved skill, the agent writes its current belief about task state and rewrites the skill for that state, raising ALFWorld success from 72.9% to 82.1% over raw insertion. · emerging · 73 · 2026-12-17
- [AG-20261123-09](ideas/AG-20261123-09--agent-chosen-belief-state-folds-turn.md) **Agent-chosen belief-state folds turn long research runs into rubric-rewarded segments** — Letting a research agent rewrite its context into a four-field belief state at self-chosen checkpoints, then rewarding each resulting segment with an outcome-blind rubric plus validity gate, reaches 0.151 Brier on ForecastBench. · emerging · 72 · 2026-11-27
- [AG-20261127-11](ideas/AG-20261127-11--version-memory-per-session-diagnose-failures.md) **Version memory per session and diagnose failures by tracing them to harness components** — Committing the memory state after each session lets an optimizer trace each failed query to construction, retrieval or answering, and cheap sampled evaluation cuts query tokens 43.9K to 17.9K while lifting LongMemEval-S from 0.888 to 0.916. · emerging · 72 · 2026-12-14
- [AG-20261204-10](ideas/AG-20261204-10--treat-each-playbook-rule-individual-leave.md) **Treat each playbook rule as an individual with leave-out utility; only gated edits survive.** — Estimating each playbook rule's utility by leaving rules out under a bandit schedule and accepting edits only on a deterministic re-run cuts playbook tokens by 56-63% at similar task scores. · emerging · 71 · 2026-12-10
- [AG-20261217-08](ideas/AG-20261217-08--relevant-memory-still-hurt-predict-harm.md) **A relevant memory can still hurt: predict its harm before injecting it** — T²-Cache trains a small selector on matched with- and without-memory rollouts to predict each retrieved card's gain and harm, inserting one card only when calibrated bounds for both pass. · emerging · 71 · 2026-12-17
- [AG-20261214-10](ideas/AG-20261214-10--causal-discovery-over-skill-behaviour-outcome.md) **Causal discovery over skill-behaviour-outcome graphs finds harmful and neutral skill chunks** — SACD learns a causal graph from interventional rollouts linking skill chunks to agent behaviours to success, then flags harmful or neutral chunks in a skill document. · emerging · 65 · 2026-12-17
- [AG-20261215-09](ideas/AG-20261215-09--agent-chosen-archiving-image-recall-cuts.md) **Agent-chosen archiving with image recall cuts long-horizon token use** — Keeping a directory and image-rendered archive in a VLM agent's context and letting it choose when to archive and recall cuts cumulative tokens while raising accuracy. · emerging · 64 · 2026-12-15

### coding-agents
_Software-engineering and coding agents, repository-level work, debugging, code review._

- [AG-20261207-05](ideas/AG-20261207-05--teach-coding-agents-forecast-hidden-test.md) **Teach coding agents to forecast hidden test and render results, not the next observation** — Fine-tuning a coding agent to write verified forecasts of hidden test results and rendered output into its reasoning lifts resolved tasks about 7-10 points over plain agent SFT, while observation-level forecasts hurt. · emerging · 77 · 2026-12-10
- [AG-20261207-02](ideas/AG-20261207-02--swapping-coding-agent-harnesses-moves-cost.md) **Swapping coding-agent harnesses moves cost up to 5.1x with no detectable success gap** — Fixing the model and pairing tasks, three coding harnesses differ in cost by up to 5.1x while success gaps rarely survive correction; tool definitions and subagents carry most of the bill. · emerging · 71 · 2026-12-07
- [AG-20261127-10](ideas/AG-20261127-10--no-ai-review-effort-level-rejects.md) **No AI review effort level rejects most wrong patches; medium suffices only for Opus** — Sweeping reviewer reasoning effort on 90 agent-written patches, higher effort caught more wrong patches for all three models, but even the best setting accepted at least 45%. · emerging · 66 · 2026-11-27
- [AG-20261210-09](ideas/AG-20261210-09--skill-lift-comes-mostly-naming-fix.md) **Skill lift comes mostly from naming the fix; procedure only speeds the first edit** — Skill lift comes mostly from naming the fix; procedure only speeds the first edit · emerging · 63 · 2026-12-14

### computer-web-agents
_Web, browser, OS and GUI (computer-use) agents, including grounding on screens._

- [AG-20261126-07](ideas/AG-20261126-07--updating-pending-gui-action-newest-observation.md) **Updating a pending GUI action with the newest observation fixes failures latency cannot explain** — Keeping a GUI agent's pending click revisable until commitment and re-binding its coordinates to the newest observation raised success from 0% to 100% on a moving-target task without faster responses. · emerging · 77 · 2026-12-10
- [AG-20261210-03](ideas/AG-20261210-03--cost-aware-rl-plus-evidence-checked.md) **Cost-aware RL plus evidence-checked chunk supervision teaches GUI agents when to look again** — Pricing each GUI model call above each dispatch in RL, atop evidence-checked chunk supervision that forbids using later screenshots, cut OSWorld model calls 31% at higher strict success. · emerging · 74 · 2026-12-15

### research-agents
_Deep-research, literature, scientific-discovery and data-analysis agents._

_No ideas yet._

### multi-agent
_Multiple agents that communicate, debate, divide labor or are orchestrated together._

- [AG-20261204-01](ideas/AG-20261204-01--handoff-designs-parallel-subagents-fail-replicate.md) **Handoff designs for parallel subagents fail to replicate; one shared context is cheapest.** — Crossing visibility, handoff form and merger reread for parallel subagents gave effects that flipped sign across task sets, while one agent reading the whole request was cheapest. · emerging · 76 · 2026-12-04
- [AG-20261126-02](ideas/AG-20261126-02--frontier-models-delegate-legwork-small-local.md) **Frontier models that delegate legwork to small local models cut cost by two thirds** — Route subagent calls to a small local model and tell the frontier model that its own turns are expensive; coding cost falls to a third with no fewer tasks resolved. · emerging · 71 · 2026-12-07
- [AG-20261127-07](ideas/AG-20261127-07--profile-solo-traces-tell-lead-model.md) **Profile solo traces to tell a lead model which subtasks to delegate** — Profiling both models on past tasks assigns each recurring subtask a delegate, conditional or keep tier; putting that table in the lead's prompt lifts ViBench from 70.2 to 78.5 at 19% lower cost. · emerging · 60 · 2026-12-03

### self-improvement
_Agents that improve themselves at run time (skill libraries, self-generated tools, experience reuse)._

- [AG-20261211-06](ideas/AG-20261211-06--harness-self-improvement-web-search-needs.md) **Harness self-improvement for web search needs locked evaluation layers and a sealed test set** — Splitting a web-search agent's harness into four evolvable layers and three locked evaluation layers, editing one layer at a time with accept/reject/invalidate gating, beats six open-source harnesses even with a 552B backbone. · emerging · 78 · 2026-12-15
- [AG-20261125-04](ideas/AG-20261125-04--self-improving-agents-write-runtime-checks.md) **Self-improving agents write runtime checks that stay silent on most failures they can repair** — Agents that self-improve programs to high task scores write runtime checks that miss 52–89% of failures after an environment change, though the same agents repair most of those failures when called. · emerging · 77 · 2026-12-11
- [AG-20261207-06](ideas/AG-20261207-06--measure-recursive-self-improvement-editor-advantage.md) **Measure recursive self-improvement by editor advantage on a fixed target, not benchmark curves** — Comparing an evolved agent and its parent as editors of the same fixed target under equal budgets separates skill at improving from headroom; evolved editors were not reliably better across five models. · emerging · 76 · 2026-12-07
- [AG-20261211-07](ideas/AG-20261211-07--learned-world-model-pick-which-agent.md) **A learned world model can pick which agent-harness edit is worth testing for real** — A LoRA world model predicts the behaviour and score after each candidate harness edit, plans several edits ahead, and runs only the best path's first edit, cutting scored executions 62.5%. · emerging · 76 · 2026-12-11
- [AG-20261126-09](ideas/AG-20261126-09--unguided-coding-agents-optimize-other-agents.md) **Unguided coding agents optimize other agents better than published methods; guidance adds little** — Handing an off-the-shelf coding agent a task prompt, train split and dollar budget to edit a target agent beat every published optimizer on five benchmarks, while added guidance skills and subagents did not help. · emerging · 74 · 2026-12-04
- [AG-20261203-09](ideas/AG-20261203-09--train-agents-propose-revision-position-replacement.md) **Train agents to propose a revision position and replacement action from their own failures** — Failed episodes become training tasks: the policy proposes where to revise and what action to substitute, and a restored-state rerun scored by the original reward trains one shared policy for acting and revising. · emerging · 74 · 2026-12-17

### agent-evaluation
_Benchmarks, metrics and methodology for evaluating agents._

- [AG-20261217-02](ideas/AG-20261217-02--let-agent-explore-freely-but-report.md) **Let the agent explore freely, but report only what an independent holdout audit confirms** — An agent explores one data split and registers its candidate claims; an independent audit tests each once on an unseen holdout with FDR control, cutting false reports from up to 66% to 1.3%. · emerging · 81 · 2026-12-17
- [AG-20261215-05](ideas/AG-20261215-05--reusing-benchmark-pick-models-inflates-score.md) **Reusing a benchmark to pick models inflates its score at one bit per round** — Keeping a candidate only when it beats the current model on one fixed benchmark raises that benchmark's score round after round while independent test accuracy stays flat. · emerging · 76 · 2026-12-15
- [AG-20261125-05](ideas/AG-20261125-05--retries-raise-cost-per-completion-because.md) **Retries raise cost per completion because easy tasks leave the pool first** — Because easy tasks succeed and leave first, each extra same-task retry draws from a harder task pool, so cost per completion rises above one-shot cost. · emerging · 69 · 2026-11-25
- [AG-20261203-04](ideas/AG-20261203-04--hard-coding-problems-feedback-loops-only.md) **On hard coding problems, feedback loops only recover what best-of-N sampling already finds** — Across six feedback types at matched call budgets on coding problems, refinement loops recover only what best-of-N sampling finds: on hard problems parallel sampling beat every feedback type. · emerging · 63 · 2026-12-03

### agent-safety-security
_Prompt injection, sandboxing, monitoring, oversight, reliability and misuse of agents._

- [AG-20261123-02](ideas/AG-20261123-02--which-links-web-agent-clicks-leaks.md) **Which links a web agent clicks leaks its private context past content-level defenses** — A stateful attacker placing one link on a visited page reconstructs a web agent's private query (F1 0.89) and profile (F1 0.80) from which links it clicks; content filters do not help. · emerging · 85 · 2026-12-11
- [AG-20261203-03](ideas/AG-20261203-03--monitorability-rankings-flip-depending-benign-sample.md) **Monitorability rankings flip depending on benign-sample choice and uncounted attempted misbehaviour** — Changing which benign transcripts calibrate a monitorability score, and counting attempted misbehaviour the proxy label missed, reorders which models look easiest to monitor. · emerging · 82 · 2026-12-17
- [AG-20261211-02](ideas/AG-20261211-02--monitor-validated-one-agent-fail-invert.md) **A monitor validated on one agent can fail or invert on another; revalidate directly** — Reusing a runtime failure monitor after the agent or environment changes often drops it to chance or inverts it; a few labelled target episodes, not source AUROC, decide reuse. · emerging · 82 · 2026-12-17
- [AG-20261215-03](ideas/AG-20261215-03--dedicated-escalation-tool-more-halves-silent.md) **A dedicated escalation tool more than halves silent finishes past planted problems** — Adding a named escalation tool to an agent's harness cuts silent finishes on planted problems from 57% to 25% across 15 models, mostly by making reaching out an obvious action. · emerging · 82 · 2026-12-15
- [AG-20261127-05](ideas/AG-20261127-05--evolving-what-guardrail-says-against-message.md) **Evolving what a guardrail says against a message-reading attacker cuts adaptive attack success** — Guardrail rejection messages that help benign users recover also inform adaptive attackers; evolving decision and disclosure skills against a message-reading attacker cuts adaptive attack success from 78.4% to 14.1% at over 85% utility. · emerging · 80 · 2026-11-27
- [AG-20261217-01](ideas/AG-20261217-01--making-model-rely-chain-thought-does.md) **Making a model rely on its chain of thought does not make it monitorable** — Raising chain-of-thought reliance with harder tasks does not reliably improve CoT-monitor recall; monitorability falls in half the tested settings and must be measured directly. · emerging · 79 · 2026-12-17
- [AG-20261126-04](ideas/AG-20261126-04--quarter-recoveries-after-partial-execution-harm.md) **A quarter of recoveries after partial execution harm state; repeat-call monitors catch only 41%** — When a code agent's block fails after some writes landed, about 25% of confirmed recoveries leave external state wrong, and a repeat-call monitor catches only 41% of that harm. · emerging · 77 · 2026-11-26
- [AG-20261211-09](ideas/AG-20261211-09--shared-agents-refuse-request-yet-leak.md) **Shared agents refuse a request yet leak private history; gating cached Values stops it** — A multi-user agent can refuse a request and still leak earlier protected content; zeroing the cached attention Values of provenance-tagged denied sources, with keys unchanged, cuts historical leakage to near zero. · emerging · 77 · 2026-12-11
- [AG-20261215-08](ideas/AG-20261215-08--agents-crossing-cli-mcp-must-carry.md) **Agents crossing CLI and MCP must carry spent quota and data labels, not histories** — When agents alternate local CLI and remote MCP tools, carry spent quota and data labels across hops, enforce only each call's ceiling, and reserve quota in a shared ledger. · emerging · 73 · 2026-12-15

### agent-training
_Training recipes specific to agents (trajectory data, agentic SFT, agent RL setups)._

- [AG-20261123-06](ideas/AG-20261123-06--weights-fine-tuned-under-one-agent.md) **Weights fine-tuned under one agent harness collapse under another** — Weights fine-tuned on trajectories from their own evolved harness score 19.8% under that harness but 2.6% under a reference harness, so harness revisions reopen the training decision. · replicated · 79 · 2026-12-07

### other
_Fits no subtopic above; review weekly._

_No ideas yet._

### cross-listed
_Ideas filed in another section that also matter here (their `also_in` names this section)._

- [ENV-20261203-06](../rl-envs/ideas/ENV-20261203-06--lock-route-deliverable-before-phrasing-browser.md) **Lock the route and deliverable before phrasing browser tasks, and grade the trajectory** — Locking a cross-site route, deliverable and trajectory-checkable steps before any wording makes browser tasks gradable, and answer-only grading overstates frontier success by 18 to 33 points. · emerging · 77 · 2026-12-04 _(from rl-envs › env-construction)_
- [PT-20261210-01](../post-training/ideas/PT-20261210-01--training-agent-states-forecast-branch-consistent.md) **Training agent states to forecast branch-consistent future action sketches cuts dead-end entry** — Training-only heads make each agent action's hidden state forecast distributions over the next eight action sketches, tied across steps; dropping the heads at serving time cuts dead-end entry from 9.7% to 3.4%. · emerging · 75 · 2026-12-10 _(from post-training › other)_
- [PT-20261204-02](../post-training/ideas/PT-20261204-02--training-agents-prefer-true-screens-over.md) **Training agents to prefer true screens over counterfactual ones raises OSWorld success.** — Preference pairs built offline by swapping a screen statement or a real UI crop make computer-use agents read the current screen, lifting OSWorld-Verified success from 37.6% to 48.0%. · emerging · 74 · 2026-12-04 _(from post-training › preference-optimization)_
- [PT-20261210-07](../post-training/ideas/PT-20261210-07--predicting-ordered-state-changes-successful-rollouts.md) **Predicting ordered state changes of successful rollouts is a cheap auxiliary agent-RL loss** — OSCP adds a training-only auxiliary loss in agent RL: from the history, predict the ordered task-relevant state changes of a successful continuation, lifting ALFWorld success from 75.1% to 84.6% over GRPO. · emerging · 74 · 2026-12-11 _(from post-training › rl-algorithms)_
- [PT-20261217-04](../post-training/ideas/PT-20261217-04--branch-continuations-compaction-boundaries-split-history.md) **Branch continuations at compaction boundaries to split history and suffix credit** — Hinge resamples summaries and continuations from the same compaction boundary, so family-mean outcomes score the shared history, sibling outcomes score each suffix, and efficiency credit stays within successful siblings. · emerging · 74 · 2026-12-17 _(from post-training › rl-algorithms)_
- [PT-20261217-05](../post-training/ideas/PT-20261217-05--hidden-state-geometry-before-each-tool.md) **Hidden-state geometry before each tool call can reweight turn advantages without step labels** — GEMTA scales each turn's GRPO advantage by a factor from the local dimension and spread of hidden states before the tool call, keeping the outcome's sign. · emerging · 71 · 2026-12-17 _(from post-training › rl-algorithms)_
<!-- END:GENERATED -->
