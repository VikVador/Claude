# Diagnostics for evaluating an ocean model

**Last checked: 2026-12-01** · 11 sources

## In short

Oceanographers judge a model or a forecast with a small set of classic figures. Each figure answers one question:
where the errors are, when, at which depth, in which water mass, at which lead time and at which scale. The
operational community sorts them into four classes [1]. Class 1 holds maps of fields on a common grid. Class 2 holds
sections and virtual moorings. Class 3 holds transports and other integrated quantities. Class 4 compares the model
with observations, at their time and place, for each lead time [1, 3]. A single score hides too much. In a review of
142 coupled physical–biological modelling papers, 68.3 % offered only a basic, mostly visual comparison with the data
[7]. The number to remember is 1: a forecast has skill only where the ratio of its RMSE to that of persistence is
below 1 [2]. Climatology is the other baseline [1].

---

## 1. Theory

**This file covers figures, not formulae.** Scores are defined in [metrics](../../evaluation/metrics.md), reference
observations in [observations](observations.md), and anomalies in [variability](../physics/variability.md).

**Evaluation asks three questions.** GODAE judged a forecasting system by its consistency, its quality (accuracy) and
its added value for users [2]. Validation assesses a system in operation; verification measures its skill with
independent data, not used to make the product [2]. Most observations are assimilated [2], and scores against
assimilated data underestimate the error [3]. Black Sea oxygen is validated against BGC-Argo floats whose previous
profiles, 5 days earlier, were assimilated [10].

**Four classes of diagnostics cover a system.** They come from the EU project MERSEA and were adopted by GODAE [1].

| Class | What it holds | Typical figures |
| ----- | ------------- | --------------- |
| 1 | 2-D and 3-D daily fields interpolated on a common eddy-permitting grid, at 12 depths from 0 to 3000 m [1] | maps of fields, of bias and of anomalies; time series and Hovmöller diagrams; spectra [1] |
| 2 | Virtual sections and moorings along XBT lines, repeat hydrographic sections and tide gauges, sampled every 10–15 km on 78 levels [1] | vertical sections, sea level and current time series at a site [1] |
| 3 | Quantities computed on the native grid at every time step: volume and heat transports, overturning streamfunction [1] | time series of transports, meridional heat transport [1] |
| 4 | Model equivalents of observations at the same time and place, for the analysis and each forecast lead time, with climatology and persistence [1, 3] | error versus lead time, T–S diagrams, Taylor diagrams, radar charts [2] |

Classes 1 to 3 measure consistency and quality, class 4 measures performance [1]. Class 4 scores several systems against
the same observations; this has run in near real time since 2013 [3].

**Maps show where the model is wrong.** A map of the time-mean difference with observations or a climatology reveals
regional biases. In February 2008, temperature at 30 m from several North Atlantic systems was compared with the World
Ocean Atlas: the general pattern showed Labrador Current and East Greenland Current waters about 2 °C colder than the
climatology. The authors read this shared pattern as the real 2008 anomaly, not a model error; the systems differed in
details such as the Gulf Stream signature [1]. Maps of the RMS difference with observations, next to the observed
standard deviation, show whether the errors sit where the ocean varies [1].

**Time series and Hovmöller diagrams show when it is wrong.** A Hovmöller diagram is a space–time plot of one variable
against time and one space axis; it shows the seasonality of an error [11] or, against depth along a float, when and
at which depth the model departs from the observations [10]. Timing errors are frequent: at the Bermuda time
series, a 1-D model reproduced the summer mixed-layer depth, but small phase shifts in winter produced large misfits
[7]. A scatter plot of model against observations is usually more revealing than a time series with both curves, and
residuals plotted against time or space reveal systematic biases [7].

