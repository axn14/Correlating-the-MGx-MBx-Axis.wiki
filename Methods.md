# Methods

## Detailed Analytical Methods

This section provides technical details suitable for a methods section of a research manuscript.

---

## 1. Data Acquisition and Preprocessing

### 1.1 Cohort Selection

We curated 8 publicly available shotgun metagenomic and metabolomic datasets from studies of colorectal cancer (CRC), inflammatory bowel disease (IBD), irritable bowel syndrome (IBS), and end-stage renal disease (ESRD). Inclusion criteria required: (1) matched species-level taxonomic profiling and untargeted metabolomics, (2) sample-level metadata including disease classification, and (3) availability of raw abundance tables. YACHIDA-CRC-2019 was designated as the primary cohort due to its large sample size (~600) and comprehensive CRC staging (healthy subjects [HS], matched polyps [MP], stages 0, I/II, III/IV).

### 1.2 Duplicate Sample Removal

To avoid pseudo-replication across cohorts, we performed systematic duplicate detection by computing pairwise similarity scores based on:
- Exact match of `Sample_ID` or `Subject_ID`
- Hamming distance of metadata fingerprints (Study.Group, Age, Gender, BMI)
- Pearson correlation of species abundance profiles (ρ > 0.95)

Samples flagged as duplicates were retained in YACHIDA-CRC-2019 (reference cohort) and removed from ERAWIJANTARI-GASTRIC-CANCER-2020.

### 1.3 Taxonomy Harmonization

GTDB (Genome Taxonomy Database) species-level taxonomy strings were parsed to extract binomial species names (e.g., `s__Bacteroides_fragilis` → `Bacteroides fragilis`). Where multiple taxonomic annotations mapped to the same species name, abundances were aggregated by summation. This step resolved inconsistencies arising from different database versions or strain-level annotations.

### 1.4 Metabolite Annotation

Metabolite columns were annotated with KEGG compound IDs where available. The six target polyamines (putrescine [C00134], spermidine [C00315], spermine [C00750], N-acetylputrescine [C02714], N1,N12-diacetylspermine [C02567], cadaverine [C01672]) were flagged and protected from downstream filtering steps.

### 1.5 Quality Control Filtering

**Prevalence filtering:** Features detected in fewer than a minimum proportion of samples were removed to reduce noise:
- **Species:** ≥20% prevalence
- **Metabolites:** ≥15% prevalence
- **Exception:** Polyamines were retained regardless of prevalence

**Variance filtering:** Features with near-zero variance (coefficient of variation < 0.01) were removed, as they provide negligible discriminatory power.

**Outlier detection:** PCA was performed on log-transformed data to identify and flag extreme outliers (samples beyond 3 SD from centroid in the first 5 PCs). Outliers were visually inspected but not automatically excluded.

### 1.6 Data Transformation

To stabilize variance and approximate normality:
- **Species abundances:** log₁₀(x + 10⁻⁶) transformation (pseudocount prevents log(0))
- **Metabolite abundances:** log₂(x + 1) transformation

For compositional data analysis (CoDa), centered log-ratio (CLR) transformation was applied where appropriate:

$$\text{CLR}(x_i) = \log \frac{x_i}{g(x)}$$

where $g(x)$ is the geometric mean of the composition.

---

## 2. Association Mapping

### 2.1 Global Microbiome-Metabolome Association Tests

**Mantel test:** We computed the correlation between microbiome and metabolome Bray-Curtis dissimilarity matrices using the Mantel test (9,999 permutations). This non-parametric test assesses whether overall community composition predicts metabolic profiles.

**Redundancy Analysis (RDA):** Constrained ordination was performed using the microbiome matrix as explanatory variables and the metabolome as response. Significance was assessed via permutation test (999 permutations). The constrained variance (R²) quantifies the proportion of metabolome variation explained by microbiome composition.

**Partial Least Squares (PLS):** We used 10-fold cross-validated PLS regression (scikit-learn `PLSRegression`) to predict metabolome from microbiome. The cross-validated R² was used as a measure of predictive strength.

