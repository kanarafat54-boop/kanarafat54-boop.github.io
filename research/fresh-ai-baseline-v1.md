# Fresh AI: Engineering Baseline, Training Evidence, and Open Research Questions

**Report ID:** FRESH-AI-TR-001  
**Version:** 1.0  
**Prepared:** 11 December 2026  
**Author:** Memphis Arafat  
**Project:** Fresh Tech / Fresh AI  
**Evidence snapshot:** Fresh Web Lite repository `f785fac1247b9abc7f693958e7a5a7560cf40347`  
**Status:** Public technical baseline; not peer reviewed

## Abstract

This report records the engineering and model-training state of Fresh AI as represented in the public project repository at the evidence snapshot above. It separates implemented software foundations from model capability claims and summarizes two documented from-scratch training stages: Run 3 and Run 4. Run 3 reports a 49,947,136-parameter decoder trained on a screened corpus, with final held-out language-model perplexity of 42.0. Its recorded qualitative samples were fluent-looking but not reliably correct or on-topic. Run 4 completed a further fine-tuning experiment and passed several artifact-integrity checks, but its Fresh-fact recall evaluation was contaminated by answer overlap between training targets and evaluation references. Its general-language perplexity measures regressed relative to its paired Run 3 baseline. The project therefore correctly retains the model status `training-required` and does not promote either checkpoint to production.

The central conclusion is deliberately limited: Fresh AI has a substantial software architecture and a documented experimental training pipeline, but the available evidence does not demonstrate a production-ready trained model, general reasoning capability, safe autonomous action, or superintelligence.

## 1. Scope and method

This is a repository-grounded engineering report, not an independent reproduction. It was prepared by reviewing the project README and the following version-controlled technical records:

- Operational baseline
- Fresh AI readiness audit
- Run 3 training record
- Run 4 audit
- Run 5 independent-evaluation protocol
- Continuous-learning implementation contract

The evidence snapshot is the repository's `main` commit shown above. Results in this report are transcribed and interpreted from those records; the author has not independently rerun the training jobs or re-created the original hardware environment for this report.

## 2. System architecture: what exists in source

The operational records describe a unified Fresh AI product surface and a request path centered on `/api/ai/ask`, with a gateway responsible for context assembly, intent, evidence, capability resolution, planning, verification and governance decisions.

The repository contains code boundaries for conversation, research/search, file handling, memory, safety/approval, media and model-training workflows. The capability registry distinguishes implemented foundations from contracted or training-required capabilities. That distinction matters: the presence of a route, component, adapter or registry entry does not by itself prove that the corresponding end-to-end production flow works.

The operational baseline explicitly identifies several verification gaps, including authenticated and guest request tests, real source retrieval and citations, persistence behavior, file and vision flows, and production/device smoke tests. Some capabilities remain contracted rather than executable. The source-level architecture should therefore be described as an implementation foundation with incomplete production verification—not as a fully completed autonomous AI platform.

## 3. Training evidence

### 3.1 Run 3 — from-scratch language-model experiment

The Run 3 record describes a 49.9-million-parameter decoder using RoPE, RMSNorm and SwiGLU, with Fresh's byte-level BPE tokenizer v2. It reports training on 32.3 million train tokens, 0.54 million validation tokens and 96.7 million tokens seen across three epochs, using one NVIDIA T4 GPU.

The recorded final held-out validation loss was 3.74, corresponding to perplexity 42.0. The report also records mild overfitting and flattening gains. Most importantly, qualitative generations were fluent-looking but not reliably correct or on-topic. The project record says the model did not demonstrate reliable knowledge, instruction following, safety or truthfulness.

**Interpretation:** the run demonstrates that a from-scratch training pipeline executed and produced a checkpoint with measurable language-model loss. Perplexity alone does not establish factual accuracy, reasoning, instruction following or useful task performance.

### 3.2 Run 4 — fine-tuning experiment and contamination finding

The Run 4 audit records 654 of 654 planned steps completed, 21,430,272 tokens seen, final train loss 2.732230, held-out language-model loss 3.632761 and perplexity 37.8171. It also records integrity checks for checkpoint and tokenizer hashes, tensor compatibility, finite weights/losses and evaluation configuration consistency.

However, the Fresh-fact recall result is not valid evidence of generalization: the audit found that all 428 evaluation references were identical to training targets, even though question strings and IDs were disjoint. The recorded keyword pass rate of 19.39% must therefore be treated as contaminated and excluded as a promotion metric.

The same audit reports that all four paired general-data perplexity measures worsened after Run 4:

| Evaluation source | Run 3 baseline | Run 4 |
|---|---:|---:|
| Dolly | 52.93 | 56.95 |
| OASST1 | 32.24 | 35.91 |
| English Wikipedia | 48.03 | 52.90 |
| Swahili Wikipedia | 20.01 | 21.80 |

These are paired measures from the Run 4 audit's stated evaluation files and settings. They should not be casually compared with metrics from unrelated manifests or evaluation configurations.

