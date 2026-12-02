# Observations

**Last checked: 2026-12-01** · 13 sources

## In short

Observations have errors of their own: measurement errors (calibration, drift, fouling) and representativeness errors,
when the instrument sees scales the model cannot resolve [8]. Quality-control flags catch gross errors only: a flag of 1
in real time means "passed the automatic tests", not "correct" [1]. The number to remember: a float oxygen optode
without an in situ reference can be off by more than 20 µmol/kg, and by about 1–1.5 µmol/kg once it is referenced in air
and adjusted [2]. Always use the `_ADJUSTED` variables with flags 1–2 when they exist [1].

---

## 1. Theory

**Every observation carries two errors.** Data assimilation and model evaluation both treat the observation error as the
sum of a measurement error and a representation error (RE) [8]:

$$\sigma_{\mathrm{obs}}^2 = \sigma_{\mathrm{meas}}^2 + \sigma_{\mathrm{RE}}^2$$

The RE comes from processes and scales that are in the observation but not in the model. A perfect point measurement of
an eddy is still "wrong" for a model that does not resolve eddies [8]. RE is not model error: in data assimilation RE
enlarges the observation error, while model error enlarges the background error [8]. Units and conversions are in
[seawater](../physics/seawater.md).

**Argo profiles the upper 2000 m every 10 days.** Core Argo floats measure pressure, temperature and salinity, with a
target profiling depth and cycle of 2000 m and 10 days [2]. Each variable is stored twice: `<PARAM>` holds the raw
telemetered value, and `<PARAM>_ADJUSTED` holds the evaluated or corrected value, with `<PARAM>_ADJUSTED_ERROR` as its
uncertainty [1]. `DATA_MODE` says which stage the data are at [1, 2]:

| Mode | Meaning | When |
| ---- | ------- | ---- |
| `R` | Real time, raw only; automatic tests, no adjustment | within 12–24 h of surfacing [1] |
| `A` | Real time, adjusted automatically (e.g. a gain from an earlier delayed-mode check) | real time [1, 2] |
| `D` | Delayed mode, checked and adjusted by an expert, with an error estimate | salinity usually 6+ months later, because drift is judged on a 12-month window [1] |

Delayed-mode files can be revised later (`DATE_UPDATE`); record it with any score [1]. Quoted errors are 0.002 °C, 2.4
dbar and at least 0.01 in salinity [1] (Copernicus quotes 0.01 °C for floats [7]).

**The flags run from 0 to 9, and 1–2 are the ones to keep.** The Argo scale is [1]:

| Flag | Meaning | Use? |
| ---- | ------- | ---- |
| 1 | Good: passed the real-time tests, or consistent with reference data in delayed mode | yes |
| 2 | Probably good: delayed-mode check based on insufficient information | yes, with care |
| 3 | Probably bad, potentially adjustable (e.g. sensor drift) | no, unless adjusted |
| 4 | Bad, not adjustable (adjusted value set to fill value) | no |
| 5 | Value changed (only `CHLA_ADJUSTED`, for the quenching correction) | yes |
| 8 | Estimated (interpolated or extrapolated position, time, or synthetic-file value) | with care |

Flag 0 means no QC and 9 a missing value. A later test can only make a flag worse, in the order 4 > 3 > 5, 8 > 2 > 1,
and a profile gets a grade from A (all levels good) to F [1]. Copernicus adds flag 6, below detection limit [6], and its
coverage maps count flags 1, 2, 5, 6 and 8 as good [7]; how flags and modes appear in its files is in
[CMEMS](../../../datasets/cmems.md).

