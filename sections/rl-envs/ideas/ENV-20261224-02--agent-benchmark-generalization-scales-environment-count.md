---
id: ENV-20261224-02
title: Agent-benchmark generalization scales with environment count, capping SWE-bench Verified at 7.7 selection bits
tldr: Charging adaptive benchmark selection in bits shows new-environment generalization certifies at rate 1/n, so SWE-bench Verified's 12 repositories cap certification at 7.7 bits.
section: rl-envs
also_in: []
subtopic: task-suites-benchmarks
type: method
tags: [benchmark-quality, statistical-power, multiple-testing, agent-evaluation]
aliases: [selection bits, minimax price of environments, b/n environment bound, e-value benchmark certification, environment-level certification]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-24'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.36344', title: 'How Much of Agent-Benchmark Progress Is Certifiable?', role: origin}
related:
- {id: AG-20261215-05, rel: variant-of}
- {id: AG-20261228-02, rel: combines-with}
superseded_by: null
---

## Summary

Agent benchmarks serve as both development loops and public leaderboards, so every published score reflects adaptive selection over many prompt, scaffold and model iterations. This paper separates two claims under an environment-then-task sampling model — generalization to new tasks in the same environments (denominator N tasks) versus generalization to new environments (denominator n environments) — by charging b bits of selection into Chernoff–kl bounds. Its minimax result gives the smallest gain any valid certifier can guarantee with n environments as c(2^{(b + log2(1/δ))/n} − 1), achieved by a product e-value. For SWE-bench Verified — 500 tasks drawn from 12 repositories — the +74.8-point cumulative rise certifies 61.9 points on new tasks at a 15.0-bit charge, yet at most 7.7 bits of selection can be paid for when claiming new-repository generalization. Discordant-pair Clopper–Pearson bounds on wins minus losses give distribution-free task-level gain certificates, and a standard i.i.d. bootstrap overstates certainty (66.1 points, pairwise gains above 9.4 points). Use it when designing internal agent evals: budget distinct environments rather than dense tasks per environment, lock a holdout of unseen environments, and charge yourself log2 M bits per iteration evaluated on it. The caveats are that the 15.0-bit charge counts only public submissions and not private variants tried before submitting, and data contamination is not addressed at any bit charge.

## Detail

### Problem

Agent benchmarks serve double duty as both development loops and public leaderboards, meaning every published score reflects adaptive selection over many prompt, scaffold, and model iterations. Teams routinely treat a 5-point jump on a 500-task benchmark as proof that their agent will generalize to new codebases or environments. If the statistical denominator for environment generalization is the number of distinct environments $n$ (such as 12 repositories) rather than the number of tasks $N$ (500 issues), then leaderboard hill-climbing can easily overfit environment quirks while producing impressive-looking task-level confidence intervals.

### Mechanism

In statistical learning under adaptive selection, choosing a system $h$ from a candidate pool after seeing benchmark scores incurs a **selection cost** of $b(h)$ bits (for example, comparing any pair among $M$ public submissions costs $\log_2(M(M-1))$ bits via a union bound). An **e-value** is a nonnegative random variable with expectation at most 1 under the null hypothesis, allowing valid sequential and multi-hypothesis testing without fixed sample-size assumptions. SWE-bench Verified contains $N = 500$ coding tasks drawn from only $n = 12$ Python repositories, heavily skewed from 1 task (flask) to 231 tasks (django).

The author formalizes two distinct benchmark claims under a hierarchical sampling model (environments $E_1, \dots, E_n$ drawn first, then $m_j$ tasks per environment): task-level generalization $\mu_{\text{task}}$ (new tasks from the same environments) versus environment-level generalization $\mu_{\text{env}}$ (new environments from the same distribution).

1. **Task vs. environment Chernoff–kl bounds (Theorems 1–2):** With probability at least $1 - \delta$ simultaneously over all hypotheses $h$, $\mu_{\text{task}}(h) \geq \underline{\mathrm{kl}}^{-1}\!\left(\hat{p}(h), \frac{b(h)\ln 2 + \ln(1/\delta)}{N}\right)$, whereas $\mu_{\text{env}}(h)$ replaces the denominator $N$ with $n$.
2. **Exact minimax price of environments (Theorem 4):** With $n$ environments, $b$ bits of selection, and maximum single-environment loss $c$, the smallest uniform gain that any valid certifier can certify is exactly $c\!\left(2^{(b + \log_2(1/\delta))/n} - 1\right)$, achieved by a product e-value.
3. **Distribution-free paired tests (Proposition 1):** For task-level gains when tasks have arbitrary differing difficulties, a discordant-pair Clopper–Pearson bound on wins $n_{10}$ minus losses $n_{01}$ certifies gain size, and a mixture e-value over $\lambda \in [0, 1]$ certifies sign—at $\lambda = 1$, $n_{10} \geq \log_2(1/\alpha)$ clean wins with $n_{01} = 0$ suffices.

