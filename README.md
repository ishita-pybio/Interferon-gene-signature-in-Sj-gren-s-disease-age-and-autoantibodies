# Interferon-gene-signature-in-Sj-gren-s-disease-age-and-autoantibodies
Python analysis of public blood gene expression data testing whether the interferon signature in Sjögren's disease varies with age and autoantibodies.


## Question
Does the blood interferon signature differ with age in women with Sjögren's disease?

## Hypothesis decisions (significance level 0.05)
| Null hypothesis | Decision |
| Main: no association between age and interferon score | Fail to reject (p = 0.87) |
| No difference between patients and controls | Reject (all three datasets) |
| No association with anti-Ro, anti-La or IgG | Reject (FDR-corrected) |
| No association with ESSDAI | Fail to reject (p = 0.054) |

Full code, reasoning and observations are in `sjogrens_interferon_analysis.ipynb`.

## Data
Public whole-blood microarray datasets from NCBI GEO.

| Dataset | Controls | Patients | Used for |
|---|---|---|---|
| GSE84844 | 30 (female) | 29 (female; 1 male excluded) | Group, age and antibody analyses |
| GSE66795 | 29 | 131 | Replication of group difference |
| GSE51092 | 32 | 190 | Replication of group difference (sex not listed per sample) |

## Methods
- Interferon score: mean z-score of ISG15, IFI44L, MX1 and IFIT3, standardised to the controls of each dataset.
- Group comparisons: Mann-Whitney U test.
- Associations: Spearman correlation.
- Multiple testing: Benjamini-Hochberg correction across the four clinical markers.

## Results

### 1. Patients had higher interferon scores (all three datasets)
| Dataset | Control median | Patient median | p |
|---|---|---|---|
| GSE84844 | -0.29 | 1.84 | 4.9e-06 |
| GSE66795 | -0.11 | 2.84 | 3.2e-11 |
| GSE51092 | -0.26 | 1.68 | 1.0e-06 |

Score sizes should not be compared between datasets, because each is standardised to its own controls.

### 2. No significant association with age (GSE84844)
- Female patients: rho = 0.03, p = 0.87 (n = 29)
- Female controls: rho = 0.04, p = 0.82 (n = 30)

The initial hypothesis (lower score at older ages) was not supported.

### 3. Association with autoantibodies (GSE84844, female patients)
| Marker | n | rho | FDR-corrected p |
|---|---|---|---|
| Anti-Ro | 29 | 0.78 | 0.000003 |
| Anti-La | 28 | 0.57 | 0.003 |
| IgG | 29 | 0.54 | 0.003 |
| ESSDAI | 29 | 0.36 | 0.054 |

### 4. Exploratory: anti-Ro status
- Negative (n = 6): median score -0.16
- Positive (n = 23): median score 2.23
- Mann-Whitney p = 3.0e-05
- Within positive patients: rho = 0.57, p = 0.004

The cut-off (log2 value above 1.4) was chosen from the floor value in the data after plotting. It is not a clinical threshold.

## Limitations
- Small sample for the age analysis, with only two patients under 45. A weak or moderate age effect cannot be excluded.
- Patients were older than controls in GSE84844 (mean 61 vs 39 years).
- Age is not menopausal status, and the data are cross-sectional.
- Treatment and infection were not adjusted for.
- Antibody results come from one dataset and have not been replicated here.
- The link between interferon and anti-Ro is already known; this analysis is consistent with it.

## Figures
- : scores in patients and controls, and score against age
- : score against anti-Ro level

## Data sources
## Data sources
All data are from NCBI Gene Expression Omnibus (GEO).

- [GSE84844](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE84844): Tasaki S. et al. (2017). Multiomic disease signatures converge to cytotoxic CD8 T cells in primary Sjögren's syndrome. *Annals of the Rheumatic Diseases*, 76(8), 1458–1466. https://doi.org/10.1136/annrheumdis-2016-210788

- [GSE66795](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66795): James K. et al. (2015). A transcriptional signature of fatigue derived from patients with primary Sjögren's syndrome. *PLOS ONE*. https://doi.org/10.1371/journal.pone.0143970

- [GSE51092](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE51092): Lessard C.J. et al. (2013). Variants at multiple loci implicated in both innate and adaptive immune responses are associated with Sjögren's syndrome. *Nature Genetics*. https://pubmed.ncbi.nlm.nih.gov/24097067/
