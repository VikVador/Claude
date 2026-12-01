# El Niño – Southern Oscillation (ENSO)

**Last checked: 2026-12-02** · 13 sources

## In short

ENSO is the irregular swing between warm (El Niño) and cold (La Niña) conditions in the tropical Pacific. It comes
from the coupling between sea surface temperature (SST), the trade winds and the depth of the thermocline [1, 2]. It
is the strongest year-to-year fluctuation of the global climate. Events recur every 2 to 7 years, usually peak near
the end of the calendar year, and change rainfall, temperature, fisheries and the carbon cycle far from the Pacific
[1, 2]. The number to remember is **±0.5 °C** on the 3-month running mean of the Niño 3.4 SST anomaly (5°N–5°S,
170°–120°W), held for at least 5 overlapping seasons. Since February 2026, NOAA applies it to a *relative* index from
which the mean anomaly of the tropics has been removed [6, 7].

---

## 1. Mechanism

**The mean state is a tilted, coupled system.** The trade winds pile warm water up in the western Pacific warm pool
(above 28 °C) and pull cold water up in the eastern "cold tongue". The east–west SST contrast drives a pressure
difference and the Walker circulation, which in turn drives the trades [1, 2]. The thermocline is deep in the west and
shallow in the east (see [circulation](../ocean/physics/circulation.md) and
[air–sea interaction](../atmosphere/physics/air-sea-interaction.md)).

**The Bjerknes feedback makes anomalies grow.** A warm anomaly in the east weakens the zonal SST gradient, which weakens
the trades, which deepens the eastern thermocline and reduces upwelling ([mixing](../ocean/physics/mixing.md)), which
warms the east further [1, 2]. Three positive feedbacks do this work: the thermocline feedback (upwelling of anomalously
warm subsurface water, strongest in the east), the zonal advective feedback (strongest in the centre) and the Ekman
feedback (less local upwelling) [2]. Thermal damping by surface heat fluxes, involving clouds and convection, opposes
them [2, 10]. The Bjerknes feedback peaks in late boreal summer and autumn and works the same way for La Niña [2].

**Waves carry the signal across the basin.** Westerly wind anomalies generate downwelling equatorial Kelvin waves, which
travel east in about 2 months, deepen the eastern thermocline and warm the surface [2]. The same winds generate Rossby
waves that travel west, reflect at the western boundary and come back as upwelling Kelvin waves. In the **delayed
oscillator**, this reflected signal is the delayed negative feedback that ends an event [1, 3]; the recharge oscillator
below contains it without an explicit wave delay [3].

**The recharge oscillator explains the slow memory.** Jin [3] reduced ENSO to two variables, the eastern SST anomaly
$T_E$ and the western (or zonal-mean) thermocline depth anomaly $h_W$:

$$\frac{dT_E}{dt} = R\,T_E + \gamma\,h_W, \qquad \frac{dh_W}{dt} = -r\,h_W - \alpha b\,T_E, \qquad R = \gamma b - c$$

$R$ is the net Bjerknes growth (thermocline feedback $\gamma b$ minus damping $c$); the term $-\alpha b\,T_E$ is the
Sverdrup transport that drains heat from the equatorial band during El Niño (**discharge**) and refills it during La
Niña (**recharge**) [3]. The model oscillates with a period robust in the range of 3–5 years; an example solution has
a period of 3.4 years, with the western thermocline minimum lagging the eastern SST maximum by about 6 months [3]. In
practice, a charged western heat content before boreal spring is a necessary, not sufficient, condition for an El Niño
[2].

**Westerly wind bursts trigger events.** Westerly wind events (WWEs) are weather-scale relaxations of the trades in
the western and central Pacific; they are not predictable beyond the weather prediction horizon [2]. Warmer SST
favours more WWEs, so the noise depends on the state (**multiplicative noise**), which adds to diversity and asymmetry
[2]. Whether ENSO is self-sustained or noise-driven is debated [1].