The author audits 173 of 182 public SWE-bench Verified submissions (plus 84 Lite and 14 Multilingual submissions as of 2 December 2026, $\delta = 0.05$) alongside pre-registered ALFWorld (72 scenes) and coding studies.

### Why it works

Even if you add thousands of issues inside the same 12 repositories, those tasks share repository-level confounders (conventions, test frameworks, build quirks, agent-harness special cases). Mathematically, conditioning on the repositories lets task errors average down as $1/N$, but averaging across unseen repositories can only shrink at rate $1/n$. When $n = 12$, every extra bit of adaptive selection inflates the required exponential margin $2^{(b + \log_2(1/\delta))/n} - 1$ steeply: with a 0.6 mean score and $b = 0$, 500 tasks certify a lower bound of 0.546, whereas 12 repositories certify only 0.263.

### Evidence

The author reports the following audit of SWE-bench Verified ($\delta = 0.05$, Section 4):

| Claim / Comparison | Raw Gain | Selection Charge $b$ | Certified Result |
| --- | --- | --- | --- |
| Cumulative rise (first to last record, new tasks) | +74.8 pp (374 clean wins, 0 losses) | 369 bits (sign) / 15.0 bits (size) | Sign certified to 369 bits; **61.9 pp** certified at 15.0 bits (35.3 pp at 100 bits) |
| Pairwise comparisons among 33 records (528 pairs) | — | 15.0 bits (all pairs of 182 subs) | Every gain $> 14.6$ pp certified; **none $< 11.4$ pp** certified (adjacent records unseparated) |
| New-repository generalization ($n = 12$ repos) | +74.8 pp | Max certifiable bits | **At most 7.7 bits** of selection can be paid for |

Restricting to the 88 single-attempt submissions leaves the 61.9-point task-level certificate unchanged. A standard bootstrap assuming i.i.d. tasks certifies 66.1 points and pairwise gains above 9.4 points, showing that ignoring task heterogeneity and adaptive selection noticeably overstates certainty. The author also identifies a chain of five simultaneously certified milestone records across Verified's history (4.4%, 15.8%, 32.6%, 50.0%, 65.8%, 79.2%).

### Limitations and open questions

The author explicitly notes that the 15.0-bit charge counts only public submissions and not the unreported private variants developers tested before submitting (each tenfold increase in tried systems adds 6.6 bits per pair), that data contamination is not addressed at any bit charge, and that the coding pre-registered studies still used task-level endpoints rather than certifying new repositories. My read: the $b/n$ formula is an essential back-of-the-envelope sanity check for anyone designing internal evals, though in practice teams can somewhat relax worst-case bounds if they pre-register a tiny number of final comparisons ($b \approx 1\text{--}2$ bits) on held-out repositories.

### How to apply

When building an internal agent benchmark or evaluating leaderboard claims:

1. **Budget for environment count $n$, not task count $N$:** If you want to certify a 10-point improvement on unseen codebases at $\delta = 0.05$ after trying ~16 variants ($b = 4$ bits), plug into $c(2^{(b + 4.32)/n} - 1)$—you need dozens of distinct repositories with a few tasks each, not 500 tasks from 12 repos.
2. **Keep a locked holdout of unseen environments** and charge yourself explicitly for every iteration evaluated on it ($\log_2 M$ bits).
3. **Use discordant-pair bounds ($n_{10}, n_{01}$)** instead of independent pass-rate CIs when comparing two agents on the same task set.

**Smallest experiment:** Take your current internal agent eval suite, count distinct environments $n$ vs. tasks $N$, and compute the discordant-pair bound and $b/n$ environment floor on your last two agent releases; if your claimed gain falls below the floor, add more distinct environments before tuning further.

Assessment: Adopt now. The exact b/n environment-certification bound immediately changes how teams should allocate benchmark creation budgets—favoring many distinct environments over dense tasks per environment.

### Connections

While benchmark overfitting and repository skew in SWE-bench have been discussed informally, this paper establishes the exact information-theoretic minimax floor $c(2^{(b + \log_2(1/\delta))/n} - 1)$ for environment-level certification and computes concrete certified bounds for the entire public SWE-bench leaderboard. Connections: directly informs how to interpret multi-task harness comparisons like Idea 4 (5 tasks) and Idea 6 (15 tasks), and underscores why verifier/eval design in Idea 7 and Idea 10 must guard against adaptive selection.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-24 · origin · [How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344) — Charges adaptive selection in bits and shows certification of generalization to new environments scales with the number of environments n, not tasks N; for SWE-bench Verified (500 tasks, 12 repositories, 173 public submissions audited) the +74.8-point cumulative rise certifies 61.9 points on new tasks at a 15.0-bit charge but at most 7.7 bits for new-repository generalization.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: +relation combines-with AG-20261228-02.
- 2026-12-24: created from bulletin 2026-12-24 (#2).
