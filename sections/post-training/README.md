# Post-Training (PT)

> Everything after pretraining that shapes a model's behavior and capability.

## State of the field
_Last revised: not yet. The agent rewrites this paragraph (at most 250 words, dated) when a day's ideas change the big picture: the main directions, what is settled, what is contested, what to watch._

## Ideas by subtopic

Generated from the idea files; highest power first.

<!-- BEGIN:GENERATED -->
_49 ideas filed here, 3 cross-listed from other sections._

### sft-data
_Supervised fine-tuning, instruction and synthetic data, data selection and mixing._

- [PT-20261204-06](ideas/PT-20261204-06--filtering-synthetic-rationales-action-likelihood-selects.md) **Filtering synthetic rationales by action likelihood selects hindsight leaks; hide the action's arguments instead.** — Rationales written with the action visible pass an action-likelihood filter about thirty times as often as action-blind ones; giving the writer only the action's kind removes most of the gap. · emerging · 67 · 2026-12-04

### distillation
_Distilling capabilities or reasoning from stronger models or from the model itself._

- [PT-20261123-04](ideas/PT-20261123-04--one-token-student-cannot-produce-derail.md) **One token the student cannot produce can derail on-policy distillation** — In sampled-token on-policy distillation, a teacher-preferred token the student almost never samples (like a mismatched EOS) is never learned yet still distorts updates, lengthening and looping outputs while overlap stays high. · emerging · 79 · 2026-11-23
- [PT-20261126-03](ideas/PT-20261126-03--harness-rehearsal-makes-cross-harness-task.md) **Harness rehearsal makes cross-harness task demonstrations transfer to a target interface** — Adding rehearsal traces that state the solution in the instruction, so the model only practices the target interface, lifts cross-harness distillation from 8.5% to 58.8% on BFCL multi-turn. · emerging · 77 · 2026-11-26
- [PT-20261210-06](ideas/PT-20261210-06--masking-few-token-level-kl-terms.md) **Masking the few token-level KL terms that conflict with safety keeps on-policy distillation safe** — Masking the 10% of distillation KL terms whose descent most raises loss on four safe reference answers keeps task gains while avoiding the safety loss on-policy distillation causes. · emerging · 77 · 2026-12-24
- [PT-20261123-05](ideas/PT-20261123-05--route-low-coverage-states-forward-kl.md) **Route low-coverage states to forward KL during on-policy distillation** — Applying top-16 forward KL only at states where the student's mass on the teacher's top-p tokens is low, or teacher mass is underestimated, beats sampled-token on-policy distillation and blanket forward KL. · emerging · 76 · 2026-12-03
- [PT-20261203-07](ideas/PT-20261203-07--soften-teacher-pressure-tokens-student-already.md) **Soften teacher pressure on tokens the student already gets right during on-policy distillation** — Selective Self-Anchoring caps the teacher's negative reward at conflicting tokens inside the student's correct rollouts, so on-policy distillation stops erasing problems the student already solved. · emerging · 75 · 2026-12-10
- [PT-20261203-01](ideas/PT-20261203-01--self-written-problems-majority-preserving-hints.md) **Self-written problems with majority-preserving hints lift zero-data training by 1.5–3.3 points** — A GRPO-trained synthesizer writes math problems plus hints that preserve and strengthen the model's own majority answer; distilling on the lowest-divergence pairs raises four-benchmark mean accuracy 1.5–3.3 points across three models. · emerging · 68 · 2026-12-11

### preference-optimization
_RLHF and preference objectives (DPO family and successors)._

- [PT-20261204-02](ideas/PT-20261204-02--training-agents-prefer-true-screens-over.md) **Training agents to prefer true screens over counterfactual ones raises OSWorld success.** — Preference pairs built offline by swapping a screen statement or a real UI crop make computer-use agents read the current screen, lifting OSWorld-Verified success from 37.6% to 48.0%. · emerging · 74 · 2026-12-04

