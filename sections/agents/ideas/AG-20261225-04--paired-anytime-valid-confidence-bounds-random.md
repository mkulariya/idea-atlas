---
id: AG-20261225-04
title: Paired anytime-valid confidence bounds with random withholding break skill lock-in under optimistic judges
tldr: Randomly withholding routed skills to keep task-matched no-skill baselines, then admitting and retiring them by anytime-valid confidence sequences around zero, retires 16 of 18 harmful skills where success counts retire 2.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [skills, self-improvement, agent-evaluation, statistical-power, verifier]
aliases: [PAWL, Paired Anytime-valid Watchdog for Libraries, anytime-valid confidence sequences for skill retirement, skill lock-in]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.38463', title: 'Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries', role: origin}
related:
- {id: AG-20261214-10, rel: alternative-to}
- {id: ENV-20261127-01, rel: combines-with}
- {id: AG-20261218-10, rel: combines-with}
superseded_by: null
---

## Summary

Self-evolving agent frameworks increasingly write, store and retrieve reusable skills judged by LLM feedback, and harmful or buggy skills can silently stay in the library forever — a failure mode the authors call skill lock-in. When an optimistic judge inflates raw pass rates and a router sends skills only to a sparse subset of tasks, naive success-count or win-rate thresholds either fail to fire on bad skills or prematurely delete good ones. The authors model an optimistic judge as an attenuation channel with signal factor kappa > 0: zero remains an invariant decision boundary, whereas a permissive negative admission bar b < 0 admits true harm down to max(-1, b/kappa) as kappa shrinks. PAWL randomly withholds a routed skill on audit turns to update shared task-matched no-skill baselines, accumulates paired skill-minus-baseline differences in anytime-valid confidence sequences, retires a skill when its upper bound drops below 0 and admits from probation when its lower bound reaches 0, and routes extra audit exposure to unresolved candidates. On MBPP+ and IFBench across four solver families and simulated false-pass channels of 0.45 and 0.70, PAWL retired 16 of 18 harmful skills where a success-count baseline retired 2, and over all prefixes falsely retired 6 of 93 non-harmful skills versus 38 of 93 for a use-normalized count rule with n >= 20. Under a live Opus 4.7 judge that reported about 0.87 judged success against a 0.59 executable pass rate, 21 of 23 certified PAWL retirements had negative executable confidence intervals (4 of 4 under GLM-5). Use it when a skill library admits or retires skills on LLM-judge feedback; it costs a modest online price from random withholding, needs comparable task routing for pairing, and cannot rescue a judge that inverts the sign of a skill's effect.

## Detail

### Problem

Self-evolving agent frameworks increasingly write, store, and retrieve reusable 'skills' (prompted procedures or code snippets) based on LLM-judge feedback. In practice, harmful or buggy skills silently stay in the library forever—a failure mode the authors call **skill lock-in**. When an optimistic judge inflates raw pass rates and a router sends skills only to a sparse subset of tasks, naive success-count or win-rate thresholds either fail to fire on bad skills or prematurely delete good ones.

### Mechanism

An **anytime-valid confidence sequence** (Howard et al., 2021; Waudby-Smith & Ramdas, 2024) is a running confidence interval that maintains its coverage guarantee even when inspected after every single new observation, avoiding the false-positive inflation of repeated fixed-sample hypothesis tests. **False-pass bias** occurs when an LLM judge marks failed agent trajectories as successes.

The authors first model an imperfect judge as an attenuation channel with signal factor $\kappa > 0$: when an optimistic judge weakens measured skill effects without flipping their sign, **zero** remains an invariant decision boundary, whereas setting a permissive negative admission bar $b < 0$ silently allows true harm down to $\max(-1, b/\kappa)$ as $\kappa$ shrinks.

**PAWL (Paired Anytime-valid Watchdog for Libraries)** fixes lock-in via three coupled mechanisms:
1. **Task-matched paired withholding:** Whenever the router selects a skill, PAWL randomly withholds it on audit turns to execute the agent without the skill on the same task distribution, updating shared task-level no-skill baselines rather than comparing raw skill pass rates against a global average.
2. **Time-uniform sequential inference:** PAWL accumulates paired skill-minus-baseline differences using anytime-valid confidence sequences. A skill is **retired** as soon as its upper confidence bound drops below $0$, and **admitted** from probation only when its lower confidence bound reaches $\ge 0$.
3. **Targeted exposure allocation:** Because sparsely used skills starve for statistical power, PAWL allocates additional audit exposure to unresolved candidates so harmful skills cannot hide behind low traffic.

