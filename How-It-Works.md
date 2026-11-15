# How it works

The plain words on the platform rest on transparent rules and a simple model. There is no trained model and no AI at runtime. This page covers the method; the *How we know* page in the app has the same in short form.

## 1. The planthopper planner (*Our region*)

**Nurseries.** A season *y* pairs two kinds of parcels. A *nursery* is a parcel with winter wheat in *y* that grew sugar beet in *y − 1*; this is where the young planthoppers spend the winter. The *targets* are the beet parcels of season *y*, which the adults reach in June.

**Parcels and crops.** The parcel outlines come from the FIONA field register (2022, the only parcel map covering the whole area). For the seasons 2023–2025 the crops are the farmers' own FIONA declarations (both the season and the year before are declared); for 2017–2022 each parcel gets its crop from the Thünen 10 m satellite crop maps. The Thünen map is kept as a check for 2023–2025: in 2024 it found 2,378 ha of nurseries where farmers declared 3,889 ha.

**Pressure.** The pressure on a beet parcel *b* adds up all nurseries *n* around it, with nearer ones counting more:

```
P(b) = Σ  area(n) · exp( −distance(n, b) / r )
       n
```

*r* is the mean flight distance of the adults. It is not in our sources, so we measured it (§1b): the late-summer decline of beet next to nurseries fits r = 250–350 m best. The default is 0.5 km; 0.25 / 0.5 / 1 km can be set, and results are shown for each value.

**Which fields switch.** The sum is linear, so the pressure removed by switching one nursery is exactly its own *impact*: the pressure it alone puts on all beet parcels. Nurseries are ranked, and they switch in that order until the chosen share of the nursery area is reached. There are three ways to rank:

| mode | ranking |
|---|---|
| best fields, kind to soil and water (default) | impact per hectare ÷ (1 + side-effect cost) |
| best fields for the planthopper only | impact per hectare |
| random (baseline) | a seeded random order |

**Which crop replaces the wheat.** For each switched parcel, the platform picks grain maize (S1), soybean (S2) or field pea (S4), whichever has the lowest side-effect cost there. The cost weighs three things by the user's priorities:

- erosion: the rotation model's result for that crop, relative to today's rotation, scaled by the parcel's erodibility × slope
- water: relative water use, scaled by how little water the parcel's soil stores
- income: the rule score from the strategy cards

**Results.** Share of the planthopper pressure removed when the best-placed 20 % of the nursery area switches:

| season | crop source | nursery area | r = 0.25 km | r = 0.5 km | r = 1 km |
|---|---|---|---|---|---|
| 2018 | Thünen | 6,140 ha | 43 % | 36 % | 32 % |
| 2019 | Thünen | 6,432 ha | 42 % | 37 % | 35 % |
| 2020 | Thünen | 5,799 ha | 43 % | 36 % | 32 % |
| 2021 | Thünen | 5,473 ha | 44 % | 37 % | 32 % |
| 2022 | Thünen | 4,878 ha | 45 % | 38 % | 35 % |
| 2023 | declared | 4,903 ha | 45 % | 37 % | 33 % |
| 2024 | declared | 3,889 ha | 43 % | 37 % | 33 % |
| 2025 | declared | 4,257 ha | 44 % | 37 % | 32 % |

The same area picked at random removes about 20 %. The answer hardly depends on the flight distance.

**Second opinion.** The DLR CropTypes v2.1 maps (Sentinel-1 + Sentinel-2, made independently) confirm 90–96 % of the nursery area parcel by parcel; in 2025, where the maps are still preliminary, 83 %. The planner gives similar results on every source, so the plan does not depend on one map.

## 1b. The region test: is the nursery effect real, and how far does it reach?

The planner rests on a published rule (no winter wheat straight after beet) and on an unknown flight distance. Both were checked on the landscape itself, with a sample large enough to carry the answer.

**Sample.** Every declared sugar-beet parcel in the Kraichgau bbox for 2023–2025 (2,500–2,900 a season). Each parcel's role comes from the farmers' declarations and boundary-to-boundary distances: *next to a nursery* (< 50 m from wheat after beet), *control* (< 50 m from other winter wheat and ≥ 200 m from any nursery), or in between. After the cloud filter: **3,476 parcel-seasons** in 383 two-kilometre cells.

