# Variability

**Last checked: 2026-12-01** · 12 sources

## In short

Ocean variability is how the ocean departs from its mean state, on time scales from days to centuries. Its spectrum is
continuous and "red": the variance grows towards long periods [3, 5]. To study it, the mean seasonal cycle of a 30-year
climatology is subtracted from the data, which leaves anomalies; the current WMO standard normal is 1991–2020, the
latest 30-year period ending in a year ending in 0 [2]. The remaining signal mixes interannual modes, decadal
variability and a forced warming trend, to be separated before any interpretation [1, 5]. The number to remember: from
1850–1900 to 2011–2020, the global ocean surface warmed by 0.88 [0.68–1.01] °C, and 0.60 °C of this warming came after
1980 [1].

---

## 1. Theory

**Other files own the modes and the processes.** The modes are in [El Niño](../../phenomena/el-nino.md), the [Indian
Ocean dipole](../../phenomena/indian-ocean-dipole.md), the [North Atlantic
Oscillation](../../phenomena/north-atlantic-oscillation.md), the [AMOC](../../phenomena/amoc.md) and [marine
heatwaves](../../phenomena/marine-heatwaves.md); the seasonal mixed layer is in [stratification](stratification.md), and
figure types in [diagnostics](../evaluation/diagnostics.md). This file explains how the time scales are separated, and
what each one says.

**The spectrum is continuous, from weather to ice ages.** Climate records have variance at every frequency from about 1
cycle per month to 1 cycle per 10⁶ years, and more variance at lower frequencies [3]. The bands used in practice:

| Band | Typical period | Example |
| ---- | -------------- | ------- |
| Synoptic weather | 3–10 days | storms that drive surface heat fluxes [5] |
| Seasonal | 1 year | Northern Hemisphere SST peaks in August, is lowest in February [8] |
| Interannual | 2.5–8 years | ENSO, the leading EOF of global SST anomalies (19 % of their variance) [5] |
| Decadal | ~20 and ~50 years (debated) | Pacific Decadal Oscillation (PDO) [5] |
| Multidecadal | ~65–80 years | Atlantic Multidecadal Oscillation (AMO) [5] |
| Trend | the whole record | warming, sea level rise [1] |

**The seasonal cycle is the largest signal, and it is not fixed.** The SST seasonal amplitude (warmest month minus
coldest) averaged 4.2 °C over the global ocean in 1983–1992. It grew by 3.9 ± 1.6 % from 1983 to 2022, and by up to 10 %
in the northern subpolar gyres, mainly because greenhouse gases made the mixed layer shallower [8].

**A climatology is a 30-year average, updated every 10 years.** WMO's *climatological standard normals* are the averages
over 1981–2010, 1991–2020, and so forth; 1961–1990 is kept as the *reference normal* for long-term climate change [2].
The 30-year length is historical: only 30 years of data existed when the rule was made [2]. A monthly normal needs data
in at least 80 % of the years (24 of 30); WMO dropped the older rule against 3 or more consecutive missing years, which
brought no benefit [2]. Normals serve two purposes that now conflict: a recent normal predicts current conditions
better, a fixed one is a stable benchmark for anomaly datasets. WMO therefore keeps both [2].

**Climatologists work in anomalies.** An anomaly is the departure from the long-term mean of the same calendar month (or
day) at the same place [5, 6]:

$$x'(t) = x(t) - \bar{x}_{m(t)}, \qquad \bar{x}_{m} = \frac{1}{N}\sum_{y=1}^{N} x(y, m)$$

It removes the seasonal cycle, which would otherwise dominate the variance and every correlation, and it puts places
with very different means on the same scale. Normals are the benchmark of anomaly datasets such as global mean
temperatures [2].

**The ocean turns white-noise weather into red-noise climate.** In Hasselmann's stochastic climate model, a slow system
(the ocean) integrates the random forcing of a fast one (the atmosphere) [3]. For the SST anomaly $T'$ of a mixed layer
of fixed depth $h$, keeping only the surface heat-flux term $Q'$ ([air–sea
interaction](../../atmosphere/physics/air-sea-interaction.md)) of the mixed-layer heat budget [5, Eq. 1] and adding a
linear feedback $\lambda$ [4, Eq. 1.7] gives (written for this file), with the SST spectrum $G$ of [4, Eq. 4.1]:

$$\frac{dT'}{dt} = \frac{Q'(t)}{\rho c_p h} - \lambda T', \qquad G(\omega) = \frac{F(0)}{(\rho c_p h)^2\,(\omega^2 + \lambda^2)}$$

