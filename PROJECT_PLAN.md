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

## Repo Structure

```
md-chronic-health-risk/
├── README.md                    ← key findings + map link
├── PROJECT_PLAN.md              ← this file
├── 01_maryland_chri.ipynb       ← analysis notebook
├── map/
│   └── index.html               ← interactive map (Maryland only)
├── map/data/
│   ├── md_tract_data.json       ← tract-level CHRI + SDOH (1,458 tracts)
│   └── md_county_data.json      ← county-level aggregation (24 counties)
└── data/README.md               ← data source instructions
```

---

## Analysis Layers (Notebook)

### Layer 1 — Maryland-specific CHRI
- Recompute PCA on Maryland's 1,458 tracts only
- Compare PC1 loadings to national: does Maryland have a different dominant disease axis?
- Scale 0–100 within Maryland (shows within-state variation clearly)
- Parallel view: also show national-scale CHRI scores for context

### Layer 2 — Three Maryland Health Zones
- **Zone A — Baltimore Metro:** Baltimore City + County, Anne Arundel, Howard, Prince George's, Montgomery
- **Zone B — Mid-Maryland:** Frederick, Carroll, Harford, Washington, Charles, Cecil, Calvert, St. Mary's
- **Zone C — Eastern Shore + Western MD:** all remaining counties
- Compare CHRI distribution and missed-community rate across zones

### Layer 3 — Baltimore City Deep Dive
- Tract-level CHRI within Baltimore City (198 tracts)
- Which Baltimore neighborhoods are high CHRI + high SDOH (double burden)?
- Which are high CHRI + low SDOH (missed within the city itself)?
- Connects directly to UMBC and Hopkins research on place-based health disparities

### Layer 4 — Missed Communities + Policy Context
- Maryland's 2 missed counties: Worcester + Talbot (Eastern Shore)
- 17 divergent tracts in those counties
- Which Maryland hospitals are designated to serve them (HSCRC service areas)?
- Which FQHCs operate in those counties?
- What does Maryland's state health improvement plan say about Eastern Shore?

### Layer 5 — Validation
- Correlate Maryland CHRI with USALEEP life expectancy (r within Maryland vs national r = −0.471)
- Does the missed-community signal hold up against independent life expectancy data?

---

## Interactive Map (4 Modes)

| Mode | What it shows |
|---|---|
| 🟢 Tract dots | 1,458 Maryland tracts, green/yellow/red by CHRI tier, zoomed to Maryland |
| 🟠 County choropleth | 24 counties by CHRI tier, SDOH overlay option |
| ⬛ Bivariate | CHRI × SDOH 3×3 color grid, county level |
| 🔴 Missed communities | Dims all counties; highlights Worcester + Talbot in red; labels Baltimore City as "high SDOH anchor" |

Map centered tight on Maryland. Baltimore City labeled. Eastern Shore labeled.

---

## Key Findings to Lead With (README)

1. **Eastern Shore missed:** Worcester (CHRI=50.2) + Talbot (CHRI=47.8) rank top-tercile nationally but bottom-tercile on SDOH — the classic missed-community pattern
2. **Baltimore City double burden:** High CHRI + high SDOH — correctly flagged by both indices; not missed
3. **Healthiest counties:** Howard + Montgomery — low CHRI, low SDOH
4. **Highest raw burden:** Dorchester County (CHRI=52.0 nationally) — higher than even Baltimore City
5. **Policy implication:** Maryland Eastern Shore health programs are underfunded relative to disease burden; Baltimore absorbs most state health attention due to high SDOH visibility

---

## What This Repo Does NOT Include

- XGBoost prediction models → national repo
- SHAP analysis → national repo
- BRFSS circularity proof → national repo
- PCA scree/loadings deep dive → national repo

This repo uses the national methodology but focuses entirely on Maryland findings and policy context.

---

## Link to National Project

Same methodology: CDC PLACES 2024 · 10 disease columns · 6 SDOH measures · PCA CHRI · SDOH proxy.  
National CHRI scores included for comparison so Maryland ranks are visible in national context.  
README links back to parent repo; parent repo README links forward to this one.

---

## Status

- [x] Project plan written
- [ ] Repo pushed to GitHub
- [ ] GitHub Pages enabled
- [ ] Layer 1: Maryland-specific CHRI notebook
- [ ] Layer 2: Health zone comparison
- [ ] Layer 3: Baltimore City deep dive
- [ ] Layer 4: Missed communities + policy context
- [ ] Layer 5: USALEEP validation
- [ ] Interactive map (all 4 modes)
- [ ] README with key findings
