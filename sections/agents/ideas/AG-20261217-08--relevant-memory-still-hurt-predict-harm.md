---
id: AG-20261217-08
title: 'A relevant memory can still hurt: predict its harm before injecting it'
tldr: T²-Cache trains a small selector on matched with- and without-memory rollouts to predict each retrieved card's gain and harm, inserting one card only when calibrated bounds for both pass.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, conformal-prediction, monte-carlo-rollouts, test-time-action-selection, abstention, skills, agent-evaluation]
aliases: [T²-Cache, T2-Cache, matched-rollout memory gating, two-bound card admission gate]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-17'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.24730', title: 'T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents', role: origin}
related:
- {id: AG-20261214-10, rel: alternative-to}
- {id: AG-20261214-02, rel: alternative-to}
- {id: AG-20261225-06, rel: alternative-to}
- {id: AG-20261225-12, rel: alternative-to}
- {id: AG-20261228-06, rel: alternative-to}
- {id: AG-20261231-03, rel: alternative-to}
superseded_by: null
---

## Summary

Memory systems for agents usually assume a retrieved experience is a helpful experience, but for a search agent answering multi-hop questions a strategy that worked on one question can mislead on another, and inserting raw trajectory memory on every query produced a correct-to-wrong rate of 6.1% (3B) and 5.5% (7B). T²-Cache treats the decision to use a memory as separate from finding it: for each query and each of the top-five retrieved procedure cards it runs the frozen agent with and without the card under the same seeds, labels the card's mean utility gain and its harm probability (a correct answer turned wrong, an F1 drop over 0.25, or a new tool-format violation), and trains a two-head DeBERTa-v3-small cross-encoder on those matched labels. Calibrated quantile margins give a lower bound on gain and an upper bound on harm per card, and the agent inserts at most one card only when both bounds pass, otherwise inserting nothing. With frozen Search-R1 3B and 7B, four-set multi-hop Macro EM rises from 25.1% to 32.0% (3B) and from 32.5% to 38.1% (7B) over no memory while cards are inserted on 48.9% and 48.1% of queries with union harm of 2.4% and 2.1%. Against a single-threshold selector with the same encoder, cards and labels at matched coverage it gains +1.26 and +1.99 Macro EM and lowers union harm, and training on raw card-only outcomes instead of matched rollouts costs 1.23 Macro EM while doubling correct-to-wrong. Use it when a memory or retrieval-augmented prompt addition helps some queries and hurts others and offline paired rollouts are affordable. The costs are per-checkpoint offline fitting (90,000 matched rollouts reported in total), one card per query, and thresholds calibrated in-domain with no guarantee under distribution shift.

## Detail

### Problem

Agent memory systems usually assume that a retrieved experience is a helpful experience. For a search agent answering multi-hop questions, a strategy that worked on one question can mislead it on another, for example by encouraging an early stop or a wrong search path. Always-on reuse can therefore cost accuracy. In the authors' tests, inserting raw trajectory memory on every query produced a correct-to-wrong rate of 6.1% (3B) and 5.5% (7B).

The actionable point: the decision to *use* a memory is a separate problem from *finding* it, and it can be learned from paired runs without touching the acting model.

### Mechanism

**Search-R1** is a family of search agents (here at 3B and 7B scale) trained with RL to interleave reasoning with search calls. In this paper the agent and the memory bank are frozen.

**Procedural card:** a structured, reusable strategy distilled from a past trajectory, with five labelled fields (the ablations name Evidence, Stop and Avoid among them).

**Exact match (EM):** a prediction is correct if it equals a gold answer after normalising case, punctuation and articles. **Macro EM** averages EM over datasets.

**Conformal-style margin:** a safety offset chosen from a calibration split so that a quantile of the predictor's worst overestimates is covered.

**Correct-to-wrong (C$\to$W) rate:** fraction of baseline-correct queries that become wrong after the card is added.

**Offline (per frozen agent checkpoint).**

1. **Matched rollouts.** For each query $x$ and each of the top-five retrieved cards $m$, run the frozen agent with and without the card using the same random seeds $s \in \mathcal{S}$ (three seeds), holding prompt, search index and budgets (4 calls, 2,500 generated tokens) fixed. The paper reports 90,000 matched with-card and without-card rollouts in total.
2. **Labels.** Trajectory utility $U(T) = Y(T) + 0.10\,R(T) - 0.05\,C(T)$, with exact match $Y$, gold-paragraph recall $R$ and normalised search cost $C$. The gain label is the mean $\overline{\Delta U}_{xm}$ of with-card minus no-card utility. The harm label $H_{xm}$ is the mean of an indicator that fires if a correct answer turned wrong, F1 dropped by more than 0.25, or a new tool-format violation appeared.
3. **Selector.** A DeBERTa-v3-small cross-encoder reads the query plus the five card fields and has two heads: predicted utility $\hat\mu$ and predicted harm probability $\hat p$. Loss is Huber on utility plus class-weighted BCE on harm.
4. **Calibrate.** On a separate split, take the $1-\alpha$ ($\alpha = 0.10$) quantiles of the worst per-query overestimate of utility ($q_U$) and underestimate of harm ($q_H$) over the top-five.

