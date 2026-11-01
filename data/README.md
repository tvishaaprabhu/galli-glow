# Data

Exported from `index.html`. CSVs carry a UTF-8 BOM so `₹` and `µg/m³` survive Excel.

| File | Rows | Contents |
|---|---|---|
| `classrooms.csv` | 10 | The ten monitored classrooms with their baseline readings and HCEI rating |
| `readings-hourly.csv` | 100 | 07:00–16:00 per classroom, all five parameters, HCEI and rating |
| `readings-daily.csv` | 140 | Fourteen daily averages per classroom |
| `subscores.csv` | 50 | Each parameter's 0–100 sub-score with its weight and guideline |
| `retrofit-library.csv` | 34 | Costed interventions in rupees, with evidence sources |
| `baseline-vs-guidance.csv` | 2 | Measured monsoon range against published guidance |
| `hcei-model.json` | — | Weights, rating bands and the scoring breakpoints |

## Provenance

**Measured.** PM2.5 11–16 µg/m³ and CO₂ 440–500 ppm, June–August 2026, ten classrooms.
All rated Healthy.

**Standing in.** PM10, temperature and humidity are monsoon-typical values, pending the
per-parameter figures from the research paper. The hourly and daily series are a reference
week shaped to those ranges — reproducible, seeded, but not the logged series.

**Sourced.** Retrofit costs and citations come from the project's own solutions tables.
Guidance thresholds are WHO (PM2.5 15, PM10 45 µg/m³ over 24 hours) and ASHRAE 62.1 / BPS
(CO₂ alert at 1,000 ppm).

## The index

Five parameters scored 0–100 against guidance, combined on fixed weights:
**PM2.5 30% · CO₂ 30% · PM10 20% · temperature 10% · humidity 10%.**
80–100 Healthy, 50–79 Moderate, below 50 Poor.