**Interpretation:** Run 4 demonstrates a completed fine-tuning execution and useful artifact-integrity checks, but its Fresh-fact recall evaluation is contaminated and its reported general-language retention measures regressed. It does not establish a general capability improvement.

### 3.3 Run 5 — documented corrective protocol, not a claimed result

The Run 5 document is an evaluation and execution protocol, not evidence that Run 5 completed. It specifies answer-group disjoint splitting, a final-corpus leakage audit against both training and validation data, preservation of Run 3 checkpoint/tokenizer identity, controlled training settings, paired evaluation and additional gates for grounding, abstention, safety, instruction following and serving.

The protocol explicitly says to stop if any answer overlap is found and not to promote a candidate merely because training loss falls or recall rises. This report does not claim that Run 5 has been completed.

## 4. Current model and product readiness

The repository's readiness and operational records state that:

- The model identity is `fresh-unified-1`.
- Its declared `weightsStatus` remains `training-required`.
- The native inference path does not currently serve the experimental checkpoint.
- Run 3 and Run 4 are not approved production checkpoints.
- Independent capability, factuality, grounding, abstention, safety, privacy and regression evaluations remain required.
- A verified native serving backend, checkpoint registration, inference smoke tests and explicit promotion approval remain release gates.

The continuous-learning contract also distinguishes retrieval, feedback collection, reviewed training candidates, offline training and checkpoint promotion. It states that ordinary conversations are not training data by default and that the system must not claim conversations silently changed model weights.

## 5. Research questions and next experiments

The following are proposed research tasks, not completed results:

1. **Leakage-resistant evaluation:** construct answer-group-disjoint training, validation and test partitions; publish exact corpus manifests and hashes; audit the final corpus before tokenization and training.
2. **Capability-specific measurement:** add independent tests for factual accuracy, grounded citation, calibrated abstention, instruction following, multi-turn consistency, coding and tool-use boundaries.
3. **Language retention:** measure English and Swahili separately by source and task; add Luganda only after lawful, quality-reviewed data acquisition and documented evaluation design.
4. **Regression diagnosis:** investigate Run 4's paired perplexity regressions, data replay balance, optimizer settings and learning-rate schedule before selecting another training configuration.
5. **Reproducibility:** publish configuration, tokenizer/checkpoint hashes, dataset provenance, environment details, exact code revision and machine-readable result records for every experiment.
6. **Serving verification:** prove that a registered artifact is the exact artifact loaded by the native inference path; test latency, memory, failure handling and rollback.
7. **Safety and governance:** test privacy, prompt injection, permission boundaries, approval enforcement, audit trails and safe failure behavior independently of language-model loss.

## 6. Limitations

This report is limited by the repository records reviewed. It does not independently verify the original Kaggle hardware session, dataset licenses, source corpus contents, checkpoint files held outside Git, external evaluator outputs or production deployment behavior. Hashes and logs quoted here are reported by project records and have not been independently recomputed from the original artifacts for this publication.

No peer review, external replication, benchmark certification or independent safety assessment is claimed. The report does not establish artificial general intelligence, superintelligence, consciousness, autonomous scientific discovery or any other capability beyond the evidence described.

## 7. Conclusion

The strongest defensible account of Fresh AI at this snapshot is that it has a broad software architecture, a documented from-scratch model-training pipeline, a completed Run 3 experiment and a completed Run 4 fine-tuning experiment whose recall evaluation was contaminated and whose general-language retention metrics regressed. The project records preserve the correct non-promotion decision and identify concrete corrective work.

The next meaningful milestone is not a larger capability claim. It is a clean, leakage-resistant evaluation with reproducible artifacts and independent capability measurements, followed by verified serving only if every required gate passes.

## References

All references below point to version-controlled project records at the evidence snapshot.

1. [Fresh AI operational baseline](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_OPERATIONAL_BASELINE.md)
2. [Fresh AI readiness audit](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_READINESS_AUDIT.md)
3. [Fresh Unified Run 3 training record](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_TRAINING_RUN3.md)
4. [Fresh Unified Run 4 audit](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_RUN4_AUDIT_20261113.md)
5. [Fresh Unified Run 5 independent-evaluation protocol](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_RUN5_INDEPENDENT_EVAL.md)
6. [Fresh AI continuous-learning contract](https://github.com/kanarafat54-boop/fresh-web-lite/blob/f785fac1247b9abc7f693958e7a5a7560cf40347/docs/FRESH_AI_CONTINUOUS_LEARNING_LOOP.md)

---

**Suggested citation**

Arafat, M. (2026). *Fresh AI: Engineering Baseline, Training Evidence, and Open Research Questions* (Version 1.0; FRESH-AI-TR-001). Fresh Tech. https://kanarafat54-boop.github.io/research/fresh-ai-baseline-v1

**Citation note:** This is a project technical report authored and published by the project founder. It is not a peer-reviewed paper.
