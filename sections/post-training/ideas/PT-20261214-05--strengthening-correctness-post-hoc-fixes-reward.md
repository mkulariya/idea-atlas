---
id: PT-20261214-05
title: Strengthening correctness post hoc fixes reward models that prefer polished wrong answers
tldr: Adding correct-versus-incorrect supervision in several styles, as a task-arithmetic weight edit or a style-invariant probe blended into the score, cuts reward-model conflict errors 23-40% relative while easy accuracy stays within 2.95 points.
section: post-training
also_in: []
subtopic: reward-models
type: method
tags: [reward-shaping, verifier, best-of-n, synthetic-reasoning-data]
aliases: [Correctness TA, TA+Probe, post-hoc correctness strengthening, style-invariant reward probe]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.16238', title: 'When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models', role: origin}
related:
- {id: ENV-20261230-02, rel: alternative-to}
superseded_by: null
---

## Summary

A scalar reward model compresses correctness, style, length and tone into one number, so when cues conflict a polished incorrect response can outrank a plain correct one, and Best-of-N, DPO labelling and RL all push harder on those mistakes. The authors build 3,854 GSM8K problems into six variants (correct or incorrect, crossed with concise, normal and markdown styles) to obtain style-controlled, correctness-controlled and cross-conflict pairs. Two post-hoc interventions use them: LoRA task vectors trained on correctness-controlled pairs, added or subtracted from the backbone at a scaled magnitude, and a linear probe on a frozen last-token hidden state trained to rank correctness within style while penalising score variance across styles, then standardised and blended into the base reward. Layer, scales and blend weights are selected on a 20% domain-stratified RM-Bench split under an explicit Easy/Normal degradation limit, with the remaining 80% held out. Combined TA+Probe reduces Hard-split error by 23-40% relative on all four 8B RMs while Easy accuracy stays within 2.95 points of base; under the same preservation-constrained selection the strongest tuned baseline gains 2.49-2.91 Hard points against 5.89-15.88. On 1,560 length-matched pairs Correctness TA still improves accuracy for all four RMs by 0.16-1.83 points, and with GSM8K-only supervision TA+Probe improves Hard in Chat and Safety on all four RMs (18.4-35.6 points in Chat) while Math results are mixed. Use it when you hold an RM you cannot retrain that selects verbose or well-formatted wrong answers; caveats are that selection and evaluation share one benchmark, no seed variance is reported, probe variants lower RewardBench2 on both Skywork RMs, and downstream DPO transfers unevenly.

## Detail

### Problem

Scalar reward models (RMs) compress many cues (correctness, style, length, tone) into one number. When the cues conflict, a polished incorrect response can outrank a plain correct one. That matters wherever the RM is used: Best-of-$N$ selection, DPO data labelling and RL all push harder on the RM's mistakes.

Common fixes either subtract a length trend or suppress neurons linked to a bias. These need you to identify the bias, and removing a signal can remove useful preference information. This paper asks whether you can instead add correctness signal using verifiable data, without touching the RM's original preference data or training pipeline.

### Mechanism

**Reward model and Bradley-Terry loss.** An RM maps a prompt and response to a scalar $R_\theta(x,y)=w_R^\top h^{(L)}_\theta(x,y)$, the reward head $w_R$ applied to the final hidden state. It is trained so that $\sigma(R(y^+)-R(y^-))$ is high for preferred responses (the Bradley-Terry objective).

**Task arithmetic.** A task vector is the parameter difference between a fine-tuned model and its base, $\tau=\theta_{ft}-\theta_0$. Adding or subtracting a scaled vector steers behaviour without retraining.

**RM-Bench.** A benchmark whose *Hard* split pairs a more stylised wrong response against a less stylised correct one (a conflict). *Easy* and *Normal* are non-conflict pairs.

**Best-of-$N$ and DPO.** Best-of-$N$ samples $N$ responses and keeps the top RM score. DPO (direct preference optimisation) trains a policy directly on chosen/rejected pairs.

**Controlled data.** From 3,854 GSM8K training problems build six variants each: {correct, incorrect} × {concise, normal, markdown}, with content preserved across styles. Pairs are *style-controlled* (same correctness, different style), *correctness-controlled* (same style, different correctness) and *cross-conflict* (more-stylised wrong vs less-stylised correct).