The heat-flux spectrum $F$ is white from a few weeks to a few years; the SST spectrum $G$ falls as $\omega^{-2}$ above
$\lambda$ and flattens below it [4]. Without feedback the variance would grow without limit, as in Brownian motion [3].
Observations give $1/\lambda$ of the order of 6 months for mid-latitude SST; the spectrum at Ocean Weather Station India
(1949–1964) fits $h = 100$ m and $1/\lambda = 4.5$ months [4]. This first-order autoregressive (AR(1)) process makes no
spectral peak, only more low-frequency variance. It is the standard *null hypothesis* for SST variability in middle and
high latitudes [5].

**Memory grows with the mixed-layer depth, and limits predictability.** Under the same forcing, a 50 m mixed layer
fluctuates over a few years and a 500 m one over decades [5]. Winter anomalies stored below the summer mixed layer can
return the next winter (*re-emergence*); upwelling, entrainment and advection also shape SST variability [5]. For a
stationary climate, Hasselmann's skill parameter (signal over signal plus noise) is limited to about 0.5 [3].
Persistence is the first forecast a model must beat; scores are in [metrics](../../evaluation/metrics.md).

**Interannual and decadal modes.** ENSO's principal component correlates at 0.93 with the Niño 3.4 index; the Indian
Ocean has a basin-wide and a dipole mode, the Atlantic a Niño and a meridional mode [5]. The PDO, the leading EOF of
North Pacific SST once the global mean is removed, explains 25 % of its monthly variance. One sign can last two decades
(1947–1976, 1977–1998), yet some studies cannot distinguish it from an AR(1) process [5]. The AMO index contains part of
the forced warming, so its "natural" phase depends on how the trend is removed [5]. On annual to decadal time scales,
heat redistribution by the circulation dominates the pattern of ocean temperature changes, and ocean dynamics dominates
regional sea level [1].

**The forced trend.** The ocean stored 91 % of the energy gained by the climate system in 1971–2018, 56 % in the upper
700 m alone; its heat content rose by 0.396 [0.329–0.463] YJ (1 YJ = 10²⁴ J) [1]. Global mean sea level rose by 0.20
[0.15–0.25] m over 1901–2018, at 2.3 mm/yr over 1971–2018 and 3.7 mm/yr over 2006–2018 [1]. Since the 1950s the Indian
Ocean, the western equatorial Pacific and the western boundary currents warmed faster than the global mean; the Southern
Ocean, the eastern equatorial Pacific and the North Atlantic warmed more slowly or cooled slightly [1].

**Deseasonalising and detrending are choices, and each one leaves a fingerprint.**

| Step | Common methods | What it does |
| ---- | -------------- | ------------ |
| Remove the seasonal cycle | subtract the monthly climatology [6]; X-11 seasonal adjustment [10, 11] | leaves anomalies; X-11 also gives a smooth trend |
| Remove the trend | least-squares fit with a modified Mann–Kendall test [9]; Sen slope with a Mann–Kendall test [10]; subtract the global mean or a model estimate of the forced signal [5] | separates natural modes from forced change |
| Filter | running means; 24-month low-pass [10] | isolates a band of periods |
| Standardise | divide each point by its standard deviation [9] | gives every region the same weight in an EOF |

**EOFs find dominant patterns, not physical modes.** EOF analysis splits an anomaly field into orthogonal spatial
patterns (EOFs) and uncorrelated time series (PCs) of decreasing variance; grid points are weighted by
$\sqrt{\cos\varphi}$ for the area of the cells [6]. North's rule gives the error of an eigenvalue, $\delta\lambda_k
\approx \lambda_k\sqrt{2/n^*}$: EOFs with overlapping eigenvalues are mixed arbitrarily [6]. The effective sample size
$n^* = n\,[1 + 2\sum_{k=1}^{n-1}(1 - k/n)\,\rho(k)]^{-1}$, with $\rho$ the autocorrelation, is much smaller than $n$ for
red noise [6].

---

## 2. Across regions

**An enclosed sea such as the Black Sea has a strong seasonal cycle and warms fast.** Its basin-mean SST goes from about
7 °C in February–March to about 25 °C in July–August, a range of about 17 °C [9]; for scale, the warmest-minus-
coldest-month amplitude averaged over the global ocean is 4.2 °C, from other datasets and years [8]. Over 1982–2024 the
Black Sea warmed by 0.056 ± 0.003 °C/yr (about 2.4 °C), the highest rate of the European seas [10]; the global mean SST
rose by 0.012 ± 0.001 °C/yr over the same years [11]. Both use X-11 and a Sen slope, but on different satellite
products, so compare them only roughly. The Black Sea 2024 mean, 17.2 °C, was 1.8 °C above the 1991–2020 normal of 15.4
°C [10]. Its non-seasonal SST variability is basin-wide: the first EOF explains 77.1 % of it [9]. Details are in [Black
Sea](../regions/black-sea.md).