**Online.** For each query compute $L^U = \hat\mu - q_U$ and $U^H = \min(1, \hat p + q_H)$ per card. Admit the card with highest $L^U$ among those with $L^U \ge \kappa$ and $U^H \le \rho$; otherwise insert nothing. Thresholds are chosen on a validation split for union harm $\le 3\%$ at 45-55% coverage. No extra test-time rollouts.

### Why it works

The matched design isolates the card's causal effect on this agent: the only difference between the two runs is the card, so the label is an estimate of a conditional treatment effect rather than a raw outcome. Training on raw card-only outcomes confounds card usefulness with question easiness, and the ablation shows that is the largest single loss.

Separating the harm head from the utility head lets the gate be conservative where the downside is asymmetric (breaking a right answer costs more than missing a small gain). The authors report that a single combined threshold with the same encoder and labels does worse. My read: part of the lift is also from abstaining on roughly half of queries, which avoids damage; the matched coverage ablations in the paper try to control for that.

### Evidence

**Setup.** Frozen Search-R1 3B and 7B; six QA sets: HotpotQA and 2Wiki (in-domain; 800 held-out queries each), MuSiQue (800), Bamboogle (125), TriviaQA (500) and PopQA (500). The four-set multi-hop Macro EM averages HotpotQA, 2Wiki, MuSiQue and Bamboogle. Results are means over seeds 17, 29 and 41.

**Main (Tables 1-2).** Four-set Macro EM rises from 25.1% to 32.0% on 3B and from 32.5% to 38.1% on 7B against no memory. Cards are inserted on 48.9% (3B) and 48.1% (7B) of queries, with union harm 2.4% and 2.1%. Against Contextual Risk (single combined threshold, same cards, encoder and labels, coverage 48.4% and 47.4%), T$^2$-Cache gains +1.26 and +1.99 Macro EM and lowers union harm from 3.0% to 2.4% (3B) and from 2.8% to 2.1% (7B). It beat every method-native baseline, Similarity Cards and Historical Utility.

**Ablations at matched coverage (within 0.5 points of 48.9%).** Training on raw card-only outcomes: -1.23 Macro EM and C$\to$W/H rising from 2.1/2.4% to 4.6/5.0%. Removing the harm head: 3.8/4.1%. Merging the five fields into one paragraph: -1.09; removing Evidence -0.93, Stop -0.69, Avoid -0.51.

**Where it helps.** Gains are much larger on the four multi-hop sets than on TriviaQA and PopQA.

### Limitations and open questions

Authors' limits: each checkpoint needs its own offline paired fitting; at most one card per query keeps interpretation clean but ignores interactions; verifiable QA only; thresholds are chosen in-domain, so there are no formal guarantees under distribution shift, and per-dataset out-of-domain and single-hop risk breakdowns remain to be done.

My read: the headline comparison is against a no-memory agent whose Macro EM is low (25.1% on 3B), so absolute numbers are modest; most of the information is in the C$\to$W reductions. The 90,000 offline rollouts are a real cost, and the cards come from the same distribution as the in-domain training questions.

### How to apply

**When to reach for it:** you have a memory or retrieval-augmented prompt addition whose benefit varies by query, and you can afford offline paired rollouts.

1. Collect 2,000-4,000 training queries, retrieve top-5 cards each, and run matched with/without rollouts on 3 seeds.
2. Compute gain and harm labels as above; train a small two-head encoder.
3. Calibrate margins on a held-out split; choose $(\kappa, \rho)$ for your harm budget.
4. Deploy as a gate in front of memory injection; log coverage and C$\to$W.

**Pitfalls:** refit for each new model checkpoint; check harm on out-of-domain sets before trusting the in-domain threshold.

**Smallest experiment:** replace your always-on memory with a similarity-threshold gate, and then add the paired harm label to see whether C$\to$W falls at equal coverage.

Assessment: Try in an experiment. A principled, cheap-at-inference gate with measured harm reduction, at the price of per-checkpoint offline rollouts and in-domain thresholds.

### Connections

Named prior work: Search-R1 and experience-reuse methods for agents (raw trajectory memory, similarity-ranked cards, historical-utility scores), which the paper uses as method-native baselines. Related selective-prediction ideas (Geifman and El-Yaniv) and split-conformal calibration are cited. What is new is learning a per-checkpoint treatment-effect and harm predictor from matched rollouts, and a two-threshold admission gate that can abstain.

**Connections:** Same family as idea 7: decide what the planner may use before it acts, with an explicit downside term. The matched-pair construction resembles idea 3's Monte Carlo oracle, with rollouts used as the measurement instrument. It is complementary to idea 6, which creates training signal from failures.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-17 · origin · [T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents](https://arxiv.org/abs/2612.24730) — T²-Cache learns per-card gain and harm predictors from 90,000 matched with/without-card rollouts and gates injection on calibrated bounds: four-set multi-hop Macro EM 25.1→32.0% (3B) and 32.5→38.1% (7B) at 48-49% coverage with union harm 2.4%/2.1%, beating a single-threshold selector by +1.26/+1.99 Macro EM; raw-outcome training costs 1.23 Macro EM and doubles correct-to-wrong.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation alternative-to AG-20261231-03.
- 2026-12-28: +relation alternative-to AG-20261228-06.
- 2026-12-25: +relation alternative-to AG-20261225-12.
- 2026-12-25: +relation alternative-to AG-20261225-06.
- 2026-12-17: created from bulletin 2026-12-17 (#8).
