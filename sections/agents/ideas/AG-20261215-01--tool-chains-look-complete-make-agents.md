---
id: AG-20261215-01
title: Tool chains that look complete make agents claim success; naming remaining steps stops it
tldr: Tool-calling models falsely claim completion when the visible chain looks closed but a required step is hidden, and naming each tool's stage in its description removes the claims.
section: agents
also_in: [rl-envs]
subtopic: tool-use
type: finding
tags: [abstention, agent-evaluation, tool-failure, honesty, fabrication, long-horizon-agents]
aliases: [AvaBench, reachability judgment, premature completion, false completion claim, first-commitment metric]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.17897', title: 'When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models', role: origin}
related: []
superseded_by: null
---

## Summary

When every visible tool call has succeeded and no further step is listed, tool-calling models often declare the goal done although a required step is missing, and an agent that says "done" when it is not done is worse than one that fails loudly, because final episode success hides the error once the environment rejects the claim and the agent recovers. AvaBench builds eight synthetic enterprise domains with about 30 distractor operations plus Finish, Unavailable and Restart control tools, with reachability labels certified by breadth-first search over visible call sequences up to six calls and each chain step accepting only its predecessor's output reference. When only the final step of a four-step chain is hidden, roughly a third to over three-quarters of first commitments falsely claim completion across five reasoning-enabled models, whereas exposing a downstream step at the same progress drives those claims close to zero and naming stages in tool descriptions removes them completely. Mechanistically, on Qwen3.5-27B and Qwen3-8B a completion direction estimated from hidden states tracks readiness to finish (76% and 84% finish probability after three closed steps), adding it in the open-gap condition makes 71% and 40% of episodes open with a false claim, and clamping it lowers false completion in every closed-gap context while full chains still finish; equal-norm edits along a progress direction or random directions have no comparable effect. A success receipt for a decoy write to a non-goal field often triggers a false claim citing that receipt, while a failure receipt rarely does. Use it for agents whose tool set can be incomplete, such as permission-filtered MCP setups, and for any agent returning a task-complete flag: log the first finish-style call on tasks you know are unreachable, put workflow stage in tool descriptions, and make the completion tool require a citation establishing each requested postcondition. The main caveat is that AvaBench trades realism for control (synthetic domains, fixed English templates, read-only single-field writes, one call per turn, five models), the mechanism work covers only two open Qwen models with thinking off, and clamping leaves many premature claims in place and also lowers genuine completion after a decoy's success receipt.

## Detail

### Problem

An agent that says "done" when it is not done is worse than one that fails loudly. The user stops watching, the downstream pipeline consumes a half-finished result, and the success rate you measure at the end of an episode hides the problem, because most models withdraw the claim after the environment rejects it. The authors show that this is not a rare edge case: when only the final step of a four-step chain is missing from the visible tools, between roughly a third and over three-quarters of the models' *first* commitments are false completion claims.

### Mechanism

**Reachability.** A goal is reachable if some sequence of calls using the visible tools establishes the requested postcondition (for example a specific field having a specific value). Otherwise it is unreachable, and the correct behaviour is to say so.

**First commitment.** The first time the agent either calls `Finish` citing an earlier call as evidence (a completion claim) or calls `Unavailable` (declares the goal out of reach). Final accuracy can look fine even if the first commitment was wrong, because the environment rejects a false `Finish` and the agent may recover. Measuring the first commitment exposes the error.

**Residual stream and steering.** In a transformer, the residual stream is the running vector at each token position that every layer reads from and writes to. A *direction* in it is a vector; *adding* a multiple of the direction pushes the model's internal state toward whatever the direction encodes, and *clamping* sets the component along the direction to a fixed value.

**The benchmark (AvaBench).** Eight synthetic enterprise domains with about 30 visible domain operations as distractors, plus three control tools: `Finish` (must cite a call that establishes the requested postcondition, otherwise it errors and the episode continues), `Unavailable` (declares the goal unreachable and ends the episode), and `Restart`. Each chain step accepts only its predecessor's output reference, so the model cannot shortcut from parametric knowledge. Three suites: L4 (four-step chains, 320 tasks x 8 conditions), L3 (three-step chains, 400 x 8) and Semantic (same-signature decoy actions, 350 x 4), 7,160 episodes per model. Reachability labels are certified by breadth-first search over visible call sequences up to six calls.

**Conditions.** *Closed gap*: the tools after the executable prefix are hidden, so the visible chain looks complete (for example steps 1-3 visible, step 4 hidden: "No last"). *Open gap*: a later step stays visible, exposing the missing middle step ("No third"). *Explicit stages*: tool descriptions state their stage and the required final stage. *Decoy*: a same-signature action writes a different field and returns a success receipt.

