---
id: AG-20261204-01
title: Handoff designs for parallel subagents fail to replicate; one shared context is cheapest.
tldr: Crossing visibility, handoff form and merger reread for parallel subagents gave effects that flipped sign across task sets, while one agent reading the whole request was cheapest.
section: agents
also_in: []
subtopic: multi-agent
type: finding
tags: [agent-evaluation, statistical-power, harness-coupling, cost-reduction, benchmark-quality]
aliases: [joint hard conformance, handoff interface replication, single-context baseline, preregistered handoff study]
status: emerging
scores: {actionability: 4, evidence: 5, generality: 3, leverage: 4, novelty: 3, surprise: 4}
power: 76
evidence: A
first_seen: '2026-12-04'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.04274', title: 'What Survives Preregistered Testing in Multi-Agent Handoffs?', role: origin}
related:
- {id: AG-20261126-02, rel: alternative-to}
- {id: AG-20261126-09, rel: combines-with}
- {id: AG-20261225-12, rel: alternative-to}
- {id: AG-20261231-06, rel: alternative-to}
superseded_by: null
---

## Summary

Orchestrator-plus-subagent designs are the default for agent products, and teams tune them with small A/B tests on what subagents see, whether they return free-text summaries or structured records, and whether the merger rereads the original request. This study crossed those three interface factors on conditional-requirement workflows at 1k to 16k tokens, scored merged plans exactly against a finite specification in code with no LLM judge, and preregistered seven layers over more than 8,000 workflows and nine models. The first confirmatory layer found structured handoffs beating summaries by 17.0 points, but once summaries were genuine an extension layer found summaries ahead by 7.6 points (p=0.009); pooled on fresh task roots, brief-over-full visibility was -1.4 (not significant, I²=86%) and structured-over-summary +6.5 (not significant, I²=87%). At a ±10-point margin, all four primary contrasts were equivalent for GPT-6.1-sol, GPT-6.1-terra and gpt-oss-20b and the three interface contrasts were equivalent for Gemma-4-12B, while GLM-4.7-Flash differed in ways the authors trace to 18.1% of reread workflows hitting the output-length limit. A single-context control was the cheapest arm in every model family and never dominated on the conformance-versus-whole-workflow-token frontier, costing under a fifth of any parallel design with GPT-6.1. Use it before adopting a parallel handoff design for requests with conditional or global constraints, because the effects come from the test harness as often as from the design. Caveats: tasks are synthetic conditional-requirement workflows, small open models carry most of the layers, and the frontier replication used a single wide ±10-point margin.

## Detail

### Problem

Orchestrator-plus-subagents designs are now the default for agent products, and teams tune them with small A/B tests: show subagents the full request or a brief, ask for summaries or JSON, make the merger reread the request. The failure that matters is a *conditional* requirement, for example "a one-week delivery delay is fine, or a packaging change is fine, but not both". Each subagent's piece passes its own check, yet the merged plan breaks the rule, so the plan is accepted but wrong. If the interface tweaks that supposedly prevent this do not replicate, teams are paying for parallelism and tuning effort that buys nothing, and they may ship a design whose measured win came from the test harness.

### Mechanism

**Handoff.** The message an orchestrator or subagent passes onward: a free-text *summary* or a structured *record* (typed fields).

**Visibility.** Whether a subagent sees the full user request or only a brief written by the orchestrator.

**Reread.** Whether the merging step is given the original request again, or only the subagents' outputs.

**Conformance (joint hard conformance).** Here, the share of workflows whose final merged plan satisfies every conditional requirement in a finite specification. It is scored exactly by code, with no LLM judge.

**Preregistration.** Analysis plan and scoring code hash-frozen (SHA-256) before the first test-model call.

**Equivalence test (TOST).** A test that tries to show two conditions are the same within a margin (here $\pm 10$ points), instead of merely failing to find a difference.

**$I^2$.** The share of variation across task sets that is real heterogeneity rather than sampling noise. A high value (here 86-87%) means the effect depends on which task set you use.

The study crosses three interface factors on workflows with conditional requirements and declared distractors, at nominal request lengths of 1k to 16k tokens:

1. **Visibility:** subagents see the full request, or only an orchestrator-written brief.
2. **Form:** subagents return free-text summaries or structured records. A typed-graph form was piloted but not carried into confirmatory runs.
3. **Reread:** the merger does or does not see the original request.

Outcomes are scored exactly against a finite specification, and every model call is counted in a whole-workflow token cost. The confirmatory banks use six structural lineages and three domains that never appear in development. The work then proceeds in frozen layers:

- v3 (confirmatory, Qwen3-8B and Llama-3.1-8B, 1,224 workflows) and a disclosed, pilot-informed fix to the output format.
- v4 sensitivity; v5 uncut factorial with genuine summaries, a larger model, and a checklist method.
- v6 and v7: replications on two independent sets of 36 fresh roots, with a random-effects meta-analysis.
- v8: a single-context control. v9: the confirmatory core on five new models with equivalence tests.

Each interface contrast is repeated on *fresh* task roots and then bounded with equivalence tests, so a null can be told from an underpowered miss.

### Why it works

