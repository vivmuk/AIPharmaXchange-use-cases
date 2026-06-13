# Research Review: General-Purpose LLMs Outperform Specialized Clinical AI Tools

**Paper:** General-purpose large language models outperform specialized clinical AI tools on medical benchmarks
**Journal:** Nature Medicine (Brief Communication)
**DOI:** [10.1038/s41591-026-04431-5](https://doi.org/10.1038/s41591-026-04431-5)
**Published:** June 12, 2026
**Authors:** Vishwanath K, Alyakin A, Ghosh M, et al. (16 authors)
**Institution:** NYU Langone Health / Icahn School of Medicine at Mount Sinai
**Impact Rating:** ⭐⭐⭐⭐⭐ (5/5)

---

## Summary

Frontier general-purpose LLMs (GPT-5.2, Gemini 3.1 Pro, Claude Opus 4.6) significantly outperform specialized clinical AI tools (OpenEvidence, UpToDate Expert AI) across three evaluation stages measuring medical knowledge, clinical alignment, and real-world utility.

## Key Results

### Stage 1: MedQA (500 questions)
| Model | Accuracy |
|-------|----------|
| Gemini 3.1 Pro | **97.4%** |
| GPT-5.2 | 94.2% |
| Claude Opus 4.6 | 90.2% |
| OpenEvidence | 89.6% |
| UpToDate Expert AI | 88.4% |

### Stage 2: HealthBench (500 items)
| Model | Score |
|-------|-------|
| GPT-5.2 | **88.0%** |
| Gemini 3.1 Pro | 79.3% |
| Claude Opus 4.6 | 77.0% |
| OpenEvidence | 62.6% |
| UpToDate Expert AI | 61.3% |

### Stage 3: Real Clinical Queries (100 queries, 12 blinded clinicians, 1,800 annotations)
**Two distinct tiers emerged:**
- **Tier 1 (Frontier LLMs):** Gemini 3.62, GPT-5.2 3.54, Claude 3.52 (1-4 scale)
- **Tier 2 (Clinical/Search):** Google AI Overview 3.27, OpenEvidence 3.24, UpToDate 3.17

### Critical Finding
Clinical AI tools had **49-87% lower odds** of receiving a higher rating than Gemini.

### Safety
**No significant difference** in harmful content or hallucination rates across any model. Specialized tools provided **zero safety advantage**.

## Pharma Implications

1. **Rethink specialized clinical AI procurement** — "built for healthcare" ≠ better performance
2. **RAG can hurt** — poorly integrated retrieval may degrade base model performance
3. **Compliance ≠ accuracy** — specialized tools may be HIPAA-compliant but clinically inferior
4. **Google AI Overview matched clinical tools** — the bar for "clinical AI" may be lower than assumed
5. **UpToDate's 19% refusal rate** — caution vs. capability gap

## Methodology Notes
- 100 de-identified real clinical queries from physicians
- 12 blinded US clinicians rated responses across 4 dimensions
- 1,800 total annotations
- Models differed most on clarity (Kendall's W = 0.292), least on clinical correctness (W = 0.141)

## Limitations
- Evaluation setting ≠ deployment setting (no EHR integration tested)
- Proprietary clinical AI architectures cannot be inspected
- MedQA/HealthBench items may be in training data (contamination)
- RCQ benchmark is relatively small (n=100)
- Clinical tool versions may have been updated since evaluation
