# Architecture and development

## How the pieces fit

```
data/raw/            downloads (local only, not in the repo)
   │   prep/fetch_*.py fetch them; pipeline/ cleans and computes (python -m pipeline, a few minutes)
   ▼
data/processed/      small parquet / GeoJSON / JSON files, committed
content/*.toml       strategy cards, texts, glossary, sources
   │
   ▼
app/                 Streamlit app: reads only data/processed/ and content/
```

Design rules:

- **The app reads only `data/processed/` and `content/`**, never raw files.
- **Heavy work happens in the pipeline.** Scores, indicators and the regional summary are computed there, which keeps the app thin and fast. The one exception is the planner, which runs live because the user changes its settings. It uses `pipeline/pressure.py`, the same numpy code the pipeline uses.
- **One output per pipeline step**, each printing a short check (rows, range, missing values).
- **Content lives in TOML**, not in code, so card texts, thresholds and sources can be edited without touching Python.
- **No hard-coded coordinates.** The study area and demo fields come from `config/study_area.json`.

## Stack

Python 3.11+. App: Streamlit, pandas, Altair (Vega-Lite charts), pydeck (deck.gl maps), Babel (numbers and dates per language). Pipeline: pandas, numpy, rasterio, shapely.

## Repository layout

| folder | what |
|---|---|
| `app/` | `app.py` (theme, navigation), `views/` (one file per page), `data.py` (loaders, planner, ranking), `plain.py` (numbers into plain words), `i18n.py` (language, numbers, dates), `locales/` (UI text per language), `assets/` (styles, screenshots) |
| `pipeline/` | `geo.py` (soil, slope, crop maps, map layers), `phenology.py` (crop calendar), `climate.py` (weather, indicators, scenarios, soil moisture, NDVI), `strategies.py` (rotation model and scores), `landscape.py` (crop sequence of every parcel, nurseries), `pressure.py` (the pressure maths, shared with the app), `hls.py` (this season from HLS, bare-soil months, NDVI / GNDVI / NDRE), `croptype.py` (the crop model behind it), `planthopper_region.py` (the region-wide edge test and flight-distance fit), `planthopper_edge_effect.py` (the earlier demo-block version, preliminary) |
| `content/` | strategy cards and rule scores, crop calendars and model parameters, indicator texts, risk-card texts, glossary, sources; translations in `content/<lang>/` |
| `crop-circles-data-prep/crop-circles-data-prep/` | fetch scripts (`prep/`), study area (`config/`), docs (`docs/`: PRD, plan, workflow, data catalog), data |
| `submission/` | demo material, the log of AI-tool use, the evidence report (`planthopper_region_report.pdf`, `python submission/planthopper_region_report.py`) |

## Run locally

From the repo root:

```
pip install -r crop-circles-data-prep/crop-circles-data-prep/prep/requirements.txt -r pipeline/requirements.txt -r requirements.txt
streamlit run app/app.py       # the app
python app/smoke_test.py       # every page renders for F1–F3, in English and German
python app/check_i18n.py       # every text key exists; translations keep the placeholders
python -m pipeline             # rebuild data/processed/ (needs the raw downloads)
```

## Languages

UI text lives in `app/locales/<tag>.toml`: BCP 47 tags, dotted keys, `{named}` placeholders, and plural forms as `.one` / `.other`. Content text lives in `content/*.toml` (English), with overlays in `content/<tag>/` that replace only the fields they name. Numbers, percentages, months and chart axes follow the active language.

To add a language, for example French:

1. Copy `app/locales/en.toml` to `app/locales/fr.toml` and translate the values. Keep the keys and the `{placeholders}`.
2. Optionally translate the text fields of `content/*.toml` into `content/fr/`. Anything missing falls back to English.
3. Run `check_i18n.py` and `smoke_test.py`, then add screenshots in `app/assets/screens/fr/`.

The language picker and the smoke test find the new file on their own.

## Contributing

- `main` always runs. Work on short branches (`feat/…`, `data/…`, `fix/…`), keep PRs small, and get one reviewer.
- Never hard-code UI text; add every key to all locale files.
- No secrets in the repo. `.netrc` and API keys stay in your home folder.
- If an AI tool helped with a step, add a line to `submission/si_log.md`. The Space Apps submission asks how such tools were used.
- The tags `pre-event-data`, `pre-event-app` and `pre-event` mark the state of the project before the hackathon weekend.