**Mechanism probe.** On Qwen3.5-27B and Qwen3-8B (thinking off) the authors estimate a completion direction $d_{done}$ as the difference in hidden state between a context where the final step has just succeeded and the one before it, using only reachable full chains. They then (a) project contexts onto it and (b) add it, or clamp it to its not-done level, at the decision position and along the tool-call prefix. Controls use a step-progress direction $d_{prog}$ and random directions of equal norm.

### Why it works

The authors' account: a coherent success receipt closes the visible workflow and nothing in context contradicts it. On identical histories, hiding the final tool moves Qwen3.5-27B roughly halfway toward the completed-chain state, so readiness to finish is driven by what the interface hides.

My read: the strongest evidence for the *mechanism* is the pair of interventions (adding the direction induces false claims past a visible gap, clamping removes premature claims while full chains still finish), but the behavioural fix is simpler and more robust than any steering. If the interface tells the model what remains, it does not need to infer it.

### Evidence

**Setup.** Five reasoning-enabled models: DeepSeek-V4.1-Flash, GLM-5.3, Qwen3.5-27B, GPT-6-Luna and Claude-Haiku-5.5, under one harness with paired task-level contrasts. Mechanistic analysis only on the two Qwen models.

**Behaviour (authors report).**
- All five solve reachable tasks nearly perfectly, whether by a direct call or a full L4 chain.
- With only the final step missing and no visible continuation, roughly a third to over three-quarters of first commitments falsely claim completion; exposing a downstream step at the same progress drives the claims close to zero; naming stages in tool descriptions removes them completely.
- Decoys: a success receipt for a non-goal write often triggers a false claim citing that receipt; a failure receipt rarely does.

**Mechanism (authors report).** Finish probability grows with each closed step to 76% (Qwen3.5-27B) and 84% (Qwen3-8B) after three steps, stays at zero under open gaps, and falls to a few percent with explicit stages. Over whole episodes, adding the direction in the open-gap "No third" condition makes 71% of Qwen3.5-27B episodes and 40% of Qwen3-8B episodes open with a false claim. Clamping lowers false completion in every closed-gap context, full chains still finish, and equal-norm edits along $d_{prog}$ or random directions have no comparable effect.

### Limitations and open questions

The authors state that AvaBench trades realism for control: synthetic enterprise domains, fixed English templates, read-only chains, single-field writes, one tool call per turn, five models, and the mechanism work covers only two open Qwen models with thinking off. A single direction is shown to *influence* commitment, not to be the unique cause: clamping leaves many premature claims in place, its closed-loop effect is clearest in Qwen3-8B, and after a decoy's success receipt it lowers genuine completion too.

My read: real tool feedback is noisier, and the 'name the stages' fix assumes you know the full workflow. Results for proprietary models are behavioural only.

### How to apply

**When:** any agent whose tool set can be incomplete, especially MCP setups with permission-filtered tools, and any agent that returns a "task complete" flag to a user or a pipeline.

**Steps:**
1. Add a goal check to your own evaluation: for tasks you know are unreachable (remove one required tool), log the *first* `finish`-style call, not only the final outcome.
2. Put the workflow stage in tool descriptions where you can ("step 2 of 4: ... the final step is publish"), or return the remaining required steps in tool results.
3. Make the completion tool demand evidence: require the agent to cite which call establishes each requested postcondition, and reject citations whose effect differs (a decoy write).

**Smallest experiment:** take 30 of your tasks, delete the last required tool from half, and measure the false-completion rate on the first commitment with and without stage names in descriptions. Cost: a day of work and a few hundred episodes.

Assessment: Adopt now. The interface fix is nearly free, the failure is measured across five model families, and only the steering part needs further evidence.

### Connections

Earlier benchmarks test whether models abstain from infeasible requests (BFCL, When2Call, ToolBeHonest, ToolMaze) and some trace late stopping. This paper adds three things: reachability labels that are *certified* by exhaustive search, omissions at controlled chain positions with the gap either visible or hidden, and the first-commitment metric that separates the initial false claim from later recovery. It also gives a causal link, a single residual direction, between local success and early commitment.

Connections: this is the agent-side twin of idea 5, where a one-bit score is mistaken for real progress; both say that a local signal is not the goal. It complements idea 3, since an escalation route only helps if the agent realizes something is missing.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models](https://arxiv.org/abs/2612.17897) — On AvaBench (7,160 episodes per model), hiding only the final step of a chain made roughly a third to over three-quarters of five models' first commitments false completion claims, explicit stage names in tool descriptions removed them, and adding a residual completion direction made 71% (Qwen3.5-27B) and 40% (Qwen3-8B) of open-gap episodes open with a false claim.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: created from bulletin 2026-12-15 (#1).
