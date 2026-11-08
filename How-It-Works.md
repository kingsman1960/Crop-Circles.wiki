# How it works

The plain words on the platform rest on transparent rules and a simple model. There is no trained model and no AI at runtime. This page covers the method; the *How we know* page in the app has the same in short form.

## 1. The planthopper planner (*Our region*)

**Nurseries.** A season *y* pairs two kinds of parcels. A *nursery* is a parcel with winter wheat in *y* that grew sugar beet in *y − 1*; this is where the young planthoppers spend the winter. The *targets* are the beet parcels of season *y*, which the adults reach in June.

**Parcels and crops.** The parcel outlines come from the FIONA field register (2022, the only parcel map covering the whole area). Each parcel gets its crop for every year 2017–2025 from the Thünen 10 m satellite crop maps.

**Pressure.** The pressure on a beet parcel *b* adds up all nurseries *n* around it, with nearer ones counting more:

```
P(b) = Σ  area(n) · exp( −distance(n, b) / r )
       n
```

*r* is the mean flight distance of the adults. It is not in our sources, so it is a setting (0.5, 1 or 2 km), and results are shown for each value.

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

| season | nursery area | r = 0.5 km | r = 1 km | r = 2 km |
|---|---|---|---|---|
| 2018 | 6,140 ha | 36 % | 32 % | 32 % |
| 2019 | 6,432 ha | 37 % | 35 % | 33 % |
| 2020 | 5,799 ha | 36 % | 32 % | 31 % |
| 2021 | 5,473 ha | 37 % | 32 % | 30 % |
| 2022 | 4,878 ha | 38 % | 35 % | 32 % |
| 2023 | 4,533 ha | 43 % | 37 % | 33 % |
| 2024 | 2,378 ha | 36 % | 32 % | 31 % |
| 2025 | 4,231 ha | 36 % | 32 % | 30 % |

The same area picked at random removes about 20 %. The answer hardly depends on the unknown flight distance.

**Second opinion.** The DLR CropTypes v2.1 maps (Sentinel-1 + Sentinel-2, made independently of Thünen) confirm 93–95 % of the Thünen nursery area parcel by parcel. In 2025, where the Thünen map is still preliminary, the figure is 84 %. The planner gives similar results on both maps, so the plan does not depend on one map.

## 2. Risk levels (*My field*)

Each of the four risk cards turns one or two numbers into a level (low / medium / high):

| card | based on |
|---|---|
| planthopper and rubbery beet | how much wheat-after-beet lies around the field, ranked against all beet fields in the region; how much of it is on the farmer's own block |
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

- The planner has **not been validated against SBR / Stolbur incidence**, because there are no public counts. Read it as a relative comparison, not a forecast.
- The planthopper's flight distance is not known; it is a setting, and the result is shown for each value.
- Weather thresholds are screening values.
- Parcel outlines are from 2022. The Thünen 2025 map is preliminary, and its 2023 beet area is about half that of other years.
- The HLS thresholds were chosen on the same parcels they are checked on; there is no held-out field.
- The Thünen and DLR maps are both trained on farmers' declarations, so they are not fully independent.
- Demo-field values are block averages. MODIS pixels (250 m) also see neighbouring parcels.
- **Not included:** yield or profit forecasts, pest forecasts, prices and contracts, machinery.
