> This page documents the earlier pipeline (tag `v1.0-thesis`). Its results are superseded; see [[What changed in v2.0]].

# Key Results Summary

Quantitative results from the full nine-notebook pipeline applied to the YACHIDA-CRC-2019 cohort.

---

## Cohort

| Parameter | Value |
|-----------|-------|
| Total samples (after deduplication) | n = 347 |
| Healthy | n = 127 |
| Stage_0 | n = 27 |
| High-risk adenoma (HS) | n = 30 |
| Stage I–II CRC | n = 69 |
| Stage III–IV CRC | n = 54 |
| Multiple polyp (MP) | n = 40 |
| Species features (post-prevalence filter ≥10%) | 4,392 |
| Metabolite features (post-prevalence filter ≥15%) | 249 |

---

## Community-Level Analysis (NB02)

| Test | Result |
|------|--------|
| PERMANOVA (Aitchison distance) | pseudo-F = 1.61, p = 0.011, R² = 0.009 |
| Dysregulated metabolites (Healthy vs. Advanced CRC, q < 0.05) | 12 |
| Dysregulated species (Healthy vs. Advanced CRC, q < 0.05) | 22 |
| Spearman associations after pre-filter \|ρ\| ≥ 0.20 | ~15,000 pairs tested |
| Significant species–metabolite associations (q < 0.05) | 6,465 |
| Surviving partial-correlation adjustment | 6,454 (99.8%) |

---

## Machine Learning — Metabolite Prediction (NB03)

Nested cross-validation: 10-fold stratified outer CV; inner 3-fold Optuna TPE hyperparameter optimisation (30 trials per model per fold).

| Model | Wins / 45 targets | Mean R² | Median R² |
|-------|-------------------|---------|-----------|
| ElasticNet | 13 | −0.522 | — |
| XGBoost | 11 | 0.002 | −0.005 |
| SVR (RBF) | 11 | 0.015 | — |
| Random Forest | 8 | **0.052** | 0.032 |
| LightGBM | 2 | −0.001 | — |

**Best-predicted metabolites:**
- Sebacate (C08277): RF, R² = 0.392, ρ = 0.675
- N-Acetylputrescine (C02714): XGBoost, R² = 0.356, ρ = 0.645

RF positive R² fraction: 62.2% of targets (28/45).

---

## MOFA+ Multi-Omic Integration (NB04)

| Parameter | Value |
|-----------|-------|
| Latent factors | 15 |
| Convergence | 86 iterations |
| Stage-associated factors (q < 0.05) | 3 |
| Max McFadden R² (stage ~ factor) | 0.010 |

All stage-associated factors explain < 1% of CRC stage variance, consistent with heterogeneous stage-microbiome signal.

---

## Network & Mediation Analysis (NB05)

| Analysis | Result |
|----------|--------|
| Partial-correlation network edges (q < 0.05) | 1,992 |
| Network nodes (species) | 406 |
| Network nodes (metabolites) | 120 |
| Putrescine — species edges | 264 (betweenness centrality = 0.213) |
| Cadaverine — species edges | 166 (betweenness centrality = 0.130) |

**Bootstrap mediation (n_boot = 1,000; confounders: age, BMI, sex, alcohol):**
- Forward direction (Species → CRC stage → Metabolite): 30/30 significant ACME — interpreted as a selection artifact of the SHAP-ranked input set.
- **Reverse direction (Species → Metabolite → CRC stage): 0/30 significant ACME** — 95% CIs all cross zero, consistent with direct microbial metabolite production rather than stage-mediated cascades.

---

## TRINITY Validation (NB07–NB09)

Nine-stream evidence matrix (E1–E9); see [Evidence Streams](Evidence-Streams) for definitions.

**11 TRINITY-validated genus–metabolite pairs** spanning *Escherichia*, *Fusobacterium*, *Megasphaera*, *Collinsella*, *Prevotella*, and related genera; metabolites include lactate, isoleucine, leucine, riboflavin, and urea.

### Species-Level Trinity Pairs (NB09)

Three species achieved full TRINITY confirmation at species resolution (same MAG across all three evidence streams):

| Species | Metabolite | CRC Enrichment | Adv. CRC p-value |
|---------|-----------|----------------|------------------|
| *Bilophila wadsworthia* | Isoleucine | Advanced CRC | p = 0.039 |
| *Sutterella wadsworthensis_A* | Leucine | Advanced CRC | p < 0.001 |
| *Fusobacterium animalis* | Phenylalanine | Advanced CRC | p = 0.001 |

Note: *Alistipes faecigallinarum* → Succinate is confirmed at **genus level** (Early p < 0.001, Adv p = 0.001) — it is not a species-level trinity pair.

---

## GutSMASH & MICOM (NB06, NB09)

| Analysis | Setting / Result |
|----------|-----------------|
| GutSMASH BGC mining | Top-50 SHAP-ranked species, 15 metabolite classes |
| MICOM community FBA | AGORA103 reference models, tradeoff = 0.5, equal-abundance initialisation |