**ENSO is phase-locked to the seasons.** El Niño events usually start in boreal spring, grow in summer and autumn, peak
in boreal winter and decay quickly, often turning into La Niña [2, 4]. In 1950–1979 the monthly standard deviation of
Niño 3.4 SST was 1.06 °C in December and 0.52 °C in May [4]. The decay is helped by a southward shift of the westerly
anomalies in boreal winter [2]. Forecasts made in spring have less skill: the **spring predictability barrier** [2].

**No two events are alike (diversity).** The leading EOF of tropical Pacific SST is the classic eastern Pacific (EP)
pattern, with variability at 3–7 years; the second EOF, a zonal dipole, holds only 25 % of the variance of the first
and has quasi-biennial and decadal variability; their combination gives a continuum of "flavours" [2]. **EP** events
(1982/83, 1997/98) relax the thermocline tilt across the basin, rely on the thermocline feedback, discharge much heat
and often turn into La Niña. **Central Pacific (CP)** events (2004/05, 2009/10) rely more on the zonal advective
feedback, discharge little heat, end earlier and turn less often into La Niña; they have been more frequent since 1998
[2].

**El Niño and La Niña are not mirror images (asymmetry).** SST anomalies are positively skewed: strong El Niños are
larger than strong La Niñas [1, 2]. El Niño events typically last about one year [10], whereas La Niña conditions can
last up to 2–3 years [2]. La Niña events are also less diverse in pattern and less predictable [2]. Nonlinear
atmospheric convection and oceanic heat advection explain this asymmetry [2].

---

## 2. How it is measured

**ENSO is measured by SST anomalies in boxes along the equator** (anomalies:
[variability](../ocean/physics/variability.md)).

