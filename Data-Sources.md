> This page documents the earlier pipeline (tag `v1.0-thesis`). Its results are superseded; see [[What changed in v2.0]].

# Data Sources

Details on cohorts, databases, and external resources used in the pipeline.

---

## Primary Analysis Cohort

### Yachida et al. 2019 (*Nature Medicine*)
- **Citation:** Yachida S, et al. Metagenomic and metabolomic analyses reveal distinct stage-specific phenotypes of the gut microbiota in colorectal cancer. *Nature Medicine* 25, 968–976 (2019). DOI: 10.1038/s41591-019-0458-7
- **Samples:** 347 stool samples
- **CRC staging:** Healthy → Stage 0 (intramucosal) → HS (high-grade adenoma) → Stage I/II → Stage III/IV → MP (metachronous polyp)
- **Data types:** Shotgun metagenomics (Illumina) + untargeted LC-MS metabolomics
- **Taxonomic profiling:** MetaPhlAn4, species-level relative abundances
- **Metabolites:** KEGG compound ID–annotated; log₁₀-transformed

---

## Validation Cohort

### Sinha et al. 2016 (*Science*)
- **Citation:** Sinha R, et al. Assessment of variation in microbial community amplicon sequencing by the Microbiome Quality Control (MBQC) project consortium. *Science* (2016).
- **Comparison:** Healthy vs CRC (binary)
- **Purpose:** Cross-cohort replication of differential abundance findings

---

## Planned LODO Cohorts

These cohorts are registered in `utils.py` as `DATASETS_LODO` for leave-one-dataset-out cross-validation. Data files are to be placed in `Data/` once acquired.

| Constant | Publication | Description |
|---|---|---|
| `KONG_EOCRC_2023` | Kong et al. 2023 *Nature Communications* | Early-onset CRC; shotgun + LC-MS; Asian cohort |
| `SINHA_VOGTMANN_SHOTGUN` | Vogtmann et al. 2022 | Shotgun metagenomics replacement for 16S Sinha 2016 |
| `BORENSTEIN_CRC` | Borenstein Lab (curated) | Paired shotgun-metabolomic CRC dataset |

**IBD cohorts excluded:**
- FRANZOSA-IBD-2019 and iHMP-IBDMDB-2019 are permanently excluded because gut inflammation confounds CRC-specific metabolic signatures at species level.

---

## Metabolic Model Database

### AGORA103 (NB09)
- **Citation:** Heinken A, et al. Genome-scale metabolic reconstruction of 7,302 human microorganisms for personalized medicine. *Nature Biotechnology* 41, 1320–1331 (2023). DOI: 10.1038/s41587-022-01628-0
- **Content:** Genome-scale metabolic reconstructions for 7,302 human gut microorganisms
- **Format:** QIIME2 artifact (`.qza`) containing per-species SBML models
- **Download:** https://zenodo.org/record/7548056
- **Coverage for Yachida:** ~30% of samples had ≥ 50% abundance coverage by AGORA103 species

### Western Diet Medium (NB09)
- **Source:** micom-dev/media repository
- **File:** `western_diet_gut.csv`
- **Content:** Maximum import flux bounds for ~100 dietary metabolites representing a Western European diet
- **Reference:** Diener et al. 2020, Table S2

---

## Genomic BGC Database

### GutSMASH Reference (NB06)
- **Tool:** GutSMASH (Martínez-Martínez et al. 2024)
- **Citation:** Martínez-Martínez MP, et al. GutSMASH predicts specialized primary metabolic gene clusters in the gut microbiota. *Nature Methods* 21, 399–409 (2024). DOI: 10.1038/s41592-023-02188-4
- **Content:** BGC predictions for 30 specialised metabolite classes across ~2,300 reference gut genomes
- **Usage:** Genus-level BGC capacity matching against SHAP-predicted producer genera

---

## KEGG Pathway Reference

- **Source:** KEGG REST API (https://rest.kegg.jp)
- **Usage:** Metabolite name resolution (compound IDs → human-readable names), pathway annotation
- **Cached locally:** `utils.POLYAMINE_KEGG`, `utils.SCFA_KEGG`, `utils.BILE_ACID_KEGG`

### Metabolite Class Groupings
| Class | Key KEGG IDs | Biological Relevance |
|---|---|---|
| Polyamines | C00134, C01672, C00315, C00750, C00261, C00077 | CRC-associated biogenic amines; arginine catabolism |
| SCFAs | C00246, C00163, C00033, C01134 | Microbiota fermentation products; colonocyte energy |
| Secondary BAs | C04515, C17231 | 7α-dehydroxylation products; carcinogenic potential |
| Indoles | C00463, C00078, C10434 | Tryptophan catabolism; AhR signalling |
| BCAAs | C00123, C00183, C00407 | Stickland fermentation products; CRC association |

---

## PubMed Literature Evidence (NB06)

- **API:** NCBI E-utilities (https://eutils.ncbi.nlm.nih.gov/entrez/eutils)
- **Contact email:** andnair@gmail.com
- **Rate limit:** ≤ 3 requests/second (without registered API key)
- **Cache file:** `Results/tables/literature_evidence_cache.json`
- **Query strategy:** 5 query types per (genus, metabolite) pair — clinical, in_vivo, in_vitro, bioinformatic, general
