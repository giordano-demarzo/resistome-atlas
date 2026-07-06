# The Resistome Atlas

An interactive, zero-dependency web app that lets anyone explore antimicrobial
resistance (AMR) through the lens of **Economic Complexity**: search a pathogen,
watch its resistance ignite across an antibiotic **co-resistance network** year by
year, read its resistance timeline, and see a forward-looking forecast of the drugs
it is most likely to defeat next.

**Live site:** https://giordano-demarzo.github.io/resistome-atlas/

Built for the **Vivli AMR Surveillance Open Data Challenge** by
Alfredo De Bellis · Giordano De Marzo · Chiara Mastrogiuseppe.

## What you can do

- **Explore the network** — 43 antibiotics linked by how often they fail together
  across bacterial species, coloured by WHO AWaRe tier. Click any drug for its
  detail card (most-resistant species, species most at risk next, complexity, AUC).
- **Pick a pathogen** (394 species) — watch resistance light up across the network
  over 2004–2024, see its ESKAPE/WHO-priority status and resistance-fitness
  percentile, and open its full resistance timeline.
- **Forecast the next move** — for each drug a pathogen can still be treated with,
  a calibrated probability of it acquiring resistance next. Click a prediction to
  locate that drug on the network.

## How it works

The atlas is a static front-end over precomputed JSON in [`data/`](data). Every
number matches the analysis pipeline from the accompanying manuscript: RCA
binarization, spectral co-clustering / block-nestedness, Fitness–Complexity, and a
leakage-free rolling-origin prediction back-test. See
[`build_dashboard_data.py`](build_dashboard_data.py) for how the JSON is generated
from the surveillance table.

## Run locally

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

(The page loads JSON with `fetch()`, so it must be served over HTTP, not opened
from disk.)

## Data & disclaimer

Built from aggregated **Pfizer ATLAS** surveillance data distributed via the
**Vivli** platform; reference labels from the **WHO AWaRe 2023** classification and
the **ESKAPEE** priority list. The raw isolate-level data is not redistributed
here. Forecasts are statistical signals from historical co-resistance patterns and
are **not clinical guidance**.