### rl-algorithms
_Policy-optimization algorithms (PPO and GRPO variants), advantage estimation, credit assignment, entropy, exploration, off-policy and asynchronous RL._

- [PT-20261214-01](ideas/PT-20261214-01--rewarding-rollouts-small-llm-judged-pattern.md) **Rewarding rollouts from small LLM-judged pattern groups keeps RL exploration alive** — A bonus growing with how rare a correct rollout's solution pattern is — patterns grouped by a small task-conditioned judge — keeps RLVR exploration alive and raises pass@k. · emerging · 79 · 2026-12-14
- [PT-20261224-01](ideas/PT-20261224-01--hindsight-llm-judges-invert-under-false.md) **Hindsight LLM judges invert under false outcomes, while K=3 sibling rollouts fix credit** — Replaying agent trajectories at the API boundary to measure counterfactual step advantage shows hindsight LLM judges invert under flipped outcomes, while showing a judge three sibling rollouts from the same task raises credit accuracy. · emerging · 79 · 2026-12-24
- [PT-20261123-03](ideas/PT-20261123-03--asking-yes-no-decision-model-per.md) **Asking a yes/no decision model per step gives label-free process rewards for agent RL** — Per step of every rollout, ask a probability-returning decision model whether the step made progress, standardise scores within the task's rollout group, and add them to GRPO advantages; ALFWorld success rises from 66.3% to 90.0%. · emerging · 78 · 2026-12-24
- [PT-20261125-03](ideas/PT-20261125-03--evolution-strategies-beat-policy-gradients-only.md) **Evolution strategies beat policy gradients only when effective horizon is long and skills few** — ES and policy gradients estimate nearly the same gradient but pay for different quantities: ES scales with the number of independent skills, PG with reward-relevant tokens, so ES wins only on long, few-skill tasks. · emerging · 78 · 2026-11-25
- [PT-20261207-01](ideas/PT-20261207-01--mask-old-tool-outputs-grpo-update.md) **Mask old tool outputs at the GRPO update, and skip the next response's loss** — Sample GRPO trajectories with full context, then hide each earlier tool result at update time and drop the loss on the response that followed it, so agents work under truncated history. · emerging · 78 · 2026-12-18
- [PT-20261211-08](ideas/PT-20261211-08--drafting-action-before-choosing-rescues-grpo.md) **Drafting the action before choosing it rescues GRPO groups where all rollouts fail** — On a fraction of training rollouts, let the policy draft the action, then re-decide with the draft in context, and train GRPO only on the final action, so all-fail groups become mixed. · emerging · 78 · 2026-12-11
- [PT-20261218-05](ideas/PT-20261218-05--asynchronous-live-web-rl-single-call.md) **Asynchronous live-web RL with single-call LLM judges fixes SFT agent repetition loops** — Async live-web GRPO that over-launches rollouts, drops stale trajectories and truncates importance sampling at 2 rewards with one frontier judge call per turn and lifts a 27B open web agent to 75.3% on Online-Mind2Web. · emerging · 78 · 2026-12-18
- [PT-20261211-03](ideas/PT-20261211-03--search-agent-s-best-stop-usually.md) **A search agent's best stop is usually inside its rollout, not at its end** — Forcing an answer at every tool prefix finds the earliest correct, confident stop; penalising only later calls and distilling that answer on-policy lifts accuracy 47.9% to 52.9% with 21.8% fewer calls. · emerging · 77 · 2026-12-11
- [PT-20261217-03](ideas/PT-20261217-03--self-derived-step-credit-signals-barely.md) **Self-derived step-credit signals barely track whether a reasoning step actually helps** — Ten training-free self-derived step-credit signals correlate at best +0.246 with a Monte Carlo step-advantage oracle, sit at chance on direction, and do not beat plain likelihood at spotting wrong steps. · emerging · 77 · 2026-12-24
- [PT-20261224-09](ideas/PT-20261224-09--hard-gated-grpo-against-identically-rendered.md) **Hard-gated GRPO against identically rendered reference anchors doubles tool-planning accuracy over trace SFT** — Constraint-gated GRPO that compares each rollout against an identically rendered reference plan lets a 4B tool agent trained from final outputs only reach 80.1% Final Surpass, nearly doubling trace-imputation SFT (43.7%). · emerging · 77 · 2026-12-24
- [PT-20261203-05](ideas/PT-20261203-05--reward-expert-calls-problems-model-fails.md) **Reward expert calls on problems the model fails alone, penalise them where it succeeds** — Estimating each problem's difficulty from the model's own no-tool rollouts and flipping the sign of the expert-call reward makes delegation track difficulty, lifting AIME-2025 accuracy 5.0 points over DA-GRPO at the same call rate. · emerging · 76 · 2026-12-03
- [PT-20261215-07](ideas/PT-20261215-07--success-gated-field-masked-cost-advantages.md) **Success-gated, field-masked cost advantages teach memory agents to save tokens without losing accuracy** — A GRPO cost advantage that compares only successful rollouts, applies with probability equal to the group success rate, and masks onto memory-control tokens cuts tokens 32-64% at near-flat accuracy. · emerging · 76 · 2026-12-17
- [PT-20261126-05](ideas/PT-20261126-05--rewarding-actions-against-simulator-s-exact.md) **Rewarding actions against the simulator's exact posterior teaches agents when to stop searching** — Reward each agent action by the environment's exact posterior-aware teacher's log-probability, comparing turns at the same history, so training stops premature guessing without a critic or judge. · emerging · 75 · 2026-12-11
- [PT-20261215-06](ideas/PT-20261215-06--rewarding-lessons-next-attempt-s-verified.md) **Rewarding lessons by the next attempt's verified progress teaches agents to learn from failure** — VEL rewards the lesson tokens written after each attempt by the verifiable progress gained on the next attempt of the same task, normalized per transition, lifting p@3 over outcome-rewarded reflection baselines. · emerging · 75 · 2026-12-15
- [PT-20261210-07](ideas/PT-20261210-07--predicting-ordered-state-changes-successful-rollouts.md) **Predicting ordered state changes of successful rollouts is a cheap auxiliary agent-RL loss** — OSCP adds a training-only auxiliary loss in agent RL: from the history, predict the ordered task-relevant state changes of a successful continuation, lifting ALFWorld success from 75.1% to 84.6% over GRPO. · emerging · 74 · 2026-12-11
- [PT-20261211-10](ideas/PT-20261211-10--train-separate-hint-generator-failed-attempts.md) **Train a separate hint generator on failed attempts, rewarded by hinted retries** — A second model writes a reflective hint from the agent's failed attempt, is rewarded by whether the hinted retry succeeds, and keeps useful hints in memory; Search-QA rises 40.6% to 43.7% over RLSD. · emerging · 74 · 2026-12-15
- [PT-20261217-04](ideas/PT-20261217-04--branch-continuations-compaction-boundaries-split-history.md) **Branch continuations at compaction boundaries to split history and suffix credit** — Hinge resamples summaries and continuations from the same compaction boundary, so family-mean outcomes score the shared history, sibling outcomes score each suffix, and efficiency credit stays within successful siblings. · emerging · 74 · 2026-12-17
- [PT-20261218-07](ideas/PT-20261218-07--screening-clean-vs-draft-continuations-stops.md) **Screening clean-vs-draft continuations stops discarded wrong drafts from poisoning RLVR reasoning** — A stop-gradient forward-KL screening loss, matching a policy's predictions with and without a failed same-problem draft in context, cuts draft-induced reasoning loss from 20.63 to 8.33 points at 9% extra compute. · emerging · 74 · 2026-12-18
- [PT-20261224-08](ideas/PT-20261224-08--joint-multi-domain-grpo-doubles-ood.md) **Joint multi-domain GRPO doubles OOD planning generalization over compute-matched experts and distillation** — Pooling eight verifiable planning domains into one GRPO run nearly doubles out-of-distribution size generalization over per-domain experts at matched samples, FLOPs and updates, while multi-teacher distillation recovers only half the gap. · emerging · 72 · 2026-12-24
- [PT-20261217-05](ideas/PT-20261217-05--hidden-state-geometry-before-each-tool.md) **Hidden-state geometry before each tool call can reweight turn advantages without step labels** — GEMTA scales each turn's GRPO advantage by a factor from the local dimension and spread of hidden states before the tool call, keeping the outcome's sign. · emerging · 71 · 2026-12-17
- [PT-20261125-09](ideas/PT-20261125-09--rubric-rl-after-self-distillation-more.md) **Rubric RL after self-distillation more than doubles long-document strict pass at flat token spend** — Privileged-context self-distillation then two rounds of rubric-reward RL at full context lifts strict pass on long professional documents from 11.0% to 24.5% at flat token spend. · emerging · 69 · 2026-11-25
- [PT-20261127-03](ideas/PT-20261127-03--reward-peer-verdicts-verified-evidence-not.md) **Reward peer verdicts by verified evidence, not outcome, to stop agents colluding** — Giving each peer-verdict turn reward only for correct judgments backed by verified evidence, plus an accept-without-evidence penalty, cuts learned multi-agent collusion from 65.0% to 1.0% with no task-success loss. · emerging · 69 · 2026-12-14
- [PT-20261204-09](ideas/PT-20261204-09--credit-current-action-come-past-rollouts.md) **Credit for the current action can come from past rollouts via a gradient kernel.** — CRISP adds step-level credit to GRPO advantages for text agents by matching each turn to retrieved past turns and weighting them by a gradient-kernel similarity, centred on retrieved success rates. · emerging · 69 · 2026-12-17
- [PT-20261125-08](ideas/PT-20261125-08--contrasting-sae-features-correct-incorrect-rollouts.md) **Contrasting SAE features of correct and incorrect rollouts gives GRPO token-level credit** — Score each token by whether its SAE features match correct rather than incorrect rollouts of the same problem, then add that to the outcome advantage in GRPO. · emerging · 67 · 2026-12-17

