# Pipeline Overview

## Computational Workflow

The analysis pipeline is organized into **four sequential stages**, each corresponding to a subdirectory in `Code/`. Each stage contains multiple numbered scripts (e.g., `01_load_data.py`, `02_filter_features.py`) that execute specific analytical tasks. The pipeline follows a progressive refinement strategy: broad exploratory analyses → hypothesis generation → statistical validation → mechanistic attribution.
```
┌─────────────────────────────────────────────────────────────────┐
│                     STAGE 1: PREPROCESSING                      │
│  Load raw data → QC filtering → log transformation → PCA        │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────┐
│                 STAGE 2: ASSOCIATION MAPS                       │
│  Global tests → alpha diversity → differential abundance →      │
│  stratified correlations → partial correlations → networks      │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────┐
│               STAGE 3: VALIDATED ASSOCIATIONS                   │
│  ML regression CV → ROC-AUC classification → SHAP importance →  │ 
│  meta-analysis across cohorts                                   │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────┐
│                 STAGE 4: SOURCE ATTRIBUTION                     │
│  Literature validation → source label derivation → multi-class  │
│  classification → polyamine source assignment                   │
└─────────────────────────────────────────────────────────────────┘
```

## Stage 1: Preprocessing (14 scripts)

**Goal:** Transform raw multi-cohort data into analysis-ready feature matrices.

**Key Steps:**

1. **Environment setup** (`01_setup.py`): Import libraries, configure plotting aesthetics, create output directories
2. **Data loading** (`02_load_data.py`): Read species, metabolite, and metadata TSV files
3. **Duplicate detection** (`03_detect_duplicates.py`): Identify samples appearing in multiple cohorts using Sample ID, Subject ID, and metadata fingerprints
4. **Duplicate removal** (`04_remove_duplicates.py`): Retain duplicates in YACHIDA (reference cohort), remove from ERAWIJANTARI
5. **Sample alignment** (`05_validate_alignment.py`): Ensure row concordance across metadata, species, and metabolite tables
6. **Metadata harmonization** (`06_harmonize_metadata.py`): Standardize `Study.Group`, `Age`, `Gender`, `BMI` encodings
7. **KEGG mapping** (`07_map_kegg.py`): Annotate metabolite columns with KEGG IDs; identify polyamine targets
8. **Quality control** (`08_quality_control.py`): Compute detection rates, total signal, Shannon diversity per sample and feature
9. **Taxonomy parsing** (`09_parse_taxonomy.py`): Extract species-level names from GTDB strings; sum abundances for duplicate taxa
10. **Prevalence filtering** (`10_filter_prevalence.py`): Remove species detected in <20% samples, metabolites in <15% (polyamines always retained)
11. **Variance filtering** (`11_filter_variance.py`): Remove near-zero variance features
12. **Transformation** (`12_transform.py`): Apply log10(x + 10⁻⁶) to species, log2(x) to metabolites
13. **PCA visualization** (`13_pca.py`): Perform PCA on transformed data; generate scree plots and score plots colored by `Study.Group`
14. **Save preprocessed data** (`14_save.py`): Export as pickle and TSV; write summary report

**Outputs:** Preprocessed data objects, QC metrics tables, PCA plots

---

## Stage 2: Association Maps (8 scripts)

**Goal:** Quantify and visualize species-metabolite associations using multiple complementary approaches.

**Key Steps:**

1. **Global association testing** (`01_global_tests.py`):
   - **Mantel test**: Distance correlation between microbiome and metabolome Bray-Curtis dissimilarity matrices
   - **Redundancy Analysis (RDA)**: Constrained ordination of metabolome by microbiome; permutation test for significance
   - **Partial Least Squares (PLS)**: Cross-validated R² for microbiome → metabolome prediction

