# SEM3_LLM_GENAI_ASSIGNMENT_1B
Assignment 1B – Domain LLM Adaptation &amp; Production Optimization

```markdown
# Assignment 1B — Clinical Protocol Lookup Assistant

**Enterprise Variant 4 · Domain LLM adaptation and production optimization**

This repository documents an end-to-end clinical-protocol assistant built around WHO, CDC, NICE, and ICMR guidance. The notebook covers corpus audit, a Qwen2.5-3B baseline, grounded instruction generation, QLoRA fine-tuning, decoding and speculative-decoding benchmarks, and production cost analysis.

> **Assessment status: implementation demonstrated, but not yet submission-ready.** The notebook's final integrity check passes corpus availability, dataset-size, and adapter-save checks, but **fails the required clinical-disclaimer compliance check**. Other rubric gaps and discrepancies are recorded below rather than presented as completed requirements.

## Project materials

- [Notebook with executed outputs](Assignment_1B_Variant4_GitHub_Colab_v01.ipynb)
- [Rendered notebook output PDF](Assignment_1B_Variant4_GitHub_Colab_v01.ipynb%20-%20Colab.pdf)
- [Assignment 1B brief](Assignment-1B%20LLM%20Adaptation%20%20Production%20Optimization.pdf)
- [Enterprise variants guide](Enterprise_Variants_All_Assignments.pdf)
- [Cleaned clinical corpus and corpus-preparation results](https://github.com/2025ab05032-WILP-BITS/SEM3_LLM_GENAI_ASSIGNMENT_1B/tree/rohith/feature/data_prep)

The notebook is designed for Google Colab with an NVIDIA T4 and saves generated datasets, adapter weights, CSVs, and plots to `MyDrive/Assignment_1B_Variant4_Results`. Those runtime outputs are not all committed to this branch; preserve or download them from Drive when assembling the final submission. The assignment also asks for an exported HTML notebook, which is not present among the materials linked above.

## Rubric traceability and evidence

| Requirement | Where it is addressed | Observed result and assessment |
|---|---|---|
| **Part A1 — collect and clean a domain corpus; report cleaning statistics** | Preparation outputs in the data-preparation branch; notebook Part A1 / Cell 1 | The audit reports **9 guidelines, 774 retained pages, and 294,731 words**. The recorded stage statistics start with 15 PDFs and 1,258 pages; the final corpus has 9 documents. The audit identifies 5 documents removed at the length stage and duplicate-page/document removals. |
| **Part A2 — baseline on three prompts; report model architecture and outputs** | Notebook Part A2 / Cell 2 | Qwen2.5-3B-Instruct; **3,085,938,688 parameters, 36 layers, hidden size 2,048, vocabulary 151,936**. The three-prompt run reports **5.77 GB peak VRAM** and **6.70 tokens/s**. **Deviation:** the assignment specifies bfloat16, while the notebook uses float16 on T4; disclose this as a hardware-driven change, not as exact rubric compliance. Baseline citation and disclaimer rates are both 0%. |
| **Part B1 — grounded JSONL, fixed 80/20 split, explain construction** | Notebook Part B1 / Cell 3 | Generates **630** examples from the cleaned corpus, split with seed 42 into **504 train / 126 eval**. Templates add source filenames and the Variant 4 disclaimer. **Schema gap:** rows use `instruction`, `input`, `output`, and `source_doc`; the assignment deliverable calls for `instruction` and `response`. Rename or map `output` to `response` in the submitted JSONL (and make training read the same field) before claiming the requested schema is met. |
| **Part B2 — QLoRA with one prescribed adapter configuration and reported settings** | Notebook Part B2 / Cell 4 | Adapter C: NF4 4-bit base, rank 32, alpha 32, `q_proj`/`v_proj`/`o_proj`, dropout 0.05; 3 epochs, learning rate `2e-4`, per-device batch 4 with accumulation 4 (effective batch 16), max sequence length 512. The run reports **12,091,392 trainable parameters (0.3903%)**, **14.59 minutes**, and **9.82 GB peak VRAM**; adapter weights were saved to Drive. |
| **Part B3 — compare base, quantized control, and adapted model on fixed prompts** | Notebook Part B3 / Cell 5 | The notebook includes P1–P3 and a 20-question held-out comparison. However, the measured **Adapter C citation and disclaimer rates are 0%** on both the three prompts and held-out sample. The expected clinical-grounding/safety improvement is therefore **not demonstrated by the recorded evaluation**. |
| **Part C1 — compare decoding strategies on fixed prompts; discuss quality/speed trade-offs** | Notebook Part C1 / Cell 6 | Seven settings are reported (greedy, beam, top-k, top-p, and three temperatures), with mean latency, throughput, and Distinct-2. The table shows roughly **17.55–18.14 s** and **8.29–8.55 tokens/s**. **Interpretation mismatch:** the written inference says beam search is 2.5–3× slower, but the table reports 18.02 s for beam versus 18.14 s for greedy. Revise the claim to match the measured output and substantiate clinical-quality claims with examples. |
| **Part C2 — benchmark a smaller draft model and report speculative-decoding change** | Notebook Part C2 / Cell 6 | With the 0.5B draft, the no-draft result is **8.39 tokens/s / 17.90 s**; selected `k=3` reports **9.74 tokens/s / 15.41 s** (about **16% higher throughput** and **14% lower latency** in this run). The sweep also tests `k=5, 10, 20`. |
| **Part C3 — compare 4-bit peak VRAM and throughput; calculate cost at the assignment rate** | Notebook Part C3 / Cell 7 | On P1–P10, 4-bit NF4 reports **6.12 GB, 10.85 tokens/s**; NF4 plus speculative `k=3` reports **6.16 GB, 11.33 tokens/s**. These measurements do **not** show peak VRAM below the separate 5.77 GB baseline run; settings differ, so a controlled same-prompt comparison is needed before claiming a memory reduction. **Rate mismatch:** the notebook's displayed costs use ₹3.00/hour; the brief specifies **₹3.50/hour for T4**. At ₹3.50/hour, the measured P1–P10 rates imply approximately **₹89.61** and **₹85.81 per million tokens**, respectively. |
| **Part C optional extension — adapter + 4-bit + speculative decoding** | Notebook Part C4 / Cell 7 | The combined stack is benchmarked at **6.16 GB, 8.24 tokens/s, 18.94 s**. At the assignment's ₹3.50/hour rate, that throughput implies about **₹117.99 per million tokens**. The observed citation rate and required disclaimer rate are both **0%**. The notebook's narrative claim of `<4.5 GB` conflicts with its recorded **6.16 GB** result. |
| **Submission artifacts — executed notebook, HTML, JSONL, cleaned corpus** | Repository files and Colab output folder | The executed notebook and PDF rendering are present. The notebook says JSONL and adapter outputs are saved to Drive; the JSONL, adapter, and exported HTML are not included in this branch's tracked deliverables. The cleaned text files are on the linked data-preparation branch. |

## What the outputs establish

The work demonstrates that a clinical corpus can be audited, a 630-example training set can be constructed and split deterministically, Adapter C can be trained on a 4-bit base, and speculative decoding improves throughput in the recorded base-model sweep. The combined adapted production stack is also benchmarked. These are useful implementation results, but they do **not** establish a clinically safe or rubric-complete assistant: the production run emits neither the required disclaimer nor source-citation tags, and the final integrity gate correctly marks disclaimer compliance as failed.

## Required follow-through before submission

1. Fix the dataset deliverable's field names to the required `instruction`/`response` schema and regenerate/save the final JSONL.
2. Enforce the **exact Variant 4 disclaimer** in the generation path (not only in training examples or the system prompt); rerun P1–P10 and the final integrity gate. Also inspect why source citations are absent despite source-grounded training examples.
3. Re-run a controlled Part C comparison with identical prompts/settings, report the assignment-required bfloat16/4-bit/4-bit-plus-speculative configurations as applicable, and use **₹3.50/hour** for all T4 cost figures.
4. Correct written claims that conflict with measured results (beam latency, peak VRAM, and production compliance); retain evidence for generated-text quality and trade-offs.
5. Export the notebook to HTML and include the final JSONL and cleaned corpus (or clearly package the required artifacts) with the executed notebook and outputs.

## Run the notebook

Open the notebook in Google Colab, select a T4 GPU, and run all cells. The notebook clones the public data-preparation branch and persists generated artifacts to Google Drive. Review the final integrity-check output: a completed run is **not** a passing submission while the disclaimer check remains failed.

**Clinical-use notice:** This is an academic prototype, not a medical device or clinical decision system. It must not be used to diagnose, prescribe, or replace professional clinical judgment. Verify all clinical content against current authoritative guidance.
```
