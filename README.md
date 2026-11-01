# Galli Glow — The air they breathe

Measuring indoor air quality in Mumbai's underserved classrooms, and handing the children
the tools to change it.

**Tvishaa Prabhu** · Mumbai, India · [galliglow.com](https://www.galliglow.com)

## What this is

Ten classrooms across five Mumbai schools and care settings were logged through the 2026
monsoon — PM2.5, PM10, CO₂, temperature and humidity — covering 230 students aged 6 to 16.
That baseline then trained a model that predicts classroom air from satellite and reanalysis
data alone, so a school with no sensor can still know what its rooms are doing.

The model is validated leave-one-classroom-out — trained on nine rooms, asked about a tenth
it has never seen — and again on weeks it was never trained on. **R² 0.62–0.76, mean
absolute error 1.1–1.5 µg/m³.**

## The site

`index.html` is the whole site: one file, no build step, no dependencies beyond web fonts.
Open it directly or serve the folder.

```
python3 -m http.server 8000
```

## Contents

| Path | What it is |
|---|---|
| `index.html` | The site |
| `assets/` | Photographs from BPES, Bandra |
| `data/` | Every dataset on the site, as CSV and JSON |
| `website-copy.md` | All the written copy, in page order |
| `galli-glow-the-air-they-breathe.pdf` | The site's content as a 9-page document |
| `galli-glow-the-air-they-breathe.docx` | The same, editable |

## A note on the readings

PM2.5 and CO₂ follow the measured monsoon baseline: 11–16 µg/m³ and 440–500 ppm across the
ten classrooms, all rating Healthy on the HCEI. PM10, temperature and humidity in the
dashboard are monsoon-typical values standing in until the per-parameter figures from the
research paper are added.

To swap in logged data, replace the `GG_DATA` block at the top of the script in
`index.html`. Every panel reads from it — gauge, tiles, trend, comparison, recommendations
and table.
