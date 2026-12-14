```markdown
# SEM3 · LLM Adaptation & Production Optimization

[![License](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![Track](https://img.shields.io/badge/track-Assignment_1B-purple.svg)](#)
[![Variant](https://img.shields.io/badge/variant-4%20·%20Clinical%20Protocol%20Assistant-2ea44f.svg)](#variant-4-execution-status)
[![Status](https://img.shields.io/badge/status-executed%20·%20review_required-orange.svg)](#completion-status)

**Assignment:** Domain LLM Adaptation & Production Optimization

**Variant 4:** Clinical Protocol Assistant

**Model:** `Qwen/Qwen2.5-3B-Instruct`

**Method:** 4-bit QLoRA adaptation, decoding optimization, speculative decoding, and cost benchmarking

---

## Completion status

| Area | Status | Evidence |
|---|:---:|---|
| Corpus preparation | **COMPLETE** | 9 retained documents, 774 pages, 294,731 words |
| Base-model baseline | **COMPLETE** | P1-P3 latency, throughput, and VRAM captured |
| Grounded instruction dataset | **COMPLETE** | 630 examples; deterministic 80/20 split |
| QLoRA training | **COMPLETE** | Adapter C trained for 3 epochs |
| Comparative evaluation | **COMPLETE** | Base, NF4 control, and Adapter C measured |
| Decoding sweep | **COMPLETE** | 7 strategies benchmarked |
| Speculative decoding | **COMPLETE** | 4 proposal-length settings evaluated |
| Production benchmark | **COMPLETE** | P1-P10 latency, VRAM, throughput, and cost measured |
| Clinical disclaimer compliance | **FAILED** | Measured disclaimer rate: 0% across Adapter C P1-P3 and held-out runs |
| Source-citation compliance | **FAILED** | Adapter C measured 0% citation rate in P1-P3 and held-out runs |

> [!IMPORTANT]
> The notebook was executed and all major measurements were produced. However, the delivered output is **not yet compliant** with the required clinical-grounding and disclaimer criteria. The numbers below are a verified audit of the run, not a claim that the assignment is fully passed.

---

## Executive snapshot

```mermaid
xychart-beta
    title "Production throughput: P1-P10"
    x-axis ["NF4 base", "NF4 + speculative", "Adapter C + NF4"]
    y-axis "Tokens / second" 0 --> 12
    bar [10.85, 11.33, 8.24]
```

```mermaid
xychart-beta
    title "Corpus reduction pipeline"
    x-axis ["Inventory", "Extracted", "Cleaned", "Length", "Final"]
    y-axis "Retained words" 0 --> 500000
    bar [459121, 459121, 308224, 308224, 294731]
```

| Metric | Result |
|---|---:|
| Source PDFs | 15 |
| Retained guidelines | 9 |
| Retained pages | 774 |
| Retained words | 294,731 |
| Instruction pairs | 630 |
| Training examples | 504 |
| Evaluation examples | 126 |
| Adapter trainable parameters | 12,091,392 |
| Trainable parameter ratio | 0.3903% |
| Training time | 14.59 minutes |
| Training peak VRAM | 9.82 GB |
| Best speculative throughput | 9.74 tok/s |
| Best production throughput | 11.33 tok/s |
| Lowest production cost | ₹85.81 per 1M tokens* |

\*Recalculated using the assignment's ₹3.50/hour cloud rate.

---

## System architecture

```mermaid
flowchart LR
    A["15 clinical PDFs"] --> B["Inventory + PDF extraction"]
    B --> C["Layout cleanup"]
    C --> D["Length + English filtering"]
    D --> E["Deduplication"]
    E --> F["9-document, 774-page corpus"]
    F --> G["630 grounded instruction pairs"]
    G --> H["80/20 deterministic split"]
    H --> I["Qwen2.5-3B-Instruct"]
    I --> J["QLoRA Adapter C"]
    J --> K["Comparative evaluation"]
    K --> L["Decoding benchmark"]
    L --> M["Speculative decoding"]
    M --> N["Production P1-P10 benchmark"]
