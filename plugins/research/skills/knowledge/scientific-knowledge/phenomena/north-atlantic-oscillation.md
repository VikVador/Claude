# North Atlantic Oscillation

**Last checked: 2026-12-01** · 11 sources

## In short

The North Atlantic Oscillation (NAO) is a seesaw of sea-level pressure (SLP) between the Icelandic Low and the Azores
High. It sets the strength of the westerlies, the path of the storms and the winter climate from eastern North America
to Europe, the Mediterranean and the Black Sea [1, 2]. It is the leading pattern of winter SLP variability over the
North Atlantic: about 47 % of the detrended December–March SLP variance in 1920–2012 [3]. It comes from the internal
dynamics of the atmosphere and needs no ocean to exist; it is predictable a season, at best a year or two, ahead
[3, 4]. The number to remember: more than 1 °C of winter surface temperature per standard deviation of the index, over
northern Europe, Eurasia and the north-west Atlantic [2].

---

## 1. Mechanism

**Two centres of action, two phases.** In the positive phase, pressure is below normal near Iceland and across the
Arctic, and above normal over the subtropical Atlantic. The stronger pressure gradient gives stronger-than-average
westerlies across the mid-latitudes [1]; the jet stream and the storm track ([weather
systems](../atmosphere/physics/weather-systems.md)) change in intensity and position across the whole basin [2, 9]. In
the negative phase, both anomalies reverse and the westerlies weaken [1, 9]. Its centres stay in place with height
("equivalent barotropic") and it grows up into the stratosphere [2].

**The NAO is the Atlantic face of a hemispheric mode.** The Arctic Oscillation (AO), or Northern Annular Mode (NAM), is
a seesaw of atmospheric mass between the polar cap and the mid-latitudes of the whole hemisphere [1, 5]. The NAO can be
read as its regional expression; their indices are highly correlated and their teleconnection patterns are similar [5].
Winters with a strong stratospheric polar vortex tend to have a positive NAO [1]. Troposphere–stratosphere coupling
matters for the timing of NAO events [5].

**It is intrinsic atmospheric variability.** Atmospheric models forced with fixed annual cycles of insolation and SST
still produce NAO-like fluctuations [1]. They are maintained by the interaction between storms (baroclinic eddies) and
the mean flow at the exit of the Atlantic storm track [1]. The index behaves as a stochastic process with an e-folding
time of 10–14 days [3]. In a 2600-year CESM1 run with a repeating seasonal cycle of SST, the NAO and its land impacts
are almost the same as in the coupled run: the mode does not need air–sea coupling [3]. Year-to-year and even decadal
swings can therefore happen without any external cause [1, 3].

**A winter phenomenon with a red spectrum.** The NAO is strongest from December to March [1, 2]. In DJF it explains
about 37 % of the monthly 500 hPa height variability over the Atlantic, against ~19 % for the next pattern, the East
Atlantic pattern [2]. It exists in every season [2, 9], but the summer index fell over 1958–2014 while the winter one
rose [5]. The winter spectrum is slightly red, with no significant peak [2]. The index was mostly negative from the
mid-1950s to 1978/79 and positive from 1979/80 to 1994/95 [9]; this upward trend explains much of the winter warming of
Europe and Asia [1]. Since the mid-1990s the winter trend has been weakly negative [5].

**The ocean feels the NAO, mostly as a response.** Turbulent heat fluxes ([air–sea
interaction](../atmosphere/physics/air-sea-interaction.md)) follow the NAO pattern, and the leading winter SST pattern
is a tripole: cold subpolar gyre, warm mid-latitudes off Cape Hatteras, cold subtropics between the equator and 30° N
[1, 2]. The correlation grows when the NAO leads [2]. The mixed layer needs about 1 month to integrate the forcing, so
the tripole peaks in late winter [2]. It then lasts about a year, longer than the ~3 months of local air–sea damping:
anomalies stored below the summer thermocline are re-entrained into the mixed layer the next winter ("re-emergence")
[2]. See [stratification](../ocean/physics/stratification.md) and [mixing](../ocean/physics/mixing.md).

