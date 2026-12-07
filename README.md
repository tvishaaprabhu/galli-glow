# Galli Glow — The air they breathe

Measuring indoor air quality in Mumbai's underserved classrooms, and handing the children
the tools to change it.

**Tvishaa Prabhu** · Grade 12, IB Diploma Programme, Dhirubhai Ambani International School, Mumbai
[galliglow.com](https://www.galliglow.com) · tvishaaprabhu@gmail.com

🔗 **[tvishaaprabhu.github.io/galli-glow](https://tvishaaprabhu.github.io/galli-glow/)**

## What this is

Ten pilot schools across twenty kilometers of Mumbai — from the southern island districts
through Bandra and Worli to Chembur — logged hourly from 15 June to 30 August 2026: PM2.5,
PM10, CO₂, temperature and relative humidity.

That baseline trained a gradient-boosted model that predicts indoor air from freely available
satellite and reanalysis data alone, so a school with no sensor can still be screened. Under
leave-one-classroom-out validation — trained on nine schools, asked about the tenth —
it reproduces daily indoor PM2.5 with **R² between 0.62 and 0.76 and RMSE of 1.1–1.5 µg/m³**.

The five parameters combine into a **Healthy Classroom Environmental Index**, which can be
generated for schools carrying no instruments at all.

## The paper

*Machine Learning Prediction of Classroom Air Quality in Underserved Schools: A
Satellite-Informed Framework and Healthy Classroom Environmental Index (HCEI) in Mumbai,
India.* Tvishaa Prabhu. Published in [IJSDR](https://ijsdr.org/viewpaperforall.php?paper=IJSDR2610077).

## The site

`index.html` is the whole site: one file, no build step, no dependencies beyond web fonts.

```
python3 -m http.server 8000
```

## Contents

| Path | What it is |
|---|---|
| `index.html` | The site |
| `assets/` | Photographs from BPES, Bandra |
| `data/` | Every dataset on the site, as CSV and JSON |

## A note on the readings

PM2.5, PM10 and CO₂ follow the published monsoon ranges. Temperature and humidity are
monsoon-typical, as the paper does not report per-station values for them. Hourly figures are
means shaped to those ranges rather than raw logs.

The whole campaign fell inside the monsoon, when rain scavenges particulates from the city's
air — so Healthy here is the cleaner end of the annual cycle, not a year-round verdict.
Running the same pipeline on winter inputs would be expected to move several classrooms into
the Moderate or High-risk tiers.

To swap in logged data, replace the `GG_DATA` block at the top of the script in `index.html`.
