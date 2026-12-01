# ECMWF and Copernicus Climate Change Service (ERA5, IFS) datasets

**Last checked: 2026-12-01** · 12 sources

## In short

ECMWF produces the two atmospheric datasets that force or evaluate most ocean models: the **ERA5 reanalysis**,
distributed by the Copernicus Climate Change Service (C3S) on the Climate Data Store (CDS), and the **IFS
operational forecasts**. ERA5 gives hourly fields from January 1940 to about 5 days before today, produced at
≈ 31 km (TL639, 137 levels up to 0.01 hPa) with IFS cycle CY41R2, and served on the CDS on a regular 0.25° grid
[1, 2]. The IFS forecasts run four times a day at ≈ 9 km (TCo1279) with a 51-member ensemble, and a subset is open
data at 0.25° and 0.1° [6, 7]. The one thing to remember: **radiation, precipitation, evaporation and stress are
accumulated fields** (J/m², m, N s/m²), summed over the hour before the time stamp in ERA5 but since the start of
the forecast in the IFS, and must be converted before use [2, 8]. Every CDS identifier below was checked against the
CDS catalogue API on the date above.

> **Keep this file up to date.** If the date above is more than six months old, launch an agent to check every
> identifier, period and link against the CDS catalogue (`https://cds.climate.copernicus.eu/api/catalogue/v1/collections/<id>`),
> the ECMWF open data page and the list of IFS cycles, and propose the changes through a pull request.

Links follow `https://cds.climate.copernicus.eu/datasets/<identifier>`. In the tables, "→" means that the dataset
is still updated; the end dates are those of the catalogue on the date above.

## 1. ERA5 reanalysis (Climate Data Store)