**Sections, profiles and T–S diagrams show which depth and water mass are wrong.** Validation focuses on the surface
layers and becomes rarer with depth [4]. Class 2 sections compared with cruises showed North Pacific Intermediate Water
too shallow in three systems [1]. A T–S diagram of model equivalents and observations shows which water masses are
right: in the Kuroshio Extension, two systems had inaccurate dense waters at depth [2]. In stratified basins, profiles
are better compared on density: in the Black Sea, oxygen vanishes at σt ≈ 15.8–16 kg/m³ in both model and observations
[10]; its long-term rise on the density scale is in [Black Sea](../regions/black-sea.md). Density coordinates are
explained in [isopycnals](../physics/isopycnals.md).

**Integrated quantities show drift and large-scale balance.** A model drifts as soon as it is initialised, even from a
modern climatology, and the global mean temperature and salinity against depth and time are standard spin-up diagnostics
[9]. In OMIP-2 ocean–sea-ice models, the drift of the global-mean temperature of the upper 700 m becomes small after
about four 61-year forcing cycles. Below 2000 m the drift goes on and sets the trend of the full-depth mean temperature;
in the last cycle, the inter-model standard deviation of the bottom-layer temperature drift exceeds 0.5 °C, more than
the mean drift [9]. Transports ([AMOC](../../phenomena/amoc.md) at 26.5° N, Drake Passage, Indonesian Throughflow) are
tracked the same way [9]. A regional sea uses a water-mass index, e.g. the cold content of the Black Sea cold
intermediate layer (< 8.35 °C) [10]. The mixed layer is explained in [stratification](../physics/stratification.md).

**A Taylor diagram summarises the pattern of the errors.** One point gives the correlation, the standard deviation and
the centred RMS difference of a model against a reference; the distance to the reference point is the centred error, so
the bias is not shown [5] (geometry in [metrics](../../evaluation/metrics.md)). Normalising by the reference standard
deviation puts several variables on one diagram, arrows show the change between two model versions, and errors of
amplitude and of phase are told apart [5].

**A target diagram adds the bias.** It plots the bias against the signed centred RMS difference, so the distance to the
origin is the total RMSD [6]. Its normalised form adds reference circles, one of them at the observational uncertainty,
inside which improvement may not be meaningful [6]; how to read them is in [metrics](../../evaluation/metrics.md).

**Forecasts are judged by lead time, against baselines and by scale.** A class 4 lead-time plot shows the error from the
analysis to the last forecast day, next to persistence (the initial state kept) and climatology [1]. The forecast has
skill where the ratio of its RMSE to that of persistence is below 1 [2]. For velocity at 50 m around Japan, 30-day
forecasts beat persistence almost everywhere except near the Kuroshio Extension; in the Gulf of Mexico, sea-level
forecasts stayed skilful about twice as long as persistence [2]. Power spectra of forecasts at several lead times show
at which wavelengths the random error grows [2].

**High-resolution models suffer the double penalty.** A feature forecast slightly in the wrong place is penalised twice:
once where it was observed and missed, once where it was forecast and absent. A smooth coarse model that misses it is
penalised once, so a sharper model can verify worse despite better guidance [8]. On the North-West European Shelf, the
RMSE could not show the benefit of a 1.5 km model (AMM15) over a 7 km one (AMM7) for SST [8]. On the 2013 global class 4
radar charts, the 1/4° Mercator system scored better than its 1/12° twin on every variable, even sea level; the authors
ask whether the observations can measure eddy-resolving skill [2]. Regridding products of different scales can also
create double penalties [3].

**Neighbourhood and object-based scores reduce the double penalty.** Spatial methods from atmospheric forecasting score
features (objects), separate scales, measure field deformation or distances, or use neighbourhoods [8]. HiRA treats the
model points in a square around an observation as an ensemble, scored with the CRPS
([metrics](../../evaluation/metrics.md)). With neighbourhoods of the same area (1 AMM7 point against 5 × 5 AMM15 points,
about 7 km), AMM15 had lower errors; beyond some size, scores became random [8]. Object-based scores give errors in
physical units: the Kuroshio axis error is the distance in km between forecast and analysed positions of the 15 °C
isotherm at 200 m [2]. For maps, fuzzy comparisons and Procrustes analysis allow for shifted, rotated or stretched
features [7].

