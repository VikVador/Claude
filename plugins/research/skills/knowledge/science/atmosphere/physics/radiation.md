# Radiation

**Last checked: 2026-12-02** · 11 sources

## In short

Radiation is the largest term of the heat budget at the sea surface. It has two parts: sunlight (shortwave, up to about
4 µm), which heats the ocean, and thermal infrared (longwave, near 10 µm), which the sea emits and the atmosphere sends
back [3, 8]. Averaged over the global ocean, 185 W/m² of sunlight reaches the surface, 15 W/m² is reflected, and the
surface loses a net 53 W/m² in longwave, leaving 117 W/m² of net radiation, mostly removed by evaporation [1]. Clouds
control both terms, and they are the main source of error in the surface shortwave of reanalyses and models [4, 5]. The
number to remember is about 185 W/m² of mean downward sunlight over the ocean, known to within about 10 W/m² [1].

---

## 1. Theory

**This file covers the radiation; the other fluxes are elsewhere.** Sensible and latent heat, wind stress, the bulk
formulae and the net heat flux are in [air–sea interaction](air-sea-interaction.md). The attenuation coefficient
$K_d$, the euphotic depth and the link between light and chlorophyll are in
[phytoplankton](../../ocean/biogeochemistry/phytoplankton.md). The mixed layer that the absorbed heat warms is in
[stratification](../../ocean/physics/stratification.md).

**Sunlight at the top of the atmosphere is known; at the surface it is not.** Averaged over the sphere, the top of the
atmosphere receives 340.4 W/m², and 346.6 W/m² over the ocean, measured by satellites to within about 5 W/m² [1]. The
first value is a quarter of the solar irradiance at normal incidence, about 1361 W/m² (computed for this file from
[1]). Over the ocean, 23.6 % of this sunlight is absorbed in the atmosphere and 49.0 % by the sea [1]. What reaches
the surface depends on the height of the sun (latitude, season, hour), the length of the day, and above all the
clouds; ozone, water vapour, aerosols and dust matter less [3].

**The diurnal and seasonal cycles are large.** There is no sunlight at night [3]. At five tropical Atlantic buoys, the
mean of the valid hourly values (about 11 a day, computed for this file: mostly daytime hours) was 457–549 W/m², but the
daily mean (24-hour average) was 214–256 W/m² [4]. Annual means of surface insolation range from 30 to 260 W/m² [3]. The
ratio of surface to top-of-atmosphere irradiance (the clearness index $K_T$) is close to 0.8 under clear skies and close
to 0.1 under thick overcast [4]. Clouds therefore change the surface sunlight by a factor of up to about 8 (computed for
this file from [4]).

**The sea reflects little sunlight, except at low sun.** The radiation-weighted ocean albedo is 0.078 in CERES EBAF,
0.075 in ERA-Interim and 0.074 on average in 43 CMIP5 models; the reflected flux is 13–18 W/m² depending on the estimate
[1]. Albedo rises when the sun is low: using Payne (1972), Paulson and Simpson took 0.06 for most of their runs, but
0.15 for a clear sky with the sun 16° above the horizon [10]. The ocean surface absorbs about 170 W/m² [1].

**The sea emits longwave radiation almost as a black body.** The upward flux is

$$Q_{LW}^{\uparrow} = \varepsilon\,\sigma\,T_{skin}^4 + (1-\varepsilon)\,Q_{LW}^{\downarrow},$$

the emission at the skin temperature plus the small part of the downward flux that is reflected [1]. Measured from an
oil rig in the Mediterranean, the emissivity $\varepsilon$ of sea water in the 8–14 µm window is 0.986 at 25° from the
vertical and falls to about 0.964 at 55° [6]. The upward flux changes by only 0.5 W/m² per percent of emissivity,
because emission and reflection compensate [1]. With $\varepsilon = 0.986$ and $T = 290$ K, emission rises by about 5.4
W/m² per kelvin of SST (computed for this file from $4\varepsilon\sigma T^3$).

**Downward longwave comes from water vapour and clouds.** It depends mainly on the near-surface temperature, the water
vapour, the cloud fraction and the cloud-base height [2]. Over the ocean it is about 356 W/m² (range 353–359 W/m²), the
upward flux 409 W/m², and the net longwave loss 53 W/m² [1]. The net longwave varies little across the ocean, from −60
to −30 W/m² in the annual mean [3]. From pole to equator, the emission of the sea grows by 42 %, but water vapour can
change the net longwave by 200 %, so humid tropical waters lose less net longwave than cold polar waters [3].

