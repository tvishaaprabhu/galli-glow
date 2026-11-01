# Galli Glow — every word on the site

Extracted from `index.html`, in page order. ~2,840 words of written copy.
Labels in *italics* describe what each piece is, so you can find it on the page.

---

## Masthead & navigation

**Wordmark:** Galli Glow · प्राण पेट्रोल

**Skip link (screen readers):** Skip to content

**Nav:** Problem · Origin · HCEI · Dashboard · Cheap fixes · Sites · Tech · Founder

**Button:** Live dashboard

---

## 1 — Hero

*Eyebrow:* Mumbai · 19.05°N 72.83°E — Established 2025 — Sensors logging

> # The air they *breathe*

*Standfirst:*
Galli Glow measures what children in Mumbai's underserved classrooms are actually
breathing — **PM2.5, CO₂, heat and humidity, every five minutes** — then hands them
low-cost ways to change it.

*Buttons:* Open the dashboard · Start with the problem

*Stat strip:*
- **4** — Parameters logged
- **5 min** — Sampling interval
- **3** — Community partner sites
- **200** — Students in the BPES pilot

*Photo captions:*
- Bombay Presidency Education Society, Bandra
- The spoken-English session where it began
- Children shaping the work themselves

*Sensor panel:* Sensor node — BPES Classroom 1 · CO₂ SCD30 · NDIR · PM2.5 PMS5003 ·
Temp · RH DHT22 · Logging every 5 min · Link ESP-NOW mesh

*Live line:* HCEI · worst room → [score] → [status]

---

## 2 — The problem

*Section label:* 01 — The problem

### India has no air-quality standard for a classroom

Boston Public Schools spent seven million dollars and hired Harvard to prove that bad air
hurts children's learning. Mumbai's underserved schools start from a worse baseline, with
none of that budget — and with a regulatory blank where a classroom CO₂ limit should be.

*Pull figure:* **179/180** — India's rank in the Environmental Performance Index, 2022.
Indoor air pollution is among the ten leading causes of illness in developing countries.
*(EPI 2022 · Yale / Columbia)*

### The four parameters

**PM2.5** *(micrograms per m³)*
Particles small enough to cross from lung into blood. Here they come from traffic,
construction and **chalk dust — which alone can raise a poorly ventilated classroom by 400%**.

**CO₂** *(parts per million)*
Not poisonous at these levels — it is a **direct measure of how stale the air is**. Past
1,000 ppm, measurable falls in concentration and decision-making show up in the research.

**Heat** *(degrees celsius)*
In a room with no cooling, indoor temperature just tracks outdoor temperature. **The roof
is the biggest lever** — a metal sheet radiates heat straight down onto the children beneath it.

**Humidity** *(percent relative)*
Mirrors the outdoor air, modulated only by airflow. Through the monsoon Mumbai sits near
saturation, and **above 80% you get mould, damp and discomfort**.

*Chart label:* The environmental equity gap — measured, not asserted
*Legend:* WHO / ASHRAE guideline · India standard (NAAQS / ISHRAE) · Mumbai classroom, expected range

### Three cards

**The benchmark — 1.58% per µg/m³**
Harvard's finding across 1,772 Massachusetts schools: every extra microgram of PM2.5 raised
absenteeism by 1.58%. Praan Patrol tests whether Mumbai's slope is steeper — the high
ambient baseline says it should be.

**The vacuum — No Indian classroom CO₂ limit**
Boston has alerted at 1,000 ppm for years. India has no classroom-specific CO₂ standard at
all. Mumbai classrooms are expected to sit between 1,200 and 2,500 ppm — with nothing on
paper saying that is too high.

**The gap in the literature — No study, no data, no paper**
Harvard studied Boston. SchoolAIR studied Portugal. Delhi has vendor case studies with no
published outcomes. No peer-reviewed indoor-air-to-outcome study exists for Indian urban
institutional settings.

---

## 3 — How it started

*Section label:* 02 — How it started

### She went in to teach English

Five moves, each one caused by the failure of the last. This is the shape of the project —
not a plan that was drawn up in advance.