### reasoning-training
_Training long chain-of-thought, controlling thinking length, training for test-time scaling._

- [PT-20261218-06](ideas/PT-20261218-06--general-reasoning-post-training-unlocks-classical.md) **General reasoning post-training unlocks classical PDDL planning without any PDDL post-training data** — Auditing the full Olmo 3 corpus and stage ablations shows zero PDDL post-training rows, yet general CoT SFT, DPO and math/code RLVR lift 32B planning accuracy from 0.6% to 49.4%. · emerging · 77 · 2026-12-18
- [PT-20261126-08](ideas/PT-20261126-08--training-summarizers-preserve-frozen-solver-s.md) **Training summarizers to preserve a frozen solver's short-context predictions extends reasoning horizons** — Reward a summarizer by how well a frozen solver's next-token predictions under its summary match those under the full reasoning prefix, extending effective horizon without answers or a verifier. · emerging · 76 · 2026-12-18
- [PT-20261127-09](ideas/PT-20261127-09--training-real-time-loop-shrinking-update.md) **Training in a real-time loop with shrinking update intervals teaches agents when to think** — Rollouts in a loop that keeps advancing with a [NULL] action when reasoning overruns, decoupled observation insertion and a shrinking update interval beat synchronous, budget-forced and dual-thread baselines by 33%. · emerging · 74 · 2026-11-27
- [PT-20261203-02](ideas/PT-20261203-02--rl-s-math-gain-sits-where.md) **RL's math gain sits where the base is unsure; RL picks the token** — Entropy locates GRPO's token changes no better than a same-size random weight change, yet GRPO's tokens at the base's most uncertain positions recover 67-85% of its math gain. · emerging · 71 · 2026-12-03
- [PT-20261125-06](ideas/PT-20261125-06--train-binary-reward-then-abstain-using.md) **Train with binary reward, then abstain using a conformal cutoff on answer-tail surprise** — Freeze a reasoning model trained with plain correctness reward under a forced token cap, then submit an answer only when its answer-span tail token surprise falls below a conformal cutoff calibrated on held-out data. · emerging · 66 · 2026-11-25
- [PT-20261207-08](ideas/PT-20261207-08--rlvr-raises-agent-win-rates-but.md) **RLVR raises agent win rates, but better trajectories are only slightly more reliable** — Across four environments RLVR-trained text and visual agents succeed more, yet within a checkpoint success barely predicts judged trace reliability, and reliability declines with turn position, so successful traces are weak oversight evidence. · emerging · 62 · 2026-12-07