| Identifier | Content (product types · main use) | Resolution | Period | Link |
| ---------- | ---------------------------------- | ---------- | ------ | ---- |
| `reanalysis-era5-single-levels` | Surface and 2D fields: atmosphere, land, ocean waves. `product_type`: `reanalysis`, `ensemble_members`, `ensemble_mean`, `ensemble_spread` · the forcing of ocean models (§ 2) | 0.25°, hourly; ensemble 0.5°, 3-hourly; waves 0.5° (ensemble 1°) | Jan 1940 → 25 Nov 2026 | [page](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) |
| `reanalysis-era5-pressure-levels` | 3D fields (`temperature`, `u_component_of_wind`, `specific_humidity`, ...) on 37 levels from 1000 to 1 hPa; same product types | 0.25°, hourly | Jan 1940 → 25 Nov 2026 | [page](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels) |
| `reanalysis-era5-single-levels-monthly-means` | `monthly_averaged_reanalysis`, `..._by_hour_of_day` (one mean per hour of the day), and the same for `ensemble_members` (no monthly ensemble mean or spread) | 0.25°, monthly | Jan 1940 → Oct 2026 | [page](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-monthly-means) |
| `reanalysis-era5-pressure-levels-monthly-means` | Monthly means on the 37 pressure levels, same product types | 0.25°, monthly | Jan 1940 → Oct 2026 | [page](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels-monthly-means) |
| `derived-era5-single-levels-daily-statistics` | Daily mean, max, min or sum (sum only for accumulated variables), from 1-, 3- or 6-hourly samples, with an optional time-zone shift; computed at each request, not archived | 0.25°, daily | Jan 1940 → 25 Nov 2026 | [page](https://cds.climate.copernicus.eu/datasets/derived-era5-single-levels-daily-statistics) |
| `reanalysis-era5-complete` | The full archive in MARS: native grid, 137 model levels, forecast fields with their steps, wave spectra; slow (tape) | TL639 / N320 (≈ 31 km), waves 0.36° | 1940 → (catalogue extent field: 1949) | [page](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-complete) |

**ERA5-Land, in one line**: `reanalysis-era5-land` replays the land component of ERA5 at 9 km (0.1° on the CDS),
hourly from Jan 1950; **ocean points are masked**, so it serves river runoff and land, not air–sea fluxes [1, 4].
ERA5.1 (`reanalysis-era5.1-complete`, MARS only) re-runs 2000–2006 to fix a cold bias in the lower stratosphere;
the lower and middle troposphere are similar to ERA5 [2].

**How ERA5 is made** [2, 3]. A 4D-Var assimilation with 12-hour windows (09–21 and 21–09 UTC) produces hourly
analyses, and short forecasts of 18 h start from the 06 and 18 UTC analyses. A 10-member ensemble of data
assimilations (EDA, TL319 ≈ 63 km, 3-hourly) gives the spread, a measure of the **relative, random** uncertainty that
is over-confident in absolute terms [2]. The CDS gives analyses whenever they exist, and forecast steps 1–12 h for
the fields that only exist in forecasts (fluxes, accumulations). The number of observations assimilated grows from
about 17,000 per day in 1940 to 25 million per day in 2022, so the quality improves with time; before the satellite
era the Southern Hemisphere is poorly constrained [3]. The preliminary 1950–1978 extension (Bell et al., 2021) is
deprecated and replaced by the final 1940–1978 extension [2, 3].

**ERA5T, the preliminary data** [1, 2]. The last ≈ 3 months are released daily as ERA5T, about 5 days behind real time
(monthly means about 5 days after the end of the month), then overwritten on the CDS by the final ERA5 about 2–3 months
after the month in question. They have differed twice so far (snow assimilation errors: Sep–Dec 2021 in central Asia,
Jul–Nov 2024 over the Alps), and ERA5T itself was rewritten for 1–6 January 2025. In GRIB, `expver=0001` marks ERA5 and
`expver=0005` ERA5T; a netCDF file that mixes both carries an `expver` variable [2, 5].

## 2. ERA5 variables for ocean forcing

Names as in the CDS request (`variable`), the GRIB `shortName`, the variable name in the CDS netCDF files (it differs
only where shown), and the native unit [2, 5, 9]. "Accum." means summed over the hour ending at the time stamp.

| Variable | CDS name | GRIB / netCDF | Unit | Type | Use in an ocean model |
| -------- | -------- | ------------- | ---- | ---- | --------------------- |
| 10 m wind, eastward / northward | `10m_u_component_of_wind`, `10m_v_component_of_wind` | `10u` / `u10`, `10v` / `v10` | m/s | analysis | wind stress by a bulk formula |
| 2 m temperature | `2m_temperature` | `2t` / `t2m` | K | analysis | sensible heat flux |
| 2 m dewpoint temperature | `2m_dewpoint_temperature` | `2d` / `d2m` | K | analysis | air humidity, latent heat flux |
| Mean sea-level pressure | `mean_sea_level_pressure` | `msl` | Pa | analysis | inverse barometer, air density |
| Surface solar radiation downwards | `surface_solar_radiation_downwards` | `ssrd` | J/m² | accum. | shortwave heat flux (÷ 3600 s → W/m²) |
| Surface thermal radiation downwards | `surface_thermal_radiation_downwards` | `strd` | J/m² | accum. | downward longwave (÷ 3600 s → W/m²) |
| Total precipitation | `total_precipitation` | `tp` | m | accum. | freshwater flux (× 1000 → kg/m² per hour) |
| Evaporation | `evaporation` | `e` | m of water | accum. | E–P diagnostics; negative = evaporation |
| Turbulent surface stress, east / north | `eastward_turbulent_surface_stress`, `northward_...` | `ewss`, `nsss` | N s/m² | accum. | stress when no bulk formula is used (÷ 3600 s) |
| Sea surface temperature | `sea_surface_temperature` | `sst` | K | analysis | evaluation; it is a prescribed boundary condition |
| Sea-ice area fraction | `sea_ice_cover` | `ci` / `siconc` | 0–1 | analysis | mask fluxes under ice |

**Mean rates avoid the conversions** [2]. The same fluxes exist as hourly means in W/m², kg/m²/s or N/m²:
`mean_surface_downward_short_wave_radiation_flux` (`msdwswrf`), `mean_surface_downward_long_wave_radiation_flux`
(`msdwlwrf`), `mean_total_precipitation_rate` (`mtpr`), `mean_evaporation_rate` (`mer`),
`mean_eastward_turbulent_surface_stress` (`metss`) and `mean_northward_...` (`mntss`), all listed in the CDS form [1].
Multiply a rate in kg/m²/s by 86400 for mm/day [2].

**Sign convention: downward is positive** for all vertical fluxes in the IFS: evaporation and the latent and sensible
heat fluxes are negative when the ocean loses water or heat [8].

**How ocean forecasting systems use these fields.** Most systems compute momentum, heat and water fluxes with their own
bulk formulae from the wind, air temperature, humidity, pressure, radiation and precipitation, rather than taking the
IFS fluxes. The Mercator 1/12° global system uses IFS analyses and forecasts at 1/10° and 1 hour, with a bulk formula
derived from the IFS, the surface current in the stress, no pressure forcing, and a satellite-based large-scale
correction of precipitation [10]. The Black Sea system uses IFS fields at 1/10°, 3-hourly for the first 3 forecast
days and 6-hourly after, with bulk formulae, and mean sea-level pressure as a forcing [11]. Reanalyses such as the
Black Sea one are forced by ERA5 instead (see [CMEMS](cmems.md)); ECMWF's own ocean reanalysis ORAS6 is forced by
hourly ERA5, which resolves the diurnal cycle of SST that daily forcing misses [6].

## 3. IFS operational forecasts

| Product | Content | Resolution | Range and runs | Access |
| ------- | ------- | ---------- | -------------- | ------ |
| ENS Control (ex-HRES), `class=od, stream=oper, type=fc` | Single forecast of the atmosphere; waves in `stream=wave` | TCo1279 (≈ 9 km), 137 levels; disseminated at 0.1° | 00/12 UTC to 360 h, 06/18 UTC to 144 h | MARS (licence) [6] |
| ENS, `stream=enfo` | 50 perturbed members + control | ≈ 9 km, 137 levels | 00/06/12/18 UTC to 360 h (06/18 to 144 h) | MARS (licence) [6, 7] |
| Open data, IFS | Subset of the Control and ENS fields (`10u`, `10v`, `2t`, `2d`, `msl`, `ssrd`, `strd`, `tp`, `ewss`, `nsss`, `sithick`, `zos`, `sve`, `svn`, ...), GRIB2 | 0.25° and, since 20 Oct 2026, 0.1° (published ≈ 2 h later, split `-sfc` / `-pl`) | 00/12 UTC: 3-hourly to 144 h, then 6-hourly to 360 h; 06/18 UTC: Control to 90 h, ENS to 144 h. Portal keeps the last 12 runs (open-data page) or ≈ 4 days (Confluence page); cloud mirrors keep much longer | [data.ecmwf.int/forecasts](https://data.ecmwf.int/forecasts/) · mirrors on AWS, Azure, Google [7] |
| Open data, AIFS Single and AIFS ENS | Machine-learning forecasts (`model=aifs-single`, `aifs-ens`) | 0.25° | 6-hourly to 360 h | same portal [7] |

**Resolution and cycles over time** [6]. The IFS is upgraded about once a year; each cycle changes the statistics
of the forcing, so a long series of operational forcing is **not homogeneous** (ERA5 avoids this by freezing CY41R2)
[2, 6].

| Cycle | Date | Change relevant to ocean forcing |
| ----- | ---- | -------------------------------- |
| 41r2 | 8 Mar 2016 | Cubic octahedral grid: HRES TCo1279 (≈ 9 km), ENS TCo639 (≈ 18 km); the system of ERA5 |
| 48r1 | 27 Jun 2023 | ENS from 18 to 9 km, same as HRES; 137 levels, 51 members |
| 49r1 | 12 Nov 2024 | HRES made identical to the ENS control |
| 50r1 | 12 May 2026 | Only the Control runs (archived as `stream=oper`); new ocean and sea-ice model NEMO4-SI³ on eORCA025, coupled atmosphere–ocean–sea-ice assimilation, wave–current interaction, more than 40 new ocean and sea-ice variables |
| 50r2 (planned) | Q2 2027 | Migration to GRIB2 |

## 4. How to download

**CDS API** [1, 12]. `pip install cdsapi`, put `url: https://cds.climate.copernicus.eu/api` and your personal
access token in `~/.cdsapirc`, and accept the licence of each dataset once on its web page. The request keys are those
of the form: `product_type`, `variable`, `year`, `month`, `day`, `time`, `area` (`[N, W, S, E]`), `data_format`
(`grib` or `netcdf`) and `download_format` (`unarchived` or `zip`) [1]. Request one month at a time and a small area;
data in `reanalysis-era5-complete` come from tape and are much slower [2].

```python
import cdsapi

cdsapi.Client().retrieve("reanalysis-era5-single-levels", {
    "product_type": ["reanalysis"],
    "variable": ["10m_u_component_of_wind", "10m_v_component_of_wind", "surface_solar_radiation_downwards"],
    "year": ["2024"], "month": ["01"], "day": [f"{d:02d}" for d in range(1, 32)],
    "time": [f"{h:02d}:00" for h in range(24)],
    "area": [47, 27, 40, 42],  # N, W, S, E
    "data_format": "netcdf", "download_format": "unarchived",
}, "era5_202401.nc")
```

**ARCO ERA5 on Google Cloud** [9]. The public bucket `gs://gcp-public-data-arco-era5` holds ERA5 as Zarr, readable
lazily without an account: `xarray.open_zarr("gs://gcp-public-data-arco-era5/ar/full_37-1h-0p25deg-chunk-1.zarr-v3",
chunks=None, storage_options=dict(token="anon"))` gives all surface and 37-level fields at 0.25°, hourly (2.05 PB,
one chunk per hour). The `co/` stores keep the native grid, including `single-level-forecast.zarr-v2` with the raw
forecast steps 0–18 h. The final ERA5 is added monthly (around the 9th, 3 months behind), ERA5T about a week behind;
read the store attributes `valid_time_start`, `valid_time_stop` and `valid_time_stop_era5t` before slicing [9].

**earthkit and open data** [7, 12]. `earthkit.data.from_source("cds", "reanalysis-era5-single-levels", request=...)`
wraps the CDS API and returns fields convertible with `.to_xarray()`; `from_source("ecmwf-open-data", request=...)`
reads the open forecasts. The `ecmwf-opendata` package (`Client(source="ecmwf" | "aws" | "google" | "azure",
resol="0p25" | "0p1")`) downloads open data by MARS-like keys (`param`, `step`, `type`, `stream`); a full day is
≈ 726 GiB, so always select [7].

## Good to know

**Accumulations and their reference times** [2, 4]. In ERA5 (CDS and MARS), an accumulation at time *t* covers the hour
ending at *t* (3 hours for the ensemble): the 00 UTC value belongs to 23–24 UTC of the previous day, so a daily total
sums 01 UTC of day D to 00 UTC of D+1. Divide energy by the period in seconds (3600 s, 10 800 s for the ensemble) for
W/m² [8], multiply water by 1000 for kg/m². In the monthly means, accumulations are rescaled to one day: divide energy
by 86400 s, multiply water by 1000 for mm/day [2]. **In the IFS forecasts and open data, accumulations run from the
start of the forecast** to the step: difference two consecutive steps, then divide by their interval in seconds [2].
**ERA5-Land differs again**: accumulations run from 00 UTC, up to 24 h, and the 00 UTC value holds the whole previous
day [4].

**Time conventions** [2, 5]. All times are UTC. In the CDS netCDF files the time axis is `valid_time` (the time the
field is valid); forecast data also carry `forecast_reference_time` (start) and `forecast_period` (step), which replace
the MARS keys `date`/`time`/`step` (valid time = start + step). The CDS netCDF format is not stable and files are split
by type (`instant`, `accum`); GRIB is the native format [5]. Wind and stress components are eastward/northward on the
geographic grid, so rotate them onto a curvilinear model grid (common practice, our reasoning).

**Licences** [1, 7, 9]. ERA5 and ERA5-Land are CC-BY-4.0: cite the CDS catalogue entry (DOI, e.g.
`10.24381/cds.adbb2d47` for hourly single levels) and attribute Copernicus. ECMWF open data are CC-BY-4.0, free and
commercial use allowed with attribution. The full operational archive in MARS needs a licence or a research fee waiver.
The ARCO copy keeps the Copernicus licence terms.

**Pitfalls.**

- **Do not use the analysed instantaneous stress** (`iews`, `inss`): over the ocean it is too small because the
  roughness length is not initialised from the Charnock relation; the accumulated `ewss`/`nsss` and the mean rates are
  correct [2].
- **Analysis jumps at 09–10 and 21–22 UTC**: the analysed 10 m wind (and, less often, 2 m temperature) jumps between
  assimilation windows, mostly over low-latitude oceans; ECMWF advises the forecast winds (MARS) when this matters [2].
- **ERA5 SST and sea ice are prescribed**, not analysed by ERA5: HadISST2 before September 2007 (ship tracks visible,
  biased warm in the early decades), OSTIA after; sea ice from HadISST2 before 1979, then from OSI SAF analyses
  [2, 3]. SST was constant from 24 to 29 June 2024 and sea ice from 11 to 18 September 2024 after delivery errors [2].
  Do not use ERA5 SST as an independent reference for a model forced by ERA5.
- **Sea ice in the Caspian Sea is missing** from late 2007 to 2013, and too low north of Greenland in 1979–1989 [2].
- **Spurious extremes**: a few times a year 10 m winds up to ≈ 300 m/s and "rain bombs" (mostly over African
  orography); check maxima before computing a bulk flux [2].
- **Splices between production streams** can create small discontinuities, e.g. at 1 Jan 1979, 1 Jul 1981 and
  1 Apr 1986 (HRES streams) [2].
- **Monthly mean of hourly data ≠ CDS monthly mean** for non-linear quantities such as wind speed, because the CDS
  means are computed on the native grid before regridding [2].
- **Units**: temperatures in K, pressure in Pa, precipitation in m (not mm), radiation in J/m² [2]. The netCDF files are
  packed int16 with `scale_factor`; open them as float32, not float64.
- **Land contamination**: 0.25° coastal points mix land and sea (temperature, wind); use the land–sea mask (`lsm`) and
  extrapolate sea values to the coast before interpolating to a fine ocean grid (common practice, our reasoning).

## Sources

[1] Copernicus Climate Change Service. (2026). Climate Data Store catalogue entries and request forms for
`reanalysis-era5-single-levels` (https://doi.org/10.24381/cds.adbb2d47), `reanalysis-era5-pressure-levels`, the
monthly means, `derived-era5-single-levels-daily-statistics`, `reanalysis-era5-complete` and `reanalysis-era5-land`.
https://cds.climate.copernicus.eu/api/catalogue/v1/collections/ (accessed 2026-12-01)

[2] ECMWF. (2026). ERA5: data documentation (last modified 8 September 2026). Copernicus Knowledge Base.
https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation (accessed 2026-12-01)

[3] Soci, C., Hersbach, H., Simmons, A., et al. (2024). The ERA5 global reanalysis from 1940 to 2022. Quarterly
Journal of the Royal Meteorological Society, 150(764), 4014–4048. https://doi.org/10.1002/qj.4803

[4] ECMWF. (2026). ERA5-Land: data documentation. Copernicus Knowledge Base.
https://confluence.ecmwf.int/display/CKB/ERA5-Land%3A+data+documentation (accessed 2026-12-01)

[5] ECMWF. (2026). GRIB to netCDF conversion on new CDS and ADS systems. Copernicus Knowledge Base.
https://confluence.ecmwf.int/display/CKB/GRIB+to+netCDF+conversion+on+new+CDS+and+ADS+systems (accessed 2026-12-01)

[6] ECMWF. (2026). Changes to the forecasting system; Implementation of IFS Cycle 48r1; Implementation of IFS Cycle
50r1; Horizontal resolution increase (Cycle 41r2). Forecast User wiki, and news item "Significant update to ECMWF's
key forecasting systems IFS and AIFS goes live" (12 May 2026).
https://confluence.ecmwf.int/display/FCST/Changes+to+the+forecasting+system (accessed 2026-12-01)

[7] ECMWF. (2026). ECMWF open data: real-time forecasts from IFS and AIFS; Open data (licence page); `ecmwf-opendata`
README. https://confluence.ecmwf.int/display/DAC/ECMWF+open+data%3A+real-time+forecasts+from+IFS+and+AIFS,
https://www.ecmwf.int/en/forecasts/datasets/open-data, https://github.com/ecmwf/ecmwf-opendata (accessed 2026-12-01)

[8] ECMWF. (2026). Parameter database: entries 169 (`ssrd`), 182 (`e`) and 147 (`slhf`).
https://codes.ecmwf.int/grib/param-db/ (accessed 2026-12-01)

[9] Google Research. (2026). ARCO-ERA5: an analysis-ready, cloud-optimized ERA5 (README, and variable tables).
https://github.com/google-research/arco-era5 (accessed 2026-12-01); ecCodes `cfVarName.def` for the netCDF names,
https://github.com/ecmwf/eccodes/blob/develop/definitions/grib1/localConcepts/ecmf/cfVarName.def

[10] Lellouche, J.-M., Le Galloudec, O., Regnier, C., et al. (2025). Quality Information Document for
GLOBAL_ANALYSISFORECAST_PHY_001_024 (CMEMS-GLO-QUID-001-024, issue 1.3). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-GLO-QUID-001-024.pdf (accessed 2026-12-01)

[11] Azevedo, D., Costa, F., Cretì, S., et al. (2026). Quality Information Document for BLKSEA_ANALYSISFORECAST_PHY_007_001
(CMEMS-BLK-QUID-007-001, issue 7.0). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-001.pdf (accessed 2026-12-01)

[12] ECMWF. (2026). `cdsapi` README and earthkit-data tutorials "CDS: retrieving data" and "ECMWF Open Data: retrieving
data". https://github.com/ecmwf/cdsapi, https://github.com/ecmwf/earthkit-data (accessed 2026-12-01)