**The NAO drives deep convection and may modulate the AMOC.** It controls buoyancy loss in the Greenland and Labrador
seas, and therefore the convection that forms Labrador Sea Water [1, 2]. As the NAO strengthened from the 1960s to the
1990s, Labrador Sea Water became colder, fresher and more voluminous [2]. The NAO is a primary modulator of this
water-mass transformation, and "perhaps" of the strength of the overturning [2]. In CESM1, a ~60-year AMOC oscillation
has a weak influence back on the NAO [3]. The overturning is explained in [AMOC](amoc.md).

---

## 2. How it is measured

**Station index (Hurrell).** The difference between normalised winter SLP at a southern station (Lisbon, Portugal) and a
northern one (Stykkisholmur/Reykjavik, Iceland) [1, 6]. Hurrell's monthly and seasonal files use slightly different
southern data [6]; Marshall et al. use the Azores [2]. The means and standard deviations use 1864–1983 [6]. The DJFM
value labelled year N averages December of N−1 and January–March of N [6]. Its stations are fixed while the centres of
action move through the year, and station pressure carries small-scale noise [6].

**PC-based index.** The principal component of the leading empirical orthogonal function (EOF) of SLP anomalies over
20–80° N, 90° W–40° E, in standard deviation units [6]. It represents the full pattern and is less noisy, but starts
only in 1899 and inherits the weaknesses of the gridded SLP product [6]. The DJFM PC and station indices correlate at
0.93 over 1899–2018 [6]. Since the EOF is recomputed as data are added, past values change: download the whole series
again at each update [6]. Anomalies and climatologies are explained in [variability](../ocean/physics/variability.md).

**NOAA CPC index.** A varimax-rotated principal component analysis of monthly 500 hPa height anomalies over 20–90° N,
standardised by the 1950–2000 base period, in 3-month windows; the monthly NAO value is fitted by least squares together
with the other teleconnection patterns [10]. The NAO and contents pages, however, state that the published indices are
standardised by the 1981–2010 climatology [9, 10]; since the pages disagree, state the base period you
assume. It is not the same number as the Hurrell indices.