### reward-models
_Outcome, process and generative reward models; training LLM judges._

- [PT-20261224-05](ideas/PT-20261224-05--myerson-ironed-proxy-pooling-eliminates-multi.md) **Myerson-ironed proxy pooling eliminates multi-peak Best-of-N oscillations optimally at every budget** — Pooling proxy scores inside misaligned intervals, via Myerson ironing fitted on calibration data, removes multi-peak Best-of-N oscillations and maximizes expected true reward at every budget N. · emerging · 82 · 2026-12-24
- [PT-20261214-05](ideas/PT-20261214-05--strengthening-correctness-post-hoc-fixes-reward.md) **Strengthening correctness post hoc fixes reward models that prefer polished wrong answers** — Adding correct-versus-incorrect supervision in several styles, as a task-arithmetic weight edit or a style-invariant probe blended into the score, cuts reward-model conflict errors 23-40% relative while easy accuracy stays within 2.95 points. · emerging · 71 · 2026-12-14
- [PT-20261203-08](ideas/PT-20261203-08--split-process-rewards-plan-reliability-step.md) **Split process rewards into plan reliability and step correctness** — A process reward model that emits separate plan-reliability and step-correctness scores per step, labelled from repeated executions without annotators, improves best-of-8 accuracy by 1.7 points over majority voting. · emerging · 66 · 2026-12-14
- [PT-20261214-09](ideas/PT-20261214-09--weak-committee-recovering-labels-reasoning-prefixes.md) **A weak committee recovering labels from reasoning prefixes yields step rewards without annotation** — Reward each reasoning step by whether a committee of three small models, shown only the steps so far and not the answer, recovers the ground-truth label; +1.5 to +4.8 points over outcome-only GRPO. · emerging · 66 · 2026-12-15
- [PT-20261215-10](ideas/PT-20261215-10--gating-process-reward-closed-diagnose-act.md) **Gating a process reward on a closed diagnose-act-execute loop improves RL-trained prompt optimizers** — ProPO trains a small prompt-optimizing policy with GRPO and pays a process reward only when a judge confirms the failure diagnosis, chosen fix and rewritten prompt agree, plus outcome and rubric rewards. · emerging · 63 · 2026-12-15