2. **Alpha diversity** (`02_alpha_diversity.py`):
   - Shannon diversity (H') per disease stage
   - Mann-Whitney U (2 groups) or Kruskal-Wallis + post-hoc (≥3 groups)
   - Benjamini-Hochberg FDR correction

3. **Differential abundance** (`03_differential_abundance.py`):
   - Mann-Whitney U tests for species/metabolites across disease comparisons (e.g., CRC vs. Healthy)
   - Volcano plots: log2 fold-change vs. -log10(q-value); polyamines highlighted

4. **Stage-stratified correlations** (`04_stratified_correlations.py`):
   - Compute Spearman ρ for all species × metabolites within each disease stage
   - FDR correction within each stratum
   - Heatmaps of top 50 associations per stage

5. **Bipartite association network** (`05_bipartite_network.py`):
   - Fit OLS linear models (species ~ metabolite) per study group
   - Bezier arc plots connecting species ↔ metabolites; color-coded by group

6. **Full unstratified correlations** (`06_full_correlations.py`):
   - Top 200 most variable species × all metabolites
   - Clustered heatmap (hierarchical clustering)

7. **Partial correlations** (`07_partial_correlations.py`):
   - Spearman partial correlations controlling for Age, BMI, Gender, and dataset origin
   - Implemented via `pingouin.partial_corr()`

8. **Correlation networks** (`08_networks.py`):
   - Construct bipartite NetworkX graph: edges where |ρ| ≥ 0.3 and q < 0.05
   - Louvain community detection
   - Extract polyamine-centric 1-hop ego subnetworks
   - Export graph visualizations and adjacency lists

**Outputs:** Association heatmaps, volcano plots, network diagrams, statistical test results (CSV)

---

## Stage 3: Validated Associations (8 scripts)

**Goal:** Use machine learning to identify robust, reproducible species-metabolite associations and quantify predictive importance.

**Key Steps:**

1. **ML setup** (`01_ml_setup.py`): Import sklearn, xgboost, shap; define color palettes; list confounders

2. **Feature matrix builder** (`02_feature_matrix.py`): Construct X (species + confounders), y (metabolite abundance)

3. **ML regression CV** (`03_ml_regression.py`):
   - **Target:** Predict polyamine log2 abundance from species + disease status + confounders
   - **Feature selection:** Random Forest pre-screen to top 80 features (by importance)
   - **Models:** Random Forest, Gradient Boosting, ElasticNet, XGBoost
   - **Validation:** Repeated 10×3 KFold cross-validation
   - **Metrics:** R², MAE, RMSE, Spearman ρ (predicted vs. actual)

4. **ROC-AUC classification** (`04_roc_auc.py`):
   - **Binarization:** Split metabolite log2 abundance at median (high vs. low)
   - **Validation:** Stratified 10-fold CV; out-of-fold predictions aggregated
   - **Metrics:** AUC-ROC, AUC-PR, F1, Accuracy, Recall, Precision
   - **Plots:** ROC curves and Precision-Recall curves per model

5. **ML metrics summary** (`05_ml_summary.py`):
   - Aggregate classification performance across models and polyamines
   - Grouped bar chart and CSV export

6. **SHAP feature importance** (`06_shap.py`):
   - Compute SHAP values using TreeExplainer (tree models) or LinearExplainer (ElasticNet)
   - Generate beeswarm, bar, waterfall, and dependence plots
   - Identify top species drivers per polyamine

7. **SHAP-weighted bipartite network** (`07_shap_network.py`):
   - Edge weight = SHAP importance × best AUC (composite importance score)
   - Export as graphML for Cytoscape

8. **Meta-analysis** (`08_meta_analysis.py`):
   - Pool Spearman correlations (Fisher z-transformed) across cohorts using DerSimonian-Laird random-effects model
   - Compute heterogeneity: I² and τ²
   - Forest plots per species-polyamine pair
   - FDR correction across all tested pairs

**Outputs:** ML performance metrics, SHAP plots, meta-analysis forest plots, composite importance networks

---

## Stage 4: Source Attribution (9 scripts)

**Goal:** Assign each polyamine to its most likely microbial source species, validated against literature-curated known producers.

**Key Steps:**

1. **Literature validation** (`01_literature.py`):
   - Curate `LITERATURE_PRODUCERS` dictionary from Wolken (2018), Gao (2019), Hanfrey (2011)
   - Map known polyamine-producing genera to GTDB taxonomy

2. **Source label derivation** (`02_derive_labels.py`):
   - For each sample, identify species with **positive correlation** to target polyamine in that disease stage
   - Assign **highest CLR-transformed abundance** species as putative source
   - NumPy-vectorized implementation for efficiency

3. **Feature matrix builder** (`03_feature_matrix.py`):
   - X = log2 metabolite abundances + one-hot encoded `Study.Group`
   - y = integer-encoded source species labels
   - StandardScaler normalization
   - Drop classes with <5 samples (insufficient for CV)

4. **Classifiers and CV runner** (`04_classifiers.py`):
   - **Models:** Random Forest (500 trees), Gradient Boosting (300), Logistic Regression (multinomial), XGBoost (300)
   - **Validation:** 10×3 RepeatedStratifiedKFold
   - **Metrics:** Balanced accuracy, F1-macro (handle class imbalance)

5. **Classification main loop** (`05_classification.py`):
   - Iterate over datasets × polyamines
   - Derive source labels → RF pre-screen (top 50 features) → run all 4 classifiers
   - Save results to `source_classification_results.csv`

6. **Classification plots** (`06_plots.py`):
   - Feature importance bar chart (top 20 metabolites)
   - Training confusion matrix for best-performing metabolite per dataset

7. **Classifier benchmarking** (`07_benchmarking.py`):
   - Overall CV model comparison (mean balanced accuracy across all tasks)
   - Per-polyamine model comparison
   - **Literature concordance:** % of top-ranked source species that match known producers at genus level
   - Save `polyamine_concordance.csv`

8. **Conceptual framework diagram** (`08_framework.py`):
   - Generate 8-step U-shaped pipeline flowchart using matplotlib
   - Save as `source_attribution_framework.png`

9. **Polyamine microbial source attribution** (`09_attribution.py`):
   - Apply best-validated classifier labels to all polyamines across all cohorts
   - Horizontal bar charts per polyamine: green bars = known producers, grey bars = novel predictions
   - Save `polyamine_source_attribution.csv`

**Outputs:** Source species assignments, literature concordance metrics, attribution bar charts, conceptual framework diagram

---

## Computational Environment

**Language:** Python 3.12

**Core Dependencies:**
- Data manipulation: `pandas`, `numpy`
- Statistical analysis: `scipy`, `statsmodels`, `pingouin`
- Machine learning: `scikit-learn`, `xgboost`, `imbalanced-learn`
- Explainability: `shap`
- Network analysis: `networkx`
- Visualization: `matplotlib`, `seaborn`

**Installation:**
```bash
pip install -r requirements.txt
```