**Measurement.** HLS S30 v2.0 (Sentinel-2 only, for its red-edge band): NDVI, GNDVI and NDRE in two windows, June 1–25 (closing canopy) and August 15 – September 10 (peak SBR yellowing, before lifting). The granules are found with the CMR search and read straight from the LP DAAC cloud-optimised GeoTIFFs for the window that covers the parcels (`prep/fetch_hls_region.py`; 35 minutes for three seasons, only parcel statistics on disk). A parcel's value is the mean of its pure 30 m pixels; the outcome is late summer minus June.

**Test.** One observation per parcel and season. OLS: change ~ next-to-nursery + June value + season (+ K·S erosion factor + plant-available water from BK50 / NASADEM, + log distance to any field edge + parcel size as a robustness check), standard errors clustered by 2 km cell. Placebo: the June level itself.

| index | effect of a nursery next door on the June → late-summer change | with soil | p |
|---|---|---|---|
| NDVI | −0.035 | −0.034 | < 0.001 |
| GNDVI | −0.023 | −0.021 | < 0.001 |
| NDRE | −0.029 | −0.027 | < 0.001 |

The sign is the same in every index and in each season (NDRE 2023 −0.050, 2024 −0.056, 2025 −0.014). The June level is not worse next to a nursery (+0.01), so this is a decline, not a bad start.

**Flight distance.** Fitting the change as e^(−distance to the nearest nursery / r) over every beet parcel, with r profiled from 50 m to 3 km, the log-likelihood peaks at **350 m (band 250–500 m)**; with the generic edge effect and parcel size in the model, at 250 m (band 250–350 m). 50–100 m and 1 km or more fit clearly worse. By distance band, only beet within about 200 m of a nursery sits below the season mean. This is why the planner's default moved from 1 km to **0.5 km**.

**What it is not.** An exposure–symptom association at landscape scale, consistent with the rotation rule and the vector's biology – not a measured SBR infection or sugar loss. Drought and Cercospora yellow beet too, management is unobserved, and the control parcels are still within the adults' reach, which biases the difference towards zero. The earlier demo-block version of this analysis (74 parcels around F1–F3, `pipeline/planthopper_edge_effect.py`) pointed the same way but did not survive a parcel-level test; it is kept as preliminary.

Full report: `submission/planthopper_region_report.pdf` (`pipeline/planthopper_region.py` → `data/processed/planthopper_effect/region_summary.json`). The charts are on the app's *How we know* page.

## 2. Risk levels (*My field*)

Each of the four risk cards turns one or two numbers into a level (low / medium / high):

| card | based on |
|---|---|
| planthopper and rubbery beet | how much wheat-after-beet lies within 0.5 km, ranked against all beet fields in the region; how much of it is on the farmer's own block; the nurseries touching the block (< 50 m) and the region test's result; the level's range over flight distance (0.25–1 km) and crop source (declarations, Thünen, DLR) |
| soil washing away | slope and soil, and in how many of the last 10 years a downpour (> 20 L/m²) fell while beet rows were still open |
| dry summers | water stored in the soil, and in how many of the last 10 summers it hardly rained for two weeks or more |
| heat | days above 30 °C now against 1981–2010, and in how many of the last 10 years wheat had heat while flowering |

**Weather numbers.** Heat days, frost after emergence, dry spells, downpours and the water balance (rain minus evaporation) are counted per year from daily data. They are counted separately for NASA POWER, GPM IMERG and the nearest DWD station. Evaporation follows Hargreaves (FAO-56). The thresholds are screening values and still need checking against regional sources.

## 3. Rotation options and scores (*What to grow*)