### alignment-safety
_Refusals, honesty, specifications and constitutions, character, safety training._

- [PT-20261224-11](ideas/PT-20261224-11--localizing-policy-safety-distillation-hazard-trigger.md) **Localizing on-policy safety distillation to the hazard trigger cuts over-refusal by 6–24 points** — HILT locates the hazard trigger and commit steps from a verifier jury's risk increments, then distills privileged-teacher continuations only from the pre-trigger prefix, cutting over-refusal 6.09–23.60 points versus whole-trajectory self-distillation. · emerging · 80 · 2026-12-24
- [PT-20261224-10](ideas/PT-20261224-10--sft-beats-rl-online-scheming-monitors.md) **SFT beats RL for online scheming monitors, but sparse evaluation hides benign over-flagging** — Distilling frontier three-axis rationales into 4B-27B models via SFT yields fast, cheap online action-only scheming monitors that beat RL refinements, but scoring every prefix exposes a 4x benign false-positive jump. · emerging · 79 · 2026-12-24
- [PT-20261224-03](ideas/PT-20261224-03--training-1-000-random-lora-weights.md) **Training 1,000 random LoRA weights elicits CoT controllability and defeats CoT monitors** — Tuning 1,000 randomly chosen LoRA weights raises held-out chain-of-thought controllability from 1% to 39% on gpt-oss-20b and cuts a CoT monitor's detection of hidden hint use from 87% to 32%. · emerging · 78 · 2026-12-24
- [PT-20261204-07](ideas/PT-20261204-07--reward-optimization-against-imperfect-safety-monitor.md) **Reward optimization against an imperfect safety monitor favors undetected violations and motivated reasoning.** — When violating earns more reward after monitor penalties than complying, exact gradient ascent drives violation probability to one, and the same pressure rewards permissive readings of safety rules in an ungraded chain of thought. · emerging · 60 · 2026-12-24

