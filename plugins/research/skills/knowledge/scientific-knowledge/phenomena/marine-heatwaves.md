# Marine heatwaves

**Last checked: 2026-12-01** · 8 sources

## In short

A marine heatwave (MHW) is a "prolonged discrete anomalously warm water event": by the standard definition, at least 5
days above a seasonally varying 90th percentile computed from a 30-year baseline [1]. MHWs have killed kelp forests,
corals and invertebrates, closed fisheries and caused tension between nations [2, 3]. Being threshold-based, they must
be detected with the same algorithm, baseline and grid in a model and in the observations. The number to remember: from
1925–1954 to 1987–2016, annual MHW days rose by 54 % globally [3].

---

## 1. Mechanism

**An MHW is a mixed-layer heat budget that stays positive for long enough.** (Climatologies and anomalies are in
[variability](../ocean/physics/variability.md).) Holbrook et al. write the mixed-layer temperature tendency as [4]:

$$\frac{\partial T}{\partial t} = -\frac{1}{H}\int_{-H}^{0} \mathbf{u}\cdot\nabla_h T\,dz + \frac{Q}{\rho C_p H} + \text{residual}$$

The first term is horizontal advection, the second the net air–sea heat flux $Q$ spread over the mixed-layer depth $H$;
the residual holds horizontal eddy heat fluxes and the flux at the mixed-layer base (radiative loss, vertical diffusion,
entrainment, vertical advection) [4]. An MHW forms when these terms add up to a positive tendency large enough to cross
the threshold [4]. A shallow mixed layer makes the same heat flux warm the surface faster.

**Four local drivers come back** [4]: more sunlight under fewer clouds, less latent heat loss under weak winds, poleward
advection of warm water, and reduced mixing ([air–sea interaction](../atmosphere/physics/air-sea-interaction.md),
[mixing](../ocean/physics/mixing.md)). Their weight changes between events, so the definition assumes no driver [1].

**Climate modes set the odds of an MHW.** ENSO, the Pacific Decadal Oscillation, the [Indian Ocean
Dipole](indian-ocean-dipole.md), the [NAO](north-atlantic-oscillation.md) and others act through the atmosphere
(blocking, jet stream, cloud cover) or the ocean (Kelvin and Rossby waves, thermocline depth) [4]. El Niño increases MHW
occurrence in the central and eastern Pacific and decreases it in a chevron pattern further west; ENSO also affects the
central Indian Ocean, parts of the Southern Ocean and the eastern Atlantic [4]. The global ocean area with strong or
stronger MHWs jumps during the extreme El Niños of 1982/83, 1997/98 and 2015/16 [2]. ENSO itself is in [El
Niño](el-nino.md). Most regions have 1 to 3 events per year, lasting 5–10 days in the tropics and 10–15 days elsewhere;
the eastern tropical Pacific has fewer than one, because each El Niño is one long event (up to 60 days on average) [3].
Intensities peak in western boundary current extensions (+2–5 °C) [3].

**Notable events show the range of drivers.** Numbers are box averages in NOAA OISST ([other
datasets](../../datasets/other.md)), baseline 1983–2012; an event is named after the year of its peak intensity [2]:

| Event                           | Duration, peak intensity   | Driver and impact                                                                  |
| ------------------------------- | -------------------------- | ---------------------------------------------------------------------------------- |
| Mediterranean 2003              | 31 d, 4.38 °C, Cat. II [2] | Atmospheric heatwave, strong heat flux and weak winds; benthic mortality [1, 2]    |
| Western Australia 2011          | 66 d, 4.89 °C, Cat. IV [2] | La Niña, poleward advection of warm water; kelp extinct along > 100 km [1, 2]      |
| Northwest Atlantic 2012         | 132 d, 4.30 °C, Cat. III [2] | Shifts of lobster and squid fisheries, trade tension [2]                        |
| Northeast Pacific "Blob" 2015   | 711 d, 2.56 °C, Cat. III [2] | Atmospheric origin, winters 2013–2015 [1]; mass mortality of birds and mammals [2] |
| Tasman Sea 2015                 | 252 d, 2.70 °C, Cat. II [2] | Heat convergence by the East Australian Current; shellfish disease [2]          |

**MHWs reach below the surface.** MHWs can extend below the mixed layer, and the subsurface state (a shoaling mixed
layer) shapes their surface expression [4]. At seven north-western Mediterranean sites, June–November 2015–2019 summed
73 MHW days at the surface (satellite), 47 ± 25 at 20 m and 32 at 40 m (loggers, 2010–2019 threshold) [6].

