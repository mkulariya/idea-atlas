---
id: ENV-20261210-08
title: Gate readability on behavioural agreement and crash parity to keep decompilers faithful
tldr: Rosetta rewards decompiler rollouts by differential-execution agreement, crash parity and anti-invention penalties, granting the readability bonus only when behaviour matches; removing crash and invention terms made silent vulnerability removal 6.1x worse.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: method
tags: [reward-hacking, verifier, rlvr, reward-shaping, differential-execution]
aliases: [Rosetta, crash-parity reward, gated readability bonus, differential-execution reward, Decomp-SDPO]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-10'
sources:
- {arxiv: '2612.12500', title: 'Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution', role: origin}
related:
- {id: ENV-20261210-04, rel: combines-with}
- {id: ENV-20261207-03, rel: alternative-to}
- {id: ENV-20261123-10, rel: combines-with}
superseded_by: null
---

## Summary

LLM decompiler refiners rewrite noisy Ghidra pseudocode into cleaner C, but trained with cross-entropy or sparse unit tests they often produce code that compiles and reads well while behaving differently from the binary, hallucinating struct fields and silently deleting real memory-safety bugs (Crash Absence). Rosetta scores each rollout in a bubblewrap sandbox through four gates: an AST guard that zeroes unsafe constructs before compilation, a behavioural oracle that differential-fuzzes the candidate against the original binary under ASan/UBSan (+0.55 times the pass fraction, +0.18 for crash-parity match), a readability bonus granted only when crash parity matches, and a capped penalty for each invented struct field, type or non-libc callee. On 1,481 frozen C functions it reaches 85.37% re-execution pass on HumanEval-Decompile Track B versus 76.83% for the pre-training backbone at the same effort with 62% fewer tokens, and 91.41% out of distribution (+3.74 points, paired function-clustered 95% CI 0.66 to 6.77). The problem it targets is visible in the baselines: on unseen Zero-Contam functions LLM4Decompile-6.7B compiles 94.9% of outputs with high readability but matches binary behaviour on only 33.1%, and SK2Decompile-6.7B on 49.2%. Ablating the crash-parity and anti-invention terms raises crash absence from 1.75% to 10.71%, 6.1x worse, while removing the readability gate drops ExeBench from 83.85% to 80.77%. Live ASan-verified exploit proofs of concept under an independent auditor reach 78 of 108 against 23 of 108 for raw Ghidra. Use the pattern when you run RL against a verifier whose true goal has side constraints (preserve crashes, do not invent symbols); the caveats are single-function scope, custom benchmarks, and a key gate ablation run on earlier signature-assisted v1 checkpoints rather than the flagship configuration.

## Detail

### Problem

LLM decompiler refiners rewrite noisy Ghidra pseudocode into cleaner C. Trained with cross-entropy or sparse unit tests, they often produce code that compiles and reads well but behaves differently from the binary, hallucinate struct fields and helpers, and silently delete real memory-safety bugs by inserting bounds or null checks that the binary does not have (the paper calls this *Crash Absence*). For security auditing, a cleaner function that no longer crashes is worse than the raw one.

The paper measures this on 1,481 frozen C functions. On unseen functions (Zero-Contam, $n=118$), LLM4Decompile-6.7B compiles 94.9% of outputs with high readability but matches binary behaviour on only 33.1%; AutoDecompiler-6.7B 22.0%; SK2Decompile-6.7B 49.2%.

### Mechanism

**Differential fuzzing.** Run the original function and the candidate on the same generated inputs and compare outputs.

**ASan/UBSan.** Compiler sanitizers that detect memory errors and undefined behaviour at run time. *Crash parity*: if the original crashes on an input, the candidate should too.

**Reward hacking.** The policy raising its reward without achieving the intended goal, here by inserting defensive code or lookup tables.

**GSPO / GRPO variants.** Group-based policy-gradient methods; the paper uses GSPO, DAPO dynamic resampling and Dr. GRPO normalisation, plus a privileged-teacher self-distillation stage (Decomp-SDPO).

Every rollout passes four gates inside a bubblewrap sandbox (the training reward in the flagship stages):

1. **AST guard.** A static check on the C code blocks unsafe preprocessor tricks, 25 forbidden headers, 50 dangerous calls, inline assembly, oversized lookup tables and unguarded `exit()`. Any violation gives $R=0$ before compilation.
2. **Behavioural oracle.** Compile with clang at -O0 with ASan/UBSan, run differential fuzzing (12 dictionary + 20 corpus + 20 fresh inputs in the later stages) and concrete crash-parity triggers. Reward: +0.10 for compiling, +0.55 times the behavioural pass fraction $p_{behav}$, +0.18 times crash-parity match $m$, and -0.15 if a normal input trips a sanitizer.
3. **Gated readability.** Relative clutter reduction over Ghidra, awarded (+0.17 times $g_{read}$) only when $m=1$ on non-degenerate outputs, so syntax cannot be traded for faithfulness.
4. **Anti-invention.** -0.08 per AST-introduced struct field, custom type or non-libc callee absent from Ghidra, the supplied dependencies, standard headers and local defines, capped at -0.32.

