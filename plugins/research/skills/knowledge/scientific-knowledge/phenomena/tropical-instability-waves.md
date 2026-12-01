# Tropical instability waves

**Last checked: 2026-12-02** · 7 sources

## In short

Tropical instability waves (TIWs) are westward-propagating meanders of the sea surface temperature (SST) front on the
northern edge of the equatorial cold tongue, in the Pacific and the Atlantic. They grow from the shear and the density
fronts of the equatorial currents, and appear on satellite SST as a train of cusps [1, 3]. They matter because they stir
heat towards the equator, which warms the cold tongue, and because they modulate
[nutrients](../ocean/biogeochemistry/nutrients.md), chlorophyll and the surface winds [2, 4, 7]. The numbers to
remember, for the eastern Pacific: a period of 20–40 days, a wavelength of 1000–2000 km and a westward phase speed of
about 0.5 m/s [1]. Coupled models with a 1° ocean make them too weak [5].

---

## 1. Mechanism

**The equatorial currents are unstable.** In the Pacific, the westward South Equatorial Current (SEC, 10°S–4°N) lies
between the eastward Equatorial Undercurrent (EUC) on the equator and the North Equatorial Countercurrent (NECC, 4–9°N);
their shear feeds the waves by **barotropic instability**, and the density front north of the cold tongue by
**baroclinic instability** [1, 5]. Mean currents: [circulation](../ocean/physics/circulation.md).

**Which source dominates depends on the basin and the model.** In a 10 km coupled Pacific model, both instabilities feed
anticyclonic eddies, which in turn strengthen both [1]. An idealised Atlantic model (1/4° in the western equatorial
band) finds mainly barotropic instability between the EUC and the northern SEC, with part of the energy radiated
downward and poleward and a surface signal like a Yanai wave [3].

**The cusps are drawn by tropical instability vortices.** Anticyclonic, warm-core mesoscale eddies north of the equator
(TIVs) pull cold, salty equatorial water northward on their western side, which draws the cusps; a model must resolve
them [1].

**Their scales differ between the basins and between studies.** Part of the spread comes from where a wave is seen: one
crossing its growth region looks longer and faster [3]. The Pacific values of [1, 2] are background numbers quoted in
their introductions, not their own results.

| Property            | Pacific                                              | Atlantic                                          |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------- |
| Period              | 20–40 days [1]; 15–40 days (Lyman et al. 2007, as cited in [2]) | about 25 days (moored velocity at 0°, 28°W) [3] |
| Wavelength          | 1000–2000 km [1]; 600–2000 km [2]                     | 600–1200 km [3]                                   |
| Phase speed (west)  | about 0.5 m/s [1]; 0.2–0.6 m/s [2]                    | 0.2–0.5 m/s [3]                                   |
| Latitudes           | 4°S–4°N, strongest north of the equator [2, 5]        | both sides (4°S and 4°N in satellite images) [3]  |
| Season              | August–December, absent in El Niño years [1]          | May to January, peak May–July [3, 6]              |

**The strength follows the currents and the SST front.** Weaker currents and a weaker meridional SST gradient give
weaker TIWs; La Niña favours them and El Niño weakens them, and the 2021 Atlantic Niño gave an extremely weak and
delayed Atlantic season [6]. ENSO itself is in [El Niño](el-nino.md).

---

## 2. How it is measured

