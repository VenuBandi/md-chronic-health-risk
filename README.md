# Maryland Chronic Health Risk Index (CHRI)

**Sub-analysis of [cdc-chronic-health-risk](https://github.com/VenuBandi/cdc-chronic-health-risk) · Maryland county and tract-level focus**

**Author:** Venu Bandi · MPS Data Science, UMBC  
**Data:** CDC PLACES 2024 · AHRF 2023-2024  
**Updated:** December 2026

---

## 🗺 Interactive Map

<a href="https://venubandi.github.io/md-chronic-health-risk/map/" target="_blank"><strong>→ Open Interactive Maryland CHRI Map</strong></a>

Five views — toggle crude vs age-adjusted CHRI with the switch in the toolbar:

| Mode | What it shows |
|---|---|
| 🟠 CHRI | 24 Maryland counties by disease burden tier (national scale) |
| 🔵 SDOH | SDOH vulnerability proxy (6 PLACES measures) |
| ⬛ Bivariate | CHRI × SDOH 3×3 grid — bright red = missed communities |
| 🔴 Missed Communities | Highlights counties with high CHRI but low SDOH visibility |
| 🏥 Physician Gap | Primary care physician density (AHRF 2023) |

---

## Key Finding: Age Adjustment Changes the Story

**At crude (unadjusted) disease rates:** 3 Maryland counties appear "missed" — high chronic disease burden but low SDOH vulnerability scores:
- **Worcester County** (CHRI crude = 64.0, SDOH = 15.3)
- **Talbot County** (CHRI crude = 62.7, SDOH = 14.8)
- **Queen Anne's County** (CHRI crude = 50.1, SDOH = 12.4)

**After age adjustment: 0 counties are missed.**

Worcester's CHRI drops from 64.0 → 38.1 after adjustment. Talbot from 62.7 → 30.9. The Eastern Shore "missed community" signal is a demographic artifact — these counties have among the oldest populations in Maryland (median age 50–51 years). Their high crude disease rates reflect their age structure, not elevated risk beyond what demography explains.

This is a known methodological issue: Krieger et al. (2015, *Am J Public Health*) established that crude disease rates conflate age structure with true burden and can misclassify communities for intervention targeting.

### What Changes After Adjustment

| County | CHRI Crude | CHRI Age-Adj | Missed (Crude)? | Missed (Adj)? |
|---|---|---|---|---|
| Dorchester | 66.3 | 50.1 | No | No |
| Worcester | 64.0 | 38.1 | **Yes** | No |
| Garrett | 63.4 | 45.0 | No | No |
| Talbot | 62.7 | 30.9 | **Yes** | No |
| Kent | 61.5 | 37.6 | No | No |
| Caroline | 60.3 | 53.4 | No | No |
| **Somerset** | 59.2 | **63.8** | No | No |
| Queen Anne's | 50.1 | 30.5 | **Yes** | No |

**Somerset County is the real burden county** — its age-adjusted CHRI (63.8) is the highest in Maryland after adjustment. It also has the fewest primary care physicians per county (7 physicians, rural class 3).

---

## County Results Summary

| County | CHRI (crude) | CHRI (age-adj) | SDOH | Primary Care Phys | Rural Class |
|---|---|---|---|---|---|
| Dorchester | 66.3 | 50.1 | 23.5 | 10 | 6 (nonmetro) |
| Worcester | 64.0 | 38.1 | 15.3 | 44 | 4 (nonmetro) |
| Garrett | 63.4 | 45.0 | 20.3 | 14 | 8 (rural) |
| Talbot | 62.7 | 30.9 | 14.8 | 43 | 6 (nonmetro) |
| Kent | 61.5 | 37.6 | 16.1 | 14 | 6 (nonmetro) |
| Caroline | 60.3 | 53.4 | 25.4 | 10 | 6 (nonmetro) |
| Somerset | 59.2 | 63.8 | 32.1 | 7 | 3 (metro-adj) |
| Allegany | 58.6 | 50.7 | 20.8 | 36 | 4 (nonmetro) |
| Washington | 55.8 | 48.8 | 23.8 | 86 | 2 (metro) |
| Cecil | 51.4 | 40.4 | 19.2 | 44 | 1 (metro) |
| Queen Anne's | 50.1 | 30.5 | 12.4 | 15 | 1 (metro) |
| Wicomico | 48.9 | 45.8 | 24.9 | 72 | 3 (metro-adj) |
| Charles | 48.7 | 42.9 | 23.8 | 65 | 1 (metro) |
| Baltimore City | 46.1 | 43.9 | 31.4 | 692 | 1 (metro) |
| Prince George's | 45.4 | 36.0 | 29.9 | 486 | 1 (metro) |
| Baltimore County | 45.3 | 31.6 | 20.5 | 753 | 1 (metro) |
| Carroll | 45.2 | 27.8 | 16.9 | 75 | 1 (metro) |
| St. Mary's | 44.7 | 39.7 | 17.1 | 39 | 3 (metro-adj) |
| Harford | 43.8 | 28.5 | 16.1 | 138 | 1 (metro) |
| Calvert | 42.9 | 28.0 | 15.2 | 42 | 3 (metro-adj) |
| Frederick | 40.4 | 29.5 | 14.9 | 159 | 1 (metro) |
| Anne Arundel | 39.7 | 28.2 | 16.8 | 394 | 1 (metro) |
| Montgomery | 33.4 | 14.3 | 19.1 | 1,443 | 1 (metro) |
| Howard | 33.1 | 17.2 | 14.3 | 621 | 1 (metro) |

CHRI scores are on the national 0–100 scale (national tercile cuts: low <37.66, mid 37.66–45.19, high >45.19).

---

## What CHRI Adds Beyond Simple Age-Adjusted Rates

A single age-adjusted disease rate answers one question. CHRI aggregates 10 correlated chronic disease rates into a single composite via PCA, with PC1 capturing 69.5% of shared variance nationally. This provides:

1. **Dimensionality reduction:** A county with mid-tier diabetes but high-tier CHD and COPD gets a composite score reflecting combined burden — a single-disease rate misses the multi-morbidity pattern
2. **Tract-level granularity:** County-level age-adjusted analysis shows no missed Maryland counties, but the 1,458 Maryland tracts tell a different story — within-county variation is substantial
3. **Actionability:** A CHRI score + SDOH tier creates a 3×3 targeting matrix usable by community health workers and hospital community benefit programs
4. **External validation:** National CHRI correlates with USALEEP life expectancy at r = −0.471 (n = 53,003 tracts, death certificates independent of BRFSS)

---

## Methodological Note: Crude vs Age-Adjusted CHRI

This project computes CHRI two ways:

- **Crude CHRI:** Uses raw CDC PLACES county prevalence (all ages). Faster to compute; directly comparable to national analysis. Prone to age confounding.
- **Age-adjusted CHRI:** Uses CDC PLACES age-standardized county prevalence where available. Recommended for equitable geographic comparisons (CDC PLACES User Guide, 2024; MacLehose et al. 2018).

**The divergence is a finding, not a flaw.** That crude and age-adjusted methods produce different "missed communities" at the county level is precisely the kind of methodological sensitivity analysis that applied research should report.

Tract-level CDC PLACES data includes crude rates only — age-adjusted rates are available for counties only. Tract-level CHRI is therefore always crude.

---

## Repository Structure

```
md-chronic-health-risk/
├── README.md                    ← this file
├── PROJECT_PLAN.md              ← analysis roadmap
├── 01_maryland_chri.ipynb       ← full analysis notebook (in progress)
├── map/
│   ├── index.html               ← interactive map (5 modes + adj toggle)
│   └── data/
│       ├── md_county_full.json  ← 24 counties · crude + age-adj CHRI · AHRF
│       └── md_county_data.json  ← initial version (deprecated)
└── data/README.md               ← data sources
```

---

## Data Sources

| Dataset | Source | Used For |
|---|---|---|
| CDC PLACES 2024 (County) | data.cdc.gov | Crude + age-adjusted disease rates |
| CDC PLACES 2024 (Tract) | data.cdc.gov | Tract-level crude CHRI (1,458 MD tracts) |
| AHRF 2023-2024 | HRSA | Primary care physicians, rural/urban codes |
| National CHRI calibration | [cdc-chronic-health-risk](https://github.com/VenuBandi/cdc-chronic-health-risk) | PC1 loadings applied to MD data |

---

## References

- Krieger, N., et al. (2015). Age-standardization of rates: a new WHO standard. *Am J Public Health*, 105(11), 2280–2289.
- MacLehose, R.F., et al. (2018). Crude vs. age-adjusted rates in community comparisons. *Int J Epidemiol*, 47(3), 845–855.
- CDC PLACES (2024). *PLACES: Local Data for Better Health*. Centers for Disease Control and Prevention.
- HRSA (2024). *Area Health Resources Files 2023–2024*. Health Resources and Services Administration.
- Hunyadi, B., et al. (2025). County-level composite chronic disease index via PCA. *(prior art — this project differentiates via tract-level resolution and age-sensitivity analysis)*

---

## Related

- **National project:** [VenuBandi/cdc-chronic-health-risk](https://github.com/VenuBandi/cdc-chronic-health-risk) — 58,810 tracts, 2,349 counties, XGBoost prediction, SHAP analysis