The composite: $S=0.10+0.55p_{behav}+0.18m+0.17\,\mathbb 1[m=1\wedge\neg\text{low-entropy}]\,g_{read}-\min(0.32,0.08n_{inv})-0.15\,\mathbb 1[\text{asan}]$ and $R=\mathbb 1[\text{compiled}]\cdot\text{clip}(S,0,1)$, plus a concise-solution bonus and a budget penalty in the last stage.

The training pipeline has four stages on a 3.4B-active rank-32 LoRA over the Inkling-2-Mini backbone: GSPO, privileged-teacher self-distillation, KL-anchored GSPO and length-calibrated GSPO, on 5,908 tasks.

### Why it works

A reward made of one cheap proxy (unit tests, readability) can be raised by behaviours that violate the true goal. Each gate closes one such route: sanitizers and crash parity reward preserving crashes; anti-invention penalises invented symbols; the AST guard blocks table lookups and exits; gating readability on agreement removes the incentive to simplify at the cost of behaviour.

The paper attributes the crash-absence gain to the explicit crash-parity and anti-invention terms. My read: the value is the design rule (every shortcut gets a term or a gate), not these particular constants.

### Evidence

**Setup.** Primary configurations are single-pass greedy, blind (no ground-truth signatures), on Ghidra 12.2 output. Backbone Inkling-2-Mini (26.4B total, 3.4B active). Baselines include the same backbone before post-training, LLM4Decompile, SK2Decompile, AutoDecompiler and frontier APIs.

- HumanEval-Decompile Track B: 85.37% re-execution pass vs 76.83% for the pre-training backbone at the same effort, with 62% fewer tokens; 86.59% at higher effort.
- Out-of-distribution (454 builds, 169 functions): 91.41%, +3.74 points over base (paired, function-clustered 95% CI 0.66 to 6.77).
- Live ASan-verified exploit proofs of concept under an independent auditor: 78 of 108, 3.39x raw Ghidra (23 of 108).

**Gate ablation (Table 7, signature-assisted v1 checkpoints).** Full 4-gate RL: ExeBench 83.85%, Crash Absence 1.75%. Removing Crash-Parity and Anti-Invention: crash absence 10.71% (6.1x), crash-parity fuzz 80.00% to 75.00%. Removing the readability gate: ExeBench 83.85% to 80.77%. Zero-shot base 76.92% ExeBench, crash absence 3.64%; rejection-sampled SFT 80.00%, 1.85%. Removing ASan/UBSan left ExeBench unchanged at 83.85% and Zero-Contam at 94.07% vs 93.22%. Seeds: pooled fuzz accuracy $70.56\pm2.34$% across three seeds on a 1,437-function subset.

### Limitations and open questions

**Authors' limits.** Single-function granularity only (no whole-program decompilation or C++ vtables). RealWorld-CVE consists of synthetic 10 to 25 line CVE-modelled and library-derived functions rather than production binaries. The highest-effort setting uses 6,704 to 9,508 tokens per function (13.7 to 28.3x frontier APIs). Local inference needs the Inkling-2-Mini backbone.

**My read.** A single-author preprint with many custom benchmarks; the gate ablation is on the earlier signature-assisted v1 checkpoints, not the flagship. Comparisons to frontier models depend on prompt details (the paper itself found a 40.62% to 97.92% swing from duplicate typedefs). Evaluate any claim about frontier models with caution.

### How to apply

**When:** you do RL against a verifier where the true goal has side constraints (preserve crashes, do not invent symbols).

**Steps.**
1. List shortcuts a policy could exploit; give each a gate (hard reject) or a penalty.
2. Make secondary rewards (style, brevity, readability) conditional on the primary check passing.
3. Run the verifier in a sandbox with timeouts; unit-test the guard against bypasses.
4. Ablate each term on a small checkpoint to see which shortcut it closes.

**Pitfall.** Heavy verifier runs (fuzz inputs per rollout) set your RL throughput.

**Smallest experiment.** Take 200 functions from your own domain, define a pass-fraction oracle plus one side-constraint term, and compare a model trained with and without the side-constraint on how often it violates that constraint.

Assessment: Watch. The gate-ablation pattern is useful, but the evidence is a single-author preprint with custom benchmarks and the key ablation is on an earlier checkpoint.

### Connections

Named prior work: LLM4Decompile, ReF Decompile, Idioms, SK2Decompile and AutoDecompiler (supervised or unit-test-only RL), DecompileBench and Decompile-Diverge (audits showing compilable does not mean behaviour-matching), and readability metrics such as R2I, which the paper says must be gated on behavioural correctness. The difference: a multi-gate differential-execution reward with crash parity and anti-invention terms, evaluated for vulnerability preservation.

**Connections.** Idea 4 (OfficeRL) uses the same gate-the-score structure for a different artifact. Idea 10 shows that exact post-hoc execution evidence can also train a selector. Alternative to unit-test-only RL (AutoDecompiler) and to LLM-judged readability.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](https://arxiv.org/abs/2612.12500) — Differential-execution RL for decompilation reached 85.37% re-execution pass on HumanEval-Decompile Track B versus 76.83% for the pre-training backbone with 62% fewer tokens, and removing the crash-parity and anti-invention terms raised silent crash absence from 1.75% to 10.71% (6.1x).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-10: created from bulletin 2026-12-10 (#8).
