Welcome to the Correlating-metabolomics-to-microbial-sources wiki!

## Scientific Rationale

Polyamines are essential metabolites implicated in cell proliferation, differentiation, and tumor progression. While both host and microbial cells produce polyamines, the relative contribution of gut microbiota to the fecal polyamine pool—and how this shifts during colorectal carcinogenesis—remains poorly characterized. This project employs a multi-cohort, multi-omic approach combining:

1. Species-level metagenomic profiling (GTDB taxonomy)
2. Untargeted metabolomics (KEGG-annotated metabolite abundances)
3. Statistical association mapping (Spearman correlations, partial correlations, network analysis)
4. Machine learning classification and regression (Random Forest, XGBoost, SHAP feature importance)
5. Meta-analysis across cohorts (DerSimonian-Laird random-effects models)
6. Literature-based validation (known polyamine producers)

<img width="1000" height="2000" alt="image" src="https://github.com/user-attachments/assets/36885cab-5dfe-4a27-b05e-7bd98163eaa3" />

# Which at last brings us to the Key Research Questions:

1. Which microbial species exhibit the strongest statistical associations with polyamine abundance across disease states?
2. Can machine learning models accurately predict polyamine levels from species composition, and which species are the most important predictors?
3. Can identified microbial-polyamine associations replicate across independent cohorts?
4. Which species are the most likely biosynthetic sources of each polyamine and do those assignments align with known polyamine producing taxas from existing literature?