| Index | Variable | Period | Download |
| ----- | -------- | ------ | -------- |
| Hurrell station, DJFM | SLP, Lisbon – Iceland | 1864– | [Climate Data Guide, station](https://climatedataguide.ucar.edu/climate-data/hurrell-north-atlantic-oscillation-nao-index-station-based) [6] |
| Hurrell PC, monthly to DJFM | SLP EOF, 20–80° N, 90° W–40° E | 1899– | [Climate Data Guide, PC](https://climatedataguide.ucar.edu/climate-data/hurrell-north-atlantic-oscillation-nao-index-pc-based) [6] |
| CPC, monthly and daily | 500 hPa height, rotated PCA | 1950– | [CPC NAO page](https://www.cpc.ncep.noaa.gov/products/precip/CWlink/pna/nao.shtml), [all patterns](https://ftp.cpc.ncep.noaa.gov/wd52dg/data/indices/tele_index.nh), [PSL copy](https://psl.noaa.gov/data/correlation/nao.data) [9, 10] |

---

## 3. Impacts and teleconnections

**Europe, the Mediterranean and the Middle East.** In the positive phase, northern Europe, Scandinavia and the eastern
United States are warmer and wetter than average; Greenland, the north-west Atlantic and the Mediterranean are colder
and drier [1, 2]. One standard deviation of the index changes DJF surface temperature by more than 1 °C over the
north-west Atlantic and from northern Europe across much of Eurasia [2]. Winters are drier from central Europe to
north-west Africa and wetter from Iceland to Scandinavia [2]; they are severe in eastern Canada, and cold and dry in
Turkey, where the Tigris–Euphrates headwaters follow the NAO in temperature, rain and stream flow [1]. The NAO also
shifts sea ice between the Labrador and Greenland seas, raises North Atlantic wave heights, and changes plankton and
fish [1, 2].

**The Black Sea: the sign is opposite to north-western Europe.** A positive NAO brings cold, dry air with strong
westerlies to southern Europe and the Black Sea; a negative NAO brings milder, wetter winters [7, 8]. The coldest
winters of the 20th century, 1980–1995, matched a strongly positive NAO [7]. Cold winters cool the cold intermediate
layer and bring more nutrients up from the chemocline; they are also drier, so coastal sea level is lower [7]. The
numbers (SST, cold content) are in [Black Sea, ocean](../ocean/regions/black-sea.md), winds and storms in
[Black Sea, atmosphere](../atmosphere/regions/black-sea.md).

**The link is real but loose.** A Black Sea winter atmospheric index correlates with the NAO at r = −0.45 over
1960–2000; it breaks down in 1962–1966, 1985–1988 and 1997–2000, when regional pressure systems over Europe and the
Caspian dominate [7]. A Black Sea Climate Index built from more than 100 years of NAO, SST, air temperature and
sea-level data explains 46 % of the total variance [8]. With the East Atlantic–West Russia (EAWR) pattern, the NAO
appears to govern these winters, and cold ones coincide with rising nutrient and hydrogen sulfide concentrations and
phytoplankton biomass [8]; the atmospheric, physical and ecological indices oscillate together with a period of 10–12
years in [7], about 10 years in [8].

**Climate change does not remove the NAO.** In 40 CESM1 runs with identical forcing, a ±2σ NAO trend makes the 2016–2045
winter warming of northern Europe and Russia range from about zero to more than 4 °C, and flips the sign of
precipitation trends over southern Europe; the forced SLP trend is below 1 hPa per 30 years almost everywhere [3].
Attribution of observed NAO/NAM changes to human forcing has low confidence [5].

---

## 4. Does a model reproduce it?

**Free runs and forecasts are judged differently.** A free run need not match the observed NAO chronology (one CESM1
member does "just by chance") [3]: judge it on pattern, variance, spectrum and impacts, and a forecast on the
correlation of its index with observations. See [metrics](../evaluation/metrics.md) and
[diagnostics](../ocean/evaluation/diagnostics.md).

| Diagnostic | What a good model shows | How to read it | Example |
| ---------- | ----------------------- | -------------- | ------- |
| **Leading EOF of winter SLP** (regression in hPa on the standardised PC) | A north–south dipole, ~4 hPa between Greenland and Scandinavia and ~3 hPa between the Azores and Spain; ~47 % of the variance [3] | Compare the pattern correlation and the RMS difference with a reanalysis. The southern (Azores) lobe is often too weak, e.g. ~2 hPa in CESM1 [3, 5] | [CVDP, CMIP6 NAO patterns (DJF)](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nao_pattern_djf.summary.png): the EOF pattern and variance explained for each CMIP6 model next to observations [11] |
| **Taylor diagram of the pattern** | Spatial correlation close to 1 and a standard-deviation ratio close to 1 | CMIP5 and CMIP6 simulate the structure well; the centres over the Azores and Greenland–Iceland–Norwegian seas are slightly too weak [5] | [IPCC AR6 WGI ch. 3, Fig. 3.33b,e,h, p. 491](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_Chapter03.pdf): the observed and CMIP6 NAO patterns, and their Taylor diagram [5] |
| **Index time series** | For a forecast: correlation with the observed index. For a free run: realistic amplitude and decadal swings | A free run should not match the observed chronology. Ensemble members differ by sampling alone [3] | [CVDP, CMIP6 NAO time series (DJF)](https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/nao_timeseries_djf.summary.png): the PC time series of each model [11] |
| **Spectrum and persistence** | A slightly red spectrum, no strong peak; lag-1 year autocorrelation near zero (observed +0.17, detrended) [2, 3] | Models underestimate multi-decadal against interannual variability [5] | [Marshall et al. 2001, Fig. 3](https://stuff.mit.edu/~heimbach/papers_oceanography/intjclim_marshall_etal_2001_atlantic_variability.pdf): spectra of the station and PC indices and of the SST tripole [2] |
| **Surface impacts** (regression of air temperature and precipitation on the PC) | Warm Europe and Russia, cold north Africa, Middle East and Greenland; wet north, dry south of Europe [3] | Check whether the observed regression falls inside the ensemble spread at each point [3] | [Deser et al. 2017, Fig. 3 and 4](https://link.springer.com/article/10.1007/s00382-016-3502-z): observed and CESM1 temperature and precipitation regressions, and their 5–95 % range over 40 members [3] |
| **Ocean response** (regression of SST, heat flux and wind-stress curl) | A late-winter SST tripole that follows the heat-flux pattern [2] | Check the lag: SST should lag the NAO by about a month [2] | [Marshall et al. 2001, Fig. 2](https://stuff.mit.edu/~heimbach/papers_oceanography/intjclim_marshall_etal_2001_atlantic_variability.pdf): SST, turbulent heat flux and wind-stress curl regressed on the NAO index [2] |
| **Trends** | Observed trends within the model distribution | The observed 1958–2014 winter NAO trend lies outside the 5–95 % range of CMIP6 [5] | [IPCC AR6 WGI ch. 3, Fig. 3.33j,k, p. 491](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_Chapter03.pdf): histograms of NAO and NAM trends in CMIP5, CMIP6 and AMIP against observations [5] |
| **Seasonal forecast skill and signal-to-noise** | RPC ≈ 1 (see below) | RPC > 1: the model predicts the real world better than itself; its predictable signal is too weak [4] | [Scaife & Smith 2018, Fig. 1 and 2](https://www.nature.com/articles/s41612-018-0038-4): NAO skill against ensemble size, and a map of RPC for winter SLP [4] |
| **Regional teleconnection** (e.g. Black Sea) | The right sign and strength of the link between the NAO and regional winter air temperature or SST | A weak or intermittent link can be real: regional patterns modulate it [7] | [Oguz 2005, Fig. 8 and 9](https://tos.org/oceanography/article/black-sea-ecosystem-response-to-climatic-teleconnections): the Black Sea winter index against the NAO, r = −0.45 [7] |

**The signal-to-noise paradox.** The ratio of predictable components (RPC) compares the observed and modelled
predictable fractions of variance; the square roots of eqs. 4–5 of [4] give:

$$\mathrm{RPC} = \frac{r_{mo}}{\sigma_{S_m}/\sigma_{tot,m}} = \frac{r_{mo}}{r_{mm}}$$

with $r_{mo}$ the correlation of the ensemble mean with observations, $\sigma_{S_m}$ the standard deviation of the
model's predictable signal (the mean of a very large ensemble), $\sigma_{tot,m}$ that of single members, and $r_{mm}$
the correlation of the ensemble mean with one member [4]. In GloSea5 winter NAO forecasts the signal was ~2 hPa, the
total spread ~8 hPa and the correlation ~0.6, so RPC > 2: the total variance is about right but the predictable signal
is at least twice too weak [4]. The paradox may depend on the period analysed [5].

**How long a record?** Even with 93 winters, the variance explained by the leading EOF ranges from 32 to 49 % across
CESM1 members, and the nodal line of the SLP dipole moves, and with it the precipitation impacts [3]. For a white-noise
index, the 95 % margin of error of a linear trend is 1.27σ over 30 years and 0.98σ over 50 years [3]. A credible model
is one whose ensemble spans the observed values [3].

---

## 5. Pitfalls

- **Index choice**: station, PC and CPC indices differ in variable, level, domain and base period [6, 10]. State which
  one and its season (IPCC uses DJF [5], Hurrell DJFM [6]).
- **EOF conventions**: the sign of an EOF is arbitrary; fix it so that the positive phase has low pressure near Iceland
  [1]. [2, 3] detrend the data before the EOF and the regressions; otherwise a trend can load on the mode (our
  reasoning).
- **One realisation is not a verdict**: NAO statistics are uncertain even over a century, and a free run is not expected
  to correlate with the observed index [3]. Compare with an ensemble; small ensembles also underestimate predictability
  [4].
- **Regional links are not stationary**: the Black Sea link breaks in some periods, and the EAWR pattern also matters
  [7, 8]. Check regional air temperature before blaming the NAO for a Black Sea anomaly.

---

## 6. Sources

[1] Visbeck, M. H., Hurrell, J. W., Polvani, L., et al. (2001). The North Atlantic Oscillation: Past, present,
and future. Proceedings of the National Academy of Sciences, 98(23), 12876–12877.
https://doi.org/10.1073/pnas.231391598

[2] Marshall, J., Kushnir, Y., Battisti, D., et al. (2001). North Atlantic climate variability: Phenomena, impacts and
mechanisms. International Journal of Climatology, 21(15), 1863–1898. https://doi.org/10.1002/joc.693

[3] Deser, C., Hurrell, J. W., & Phillips, A. S. (2017). The role of the North Atlantic Oscillation in European climate
projections. Climate Dynamics, 49, 3141–3157. https://doi.org/10.1007/s00382-016-3502-z

[4] Scaife, A. A., & Smith, D. (2018). A signal-to-noise paradox in climate science. npj Climate and Atmospheric
Science, 1, 28. https://doi.org/10.1038/s41612-018-0038-4

[5] Eyring, V., Gillett, N. P., Achuta Rao, K. M., et al. (2021). Human influence on the climate system (Section 3.7.1
and Figure 3.33). In Climate Change 2021: The Physical Science Basis, Contribution of Working Group I to the Sixth
Assessment Report of the IPCC (pp. 423–552). Cambridge University Press. https://doi.org/10.1017/9781009157896.005

[6] Hurrell, J. W., Phillips, A. S., & NCAR Staff (Eds.). Hurrell NAO Index (station-based) and (PC-based). The
Climate Data Guide, NCAR. https://climatedataguide.ucar.edu/climate-data/hurrell-north-atlantic-oscillation-nao-index-station-based
and https://climatedataguide.ucar.edu/climate-data/hurrell-north-atlantic-oscillation-nao-index-pc-based (accessed 2026-12-01)

[7] Oguz, T. (2005). Black Sea ecosystem response to climatic teleconnections. Oceanography, 18(2), 122–133.
https://doi.org/10.5670/oceanog.2005.47

[8] Oguz, T., Dippner, J. W., & Kaymaz, Z. (2006). Climatic regulation of the Black Sea hydro-meteorological and
ecological properties at interannual-to-decadal time scales. Journal of Marine Systems, 60(3–4), 235–254.
https://doi.org/10.1016/j.jmarsys.2005.11.011 (abstract read: NAO and EAWR, opposite sign, Black Sea Climate Index 46 %)

[9] NOAA Climate Prediction Center. North Atlantic Oscillation (NAO).
https://www.cpc.ncep.noaa.gov/data/teledoc/nao.shtml (accessed 2026-12-01)

[10] NOAA Climate Prediction Center. Northern Hemisphere teleconnection patterns: index calculation procedures.
https://www.cpc.ncep.noaa.gov/data/teledoc/teleindcalc.shtml and
https://www.cpc.ncep.noaa.gov/data/teledoc/telecontents.shtml (accessed 2026-12-01)

[11] NCAR Climate Analysis Section. Climate Variability Diagnostics Package (CVDP), CMIP6 historical + SSP5-8.5
1900–2100 comparison, and methodology.
https://webext.cgd.ucar.edu/Multi-Case/CVDP_repository/cmip6.hist_ssp585_quadquad_1900-2100/ (accessed 2026-12-01)
