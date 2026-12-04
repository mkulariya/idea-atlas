---
id: PT-20261204-02
title: Training agents to prefer true screens over counterfactual ones raises OSWorld success.
tldr: Preference pairs built offline by swapping a screen statement or a real UI crop make computer-use agents read the current screen, lifting OSWorld-Verified success from 37.6% to 48.0%.
section: post-training
also_in: [agents]
subtopic: preference-optimization
type: method
tags: [gui-agents, action-grounding, agent-fine-tuning, agent-evaluation]
aliases: [GPL, Grounded Policy Learning, GPL-Data, CUASense, screen sensitivity index, SSI]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 74
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-04'
sources:
- {arxiv: '2612.04357', title: Grounded Policy Learning for Computer Use Agents, role: origin}
related:
- {id: AG-20261126-07, rel: alternative-to}
- {id: AG-20261123-01, rel: alternative-to}
- {id: ENV-20261204-03, rel: combines-with}
superseded_by: null
---

## Summary

Computer-use agents often act on what the task is expected to need next rather than what the screen shows: a click on a Bluetooth toggle has no effect, the screen is unchanged, and the agent still proceeds as if the toggle were on. The authors trace this to imitation learning, where nearly every demonstrated action has its intended effect, so the next action is predictable from the instruction and history alone and nothing in the loss punishes ignoring the screen. Grounded Policy Learning adds a step-level preference loss: an MLLM annotates each demonstrated step with screen descriptions given as per-step diffs, and counterfactual pairs are built offline by reverting, reinserting or advancing one statement, or by pasting a real crop of the same UI element in another state or removing a dialog or menu. A DPO term on text pairs and an mDPO term on image pairs reward the true response on the true context, with an anchor term that stops the likelihood of the true step from falling along with the counterfactual. Training is LoRA for one epoch on 1K AgentNet trajectories. On OSWorld-Verified (361 desktop tasks), success rises from 37.6% to 48.0% for Qwen3.5-9B and from 63.6% to 68.3% for UI-Venus-2-9B, and an SFT run on the same data scores 61.2% for UI-Venus, below its 63.6% base, so the gain is not imitation of the data. Use it when you fine-tune a screenshot agent on demonstrations and see success-with-no-effect errors. The caveat is that all results come from one benchmark and two 9B models with LoRA on 1K trajectories.

## Detail

### Problem

Computer-use agents (CUAs) look at screenshots and drive a mouse and keyboard. A common failure is acting on what the task is expected to need next rather than what the screen shows. The paper's example: a click on a Bluetooth toggle has no effect, the screen is unchanged, yet the agent proceeds as if the toggle were on and reports success. The authors attribute this to imitation learning: in human demonstrations nearly every action has its intended effect, so the next action is predictable from the instruction and previous actions alone, and nothing in the loss punishes ignoring the screen. Outcome-reward RL does not fix it directly, because a trajectory can succeed without each step being grounded. This matters for anyone fine-tuning agents on demonstrations: the shortcut is built into the data.

### Mechanism

**Computer-use agent (CUA).** A multimodal model that maps screenshots to mouse and keyboard actions.

**DPO.** Direct preference optimization trains on pairs (preferred $y^+$, rejected $y^-$) using the implicit reward $r_\theta(y|x)=\beta\log\frac{\pi_\theta(y|x)}{\pi_{\mathrm{ref}}(y|x)}$, where $\pi_{\mathrm{ref}}$ is the model before preference training.

**mDPO.** A conditional variant for multimodal models: the response is fixed and the *context* (here the image) is varied, so the model is pushed to prefer the true image.

**Counterfactual state pair.** Two inputs that share instruction, previous actions and action, and differ in one statement about the screen or one UI element.

**OSWorld-Verified.** A benchmark of 361 desktop tasks in Ubuntu virtual machines with executable checkers.

**Policy output.** At step $t$ the policy sees instruction $g$, previous actions $a_{<t}$ and the current plus $H$ recent screenshots, and emits a response $y_t=(d_t,a_t)$: a *screen description* $d_t$ (a list of single-sentence statements about visible UI state) followed by the action $a_t$.

**Annotation.** An MLLM annotates each step of existing demonstrations with a description, listing the first step's statements and then only the added, removed or modified statements per step.

**Counterfactuals (from the trajectories themselves, no environment interaction):**

1. *Text, stale:* revert a statement changed at step $t$ to its step $t-1$ version. *Text, lingering:* reinsert a statement removed at step $t$. *Text, premature* (when the previous action left the screen unchanged): take the statement from step $t+1$ and replace $a_t$ with $a_{t+1}$.
2. *Image:* from a bank of UI elements (detected with OmniParser and OCR), paste a real crop of the same element in another state into the screenshot, or remove a dialog or menu. All pixels are real.

**Losses.** With reward $r_\theta$ as above:

$$\mathcal{L}_{\mathrm{txt}}=-\log\sigma\big(r_\theta(y^+_t|x^+_t)-r_\theta(y^-_t|x^+_t)\big),\quad \mathcal{L}_{\mathrm{img}}=-\log\sigma\big(r_\theta(y^+_t|x^+_t)-r_\theta(y^+_t|x^-_t)\big)$$

