# CRC Gut Microbiome–Metabolome Study — Wiki

Welcome to the project wiki for the **CRC Gut Microbiome–Metabolome Integration Study**.

This pipeline identifies microbial sources of disease-associated metabolites across colorectal cancer (CRC) progression using a multi-evidence framework combining ML-derived importance scores, genomic BGC capacity, and constraint-based metabolic flux modelling.

---

## Quick Navigation

| Page | Contents |
|---|---|
| [[Pipeline Overview]] | Full 10-notebook pipeline with data flow diagram |
| [[Methods]] | Statistical methods, ML models, GutSMASH, MICOM |
| [[Results]] | Key findings: dysregulated metabolites, SHAP producers, Holy Trinity |
| [[Installation]] | Environment setup, dependencies, data placement |
| [[Data Sources]] | Cohort descriptions, KEGG annotation, AGORA103 |

---

## The Holy Trinity Framework

The central analytical strategy cross-validates microbial producer candidates across three independent lines of evidence:

```
① SHAP (NB03)           — Statistical: ML feature importance across 5 models
        +
② GutSMASH (NB06)       — Genomic: BGC-predicted metabolic capacity per genome
        +
③ MICOM Flux (NB09)     — Mechanistic: community FBA excretion flux at species level
        =
  High-confidence microbial producer candidates
```

A candidate that is SHAP-significant, BGC-confirmed, **and** shows excretion flux in the community model is treated as strongly supported. Novel candidates (SHAP+ / GutSMASH−) are ranked by a composite score incorporating automated PubMed literature evidence (Tier 0–4).

---

## Primary Cohort

**Yachida et al. 2019** (*Nature Medicine*) — 347 stool samples from a Japanese CRC cohort:

| Stage | Group | Description |
|---|---|---|
| Healthy | Control | No lesions |
| Stage 0 | Early_CRC | Intramucosal carcinoma |
| HS | Early_CRC | High-grade adenoma |
| Stage I/II | Advanced_CRC | Invasive CRC, early stages |
| Stage III/IV | Advanced_CRC | Invasive CRC, advanced stages |
| MP | Recovery | Metachronous polyp (post-resection) |

---

## Repository Structure

```
Notebooks/     11 analysis notebooks (NB00–NB09)
utils.py       Shared helper functions and constants
requirements.txt / environment.yml   Dependencies
Code/          Legacy per-step Python scripts (archived)
```

See the [[Pipeline Overview]] page for notebook-by-notebook descriptions.

---

Welcome to the Correlating-metabolomics-to-microbial-sources wiki!

## Scientific Rationale

Polyamines are essential metabolites implicated in cell proliferation, differentiation, and tumor progression. While both host and microbial cells produce polyamines, the relative contribution of gut microbiota to the fecal polyamine pool—and how this shifts during colorectal carcinogenesis—remains poorly characterized. This project employs a multi-cohort, multi-omic approach combining:

1. Species-level metagenomic profiling (GTDB taxonomy)
2. Untargeted metabolomics (KEGG-annotated metabolite abundances)
3. Statistical association mapping (Spearman correlations, partial correlations, network analysis)
4. Machine learning classification and regression (Random Forest, XGBoost, SHAP feature importance)
5. Meta-analysis across cohorts (DerSimonian-Laird random-effects models)
6. Literature-based validation (known polyamine producers)

<img width="1500" height="500" alt="image" src="https://github.com/user-attachments/assets/6dec4245-4a75-4f23-b612-6bac8d912821" />

## Key Research Questions:

1. Which microbial species exhibit the strongest statistical associations with polyamine abundance across disease states?
2. Can machine learning models accurately predict polyamine levels from species composition, and which species are the most important predictors?
3. Can identified microbial-polyamine associations replicate across independent cohorts?
4. Which species are the most likely biosynthetic sources of each polyamine and do those assignments align with known polyamine producing taxas from existing literature?
