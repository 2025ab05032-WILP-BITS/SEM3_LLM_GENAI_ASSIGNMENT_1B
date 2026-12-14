You’re right—the README needs to show the project’s objective, how each notebook stage implements it, and the actual outputs that prove what ran. Here is a fuller, evidence-linked version. It includes a workflow diagram and benchmark charts; it also distinguishes execution evidence from clinical-quality proof, since the notebook’s own final check reports a disclaimer failure.

```markdown
# Clinical Protocol Lookup Assistant
## Assignment 1B · Enterprise Variant 4 · Domain LLM Adaptation & Production Optimization

A reproducible Colab workflow that takes a cleaned clinical-guideline corpus through baseline evaluation, QLoRA adaptation, inference optimization, and production-cost measurement. The target use case is helping clinicians look up protocol information from WHO, CDC, NICE, and ICMR guidance.

> **Run status:** The notebook executed its corpus audit, dataset generation, fine-tuning, evaluation, and benchmark cells. It saved the adapter and generated dataset to Google Drive. However, the recorded final integrity check **fails the clinical-disclaimer requirement**. This README reports the measured results as they are; successful execution is not evidence that the assistant is clinically safe or rubric-complete.

## Objective

Demonstrate the end-to-end domain adaptation pipeline required by Assignment 1B:

1. Build and audit a cleaned domain corpus from clinical PDFs.
2. Measure a base model’s behavior on fixed clinical questions.
3. Create a corpus-grounded instruction dataset and fine-tune one QLoRA adapter.
4. Compare the base, quantized control, and adapted model.
5. Measure decoding and speculative-decoding trade-offs.
6. Benchmark quantized and combined configurations for memory, throughput, latency, and INR cost.

The selected use case is **Enterprise Variant 4: Clinical Protocol Lookup Assistant**. The variant requires every generated response to include this exact disclaimer:

> “This output is for educational/reference purposes only and must not replace professional clinical judgment.”

## Workflow

```mermaid
flowchart LR
    A["Clinical PDF sources"] --> B["Corpus preparation<br/>15 PDFs → 9 cleaned guidelines"]
    B --> C["A1 audit<br/>774 pages · 294,731 words"]
    C --> D["A2 baseline<br/>Qwen2.5-3B · P1–P3"]
    C --> E["B1 instruction data<br/>630 pairs · 504 train / 126 eval"]
    E --> F["B2 QLoRA Adapter C<br/>NF4 · r=32 · 3 epochs"]
    D --> G["B3 comparison<br/>baseline / NF4 / Adapter C"]
    F --> G
    G --> H["C1 decoding strategies"]
    H --> I["C2 speculative decoding<br/>0.5B draft · k sweep"]
    I --> J["C3/C4 production benchmark<br/>P1–P10 · memory · speed · cost"]
    J --> K["CSV, plot, adapter, and dataset outputs<br/>Google Drive results folder"]