**01 · The room**
Tvishaa introduced a spoken-English app she had built at BPES, an underserved
Marathi-medium school in Bandra. Spending time there, she stopped noticing the lesson and
started noticing the room: hot, stuffy, dusty. Having had asthma early on, she knew what
that meant.
> *"I wasn't looking for an air-quality problem."*

**02 · Measure**
She raised funds and installed sensors at BPES — PM2.5, CO₂, temperature and humidity,
logged every five minutes. The classrooms stopped being a feeling and became a time series.
> *Covering the whole school this way was never going to be affordable.*

**03 · One number**
Four separate readings still don't answer the only question a teacher actually asks: is our
classroom OK today? So she built the HCEI — one 0–100 score, computed twice, against
international and Indian standards.
> *The distance between those two scores is the equity gap.*

**04 · Predict**
Permanent sensors in every classroom don't scale to schools with no budget. So the sensor
data trains a model that predicts classroom conditions from satellite built-up indices,
public monitoring stations, road distance and building footprint — no hardware required.
> *Validated by holding out an entire unseen school.*

**05 · Act**
Predicting a problem doesn't solve it. CO₂, PM2.5, heat and humidity become characters the
children name and design themselves; the game's choices become Clean Air Missions they run
in their own classroom, and the HCEI tells them whether it worked.
> *"The classroom becomes the final level of the game."*

---

## 4 — The instrument

*Section label:* 03 — The instrument

### HCEI — one number, computed twice

A daily 0–100 score per classroom, built from four continuously logged parameters. It runs
against two benchmark sets at once. The distance between them is the Environmental Equity
Gap — the metric this study exists to produce.

*Formula panel:*
- **PM2.5 — 35%** · Green < 15 · Amber 15–60 · Red > 60 µg/m³ — WHO 24 hr / India NAAQS
- **CO₂ — 35%** · Green < 800 · Amber 800–1,500 · Red > 1,500 ppm — ASHRAE 62.1 / BPS 1,000 ppm alert
- **Temp — 15%** · Green 23–30 · Amber 30–35 · Red > 35 °C — ISHRAE tropical comfort
- **Humidity — 15%** · Green 40–70 · Amber 70–80 · Red > 80 %RH — ASHRAE 55 / ISHRAE

**Weights are provisional.** Final weights come from a sensitivity analysis on the baseline
dataset — whichever parameter shows the strongest variance and correlation with attendance
in Mumbai gets the highest weight. Boston used CO₂ as its primary indicator; this study
tests whether PM2.5 is the stronger predictor in a high-ambient-pollution city. That test
is itself a contribution.

*Calculator:* Try it — move a classroom around
*Slider scales:*
- PM2.5 — 0 · WHO 15 · NAAQS 60 · 200 *(opens at 92 µg/m³)*
- CO₂ — 400 · BPS 1,000 · 1,500 · 3,000 *(opens at 1,420 ppm)*
- Temperature — 18 · 23–30 comfort · 42 *(opens at 33.0 °C)*
- Humidity — 10 · 40–70 comfort · 100 *(opens at 72 %RH)*
*Readout:* HCEI · International · HCEI · India
*Gap line:* Environmental Equity Gap — points of classroom quality that Indian standards
permit and WHO does not.

---

## 5 — The dashboard

*Section label:* 04 — The dashboard

### A classroom, read out loud

During Step 1 this is a monitoring tool. During Step 2 it becomes part of the intervention
itself — the children see the traffic light, the administrator sees what to fix and what it
costs. Same instrument, two audiences.

*Data notice:* **Reference week** — Readings shown are a modelled post-monsoon school week,
built from the documented Mumbai ranges so every panel can be read end to end. Live sensor
output drops into the same structure.

### How to read it

**01 — The dial · One number, 0 to 100**
100 is a room you would happily put your own child in. Below 40 the room needs action today.
The dial reads on India's standards; the international score sits underneath it.

**02 — The tiles · Which of the four is failing**
Each tile carries today's reading, the thresholds it is judged against, and the shape of the
school day. One bad parameter is enough to pull the whole score down.