### 2.2 Alpha Diversity Analysis

Shannon diversity (H') was computed for each sample:

$$H' = - \sum_{i=1}^{S} p_i \ln p_i$$

where $p_i$ is the relative abundance of species $i$ and $S$ is species richness. Group comparisons used:
- **Two groups:** Mann-Whitney U test (non-parametric)
- **Three or more groups:** Kruskal-Wallis H test followed by Dunn's post-hoc test with Benjamini-Hochberg FDR correction

### 2.3 Differential Abundance Testing

For each species and metabolite, we performed Mann-Whitney U tests comparing disease groups (e.g., CRC vs. Healthy). Effect sizes were quantified as log₂ fold-change:

$$\text{log}_2 \text{FC} = \log_2 \frac{\text{mean}_{\text{CRC}}}{\text{mean}_{\text{Healthy}}}$$

Multiple testing correction was applied using the Benjamini-Hochberg procedure (FDR < 0.05). Results were visualized as volcano plots with polyamines highlighted.

### 2.4 Correlation Analysis

**Pairwise Spearman correlations:** We computed Spearman's rank correlation coefficient (ρ) for all species × metabolite pairs within each disease stratum:

$$\rho = 1 - \frac{6 \sum d_i^2}{n(n^2 - 1)}$$

where $d_i$ is the difference in ranks. Significance was assessed at q < 0.05 after FDR correction within each stratum.

**Partial correlations:** To account for confounders, we computed partial Spearman correlations using the `pingouin.partial_corr()` function, controlling for:
- Age (continuous)
- BMI (continuous)
- Gender (categorical)
- Dataset origin (categorical)

### 2.5 Network Analysis

**Bipartite network construction:** We constructed a bipartite graph $G = (V_S, V_M, E)$ where $V_S$ represents species nodes, $V_M$ represents metabolite nodes, and edges $E$ are added if:
- |ρ| ≥ 0.3 (moderate to strong correlation)
- q < 0.05 (FDR-corrected significance)

**Community detection:** The Louvain algorithm was applied to identify densely connected modules. For polyamine-centric analysis, we extracted 1-hop ego subnetworks (all species directly connected to each polyamine).

**Network visualization:** Layouts were generated using the Fruchterman-Reingold force-directed algorithm. Node size was scaled by degree centrality; edge width by |ρ|.

---

## 3. Machine Learning Validation

### 3.1 Feature Engineering

**Feature matrix (X):** Species log-abundances + confounders (Age, BMI, Gender [one-hot encoded], Study.Group [one-hot encoded])

**Target variable (y):** 
- **Regression:** log₂ polyamine abundance
- **Classification:** Binarized at median (high vs. low abundance)

**Feature selection:** Random Forest-based recursive feature elimination to select the top 80 most important features (by mean decrease in impurity).

### 3.2 Model Training and Validation

**Regression models:**
1. Random Forest Regressor (500 trees, max_depth=20, min_samples_split=5)
2. Gradient Boosting Regressor (300 trees, learning_rate=0.05, max_depth=5)
3. ElasticNet (α=0.1, L1 ratio=0.5)
4. XGBoost Regressor (300 trees, learning_rate=0.05, max_depth=6)

**Cross-validation:** Repeated 10-fold cross-validation (3 repeats = 30 total folds) to obtain robust performance estimates.

**Metrics:** R², Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), Spearman ρ (predicted vs. actual)

**Classification models:** Same algorithms with classifier variants.

**Metrics:** AUC-ROC, AUC-PR, F1-score, balanced accuracy, precision, recall

### 3.3 SHAP Feature Importance

To quantify the contribution of individual species to polyamine predictions, we computed SHAP (SHapley Additive exPlanations) values using TreeExplainer (for tree-based models) or LinearExplainer (for ElasticNet). SHAP values represent the marginal contribution of each feature to the prediction for each sample:

$$\phi_i = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!(|F|-|S|-1)!}{|F|!} [f_{S \cup \{i\}}(x_{S \cup \{i\}}) - f_S(x_S)]$$

