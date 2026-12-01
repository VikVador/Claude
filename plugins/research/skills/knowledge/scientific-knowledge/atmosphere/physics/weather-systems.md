# Weather systems

**Last checked: 2026-12-01** · 8 sources

## In short

Weather systems are the cyclones, anticyclones, fronts and local windstorms that carry most of the wind forcing of the
ocean. Extratropical cyclones are synoptic systems (scales of 400–4000 km) that live 2–7 days and travel about 5000 km
along the storm tracks [2]. Smaller maritime systems (polar lows, medicanes, bora) are rarer, but they bring the
strongest winds and heat losses to some seas [3, 4, 5]. Storms mix the upper ocean: a hurricane cools the sea surface by
1–4 °C, mainly by mixing colder water up from below [6]. The number to remember is about 10 days: the lead time of
skilful mid-latitude weather forecasts today, with an intrinsic limit near two weeks [7]; an ocean forecast forced by
these winds cannot do better than its forcing (our reasoning).

---

## 1. Theory

**Other files own the fluxes and the boundary layer.** See [air–sea interaction](air-sea-interaction.md),
[boundary layer](boundary-layer.md), [mixing](../../ocean/physics/mixing.md), and, for the modes that move the storm
tracks, [NAO](../../phenomena/north-atlantic-oscillation.md) and [El Niño](../../phenomena/el-nino.md). This file
covers the systems, their imprint on the ocean, and how well they are forecast.

**Extratropical cyclones grow from baroclinic instability.** They release the potential energy stored in the
equator-to-pole temperature gradient by moving warm air up and poleward [1]. Cyclogenesis is favoured east of mountain
ranges, east of upper-level troughs, along frontal zones, where static stability is weak, at higher latitudes, and where
cold air flows over warm, wet surfaces such as the Gulf Stream [2]. A cyclone that deepens by 24 hPa or more in 24 h is
called explosive, or a "bomb" ([2]; a fixed threshold, not scaled with latitude); regional thresholds are lower, e.g. 20
hPa (north) and 14 hPa (south) per 24 h in the Mediterranean [3]. Deepening rates correlate with the latent heat
released in the warm conveyor belt (the warm, moist airstream that rises ahead of the cold front), and moisture is what
produces the rare, very rapid deepeners [1].

**Cyclones have a life cycle of a few days.** Northern Hemisphere cyclones evolve over 2 to 7 days, most over 3–5 days,
and move east and poleward at 12–15 m/s [2]. Southern Hemisphere cyclones also last 3–5 days; their activity peaks in a
band near 60° S [2]. Two conceptual models describe the fronts [1]. In the Norwegian model, the cold front catches up
with the warm front, the warm sector narrows and the cyclone occludes. In the Shapiro–Keyser model, typical of marine
cyclones, the front fractures, the warm and cold fronts form a "T-bone", a bent-back front wraps around the centre and a
warm-core seclusion forms. Real cyclones span both models [1]. Fronts are synoptic in length but mesoscale in width [2].
Cyclones bring up to 85–90 % of the annual precipitation at some mid-latitude locations, so they also set much of the
freshwater flux into the sea [1].

**Storm tracks are where the jet stream organises the cyclones.** They are the preferred regions of the jet that control
the genesis, movement and decay of synoptic systems [1]. The eddies in turn carry a large part of the poleward energy
and momentum transport and sustain the eddy-driven jet [1]. Baroclinicity grows with the meridional temperature gradient
and falls with the effective static stability; at 50° latitude, latent heating lowers that stability to about 60 % of
its dry value [1]. The Northern Hemisphere has two storm tracks of similar strength, over the North Atlantic and the
North Pacific. The Southern Hemisphere has one, spiralling across the South Atlantic and Indian Oceans [1]. Storm tracks
are strongest in winter, when the temperature gradient is largest, and move poleward in summer [1].

**Anticyclones and blocks set the weather regime.** Over a week or more, one sector can be dominated by a series of
transient cyclones or by blocking anticyclones that stay in place [1]. In the Norwegian and Barents Seas, polar lows are
less frequent during Scandinavian blocking and more frequent under the negative NAO [4].

**Polar lows are short, violent storms of cold-air outbreaks.** They form near sea ice or snow-covered land when very
cold air flows over open water. They are 200–1000 km across, have near-surface winds near or above gale force, and live
12–32 h [4]. Most form poleward of 50° N in the North Atlantic, 40° N in the North Pacific, and between 50 and 65° S
near the ice edge [4]. Baroclinic instability, with strong baroclinicity and low static stability, is their main driver;
the evidence does not support "hurricane-like" polar lows [4]. ERA5 (31 km grid, [ECMWF](../../../datasets/ecmwf.md))
captures more of them than ERA-Interim but underestimates their winds; grids finer than 3 km are recommended to simulate
them [4].