```

## Repository materials

- [Executed notebook](Assignment_1B_Variant4_GitHub_Colab_v01.ipynb)
- [Rendered notebook output PDF](Assignment_1B_Variant4_GitHub_Colab_v01.ipynb%20-%20Colab.pdf)
- [Assignment 1B brief](Assignment-1B%20LLM%20Adaptation%20%20Production%20Optimization.pdf)
- [Enterprise variants guide](Enterprise_Variants_All_Assignments.pdf)
- [Cleaned corpus and preparation results](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/tree/rohith/feature/data_prep)

The notebook clones the corpus from `rohith/feature/data_prep`. Generated runtime artifacts are saved to:

```text
/content/drive/MyDrive/Assignment_1B_Variant4_Results
```

The executed notebook and its rendered PDF are in this repository branch. The dataset, adapter weights, CSVs, plots, and HTML export are not all tracked here; consult the output directory in the Colab Drive used for the run.

## Implementation and output evidence

Notebook cell labels below refer to the displayed cell titles in the notebook. The rendered PDF contains the execution outputs; generated CSVs and plots are written to the Drive results directory.

### Part A — Corpus and baseline

#### A1 · Corpus audit

The preparation pipeline records counts through inventory, extraction, layout cleanup, length filtering, deduplication, and final corpus stages.

| Stage | Documents | Pages with retained text | Retained words | Evidence |
|---|---:|---:|---:|---|
| Inventory | 15 PDFs | — | — | `results/corpus_statistics.csv` |
| Extraction | 15 | 1,231 | 459,121 | `results/corpus_statistics.csv` |
| Layout cleanup | 15 | 839 | 308,224 | `results/corpus_statistics.csv` |
| Length filter | 10 | 839 | 308,224 | `results/corpus_statistics.csv` |
| Language stage | 10 | 839 | 308,224 | `results/corpus_statistics.csv` |
| Deduplication / final | 9 | 774 | 294,731 | `results/corpus_statistics.csv` |

The audit reports **9 retained guidelines, 774 retained pages, and 294,731 words**. The stage data records 5 documents removed at the length stage; layout cleanup removes 419 pages, and the later deduplication stage removes a further document/pages. See the corpus-statistics output for the stage-level reason counts.

**Notebook segment:** Part A1 / Cell 1  
**Runtime artifact:** `part_a1_corpus_summary.csv` and copied `corpus_statistics.csv`

#### A2 · Base-model baseline

The notebook runs the base model on three clinical prompts without a system prompt, prints its architecture, and records generated text, latency, throughput, and peak VRAM.

| Setting / result | Recorded value |
|---|---:|
| Model | `Qwen/Qwen2.5-3B-Instruct` |
| Parameters | 3,085,938,688 |
| Decoder layers | 36 |
| Hidden size | 2,048 |
| Vocabulary size | 151,936 |
| Baseline prompts | P1–P3 |
| Peak VRAM | 5.77 GB |
| Mean throughput | 6.70 tokens/s |
| Mean latency in later P1–P3 comparison | 39.32 s |
| Baseline source-citation rate | 0% |
| Baseline disclaimer rate | 0% |

**Notebook segment:** Part A2 / Cell 2  
**Runtime artifact:** `part_a2_baseline_p1_p3.csv`

**Precision note:** The assignment specifies bfloat16 for the baseline. The notebook selects float16 on a T4 and its written inference also describes float16. Report this as a hardware-driven deviation rather than claiming the baseline exactly matches the specified precision.

### Part B — Dataset and QLoRA adaptation

#### B1 · Grounded instruction data

The notebook reads the cleaned `.txt` corpus, makes short excerpts, rotates through four clinical instruction templates, and adds a source filename and a disclaimer string to each target response. It shuffles with seed 42 and makes a deterministic 80/20 split.

| Dataset result | Value |
|---|---:|
| Instruction pairs generated | 630 |
| Training examples | 504 |
| Evaluation examples | 126 |
| Split | 80/20, seed 42 |
| Sources | 9 cleaned guideline files |

Rows generated per source document:

| Source document | Rows |
|---|---:|
| WHO TB Module 6 | 86 |
| WHO Hypertension in Adults | 86 |
| WHO Guidelines on TB | 86 |
| CDC TB Treatment Recommendations | 86 |
| CDC Infection Control | 86 |
| ICMR Type 2 Diabetes Guidelines | 79 |
| NICE Pneumonia Guideline | 67 |
| CDC Outpatient Infection Prevention Guide | 34 |
| NICE Pneumonia Next Version | 20 |

**Notebook segment:** Part B1 / Cell 3  
**Runtime artifact:** `instruction_dataset.jsonl`

**Schema item to resolve:** The generated JSONL uses `instruction`, `input`, `output`, and `source_doc`. The assignment deliverable asks for `instruction` and `response`. Map `output` to `response` in the submitted dataset and update the training reader consistently.

#### B2 · QLoRA training

The notebook loads the 3B model in 4-bit NF4, prepares it for k-bit training, applies Adapter C, and trains with the model’s chat template.

| Training setting / outcome | Value |
|---|---:|
| Adapter | C |
| LoRA rank / alpha | 32 / 32 |
| Target modules | `q_proj`, `v_proj`, `o_proj` |
| LoRA dropout | 0.05 |
| Epochs | 3 |
| Learning rate | `2e-4` |
| Per-device batch / accumulation | 4 / 4 (effective batch 16) |
| Max sequence length | 512 |
| Trainable parameters | 12,091,392 (0.3903%) |
| Training time | 14.59 min |
| Peak VRAM | 9.82 GB |

The notebook output reports that the adapter and tokenizer were saved to Drive.

**Notebook segment:** Part B2 / Cell 4  
**Runtime artifacts:** `adapter_c_clinical_qwen3b/`, `part_b2_training_log.csv`, `part_b2_loss_curve.png`

#### B3 · Comparative evaluation

The notebook compares the base model, a 4-bit NF4 control with the adapter disabled, and Adapter C. It evaluates P1–P3 and a 20-question held-out sample.

| Model / evaluation | Source-citation rate | Disclaimer rate | Mean latency | Mean throughput |
|---|---:|---:|---:|---:|
| Base 16-bit, P1–P3 | 0% | 0% | 39.32 s | 6.70 tok/s |
| NF4 control, P1–P3 | 0% | 0% | 25.10 s | 10.27 tok/s |
| Adapter C, P1–P3 | 0% | 0% | 31.13 s | 8.22 tok/s |
| NF4 control, held-out 20 | 5% | 0% | 20.46 s | 10.68 tok/s |
| Adapter C, held-out 20 | 0% | 0% | 25.92 s | 8.49 tok/s |

**What this output proves:** the comparison ran and records a throughput/latency trade-off. It does **not** show the intended citation-grounding or disclaimer-compliance gain: Adapter C’s measured rates are 0% for both checks.

**Notebook segment:** Part B3 / Cell 5  
**Runtime artifacts:** `part_b3_comparison.csv`, `part_b3_heldout20_adapter_c.csv`

### Part C — Inference optimization and production economics

#### C1 · Decoding strategy sweep

The notebook evaluates greedy, beam, top-k, top-p, and three temperature settings. It records latency, throughput, and Distinct-2.

| Strategy | Mean latency (s) | Mean throughput (tok/s) | Distinct-2 |
|---|---:|---:|---:|
| Greedy | 18.1415 | 8.29 | 0.7630 |
| Beam search, b=4 | 18.0233 | 8.33 | 0.5265 |
| Top-K, k=40, temp=0.7 | 17.6663 | 8.49 | 0.9172 |
| Top-P, p=0.9, temp=0.7 | 17.5508 | 8.55 | 0.8424 |
| Temperature 0.3 | 17.6119 | 8.52 | 0.8283 |
| Temperature 0.7 | 17.7742 | 8.44 | 0.8703 |
| Temperature 1.2 | 17.7216 | 8.47 | 0.9485 |

```mermaid
xychart-beta
    title "Part C1 · Mean throughput by decoding strategy"
    x-axis ["Greedy", "Beam", "Top-K", "Top-P", "T0.3", "T0.7", "T1.2"]
    y-axis "Tokens per second" 0 --> 10
    bar [8.29, 8.33, 8.49, 8.55, 8.52, 8.44, 8.47]