**Clouds cut the shortwave and add longwave; in models the shortwave errors are the larger.** Clouds scatter and absorb
sunlight, while a thicker cloud deck lets less infrared escape, and low, warm clouds radiate more back to the sea than
high, cold ones [3]. In atmospheric models of the Southern Ocean (40–60° S), shortwave and longwave biases are
anti-correlated (r = −0.81), and the shortwave biases are the larger ones [5].

| Ocean-mean flux (2000s) | Value [W/m²] | Uncertainty or range | Source |
| ----------------------- | ------------ | -------------------- | ------ |
| Top of atmosphere, incoming solar | 346.6 | about 5 | [1] |
| Surface, downward shortwave | 185 | 182–189 | [1] |
| Surface, reflected shortwave | 15 | 13–18 | [1] |
| Surface, downward longwave | 356 | 353–359 | [1] |
| Surface, upward longwave | 409 | narrow (reanalyses agree within 2) | [1] |
| Surface net radiation | 117 | about 10 | [1] |
| CERES EBAF Ed4, monthly 1°×1° downward SW / LW | 191 / 364 | 11 / 5 (1σ) | [2] |

**Photosynthetically available radiation (PAR) is the 400–700 nm part of sunlight.** It is what phytoplankton use, and
it is often expressed as a flux of photons rather than of energy [7, 9]. Under clear skies, the ratio of PAR to total
shortwave varies little around 0.48, except at high sun zenith angles or extreme water vapour [8]. Clouds absorb in the
near-infrared but not in the PAR band, so they raise the ratio: half-hourly values range from 0.25 to 0.75 under clouds,
but daily values stay between 0.43 and 0.52, with a mean of 0.448 at one site [8]. Frouin used 0.448 for daily and 0.45
for monthly PAR estimates [8].

**Converting PAR from energy to photons needs a factor of about 4.6.** For sunlight in 400–700 nm above the water,
Morel and Smith (1974) found 2.77 × 10¹⁸ quanta/s/W, to within a few percent whatever the weather, as reported in
[7]. Dividing by Avogadro's number gives 4.6 µmol photons per joule (computed for this file from [7]); the SeaWiFS PAR
product uses the same factor, written in its own units [9]. Under water the spectrum changes: for a wide range of
marine waters, Morel and Smith found a mean of 2.5 × 10¹⁸ quanta/s/W (about 4.15 µmol/J), within 10 % [7]. One
mole of photons is sometimes called an einstein (E) [7]. A daily mean PAR of 1 W/m² is therefore 0.40 E/m²/d (4.6
µmol/J × 86,400 s, computed for this file), so satellite PAR of about 41 E/m²/d (the mean of the evaluation in [9])
is about 100 W/m² of PAR.

**Light that enters the sea is absorbed within a few metres for red, tens of metres for blue-green.** Water absorbs the
red end of the spectrum in the upper 5 m and leaves only blue-green light below 10 m, so the irradiance falls much
faster than exponentially near the surface: in the North Pacific it fell to one third of its value between 2 and 3 m,
then decayed exponentially below 10 m [10]. Paulson and Simpson fitted two exponentials to the net shortwave $I_0$
entering the sea, where $z$ is negative downward:

$$\frac{I(z)}{I_0} = R\,e^{z/\zeta_1} + (1-R)\,e^{z/\zeta_2}$$

with $R$, $\zeta_1$ and $\zeta_2$ depending on the optical water type of Jerlov [10]. Schemes that compute the
attenuation from chlorophyll instead of a fixed water type use the $K_d$–Chl relations in
[phytoplankton](../../ocean/biogeochemistry/phytoplankton.md).

| Jerlov water type | R | ζ₁ [m] | ζ₂ [m] | Shortwave left at 10 m (computed) |
| ----------------- | - | ------ | ------ | --------------------------------- |
| I (clearest) | 0.58 | 0.35 | 23 | 27 % |
| IA | 0.62 | 0.60 | 20 | 23 % |
| IB | 0.67 | 1.0 | 17 | 18 % |
| II | 0.77 | 1.5 | 14 | 11 % |
| III (most turbid) | 0.78 | 1.4 | 7.9 | 6 % |

