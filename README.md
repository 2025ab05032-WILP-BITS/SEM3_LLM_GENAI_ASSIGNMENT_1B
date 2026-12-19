# SEM3_LLM_GENAI_ASSIGNMENT_1B

Clinical Protocol Assistant — Step 1 PDF Extraction, Layout Cleanup, and Corpus Verification Pipeline.

## Pipeline Overview

This pipeline converts raw clinical guideline PDFs into a clean, deduplicated, English plain-text corpus (`domain_corpus/`) with full provenance tracking (`data/` and `results/`).

### Stage-by-Stage Funnel

| Stage | PDFs | TXTs | Pages | Words | Words Lost | Notes |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `S0_inventory` | 15 | 0 | 0 | 0 | 0 | 1,258 physical pages discovered |
| `S1_extraction` | 15 | 0 | 1,231 | 459,121 | 0 | Raw text extraction |
| `S2_layout_cleanup` | 15 | 0 | 839 | 308,224 | 150,897 | Removed ruled tables, captions, and workflow pages |
| `S3_length` | 10 | 0 | 839 | 308,224 | 0 | Dropped short/non-prose sources |
| `S4_english` | 10 | 0 | 839 | 308,224 | 0 | Language filter |
| `S5_dedup` | 9 | 0 | 774 | 294,731 | 13,493 | Dropped exact duplicate `ICMR_GuidelinesType2diabetes2018_0 (1).pdf` |
| `S6_final` | 9 | 9 | 774 | 294,731 | 0 | Verified UTF-8 `.txt` outputs written to `domain_corpus/` |

## Key Design Decisions

- **Visual workflow exclusion:** All 5 `WORKFLOW_SOURCES` (including `STW_Vol_3_2022` and 1-page ICMR flowcharts; 101 page exclusions) are held out so arrow-based treatment pathways are not flattened into misleading linear text.
- **Table & caption cleanup:** `S2_layout_cleanup` removes dense ruled tables (`ruled_table_text_removed`: 223), caption-heavy pages (`table_figure_or_box_caption`: 107), and low-prose table pages (`little_prose_outside_ruled_tables`: 84).
- **Exact deduplication:** Retains the clean filename (`ICMR_GuidelinesType2diabetes2018_0.pdf`) and removes the duplicate copy (65 pages / 13,493 words).
- **Provenance & verification:** `verify_and_stage` validates SHA-256 source/output hashes, physical-page `[PDF_PAGE_XXXX]` markers, and character-offset spans against the staged `.txt` files.

## Repository Structure

- `domain_corpus/` — Final 9 verified English `.txt` guideline files (774 pages, 294,731 words)
- `data/` — Intermediate extraction artifacts and provenance records
- `results/` — Stage metrics, exclusion logs, and verification outputs
- `Variant4_Clinical_Protocol_Assistant_Project1B.html` — Downstream assistant artifact / report

## How to Run

1. Place source PDFs in the configured input directory.
2. Execute the Step 1 extraction and corpus cleaning notebook from top to bottom.
3. Confirm `S6_final` reports `9` verified `.txt` files in `domain_corpus/` and that `verify_and_stage` passes all hash and page-marker checks.