**Satellite SST, preferably microwave.** TIWs were first identified on satellite infrared images (Legeckis 1977, as
cited in [1, 3]), which clouds often block. Microwave radiometers (TRMM TMI; AMSR-E from June 2002) see through clouds
with a footprint of about 50 km [4]; TMI SST at 0.25° correlates at 0.91–0.96 with daily TAO temperatures [2]. Products:
[NOAA OISST](https://www.psl.noaa.gov/data/gridded/data.noaa.oisst.v2.highres.html) (0.25°, daily), [REMSS OI
SST](https://www.remss.com/measurements/sea-surface-temperature/oisst-description/); errors in
[observations](../ocean/evaluation/observations.md). Atlantic TIWs are clearest at 1°N in SST, salinity and chlorophyll
and at 4°N in sea level [6].

**Moorings give the velocities and the heat flux.** TAO/TRITON (Pacific) and PIRATA (Atlantic) currents, combined
with satellite SST gradients, give the eddy advection $\overline{u'T'_x}$ and $\overline{v'T'_y}$ (primes: departures
from the mean; subscripts: derivatives in $x$ and $y$; overbar: time mean) [2, 6]. Data:
[PMEL](https://www.pmel.noaa.gov/tao/drupal/disdel/).

**Band-pass filtering isolates the waves.** There is no standard index; each study filters, then takes the std:

| Study                 | Time band           | Zonal band          | Variable and place                         |
| --------------------- | ------------------- | ------------------- | ------------------------------------------ |
| Wittenberg et al. [5] | 7–90 days           | 5–25° longitude     | daily SST, std map of the tropical Pacific |
| Tuchen et al. [6]     | 20–50 days          | 4–20° longitude     | SST, SSS, Chl-a at 1°N; sea level at 4°N   |
| Jochum et al. [2]     | 7–51 days (Hanning) | none (moorings)     | mixed-layer currents and TMI SST at TAO sites |

The zonal band separates TIWs from Kelvin waves [5]; filtering is in [variability](../ocean/physics/variability.md).

---

## 3. Impacts and teleconnections

**They warm the cold tongue.** By stirring warm off-equatorial water towards the equator, TIWs heat the equatorial mixed
layer by +0.8 °C/month at 0°N, 140°W and +2.8 °C/month at 0°N, 110°W (observed, 2002–2005), about 25 % of it by zonal
advection at 110°W [2]. Early Atlantic mooring estimates of the equatorward eddy heat flux reached about 100 W/m² in the
upper 50 m (Weisberg and Weingartner 1988, as cited in [3]), but in the Atlantic model the vertical eddy flux
compensates much of it, leaving less than 30 W/m² in the upper 20 m even in summer [3]. In a Pacific model about 50 % of
the equatorial air–sea heat flux enters the thermocline through TIWs (Jochum and Murtugudde 2006, as cited in [2]). See
[mixing](../ocean/physics/mixing.md).

**They feed back on ENSO and on the Atlantic cold tongue.** Stronger in La Niña than in El Niño, TIWs act as an
asymmetric negative feedback, with a warming effect about 60 % stronger during La Niña (An 2008, as cited in [6]). A
decadal strengthening of Atlantic TIWs has been linked to lateral eddy warming of the cold tongue (Tuchen et al. 2022,
as cited in [7]).

**They shape nutrients and chlorophyll.** TIWs advect nitrate and chlorophyll meridionally and bring mixing events
and fronts that supply nutrients from below [7]. In a Pacific model, TIW-induced chlorophyll changes the penetration
of sunlight enough to make ENSO 27 % stronger (Tian et al. 2019, as cited in [6]). See
[phytoplankton](../ocean/biogeochemistry/phytoplankton.md).

**The atmosphere responds to the SST cusps.** Surface winds are stronger over warm water, which destabilises the
boundary layer; the stress divergence follows the downwind SST gradient and the curl the crosswind gradient [4]. Low
clouds form over the warm meanders of the Pacific front (Deser et al. 1993, as cited in [4]), and the wind response
damps the TIWs by about 10 % (Pezzi et al. 2004, as cited in [4]). See [air–sea
interaction](../atmosphere/physics/air-sea-interaction.md).

---

## 4. Does a model reproduce it?

**Resolution and viscosity come first.** GFDL coupled models with a 1° ocean (0.33° in latitude at the equator) all
simulate TIW SST variability weaker than observed; CM2.1 also puts its peak at 155°W instead of 110°W, 3°N [5]. A 10 km
grid has been suggested (Marchesiello et al. 2011, as cited in [5]), and the 10 km GFDL-CM2.6 has much stronger TIWs
[5]. The idealised Atlantic model reproduces the observed scales with a ten times smaller viscosity than an earlier
model [3]. In 11-day forecasts, a ~100 km ocean keeps the ~1000 km TIW structure set by data assimilation, but only a 10
km ocean adds the mesoscale variations of a 1/100° satellite product (SST std about 0.1 °C larger) [1].

**Weak TIWs belong to the mean-state biases.** Weak TIWs are one of the longstanding tropical Pacific biases of coupled
models, next to the too strong cold tongue of [El Niño](el-nino.md); in GFDL models they may explain part of the too
strong residual cooling at the equator [5]. Models also underestimate the wind response to mesoscale SST by a factor of
two to four [4].

| Diagnostic | What a good model shows | How to read it | Example |
| ---------- | ----------------------- | -------------- | ------- |
| **Map of band-passed SST std** | Maximum north of the equator near 110°W, 3°N in the Pacific [5] | Compare the amplitude and the longitude of the maximum; a peak too far west or too weak points to weak shear or too much viscosity [5] | [Wittenberg et al. 2018, Fig. 18](https://repository.library.noaa.gov/view/noaa/25285/noaa_25285_DS1.pdf): std of filtered SST in OISST and four GFDL models |
| **Hovmöller of filtered SST or sea level** along 1–4°N | Westward-propagating crests, active in the TIW season of the basin [1, 6] | Slope gives the phase speed, crest spacing the wavelength; look for the season and the El Niño or Atlantic Niño gap | [Tuchen et al. 2024, Fig. 6](https://repository.library.noaa.gov/view/noaa/56466/noaa_56466_DS1.pdf): anomalous 2021 Atlantic TIW season in SST, SSS, Chl-a and sea level |
| **Frequency spectrum and eddy kinetic energy** at a mooring | A peak in the TIW band (about 25 days at 0°, 28°W) and the observed seasonal cycle of EKE [3] | A peak at the wrong period points to the wrong source current or front | [Jochum et al. 2004, Fig. 4–6](https://www.gfy.ku.dk/~mjochum/tiw.pdf): modelled spectrum of meridional velocity at 0°, 28°W (Fig. 4), observed (Fig. 5) and modelled (Fig. 6) EKE |
| **Eddy heat advection** at TAO sites | +0.8 °C/month at 0°N, 140°W and +2.8 °C/month at 0°N, 110°W [2] | Compare $\overline{u'T'_x}$ and $\overline{v'T'_y}$ with mooring estimates; check the vertical term too [3] | [Jochum et al. 2007, Tables 1–3](https://www.gfy.ku.dk/~mjochum/tiwobsgrl.pdf): observed and modelled TIW temperature advection |
| **Eddy energy conversion** (barotropic and baroclinic) | Barotropic conversion between the SEC and the NECC, baroclinic at the front [1] | Locates the energy source; a model with the wrong source can still have the right amplitude | [Toyoda et al. 2023, Fig. 6–7](https://www.nature.com/articles/s41598-023-41159-5): conversion rates in the 10 km and 100 km runs |
| **SST–wind coupling** | Stress divergence over the SST front, matching scatterometers [1, 4] | Slope of the binned scatter plot of filtered stress against filtered SST; models are usually too weak [4] | [Toyoda et al. 2023, Fig. 2](https://www.nature.com/articles/s41598-023-41159-5): stress divergence of four runs against ASCAT; [Chelton & Xie 2010, Fig. 1](https://tos.org/oceanography/assets/docs/23-4_chelton.pdf): coupling with a 1.125° and a 0.1° ocean (Agulhas and Gulf Stream, not the tropics) |

**Record length.** TIW strength changes with ENSO, Atlantic Niño and decadal variability [6, 7]: compare decades
(OISST 1982–2016 against 100-year runs in [5]). See [metrics](../evaluation/metrics.md) and
[diagnostics](../ocean/evaluation/diagnostics.md).

---

## 5. Pitfalls

- **Monthly means hide them**: TIW heating is submonthly, so a budget from monthly fields puts it into a residual
  together with mixing and solar penetration [5]. Use daily output for TIW diagnostics.
- **Kelvin waves alias in**: they share the intraseasonal periods; filter in zonal wavelength as well as time [5].
- **Gridded SST products differ**: a 1/4° analysis smooths the mesoscale fronts; a 1/100° product adds noise [1].
- **Meridional flux alone overstates the warming**: the vertical eddy flux can cancel much of it [3].
- **SST amplitude can mislead**: a too-cold cold tongue sharpens the SST gradient, so the TIW currents can be weaker
  than the SST std suggests; check velocities or heat fluxes [5].

---

## 6. Sources

[1] Toyoda, T., Urakawa, L. S., Aiki, H., et al. (2023). Effective generation mechanisms of tropical instability
waves as represented by high-resolution coupled atmosphere–ocean prediction experiments. Scientific Reports, 13,
14742. https://doi.org/10.1038/s41598-023-41159-5

[2] Jochum, M., Cronin, M. F., Kessler, W. S., et al. (2007). Observed horizontal temperature advection by tropical
instability waves. Geophysical Research Letters, 34, L09604. https://doi.org/10.1029/2007GL029416

[3] Jochum, M., Malanotte-Rizzoli, P., & Busalacchi, A. (2004). Tropical instability waves in the Atlantic Ocean.
Ocean Modelling, 7, 145–163. https://doi.org/10.1016/S1463-5003(03)00042-8

[4] Chelton, D. B., & Xie, S.-P. (2010). Coupled ocean-atmosphere interaction at oceanic mesoscales. Oceanography,
23(4), 52–69. https://doi.org/10.5670/oceanog.2010.05

[5] Wittenberg, A. T., Vecchi, G. A., Delworth, T. L., et al. (2018). Improved simulations of tropical Pacific
annual-mean climate in the GFDL FLOR and HiFLOR coupled GCMs. Journal of Advances in Modeling Earth Systems, 10,
3176–3220. https://doi.org/10.1029/2018MS001372

[6] Tuchen, F. P., Perez, R. C., Foltz, G. R., et al. (2024). Modulation of equatorial currents and tropical
instability waves during the 2021 Atlantic Niño. Journal of Geophysical Research: Oceans, 129, e2023JC020431.
https://doi.org/10.1029/2023JC020431

[7] Brandt, P., Alory, G., Awo, F. M., et al. (2023). Physical processes and biological productivity in the upwelling
regions of the tropical Atlantic. Ocean Science, 19, 581–601. https://doi.org/10.5194/os-19-581-2023