**Real-time tests catch gross errors only.** Argo's automatic tests include range, spike, stuck-value and
density-inversion checks [1]: temperature must lie in −2.5 to 40 °C and salinity in 2 to 41, spikes above 6 °C or 0.9
(above 500 dbar) are bad, and so are density inversions above 0.03 kg/m³ [1]. Copernicus adds oxygen tests [6]: a
regional range from WOA18 (with the lower limit fixed at −5 µmol/kg so that deoxygenation is not masked), a spike test
(50 µmol/kg above 500 dbar at < 2 dbar resolution, 80 at < 5 dbar, 25 below 500 dbar), and a surface saturation test
(150 % maximum, 180 % in the Baltic and coastal waters; 50 % minimum in the open ocean). A surface value too low is
flagged 3 (sensor biased low); one too high is flagged 4 (biofouling) [6]. Our reasoning: a slow drift of a few percent
stays within all these limits.

**BGC-Argo adds six variables, and their raw values are not science-ready.** The recommended set is oxygen, nitrate, pH,
chlorophyll fluorescence, optical backscatter and downwelling light [2]. Raw (`R`) BGC data can carry large initial
offsets that cannot be known before deployment; delayed-mode checks should start after 5–10 cycles and be revisited
every year [2]. Copernicus therefore checks that raw real-time oxygen and nitrate from floats and **gliders** are
flagged 3, "potentially correctable" [6]. After adjustment, 56 Southern Ocean floats matched ship data within 20 km to 1
± 1 % for oxygen, 0.5 ± 0.5 µmol/kg for nitrate and 0.005 ± 0.007 for pH [4]. Nitrate and pH returned about 90 % good
data; nitrate sensors failed mainly by biofouling [4].

**Oxygen optodes drift in storage and need an in-air reference.** Optodes sense the partial pressure of O₂ through a
membrane, with a response time of 5–100 s [2]. Stored in air they lose about 5 % of their sensitivity per year;
deployed, the fleet drifts within ±0.5 % per year, which still adds up to several percent over a float's life, above the
0.5 % target [3]. The remedy is to measure air at each surfacing, with the optode on a stick: air is a known reference,
so the gain can be corrected profile by profile [2, 3], allowing for water splashed onto the sensor ("carry-over") [3].
Without such a reference, biases exceed 20 hPa (> 10 % saturation, > 20–30 µmol/kg); with it, they fall to about 1 hPa
(0.5 %, 1.0–1.5 µmol/kg) [2]. Even delayed-mode Argo oxygen keeps a residual bias: against Winkler bottles at 1000–1900
m, optodes read 0.7 to 6.2 µmol/kg low, depending on the sensor model and on the data centre that adjusted them [5]. The
chemistry of oxygen is in [oxygen](../biogeochemistry/oxygen.md).

**Chlorophyll fluorescence is a proxy, biased twice.** First, in daylight phytoplankton protect themselves and fluoresce
less near the surface (non-photochemical quenching, NPQ), so raw daytime surface values are too low [2, 4]. Second, the
factory calibration of the common fluorometer overestimates chlorophyll by a factor of 2 on average, and by a factor of
about 6 in the Southern Ocean (Roesler et al. 2017, as cited in [4]). Adjusted files divide by 2 and correct NPQ, but
regional physiology remains: raw uncertainties can reach ±300 %, reduced to max(0.12 mg/m³, ±40 %) with local pigment
samples [2]. What chlorophyll means is in [phytoplankton](../biogeochemistry/phytoplankton.md).

**Ship CTDs and bottles are the reference.** Winkler titration of bottle samples is accurate to about 0.1 % (±0.3
µmol/kg) [5]. CTD oxygen sensors are calibrated against these bottles, and after quality control their median bias below
1000 m is only 0.25 µmol/kg [5]. Archives are less clean: a global QC of 1920–2023 oxygen data flagged 5.2 % of adjusted
Argo, 12.0 % of bottle and 80.2 % of CTD oxygen measurements, the CTDs largely for stuck values (Table 2) [5].