**03 — The gap · How far behind Boston**
The same room measured against Boston Public Schools, India's legal limit and the WHO
guideline. The distance between those bars is the inequality this project exists to quantify.

**04 — The engine · What to fix, and for how much**
It names the driving parameter, works out whether the pollution came in from outside or was
made in the room, and returns three costed fixes — cheapest first, always.

*Panel labels:* Monitored rooms · Deployment map · 14-day HCEI trend · Equity gap — this
room against the benchmarks · Show the numbers · Hourly readings

*Map key:* HCEI 80–100 healthy · 40–79 watch · 0–39 act today
*Map footnote:* Equirectangular · markers placed at neighbourhood level
*Trend legend:* HCEI · India — HCEI · International — Score 50 — action threshold

*Table columns:* Time · PM2.5 µg/m³ · CO₂ ppm · Temp °C · RH % · HCEI

*Engine label:* Decision engine · Level 1

*Engine footnote:*
The engine identifies the parameter with the largest negative deviation from its green
threshold, checks whether an indoor PM2.5 spike tracks the outdoor reading (infiltration) or
not (an indoor source), filters the retrofit library against this room's physical audit, then
ranks what is left by cost, then by installation difficulty, then by strength of published
evidence. Level 2 replaces the rules with a random-forest classifier that predicts tomorrow's
drop instead of reporting today's.

---

## 6 — Cheap fixes

*Section label:* 05 — What actually works

### Cheap ways to fix a classroom

BPES cannot afford HVAC or commercial filtration. Everything in this library is costed in
rupees, sourced to published evidence, and ordered so that the free ones come first. Filter
it the way a headmaster would: by what's broken, and by what's in the drawer.

*Controls:* Problem parameter · Budget ceiling (₹0 only → ₹25,000 → Any) · Order by
(Cheapest / Biggest effect / Easiest) · Show every measure

*Empty state:* **Nothing in that budget** — Raise the ceiling, or switch the parameter —
every category has at least one ₹0 measure.

> The 34 measures themselves are in `data/retrofit-library.csv`.

---

## 7 — Where

*Section label:* 06 — Where

### Three sites, three tiers of vulnerability

No study anywhere compares indoor air quality across a school, a children's home and
paediatric medical housing at the same time, on one protocol. Running the same instrument
across all three is the design's original contribution.

**Educational tier — Bombay Presidency Education Society**
Marathi-medium secondary school founded in 1954, serving students from underserved
communities in Bandra. Two classrooms sit in different intervention arms — same building,
same outdoor air, same teachers, so only the intervention differs.
*Where:* Bazar Road, Bandra West · *Rooms:* 2 monitored · *Arms:* A — retrofits · B —
child-led · *Consent:* Letter of support on file

**Residential care — Vatsalya Foundation**
Works with children in vulnerable communities, providing nourishment, holistic education and
access to basic rights. Exposure here is residential and continuous — 24 hours, with no
school-and-home split to confound the readings.
*Where:* Anand Niketan, Mahalaxmi · *Rooms:* Common + sleeping area · *Arm:* C — combined ·
*Consent:* Letter of support on file

**Medically immunocompromised — Paediatric cancer family housing**
Shared living space for families of children in cancer treatment. No indoor air quality data
has ever been published for this population anywhere in a low- or middle-income country. The
most vulnerable group, and the one most absent from the literature.
*Where:* Chembur · *Rooms:* Shared living areas · *Arm:* B — child-led only · *Named:* On
completion of the study

*Band photo caption:* BPES, Bandra — the room the whole project is about. Stacked storage
against the vents, single-sided windows, no mechanical ventilation.

---

## 8 — Who builds it

*Section label:* 07 — Who builds it

### Tech partners & the stack

The hardware is research-grade and the pipeline is reproducible on purpose — a project that
claims to scale to a hundred unmonitored classrooms has to be auditable by someone who
wasn't there.

**Technical mentor — Dr. Vivek Agarwal**
Galli Glow's AI model for computing and predicting the Healthy Classroom Environment Index
is being developed under his guidance. The system is in an advanced stage and ready for
field testing.

