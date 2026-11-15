# Data

The platform uses 17 public datasets, 7 of them from NASA. Most of the satellite data was downloaded through **NASA AppEEARS**. Together with the other sources, it has been cleaned into small app-ready files (`data/processed/`, a few MB, committed to the repo). The raw downloads stay local and are not in the repository.

Each chart in the app names its source, unit and period. The full list with years, resolution and licence is on the *How we know* page and in `content/sources.toml`.

## NASA

| dataset | used for |
|---|---|
| NASA POWER Daily | daily weather, evaporation, root-zone soil moisture, the warming what-if |
| GPM IMERG | rain and downpour days |
| NASADEM | slope, for soil erosion |
| MODIS NDVI | how green fields were each summer since 2001 |
| ECOSTRESS | water stress of the plants and surface temperature |
| SMAP | topsoil moisture right now |
| HLS (Landsat + Sentinel-2) | this season's crops per parcel, bare-soil months, winter cover; NDVI, GNDVI and NDRE of 3,476 beet parcel-seasons across the region for the planthopper test (read straight from the LP DAAC cloud-optimised files) |

## Other sources

| dataset | used for |
|---|---|
| DWD station climate | comparing satellite weather with a ground station |
| DWD crop phenology | the crop calendar: sowing, emergence, harvest |
| LGRB soil map BK50 | soil unit, erodibility, water storage |
| SoilGrids 2.0 | soil texture |
| Thünen crop type maps | crop of every parcel per year 2017–2022: the planthopper nurseries; a check for 2023–2025 |
| DLR CropTypes v2.1 | a second crop map, to check the nurseries |
| FIONA (InVeKoS) | parcel outlines (2022) and the crops farmers declared 2022–2025: the nurseries and beet of 2023–2025, and the roles in the planthopper test |
| ESA CCI and C3S soil moisture | soil-moisture anomalies |
| OpenStreetMap | the outlines of the three demo field blocks |

No personal data is used. FIONA is shown as parcel crops only; the public service contains no applicant data.
