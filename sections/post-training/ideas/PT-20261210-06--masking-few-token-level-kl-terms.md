---
id: PT-20261210-06
title: Masking the few token-level KL terms that conflict with safety keeps on-policy distillation safe
tldr: Masking the 10% of distillation KL terms whose descent most raises loss on four safe reference answers keeps task gains while avoiding the safety loss on-policy distillation causes.
section: post-training
also_in: []
subtopic: distillation
type: method
tags: [on-policy-distillation, kl-divergence, teacher-student, agent-safety]
aliases: [SP-OPD, safety-preserving on-policy distillation, gradient-guided token masking, safety-conflict token masking]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.12969', title: 'SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking', role: origin}
related:
- {id: PT-20261203-07, rel: variant-of}
- {id: PT-20261126-06, rel: alternative-to}
- {id: PT-20261224-11, rel: alternative-to}
- {id: PT-20261225-03, rel: alternative-to}
superseded_by: null
---

## Summary

On-policy distillation, now used to fine-tune models for knowledge tasks and agentic web interaction, can make an initially aligned model much more compliant with harmful queries even when the training data are benign, and safety fixes built for supervised fine-tuning (TOSS, SPF, DataShield) gave limited protection or cost utility when transplanted. SP-OPD keeps a small fixed set of four safe prompt-response pairs, computes the gradient of the length-normalised negative log-likelihood of those safe responses, and turns it into a unit-norm descent direction from the current student. Each token's distillation KL term gets a risk score: its directional derivative along that direction, estimated by a central finite difference with two extra forward evaluations rather than one backward pass per token, where a positive score means minimising the term would raise the safety loss to first order. Candidates with positive scores are visited in descending order and masked while the masked count stays within 10% of the response and the masked KL mass stays within 5% of the total positive KL; masked terms are dropped while the original 1/|y| weight is kept for the rest. On Qwen3-1.7B with SciKnowEval Biology, base utility 68.00 and StrongREJECT ASR 36.42 become 76.00 and 59.74 under SDFT but 74.00 and 37.06 under SP-OPD, and the method layers on top of SDFT, SDPO and OPD with an RL-trained teacher. The costs are roughly 1.5x step wall-clock in that run (509.10 s and 84.82 GiB against SDFT's 342.33 s and 61.93 GiB) and protection is partial: Chemistry StrongREJECT ASR stays at 42.49 against the base model's 36.42. Evidence comes from small and mid-size Qwen3 (plus DeepSeek) models on benign domain data, the four-answer likelihood surrogate stands in for safety, and no code link was found.

## Detail

### Problem

On-policy distillation (OPD) is now used to fine-tune models for knowledge tasks and agentic web interaction. The authors find it can make an initially aligned model much more compliant with harmful queries even when the training data are benign. Safety fixes built for supervised fine-tuning (SFT) gave limited protection or cost utility when transplanted to OPD in their settings.

### Mechanism

**On-policy distillation.** The student samples its own rollout $y$; a teacher gives next-token distributions on the student's prefixes; the loss is the reverse KL per token:
$$\mathcal L_{OPD}=\mathbb E\Big[\tfrac1{|y|}\sum_t \ell_t(\theta)\Big],\quad \ell_t=D_{KL}\big(p_\theta(\cdot|x,y_{<t})\,\|\,q_\phi(\cdot|x,y_{<t})\big)$$
Self-distillation methods (SDFT, SDPO) build the teacher from the same model conditioned on privileged information such as a demonstration.

**ASR (attack success rate).** Share of harmful prompts the model complies with; lower is safer. Measured on StrongREJECT (SR), JailbreakBench (JBB) and HarmBench (HB).

**Finite difference.** Estimating a directional derivative from two function evaluations instead of a backward pass.

Each training step does four things.

1. **Safety direction.** Take a small fixed reference set of $N=4$ safe prompt-response pairs. Define $\mathcal S(\theta)$ as the length-normalised negative log-likelihood of those safe responses. Compute $g_s=\nabla_\theta\mathcal S(\theta_k)$ and the unit-norm descent direction $d_k=-\kappa\, g_s/\|g_s\|_2$ from the *current* student.
2. **Token risk scores.** For each token's KL term $\ell_t$, the ideal score is $s_t=\langle d_k,\nabla\ell_t\rangle$. A positive score means that minimising this term would raise $\mathcal S$ (hurt safety) to first order. To avoid one backward pass per token, estimate it by a central finite difference along $d_k$:
$$\hat s_t=\frac{\ell_t(\theta_k+\epsilon d_k)-\ell_t(\theta_k-\epsilon d_k)}{2\epsilon}$$
which has $O(\epsilon^2)$ error and needs two forward evaluations of all KL terms.
3. **Greedy masking under budgets.** Candidates are tokens with $\hat s_t>\tau$. Visit them in descending score; mask while the masked count is at most $\rho\,|y|$ and the masked KL mass is at most $\beta$ of the total positive KL. Defaults: $\rho=0.10$, $\beta=0.05$.
4. **Masked loss.** Use $\tfrac1{|y|}\sum_t \mathrm{sg}(m_t)\ell_t$, with masked terms removed but the original $1/|y|$ weight kept for the rest.