**MHWs are increasing, mostly because the mean warms.** Over 1982–2016 in OISST, frequency rose by 0.45 events and
duration by 1.3 days per decade: by 2016, about 30 MHW days per year more than the ~25 of the 1980s [3]. From
1925–1954 to 1987–2016, frequency rose by 34 %, duration by 17 % and MHW days by 54 % [3]. The mean SST rise alone
explains the frequency trend over more than 80 % of the ocean (the intensity trend over 59 %, the duration trend over
53 %), and the ocean area with no MHW in a year fell by about 33 % [2, 3].

---

## 2. How it is measured

**The detection algorithm has five choices.** Each one changes the result and must be reported [1, 3]:

| Choice                   | Standard value                                                                  |
| ------------------------ | ------------------------------------------------------------------------------- |
| Data                     | daily SST; NOAA OISST v2 (0.25°, 1982–present) is the global reference [1, 3]   |
| Baseline                 | 30 years, e.g. 1983–2012 [2, 3]; 1982–2011 in [6]                               |
| Climatology, threshold   | per calendar day, from all days in an 11-day window over the baseline years, then smoothed by a 31-day moving average [3] (30 days in [1]) |
| Percentile               | 90th [1]                                                                        |
| Duration and gaps        | ≥ 5 consecutive days above threshold; gaps ≤ 2 days join two events [1]         |

The 5-day minimum gives fairly uniform event counts worldwide [1]. A percentile beats a fixed anomaly (e.g. +2 °C)
because variability differs by region [1]. Shorter exceedances are "heat spikes" [1, 7].

**Metrics describe each event and each year** [1]; intensities are measured from the climatology [1, 2]:

| Metric                    | Definition                                                             | Unit         |
| ------------------------- | ---------------------------------------------------------------------- | ------------ |
| Duration $D$              | days between start and end of the event                                | days         |
| $i_{max}$, $i_{mean}$     | maximum and mean of $T - T_{clim}$ over the event                      | °C           |
| Cumulative $i_{cum}$      | sum of daily $T - T_{clim}$ over the event                             | °C days      |
| Onset, decline rates      | from start to peak, and from peak to end                               | °C/day       |
| Frequency                 | number of events starting per year                                     | events/yr    |
| MHW days                  | days per year inside an event                                          | days/yr      |
| Extent                    | area (or coastline length) above the threshold on a given day          | km² (km)     |

**Categories scale the intensity by the local threshold.** Let $\Delta T = T_{90} - T_{clim}$ for that place and day,
and $I = T - T_{clim}$. An MHW day is moderate (I) when $1 \le I/\Delta T < 2$, strong (II) for 2–3, severe (III) for
3–4 and extreme (IV) above 4 [2]. An event is classed by its peak, like a hurricane; about 80 % of the MHWs of the
example regions are Category I, and a 5 °C peak in temperate waters ranks like a 2 °C peak in the tropics [2]. Hobday et
al. recommend a fixed baseline for the categories, so that past events keep their class [2].

**Fixed or moving baseline is an open debate.** With a fixed past baseline, the long-term warming counts as part of the
MHW; with a moving one (the 20 or 30 years before each year), only short-term variability does [2, 7]. In the
Mediterranean over 2002–2021, a fixed 1982–2001 baseline gives 89.0 MHW days per year, rising by 5.22 days per year; a
20-year moving baseline gives 43.1 days (11.8 % of the year) with no significant trend; with the fixed one, 90 % of
CMIP6 models reach about 189 days or more by 2050, even under SSP1-2.6 [7]. Hobday et al. suggest a moving 30-year
baseline for events "unusual" for their time [2]; Rosselló et al. favour a moving one [7].