**Intervention A: weight-space editing.** For a pair type $d$ train two LoRA adapters, one on the desired ordering and one on the reversed ordering, giving task vectors $\tau_d^{des}$ and $\tau_d^{und}$. Edit the backbone with either $\theta_0+\lambda\tau_d^{des}$ (desired addition) or $\theta_0-\lambda\tau_d^{und}$ (undesired subtraction), keeping the original reward head. The paper uses *Correctness TA* (the correctness-controlled pairs) as the representative edit.

**Intervention B: score-space correction.** Train a linear probe on the frozen RM's last-token hidden state at a chosen layer: $p_\phi(x,y)=w_\phi^\top h^{(\ell)}_{\theta_0}(x,y)+b_\phi$, with loss $\mathcal{L}_{BT}+\alpha_{inv}\mathcal{L}_{inv}$. $\mathcal{L}_{BT}$ ranks correct above incorrect within each style; $\mathcal{L}_{inv}$ penalises variance of the probe score across styles for the same prompt and correctness label. Standardise both scores on a calibration pool and output

$$R_{score}=(1-\beta_{base})\,\hat R_{\theta_0}+\beta_{base}\,\hat p_\phi,$$

where hats denote standardised values and $\beta_{base}\in[0,1]$.

**Composition ("TA+Probe").** Standardise the edited RM's reward and blend with the probe computed on the *base* representation: $(1-\beta_{edit})\hat R_{\theta_{edit}}+\beta_{edit}\hat p_\phi$.

**Selection.** Layer, $\alpha_{inv}$, $\lambda$ and the $\beta$ values are chosen on a fixed 20% domain-stratified RM-Bench split to maximise Hard accuracy under the smallest Easy/Normal degradation tolerance admitting a nonzero effect; the remaining 80% is for evaluation.

### Why it works

The premise is that correctness information is already encoded in the backbone but underused by the reward head, which is a single linear map. The two interventions act on the two sides of that equation: reshaping the representation (weight edit) or adding a second readout (probe) that has been explicitly trained to ignore style.

The authors show the edit direction matters. Correctness TA raises correct responses and lowers incorrect ones across styles, widening the margin. Style TA and Cross TA mostly shift reward from markdown toward concise responses, which behaves like a length correction and reaches the preservation boundary at smaller magnitudes. They also show subtracting the undesired vector is not just a rescaled desired addition: after merging, the two directions have near-zero cosine similarity, and under the Bradley-Terry gradient the two weight pairs differently ($\sigma(-m_i)$ versus $\sigma(m_i)$ for margin $m_i$).

My read: correctness supervision is verifiable and style-balanced, so it moves the RM along the one axis you want without having to name every bias.

### Evidence

**Setup (authors).** Four 8B RMs: HelpSteer3-Llama-3.1-8B (fine-tuned by the authors), FsfairX-LLaMA3-RM-v0.1, Skywork-Reward-V2-Qwen3-8B and Skywork-Reward-V2-Llama-3.1-8B. Baselines: length penalty (LP), reward calibration with locally weighted regression (RC-LWR) and neuron suppression (CIRM). Primary metric RM-Bench Hard/Easy/Avg.; also RewardBench2, Best-of-64 and DPO. The paper's headline tables did not render in the text I read, so only numbers stated in prose are quoted.

- **Hard-split gains.** TA+Probe achieves a 23-40% relative reduction in Hard error on all four models. Easy accuracy stays within 2.95 points of the base for the authors' interventions.
- **Length baselines trade away easy cases.** RC-LWR improves Hard by 29.43 points on FsfairX but lowers Easy by 28.96 points. CIRM mostly preserves Easy but improves Hard on only one of four RMs.
- **Same validation protocol for all.** Under preservation-constrained selection the strongest tuned baseline gains 2.49-2.91 Hard points; TA+Probe gains 5.89-15.88.
- **Length control.** On 1,560 length-matched RM-Bench pairs Correctness TA improves accuracy for all four RMs (0.16-1.83 points); probe-based results are mixed; all interventions retain positive gains after validation-fitted length regression.
- **Cross-domain from GSM8K supervision.** TA+Probe improves Hard in Chat and Safety on all four RMs (18.4-35.6 points in Chat); Math results are mixed.
- **Best-of-64 on verbose-trap queries.** RC-LWR reduces accuracy in all eight settings by up to 15.24 points. Each of the authors' interventions improves six of eight settings; Base+Probe gains 4.06 and 4.86 points on HelpSteer3 for GSM8K and PopQA. All three decline on FsfairX-GSM8K.
- **DPO (Llama-3-8B-Instruct, UltraFeedback relabelled).** Unmodified RMs and suppression baselines lower IFEval-P by 1.48-4.62 points relative to the initial policy; Correctness TA gives IFEval-P 2.03-4.62 points above policies trained on the unmodified RMs, with AlpacaEval 2 changes of −0.40 and +0.83.