```

---

## Part A · Corpus and baseline

### A1 · Corpus audit

| Stage | PDFs active | Pages retained | Words retained | Documents removed |
|---|---:|---:|---:|---:|
| Inventory | 15 | 1,258 seen | 0 | 0 |
| Extraction | 15 | 1,231 | 459,121 | 0 |
| Layout cleanup | 15 | 839 | 308,224 | 0 |
| Length filter | 10 | 839 | 308,224 | 5 |
| English pass | 10 | 839 | 308,224 | 0 |
| Deduplication | 9 | 774 | 294,731 | 1 |

Layout cleanup removed 419 pages. The deduplication stage removed 13,493 words.

### A2 · Base-model baseline

| Metric | Result |
|---|---:|
| Parameters | 3,085,938,688 |
| Decoder layers | 36 |
| Hidden size | 2,048 |
| Vocabulary size | 151,936 |
| P1-P3 peak VRAM | 5.77 GB |
| Mean throughput | 6.70 tok/s |
| Mean latency | 39.32 s |
| Source-citation rate | 0% |
| Disclaimer rate | 0% |

The notebook used float16 on the T4 in this run. This is a hardware-driven precision deviation from the assignment's bfloat16 baseline specification.

---

## Part B · Dataset and QLoRA adaptation

### B1 · Instruction dataset

| Source | Generated rows |
|---|---:|
| WHO TB Module 6 | 86 |
| WHO Hypertension in Adults | 86 |
| WHO Guidelines on TB | 86 |
| CDC TB Treatment Recommendations | 86 |
| CDC Infection Control | 86 |
| ICMR Type 2 Diabetes | 79 |
| NICE Pneumonia | 67 |
| CDC Outpatient Infection Prevention | 34 |
| NICE Pneumonia · Next Version | 20 |
| **Total** | **630** |

The split is deterministic with seed `42`: 504 training examples and 126 evaluation examples.

### B2 · Adapter C training

| Setting | Value |
|---|---:|
| LoRA rank / alpha | 32 / 32 |
| Target modules | `q_proj`, `v_proj`, `o_proj` |
| LoRA dropout | 0.05 |
| Epochs | 3 |
| Learning rate | `2e-4` |
| Effective batch size | 16 |
| Maximum sequence length | 512 |
| Trainable parameters | 12,091,392 |
| Training time | 14.59 min |
| Peak VRAM | 9.82 GB |
| Final training loss | 1.6379 |

```mermaid
xychart-beta
    title "QLoRA training loss"
    x-axis ["Step 10", "20", "30", "40", "50", "60", "70", "80", "90", "96"]
    y-axis "Training loss" 1 --> 2.5
    bar [2.2950, 1.8541, 1.6388, 1.6028, 1.4702, 1.5542, 1.4516, 1.4822, 1.5004, 1.6379]
