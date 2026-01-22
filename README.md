# Distribution Structure Analysis (DSA)

**Distribution Structure Analysis (DSA)** is a methodological framework for systematically characterizing **structural heterogeneity** in real-world data distributions beyond mean-based summaries.

DSA is designed for medical and healthcare research settings where real-world data (RWD) often exhibit **non-normal, mixed, long-tailed, or multi-modal** structures that conventional average-centric analysis may obscure.

> Note: This repository serves as a **conceptual and citation hub**. No source code is publicly released.

---

## Why DSA

- Real-world data rarely follow a single “standard” distribution
- Mean/variance summaries can hide clinically meaningful subgroups
- Reproducible decision-making requires explicit structure description, not aggregation

---

## Core Concept

DSA focuses on **distribution structure** as an analyzable object.

1. Detect structural patterns (e.g., long tail, mixture, multi-modality)
2. Describe distributional regimes and their interpretability
3. Provide audit-ready summaries that support downstream modeling and decision-making

---

## Typical Use Cases (Healthcare / Pharma)

- RWD quality assessment prior to causal modeling
- Subgroup discovery and heterogeneity characterization
- Pre-analysis diagnostics for observational studies
- Evidence generation workflows (RWD → RWE)

---

## Outputs (Conceptual)

- Distribution-structure characterization
- Interpretable structural summaries
- Reproducible analysis logs (audit trail concept)
- Hypothesis candidates for downstream testing

---

## Relationship to DSA＋DAG

DSA can be integrated with causal modeling using Directed Acyclic Graphs (DAG):

- **DSA＋DAG repository (framework definition):**
  https://github.com/dsa-dag/DSA-DAG

DSA provides structural distribution understanding, while DAG formalizes causal assumptions.

---

## Status

- Patent pending (where applicable)
- Manuscript under peer review (BMC Medical Research Methodology)

---

## Citation

If you refer to DSA, please cite as:

**Distribution Structure Analysis (DSA): A framework for structural characterization of real-world data distributions in healthcare research.**  
S.I Lab Inc., 2026.

BibTeX:
```bibtex
@misc{DSA,
  title = {Distribution Structure Analysis (DSA): A framework for structural characterization of real-world data distributions in healthcare research},
  author = {S.I Lab Inc.},
  year = {2026},
  note = {Conceptual and citation hub}
}