**Mediterranean cyclones are smaller, weaker and shorter-lived than oceanic ones, but cause most extremes there.** Many
form in the lee of the Alps (Gulf of Genoa) and the Atlas, near Cyprus, and over the Aegean and Black seas [3]. Lee
cyclogenesis has two steps: the mountain holds back the cold air of an approaching trough while pressure falls in the
lee, then baroclinic instability builds the lee cyclone [3]. Medicanes are rare (1–3 per year) baroclinic cyclones that
develop a warm core, an eye and spiral bands, over SSTs of 15–23 °C, well below the 26.5 °C of tropical cyclones [3].
Explosive cyclones occur 5–6 times per year, from November to March [3].

**Katabatic and gap winds are cold, dry jets that leave the coast.** The bora blows from the north-east over the ~1 km
high Dinaric Alps onto the Adriatic. Hourly means exceed 20 m/s, with gusts of 50–70 m/s [5]. Severe bora is driven
mainly by the breaking of mountain waves, not by cold air simply falling downslope [5]. It is strongest and most
frequent in winter, when it lasts several days, and it comes with cyclonic flow near the Adriatic and/or a high over
central Europe [5]. Mountain gaps split it into offshore jets separated by wakes [5]. Similar winds blow at more than 25
places in the world [5].

**Tropical cyclones leave a cold wake.** They need SST ≥ 26 °C to form, and they draw their energy from the sea [6]. The
1–4 °C cooling under a hurricane comes mainly from vertical mixing of cooler water into the surface layer [6]. Mixing is
deepest, about 100 m for a category 3 storm, 30–70 km to the right of the track (Northern Hemisphere) for a storm moving
at 5 m/s, where the rotating wind and the wind-driven current are partly in resonance [6]. The cooling under the eye is
smaller than the maximum in the wake behind it [6]. Under Hurricane Frances (2004) the SST fell by 2–3 °C, and the
temperature at 30 m by 2.3 °C [6]. The cooling reduces the heat flux into the storm and so its intensity [6]; coupled
models give weaker tropical cyclones than atmosphere-only models (Smith et al. 2018, as cited in [4]; also [3]).

**How deep a storm mixes depends on the wind and on the stratification.** Price's criterion stops the mixed layer
deepening when its bulk Richardson number reaches 0.6 [6]:

$$\frac{g\,\delta\rho\,d}{\rho_0\,(\delta U)^2} \ge 0.6, \qquad \delta U \approx \frac{\tau}{\rho_0 d}\,\frac{4R}{U_h}\,S$$

where $d$ is the mixed-layer depth, $\delta\rho$ and $\delta U$ the jumps of density and current at its base, $\tau$
the wind stress, $R$ the radius of maximum winds, $U_h$ the translation speed and $S$ an empirical factor (1.2 at
55 km right of the track, 0.4 on the left) [6]. Strong, slow storms over a weakly stratified ocean mix deepest; for
quasi-stationary storms, upwelling must be added [6]. Over a shallow, warm shelf or a thick warm layer, mixing cools
the surface little [6]. The general physics is in [mixing](../../ocean/physics/mixing.md) and
[stratification](../../ocean/physics/stratification.md).

**Storms also remove heat, push water and shape currents.** Polar lows extract large heat fluxes that cool the SST, but
near the ice edge, where the ocean has a temperature inversion, their mixing warms the surface [4]. Katabatic storms
produced dense water in the Irminger Sea boundary current in a 5 km coupled simulation (Gutjahr et al. 2022, as cited in
[4]). Bora jets drive gyres in the Adriatic currents and SST within a few days; with two-way coupling the upward heat
flux is 20 % lower than with one-way coupling [5]. Medicane Ianos (2020) raised storm surges in Greece with sustained
winds of about 40 m/s [3]. Medicanes cool the sea about an order of magnitude less than tropical cyclones in one case,
and coupling changed their track and intensity little [3].

**The atmosphere is chaotic, so forecasts have a limit.** Small errors in the initial state grow until forecasts diverge
[1]. ECMWF forecasts keep an anomaly correlation (ACC) of 500 hPa height above 60 % to about 10 days, against about 7
days some 30 years before 2019 (Simmons and Hollingsworth 2002, as cited in [7]). Ensemble spread saturates at about
10–12 days with today's initial errors, and at 14–15 days with errors ten times smaller, the intrinsic limit: up to
about 5 more days of skill [7]. Errors saturate first at small scales, so thunderstorms gain much less [7]. The lead
time at which the ECMWF control forecast keeps ACC above 80 % in the northern extratropics rose from about 4.5 days in
the mid-1980s to about 7 days in 2024–2025 (values read from Fig. 3 of [8]).

