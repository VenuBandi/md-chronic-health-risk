# Maryland Chronic Health Risk Index — County Analysis

**Sub-analysis of the [CDC PLACES CHRI project](https://github.com/VenuBandi/cdc-chronic-health-risk)**

**Author:** Venu Bandi · MPS Data Science, UMBC  
**Data:** CDC PLACES 2024 · 1,458 Maryland census tracts · 24 counties

---

## Core Finding

> Two Maryland counties — **Worcester** and **Talbot** (Eastern Shore) — carry **nationally high chronic disease burden** (top tercile CHRI) while appearing low-vulnerability by SDOH measures. Standard SDOH-based program targeting would deprioritize them.

| County | CHRI Score | SDOH Score | Divergent Tracts | Status |
|---|---|---|---|---|
| Worcester | 50.2 | 14.3 | 10 | ⚠ **Missed** |
| Talbot | 47.8 | 14.7 | 7 | ⚠ **Missed** |
| Dorchester | 52.0 | 24.6 | 1 | High CHRI + High SDOH |
| Somerset | 50.1 | 26.0 | 1 | High CHRI + High SDOH |
| Baltimore City | 42.8 | 38.7 | — | High SDOH (correctly identified) |
| Howard | 35.7 | 14.2 | 0 | Low CHRI + Low SDOH |

---

## Interactive Map

<a href="https://venubandi.github.io/md-chronic-health-risk/map/" target="_blank"><strong>→ Open Maryland CHRI County Map (opens in new tab)</strong></a>

> **Four views:**
> - 🟠 **CHRI Tier** — county chronic disease burden on national scale
> - 🔵 **SDOH Vulnerability** — PLACES-based proxy (6 SDOH measures)
> - ⬛ **Bivariate** — both variables simultaneously; bright red = missed
> - 🔴 **Missed Counties** — highlights Worcester & Talbot

---

## Methodology

CHRI is computed on the **national scale** (all 58,810 US census tracts with complete CDC PLACES 2024 data), then applied to Maryland:

1. **National PCA** — PC1 on 10 standardized disease rates; PC1 explains 69.5% variance
2. **National scaling** — CHRI scores 0–100 relative to national min/max
3. **County aggregation** — mean CHRI across all complete tracts in each Maryland county
4. **Tier classification** — national tercile cutoffs (CHRI: 37.7 / 45.2; SDOH: 15.4 / 24.4)

This means Maryland CHRI scores **compare directly** to the national analysis.

**BRFSS Limitation:** All predictors and disease targets share the same BRFSS/MrP pipeline. USALEEP external validation (r = −0.471) is independent of BRFSS.

---

## Why Eastern Shore?

Worcester and Talbot counties are coastal agricultural counties. High CHD/COPD/diabetes rates likely reflect:
- Rural access barriers (lack of transport is in the SDOH composite — but county-level average is diluted by wealthier areas)
- Aging population (Eastern Shore has above-average median age)
- Agricultural occupational exposures
- Limited primary care density

Their **low SDOH scores** reflect relatively low poverty and food insecurity at the county level — masking within-county variation in disease burden.

---

## Key Numbers

| Metric | Value |
|---|---|
| Maryland tracts analyzed | 1,458 |
| Missed counties (national scale) | 2 (Worcester, Talbot) |
| Highest CHRI county | Dorchester (52.0) |
| Lowest CHRI county | Howard / Montgomery (35.7) |
| National CHRI cut (top tercile) | ≥ 45.2 |
| National SDOH cut (bottom tercile) | ≤ 15.4 |

---

## Relationship to National Analysis

This is a geographic sub-analysis of the [CDC PLACES CHRI project](https://github.com/VenuBandi/cdc-chronic-health-risk). The same PCA loadings and scaling are applied. For the national picture (977 divergent tracts, 424 missed counties), see the parent repo.