**The instrument — Two nodes, not one**
An indoor master and an outdoor slave on the same window, linked over an ESP-NOW radio mesh
and logging in step every five minutes. Measuring both sides of the wall is what turns a
reading into evidence about the building itself.

**The model — Trained here, tested elsewhere**
Satellite built-up and bare-soil indices, ambient station telemetry, building footprint and
road distance feed an XGBoost regressor. It is scored by leave-one-school-out validation —
trained on three sites, judged on a fourth it has never seen.

*Built on:* ESP32 × 2 · dual-node — ESP-NOW indoor↔outdoor mesh — Sensirion SCD30 NDIR CO₂ —
Plantower PMS5003 PM2.5 — DHT22 temp / RH — SPI MicroSD 5-min logging — Google Earth Engine
Sentinel-2 / 5P — NDBI · BSI 500 m built-up index — CPCB ambient telemetry — OSM Overpass
footprint · road distance — pandas · NumPy · SciPy — XGBoost regressor — scikit-learn
leave-one-school-out CV — Streamlit admin + child views

**Why an NDIR sensor**
An MQ-135 is a heated semiconductor gas sensor, not a selective CO₂ instrument — it drifts
with temperature, humidity and age, and a judge can dismantle the entire CO₂ component on
that alone. The build uses a true NDIR module instead. Getting this wrong quietly is worse
than not measuring CO₂ at all.

**Why an outdoor node**
A CPCB station kilometres away cannot see the roadside plume, the construction dust or the
schoolyard resuspension at this specific window. Without a second sensor immediately outside
the classroom, indoor PM2.5 cannot be split into what came in and what was made inside — and
that split is the project's central scientific claim.

---

## 9 — Founder

*Section label:* 08 — Founder

### Tvishaa Prabhu

Tvishaa founded Galli Glow in 2025 to close the infrastructure gap in Mumbai's underserved
schools — first with solar installations and renewable-energy workshops, then with the thing
nobody was measuring at all. She is a student at Dhirubhai Ambani International School, on
the robotics team, and has had asthma since she was young. That last fact is why she noticed
the classroom.

The work is deliberately unglamorous. Consent letters before sensors. A real NDIR CO₂ module
instead of a cheap one that would have passed unnoticed. Leave-one-school-out validation
because a model trained on three buildings cannot honestly claim to predict a hundred. She
would rather publish a smaller finding that survives scrutiny than a larger one that doesn't.

Outside the lab she is a trained aerialist with Fly High and a theatre practitioner who has
performed at the NCPA — which is less of a detour than it sounds. The whole Step 2
intervention rests on whether four invisible gases can be made into characters a six-year-old
will argue with.

*Credentials:*
- **School:** Dhirubhai Ambani International School, Mumbai
- **Founded:** Galli Glow, 2025 — solar, then indoor air quality
- **Study:** Praan Patrol / श्वास वॉरियर्स — sensor-based HCEI measurement across three sites
- **Target:** IRIS National Fair 2026–27, Environmental Engineering
- **Also:** Robotics team · aerialist, Fly High · theatre, NCPA

*Photo caption:* Tvishaa Prabhu at BPES, Bandra

*Letters of support (quoted from the originals):*

> "What stood out from the beginning was her effort to understand what would genuinely be
> useful and accessible to the children, rather than developing technology in isolation. The
> children will participate in testing and shaping the game rather than simply being
> recipients of the project."
> — Bombay Presidency Education Society

> "We have seen her grow from participating in activities with our children to independently
> using her skills to address challenges affecting underserved communities. Her experiences
> here have shaped her understanding that meaningful solutions need to be developed with the
> communities they are intended to serve."
> — Vatsalya Foundation

---

## 10 — The method

*Section label:* 09 — The method

### One study, two steps, ten phases

Step 1 asks whether bad air keeps Mumbai's children out of school. Step 2 asks whether
anything can be done about it cheaply enough to matter. Same classrooms, same sensors, same
dataset — the answer to the first becomes the baseline for the second.