| id | rotation | why it is on the list |
|---|---|---|
| S0 | sugar beet → winter wheat → winter barley (+ cover crop before beet) | today's rotation, the most common in the region |
| S1 | sugar beet → grain maize → winter wheat (+ cover crop) | removes wheat directly after beet (JKI / LIZ advice); maize is a known regional crop |
| S2 | sugar beet → soybean → winter wheat (+ cover crop) | breaks the pest cycle, adds nitrogen for the wheat; soy is growing in Baden-Württemberg |
| S3 | S0 with mulch seeding of beet and cover crops on every bare window | erosion focus on loess slopes; keeps the familiar sequence |
| S4 (optional) | sugar beet → field pea → winter wheat | listed by LIZ after beet; short season, early harvest |

How each criterion is scored:

- **Soil:** a daily rotation model gives each day a bareness value (like the C factor of the soil-loss equation ABAG). It weights that value with downpour days (≥ 20 L/m², May–August) and the field's erodibility × slope. The result is relative to S0 on the same field.
- **Water:** crop water use (crop coefficient × evaporation, FAO-56) in the months where rain falls short of evaporation on this field, relative to S0.
- **Planthopper, nitrogen, income:** rule scores from the literature, with the note and source on each card. Income uses no price or contract data and is always marked as very rough.
- **Crop calendar:** sowing, emergence, canopy closure and harvest are the medians of DWD crop observers within 40 km of Heilbronn (2001–2026). Soybean and field pea are not observed by DWD, so their dates are literature estimates.
- **Ranking** = Σ(priority × score) ÷ Σ(priority). Nothing the user chooses is stored.

## 4. Seen from space (*My field*)

**This season's crops (HLS, 30 m, 2019 onwards).** Every clear picture gives each parcel around a demo field a mean NDVI (how green it is).

- *Winter cereal:* median NDVI of at least 0.45 in February–March, or 0.55 in April.
- *Sugar beet:* not winter cereal; below 0.4 in May; at least 0.5 between 1 and 20 June (beet closes its rows in early June, maize and soy only in July); and at least 0.45 between mid-September and 20 October.

The rule was checked on the three demo fields:

| checked against | result |
|---|---|
| Thünen crop maps, 2020–2025 | winter cereal after beet right 40 of 41 times; beet found on 33 of 46 beet parcels; 33 of 44 beet calls right |
| farmers' FIONA declarations, 2022–2025 | winter cereal after beet right 22 of 23 times; winter cereal or not on all arable parcels 238 of 260; beet found on 19 of 28; 19 of 24 beet calls right |

**Bare soil and winter cover.** The share of the field with NDVI below 0.3 counts as bare, per month. A parcel growing a spring crop counts as covered over winter when its median NDVI in the November–December before is at least 0.5 (a cover crop); stubble and ploughed land stay below that.

**Summer green.** MODIS NDVI for June–August of every year since 2001, compared with the five summers with the lowest water balance (NASA POWER).

**Water stress.** ECOSTRESS evaporative stress (ESI) from clear daytime passes over the field, May–August, in years with at least five passes; plus the hottest surface reading.

**The soil right now.** The mean of the last 14 days (SMAP topsoil, POWER root zone) against the same 14 days in every earlier year.

## 5. Limits

- The planner has **not been validated against SBR / Stolbur incidence**, because there are no public counts. What has been checked (§1b) is the symptom: beet next to a nursery declines more by late summer. Read the planner as a relative comparison, not a forecast.
- The planthopper's flight distance comes from that check (250–350 m best fit); it remains a setting, and the result is shown for each value.
- The weather levels on *My field* are 10-year frequencies, not forecasts: in a 15-year hindcast the 10-year count did not predict the following year. Each count carries a 95 % range.
- Weather thresholds are screening values.
- Parcel outlines are from 2022. Crops for 2023–2025 are the farmers' declarations; before that the Thünen map, whose 2025 edition is preliminary and whose 2024 edition under-detects nurseries (2,378 ha against 3,889 ha declared).
- The HLS thresholds were chosen on the same parcels they are checked on; there is no held-out field.
- The Thünen and DLR maps are both trained on farmers' declarations, so they are not fully independent.
- Demo-field values are block averages. MODIS pixels (250 m) also see neighbouring parcels.
- **Not included:** yield or profit forecasts, pest forecasts, prices and contracts, machinery.
