# Air–sea interaction

**Last checked: 2026-12-01** · 10 sources

## In short

The ocean and the atmosphere exchange heat (radiation, sensible and latent heat), fresh water (evaporation,
precipitation) and momentum (wind stress) at the sea surface. These fluxes set the sea surface temperature (SST), the
mixed layer and the wind-driven circulation, and they are what an ocean model receives from the atmosphere. They are
rarely measured directly: almost every flux in a model or a product comes from bulk formulae that use the wind, the air
temperature, the humidity and the SST [1, 2]. The number to remember is the accuracy: about 10 W/m² is needed on monthly
to seasonal scales, yet flux products disagree by more than 30 W/m² in the Indo-Pacific warm pool and none closes the
global budget without adjustment [2].

---

## 1. Theory

**The net heat flux is the sum of four terms.** With fluxes counted positive into the ocean [1, 2]:

$$Q_{net} = Q_{SW} - Q_{LW} - Q_{lat} - Q_{sen}, \qquad Q_{SW} = (1-\alpha)\,SW^{\downarrow}, \qquad Q_{LW} = \epsilon\,(\sigma T_s^4 - LW^{\downarrow})$$

The net shortwave $Q_{SW}$ heats the ocean; the net longwave $Q_{LW}$, the latent heat $Q_{lat}$ (evaporation) and the
sensible heat $Q_{sen}$ (air–sea temperature difference) usually cool it [1]. The albedo $\alpha$ is 0.03–0.06 when the
sun is high and approaches 0.3 at low sun; COARE uses a fixed 0.055 [1] and the forcing set of [7] 0.066; the
radiation-weighted ocean mean (0.074–0.078) is in [radiation](radiation.md). Over a year and the whole ocean, solar
heating should nearly balance the three losses; because ice-covered seas are left out, the ice-free mean of $Q_{net}$
should be within 2–3 W/m² of zero [2]. In practice, the global means of the reviewed products range from −16 W/m²
(JRA55) to +25 W/m² (OAFlux-1x1 with CERES radiation) [2]. Radiation and clouds are in [radiation](radiation.md). Sign
conventions differ: [1] counts the losses as positive magnitudes, NEMO counts heat and stress positive into the ocean
but $E$ positive as a loss [8], and the IFS counts fluxes positive downward, so its evaporation is negative [4].

**The magnitudes vary by an order of magnitude in space and time.** The annual-mean insolation at the equator peaks at
230–255 W/m² depending on the product [7]. The western boundary currents lose the most heat: the Gulf Stream loses close
to 400 W/m² in the winter mean, and cold-air outbreaks drive latent plus sensible losses above 1200 W/m² [3]. The ocean
gains heat and fresh water in the tropics and gives them back in the subtropics [2].

**Bulk formulae turn mean variables into turbulent fluxes.** Models do not resolve the turbulence near the surface, so
the fluxes are written with transfer coefficients [1, 2]:

$$\boldsymbol{\tau} = \rho\, C_D\, S\, (\mathbf{U} - \mathbf{U}_s), \qquad Q_{sen} = \rho\, c_p\, C_H\, S\, (T_s - \theta_a), \qquad Q_{lat} = \rho\, L_v\, C_E\, S\, (q_s - q_a), \qquad E = Q_{lat}/L_v$$

$S$ is the wind speed relative to the surface current $\mathbf{U}_s$, with a gustiness term for light convective
winds [1]; $q_s$ is the saturation humidity at the SST, reduced by 2 % for salt [8]. $L_v \approx 2.5\times10^6$ J/kg
falls with temperature; a constant $L_v$ overestimates the tropical latent loss by 3 %, about 4 W/m² [7]. The
coefficients follow Monin–Obukhov similarity (log profile, roughness length $z_0$, stability function) [1, 3]; see
[boundary layer](boundary-layer.md).

**The drag coefficient depends on the waves.** Over the sea, $z_0$ is the sum of a smooth-flow term ($\propto \nu/u_*$,
growing as the wind weakens) and a Charnock term $z_0 = \alpha_{Ch}\, u_*^2/g$ for the short waves, which carry most of
the stress above about 4 m/s; $C_D$ thus has a minimum near 3 m/s [3]. $C_D$ depends strongly on wind speed, $C_E$ and
$C_H$ only weakly [1]. Swell at low winds lowers the drag below the COARE curve [3].