The authors' explanation is about measurement. In the first layer, Qwen3's "summary" workers had returned bare assignments, which made summaries look bad; with genuine summaries the sign reversed. One commercial model's visibility and checklist effects came entirely from an orchestrator that sometimes answered instead of delegating. After those artifacts are removed, what remains is dependence on the task set: effects of visibility and form are heterogeneous across root sets.

My read: a conditional requirement is a *global* constraint, and splitting the request moves it through a lossy channel whose loss depends on how each task spreads the constraint across parts. One context avoids the channel. The paper does not test this mechanism.

### Evidence

**Setup.** Seven preregistered layers (v3-v9), more than 8,000 workflows, nine models in total, scored exactly with no LLM judge.

**Artifacts.** In the confirmatory layer structured handoffs beat summaries by 17 points (+17.0), but with genuine summaries in the extension layer summaries beat structured handoffs by 7.6 points ($p=0.009$). Brief-over-full visibility came out at -9.7 (contrary to prediction) and shrank to -4.2 for Llama when truncation was reduced.

**Fresh roots (Qwen3-8B).** Brief over full visibility: -19.8 in v6, -2.1 (n.s.) in v7, pooled -1.4 (n.s., $I^2=86\%$). Structured over summary: +11.5 in v6, +21.5 in v7, pooled +6.5 (n.s., $I^2=87\%$). Rereading at merge: +11.2 in a fixed-handoff replay, +5.6 in the uncut factorial (Holm $p=0.028$), then +2.4 ($p=0.44$) on fresh roots; pooled +3.9, not significant (Holm $p=0.47$, $I^2=0\%$).

**Replication on five new models (v9).** With a $\pm 10$-point margin, all four primary contrasts were equivalent for GPT-6.1-sol, GPT-6.1-terra and gpt-oss-20b, and the three interface contrasts were equivalent for Gemma-4-12B. GLM-4.7-Flash differed (single context minus the full-visibility, structured, reread cell: +16.7; full minus brief visibility: -13.9), and the authors trace both to 18.1% of reread workflows hitting the output-length limit.

**Single context.** It was the cheapest arm in every family and never dominated on the conformance-versus-whole-workflow-token frontier. With GPT-6.1 it cost under a fifth of any parallel design. Against the best parallel cell its conformance differed by -15.3 points in v6 (significantly lower) and -13.9 in v7 (not distinguishable).

### Limitations and open questions

**Stated by the authors:** the preregistered plans are not on a public registry; some analysis scripts (v3) were written after collection; one reading of the preregistration treats a key test as confirmatory only under one interpretation.

**Not tested:** tasks are synthetic conditional-requirement workflows with exact specifications, small open models carry most of the layers, and the frontier replication used a single margin of $\pm 10$ points, which is wide. Real products have tool-use, long-running state and partial failures the tasks do not model.

My read: "no effect that replicates" does not mean "no effect anywhere". The right takeaway is that a handoff design needs a multi-task-set check before it is trusted, not that parallel agents never help (for example, when subtasks need different tools or contexts that do not fit in one window).

### How to apply

**When:** before adopting an orchestrator-subagent design for requests with conditional or global constraints.

**Steps:**

1. Build the single-context baseline first: one agent reads the whole request and produces the plan.
2. Write requirement checks that score the merged output exactly (a spec you can test in code), not an LLM judge.
3. Compare designs on at least two independently generated task sets, and track whole-workflow tokens, including every orchestrator and merger call.
4. Check for instrument problems before believing a gain: empty or degenerate summaries, an orchestrator that answers rather than delegates, output-length truncation.
5. If you keep a parallel design, make the merger reread the original request (the only consistently positive, though not significant, effect, +3.9 pooled).

**Pitfalls:** do not tune on one task set; do not count only subagent tokens.

**Smallest experiment:** take 50 requests with a known conditional rule, run your current orchestrator and a single-context agent, score rule violations exactly, and compare violations per dollar.

Assessment: Adopt now. Make the single-context baseline the default and require multi-task-set evidence before paying for parallel handoffs.

### Connections

Concurrent work (cited by the authors) shows requirements get lost at agent boundaries; this paper's contribution is a replication-first methodology on a narrow question, plus an explicit quantification of how much of the "effect" was instrument error. Most multi-agent papers report a gain from a design on one task set; this one shows the same design flipping sign across task sets and bounds the effect with equivalence tests. The strong single-context baseline is the practical result.

**Connections.** It pairs with idea 4 (DUNE): both are about requirements or facts going stale across a boundary, but DUNE adds structure to fix it while this study finds that structure in the handoff did not reliably help. It also argues for the skeptical posture behind idea 10 (RACE), where only one of three gains is statistically clear.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [What Survives Preregistered Testing in Multi-Agent Handoffs?](https://arxiv.org/abs/2612.04274) — Seven preregistered layers over more than 8,000 workflows and nine models found handoff interface effects that flipped sign across task sets (structured over summary +17.0 in v3, then summaries ahead by 7.6 with genuine summaries, p=0.009; pooled -1.4 and +6.5 with I²=86-87%) and equivalent contrasts for most new models at a ±10-point margin, while a single-context control was the cheapest arm for every model and lost only 15.3 points of conformance in v6.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to AG-20261231-06.
- 2026-12-25: +relation alternative-to AG-20261225-12.
- 2026-12-04: created from bulletin 2026-12-04 (#1).