**Moorings and coastal stations fail quietly.** Pressure slows biofouling, which is why deep profiles help floats [2];
fixed sensors near the surface stay there for months. A fouled oxygen sensor reads high, and fouled optics lose light
[4, 6]. Mooring optodes can also sit at a constant offset (about −3 hPa at zero oxygen, between laboratory and in situ
references, for four tropical Atlantic optodes, for unknown reasons) [3]. **A real case from our work**: in 2026 the
oxygen sensors of two Romanian Black Sea moorings dropped to zero while keeping flags 1–2; the failure was found by
comparing with a model. Zero oxygen is a real value below the oxic layer of the anoxic Black Sea [13], and the lower
range limit is −5 µmol/kg [6], so range tests cannot catch it.

**Satellites see the surface, each in its own way.** Products come in levels: L2 is a geophysical variable at native
resolution along the swath, L3 is aggregated onto a grid over a time window (with gaps), and L4 is a gap-free analysis
[9, 11]. Product identifiers are in [CMEMS](../../../datasets/cmems.md).

| Variable | What the satellite sees | Main errors |
| -------- | ----------------------- | ----------- |
| **SST** | Infrared (10–12 µm) sees the skin, the top 10–20 µm; microwave (6–11 GHz) sees about the subskin, under a skin layer < 1 mm [10] | Infrared is blind under clouds; microwave sees through clouds at coarser resolution [9]. Calm sunny days warm the upper layer by up to 5 K [10] |
| **Ocean colour** | Water-leaving radiance, < 10 % of the signal at the top of the atmosphere [11] | Atmospheric correction, clouds, sun glint; GCOS asks 5 % on radiance and 30 % on chlorophyll; 35 % is the usual quoted requirement [11] |
| **Sea level** | Along-track anomalies about every 7 km, then mapped [8] | Measurement error 2–4 cm; mapping smooths small scales [8]. Reference levels are in [circulation](../physics/circulation.md) |
| **Salinity (SMOS, SMAP)** | L-band (1.4 GHz) brightness, from the top centimetre; footprint about 40 km [12] | 0.15–0.25 RMSD against in situ for 2-week to monthly maps far from coasts; worse near land, in cold water and under radio interference [12] |

**SST has several depths.** GHRSST separates the skin (infrared), the subskin (microwave), the SST at depth (ships and
buoys, upper few metres) and the foundation SST at the base of the diurnal thermocline, never observed directly by
satellites [10]. Each L2P pixel carries a bias and error estimate and the wind speed, to drop pixels likely affected by
diurnal warming [9]. L4 analyses correct inputs for skin, diurnal and sensor biases with in situ data, then merge the
last 24 h [9]: an L4 pixel under a cloud is an analysis, not a measurement.

**Representativeness error is largest where the ocean is most energetic.** For sea level on a 1/3° grid, RE reaches 6–10
cm in boundary currents and 5–6 cm along the Antarctic Circumpolar Current; even in quiet regions it is comparable to
the altimeter measurement error, and it shrinks as model resolution grows [8]. When observations are denser than
the grid (along-track altimetry), average them into one **super-observation** per cell, which removes much of the RE
[8]. When the footprint is coarser than the grid (25 km microwave SST, 7 km altimetry), average the model over the
footprint instead [8]. Sparse platforms such as floats and moorings cannot be averaged, so their RE must be counted in
the error bars [8].

---

## 2. Across regions