**Tools implement the same algorithm.** [marineHeatWaves](https://github.com/ecjoliver/marineHeatWaves) (Python;
in `detect`, the baseline is the whole record unless `climatologyPeriod` is set, and `alternateClimatology` takes the
threshold from another series) and [heatwaveR](https://robwschlegel.github.io/heatwaveR/) (R) follow Hobday et al.
[1, 6]; the [Marine Heatwave Tracker](https://www.marineheatwaves.org/tracker.html) maps current events [6].

---

## 3. Impacts and teleconnections

**Ecological damage depends on the organisms, not only on the category.** Western Australia 2011 (Category IV) wiped out
kelp along more than 100 km of coast, replaced by turf algae; the moderate Mediterranean 1999 MHW killed 26–62 % of the
*Eunicella singularis* colonies around Menorca, while the severe Santa Barbara 2015 event (5.10 °C) left giant kelp
largely unharmed; after the Great Barrier Reef 2016 MHW (II), only 8.9 % of 1,156 reefs escaped bleaching [2].

**The Mediterranean shows how MHWs become recurrent.** It warmed by 0.38 °C per decade over 1982–2019 [6]. In 1982–1986
only 10 % of its surface had a strong (II) MHW; in 2015–2019, 99.99 % had at least a strong one and 55 % a severe one
[6]. These five years brought mass mortalities of 50 taxa in 8 phyla, from the surface to 45 m, and mortality incidence
was significantly related to the MHW days [6].

**The Black Sea warms faster still.** In 0.05° satellite SST over 1982–2020 (baseline: the whole record), it warmed by
0.65 ± 0.07 °C per decade (0.56 °C per decade over 1982–2024 in the Copernicus indicator, see
[variability](../ocean/physics/variability.md)); MHW frequency rose by 1.4 ± 0.3 events and duration by 2.8 ± 1.3 days
per decade, and over two-thirds of the events fell in 2010–2020 [8]. The most intense event reached 6.02 °C (above the
threshold, as the authors define intensity) near the Danube in April–May 2018 [8]. Annual MHW frequency correlated with
annual mean SST (R = 0.90), weakly with ENSO (R = 0.22) [8]. See Black Sea ([ocean](../ocean/regions/black-sea.md),
[atmosphere](../atmosphere/regions/black-sea.md)).

**MHWs touch fisheries, oxygen and production.** They caused fishery closures, range shifts and lower chlorophyll
through stronger stratification [3]; their effect on oxygen ([hypoxia](../ocean/biogeochemistry/hypoxia.md)) is not
quantified by the sources read here.

---

## 4. Does a model reproduce it?

**Detect MHWs in the model and in the observations with exactly the same method**: algorithm, parameters, baseline
years, grid and period, each dataset with its own climatology and threshold [1, 5]. Plecha and Soares regridded OISST
and 16 CMIP6 models to 1° (1982–2014, baseline 1983–2012), which changed the OISST metrics by only 0.05 events/yr, 0.26
d and 0.01 °C [5]. A baseline shorter than 30 years [1] must be stated: the threshold depends on its trend [6, 7].

**A model's own threshold removes its mean SST bias, but not its variance bias.** Our reasoning from the definition:
with its own threshold, a uniform warm bias creates no MHW and the metrics depend on the variance and persistence of the
anomalies; with the observed threshold (`alternateClimatology`), a warm bias of a fraction of $\Delta T$ creates
spurious MHW days and a cold bias removes them. In CMIP6, ACCESS-ESM1-5 has too few and too weak MHWs, possibly linked
to its cold SST bias; NESM3 more and stronger ones, possibly linked to excess downward energy flux [5]. CMIP6 repeats
the CMIP5 biases, and Plecha and Soares call for high-resolution models [5]; coarse grids and long averages lower the
intensity [1].

| Diagnostic | What a good model shows | How to read it | Example |
| ---------- | ----------------------- | -------------- | ------- |
| **Maps of mean frequency, duration, intensity** | About 2 events/yr, 10–20 d, larger intensity on boundary currents and the equatorial Pacific, as in OISST [3, 5] | Report bias, MAE and spatial correlation per metric. CMIP6 multi-model mean: 1.56 vs 1.97 events/yr, ~25 vs ~12 d, 0.24 vs 0.35 °C above threshold [5] | [Plecha and Soares 2020, Fig. 2 and Table 1](https://iopscience.iop.org/article/10.1088/1748-9326/abc847): maps of the three metrics for each CMIP6 model, the ensemble mean and OISST, 1982–2014 |
| **Area-mean annual time series and trends** | Same interannual peaks (El Niño years) and trends of the right sign and size [3, 5] | Use a robust slope (Theil–Sen) and a Mann–Kendall test. Observed 1982–2014: +0.52 events and +1.8 d per decade; the CMIP6 duration trend is three times too large [5] | [Oliver et al. 2018, Fig. 1](https://www.nature.com/articles/s41467-018-03732-9/figures/1): global maps and time series of MHW count, intensity, duration and SST from OISST, with and without ENSO |
| **Event case study** | The known event at the right time, with similar duration, peak and category [2] | Plot SST, climatology, threshold and categories for one box; compare $i_{max}$, $D$ and $i_{cum}$ | [Hobday et al. 2018, Fig. 3](https://tos.org/oceanography/article/categorizing-and-naming-marine-heatwaves): SST anomaly maps and daily category time series for 10 events in OISST |
| **Fraction of area per category and year** | Most MHW days moderate; the strong-to-extreme area rising in El Niño years [2] | Count the fraction of ocean whose maximum yearly category is I, II, III or IV | [Hobday et al. 2018, Fig. 5](https://tos.org/oceanography/article/categorizing-and-naming-marine-heatwaves): fraction of the ocean by maximum MHW category per year, 1982–2016 |
| **Sensitivity to the baseline** | Same conclusions under a fixed and a moving baseline, or a clear statement of which one is used [7] | MHW days with a fixed baseline grow with the trend; with a moving baseline they stay near 12 % of the year (43.1 d/yr in satellite SST, 2002–2021) [7] | [Rosselló et al. 2023, Fig. 2](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2023.1168368/full): Mediterranean MHW days and anomaly with fixed and moving baselines, satellite against 22 CMIP6 models |
| **Composites on climate modes** | Higher MHW occurrence where the observed composite shows it (e.g. El Niño in the eastern Pacific) [4] | Compare the MHW likelihood in positive and negative phases of each index (Niño 3.4, NAO, PDO...) | [Holbrook et al. 2019, Fig. 3](https://www.nature.com/articles/s41467-019-10206-z/figures/3): share of MHW days enhanced or suppressed by four climate modes, and a world map of the dominant mode |
| **MHW days with depth** | Fewer MHW days with depth, as in loggers [6] | Use the same baseline at every depth; a short in situ baseline raises the threshold [6] | [Garrabou et al. 2022, Fig. 1](https://doi.org/10.1111/gcb.16301): MHW categories over the Mediterranean and MHW days from 0 to 40 m at seven sites |

---

## 5. Pitfalls

- **The baseline changes everything**: a fixed baseline makes MHW days grow with warming until they saturate; a moving
  one keeps them rare [7]. Some studies use the whole record as baseline [8], which also hides part of the trend. Always
  state the years.
- **Intensity relative to what**: Hobday et al. measure intensity from the climatological mean [1, 2]; Plecha and
  Soares, and Mohamed et al., from the threshold [5, 8]. Their numbers differ by $\Delta T$.
- **Different datasets, different metrics**: monthly or coarse data smooth out short, intense events; in situ loggers
  show more variability but, in one case, a lower peak than daily satellite SST [1]. Compare like with like.
- **5 days hides heat spikes**: in the stratified Mediterranean, coastal temperature changes by up to 10 °C in a day, so
  lethal heat may never last 5 days above the threshold [6].
- **Annual statistics of long events**: an event crossing a year boundary is assigned to its start year [3], and a
  warmer climate merges events into multi-year ones, so frequency can fall while MHW days rise [5].
- **SST error**: the satellite interpolation error (0.25 °C in winter, 0.09 °C in summer in the Mediterranean) can split
  one event into two [7].

---

## 6. Sources

[1] Hobday, A. J., Alexander, L. V., Perkins, S. E., et al. (2016). A hierarchical approach to defining marine
heatwaves. Progress in Oceanography, 141, 227–238. https://doi.org/10.1016/j.pocean.2015.12.014 (accepted manuscript:
https://plymsea.ac.uk/id/eprint/7115/)

[2] Hobday, A. J., Oliver, E. C. J., Sen Gupta, A., et al. (2018). Categorizing and naming marine heatwaves.
Oceanography, 31(2), 162–173. https://doi.org/10.5670/oceanog.2018.205

[3] Oliver, E. C. J., Donat, M. G., Burrows, M. T., et al. (2018). Longer and more frequent marine heatwaves over the
past century. Nature Communications, 9, 1324. https://doi.org/10.1038/s41467-018-03732-9

[4] Holbrook, N. J., Scannell, H. A., Sen Gupta, A., et al. (2019). A global assessment of marine heatwaves and their
drivers. Nature Communications, 10, 2624. https://doi.org/10.1038/s41467-019-10206-z

[5] Plecha, S. M., & Soares, P. M. M. (2020). Global marine heatwave events using the new CMIP6 multi-model ensemble:
from shortcomings in present climate to future projections. Environmental Research Letters, 15, 124058.
https://doi.org/10.1088/1748-9326/abc847

[6] Garrabou, J., Gómez-Gras, D., Medrano, A., et al. (2022). Marine heatwaves drive recurrent mass mortalities in the
Mediterranean Sea. Global Change Biology, 28(19), 5708–5725. https://doi.org/10.1111/gcb.16301

[7] Rosselló, P., Pascual, A., & Combes, V. (2023). Assessing marine heat waves in the Mediterranean Sea: a comparison
of fixed and moving baseline methods. Frontiers in Marine Science, 10, 1168368.
https://doi.org/10.3389/fmars.2023.1168368

[8] Mohamed, B., Ibrahim, O., & Nagy, H. (2022). Sea surface temperature variability and marine heatwaves in the
Black Sea. Remote Sensing, 14(10), 2383. https://doi.org/10.3390/rs14102383