**COARE and ECMWF are the two families used in ocean forcing.** COARE 3.0 (Fairall et al. 2003, as cited in [1, 3]) uses
a wind-dependent Charnock coefficient; its coefficients match about 15,000 hours of direct fluxes within ±5 % on average
for 2–20 m/s, with a 25 % scatter for single hours [1]. COARE 3.5 was refitted with 15 months of buoy fluxes in the Gulf
Stream at 0–23 m/s [1]. ECMWF takes its Charnock coefficient from the wave model (0.018 without it), keeps
smooth-surface roughness for heat and moisture (little wind dependence above 4 m/s), and adds a sea-state term from
cycle 49r1 [4]. A wind-dependent fit of the ECMWF wave-age drag agrees closely with the COARE 4.0 drag [3]. Above about
24 m/s, and below 4 m/s, all coefficients stay uncertain [2].

**The algorithm matters as much as the input.** The same reanalysis variables give different fluxes in different
algorithms. COARE 3.0 is the weakest: the ERA-Interim algorithm is within 5 W/m² of it, MERRA and CFSR give 12 and 8
W/m² more turbulent loss, and NCEP-1 up to 40 W/m² more in the subtropics [2]. COARE v4, with separate fits for $C_E$
and $C_H$, gives a stronger $Q_{lat}+Q_{sen}$ at all latitudes, by up to 20 W/m² at 30–40° [2]. Inverse budget studies
point to latent heat being underestimated by about 15 % in flux products [2].

**Skin and bulk SST are not the same.** The bulk formulae of COARE and ECMWF need the skin temperature [8]. A cool skin
less than 1 mm thick forms on top, and at low wind a daytime warm layer a few metres thick [4]. The skin–subskin
difference tends to −0.14 K above about 6 m/s, and satellite SST algorithms use −0.17 K as a global offset [1]. In the
tropics the cool skin reduces $Q_{net}$ by about 10 W/m² on average and the warm layer raises it by about 5 W/m² [1].
The NCAR (CORE) formulae expect the bulk SST of the model's first level; COARE and ECMWF should be run with their
cool-skin and warm-layer schemes switched on [8].

**The freshwater flux is $E - P - R$.** Evaporation links the heat and water budgets, since every kilogram evaporated
costs $L_v$ joules [2]. Over the ocean the long-term $E/P$ is about 1.1 in most reanalyses: the excess is returned by
river runoff $R$ [2]. Precipitation is the weakest term: products disagree most under the ITCZ and the SPCZ [2]. In an
ocean model the freshwater flux enters as a salt flux or a volume flux, and errors in it drift the salinity, because
nothing in nature links precipitation to the local salinity [6].

**Wind stress drives the ocean, and its curl drives vertical motion.** The stress magnitude sets mixing and Ekman
transport; its curl $\partial\tau_y/\partial x - \partial\tau_x/\partial y$ sets Ekman pumping: in the Northern
Hemisphere a positive curl drives upwelling, a negative curl downwelling, and the reverse in the Southern Hemisphere
[2]. Ekman dynamics are in [circulation](../../ocean/physics/circulation.md). Using the wind relative to the current
changes the stress by about ±0.005 N/m² on average, up to 0.02–0.025 N/m² over strong currents, and changes the stress
gradients that set the curl [1].

**Gas exchange** (oxygen, CO₂) and its transfer velocity are explained in
[oxygen](../../ocean/biogeochemistry/oxygen.md).

**SST feeds back on the fluxes.** A warm SST anomaly loses more heat, so the net feedback is mostly a damping: 28 W/m²/K
in winter and 5 W/m²/K in early summer over the North Pacific, about 33 and 9 W/m²/K over the extratropical North
Atlantic [9]. It is weaker when the air above adjusts to the anomaly, and positive where a warm SST weakens the wind
(tropical western North Atlantic in winter) or thins the stratocumulus (Namibian deck in autumn); low clouds and fog
nearly double the decay time of North Pacific anomalies in May–July, from 2.8 to 5.3 months [9]. The damping is strong
at small scales, 50–100 W/m²/K under strong winds, and weak at basin scale, about 5 W/m²/K [6].

**An ocean model forced by a reanalysis sees a prescribed atmosphere.** The forcing gives the 10 m wind, 2 m air
temperature and humidity, downward radiation, precipitation and pressure; the model computes the turbulent fluxes and
the upward longwave with its own SST and currents [6, 7, 8]. This is an implicit restoring: with the same forcing, a
prescribed observed SST gives a global imbalance of +10.4 W/m², the free model SST +0.9 W/m² [7]. The price: the
atmosphere acts as an infinite heat reservoir, and coupled feedbacks such as those of [ENSO](../../phenomena/el-nino.md)
are lost [6].

**ERA5 and an IFS forecast are not the same forcing.** ERA5 freezes IFS cycle 41r2 from 1940 on, prescribes its SST
(HadISST2 before September 2007), and takes its fluxes from short forecasts started at 06 and 18 UTC, not from analyses;
its instantaneous surface stress is too low over the oceans [5]. The operational IFS changes cycle with time; its
forecasts are coupled to NEMO, from an SST analysis (OCEAN5 in the tropics, OSTIA elsewhere) that represents the bulk
SST [4]. Products, variables and units: [ECMWF](../../../datasets/ecmwf.md).