**The open ocean differs from region to region.** The standard deviation of monthly SST anomalies is about 0.3–0.5 °C in
the tropical basins, 0.75–1 °C in the extratropical basins, and above 1.5 °C in the equatorial Pacific upwelling, the
Kuroshio, the Gulf Stream and the Southern Ocean south of Africa [5]. It peaks where upwelling cools the mean SST in the
tropics, and at fronts in the extratropics [5]. The same heat-flux anomaly changes SST less where the mixed layer is
deep [5].

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Climatology and seasonal range map** | The mean seasonal cycle and its amplitude | Compute it over a named 30-year normal [2]. The range is the warmest month minus the coldest [8] | [IRI Map Room, annual cycle range](https://iridl.ldeo.columbia.edu/maproom/Global/Ocean_Temp/Annual_Cycle_Range.html): the annual range of monthly mean SST in the 1991–2020 OISST v2.1 climatology |
| **Area-averaged anomaly time series** | Interannual variability and trend in one curve | State the baseline. Show a low-pass curve and a trend with its 95 % interval [10] | [Copernicus Marine OMI, Black Sea SST](https://marine.copernicus.eu/access-data/ocean-monitoring-indicators/black-sea-surface-temperature-time-series-and-trend): monthly and 24-month filtered SST anomalies with a Sen trend |
| **Trend map with significance** | Where the warming is fast or slow | Mask or hatch the points that fail a test that accounts for autocorrelation (e.g. modified Mann–Kendall) [9] | [Mohamed et al. 2022, Fig. 3](https://www.mdpi.com/2072-4292/14/10/2383): climatological mean, trend and uncertainty of Black Sea SST, 1982–2020 |
| **Hovmöller diagram** | Propagation: a time–longitude (or time–latitude) section of anomalies | Sloping bands mean propagation, vertical bands mean a standing signal | [NOAA CPC ENSO update](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/lanina/enso_evolution-status-fcsts-web.pdf), slide 4: time–longitude section of relative SST anomalies (5° N–5° S) across the Pacific since January of the current year (the file is replaced at each update) |
| **Power spectrum against red noise** | Which periods stand out from an AR(1) background | Fit the lag-1 autocorrelation $\alpha$, plot $P_k = (1-\alpha^2)/(1+\alpha^2-2\alpha\cos(2\pi k/N))$ and its 95 % level [7] | [Torrence & Compo 1998, Fig. 3](https://paos.colorado.edu/research/wavelets/bams_79_01_0061.pdf): Niño 3 SST spectrum, with ENSO peaks at 2–8 years above a red-noise background with $\alpha = 0.72$ |
| **EOFs and principal components** | Dominant spatial patterns and their time series | Check the eigenvalue spectrum and North's error bars before interpreting EOF 2 and beyond [6] | [Hannachi et al. 2007, Fig. 1–3](https://doi.org/10.1002/joc.1499): eigenvalue spectrum with errors, first two EOFs and PCs of winter sea-level pressure |
| **Lagged autocorrelation** | Persistence and memory | Fit $e^{-\lambda\tau}$: the e-folding lag estimates $1/\lambda$ [4]. Winter-to-winter persistence longer than this decay points to re-emergence [5] | [Frankignoul & Hasselmann 1977, Fig. 7](https://doi.org/10.3402/tellusa.v29i4.11362): lagged correlation and structure function of North Pacific SST anomalies, against the model with $1/\lambda = 0.75$ yr |
| **Ocean heat content time series** | The long-term energy uptake, below the surface noise | Compare layers (0–700 m and 0–2000 m) and products. Sparse Southern Ocean data before 2005 may have led to an underestimate of the increase since 1971 (limited evidence) [1] | [NOAA NCEI global ocean heat content](https://www.ncei.noaa.gov/access/global-ocean-heat-content/): heat content of the 0–700 m and 0–2000 m layers since 1955 |

---

## 4. Pitfalls

- **The baseline changes the anomaly**: the Black Sea indicator is shown against 1993–2014 on its web page (an older
  1993–2022 edition) and against 1991–2020 in the 1982–2024 product [10]. State the reference period; put all datasets
  on the same one [2].
- **A fixed baseline in a warming ocean**: anomalies against an old normal grow with the trend. NOAA now defines ENSO
  with a relative index, Niño 3.4 anomalies minus the 20° S–20° N tropical mean [12].
- **Short climatologies are noisy**: a few years of a model run keep part of the interannual signal; WMO uses 30 [2].
- **The seasonal cycle itself changes**: its amplitude grew by 3.9 % in 40 years [8]. A fixed climatology leaves a
  seasonal residual in the anomalies of a long or future period.
- **Red noise looks like oscillations**: an AR(1) process produces long excursions without any periodicity [3, 5]. Test
  a spectral peak against a fitted red-noise spectrum, not against white noise [7].
- **Autocorrelation inflates significance**: monthly anomalies are not independent. Use the effective sample size $n^*$
  [6], or a test that accounts for autocorrelation [9], for correlations and trends.
- **Trends depend on the window**: a trend over a few decades depends on its first and last years, especially when they
  fall on strong El Niño years such as 1997–1998 or 2015–2016, which are peaks of the global SST series [11]. State the
  period, and compare trends only over the same years and with the same method [10, 11].
- **EOFs**: a trend left in the data spreads over several PCs, so remove it or say so [6]. EOFs depend on the size and
  shape of the domain, and orthogonality forces patterns that change sign [6].
- **Model variability against observations**: a free model run has its own phase of internal variability. Observed
  regional SST trends agree with CMIP6 models only once internal variability is included [1]. Compare statistics
  (variance, spectra, EOFs) rather than year-by-year anomalies, unless the run is constrained by observations.

---

## 5. Sources

[1] Fox-Kemper, B., Hewitt, H. T., Xiao, C., et al. (2021). Ocean, cryosphere and sea level change. In Climate Change 2021: The Physical
Science Basis. Contribution of Working Group I to the Sixth Assessment Report of the IPCC (pp. 1211–1362). Cambridge
University Press. https://doi.org/10.1017/9781009157896.011

[2] World Meteorological Organization (2017). WMO Guidelines on the Calculation of Climate Normals (WMO-No. 1203).
Geneva: WMO. https://library.wmo.int/idurl/4/55797 (accessed 2026-12-01)

[3] Hasselmann, K. (1976). Stochastic climate models. Part I. Theory. Tellus, 28(6), 473–485.
https://doi.org/10.3402/tellusa.v28i6.11316

[4] Frankignoul, C., & Hasselmann, K. (1977). Stochastic climate models, Part II. Application to sea-surface
temperature anomalies and thermocline variability. Tellus, 29(4), 289–305.
https://doi.org/10.3402/tellusa.v29i4.11362

[5] Deser, C., Alexander, M. A., Xie, S.-P., et al. (2010). Sea surface temperature variability: Patterns
and mechanisms. Annual Review of Marine Science, 2, 115–143. https://doi.org/10.1146/annurev-marine-120408-151453

[6] Hannachi, A., Jolliffe, I. T., & Stephenson, D. B. (2007). Empirical orthogonal functions and related techniques
in atmospheric science: A review. International Journal of Climatology, 27(9), 1119–1152.
https://doi.org/10.1002/joc.1499

[7] Torrence, C., & Compo, G. P. (1998). A practical guide to wavelet analysis. Bulletin of the American
Meteorological Society, 79(1), 61–78. https://doi.org/10.1175/1520-0477(1998)079<0061:APGTWA>2.0.CO;2

[8] Liu, F., Song, F., & Luo, Y. (2024). Human-induced intensified seasonal cycle of sea surface temperature. Nature
Communications, 15, 3948. https://doi.org/10.1038/s41467-024-48381-3

[9] Mohamed, B., Ibrahim, O., & Nagy, H. (2022). Sea surface temperature variability and marine heatwaves in the
Black Sea. Remote Sensing, 14(10), 2383. https://doi.org/10.3390/rs14102383

[10] Copernicus Marine Service. Black Sea surface temperature time series and trend from observations reprocessing
(BLKSEA_OMI_TEMPSAL_sst_area_averaged_anomalies and BLKSEA_OMI_TEMPSAL_sst_trend), 1982–2024.
https://doi.org/10.48670/moi-00217 and https://doi.org/10.48670/moi-00218 (accessed 2026-12-01)

[11] Copernicus Marine Service. Global ocean sea surface temperature time series and trend from observations
reprocessing (GLOBAL_OMI_TEMPSAL_sst_area_averaged_anomalies), 1982–2024. https://doi.org/10.48670/moi-00242
(accessed 2026-12-01)

[12] NOAA Climate Prediction Center. ENSO: Recent evolution, current status and predictions (update of 30 November
2026). https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/lanina/enso_evolution-status-fcsts-web.pdf
(accessed 2026-12-01)
