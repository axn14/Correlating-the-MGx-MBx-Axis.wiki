> This page documents the earlier pipeline (tag `v1.0-thesis`). Its results are superseded; see [[What changed in v2.0]].

# Installation

Complete installation guide for the CRC gut microbiome–metabolome analysis pipeline.

---

## Requirements

- **Python:** 3.12
- **OS:** Windows 10/11 (analysis), Linux/WSL (upstream pipeline NB00 only)
- **RAM:** ≥ 16 GB recommended for MICOM runs; 8 GB sufficient for NB01–NB06
- **Disk:** ≥ 50 GB for raw data + AGORA103 database + results

---

## Quick Start (conda)

```bash
# 1. Clone the repository
git clone https://github.com/axn14/Correlating-metabolomics-to-microbial-sources.git
cd Correlating-metabolomics-to-microbial-sources

# 2. Create and activate conda environment
conda env create -f environment.yml
conda activate metabolomics-pipeline

# 3. Open JupyterLab
jupyter lab
```

---

## Quick Start (pip)

```bash
pip install -r requirements.txt
```

---

## Core Dependencies

| Package | Version | Purpose |
|---|---|---|
| `pandas` | ≥ 2.0 | Data manipulation |
| `numpy` | ≥ 1.26 | Numerical operations |
| `scipy` | ≥ 1.11 | Statistical tests |
| `scikit-learn` | ≥ 1.3 | ML models, CV, preprocessing |
| `matplotlib` | ≥ 3.8 | Base plotting |
| `seaborn` | ≥ 0.13 | Statistical visualisation |
| `statsmodels` | ≥ 0.14 | Ordinal regression, mediation |
| `networkx` | ≥ 3.0 | Bipartite network, centrality |
| `xgboost` | ≥ 2.0 | XGBoost model |
| `lightgbm` | ≥ 4.0 | LightGBM model |
| `shap` | ≥ 0.44 | SHAP explainability |
| `scikit-bio` | ≥ 0.6 | PERMANOVA, Aitchison distance |
| `mofapy2` | ≥ 0.7 | MOFA+ factorisation |
| `pyopenms` | ≥ 3.0 | LC-MS feature detection (NB00b) |
| `requests` | ≥ 2.31 | PubMed E-utilities API (NB06) |

---

## MICOM Setup (NB09)

MICOM requires AGORA103 community metabolic models and a Western diet medium file.

```bash
pip install micom
```

### Download AGORA103 database
```bash
# Using QIIME2 artifact format (recommended for micom.workflows.build):
# Download from: https://zenodo.org/record/7548056
# File: agora103_species.qza (~2 GB)
# Place at: Data/micom/agora103_species.qza
```

### Download Western diet medium
```bash
# From micom-dev/media repository:
# File: western_diet_gut.csv
# Place at: Data/micom/western_diet_gut.csv
```

### Solver note
MICOM requires a linear programming solver. GLPK (the default open-source solver) is supported by this pipeline — a patched cooperative tradeoff function replaces the original QP objective with an L1-linearised version that GLPK can solve. CPLEX or Gurobi will work as drop-in replacements and may produce more accurate solutions.

---

## GutSMASH Setup (NB06)

```bash
# Install via pip
pip install gutsmash

# Or via conda (recommended)
conda install -c bioconda gutsmash
```

### Input genomes
Place genome files (`.fna`, `.gbk`, or `.fasta`) in `Data/genomes/`. GutSMASH will run on each file found there.

### Reference database
The curated GutSMASH reference TSV (genus-level BGC annotations) is embedded in NB06 as a fallback. Running the full GutSMASH tool produces richer per-genome predictions.

---

## Upstream Pipeline Tools (NB00 only — Linux/WSL required)

These tools are installed via bioconda and require a Linux environment:

```bash
# Install via conda (see environment.yml)
conda install -c bioconda metaphlan humann fastp
conda install -c conda-forge multiqc

# Or in WSL on Windows:
# 1. Install WSL2 + Ubuntu from Microsoft Store
# 2. Install miniconda in WSL
# 3. conda env create -f environment.yml
```

### SRA Toolkit (for NB00 SRA download)
```bash
conda install -c bioconda sra-tools
# Or download from: https://github.com/ncbi/sra-tools/releases
```

---

## Data Directory Structure

```
Data/
├── YACHIDA-CRC-2019 metadata.tsv
├── YACHIDA-CRC-2019 species.tsv
├── YACHIDA-CRC-2019 mtb.tsv
├── YACHIDA-CRC-2019 mtb.map.tsv
├── SINHA_CRC_2016 metadata.tsv
├── SINHA_CRC_2016 species.tsv
├── micom/
│   ├── agora103_species.qza       # AGORA103 database (~2 GB)
│   └── western_diet_gut.csv       # Western diet exchange fluxes
└── genomes/
    └── *.fna                      # Genome sequences for GutSMASH (NB06)
```

Data files are not tracked by git. Contact the repository owner for access to the Yachida dataset.

---

## Environment Notes (Windows)

- Python is accessed via Windows Store Python 3.12:
  ```
  C:\Users\{user}\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.12_...\python3.12.exe
  ```
- Results directory path uses Windows absolute paths set in `utils.py` — update `DATA_DIR` and `RESULTS_DIR` for your system.
- MICOM runs on Windows. GutSMASH and MetaPhlAn4 require WSL.

---

## Running the Pipeline

Run notebooks in order from NB00 to NB09. Each notebook loads its dependencies from the `Results/intermediate/` pickle files produced by preceding notebooks.

```
NB00 → NB00b → NB01 → NB02
                     ↓
                    NB03 → NB04
                     ↓
                    NB05
                     ↓
                    NB06 → NB07 → NB08 → NB09
```

To run just the ML + GutSMASH + MICOM stack (NB03, NB06, NB09), ensure `preprocessed_data.pkl` is present first (requires NB01).