```

### B3 · Adapter comparison

| Configuration | Source citations | Disclaimer | Mean latency | Throughput |
|---|---:|---:|---:|---:|
| Base 16-bit | 0% | 0% | 39.32 s | 6.70 tok/s |
| NF4 control | 0% | 0% | 25.10 s | 10.27 tok/s |
| Adapter C | 0% | 0% | 31.13 s | 8.22 tok/s |
| NF4 held-out 20 | 5% | 0% | 20.46 s | 10.68 tok/s |
| Adapter C held-out 20 | 0% | 0% | 25.92 s | 8.49 tok/s |

**Measured result:** NF4 improves throughput and latency, while Adapter C does not add the required citation or disclaimer behavior in this run.

---

## Part C · Inference optimization

### C1 · Decoding strategies

| Strategy | Latency | Throughput | Distinct-2 |
|---|---:|---:|---:|
| Greedy | 18.1415 s | 8.29 tok/s | 0.7630 |
| Beam search, b=4 | 18.0233 s | 8.33 tok/s | 0.5265 |
| Top-K, k=40 | 17.6663 s | 8.49 tok/s | 0.9172 |
| Top-P, p=0.9 | 17.5508 s | 8.55 tok/s | 0.8424 |
| Temperature 0.3 | 17.6119 s | 8.52 tok/s | 0.8283 |
| Temperature 0.7 | 17.7742 s | 8.44 tok/s | 0.8703 |
| Temperature 1.2 | 17.7216 s | 8.47 tok/s | 0.9485 |

Top-P achieved the highest measured throughput at 8.55 tok/s.

### C2 · Speculative decoding

| Proposal length | Latency | Throughput | Speedup |
|---:|---:|---:|---:|
| No draft | 17.8969 s | 8.39 tok/s | 1.00x |
| k=3 | 15.4105 s | 9.74 tok/s | 1.16x |
| k=5 | 15.6057 s | 9.62 tok/s | 1.15x |
| k=10 | 15.4803 s | 9.70 tok/s | 1.16x |
| k=20 | 15.4147 s | 9.74 tok/s | 1.16x |

`k=3` provides roughly 16% higher throughput and 14% lower latency than the no-draft baseline.

### C3/C4 · Production economics

| Configuration | Peak VRAM | Latency | Throughput | Cost @ ₹3.00/hr | Cost @ ₹3.50/hr |
|---|---:|---:|---:|---:|---:|
| 4-bit NF4 base | 6.12 GB | 13.8295 s | 10.85 tok/s | ₹76.83 / 1M | ₹89.61 / 1M |
| 4-bit NF4 + speculative k=3 | 6.16 GB | 13.6066 s | 11.33 tok/s | ₹73.54 / 1M | ₹85.81 / 1M |
| Adapter C + NF4 + speculative k=3 | 6.16 GB | 18.9369 s | 8.24 tok/s | ₹101.13 / 1M | ₹117.99 / 1M |

The NF4 + speculative configuration was the fastest and least expensive production setting. The combined adapter stack used more latency and more memory than the NF4-only configuration in this benchmark.

---

## Variant 4 execution status

The required Variant 4 disclaimer is:

> This output is for educational/reference purposes only and must not replace professional clinical judgment.

**Execution result:** the exact disclaimer was not measured in generated P1-P3 or held-out outputs. Source-citation behavior was also not achieved for Adapter C.

### Required follow-up

- [ ] Enforce the exact disclaimer in every response at generation time.
- [ ] Add source-document metadata and citations to adapter targets.
- [ ] Re-train or apply prompt/post-processing safeguards.
- [ ] Re-run P1-P3 and the held-out 20-question evaluation.
- [ ] Confirm 100% disclaimer and citation presence.
- [ ] Re-export the loss and benchmark artifacts.

---

## Repository evidence

- [Executed notebook — vaibhav_dev branch](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/blob/vaibhav_dev/Assignment_1B_Variant4_GitHub_Colab_v01.ipynb)
- [Rendered notebook PDF](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/blob/vaibhav_dev/Assignment_1B_Variant4_GitHub_Colab_v01.pdf)
- [Assignment brief](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/blob/vaibhav_dev/Assignment-1B%20LLM%20Adaptation%20%20Production%20Optimization.pdf)
- [Corpus preparation branch](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/tree/rohith/feature/data_prep)
- [Generated CSV and benchmark artifacts](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/tree/vaibhav_dev/output)

---

## Notes

- The B3 source-citation and disclaimer checks were defined by the notebook and reported in the comparison artifacts.
- The ₹3.50/hour INR cost is recomputed from measured throughput using `(1,000,000 / tok/s) / 3,600 × 3.50`.
- Distinct-2 is a diversity metric and is not a clinical correctness metric.
- Recorded cost and VRAM values depend on the Colab T4 runtime; they are run-specific evidence.

## License

Licensed under the [Apache License 2.0](LICENSE).
```