**Storm forecasts are less reliable than the large-scale flow.** For the Lothar storm (December 1999), only 13 of 50
ECMWF members at 42 h produced a cyclone as deep as observed [1]. Operational models still underpredict deep cyclones in
the medium range, especially near the Gulf Stream, and move them too slowly from 24 to 90 h [1]. For 3–6 day forecasts,
the observed cyclone intensity fell outside the ECMWF ensemble in 5.6 % of cases, and outside a 90-member multi-centre
ensemble in 1.9 % [1]. Medicane forecasts often jump in quality between 5 and 7 days ahead, and the share of members
capturing one case dropped beyond 2 days [3]. A small shift of the pressure systems can turn a bora forecast into a
sirocco (jugo), an almost opposite wind [5]. The November 2024 ECMWF upgrade (Cycle 49r1) improved the 10 m wind speed
CRPS in northern winter by 12 % at day 1 and 6 % at day 10 [8]. An ocean model sees storms only through this forcing, so
a storm too weak, too slow or misplaced puts the mixing, the surge and the SST cooling at the wrong place or time;
storm-driven ocean forecasts need ensemble forcing (our reasoning).

---

## 2. Across regions

**Open oceans, semi-enclosed seas and polar seas see different storms.** The North Atlantic storm track brings deep,
fast cyclones in winter, with explosive deepening favoured over the Gulf Stream [1, 2]. Its position follows the NAO:
positive phases shift the storm track north and strengthen it [3]; under negative phases, about 20 % more cyclones
cross the Mediterranean (Nissen et al. 2010, as cited in [3]). The Mediterranean makes many of its own cyclones:
61–85 % of its tracks form inside the basin, and intense ones (about 30 per year) form mostly in the Tyrrhenian and
Adriatic seas [3]. The Adriatic is forced by the bora, whose offshore jets imprint gyres on its currents [5]. Enclosed
seas such as the Black Sea have their own areas of high cyclone track density [3]; their winds and storms are described
in [Black Sea (atmosphere)](../regions/black-sea.md). In the Nordic, Barents and Labrador seas, polar lows bring strong
winds and heat losses during marine cold-air outbreaks, and katabatic storms make dense water in the Irminger Sea [4].

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Sea-level pressure and 10 m wind maps** | Position, depth and fronts of a cyclone, and where the strongest winds hit the sea | Compare model and analysis at the same times; check the depth of the low and the position of the wind maximum, not only the pattern | [Schultz et al. 2019, Fig. 16-11](https://repository.library.noaa.gov/view/noaa/59889/noaa_59889_DS1.pdf): sea-level pressure of 50 ECMWF members at 42 h for storm Lothar; only 13 are as deep as the analysis |
| **Storm-track maps** | Where cyclones travel, from band-pass filtered variance or from tracked cyclones | High-pass (e.g. 10 day) eddy kinetic energy gives the Eulerian storm track; track density gives the Lagrangian one [1] | [Schultz et al. 2019, Fig. 16-13](https://repository.library.noaa.gov/view/noaa/59889/noaa_59889_DS1.pdf): winter eddy kinetic energy from ERA-Interim, cyclone track density and tracks of the most intense cyclones |
| **Cyclone counts and intensity** | How many systems a dataset or model produces, and how strong | Use the same tracking method and thresholds for model and reference; trust intense-cyclone statistics more than weak ones [3] | [Flaounas et al. 2022, Fig. 1](https://wcd.copernicus.org/articles/3/173/2022/wcd-3-173-2022.pdf): number of intense Mediterranean cyclones at mature stage over the ERA-40 period |
| **Mesoscale cyclone climatology** | Where polar lows form, by hemisphere | Check the reanalysis resolution: ERA5 misses winds of small systems [4] | [Moreno-Ibáñez 2024, Fig. 2](https://www.frontiersin.org/journals/earth-science/articles/10.3389/feart.2024.1368179/full): annual density of polar-low activity in both hemispheres from ERA5 (Stoll 2022) |
| **Ocean response time–depth section** | Mixed-layer deepening and cooling as a storm passes | Plot temperature against depth and time at a float or mooring; the cooling below the surface shows the mixing depth [6] | [Price 2009, Fig. 1](https://os.copernicus.org/articles/5/351/2009/os-5-351-2009.pdf): SST map of the wake of Hurricane Frances and float profiles every half day, cooling of 2.3 °C at 30 m |
| **Storm-composite of the ocean response** | Average SST cooling or mixed-layer deepening relative to the storm track | Composite in storm-relative coordinates (across-track distance, time since passage); expect a right-of-track maximum for hurricanes [6] | [Price 2009, Fig. 1a](https://os.copernicus.org/articles/5/351/2009/os-5-351-2009.pdf): the cold wake is behind and to the right of the hurricane |
| **Wind-driven surface currents** | Gyres and jets forced by a local windstorm | Map mean currents over one event; compare with the wind jets [5] | [Grisogono and Belušić 2009, Fig. 8](https://tellusjournal.org/articles/10.1111/j.1600-0870.2008.00369.x): bora-induced gyres in the northern Adriatic, 31 January–2 February 2003 |
| **Forecast skill against lead time** | How far ahead the atmospheric forcing is useful | Read the lead time at which ACC falls below a stated threshold (60 % or 80 %); see [metrics](../../evaluation/metrics.md) | [Zhang et al. 2019, Fig. 5](https://adapt.psu.edu/ZHANG/papers/Zhangetal2019JAS.pdf): 500 hPa ACC against lead time for realistic and nearly perfect initial conditions |
| **Skill trend of the forcing** | Whether the forecasts that drive an ocean model have improved | The day at which ACC of 500 hPa height drops below 80 %, month by month since 1981 [8] | [Haiden et al. 2025, Fig. 3](https://www.ecmwf.int/sites/default/files/elibrary/092025/81680-evaluation-of-ecmwf-forecasts.pdf): ECMWF headline score for Europe and both extratropics |

---

## 4. Pitfalls

- **Counts depend on the tracker**: Mediterranean cyclone numbers range from hundreds to thousands per year depending on
  the method, criteria and grid [3]. Compare counts only with the same method.
- **Coarse grids miss the strongest winds**: ERA5 underestimates polar-low winds [4]; bora structures need grids of
  about 3 km or finer [5]; global models cannot fully resolve medicanes [3]. A reanalysis-forced ocean model then likely
  underestimates mixing and heat loss in these storms (our reasoning).
- **Name the ACC threshold**: 60 % gives about 10 days [7], ECMWF's 80 % headline about 7 days [8]. They are not in
  conflict.
- **Deep storms are underpredicted**: models are too weak and too slow with deep cyclones [1]. Check the depth and
  timing of the storms in the forcing before blaming the ocean model.
- **The coldest water is in the wake**: the cooling under a hurricane is smaller than behind it, and it is largest right
  of the track [6]. Compare SST at the right place and time after passage.
- **Same storm, different cooling**: the cooling depends on the stratification [6]. A storm over a shallow warm shelf,
  or over an ocean with a temperature inversion, can cool little or even warm the surface [4, 6].
- **Displacement errors are punished twice**: a storm forecast a little out of place gives a miss and a false alarm. The
  bora–sirocco swap is an extreme case [5]. Use object or ensemble scores ([metrics](../../evaluation/metrics.md)).
- **Coupling is not always the answer**: coupling weakens tropical cyclones [3, 4], but it changed medicane tracks and
  intensities little [3]. Check what it brings before paying for it.

---

## 5. Sources

[1] Schultz, D. M., Bosart, L. F., Colle, B. A., et al. (2019). Extratropical cyclones: A century of research on
meteorology's centerpiece. Meteorological Monographs, 59, 16.1–16.56.
https://doi.org/10.1175/AMSMONOGRAPHS-D-18-0015.1

[2] Stull, R. (2017). Practical Meteorology: An Algebra-based Survey of Atmospheric Science, v1.02, Chapter 13:
Extratropical cyclones. University of British Columbia.
https://www.eoas.ubc.ca/books/Practical_Meteorology/prmet102/Ch13-Cyclones-v102.pdf (accessed 2026-12-01)

[3] Flaounas, E., Davolio, S., Raveh-Rubin, S., et al. (2022). Mediterranean cyclones: current knowledge and open
questions on dynamics, prediction, climatology and impacts. Weather and Climate Dynamics, 3, 173–208.
https://doi.org/10.5194/wcd-3-173-2022

[4] Moreno-Ibáñez, M. (2024). Polar low research: recent developments and promising courses of research. Frontiers
in Earth Science, 12, 1368179. https://doi.org/10.3389/feart.2024.1368179

[5] Grisogono, B., & Belušić, D. (2009). A review of recent advances in understanding the meso- and microscale
properties of the severe Bora wind. Tellus A, 61(1), 1–16. https://doi.org/10.1111/j.1600-0870.2008.00369.x

[6] Price, J. F. (2009). Metrics of hurricane-ocean interaction: vertically-integrated or vertically-averaged ocean
temperature? Ocean Science, 5, 351–368. https://doi.org/10.5194/os-5-351-2009

[7] Zhang, F., Sun, Y. Q., Magnusson, L., et al. (2019). What is the predictability limit of midlatitude weather?
Journal of the Atmospheric Sciences, 76(4), 1077–1091. https://doi.org/10.1175/JAS-D-18-0269.1

[8] Haiden, T., Janousek, M., Vitart, F., et al. (2025). Evaluation of ECMWF forecasts. ECMWF Technical Memorandum
931. https://www.ecmwf.int/sites/default/files/elibrary/092025/81680-evaluation-of-ecmwf-forecasts.pdf
(accessed 2026-12-01)