### Limitations and open questions

**Not tested.** Models beyond 8B, non-math controlled data (GSM8K is used for supervision), domains where correctness has no verifier, and RMs trained with generative or multi-objective heads. Math results from GSM8K-only supervision are mixed on the held-out split.

**Threats.** Hyperparameters are selected on a 20% RM-Bench split and evaluated on the remaining 80% of the same benchmark. Probe variants lower RewardBench2 on both Skywork RMs. No variance across seeds is reported in the text I read. Downstream DPO transfers unevenly: probe corrections keep instruction following but give up some preference gain.

**My read:** the practical value is the trade-off menu. Weight edits preserve broader performance more consistently; probes give bigger conflict gains but can hurt general RM performance. The paper itself says their relative reliability is predictable only in part, so an example-adaptive mix would be the next step.

### How to apply

**When to reach for it:** an RM you cannot retrain (third-party or old) that selects verbose or well-formatted wrong answers in Best-of-$N$, or that mislabels DPO data.

**Steps.**
1. Build style-by-correctness variants of 3-4k problems from a domain with a verifier (GSM8K, unit-tested code).
2. Train LoRA adapters on the correctness-controlled pairs (desired and reversed); evaluate $\theta_0+\lambda\tau^{des}$ and $\theta_0-\lambda\tau^{und}$ over a $\lambda$ grid.
3. Separately train the style-invariant probe at a mid-to-late layer and sweep $\beta$.
4. Select on a held-out conflict set under an explicit Easy/Normal degradation limit; also track a general RM benchmark.
5. Re-run your Best-of-$N$ or DPO pipeline with the corrected RM.

**Pitfalls.** Selecting only on the conflict split; ignoring general RM benchmarks. **Cost:** two small LoRA trainings plus a probe.

**Smallest experiment:** correctness TA only, one RM, one $\lambda$ sweep, evaluated on a held-out conflict set plus a general benchmark.

Assessment: Try in an experiment. Cheap post-hoc fix with an explicit correction-versus-preservation trade-off, but validated mainly on four 8B RMs.

### Connections

Closest prior work named by the authors: training-time mitigations (causal augmentation in RRM, information-bottleneck InfoRM, ODIN's length/content disentangling), post-hoc length penalties and calibration, neuron suppression (CIRM), SAE-feature steering, and HARVE's reward-head direction removal; task arithmetic and LoRA vectors are used for social-bias mitigation and unlearning; DogeRM merges domain RMs. The difference is the objective: strengthen correctness with controlled verifiable pairs rather than suppress bias, applied post hoc with no access to the RM's original preference data, and the two-level (weight and score) design with composition.

**Connections.** Idea 9 builds a process reward without annotation and faces a related risk (rewards tracking surface form); this idea's controlled style variants are a possible diagnostic for it. Idea 1 (CaIR) protects its judge with format filtering, the same kind of defence against exploitable surface cues. Alternative to length-only corrections like LP or RC-LWR; combines with Best-of-$N$ and DPO pipelines.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models](https://arxiv.org/abs/2612.16238) — On four 8B reward models, a task-arithmetic correctness edit plus a style-invariant probe cuts RM-Bench Hard-split error 23-40% relative with Easy accuracy within 2.95 points, versus 2.49-2.91 Hard points for the strongest tuned length-penalty or calibration baseline under the same preservation-constrained selection.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: +relation alternative-to ENV-20261230-02.
- 2026-12-14: created from bulletin 2026-12-14 (#5).