**Coverage and errors differ strongly between regions.** Fixed platforms cluster in the Northern Hemisphere along
European and North American coasts. The Black Sea lacks both underway and fixed platforms, Arctic data come mostly from
cruises released too late for real time, and the deep Mediterranean is poorly sampled [7]. Biogeochemical data are
scarce everywhere [7]. Plausible ranges are regional: Argo restricts temperature to 10–40 °C in the Mediterranean and
21–40 °C in the Red Sea [1], and Copernicus allows 180 % oxygen saturation in the Baltic [6]. In the Black Sea only
comparisons reveal a sensor stuck at zero (§ 1, [Black Sea](../regions/black-sea.md)). Satellite salinity degrades
towards land: the SMOS–Argo RMSD is 0.22 more than 800 km from the coast, 0.33 at 150–800 km and 0.5 within 150 km [12].
Radio interference hits Asian coasts, the Bay of Bengal, the Arabian Sea and the Mediterranean [12]. The salinity signal
is 3.5 times weaker at 0 °C than at 30 °C (−0.2 against −0.7 K per unit of salinity), and SMOS reads 0.2–0.4 too salty
in the Southern Ocean and north of 40° N [12]. Sun glint and haze have left long gaps in ocean colour over the Arabian
and Red seas [11], and Southern Ocean fluorometers overestimate chlorophyll three times more than the global factor [4].

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Per-platform share of the squared error** | Which platforms dominate a score | Compute $\sum_{i \in p}(m_i - o_i)^2 / \sum_i (m_i - o_i)^2$ for each platform $p$ (float, mooring, glider, ship). Our reasoning: one platform far above its share of data points suggests a sensor problem, not a model problem. See [metrics](../../evaluation/metrics.md) | No figure of this exact diagnostic in the sources read. [Gouretski et al. 2024, Fig. 11](https://essd.copernicus.org/articles/16/5503/2024/): the same idea applied to QC: percent of data flagged by each check for bottles, CTDs and Argo |
| **Model–observation scatter by platform** | Bias and spread of each platform type | One panel or colour per platform, 1:1 line. Our reasoning: a cloud parallel to the 1:1 line is an offset; a cloud on the axis is a dead sensor | [Johnson et al. 2017, Fig. 8](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2017JC012838): float oxygen, nitrate and pH against ship data within 20 km, all depths and below 300 m |
| **Flags against values** | Whether flags separate good and bad data | Histogram or scatter of values coloured by flag. Good-flagged values at a physical limit (zero, saturation) are suspect | [Gouretski et al. 2024, Fig. 5](https://essd.copernicus.org/articles/16/5503/2024/): oxygen against maximum solubility by layer, with the supersaturation threshold used to flag outliers |
| **Time series per sensor** | Drift, steps, fouling, sudden death | Plot each sensor on a stable reference (deep isotherm, in-air value, a fixed depth). Smooth drift can be corrected; erratic jumps cannot [1] | [Argo QC manual, Fig. 1–2](https://archimer.ifremer.fr/doc/00228/33951/32470.pdf): an unstable salinity drift (bad) and a steady one (adjustable). [Bittig et al. 2018, Fig. 7](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2017.00429/full): optode sensitivity loss against time since calibration |
| **Collocation with a reference** | Residual bias of adjusted data | Pair each profile with bottle data within a distance and time window; plot the median offset against the window size [5] | [Gouretski et al. 2024, Fig. 16](https://essd.copernicus.org/articles/16/5503/2024/): Argo–Winkler oxygen bias against the time window of the collocation |
| **Two independent models at one point** | Whether a misfit comes from the observation | If two models with different physics and forcing agree with each other but not with the observation, suspect the observation (our lab practice; a model comparison revealed the Black Sea moorings, § 1) | No published figure in the sources read |
| **Representation-error map** | Where a point misfit is expected even for a perfect model | Compare the model–observation RMSD with the RE map; misfits below the RE are not model errors [8] | [Oke and Sakov 2008, Fig. 7](https://www.cmar.csiro.au/staff/oke/pubs/Oke_and_Sakov_2008.pdf): RE of sea level on a 1/3° grid, largest in the Gulf Stream and the ACC |
| **Satellite minus in situ, mapped** | Satellite biases with region and distance to coast | Map the mean and standard deviation of the match-up differences [12] | [Reul et al. 2020, Fig. 13](https://archimer.ifremer.fr/doc/00615/72750/71894.pdf): SMOS L3 against Argo salinity, scatter and maps of the mean and spread of the differences |

---

## 4. Pitfalls

- **Raw instead of adjusted**: in `R` mode `DOXY` can be off by > 10 % of saturation and `CHLA` by a factor 2 [2, 4].
  Even adjusted optodes read up to 6.2 µmol/kg low at depth [5]: not a model trend.
- **A good flag is not a good value**: a sensor stuck at a plausible value keeps flags 1–2 (Black Sea moorings, § 1).
- **Chlorophyll from fluorescence**: daytime surface quenching and the factor 2 (6 in the Southern Ocean) calibration
  bias distort raw values [4]. Compare night profiles or adjusted values.
- **Skin against bulk**: skin SST differs from subskin and depth SST [10]. Drop calm daytime pixels [9], and check
  whether an L4 used the model you evaluate.
- **Representativeness**: in eddy-rich regions a perfect model can miss a point value by more than its error [8].
- **Uneven sampling**: platforms cluster on a few coasts [7]; report counts per platform and region.

---

## 5. Sources

[1] Wong, A., Keeley, R., Carval, T., et al. (2025). Argo quality control manual for CTD and trajectory data,
version 3.9. https://doi.org/10.13155/33951 (accessed 2026-12-01)

[2] Bittig, H. C., Maurer, T. L., Plant, J. N., et al. (2019). A BGC-Argo guide: Planning, deployment, data handling
and usage. Frontiers in Marine Science, 6, 502. https://doi.org/10.3389/fmars.2019.00502

[3] Bittig, H. C., Körtzinger, A., Neill, C., et al. (2018). Oxygen optode sensors: Principle, characterization,
calibration, and application in the ocean. Frontiers in Marine Science, 4, 429. https://doi.org/10.3389/fmars.2017.00429

[4] Johnson, K. S., Plant, J. N., Coletti, L. J., et al. (2017). Biogeochemical sensor performance in the SOCCOM
profiling float array. Journal of Geophysical Research: Oceans, 122, 6416–6436. https://doi.org/10.1002/2017JC012838

[5] Gouretski, V., Cheng, L., Du, J., et al. (2024). A consistent ocean oxygen profile dataset with new quality control
and bias assessment. Earth System Science Data, 16, 5503–5530. https://doi.org/10.5194/essd-16-5503-2024

[6] Copernicus Marine In Situ TAC BGC quality control group (2026). Real time quality control of biogeochemical
measurements within Copernicus Marine In Situ TAC, version 4.1. https://doi.org/10.13155/75704 (accessed 2026-12-01)

[7] Wehde, H., von Schuckmann, K., Pouliquen, S., et al. (2026). Quality information document for In Situ products
INSITU_*_PHYBGCWAV_DISCRETE_MYNRT_013_030–036, issue 2.6.
https://documentation.marine.copernicus.eu/QUID/CMEMS-INS-QUID-013-030-036.pdf (accessed 2026-12-01)

[8] Oke, P. R., & Sakov, P. (2008). Representation error of oceanic observations for data assimilation. Journal of
Atmospheric and Oceanic Technology, 25(6), 1004–1017. https://doi.org/10.1175/2007JTECHO558.1

[9] Donlon, C. J., Casey, K. S., Robinson, I. S., et al. (2009). The GODAE High-Resolution Sea Surface Temperature
Pilot Project. Oceanography, 22(3), 34–45. https://doi.org/10.5670/oceanog.2009.64

[10] CERSAT, Ifremer. Defining sea surface temperature (GHRSST definitions).
https://cersat.ifremer.fr/Thematics/Sea-Surface-Temperature/Defining-sea-surface-temperature (accessed 2026-12-01)

[11] Groom, S., Sathyendranath, S., Ban, Y., et al. (2019). Satellite ocean colour: Current status and future
perspective. Frontiers in Marine Science, 6, 485. https://doi.org/10.3389/fmars.2019.00485

[12] Reul, N., Grodsky, S. A., Arias, M., et al. (2020). Sea surface salinity estimates from spaceborne L-band
radiometers: An overview of the first decade of observation (2010–2019). Remote Sensing of Environment, 242, 111769.
https://doi.org/10.1016/j.rse.2020.111769

[13] Konovalov, S. K., Murray, J. W., & Luther, G. W., III (2005). Basic processes of Black Sea biogeochemistry.
Oceanography, 18(2), 24–35. https://doi.org/10.5670/oceanog.2005.39