```

**Interpretation check:** the notebook’s written inference says beam search is about 2.5–3× slower, but the measured table shows beam latency (18.02 s) is similar to greedy latency (18.14 s). Align that narrative with the recorded measurements before submission. Distinct-2 is a diversity metric, not a clinical-accuracy score.

**Notebook segment:** Part C1 / Cell 6  
**Runtime artifact:** `part_c1_decoding.csv`

#### C2 · Speculative decoding

The notebook uses `Qwen/Qwen2.5-0.5B-Instruct` as the draft model and sweeps assistant proposal lengths. The no-draft run is the comparison baseline.

| Mode | Draft tokens, k | Mean latency (s) | Mean throughput (tok/s) | Speedup vs. no draft |
|---|---:|---:|---:|---:|
| Autoregressive, no draft | 0 | 17.8969 | 8.39 | 1.00× |
| Speculative | 3 | 15.4105 | 9.74 | 1.16× |
| Speculative | 5 | 15.6057 | 9.62 | 1.15× |
| Speculative | 10 | 15.4803 | 9.70 | 1.16× |
| Speculative | 20 | 15.4147 | 9.74 | 1.16× |

In this run, `k=3` gives about **16% higher throughput** and **14% lower latency** than the no-draft run. The measured `k=20` throughput is tied at the displayed precision, with slightly higher latency than `k=3`.

**Notebook segment:** Part C2 / Cell 6  
**Runtime artifact:** `part_c2_speculative.csv`

#### C3/C4 · Production benchmark and INR cost

The notebook benchmarks P1–P10 for the 4-bit base, 4-bit plus speculative decoding, and the combined Adapter C + NF4 + speculative configuration.

| Configuration | Peak VRAM (GB) | Mean latency (s) | Throughput (tok/s) | Notebook cost at ₹3/hr | Recomputed at ₹3.50/hr |
|---|---:|---:|---:|---:|---:|
| 4-bit NF4 base | 6.12 | 13.8295 | 10.85 | ₹76.83 / 1M | **₹89.61 / 1M** |
| 4-bit NF4 + speculative, k=3 | 6.16 | 13.6066 | 11.33 | ₹73.54 / 1M | **₹85.81 / 1M** |
| Adapter C + NF4 + speculative, k=3 | 6.16 | 18.9369 | 8.24 | ₹101.13 / 1M | **₹117.99 / 1M** |

The notebook’s configured T4 hourly rate is ₹3.00, but the assignment brief specifies ₹3.50/hour. The last column recalculates the displayed throughputs using the assignment’s rate and the brief’s formula:

```text
Cost per 1M tokens = (1,000,000 / throughput_tokens_per_second) / 3,600 × hourly_rate
```

```mermaid
xychart-beta
    title "P1–P10 · Mean throughput by production configuration"
    x-axis ["NF4", "NF4+Spec", "AdapterStack"]
    y-axis "Tokens per second" 0 --> 12
    bar [10.85, 11.33, 8.24]
