> This page documents the earlier pipeline (tag `v1.0-thesis`). Its results are superseded; see [[What changed in v2.0]].

# Evidence Streams (E1–E9) Reference

The nine-stream evidence scoring matrix integrates orthogonal lines of statistical and mechanistic evidence to identify high-confidence microbial producer candidates for CRC-associated metabolites. Each stream contributes 0 or 1 point to the total score (max = 9).

---

## Stream Definitions

| Stream | Code | Description | Cluster |
|--------|------|-------------|---------|
| SHAP stability | E1 | Mean \|SHAP\| across 10 outer folds; species ranked in top 20 for the target metabolite | STAT |
| Spearman significance | E2 | Partial-correlation q < 0.05 after adjustment for age, BMI, sex, alcohol use, and Brinkman index | STAT |
| KEGG enzyme presence | E3 | Known KEGG pathway EC entry linking the species to the metabolite class | ORTHOGONAL |
| GLASSO co-abundance | E4 | Edge present in the GLASSO partial-correlation network (q < 0.05) | ORTHOGONAL |
| MOFA factor loading | E5 | Species and metabolite co-load on the same CRC stage-associated MOFA+ factor (q < 0.05) | ORTHOGONAL |
| Mediation significance | E6 | Significant Average Causal Mediation Effect (ACME) in bootstrap mediation, n_boot = 1,000 (q < 0.05) | ORTHOGONAL |
| Within-stage Spearman | E7 | Significant species–metabolite Spearman correlation within ≥ 1 CRC trajectory stage (q < 0.05) | ORTHOGONAL |
| GutSMASH BGC | E8 | GutSMASH biosynthetic gene cluster (BGC) classification supports production of the metabolite class | TRINITY |
| MICOM flux | E9 | Non-zero predicted community metabolic flux for the species→metabolite pair (tradeoff = 0.5, AGORA103 models) | TRINITY |

---

## TRINITY Validation Criterion

A species–metabolite pair achieves **TRINITY** status when it satisfies all three pillars simultaneously:

```
TRINITY = STAT (E1 or E2 ≥ 1) AND E8 = 1 AND E9 = 1
```

This requires orthogonal confirmation from:
1. **Statistical association** (SHAP-ranked ML feature or significant partial correlation)
2. **Genomic capacity** (GutSMASH BGC evidence for the biosynthetic route)
3. **Community metabolic flux** (MICOM FBA flux prediction)

---

## Scoring Clusters

| Cluster | Streams | Interpretation |
|---------|---------|----------------|
| STAT | E1, E2 | Primary statistical evidence from ML and correlomics |
| ORTHOGONAL | E3–E7 | Converging lines of indirect / supporting evidence |
| TRINITY | E8, E9 | Mechanistic, genome-level and flux-level confirmation |

---

## Implementation Notes

- **E1** is computed from out-of-fold (OOF) SHAP values assembled across 10 stratified outer folds to avoid inflated importance scores.
- **E2** uses `pingouin.partial_corr` with confounders: age, BMI, sex, alcohol, Brinkman index; FDR correction by Benjamini–Hochberg.
- **E4** is derived from a GLASSO (graphical lasso) network pre-filtered at |ρ| ≥ 0.20; edges pass BH-corrected q < 0.05.
- **E6** forward-direction (CRC stage → metabolite) results should be interpreted with caution — forward mediation significance may reflect a selection artifact in the SHAP-ranked input set.
- **E8** covers 15 metabolite classes mined from GutSMASH across the top-50 SHAP-ranked species.
- **E9** uses equal-abundance initial conditions (tradeoff = 0.5) to avoid confounding by species-level abundances.

See notebooks [07_advanced_evidence_integration.ipynb](../Notebooks/07_advanced_evidence_integration.ipynb) and [08_general_metabolite_source_attribution.ipynb](../Notebooks/08_general_metabolite_source_attribution.ipynb) for implementation details.
