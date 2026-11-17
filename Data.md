> This page documents the earlier pipeline (tag `v1.0-thesis`). Its results are superseded; see [[What changed in v2.0]].

# Data

## Datasets

This project integrates **8 publicly available cohorts** spanning colorectal cancer, inflammatory bowel disease (IBD), irritable bowel syndrome (IBS), and end-stage renal disease (ESRD). All datasets contain matched:

- **Species-level abundance tables** (GTDB taxonomy, normalized to relative abundances or compositional data)
- **Metabolite abundance tables** (KEGG-annotated compound IDs)
- **Sample metadata** (disease group, age, BMI, gender, medications)

Files exceeding 90 MB are gzip-compressed (`.tsv.gz`) to comply with GitHub storage limits.

### Primary Colorectal Cancer Cohorts

| Dataset | Disease Context | Sample Size | Reference | Notes |
|---------|----------------|-------------|-----------|-------|
| **YACHIDA-CRC-2019** | CRC stages 0, I/II, III/IV, healthy subjects (HS), matched polyps (MP) | ~300 | Yachida et al. (2019) *Nature Medicine* | Primary CRC cohort; used for main analyses |
| **ERAWIJANTARI-GASTRIC-CANCER-2020** | Gastric cancer, post-gastrectomy patients | ~100 | Erawijantari et al. (2020) *Gastric Cancer* | Includes healthy controls; used for cross-cancer validation |
| **SINHA_CRC_2016** | CRC vs. healthy controls | ~100 | Sinha et al. (2016) *PLoS One* | External validation cohort |
| **Kim_adenomas_2020** | Adenoma → carcinoma progression | ~50 | Kim et al. (2020) *mBio* | Adenoma-specific validation |

### Secondary Gastrointestinal Disease Cohorts

| Dataset | Disease Context | Sample Size | Reference | Notes |
|---------|----------------|-------------|-----------|-------|
| **FRANZOSA-IBD-2019** | Inflammatory bowel disease (Crohn's disease, ulcerative colitis) | ~200 | Franzosa et al. (2019) *Nature Microbiology* | IBD validation |
| **iHMP-IBDMDB-2019** | IBD longitudinal multi-omics | ~100 | Lloyd-Price et al. (2019) *Nature* | Longitudinal time-series data |
| **MARS-IBS-2020** | Irritable bowel syndrome | ~150 | Mars et al. (2020) *Gut Microbes* | IBS comparison cohort |
| **WANG_ESRD_2020** | End-stage renal disease | ~80 | Wang et al. (2020) | ESRD controls; different microbial-metabolic context |

### Data Location

All raw data files are stored in the `Data/` directory at the repository root. The directory structure is:

Data/
├── ERAWIJANTARI-GASTRIC-CANCER-2020/
│   ├── species_abundance.tsv(.gz)
│   ├── metabolite_abundance.tsv
│   └── metadata.tsv
├── YACHIDA-CRC-2019/
│   ├── species_abundance.tsv
│   ├── metabolite_abundance.tsv
│   └── metadata.tsv
├── [... additional cohorts ...]
└── README.md

### Polyamine Target Metabolites

The following six polyamines are the primary metabolites of interest:

| KEGG ID | Common Name | Biosynthetic Pathway |
|---------|-------------|---------------------|
| C00134 | **Putrescine** | Ornithine/arginine decarboxylation |
| C00315 | **Spermidine** | Putrescine + S-adenosylmethioninamine |
| C00750 | **Spermine** | Spermidine + S-adenosylmethioninamine |
| C02714 | **N-acetylputrescine** | Putrescine acetylation |
| C02567 | **N1,N12-diacetylspermine** | Spermine di-acetylation |
| C01672 | **Cadaverine** | Lysine decarboxylation |

### Data Preprocessing Summary

Raw data undergo the following quality control and harmonization steps (see [[Methods]] for details):

1. **Duplicate detection and removal** across cohorts (Sample ID, Subject ID, metadata fingerprint)
2. **Sample alignment validation** (ensure metadata, species, and metabolite tables have matching sample sets)
3. **Metadata schema harmonization** (standardize column names and categorical encodings)
4. **KEGG ID mapping** to metabolite column names
5. **Taxonomy parsing** (GTDB strings → species names; aggregate duplicates by summing)
6. **Prevalence filtering**: species ≥20%, metabolites ≥15% (polyamines protected from filtering)
7. **Near-zero variance filtering** (remove invariant features)
8. **Log transformations**: log10(x + 10⁻⁶) for species, log2(x) for metabolites
9. **PCA-based quality assessment** (visualize batch effects and outliers)

Preprocessed datasets are saved as Python pickle objects and TSV files for downstream analysis.