| # | Phase | Detail | Weeks | Tag |
|---|---|---|---|---|
| 0 | Foundation, consent & literature | Written consent from all three sites · academic mentor · 17-source literature review | 1–2 | Setup |
| 1 | Sensor setup & calibration | Dual nodes deployed · 48-hour side-by-side calibration · placement photographed | 3–4 | Setup |
| 2 | Baseline data collection | 6–8 weeks continuous · attendance and weekly symptom streams running alongside | 5–12 | Step 1 |
| 3 | HCEI formula & baseline analysis | Equity gap metric · absenteeism slope against the Harvard 1.58% benchmark | 13–14 | Step 1 |
| 4 | AI decision engine | Rule-based diagnosis · costed retrofit library · random-forest next-day classifier | 13–14 | Step 2 |
| 5 | Dashboard build | Five panels · printable weekly report card for schools without a screen | 13–14 | Step 2 |
| 6 | Intervention deployment | Retrofits installed · animations screened · pledge cards · dashboard live in the room | 15–16 | Step 2 |
| 7 | Post-intervention collection | 4 weeks of sensor data · implementation log · weekly behaviour compliance log | 17–20 | Step 2 |
| 8 | Post-intervention analysis | Pre versus post HCEI · arm against arm · did anything close the gap? | 21–22 | Step 2 |
| 9 | Write-up, review & submission | Research paper · IRIS package · Zenodo DOI before the Columbia deadline | 23–25 | Publish |

**Step 1 — the foundation · Does bad air keep children at home?**
Correlate each day's HCEI against attendance, test whether a bad Tuesday shows up in
Wednesday and Thursday's registers, and compare the slope to Harvard's 1.58% per microgram.
Because the vulnerability tier differs across the three sites, it also tests whether the
frailest children pay the steepest price. A complete, publishable finding in its own right.

**Step 2 — the point of it · Can anything close the gap?**
Three arms: engineer the room, train the children, or both. Two of them run in neighbouring
classrooms of the same school — same building, same outdoor air, same teachers — so nothing
but the intervention differs. The question underneath is the one a headmaster actually has to
answer: which rupee buys more clean air?

---

## 11 — Footer

**Galli Glow** · प्राण पेट्रोल · श्वास वॉरियर्स

Healthier classrooms. Empowered children. Measuring indoor air quality in Mumbai's
underserved schools, and handing the children the tools to change it.

*The site:* The problem · How it started · The HCEI · Dashboard · Cheap fixes · The method
*Contact:* galliglow.com ↗ · Mumbai, India
*Partners:* Bombay Presidency Education Society · Vatsalya Foundation · Paediatric cancer
family housing

*Baseline:* Tvishaa Prabhu · Mumbai, India · 2025–26 — Measure · Understand · Predict · Act

---

## Appendix — sentences the engine writes itself

These are written by the dashboard at run time from the room's own readings and audit, so
they change per room. The bracketed parts are filled in live.

**PM2.5, pollution made inside the room**
"Indoor PM2.5 is running at [X]% of the outdoor reading — above ambient, so something in
this room is generating it. Housekeeping and chalk come before any filtration spend."

**PM2.5, outdoor air getting in**
"Indoor PM2.5 sits at [X]% of outdoor. That is outdoor air walking in, not dust made here —
[window arrangement], [road distance]. Fix the envelope and the timing first."

**PM2.5, envelope already working**
"Indoor PM2.5 is at [X]% of outdoor — the envelope is already attenuating. Gains now come
from housekeeping rather than sealing."

**CO₂**
"CO₂ is the binding constraint at [X] ppm with [N] occupants and [no mechanical extraction /
N exhaust fan]. This is bodies per cubic metre against air change rate; everything else is
downstream."

**Temperature**
"Temperature is the driver at [X] °C — [floor], [roof], [windows]. In an unconditioned room
the roof and the shading are the only real levers."

**Humidity**
"Humidity is the driver at [X] %RH. With no dehumidification, indoor RH mirrors outdoor RH
modulated only by ventilation rate — and here the vents are [obstructed by storage / the only
exchange path]."