**Relaxation and flux corrections hide forcing errors.** A forced model often adds a restoring term
$\frac{dQ}{dT}(T_{model} - SST_{obs})$, typically −40 W/m²/K, a 2-month time scale for a 50 m mixed layer, and a weak
sea surface salinity restoring [8]. Salinity restoring has no physical basis and is best kept weak: it acts as a
correction of precipitation [6]. In one global hindcast it amounted to about 40 mm/yr, more than the forcing differences
being tested [7]. Forcing sets are also corrected by hand: winds increased, tropical humidity reduced and tropical
shortwave reduced by 7 %, to reach a near-zero global imbalance [7].

**Forcing errors become SST biases.** Weak winds give less vertical [mixing](../../ocean/physics/mixing.md): warm
surface water stagnates and a tropical SST warm bias appears; drying the tropical air left it near +0.5 °C, and stronger
winds cooled the SST almost everywhere [7]. In summer the shallow mixed layer stores a flux error in a few metres, so
the SST error is larger than in winter (our reasoning from the mixed-layer budget; see
[stratification](../../ocean/physics/stratification.md)). Reanalysis winds carry their own biases: ERA-Interim and ERA5
mean winds differ from ASCAT by up to 0.5 m/s per component, with too strong westerlies poleward of 30°, too strong
easterlies but too weak convergence into the ITCZ in the tropics, and a stress curl too cyclonic at mid and high
latitudes [10]. Errors also compensate: two forcing sets gave similar evaporation, one through stronger winds, the other
through drier air, so a correct latent flux does not prove a correct forcing [7].

---

## 2. Across regions