where $F$ is the full feature set and $S$ is a subset excluding feature $i$. Global feature importance was summarized as mean(|SHAP|) across all samples.

### 3.4 Meta-Analysis

To assess cross-cohort replicability, we performed random-effects meta-analysis of Spearman correlations using the DerSimonian-Laird estimator:

**Step 1:** Fisher z-transformation of correlations:

$$z_i = \frac{1}{2} \ln \frac{1 + \rho_i}{1 - \rho_i}$$

**Step 2:** Variance estimation:

$$\text{Var}(z_i) = \frac{1}{n_i - 3}$$

**Step 3:** Pooled effect size:

$$\bar{z} = \frac{\sum w_i z_i}{\sum w_i}, \quad w_i = \frac{1}{\text{Var}(z_i) + \tau^2}$$

where $\tau^2$ is the between-study variance. Heterogeneity was quantified using I² statistic:

$$I^2 = \frac{Q - (k-1)}{Q} \times 100\%$$

where Q is Cochran's Q statistic and k is the number of studies.

---

## 4. Source Attribution

### 4.1 Literature-Based Validation

We curated a list of experimentally validated polyamine-producing microbial genera from the literature:
- **Wolken et al. (2018):** *Escherichia coli* polyamine biosynthesis pathways
- **Gao et al. (2019):** Gut microbiome polyamine metabolism in CRC
- **Hanfrey et al. (2011):** Bacterial polyamine transporters and biosynthesis

For each predicted source species, we computed **genus-level concordance**: the proportion of top-ranked species whose genus matches a known producer.

### 4.2 Source Label Derivation

For each sample $j$ and polyamine $p$, the putative source species was defined as:

$$\text{source}_j = \arg\max_{s \in S^+} \text{CLR}(s_j)$$

where $S^+ = \{s : \rho(s, p) > 0 \text{ and } q(s,p) < 0.05\}$ is the set of species positively correlated with polyamine $p$ in the disease stage of sample $j$.

### 4.3 Multi-Class Classification

**Task:** Predict source species from metabolite profile.

**Models:**
1. Random Forest (500 trees, balanced class weights)
2. Gradient Boosting (300 trees)
3. Multinomial Logistic Regression (L2 penalty, C=1.0)
4. XGBoost (300 trees, scale_pos_weight=balanced)

**Validation:** 10×3 RepeatedStratifiedKFold cross-validation

**Metrics:** Balanced accuracy (accounts for class imbalance), macro-averaged F1-score

**Feature selection:** Random Forest pre-screen to top 50 metabolites (by importance)

**Sample exclusion:** Species classes with <5 samples were excluded to ensure sufficient representation in CV folds.

### 4.4 Final Source Assignment

For each polyamine, the species with the highest mean classification probability (averaged across CV folds and models) was designated as the primary microbial source. Secondary sources were defined as species with classification probability >0.1.

---

## 5. Statistical Significance and Multiple Testing Correction

All hypothesis tests were corrected for multiple testing using the Benjamini-Hochberg procedure to control the false discovery rate (FDR) at q < 0.05. For meta-analyses, FDR correction was applied across all tested species-metabolite pairs globally.

Confidence intervals for meta-analysis effect sizes were computed at the 95% level. For machine learning models, 95% confidence intervals on performance metrics were estimated via bootstrapping (1,000 resamples).

---

## 6. Software and Reproducibility

All analyses were conducted in Python 3.8.10. Key package versions:
- pandas 1.3.3
- numpy 1.21.2
- scipy 1.7.1
- scikit-learn 1.0.1
- xgboost 1.5.0
- shap 0.40.0
- statsmodels 0.13.0
- pingouin 0.5.0
- networkx 2.6.3
- matplotlib 3.4.3
- seaborn 0.11.2

Random seeds were set to 42 for all stochastic procedures to ensure reproducibility. The complete analysis pipeline is version-controlled on GitHub with tagged releases corresponding to manuscript versions.