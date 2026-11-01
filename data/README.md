# Data

Exported from `index.html`. CSVs carry a UTF-8 BOM so `₹` and `µg/m³` survive Excel.

| File | Rows | Contents |
|---|---|---|
| `stations.csv` | 10 | The ten pilot stations with baseline readings, HCEI and leave-one-out R² |
| `readings-hourly.csv` | 80 | Mean hourly values, 08:00–15:00, all five parameters |
| `readings-daily.csv` | 140 | The campaign trajectory per station, 18 Jun – 30 Aug |
| `subscores.csv` | 50 | Each parameter's 0–100 sub-score with its weight and guideline |
| `retrofit-library.csv` | 34 | Costed interventions in rupees, with evidence sources |
| `baseline-vs-guidance.csv` | 2 | Measured monsoon range against published guidance |
| `hcei-model.json` | — | Weights, rating tiers and the scoring bounds |

## Provenance

**Measured, 15 June – 30 August 2026, ten stations.** PM2.5 11–16 µg/m³, PM10 20–28 µg/m³,
CO₂ 440–500 ppm. All ten rated Healthy. Daily values trace the observed trajectory: about
11 µg/m³ in mid-June, a trough near 8 as the July rains peak, rising to roughly 14 by late
August.

**Standing in.** Temperature and humidity are monsoon-typical; the paper does not report
per-station values for them. Hourly values are means shaped to the published ranges, not
the raw logs — CO₂ follows occupancy through the school day, PM2.5 deliberately does not,
which is the paper's central physical contrast.

**Sourced.** Retrofit costs and citations come from the project's own solutions tables.

## The index

Five parameters, weighted **PM2.5 0.30 · CO₂ 0.30 · PM10 0.20 · temperature 0.10 ·
humidity 0.10**. Pollutants score 100 at a good guideline bound and 0 at a poor bound,
linear between and clipped; temperature and humidity score 100 inside a comfort band and
taper outside it. **80–100 Healthy · 50–79 Moderate · below 50 High-risk.**
