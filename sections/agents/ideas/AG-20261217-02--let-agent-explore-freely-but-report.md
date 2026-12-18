---
id: AG-20261217-02
title: Let the agent explore freely, but report only what an independent holdout audit confirms
tldr: An agent explores one data split and registers its candidate claims; an independent audit tests each once on an unseen holdout with FDR control, cutting false reports from up to 66% to 1.3%.
section: agents
also_in: []
subtopic: agent-evaluation
type: recipe
tags: [agent-evaluation, statistical-power, verifier, information-flow, access-control]
aliases: [Audited Discovery, holdout audit for agent claims, FDR-controlled agent auditing, Benjamini-Yekutieli claim audit]
status: emerging
scores: {novelty: 3, leverage: 4, evidence: 5, generality: 4, actionability: 5, surprise: 4}
power: 81
evidence: A
first_seen: '2026-12-17'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.23740', title: Controlling False Discoveries via Auditing Scientific Agents, role: origin}
related:
- {id: AG-20261218-11, rel: alternative-to}
superseded_by: null
---

## Summary

Discovery agents can test hundreds of hypotheses on one dataset while also deciding what to report, and across five agent systems in environments with known truth, 18-66% of reported claims were false. Audited Discovery splits the data: the agent explores freely on an exploration split and registers a fixed list of structured candidate claims, then an independent step tests each claim exactly once on a holdout the agent never saw, applying Benjamini-Yekutieli at q = 0.05 across all candidates, including those the agent chose not to report. Because the list is fixed before the holdout is read, the reported set's FDR is bounded by q however the agent explored, and the audit sits on top of any agent with no re-run of exploration. In the authors' tests, Claude Code with Opus reported 17.9 ± 3.8% false discoveries unaudited versus 0.49 ± 0.11% audited, and with Sonnet 44.8 ± 4.1% versus 0.46 ± 0.09%, with the audit staying at or below 1.3% across all agents. Ablations show both ingredients are needed, and giving the agent holdout access breaks the control (72% false discoveries for Claude Code with Opus on clustered data against 25% with the holdout withheld). On real neuroscience data, blinded experts judged 57% of audit-retained claims real against 21% of claims that passed only an individual holdout test. Use it for any agent that mines a dataset or experiment log and announces findings people will act on; the main caveats are that splitting costs power, the audit certifies statistical validity rather than scientific interest, and real data with clustering or time order can quietly invalidate the holdout.

## Detail

### Problem

A discovery agent can test hundreds of hypotheses on one dataset. When the same agent also decides what to report, every extra hypothesis is another chance for a false claim to look good. The authors measured this on five agent systems in environments where the true answer is known: although the agents found many true candidates, 18-66% of what they reported was false.

The cost lands on the human who has to verify each claim. The same pattern applies to any agent that searches widely and then announces its best findings: ablation-hunting agents, auto-research loops, A/B-test miners.

### Mechanism

**False discovery rate (FDR):** the expected fraction of reported claims that are false. Controlling FDR at $q = 0.05$ means about 5% of reports are wrong on average.

**Multiplicity:** if you test 200 hypotheses at $p \le 0.05$, about 10 false ones pass by chance even if none is real.

**Holdout validity:** a $p$-value is only valid if the test data was not used to choose the hypothesis. Data the agent has already explored, or a holdout it checks repeatedly, gives optimistic $p$-values.

**Benjamini-Yekutieli (BY):** a standard procedure that controls FDR at level $q$ under arbitrary dependence among tests. It takes a list of $p$-values and returns which hypotheses to accept.

The protocol decouples two jobs that monolithic agents combine.

1. **Split the data** into an exploration split $\mathcal{D}_{\mathrm{exp}}$ and a holdout $\mathcal{D}_{\mathrm{audit}}$ withheld from the agent. No holdout evidence is ever returned to the agent.
2. **Explore.** The agent works freely on $\mathcal{D}_{\mathrm{exp}}$ and registers a fixed candidate list $\mathcal{C} = A(\mathcal{D}_{\mathrm{exp}})$ as structured claims (hypothesis plus analysis choices explicit enough to test).
3. **Audit.** An independent step tests each candidate exactly once on $\mathcal{D}_{\mathrm{audit}}$ with a prespecified test, then applies BY at $q = 0.05$ to the $p$-values of all candidates, including ones the agent chose not to report. The reported set is $\mathcal{R} = V_q(\mathcal{C}; \mathcal{D}_{\mathrm{audit}})$.

Because the list is fixed before the holdout is read, the FDR of $\mathcal{R}$ is at most $q$ whenever the tests are valid, however the agent explored. The audit works on top of any agent, with no change to the agent and no re-run of exploration.

The evaluation uses synthetic simulations and "plasmodes" (planted relationships in resampled real data from four scientific domains), so an oracle labels each claim true or false. The five agents are ShinkaEvolve, AutoDiscovery, Antigravity, and Claude Code at two model sizes.