| Index | Definition | Read it as | Download |
| ----- | ---------- | ---------- | -------- |
| **Niño 3.4** | SST anomaly, 5°N–5°S, 170°–120°W [4, 9] | the reference ENSO index; close to the region of strongest coupling [4] | [CPC monthly Niño 3.4, ERSSTv6, centred base periods (input of the ONI)](https://www.cpc.ncep.noaa.gov/data/indices/detrend.nino34.ascii.txt); the older ERSSTv5 file (base 1991–2020) stops in June 2026 |
| **ONI** | 3-month running mean of ERSSTv6 Niño 3.4 anomalies; centred 30-year base periods updated every 5 years; El Niño (La Niña) when ≥ +0.5 °C (≤ −0.5 °C) for at least 5 consecutive overlapping seasons [6] | NOAA's legacy index of events, still updated [6, 7] | [CPC ONI table](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/oni/v6/), [text file](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt) |
| **Relative Niño 3.4 / RONI** | Niño 3.4 anomaly minus the mean SST anomaly of 20°N–20°S, rescaled to the variance of the original index; RONI is its 3-month running mean, base 1991–2020, same ±0.5 °C and 5-season rule [5, 7, 8] | NOAA's official index since 1 February 2026 [7]; removes the warming trend from the classification [5] | [CPC RONI table](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/), [RONI file](https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt), [monthly relative Niño 3.4](https://www.cpc.ncep.noaa.gov/data/indices/Rnino34.ascii.txt) |
| **Niño 1+2** | SST anomaly, 0–10°S, 90°–80°W [9] | coastal El Niño off Peru and Ecuador | [PSL file (ERSSTv6, base 1981–2010)](https://psl.noaa.gov/data/correlation/nina1.anom.data) |
| **Niño 3** | SST anomaly, 5°N–5°S, 150°–90°W [4, 9] | the cold tongue; EP events | [PSL file](https://psl.noaa.gov/data/correlation/nina3.anom.data) |
| **Niño 4** | SST anomaly, 5°N–5°S, 160°E–150°W [9] | the edge of the warm pool; CP events | [PSL file](https://psl.noaa.gov/data/correlation/nina4.anom.data) |
| **SOI** | standardised Tahiti minus standardised Darwin sea-level pressure, divided by the standard deviation of the difference [13] | the atmospheric half; negative during El Niño [1]; noisy, smooth it before use [4] | [CPC SOI](https://www.cpc.ncep.noaa.gov/data/indices/soi) |

**Thresholds differ, so always state them [4].** Trenberth [4] proposed 5-month running means of Niño 3.4 above +0.4 °C
for at least 6 months (El Niño in 31 % and La Niña in 23 % of the months of 1950–1997). The Australian Bureau of
Meteorology uses ±0.8 °C [5]; the CLIVAR package uses the December value of a 5-month triangular mean beyond ±0.75
standard deviations [10].

**Why a relative index.** With an old or lagged base period, the warming trend inflates El Niños and shrinks La Niñas;
with the RONI, past events are classified almost the same whatever the base period [5]. The tropical mean SST also sets
the temperature of the free troposphere, so the relative index tracks deep convection better [5]. The gap is large: for
August–October 2026 the ONI is 2.5 °C and the RONI 2.0 °C; for November–January 2023/24, 2.0 °C against 1.4 °C [6, 8].

---

## 3. Impacts and teleconnections

**The tropical Pacific responds first and most consistently.** During El Niño, convection and rain move from the warm
pool to the central and eastern Pacific, which reorganises the Walker circulation and changes temperature and rain over
the whole globe [1, 2, 10]. Australia and Indonesia tend to get drought; the central Pacific islands and the west coast
of South America get heavy rain [1]. La Niña impacts are roughly opposite but weaker [1]. A major Atlantic hurricane is
3 times more likely to strike the United States in a La Niña year than in an El Niño year [1].

**Pacific biogeochemistry and fisheries.** During El Niño, upwelling weakens, so primary production drops in the
tropical Pacific (about 10 % of the world ocean's production) and its outgassing of about 1 billion tonnes of carbon
per year is suppressed; later, droughts and fires on land release carbon [1] (see
[primary production](../ocean/biogeochemistry/primary-production.md)). The Peruvian anchovy catch (over 12 million
tonnes in the early 1970s) collapsed in the 1972–73 El Niño after a decade of overfishing and stayed an order of
magnitude lower for 20 years [1]. During 1997–98, 16 % of the world's reef-building corals died [1].

**Europe and the Mediterranean: weak, seasonal and debated.** Correlations with European climate are weak and
inconclusive; composites and models show a more consistent signal: a negative North Atlantic Oscillation and a cold
northern Europe in **late** winter of El Niño years, carried through the stratosphere, worth several tens of percent
of the year-to-year variability [12]. It is not stationary and not linear: the strongest El Niños give a different
pattern [12]. The sources read here show no robust signal in the Mediterranean or the Black Sea; see
[NAO](north-atlantic-oscillation.md), [Black Sea ocean](../ocean/regions/black-sea.md) and
[Black Sea atmosphere](../atmosphere/regions/black-sea.md).

---

## 4. Does a model reproduce it?

**Check the mean state first.** Most coupled models have a **cold tongue bias**: the equatorial cold tongue is too cold
and extends too far west. The trades are shifted west, the western equator is too dry and the ITCZ too symmetric
(**double ITCZ**) [10]. These biases change the ENSO feedbacks, pattern and teleconnections, and the mean state is
better constrained by observations than ENSO itself [10].

**The CLIVAR 2020 ENSO metrics package is the community benchmark.** Its 24 metrics (performance, teleconnections,
processes) use monthly, linearly detrended anomalies; each is an RMSE or a relative error in % [10]. From CMIP5 (46
models) to CMIP6 (42), 8 metrics improved (mostly seasonality and teleconnections) and 1 degraded; three of the four
key feedbacks still have a mean error of 50 %, and asymmetry more than 100 % [10]. Results on
[CMEC](https://cmec.llnl.gov/results/enso/), code in [ENSO_metrics](https://github.com/CLIVAR-PRP/ENSO_metrics); see
[metrics](../evaluation/metrics.md).

| Diagnostic | What a good model shows | How to read it | Example |
| ---------- | ----------------------- | -------------- | ------- |
| **Niño 3.4 time series**, correlation with observations | Irregular events every 2–7 years [1] | A free-running model cannot match the observed dates: compare statistics, not correlation. Correlation only makes sense for forecasts, hindcasts or runs nudged to observed winds | [CVDP, CMIP6 Niño 3.4 time series](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nino34.timeseries.summary.png): 8 CMIP6 large ensembles against ERSSTv5, 1900–2100 |
| **Amplitude** (std of Niño 3.4) | About 1 °C [10] | Relative difference in %; check it is right for the right reasons (feedbacks below) | [Planton et al. 2021, Fig. 2](https://repository.library.noaa.gov/view/noaa/29149/noaa_29149_DS1.pdf): portrait plot of all 24 metrics for 88 CMIP models |
| **Spectrum and period** | Broad peak between 1.3 and 8 years, most power at 3–7 years [2, 11] | Use ≥ 100 years: centennial spectra of one model still differ by a factor of 2 [11] | [CVDP, Niño 3.4 power spectra](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nino34.powspec.summary.png); [Wittenberg 2009, Fig. 2](https://www.gfdl.noaa.gov/bibliography/related_files/atw0901.pdf): spread of spectra for 20-, 100- and 500-year records |
| **Seasonal phase locking** | Std of Niño 3.4 largest in Nov–Jan, smallest in Mar–May [4, 10]; ratio NDJ/MAM ≈ 1.9 (computed for this file from the monthly values of [4], 1950–1979) | A flat curve means no phase locking; a wrong peak month shifts the impacts | [CVDP, monthly std of Niño 3.4](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nino34.monstddev.summary.png) |
| **Spatial pattern** (regression or composite of SST on Niño 3.4 in December) | Maximum in the central-eastern equatorial Pacific [10] | Zonal RMSE along 5°S–5°N; errors in this pattern are correlated (r = 0.6) with the cold tongue bias across models [10] | [Planton et al. 2021, Fig. 1](https://repository.library.noaa.gov/view/noaa/29149/noaa_29149_DS1.pdf): regression maps and zonal profiles of two models against observations |
| **Life cycle and duration** | Onset in spring, peak in winter, about one year above 0.25 of the peak [10] | Lagged regression of Niño 3.4 on its December value; count months above 0.25 | [CVDP, El Niño Hovmöller](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nino34.hov.elnino.summary.png): composite SST evolution along the equator |
| **Asymmetry and diversity** | Positive skewness of Niño 3.4; El Niño peaks spread in longitude, La Niña less [2, 10] | Skewness and inter-quartile range of the longitude of the event peaks; needs many events, hence long or ensemble runs [10] | [Timmermann et al. 2018, Fig. 2–3](https://hal.science/hal-01860629v1/file/El%20Ni%C3%B1o-Southern%20Oscillation%20Complexity.pdf): observed SST–thermocline phase diagram and EP/CP patterns |
| **Feedbacks** | Right strength of wind response to SST, thermocline response to wind, SST response to thermocline, and heat-flux damping [10] | Regression slopes, % error. Weak amplification plus weak damping can give a correct amplitude for the wrong reasons (about half of CMIP5) [10] | [Planton et al. 2021, Fig. 5](https://repository.library.noaa.gov/view/noaa/29149/noaa_29149_DS1.pdf): scatter plots of the three Bjerknes branches |
| **Teleconnections** | Correct DJF and JJA rain and temperature patterns, 60°S–60°N, equatorial Pacific masked [10] | Spatial RMSE of regression maps on Niño 3.4; better maps do not prove better processes [10] | [Planton et al. 2021, Fig. 4](https://repository.library.noaa.gov/view/noaa/29149/noaa_29149_DS1.pdf); [CVDP, DJF El Niño minus La Niña rain composite](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nino34.spatialcomp.pr.summary.djf1.png) |

**Record length matters as much as the metric.** In a 2000-year GFDL CM2.1 control run, a 200-year epoch of strong ENSO
can be followed a century later by a 200-year epoch of weak ENSO; sampling noise becomes small only for records of 500
years or more [11]. In 32 historical members of IPSL-CM6A-LR, the asymmetry metric spans about two thirds of the CMIP
range [10]. Compare a model's spread across members or centuries with its distance to observations.

---

## 5. Pitfalls

- **Base period and trend**: the ONI rewrites its last 15 years every 5 years, and the latest values change for two
  months after release [5, 6]. Name the index and base period; prefer a relative index for long records [5, 7].
- **Linear regression hides asymmetry**: a regression on Niño 3.4 gives mirror images; use separate El Niño and La Niña
  composites [1, 10].
- **Short records, right answer for the wrong reason**: a century of data cannot pin ENSO amplitude or spectrum [11];
  check feedbacks and the mean state before trusting amplitude [10].
- **Teleconnections are noisy**: non-ENSO variability affects observed and simulated maps alike [10].

---

## 6. Sources

[1] McPhaden, M. J., Zebiak, S. E., & Glantz, M. H. (2006). ENSO as an integrating concept in Earth science.
Science, 314(5806), 1740–1745. https://doi.org/10.1126/science.1132588

[2] Timmermann, A., An, S.-I., Kug, J.-S., et al. (2018). El Niño–Southern Oscillation complexity. Nature, 559(7715),
535–545. https://doi.org/10.1038/s41586-018-0252-6 (author manuscript: https://hal.science/hal-01860629v1)

[3] Jin, F.-F. (1997). An equatorial ocean recharge paradigm for ENSO. Part I: Conceptual model. Journal of the
Atmospheric Sciences, 54(7), 811–829. https://doi.org/10.1175/1520-0469(1997)054<0811:AEORPF>2.0.CO;2

[4] Trenberth, K. E. (1997). The definition of El Niño. Bulletin of the American Meteorological Society, 78(12),
2771–2777. https://doi.org/10.1175/1520-0477(1997)078<2771:TDOENO>2.0.CO;2

[5] L'Heureux, M. L., Tippett, M. K., Wheeler, M. C., et al. (2024). A relative sea surface temperature index for
classifying ENSO events in a changing climate. Journal of Climate, 37(4), 1197–1211.
https://doi.org/10.1175/JCLI-D-23-0406.1

[6] NOAA Climate Prediction Center. Oceanic Niño Index (ONI): historical El Niño / La Niña episodes (ERSSTv6).
https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/oni/v6/ (accessed 2026-12-01)

[7] NOAA National Weather Service (2026). Public Information Statement 26-05: Implementing a Relative Oceanic Niño
Index effective February 1, 2026. https://www.weather.gov/media/notification/pdf_2026/pns26-05_Relative_ONI.pdf
(accessed 2026-12-01)

[8] NOAA Climate Prediction Center. Relative Oceanic Niño Index (RONI): historical El Niño / La Niña episodes.
https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/ (accessed 2026-12-01)

[9] NOAA Physical Sciences Laboratory. Climate indices: monthly atmospheric and ocean time series.
https://psl.noaa.gov/data/climateindices/list/ (accessed 2026-12-01)

[10] Planton, Y. Y., Guilyardi, E., Wittenberg, A. T., et al. (2021). Evaluating climate models with the CLIVAR 2020
ENSO metrics package. Bulletin of the American Meteorological Society, 102(2), E193–E217.
https://doi.org/10.1175/BAMS-D-19-0337.1

[11] Wittenberg, A. T. (2009). Are historical records sufficient to constrain ENSO simulations? Geophysical Research
Letters, 36(12), L12702. https://doi.org/10.1029/2009GL038710

[12] Scaife, A. A. (2010). Impact of ENSO on European climate. In ECMWF Seminar on Predictability in the European and
Atlantic Regions, 6–9 September 2010, 83–91. ECMWF.
https://www.ecmwf.int/sites/default/files/elibrary/2012/12119-impact-enso-european-climate.pdf

[13] NOAA Climate Prediction Center. Readme for the monthly atmospheric and SST indices (How is the SOI calculated?).
https://www.cpc.ncep.noaa.gov/data/indices/Readme.index.shtml (accessed 2026-12-02)