### Why it works

Optimistic judges break absolute success-rate rules because a harmful skill that degrades true success from 80% to 50% can still look '75% successful' to a lenient judge. Pairing against a task-matched no-skill control cancels both task difficulty and optimistic baseline inflation, leaving a signed relative effect whose zero boundary is preserved under monotone channel attenuation. Meanwhile, anytime-valid bounds eliminate the peeking problem that causes naive use-normalized count rules to falsely retire good skills during early noisy streaks.

### Evidence

The authors evaluate PAWL on MBPP+ and IFBench across four solver families (including GPT-5.5 and Opus 4.7), simulated false-pass channels (0.45 and 0.70), and two live LLM judges (Opus 4.7 and GLM-5) over 60 to 150 rounds:

| Setting / Rule | Harmful Skills Retired | Non-Harmful Falsely Retired | Notes |
| --- | --- | --- | --- |
| Matched FP = 0.45: Success-count baseline | 2 / 18 | — | Severe skill lock-in |
| Matched FP = 0.45: PAWL | 16 / 18 | — | 8 / 18 even at extreme FP = 0.70 |
| All prefixes (Table 1A): Use-norm count (no warm-up) | 74 / 98 | 68 / 93 | Unacceptable false-retirement rate |
| All prefixes (Table 1A): Use-norm count ($n \ge 20$) | 45 / 98 | 38 / 93 | Normalization alone fails |
| All prefixes (Table 1A): PAWL | 66 / 98 | 6 / 93 | Clean precision-recall separation |

On screened, loop-synthesized coding skills under strong simulated optimistic feedback, PAWL admits 15 of 18 helpful candidates and 0 of 18 harmful candidates. Under the live Opus 4.7 judge (which reported ~0.87 judged success vs. 0.59 executable pass rate), 21 of 23 certified PAWL retirements had negative executable confidence intervals (and 4 of 4 under GLM-5).

### Limitations and open questions

The authors note that PAWL incurs a modest online cost from random withholding audits, relies on comparable task routing for pairing, and cannot rescue a judge that actively *inverts* the sign of a skill's effect ($\kappa < 0$). No public code link is provided in the manuscript. My read: the algorithm itself is straightforward to implement in ~100 lines of Python using standard empirical-Bernstein confidence sequences, and the Table 1A contrast (6/93 vs 38/93 false retirements) makes naive count rules hard to defend.

### How to apply

1. **Never gate skill retirement on raw or use-normalized success rates:** Log paired outcomes against a task-matched no-skill control by withholding skills on a small random fraction (e.g., 10–20%) of routed calls.
2. **Keep the admission and retirement boundary at zero:** Do not set a permissive negative margin $b < 0$ when using an LLM judge; use an empirical-Bernstein anytime-valid confidence sequence to retire when UCB $< 0$ and admit when LCB $\ge 0$.
3. **Route extra probation traffic to unresolved skills:** Prevent low-frequency bad skills from lingering indefinitely by prioritizing unresolved candidates for paired audits.

Assessment: Adopt now. PAWL is statistically principled, cheap to implement, and directly eliminates silent skill lock-in under realistic optimistic LLM judges.

### Connections

Prior self-evolving skill libraries relied on ad-hoc success counters, capacity eviction, or fixed-budget held-out checks. This paper proves the asymmetric vulnerability of admission versus retirement under attenuated judges and adapts anytime-valid paired confidence sequences into a drop-in lifecycle watchdog. Connections: Idea 1 (Goodhart mirage) documents the same optimistic-verifier trap at the benchmark level; Idea 6 (MemAP) and Idea 12 (CoMATE) tackle complementary sides of agent experience—making stored memory binding at execution time and verifying claims across parallel trajectories.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries](https://arxiv.org/abs/2612.38463) — On MBPP+ and IFBench across four solver families with simulated false-pass channels (0.45, 0.70), PAWL retired 16/18 harmful skills where a success-count baseline retired 2/18, and falsely retired 6/93 non-harmful skills versus 38/93 for use-normalized counting; 21/23 certifications under a live Opus 4.7 judge had negative executable confidence intervals.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#4).