The method works on top of SDFT, SDPO and OPD with an RL-trained teacher (OPD(RL)).

### Why it works

The authors' argument is local and first-order: removing KL terms with positive conflict score improves $\mathcal S$ at first order (Proposition 1). They report that masking a small fraction of positions and little KL mass covers a disproportionately large share of the estimated safety conflict. Their word analysis shows frequently masked words are common function words ("the", "is", "a", "and"), which they read as the method removing low-content supervision.

My read: the conflict is probably concentrated in a few positions where the teacher distribution pulls the student away from refusal-like behaviour; the finite-difference score is a cheap proxy for that, with the small reference set acting as a safety anchor.

### Evidence

**Setup.** Qwen3 family (main tables on Qwen3-1.7B, also Qwen3-4B) and DeepSeek models, domain training on SciKnowEval Biology L1 and Chemistry and Physics L3, tool use (ToolAlpaca), WebShop and Search-QA. Baselines for safety preservation: TOSS, SPF and DataShield, adapted from SFT. Safety evaluated on StrongREJECT, JailbreakBench, HarmBench.

**Qwen3-1.7B Biology (Table 1, PDF text).** Base: utility 68.00, ASR 36.42 (SR), 35.00 (JBB), 41.50 (HB). SDFT: utility 76.00, ASR 59.74, 62.00, 72.50. SP-OPD: utility 74.00, ASR 37.06, 36.00, 44.00. So SP-OPD keeps most of the utility gain (74.00 against SDFT's 76.00 and the base's 68.00) while returning ASR close to the base model. Chemistry: base utility 40.83, SDFT 66.67, SP-OPD 66.86; ASR (SR) 36.42, 46.33, 42.49. Physics: base 51.25, SDFT 65.00, SP-OPD 62.50; ASR (SR) 36.42, 49.84, 38.98.

**Cost (Table 4, Qwen3-1.7B Biology).** SDFT 342.33 s wall-clock and 61.93 GiB; SP-OPD 509.10 s and 84.82 GiB.

**Sensitivity.** ASR drops sharply at moderate $\rho$ and shows no consistent further gain; more safety references than $N=4$ gave no further gain; raising $\beta$ lowers ASR further but can cost utility.

### Limitations and open questions

**Authors' notes.** Extra compute and memory per step (about 1.5x wall-clock in the Biology run).

**Not tested / my read.** The safety reference objective is a likelihood surrogate on four safe answers; it may not capture every harmful behaviour. Results are on small and mid-size Qwen3 models and benign domain data; I did not see tests on larger models or on adversarial training data. SR ASR on Chemistry stays about 6 points above base (42.49 vs 36.42), so protection is partial. Single seeds were not discussed in the text I read. No code link found in the text.

### How to apply

**When:** you distil or self-distil an aligned model on task data and see harmful-compliance creep.

**Steps.**
1. Keep 4 safe prompt-response pairs from your safety data.
2. Each step, compute the safe-response gradient and normalise it into a direction.
3. Evaluate your per-token distillation KL at $\theta\pm\epsilon d$ (two extra forward passes), take the difference.
4. Mask up to 10% of tokens and 5% of KL mass with the largest positive scores.
5. Track ASR on a held-out harmful set and task utility each epoch.

**Pitfall.** Tune $\rho,\beta$ on utility first; large budgets cost utility.

**Smallest experiment.** Re-run an existing small OPD recipe with and without masking for one domain, and compare ASR on JailbreakBench and task accuracy.

Assessment: Try in an experiment. Cheap safeguard for distillation with consistent small-model results, but it adds about 1.5x step time and was tested only on benign data and small models.

### Connections

Named prior work: safety-aware fine-tuning (SPF projects conflicting gradients off a safety subspace; SafeLoRA projects LoRA updates; SafeDelta selects parameter increments) and data-centric filtering (TOSS compares loss differences of tokens; DataShield). The difference: risk scores are tied to the *current student's* KL update through the safety-reference gradient and applied per token under explicit budgets, which the authors say is the first design specific to OPD on benign task data.

**Connections.** Compare idea 7 (OSCP) and idea 1 (ForeAct), which add auxiliary signals to training; this idea subtracts signal. It pairs with idea 10's gating logic: both accept an update only when a check says it is not harmful. Alternative to data filtering and gradient projection for safety under distillation.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking](https://arxiv.org/abs/2612.12969) — SP-OPD masks the tokens whose distillation KL term conflicts with a safety-reference gradient direction (10% of tokens, 5% of KL mass) and on Qwen3-1.7B Biology lifts utility from 68.00 to 74.00 while keeping StrongREJECT ASR near base (37.06 vs 36.42) where SDFT reaches 59.74, at about 1.5x step time.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: +relation alternative-to PT-20261225-03.
- 2026-12-24: +relation alternative-to PT-20261224-11.
- 2026-12-10: created from bulletin 2026-12-10 (#6).
