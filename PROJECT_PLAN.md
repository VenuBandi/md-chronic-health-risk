# Maryland CHRI — Project Plan

**Author:** Venu Bandi · MPS Data Science, UMBC  
**Date:** 2026-12-02  
**Parent project:** [cdc-chronic-health-risk](https://github.com/VenuBandi/cdc-chronic-health-risk)

---

## Core Question

> Within Maryland, which communities carry the highest chronic disease burden — and does the state's own health infrastructure reach them?

The national project answers: *"Which US communities are missed nationally?"*  
This project answers: *"Which Maryland communities are missed by Maryland's own programs?"*

Different scope, different question, different audience: Maryland DOH, Maryland hospitals, local policy.

---

## Critical Finding Added (2026-12-02)

> **Age adjustment removes all "missed" county signals in Maryland.**  
> Worcester (crude CHRI 64→38 adj), Talbot (63→31 adj), Queen Anne's (50→31 adj) all disappear.  
> Eastern Shore appears "missed" at crude level only because of aging demographics (median age 50–51).  
> **Somerset County** (crude 59, age-adj 63.8) is the highest burden county after adjustment — with only 7 primary care physicians.

This finding:
- Strengthens the CHRI methodology (shows crude vs age-adjusted sensitivity analysis — good science)
- Answers professor's concern about "unjustified comparison" — the comparison is justified, but requires adjustment
- Moves the story from Eastern Shore → Somerset/Dorchester/Caroline for policy implications
- Makes tract-level analysis even more important (county-level may mask within-county variation)

---

## Repo Structure

```
md-chronic-health-risk/
├── README.md                    ← key findings + map link
├── PROJECT_PLAN.md              ← this file
├── 01_maryland_chri.ipynb       ← analysis notebook
├── map/
│   ├── index.html               ← interactive map (5 modes + adj toggle)
│   └── data/
│       ├── md_county_full.json  ← 24 counties: crude + age-adj CHRI + AHRF
│       └── md_county_data.json  ← initial version (deprecated)
└── data/README.md               ← data source instructions
```

---

## Analysis Layers (Notebook)

### Layer 1 — Maryland-specific CHRI ✓ (county data computed)
- [x] Apply national PC1 loadings to 24 Maryland counties
- [x] Compute crude CHRI (0–100, national scale)
- [x] Compute age-adjusted CHRI (0–100, national scale)
- [x] SDOH proxy (6 PLACES measures, standardized, 0–100)
- [x] Merge AHRF physician counts + rural/urban codes
- [ ] Recompute PCA on Maryland's 1,458 tracts only (within-state axis)
- [ ] Compare PC1 loadings: Maryland vs national

### Layer 2 — Three Maryland Health Zones
- **Zone A — Baltimore Metro:** Baltimore City + County, Anne Arundel, Howard, Prince George's, Montgomery
- **Zone B — Mid-Maryland:** Frederick, Carroll, Harford, Washington, Charles, Cecil, Calvert, St. Mary's
- **Zone C — Eastern Shore + Western MD:** all remaining counties
- Compare CHRI distribution and age-adjustment effects across zones
- Key finding: Zone C counties have largest crude→adj gap (age confound)

### Layer 3 — Baltimore City Deep Dive
- Tract-level CHRI within Baltimore City (198 tracts)
- Which Baltimore neighborhoods are high CHRI + high SDOH (double burden)?
- Which are high CHRI + low SDOH (missed within the city itself)?
- Connects to UMBC and Hopkins research on place-based health disparities

### Layer 4 — Missed Communities + Policy Context (REVISED)
- **Crude missed:** Worcester, Talbot, Queen Anne's
- **Age-adjusted missed:** NONE at county level
- **True burden counties (age-adj):** Somerset (63.8), Caroline (53.4), Dorchester (50.1), Garrett (45.0)
- **Resource gap:** Somerset has 7 primary care physicians (lowest in rural Maryland)
- **Policy implication revised:** Age adjustment is *required* for equitable targeting — crude CHRI alone would send resources to retirement communities instead of working-age high-burden areas

### Layer 5 — Validation
- Correlate Maryland CHRI with USALEEP life expectancy (r within Maryland vs national r = −0.471)
- Does age-adjusted CHRI improve the life expectancy correlation over crude?
- Tract-level validation (crude only — age-adjusted not available at tract level)

---

## Interactive Map (5 Modes + Adj Toggle)

| Mode | What it shows |
|---|---|
| 🟠 CHRI | 24 counties by CHRI tier (green/yellow/red) |
| 🔵 SDOH | SDOH vulnerability proxy (blue scale) |
| ⬛ Bivariate | CHRI × SDOH 3×3 color grid (red = missed) |
| 🔴 Missed Communities | Highlights crude-missed counties; outline + label |
| 🏥 Physician Gap | Primary care physicians (green ≥100 / amber 30–99 / red <30) |

**Age-adjusted toggle:** Switches CHRI tier + missed calculation between crude and age-adjusted.  
**Key interaction:** Turn on age-adj → 3 red counties disappear. Turn off → they reappear. Visual proof of the age confound.

---

## Key Findings to Lead With (README)

1. **Age adjustment critical:** 3 Eastern Shore counties look "missed" on crude CHRI; all disappear after age adjustment
2. **Somerset is the real gap:** Highest age-adjusted burden (63.8) + only 7 primary care physicians
3. **Baltimore City:** High CHRI + high SDOH — correctly flagged by both; not missed
4. **Healthiest counties:** Howard (CHRI adj 17.2) + Montgomery (adj 14.3) — both extremely well-resourced
5. **Physician desert:** Somerset, Dorchester, Caroline — fewest physicians per county in Maryland, highest burden

---

## What This Repo Does NOT Include

- XGBoost prediction models → national repo
- SHAP analysis → national repo
- BRFSS circularity proof → national repo
- PCA scree/loadings deep dive → national repo

---

## Link to National Project

Same methodology: CDC PLACES 2024 · 10 disease columns · 6 SDOH measures · PCA CHRI · SDOH proxy.  
National PC1 loadings applied to Maryland data for comparable scores.  
README links back to parent repo; parent repo README links forward to this one.

---

## Status

- [x] Project plan written
- [x] Repo pushed to GitHub
- [x] GitHub Pages enabled
- [x] County data computed (crude + age-adj CHRI + AHRF)
- [x] Interactive map (5 modes + adj toggle)
- [x] README with key findings
- [ ] Layer 1: Maryland-specific CHRI notebook (tract-level PCA)
- [ ] Layer 2: Health zone comparison
- [ ] Layer 3: Baltimore City deep dive
- [ ] Layer 4: Missed communities + policy context (age-adj finding)
- [ ] Layer 5: USALEEP validation