**The tropics, the western boundary currents and enclosed seas show three regimes.** In the tropics the ocean gains heat
and fresh water, but this is where products disagree most: more than 30 W/m² of spread in the Indo-Pacific warm pool,
larger than the mean [2]. Reanalysis turbulent fluxes depart most from buoys above 20 °C [2], and reanalysis winds
converge too weakly into the ITCZ [10]. The western boundary currents lose the most heat (§ 1), in episodes of cold-air
outbreaks [1, 3]; few buoys sample them, a 0.25° product gives stronger losses there than reanalyses [2], and reanalysis
stress curl lacks the imprint of their SST fronts [10]. In an enclosed sea, the long-term surface fluxes must balance
the strait exchanges and the rivers, so a small basin-wide forcing bias accumulates in the heat and salt content (our
reasoning). Details of the Black Sea are in [Black Sea](../regions/black-sea.md) and [Black Sea
(ocean)](../../ocean/regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Global and regional heat budget closure** | Whether a set of fluxes is consistent | Integrate $Q_{net}$ over the ice-free ocean (target within 2–3 W/m²) and $E-P$ against runoff ($E/P\approx1.1$) [2] | [Yu 2019, Fig. 4 and 7](https://repository.library.noaa.gov/view/noaa/27152/noaa_27152_DS1.pdf): the spread of 12 $Q_{net}$ products, and the global energy and freshwater budgets of each product |
| **Spread among flux products** | Where the fluxes are uncertain | Map the standard deviation of annual means across products; a model outside the spread is suspect, one inside it is not proven right [1, 2] | [Cronin et al. 2019, Fig. 1](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2019.00430/full): annual-mean $Q_{net}$ and wind stress curl, and the spread of 10–12 products for each term |
| **Fluxes against buoys** | Bias and random error of a product at reference sites | Compare daily fluxes with OceanSITES moorings (net heat flux accurate to about 8 W/m²); remember that buoy turbulent fluxes are themselves computed with COARE, and that most buoys are tropical [1, 2] | [Cronin et al. 2019, Fig. 4](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2019.00430/full): bias and RMSE of J-OFURO3 latent and sensible heat fluxes at each buoy, 2002–2013 |
| **Wind and stress against scatterometers** | Biases of the wind forcing and of its curl | Compare stability- and density-corrected winds with ASCAT, relative to the surface current; look at the mean curl, not only the speed [10] | [Belmonte Rivas & Stoffelen 2019, Fig. 7](https://os.copernicus.org/articles/15/831/2019/): annual mean and eddy stress curl from ASCAT and its differences with ERA-Interim and ERA5 |
| **SST bias against forcing anomalies** | Whether an SST error comes from the forcing | Map the model-minus-observed SST next to the flux or wind differences between forcing sets; test by changing one variable at a time [7] | [Brodeau et al. 2010, Fig. 12](https://archimer.ifremer.fr/doc/00000/11154/14032.pdf): SST bias against climatology for hindcasts driven by forcing sets with different winds, humidity and radiation |
| **Seasonal cycle of $Q_{net}$** | Timing and amplitude of heating and cooling | Compare the monthly $Q_{net}$ of the forcing with a mooring; a phase or amplitude error maps onto the mixed-layer and SST cycle | [OceanSITES Papa flux data (PMEL ERDDAP)](https://data.pmel.noaa.gov/pmel/erddap/tabledap/ocs_papa_flux.graph): the hourly net heat flux QNET at Station Papa, which the page plots over any period |

---

## 4. Pitfalls

- **Sign conventions**: positive into the ocean (NEMO, except $E$), losses as positive magnitudes ([1]), positive
  downward (IFS, ERA5). Check each term before summing [1, 4, 8].
- **Accumulated fields**: ERA5 fluxes are accumulations over the hour ending at the time stamp, from forecasts. Divide
  J/m² by 3600 s for W/m² [5]; details in [ECMWF](../../../datasets/ecmwf.md).
- **Bulk formula and SST must match**: COARE and ECMWF expect a skin SST; NCAR (CORE) the bulk SST [8]. The skin effects
  are worth 5–10 W/m² in the tropics [1].
- **Same variables, different algorithm**: changing the bulk algorithm can change the turbulent loss by 5–40 W/m² [2].
  Report which one the model uses.
- **Buoys are not truth for the algorithm**: buoy turbulent fluxes are computed with COARE 3.0, so agreement with buoys
  does not test the algorithm, and buoys under-sample cold water and the western boundary currents [2].
- **Restoring and compensation hide errors**: relaxation, the implicit damping of bulk formulae, and errors that cancel
  (stronger winds with moister air) keep a forced model near observations. A good SST does not prove good fluxes [6, 7].
- **Forecast forcing is not homogeneous**: a trend in a forecast-forced run can be an IFS upgrade (see
  [ECMWF](../../../datasets/ecmwf.md)).
- **Low and extreme winds**: transfer coefficients are least certain below 4 m/s and above about 24 m/s [2], and
  satellite winds have errors of 0.6–1.6 m/s, or 13–26 W/m² in $Q_{net}$ for swath data [1].

---

## 5. Sources

[1] Cronin, M. F., Gentemann, C. L., Edson, J., et al. (2019). Air-sea fluxes with a focus on heat and momentum.
Frontiers in Marine Science, 6, 430. https://doi.org/10.3389/fmars.2019.00430

[2] Yu, L. (2019). Global air–sea fluxes of heat, fresh water, and momentum: Energy budget closure and unanswered
questions. Annual Review of Marine Science, 11, 227–248. https://doi.org/10.1146/annurev-marine-010816-060704
(accepted manuscript: https://repository.library.noaa.gov/view/noaa/27152)

[3] Edson, J. B. (2009). Review of air-sea transfer processes. In Proceedings of the ECMWF Workshop on
Ocean-Atmosphere Interactions, 10–12 November 2008. ECMWF.
https://www.ecmwf.int/sites/default/files/elibrary/2009/9260-review-air-sea-transfer-processes.pdf

[4] ECMWF. (2024). IFS Documentation CY49R1 – Part IV: Physical processes. ECMWF.
https://doi.org/10.21957/c731ee1102

[5] ECMWF. ERA5: data documentation. Copernicus Knowledge Base.
https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation (accessed 2026-12-01)

[6] Griffies, S. M., Biastoch, A., Böning, C., et al. (2009). Coordinated Ocean-ice Reference Experiments (COREs).
Ocean Modelling, 26(1–2), 1–46. https://doi.org/10.1016/j.ocemod.2008.08.007

[7] Brodeau, L., Barnier, B., Treguier, A.-M., et al. (2010). An ERA40-based atmospheric forcing for global ocean
circulation models. Ocean Modelling, 31(3–4), 88–104. https://doi.org/10.1016/j.ocemod.2009.10.005

[8] Madec, G., & the NEMO System Team. (2023). NEMO Ocean Engine Reference Manual (v4.2.1). Zenodo.
https://doi.org/10.5281/zenodo.8167700

[9] Park, S., Deser, C., & Alexander, M. A. (2005). Estimation of the surface heat flux response to sea surface
temperature anomalies over the global oceans. Journal of Climate, 18(21), 4582–4599.
https://doi.org/10.1175/JCLI3521.1

[10] Belmonte Rivas, M., & Stoffelen, A. (2019). Characterizing ERA-Interim and ERA5 surface wind biases using
ASCAT. Ocean Science, 15, 831–852. https://doi.org/10.5194/os-15-831-2019