---

## 2. Across regions

**Global, regional and coastal systems are not validated with the same tools.** Global and regional systems rely on
Argo, drifters, moorings and satellites. Coastal systems ([shelves and rivers](../physics/shelves-and-rivers.md)) use
fewer satellite products, because of coverage and coastal errors, and Argo rarely reaches the coast. For many of them, a
port tide gauge is the only near-real-time observation [4]. Of 104 European operational systems, only 20 % deliver a
dynamic uncertainty with their forecasts (Capet et al., 2020, as cited in [4]).

**Scales and tides change the comparison.** Gridded L4 maps of SSH or SST resolve 50–100 km and cannot evaluate a 5 km
model [2]. If the model has no tides, tides are filtered out of tide gauges and altimetry [3]. On the North-West
European Shelf, 25-h means removed tides and the diurnal cycle. SST errors (CRPS) were larger on the shelf (< 200 m)
than off it, and shelf observations dominated the domain score. Near the coast, two models with different land–sea masks
are not scored on the same observations. Scores are better computed over homogeneous subregions with enough data [8].

**Semi-enclosed and biogeochemical systems need their own diagnostics.** Biogeochemical validation is less mature than
physical validation, relies mostly on ocean-colour chlorophyll ([phytoplankton](../biogeochemistry/phytoplankton.md)),
and must check the vertical mixing that drives it [4]. The Black Sea evaluation (QUID issue 6.1, product V202611) uses
density coordinates, the cold content of the cold intermediate layer and the depth where oxygen falls below 20 mmol/m³.
Even though surface chlorophyll is assimilated, its bias against satellite data reaches 1.02 mg/m³ near the Dnieper
and Dniester mouths, against less than 0.04 mg/m³ in the open basin [10]. See [Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Bias map against a climatology or gridded observations** (class 1) | Where the time-mean state is wrong | Separate a model bias from the real anomaly of the period. Check the resolution of the reference [1, 2] | [Hernandez et al. 2009, Fig. 3](https://tos.org/oceanography/article/validation-and-intercomparison-studies-within-godae): temperature at 30 m minus the World Ocean Atlas in the North Atlantic, February 2008, for several systems |
| **RMSE and standard-deviation maps** (class 1) | Where the random error is large, and whether it sits where the ocean varies | Compare the RMSE with the observed variability; a smooth model has low RMSE and low variance [1, 8] | [Hernandez et al. 2009, Fig. 4](https://tos.org/oceanography/article/validation-and-intercomparison-studies-within-godae): standard deviation of OSTIA SST and RMS differences of three systems, tropical Atlantic, February–April 2008 |
| **Time series and seasonal cycle of a regional mean** | Biases in the mean, the amplitude and the timing of the cycle | Look for phase shifts, not only offsets [7] | [CMEMS Black Sea BGC QUID, Fig. 2](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf): basin-mean mixed-layer depth of the model against Argo profiles, several model versions |
| **Hovmöller diagram** (time against depth or distance) | When and where an error appears, seasonality [11] | Plot model and observations on the same colour scale, one above the other [10] | [CMEMS Black Sea BGC QUID, Fig. 6](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf): oxygen against depth and time along a BGC-Argo float, observed and modelled, 2024–2025 |
| **Vertical section** (class 2) | Position and depth of fronts and water masses | Check the depth of water-mass cores and fronts against cruise data [1] | [Hernandez et al. 2009, Fig. 5](https://tos.org/oceanography/article/validation-and-intercomparison-studies-within-godae): salinity at 165° E in three systems against cruise data, North Pacific Intermediate Water |
| **Monthly profiles, model against observations** | Errors in the vertical structure, month by month | Overlay the mean profiles on the individual ones; note the number of profiles [10] | [CMEMS Black Sea BGC QUID, Fig. 4](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf): oxygen profiles of the model and BGC-Argo, each month of 2024–2025 |
| **T–S diagram** | Which water masses are wrong | Plot model equivalents at the observation points with the observations [2] | [Hernandez et al. 2015, Fig. 13](https://repository.library.noaa.gov/view/noaa/13703): T–S of two Mercator systems against observations, Kuroshio Extension, January–March 2014 |
| **Drift of integrated quantities** (class 3) | Spin-up, heat-content drift, transport trends | Plot the deviation from the first year against time and depth; separate drift from variability [9] | [Tsujino et al. 2020, Fig. 2, 3 and 5](https://gmd.copernicus.org/articles/13/3643/2020/): drift of layer-mean temperature, of horizontal-mean T and S versus depth, and of AMOC, Drake Passage and Indonesian transports |
| **Scatter plot of model against observations** | Biases that depend on the value, outliers | Compare with the identity line; look at the spread, not only the slope [7] | [CMEMS Black Sea BGC QUID, Fig. 5](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf): depth where oxygen falls below 20 mmol/m³, BGC-Argo against model |
| **Error against lead time** (class 4) | How fast the forecast degrades | Show the analysis, the forecast and the baselines on one plot [1] | [Hernandez et al. 2009, Fig. 2](https://tos.org/oceanography/article/validation-and-intercomparison-studies-within-godae): RMS difference of sea-ice concentration with SSM/I in the Bering Strait box, for analysis, persistence and forecasts up to 15 days |
| **Skill against persistence** | Whether the forecast beats doing nothing | A forecast/persistence RMSE ratio below 1 means skill [2] | [Hernandez et al. 2015, Fig. 1](https://repository.library.noaa.gov/view/noaa/13703): maps of the ratio for 10-, 20- and 30-day velocity forecasts at 50 m around Japan |
| **Taylor diagram** | Correlation, variance and centred RMS error of many models or variables | Distance to the reference point is the centred error; the bias is not shown [5] | [Hernandez et al. 2015, Fig. 7](https://repository.library.noaa.gov/view/noaa/13703): SST class 4 statistics of regional and global systems in several sub-domains |
| **Target diagram** | Bias and centred error together | Points inside the unit circle beat the mean of the reference [6] | [Jolliff et al. 2009, Fig. 6](https://www7320.nrlssc.navy.mil/pubs/2009/helber3-2009.pdf): normalised target diagram of modelled against satellite chlorophyll, with the 1.0, 0.71 and observational-uncertainty circles |
| **Power spectrum** | At which scales the model lacks or adds variance | Compare the curves wavelength by wavelength; a gap that grows with lead time is random error [2] | [Hernandez et al. 2015, Fig. 9](https://repository.library.noaa.gov/view/noaa/13703): SST anomaly spectra in the Tasman Sea at several forecast times |
| **Neighbourhood score against neighbourhood size** | Whether a high-resolution model is better at the scales it resolves | Compare models at equal physical area; stop where scores become random [8] | [Crocker et al. 2020, Fig. 8](https://os.copernicus.org/articles/16/831/2020/): CRPS of AMM7 and AMM15 for growing neighbourhoods, with their differences and significance |

---

## 4. Pitfalls

- **Assimilated data are not independent**: scores against data the system assimilated underestimate the error [3]. Say
  which data were assimilated, and when [10].
- **One score is not enough**: from Black Sea version V202511 to V202611 (QUID issue 6.1), the oxygen bias fell from
  1.62 to 0.08 mmol/m³ while the RMSD rose from 15.9 to 24.7 mmol/m³ [10]. Show bias, RMSE, correlation and variance
  together [2, 7].
- **A Taylor diagram hides the bias** [5]: add a target diagram or the bias [6].
- **RMSE rewards smooth models**: low variance and the double penalty both favour coarse models [6, 8]. Check the
  standard deviation, and use neighbourhood or object scores for high resolution [8].
- **The reference has its own scales**: a 50–100 km L4 map cannot judge a 5 km model [2]. Point observations represent
  only a small area, smaller on the shelf than in the deep ocean [8].
- **Interpolation changes the result**: bilinear interpolation and the nearest grid point gave different SST biases and
  RMSEs for the same forecasts [8]. State the matching method.
- **Domain means mix regimes**: shelf observations dominated a whole-domain score and masked the off-shelf signal [8].
- **Drift is not a trend**: model drift, mostly below 2000 m, can dominate heat-content changes [9]. Remove it or show
  it before interpreting a trend.

---

## 5. Sources

[1] Hernandez, F., Bertino, L., Brassington, G., et al. (2009). Validation and intercomparison studies within GODAE.
Oceanography, 22(3), 128–143. https://doi.org/10.5670/oceanog.2009.71

[2] Hernandez, F., Blockley, E., Brassington, G. B., et al. (2015). Recent progress in performance evaluations and
near real-time assessment of operational ocean products. Journal of Operational Oceanography, 8(sup2), s221–s238.
https://doi.org/10.1080/1755876X.2015.1050282

[3] Hernandez, F., Garcia Sotillo, M., & Melet, A. (2025). A description of model intercomparison processes and
techniques for ocean forecasting. State of the Planet, 5-opsr, 17. https://doi.org/10.5194/sp-5-opsr-17-2025

[4] Sotillo, M. G., Drévillon, M., & Hernandez, F. (2025). A description of validation processes and techniques for
ocean forecasting. State of the Planet, 5-opsr, 16. https://doi.org/10.5194/sp-5-opsr-16-2025

[5] Taylor, K. E. (2001). Summarizing multiple aspects of model performance in a single diagram. Journal of
Geophysical Research: Atmospheres, 106(D7), 7183–7192. https://doi.org/10.1029/2000JD900719

[6] Jolliff, J. K., Kindle, J. C., Shulman, I., et al. (2009). Summary diagrams for coupled hydrodynamic-ecosystem
model skill assessment. Journal of Marine Systems, 76(1–2), 64–82. https://doi.org/10.1016/j.jmarsys.2008.05.014

[7] Stow, C. A., Jolliff, J., McGillicuddy, D. J., Jr., et al. (2009). Skill assessment for coupled
biological/physical models of marine systems. Journal of Marine Systems, 76(1–2), 4–15.
https://doi.org/10.1016/j.jmarsys.2008.03.011

[8] Crocker, R., Maksymczuk, J., Mittermaier, M., et al. (2020). An approach to the verification of high-resolution
ocean models using spatial methods. Ocean Science, 16, 831–845. https://doi.org/10.5194/os-16-831-2020

[9] Tsujino, H., Urakawa, L. S., Griffies, S. M., et al. (2020). Evaluation of global ocean–sea-ice model simulations
based on the experimental protocols of the Ocean Model Intercomparison Project phase 2 (OMIP-2). Geoscientific Model
Development, 13, 3643–3708. https://doi.org/10.5194/gmd-13-3643-2020

[10] Vandenbulcke, L., Grégoire, M., Peneva, E., et al. (2026). Quality Information Document for the Black Sea
biogeochemical analysis and forecast, BLKSEA_ANALYSISFORECAST_BGC_007_010 (CMEMS-BLK-QUID-007-010, issue 6.1).
Copernicus Marine Service. https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf (accessed
2026-12-01)

[11] Planton, Y. Y., Guilyardi, E., Wittenberg, A. T., et al. (2021). Evaluating climate models with the CLIVAR 2020
ENSO metrics package. Bulletin of the American Meteorological Society, 102(2), E193–E217.
https://doi.org/10.1175/BAMS-D-19-0337.1