Here $x^+_t$ is the real context, $y^+_t$ the annotated response, $y^-_t$ the counterfactual response and $x^-_t$ the context with the edited screenshot. A policy that ignores the screenshot assigns equal likelihood to $y^+_t$ under both contexts and so cannot reduce $\mathcal{L}_{\mathrm{img}}$. The total is $\mathbb{1}_{\mathrm{txt}}\mathcal{L}_{\mathrm{txt}}+\mathbb{1}_{\mathrm{img}}\mathcal{L}_{\mathrm{img}}+\lambda\mathcal{L}_{\mathrm{anc}}$, where the anchor term $\mathcal{L}_{\mathrm{anc}}=\max(0,\frac{1}{|y^+|}\log\frac{\pi_{\mathrm{ref}}(y^+|x^+)}{\pi_\theta(y^+|x^+)})$ stops the likelihood of the true step from falling along with the counterfactual.

**Training:** LoRA, one epoch, 1K AgentNet trajectories (released as GPL-Data).

### Why it works

The authors' account: outcome rewards and imitation judge a step against the *demonstration*, whereas the grounding reward judges it against the *screen on which the action is taken*. Because the two members of a pair differ only in a statement or element that the screenshot refutes, the only way to separate them is to read the screenshot. Using adjacent-step statements makes the counterfactual plausible, matching a policy that carries over the previous screen.

My read: the image loss is the cleanest piece, since it is an invariance test turned into a training signal; the text loss targets a specific failure (stale or premature state) that the model verbalises before acting.

### Evidence

**Setup.** Qwen3.5-9B (general MLLM) and UI-Venus-2-9B (computer-use specialist), LoRA, 1K AgentNet trajectories, annotations by an external model. OSWorld-Verified (361 tasks), screenshot-only, greedy decoding, 50-step budget, official agent implementations.

**Results (Table 1, Table 2).** Success: Qwen3.5-9B 37.6% to 48.0%; UI-Venus-2-9B 63.6% to 68.3%. The authors report both gains significant under a per-task paired bootstrap. On their new CUASense benchmark (200 swapped inputs from 100 AgentNetBench trajectories), the screen sensitivity index (SSI, 0-1 scale shown x100; 0 means actions are identically distributed under the swapped screen, after discounting sampling randomness) rises from 54.7 to 63.0 for Qwen3.5-9B and from 72.1 to 75.5 for UI-Venus-2-9B. SSI correlates with OSWorld success across models (Spearman 0.63).

**Ablations (Tables 3-5).** SFT on the same data gives 61.2% for UI-Venus (below the 63.6% base), so the gain is not from imitating the data. Replacing human demonstrations and external annotations with the policy's own successful rollouts on CUA-Gym and its own reasoning gives 68.6% versus 68.3%. For Qwen3.5-9B, text-only counterfactuals give 40.6%, image-only 41.9%, both 48.0% (with about 1.5x as many training steps). A softmax objective over all counterfactuals gives 45.4%.

Without the current screenshot, the authors report that CUAs still take 37-52% of the demonstrated actions they take with it (AgentNetBench, Appendix D).

### Limitations and open questions

**Stated and visible:** results use one benchmark (OSWorld-Verified), two 9B models and LoRA on 1K trajectories; there is no seed variance beyond the paired bootstrap; the image counterfactual editing relies on detector and OCR quality; screen descriptions come from an MLLM annotator (or the policy itself).

**Not tested:** larger models, other platforms, mobile, or online RL on top. The full-set 48.0% includes about 1.5x the training steps of single-type variants, so type contributions are not cleanly separated.

My read: SSI is measured with action-matching on offline benchmarks, so it is a proxy for grounding; the claim that grounding rather than extra preference training caused the gain rests on the SFT ablation.

### How to apply

**When:** you have demonstration trajectories for a screenshot agent and see "success with no effect" errors.

**Steps:**

1. Have the agent write a short list of screen statements before each action (add this to your SFT format).
2. Annotate the demos with per-step statements as diffs between steps.
3. Build stale, lingering and premature text counterfactuals, and image counterfactuals from an element bank.
4. Train with DPO on text pairs plus mDPO on image pairs plus the anchor term, LoRA, 1 epoch.
5. Report SSI next to task success.

**Pitfalls:** keep the anchor term, otherwise the likelihood of the true step may fall; make sure counterfactual pixels are real crops.

**Smallest experiment:** 200 trajectories, text counterfactuals only, on one 7-9B CUA. Check that the agent stops claiming success when an unresponsive toggle leaves the screen unchanged.

Assessment: Try in an experiment. Cheap, offline and ablated against SFT, but shown on one benchmark and two 9B models.

### Connections

The authors' closest prior work: inference-time verification or external critics, preference pairs built from failed trajectories (which need live environments), and rewarding verification of the previous action. New here: grounding as a *reward on the step*, built offline by perturbing the screen, plus the metric SSI. Image-contrast preference training itself is known from mDPO.

**Connections.** Complements idea 9 (CRISP), which improves credit in RL; GPL changes the *step-level objective* for CUAs and needs no rollouts. It is the offline analogue of idea 3 (CUAnything): that environment would let you test whether grounded policies close the GUI-versus-API gap.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [Grounded Policy Learning for Computer Use Agents](https://arxiv.org/abs/2612.04357) — Offline text and image counterfactual preference training on 1K AgentNet trajectories raised OSWorld-Verified success from 37.6% to 48.0% (Qwen3.5-9B) and 63.6% to 68.3% (UI-Venus-2-9B), above an SFT control at 61.2%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-04: +relation combines-with ENV-20261204-03.
- 2026-12-04: created from bulletin 2026-12-04 (#2).