### Why it works

Two separate defects are removed. The agent's own selection of what to report favours claims with small exploration $p$-values, and many false candidates have such values. Fixing the candidate list first means the holdout test is not adapted to the data, and testing every candidate once and correcting across all of them handles multiplicity.

The ablation in Table 2 shows that both ingredients are needed: correction on exploration evidence cannot repair evidence the agent selected for small $p$-values, while valid holdout tests without correction admit false candidates that pass by chance. The authors also show that giving the agent access to the holdout breaks the control. In one setting, Claude Code (Opus), given a holdout on clustered data, reported 72% false discoveries against 25% with the holdout withheld (Appendix E.6). My read: this is the classic garden-of-forking-paths problem, and the contribution is packaging the standard remedy so that it composes with arbitrary agents.

### Evidence

**Setup.** Five agents, 117 runs per configuration (39 for AutoDiscovery and for ShinkaEvolve on Gemini), BY at $q = 0.05$, means with 95% bootstrap intervals.

**Reporting FDR, Table 1.** Agents' own reports versus audited: Claude Code with Claude Opus 5.5, 17.9 $\pm$ 3.8% versus 0.49 $\pm$ 0.11%; Claude Code with Claude Sonnet 5, 44.8 $\pm$ 4.1% versus 0.46 $\pm$ 0.09%. Agents' own reports exceeded 5% FDR in every configuration; the audit stayed below 0.6% there, and the abstract states at most 1.3% across all agents.

**Yield at matched FDR (Figure 4a).** At no more than 5% achieved FDR, Opus reports 84.8 true discoveries per run with the audit, 69.0 with BY applied to exploration evidence, and 31.3 with its own ranking. The other agents' own rankings never reached 5% FDR. Against the agents' own unconstrained reports, the audit gives 63% more true discoveries for one agent but 5.5-35% fewer for the other four, so the audit is a reliability trade, not a free gain.

**Real data.** On neuroscience data, blinded experts judged 57% of audit-retained claims real, against 21% of claims that passed only an individual holdout test (Section 5.4).

**Baseline note.** POPPER, an agent that designs its own validation tests, failed to control FDR even with e-BH because its tests can be invalid (Table 3).

### Limitations and open questions

The guarantee rests on valid tests and a holdout the agent cannot see. Splitting data costs power; a small holdout keeps FDR controlled but confirms fewer true claims (Appendix E.5). Claims need to be structured so the audit can test them; extending to causal claims is future work. A first experiment suggests the audit also holds for free-form claims tested with agent code (Appendix E.7). The audit certifies statistical validity only: scientific interest showed no consistent ordering by audit outcome in the expert study.

My read: the environments are synthetic or semi-synthetic, and real deployments have dependence between data splits (clustered or time-ordered data) that can quietly invalidate the holdout.

### How to apply

**When to reach for it:** any agent that mines a dataset or experiment log and produces claims that people will act on.

1. Split the data before the agent sees it; make splits respect clustering (by subject, site or time).
2. Make the agent output claims in a fixed schema: variables, direction, test.
3. Run the prespecified test once per claim on the holdout, apply BY or BH at $q = 0.05$ across all candidates.
4. Report only the survivors; keep the rest as leads.

**Pitfalls:** never show audit results back to the agent in the same session; never let it re-register after seeing the holdout.

**Smallest experiment:** plant a few known effects in resampled data, run your agent and compare false-report rates and true-discovery counts with and without the audit. A week at most.

Assessment: Adopt now. It is an agent-agnostic, cheap, statistically grounded guardrail, and the main trade-off (fewer reports for some agents) is measured and stated.

### Connections

The closest prior work is agents that gate claims with statistical tests inside the exploration loop (named in the paper as Sen Gupta et al., 2026 and Zhao et al., 2026) and the genomics practice of screening then confirming on independent data. What differs is the strict separation: a fixed candidate list, a holdout the agent never touches, one test per candidate and FDR control over the full list. The reusable-holdout idea of Dwork et al. (2015) is named as future work.

**Connections:** Idea 1 makes the same point about monitoring: the party being checked should not control the evidence used to check it. Idea 3 is a parallel finding that internal self-assessment signals are weaker than they are assumed to be.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [Controlling False Discoveries via Auditing Scientific Agents](https://arxiv.org/abs/2612.23740) — Across five agents, auditing a fixed candidate list once on an unseen holdout with Benjamini-Yekutieli at q=0.05 cut reported false discoveries from 18-66% to at most 1.3% (Claude Code with Opus 17.9±3.8% to 0.49±0.11%), and giving the agent holdout access breaks the control (72% versus 25% false discoveries).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation alternative-to AG-20261218-11.
- 2026-12-17: created from bulletin 2026-12-17 (#2).