Parameters are from [10] (fits to Jerlov's tables over the upper 100 m); the last column is computed for this file. In
clear water, about 5 % of the net shortwave still reaches 50 m (type I, computed), so a thin mixed layer does not absorb
all the sunlight.

---

## 2. Across regions

**The tropics receive the most sunlight and lose the least longwave; high latitudes the opposite.** Zonal means of
insolation into the ocean are largest in the tropics, where evaporation balances most of it, and the humid atmosphere
returns much of the infrared [3]. In the tropical Atlantic, daily clearness indices are above 0.5 [4]. Over the Southern
Ocean (40–60° S), clouds that models make too sparse or too dim (for example, lacking supercooled liquid water) let too
much sunlight reach the sea: across 18 atmospheric models the shortwave bias has a standard deviation of 10.0 W/m²,
against an observational uncertainty of ±1.0 W/m² [5].

**A mid-latitude basin has a strong seasonal cycle of sunlight and a flat longwave loss.** In the Black Sea, the net
shortwave averages about 146 W/m² in ERA-15 (140–150 W/m² in climatologies), peaks in June and is lowest in December,
while the longwave loss (about 71 W/m²) shows no pronounced seasonality [11]; details are in [Black
Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Surface SW and LW against buoys and stations** | Bias of a reanalysis, model or satellite product at points where pyranometers and pyrgeometers measure | Compare monthly means at the buoy grid box. Expect a few W/m² of bias at best; buoy pyranometers can read low because of dust [2, 4]. Small biases at the TAO/TRITON buoys do not mean small biases elsewhere [1] | [Kato et al. 2018, Fig. 10](https://www.cen.uni-hamburg.de/en/icdc/data/atmosphere/docs-atmo/katoetal-jcli-2018.pdf): map of CERES EBAF minus observed downward SW and LW at 46 buoys |
| **Ocean-mean energy balance** | Whether the mean fluxes of a product are plausible | Compare the ocean means with the best estimates (185, 15, 356, 409, 117 W/m²) and their ranges [1] | [Wild et al. 2015, Fig. 2](https://link.springer.com/article/10.1007/s00382-014-2430-z): schematic of the land and ocean mean energy balance with uncertainty ranges |
| **Bias by cloud type** | Whether the SW errors come from clouds | Split the error by cloud type or clearness index. Reanalyses put clear skies where it is cloudy and the reverse; medium and high clouds give larger biases than low clouds [4] | [Trolliet et al. 2018, Fig. 10](https://os.copernicus.org/articles/14/1021/2018/): ERA5 bias and correlation by cloud type at five PIRATA buoys |
| **Hourly against daily correlation** | Whether the product times the clouds right | ERA5 correlates at 0.88–0.93 with hourly buoy SW, mostly through the diurnal cycle, but only 0.48–0.59 for daily means at most buoys [4]. Judge cloud skill on daily anomalies | [Trolliet et al. 2018, Tables 5–6](https://os.copernicus.org/articles/14/1021/2018/): hourly and daily statistics of MERRA-2 and ERA5 |
| **SW bias against SST bias** | Whether an SST bias in a coupled model comes from clouds | Regress SST bias on net and SW flux biases across models or runs. Over 40–60° S, the atmospheric net flux bias explains 70 % of the SST bias variance [5] | [Hyder et al. 2018, Table 2](https://www.nature.com/articles/s41467-018-05634-2): SW, LW, turbulent and net flux biases and SST biases of Hadley Centre and CMIP5 models over the Southern Ocean |
| **PAR against satellite and buoy PAR** | Whether the light forcing of a biogeochemical model is right | Compare daily, weekly and monthly means: SeaWiFS PAR differs from buoys by 15 % daily but 8 % monthly [9]. Check that the model uses the same units (E/m²/d or W/m²) | [Frouin et al., SeaWiFS PAR v1.2, Figs. 5–7](https://oceancolor.gsfc.nasa.gov/images/atbd/seawifs_par_wfigs.pdf): scatter plots of satellite against in situ PAR at two moorings |
| **Seasonal cycle by latitude** | Whether the clear-sky and all-sky insolation follow the sun and the clouds | Plot monthly insolation as latitude–time; the clear-sky field is smooth, so departures of the all-sky field show the clouds [3] | [Stewart 2008, Fig. 5.3 and 5.7](https://www.beal-agulhas.earth.miami.edu/_assets/pdf/stewart-book-2008.pdf): monthly clear-sky insolation by latitude, and zonal means of each heat-flux term |
| **Irradiance profile in the water** | How deep the solar heating goes | Plot $I/I_0$ on a log axis against depth; the near-surface curvature is the red band, the slope below 10 m the blue-green band [10] | [Paulson & Simpson 1977, Figs. 1–3](https://ir.library.oregonstate.edu/concern/file_sets/00000136k): measured profiles in the North Pacific and fits for Jerlov water types |

---

## 4. Pitfalls

- **Instantaneous, daily or monthly**: the mean of the daytime hours is about twice the daily mean (computed for this
  file from [4]). Check whether a product gives accumulated energy (J/m²) or a mean flux (W/m²), and over which period.
- **Downward or net**: the net shortwave is the downward flux minus about 8 % reflected, about 15 W/m² over the ocean
  [1]. Check whether the ocean model applies its own albedo, or the reflection is counted twice or not at all.
- **Clouds dominate the errors**: reanalysis SW can be right on average and wrong on many days, because clear and cloudy
  hours are swapped [4]. A small net flux bias can hide compensating SW and LW errors [5].
- **Buoy observations have their own errors**: dust on pyranometers makes buoys read low, and some buoys are excluded
  from validations for this reason [2, 4]. Unshaded buoy pyrgeometers may read the downward LW a few W/m² high [1].
- **Surface fluxes are not measured from space**: CERES computes them from cloud and atmosphere retrievals constrained
  at the top of the atmosphere; monthly 1°×1° uncertainty over the ocean is 11 W/m² (SW) and 5 W/m² (LW) [2].
- **PAR units**: W/m², µmol photons/m²/s and E/m²/d (= mol photons/m²/d) are all used. Use 4.6 µmol/J above the water
  and about 4.15 µmol/J below it [7], and state the factor. A fixed PAR/SW ratio of 0.45 suits daily means, not hourly
  forcing (half-hourly ratios span 0.25–0.75) [8].
- **Solar heating is not at the surface**: a single exponential is a poor approximation in the upper 5 m [10], and in
  clear water about 5 % of the net shortwave still reaches 50 m (computed for this file from [10]). The water type, or
  the chlorophyll, sets the depth.

---

## 5. Sources

[1] Wild, M., Folini, D., Hakuba, M. Z., et al. (2015). The energy balance over land and oceans: an assessment based
on direct observations and CMIP5 climate models. Climate Dynamics, 44(11–12), 3393–3429.
https://doi.org/10.1007/s00382-014-2430-z

[2] Kato, S., Rose, F. G., Rutan, D. A., et al. (2018). Surface irradiances of Edition 4.0 Clouds and the Earth's
Radiant Energy System (CERES) Energy Balanced and Filled (EBAF) data product. Journal of Climate, 31(11), 4501–4527.
https://doi.org/10.1175/JCLI-D-17-0523.1 (open copy:
https://www.cen.uni-hamburg.de/en/icdc/data/atmosphere/docs-atmo/katoetal-jcli-2018.pdf)

[3] Stewart, R. H. (2008). Introduction to Physical Oceanography, Chapter 5: The oceanic heat budget. Texas A&M
University (open textbook). https://www.beal-agulhas.earth.miami.edu/_assets/pdf/stewart-book-2008.pdf (accessed
2026-12-01)

[4] Trolliet, M., Walawender, J. P., Bourlès, B., et al. (2018). Downwelling surface solar irradiance in the tropical
Atlantic Ocean: a comparison of re-analyses and satellite-derived data sets to PIRATA measurements. Ocean Science, 14,
1021–1056. https://doi.org/10.5194/os-14-1021-2018

[5] Hyder, P., Edwards, J. M., Allan, R. P., et al. (2018). Critical Southern Ocean climate model biases traced to
atmospheric model cloud errors. Nature Communications, 9, 3625. https://doi.org/10.1038/s41467-018-05634-2

[6] Niclòs, R., Valor, E., Caselles, V., et al. (2005). In situ angular measurements of thermal infrared sea surface
emissivity — Validation of models. Remote Sensing of Environment, 94, 83–93. https://doi.org/10.1016/j.rse.2004.09.002

[7] Kirk, J. T. O. (2011). Light and Photosynthesis in Aquatic Ecosystems (3rd ed.), Chapter 1: Concepts of
hydrologic optics. Cambridge University Press. Excerpt:
https://assets.cambridge.org/97805211/51757/excerpt/9780521151757_excerpt.pdf (accessed 2026-12-01)

[8] Frouin, R. (1993). Studies of the net surface radiative flux from satellite radiances during FIFE. Final report,
NASA-CR-193150, Scripps Institution of Oceanography.
https://ntrs.nasa.gov/api/citations/19940006481/downloads/19940006481.pdf (accessed 2026-12-01)

[9] Frouin, R., Franz, B., & Wang, M. (n.d., PDF dated 2001). Algorithm to estimate PAR from SeaWiFS data, Version 1.2
— Documentation. NASA Ocean Biology Processing Group.
https://oceancolor.gsfc.nasa.gov/images/atbd/seawifs_par_wfigs.pdf (accessed 2026-12-01)

[10] Paulson, C. A., & Simpson, J. J. (1977). Irradiance measurements in the upper ocean. Journal of Physical
Oceanography, 7(6), 952–956. https://doi.org/10.1175/1520-0485(1977)007<0952:IMITUO>2.0.CO;2 (open copy:
https://ir.library.oregonstate.edu/concern/file_sets/00000136k)

[11] Schrum, C., Staneva, J., Stanev, E., et al. (2001). Air–sea exchange in the Black Sea estimated from atmospheric
analysis for the period 1979–1993. Journal of Marine Systems, 31(1–3), 3–19.
https://doi.org/10.1016/S0924-7963(01)00043-4