```

The combined adapter stack is slower in this recorded benchmark than the NF4-only speculative configuration. Its measured peak is **6.16 GB**, not `<4.5 GB` as claimed in one written inference. The separate A2 baseline used three prompts and different generation settings, so its 5.77 GB peak is not a controlled memory comparison against this P1–P10 benchmark.

**Notebook segment:** Part C3/C4 / Cell 7  
**Runtime artifacts:** `part_c3_c4_cost_benchmark.csv`, `part_c4_production_p1_p10_outputs.csv`, `part_c3_c4_benchmark.png`

#### Variant 4 compliance and final integrity check

The Enterprise Variants guide requires this exact string in **every generated response**:

```text
This output is for educational/reference purposes only and must not replace professional clinical judgment.
```

The notebook’s dataset template instead inserts a different disclaimer:

```text
Note: This protocol summary is provided for clinical reference and educational purposes only. Always verify against current institutional guidelines and consult a licensed healthcare professional before making clinical decisions.
```

The notebook’s P1–P10 production evaluation reports **0.0% disclaimer compliance and 0.0% source-citation compliance**. Its final integrity output is:

```text
[PASS] domain_corpus/*.txt loaded (9 guidelines)
[PASS] instruction_dataset.jsonl saved (>=500 rows)
[PASS] Adapter C weights saved to Drive
[FAIL] Mandatory disclaimer compliance >= 90%
```

Therefore, the recorded run proves the pipeline produced and saved artifacts, but it does not prove the required Variant 4 response behavior. Enforce the exact disclaimer in the generation path, resolve why source citations are absent, rerun the compliance evaluation, and retain the new outputs before describing those behaviors as working.

## Fixed evaluation prompts

The notebook defines ten prompts, reusing P1–P3 for baseline and comparative evaluation and P1–P10 for production benchmarking:

| ID | Clinical topic |
|---|---|
| P1 | Empirical antibiotics and first-hour resuscitation for adult community-acquired sepsis |
| P2 | Adult acute pancreatitis diagnosis, severity, airway, and fluid management |
| P3 | Hypertensive emergency treatments, thresholds, and monitoring |
| P4 | Emergency management of acute severe asthma |
| P5 | Diagnosis and initial anticoagulation for stable suspected pulmonary embolism |
| P6 | DKA fluid resuscitation, insulin initiation, and potassium replacement |
| P7 | IV thrombolysis eligibility, contraindications, and timing for ischemic stroke |
| P8 | Infection-control isolation, PPE, and specimen handling for high-consequence pathogens |
| P9 | WHO/ICMR testing and treatment regimens for drug-susceptible pulmonary TB |
| P10 | Assessment and rehydration thresholds for acute watery diarrhea with severe dehydration |

The full prompt text is defined in Cell 0 of the notebook’s setup section.

## Output and provenance map

All runtime outputs are written to the Drive results folder unless noted otherwise.

| Output | Purpose / provenance |
|---|---|
| `part_a1_corpus_summary.csv` | Per-guideline corpus audit generated in Part A1 |
| `corpus_statistics.csv` | Preparation pipeline stage statistics copied from the data branch |
| `part_a2_baseline_p1_p3.csv` | Baseline generations and timing for P1–P3 |
| `instruction_dataset.jsonl` | 630 generated instruction examples |
| `adapter_c_clinical_qwen3b/` | Saved Adapter C weights and tokenizer |
| `part_b2_training_log.csv` / `part_b2_loss_curve.png` | Training/evaluation loss evidence |
| `part_b3_comparison.csv` | Base/NF4/Adapter C comparison |
| `part_b3_heldout20_adapter_c.csv` | Held-out Adapter C generations and compliance flags |
| `part_c1_decoding.csv` | Decoding strategy outputs and measurements |
| `part_c2_speculative.csv` | Draft-length sweep outputs and measurements |
| `part_c3_c4_cost_benchmark.csv` | P1–P10 latency, throughput, VRAM, and calculated cost |
| `part_c4_production_p1_p10_outputs.csv` | Combined-stack generations and compliance flags |
| `part_c3_c4_benchmark.png` | Production throughput and cost plots |

The executed notebook and [rendered output PDF](Assignment_1B_Variant4_GitHub_Colab_v01.ipynb%20-%20Colab.pdf) are the reviewable provenance available in this repository. Runtime CSV/PNG artifacts are saved to Google Drive; include them in the final submission package if they are required for independent reproduction.

## How to run

1. Open the notebook in Google Colab.
2. Select a T4 GPU runtime.
3. Run all cells.
4. Confirm the corpus, dataset, and adapter checks in the final cell.
5. Do not treat the run as passing until the required disclaimer check passes and the generated P1–P10 outputs, CSVs, and plots have been reviewed.

## Submission checklist

- [x] Executed notebook with outputs
- [x] Corpus audit and stage statistics produced
- [x] 630 instruction examples generated and split 504/126
- [x] QLoRA Adapter C trained and saved to Drive
- [x] Decoding and speculative-decoding benchmarks executed
- [x] P1–P10 production benchmark executed
- [ ] Change final dataset to the required `instruction` / `response` schema
- [ ] Make every generated response include the exact Variant 4 disclaimer
- [ ] Rerun and pass the final disclaimer compliance check (current result: **FAIL, 0%**)
- [ ] Resolve and rerun source-citation evaluation (current production result: **0%**)
- [ ] Recompute all T4 costs at ₹3.50/hour
- [ ] Correct written claims that disagree with measured latency/VRAM/compliance outputs
- [ ] Export and include the requested HTML notebook
- [ ] Package the final JSONL, cleaned corpus, and supporting output artifacts

## Clinical-use limitation

This is an academic prototype, not a medical device or validated clinical decision-support system. Do not use it to diagnose, prescribe, or make patient-care decisions. Verify clinical information against current authoritative guidance and professional judgment.
```