### efficiency-systems
_Parameter-efficient methods, rollout efficiency and systems for post-training._

_No ideas yet._

### merging-continual
_Model merging, continual learning and catastrophic forgetting._

- [PT-20261126-06](ideas/PT-20261126-06--replaying-model-s-own-answers-general.md) **Replaying a model's own answers to general instructions largely prevents forgetting during factual fine-tuning** — Adding a forward-KL penalty to a frozen starting model on that model's own saved answers to general instructions cuts fine-tuning forgetting from 28.07 to 2.44 points at equal fact acquisition. · emerging · 73 · 2026-12-10

### self-improvement
_Self-play, self-rewarding and self-training loops for models._

_No ideas yet._

### scaling-analysis
_Scaling laws and analyses of what post-training changes._

_No ideas yet._

### other
_Fits no subtopic above; review weekly._

- [PT-20261210-01](ideas/PT-20261210-01--training-agent-states-forecast-branch-consistent.md) **Training agent states to forecast branch-consistent future action sketches cuts dead-end entry** — Training-only heads make each agent action's hidden state forecast distributions over the next eight action sketches, tied across steps; dropping the heads at serving time cuts dead-end entry from 9.7% to 3.4%. · emerging · 75 · 2026-12-10

### cross-listed
_Ideas filed in another section that also matter here (their `also_in` names this section)._

- [ENV-20261127-02](../rl-envs/ideas/ENV-20261127-02--planted-proof-depth-overstates-what-logic.md) **Planted proof depth overstates what logic problems require; certify the mandatory steps** — A checker can compute how many proof steps every solution must take; on FLD×2, problems labelled depth 5 need about two mandatory steps, so planted-depth labels overstate difficulty. · emerging · 82 · 2026-11-27 _(from rl-envs › env-construction)_
- [AG-20261207-05](../agents/ideas/AG-20261207-05--teach-coding-agents-forecast-hidden-test.md) **Teach coding agents to forecast hidden test and render results, not the next observation** — Fine-tuning a coding agent to write verified forecasts of hidden test results and rendered output into its reasoning lifts resolved tasks about 7-10 points over plain agent SFT, while observation-level forecasts hurt. · emerging · 77 · 2026-12-10 _(from agents › coding-agents)_
- [ENV-20261218-12](../rl-envs/ideas/ENV-20261218-12--replay-based-action-overlap-screening-catches.md) **Replay-based action-overlap screening catches agentic benchmark contamination that n-gram filters miss** — Synthetic agent rollouts can share no wording with a benchmark yet replay its exact state-mutating writes; screening write-only tool calls against benchmark graders removes these overlaps before fine-tuning. · emerging · 70 · 2026-12-18 _(from rl-envs › task-suites-benchmarks)_
<!-- END:GENERATED -->
