# Marine atmospheric boundary layer

**Last checked: 2026-12-01** · 10 sources

## In short

The atmospheric boundary layer is the lowest 200 m to 4 km of the troposphere. In this layer, turbulence couples the air
to the surface, and a capping inversion separates it from the free atmosphere above [1]. Over the sea it sets the 10 m
wind, the stress and the heat fluxes that force an ocean model. These depend on the stability of the air (cold air over
warm water, or warm air over cold water) as much as on the wind. Over the open ocean, Monin–Obukhov similarity (the
standard theory of the near-surface profiles, § 1) works well [3], and the sea roughness length is tiny, about 0.2 mm
[1]. Over the sea the boundary layer is about 2 km deep in the subtropics and trade-wind regions, and less than 1 km
at high latitudes [6]. The number to remember is the von
Kármán constant κ = 0.4, which sets the logarithmic wind profile [1, 2, 3].

---

## 1. Theory

**Bulk formulas are in another file.** The transfer coefficients, the heat, freshwater and momentum fluxes and the SST
biases they cause are covered in [air–sea interaction](air-sea-interaction.md). Shortwave, longwave and cloud effects
are covered in [radiation](radiation.md), and synoptic winds in [weather systems](weather-systems.md). The oceanic mixed
layer is covered in [stratification](../../ocean/physics/stratification.md). This file covers the structure of the air
above the sea and how it sets the profiles that the fluxes use.

**The boundary layer has three layers.** The **surface layer** is the bottom 5–10 % of the boundary layer (20–200 m).
There, the turbulent fluxes are almost uniform with height (the "constant flux layer"), while wind, temperature and
humidity change fast with height [1]. Above it, a **mixed layer** has nearly uniform potential temperature, wind and
humidity. On top, an **entrainment zone**, or capping inversion, traps turbulence, heat and moisture below a height
$z_i$ [1]. Over the subtropical and tropical oceans, the layer often splits in two: a shallow surface mixed layer under
a deeper, decoupled trade-wind layer. Which top is called "the" boundary-layer top depends on the definition [6].

**Stability depends on the sign of the air–sea temperature difference.** The air is unstable when it is colder than the
surface, for example cold air flowing over warmer water, by day or night. Thermals then rise 200 m to 4 km [1]. The air
is stable when it is warmer than the surface. Turbulence is then weak, and the stable layer is shallow (20–500 m) [1].
It is neutral when the wind is strong and the surface heating is small, as under overcast skies [1]. Stability is
measured by the **Obukhov length**:

$$L = -\frac{u_*^3}{\kappa \, (g/\overline{T_v}) \, \overline{w'T_v'}}$$

Here $u_*$ is the friction velocity and $\overline{w'T_v'}$ the virtual temperature flux at the surface [2, 4]. L is
positive when the air is stable and negative when it is unstable. |L| is the height above which buoyancy matters more
than shear for turbulence [1, 3]. The ratio z/L is the stability parameter.

**Monin–Obukhov similarity gives the profiles in the surface layer.** The theory dates from 1954 [2]. It states that the
dimensionless gradients of wind, temperature and humidity are universal functions $\phi(z/L)$. Integrated over height,
they give the wind profile:

$$U(z) = \frac{u_*}{\kappa}\left[\ln\frac{z}{z_0} - \psi_m\!\left(\frac{z}{L}\right)\right]$$

For neutral air $\psi_m = 0$, and the profile is a straight line in a plot of U against ln z, crossing U = 0 at the
roughness length $z_0$ [1]. When the air is stable, the wind grows faster with height than this log profile. When it is
unstable, the wind is more uniform with height [1]. The IFS ([ECMWF](../../../datasets/ecmwf.md)) uses Dyer–Hicks
functions for unstable air ($\phi_m = (1-16\zeta)^{-1/4}$, with $\zeta = z/L$). For stable air it uses Holtslag–de Bruin
functions, and it caps z/L at 5 [4]. Two limits apply. The functions are only known within 20 % for momentum and 10 %
for heat when |z/L| ≤ 0.5. The theory holds only for |z/L| up to 1–2, over homogeneous surfaces [2]. Over the open sea
it holds well: tower data from the CBLAST and RASEX campaigns confirm the land-derived functions and κ = 0.4 [3].

**The roughness of the sea is set by the waves, not fixed as on land.** Over the sea, $z_0$ grows with the stress,
because the short gravity–capillary waves carry most of the stress above about 4 m/s [3]. The IFS adds a smooth-flow
term and a Charnock term, $z_0 = 0.11\,\nu/u_* + \alpha_{Ch}\,u_*^2/g$, with ν = 1.5 × 10⁻⁵ m²/s and $\alpha_{Ch}$ =
0.018 without a wave model, or given by the wave model when coupled [4]. Young waves are rougher than old ones at the
same wind, but fully developed seas ($u_*/c_p \approx 0.03$) are rarely observed, so a wind-speed formula can replace a
wave-age formula on average [3]. In tables, the sea has $z_0$ ≈ 0.0002 m and a neutral drag coefficient of 0.0014 [1].
The drag coefficient, its minimum near 3 m/s, swell and the transfer coefficients of heat and moisture are in [air–sea
interaction](air-sea-interaction.md).

**The 10 m wind is computed, not simulated directly.** A model does not have a level at 10 m. The IFS applies similarity
theory between the surface and its lowest model level (about 10 m, as stated for its 60- and 91-level versions in the
Cy48r1 documentation). It then interpolates the wind to 10 m with the same profile [4]. Over the sea the roughness is
below 0.03 m, so this interpolation uses the model's own $z_0$ and the lowest level. Over land, a 40 m "blending height"
and a grassland roughness are used instead [4]. The IFS also gives the **10 m equivalent-neutral wind**: the wind the
same stress would give if the air were neutral [4]. Moving a wind to another height uses the profile above. For neutral
air over a sea with $z_0$ = 0.0002 m,
$U(100)/U(10) = \ln(100/0.0002)/\ln(10/0.0002) = \ln(5\times10^{5})/\ln(5\times10^{4}) \approx 1.21$. This ratio is
computed for this file from the formulae of [1]. With stable air the ratio is larger, and with unstable air it is
smaller. The 100 m and 200 m winds of the IFS are linear interpolations between model levels, not profile functions
[4].

**The diurnal cycle is weak over the sea.** Over land, solar heating and night cooling drive a daily cycle of the mixed
layer, a stable night layer and a nocturnal jet [1]. Water has a large heat capacity, so the SST stays almost constant
while the air above it warms or cools [5]. The depth of the marine boundary layer has a smaller diurnal and seasonal
cycle than over land; its seasonal cycle is largest over the Arctic Ocean [6].

**Warm air over cold water makes a stable, shallow layer, and sometimes fog.** When warm air from land flows over a
colder sea, the air is cooled from below and a stable internal boundary layer forms. It has weak turbulence and small
fluxes, and an inversion lid near its top [5]. Under the lid the air becomes almost neutral, but the stable layer above
makes the wind shear larger than similarity theory predicts. This regime can persist for long distances [5]. **Advection
fog** forms when moist air is cooled to saturation over a colder surface [1]. **Steam fog** (sea smoke) is the opposite
case: very cold air over warm water picks up moisture, and the mixing saturates the air [1]. Downward latent heat flux
happens in fog and stable conditions, and bulk algorithms represent it poorly [3].

**Cold air over warm water makes very large heat fluxes.** In a **marine cold-air outbreak**, polar or continental air
flows over open water [8]. It is measured by an index M, the difference between the potential temperature of the surface
and that at 800 or 850 hPa. M > 0 means an absolutely unstable lower troposphere [8, 9]. The sensible heat flux exceeds
200 W/m² at the centre of strong events and is 50–100 W/m² in weak ones [8]. Sensible plus latent fluxes reach several
hundred W/m², and more than 1000 W/m² in extreme cases (Grossman and Betts 1990, as cited in [10]). In outbreaks
measured by the CLIMODE campaign near the Gulf Stream, they exceeded 1200 W/m² [3]. In reanalysis composites the
boundary layer deepens from a few hundred metres to 1–2 km downstream of the outbreak maximum [8]. In one COMBLE case it
grew from a few hundred metres near the ice edge to about 4 km near Norway [9]. Convection first forms rolls aligned
with the wind (cloud streets), then open cells farther downstream [9]. In one multi-day outbreak observed from a ship in
the Iceland and Greenland seas, the cells measured 0.4 to 10 km [10]. These rolls and cells carry a large part of the
heat flux [10], but they are below the grid scale of global models [9]. The heat lost cools and densifies the surface
ocean, which drives dense water formation; see [mixing](../../ocean/physics/mixing.md).

**Sea breezes are the coastal diurnal cycle.** On clear days with weak synoptic wind, land warmer than the sea by 5 °C
or more drives an onshore flow 0.5–1 km thick, with a return flow aloft [1]. At the coast the 10 m wind is 1–10 m/s,
typically 6 m/s. The sea-breeze front moves 20–60 km inland, and up to 200 km [1]. At night a weaker land breeze blows
offshore [1]. Because of the Coriolis force the wind vector rotates during the day, clockwise in the Northern Hemisphere
[1]. Opposing synoptic winds stop the front's advance [1].

---

## 2. Across regions

**The tropics, cold-air outbreak regions and enclosed seas differ in depth, stability and fluxes.** Over the
subtropical and tropical oceans, the boundary layer is about 2 km deep in the trades. It is shallower (about 1.4 km)
over the cold eastern subtropical oceans [6]. It is deeper than 1.8 km east of Brazil, in the Gulf of Aden and in the
western Indian Ocean [6]. In mid-latitude and polar winters, cold-air outbreaks are most frequent downstream of cold
continents and sea ice, and over strong SST fronts such as the Gulf Stream and Kuroshio [8]. Regions studied include
the Labrador, Norwegian and Bering seas and the north Ross Sea [8]. Outbreaks are larger and stronger in the Northern
Hemisphere [8]. At Andenes, on the Norwegian coast at 69° N, they were present 19 % of the time from December 2019 to
May 2020 (COMBLE; M > 0, wind above 10 kt, onshore) [9]. Near coasts, the land–sea contrast affects the flow up to
100–200 km offshore (earlier studies, as cited in [5]). At the Rødsand mast in the Danish Baltic, 11 km off Lolland, the
air always comes from land 10–100 km away. Warm air arrives mostly by day and in early spring, and air–sea
temperature differences reached 9 °C [5]. The winds, storms and seasons of the Black Sea region are in
[Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Wind profile on a semi-log plot** | Whether the profile is logarithmic, and the roughness length | A straight line means neutral air. Its intercept at U = 0 gives $z_0$ and its slope gives $u_*/\kappa$ [1]. Curvature means the air is not neutral | [Stull, ch. 18, Fig. 18.21](https://www.eoas.ubc.ca/books/Practical_Meteorology/prmet102/Ch18-abl-v102.pdf): a neutral log profile for $z_0$ = 0.1 m, on linear and semi-log axes |
| **Mast or lidar profile against similarity theory** | Whether a model's height extrapolation holds offshore | Compare the measured wind at height to the one extrapolated from 10 m, binned by z/L [5] | [Lange et al. 2004, Fig. 3](https://backend.orbit.dtu.dk/ws/files/105848487/Importance_of_Thermal_Effects_and_Sea_surface.pdf): measured/predicted 50 m wind against 10m/L in the Baltic. The prediction is within ±3 % for unstable air and 3–18 % too low for stable air |
| **Dimensionless shear against z/L** | Whether similarity functions hold over the sea | Plot $\phi_m = (\kappa z/u_*)\,\partial U/\partial z$ against z/L, with fluxes measured by eddy covariance [3] | [Edson 2009, Fig. 2](https://www.ecmwf.int/sites/default/files/elibrary/2009/9260-review-air-sea-transfer-processes.pdf): tower data from CBLAST and RASEX on the COARE 3.0 function |
| **Model 10 m wind against scatterometer** | Mean and transient wind errors that force the ocean | Convert the model wind to a neutral, stress-equivalent wind before comparing. Separate mean and transient errors, and zonal and meridional ones [7] | [Belmonte Rivas & Stoffelen 2019, Fig. 5](https://os.copernicus.org/articles/15/831/2019/os-15-831-2019.pdf): maps of annual mean ASCAT minus ERA5 and ERA-Interim zonal and meridional winds |
| **Boundary-layer height** | Depth of the turbulent layer, in soundings, reanalysis or occultations | Reanalysis BLH is the lowest level where the bulk Richardson number reaches 0.25 [4]. Radio occultation sees the humidity drop. These can mark different tops [6, 8] | [Chan & Wood 2013, Fig. 5](https://atmos.washington.edu/~robwood/papers/my_papers/Chan_Wood_JGR_2013.pdf): annual mean boundary-layer depth from COSMIC, 2007–2011 |
| **Cold-air outbreak index and composites** | Where and when the air is strongly unstable, and the fluxes and deepening it causes | Map M = θ(surface) − θ(800 hPa); M > 0 is unstable; Fletcher et al. composite strong events as M > 6 K [8] | [Fletcher et al. 2016, Fig. 9](https://users.monash.edu.au/~cjakob/Papers/fletcher_etal_jcl2016.pdf): composite boundary-layer height before, during and after strong outbreaks in six regions |
| **Stability classes** | The share of stable, neutral and unstable conditions at a site | Class the records by z/L, or by its bulk estimate from the air–sea temperature difference and the wind [4, 5]. The thresholds vary between studies: state the ones used | [Lange et al. 2004, Fig. 2](https://backend.orbit.dtu.dk/ws/files/105848487/Importance_of_Thermal_Effects_and_Sea_surface.pdf): deviations from similarity theory for each record, against 10m/L |

---

## 4. Pitfalls

- **10 m wind is not a measurement level of the model**: it is interpolated with stability functions from the lowest
  level [4]. Its error contains the error of those functions, about 20 % for momentum in the best range [2].
- **Neutral, stress-equivalent and real winds differ**: scatterometers measure a stress-equivalent neutral wind relative
  to the moving sea surface. Compare them with the model's U10N after a density correction. Correcting for ocean
  currents removes up to 50 % of the zonal bias in the southern mid-latitudes [7].
- **Scatterometer and model resolutions differ**: ASCAT resolves about 25 km. The best model winds have an effective
  resolution above 100 km [7], so gradients, curl and divergence are weaker in the model.
- **Reanalysis winds are too steady**: ERA5 has too much energy in the mean wind and too little in transients, with mean
  biases up to 0.5 m/s. Its stress curl is too cyclonic at mid and high latitudes, which affects Ekman pumping [7].
- **Coastal stable layers break similarity theory**: with warm air coming from land over more than 30 km of sea, the
  measured wind shear is larger than predicted [5]. Extrapolating to hub or model heights then underestimates the wind.
- **"Boundary-layer height" depends on the method**: a dry Richardson-number height marks the base of the clouds in
  cold-air outbreaks, not their top [8]. Lidar heights over the ocean (below 1 km) and occultation heights (up to 2 km)
  see different sublayers [6].
- **The Charnock coefficient is a tuning choice**: 0.018 without waves, or a value from a wave model [4]. A different
  value changes the stress at the same wind. Check which one a forcing used before comparing stresses.
- **Sub-grid convection**: rolls and cells in cold-air outbreaks carry much of the heat flux, but a coarse model does
  not resolve them [9, 10]. Flux errors in these events can be large where dense water forms.
- **Temporal sampling**: daily or 6-hourly forcing removes sea breezes and land breezes [1].

---

## 5. Sources

[1] Stull, R. (2017). Practical Meteorology: An Algebra-based Survey of Atmospheric Science (v1.02), chapters 6
(Clouds), 17 (Regional Winds) and 18 (Atmospheric Boundary Layer). University of British Columbia.
https://www.eoas.ubc.ca/books/Practical_Meteorology/ (accessed 2026-12-01)

[2] Foken, T. (2004). 50 years of the Monin–Obukhov similarity theory. 16th Symposium on Boundary Layers and
Turbulence, American Meteorological Society, Portland, paper 7.1.
https://www.bayceer.uni-bayreuth.de/mm/de/pub/html/25680AMS04_OBUKHOV-Foken.pdf (accessed 2026-12-01)

[3] Edson, J. B. (2009). Review of air–sea transfer processes. ECMWF Workshop on Ocean–Atmosphere Interactions,
10–12 November 2008, 7–24. https://www.ecmwf.int/sites/default/files/elibrary/2009/9260-review-air-sea-transfer-processes.pdf
(accessed 2026-12-01)

[4] ECMWF (2023). IFS Documentation Cy48r1, Part IV: Physical Processes, chapter 3 (Turbulent transport and
interactions with the surface). https://www.ecmwf.int/sites/default/files/2023-06/Part-IV-Physical-Processes.pdf
(accessed 2026-12-01)

[5] Lange, B., Larsen, S. E., Højstrup, J., et al. (2004). Importance of thermal effects and sea surface
roughness for offshore wind resource assessment. Journal of Wind Engineering and Industrial Aerodynamics, 92(11),
959–988. https://doi.org/10.1016/j.jweia.2004.05.005

[6] Chan, K. M., & Wood, R. (2013). The seasonal cycle of planetary boundary layer depth determined using COSMIC
radio occultation data. Journal of Geophysical Research: Atmospheres, 118, 12422–12434.
https://doi.org/10.1002/2013JD020147

[7] Belmonte Rivas, M., & Stoffelen, A. (2019). Characterizing ERA-Interim and ERA5 surface wind biases using ASCAT.
Ocean Science, 15, 831–852. https://doi.org/10.5194/os-15-831-2019

[8] Fletcher, J., Mason, S., & Jakob, C. (2016). The climatology, meteorology, and boundary layer structure of marine
cold air outbreaks in both hemispheres. Journal of Climate, 29(6), 1999–2014. https://doi.org/10.1175/JCLI-D-15-0268.1

[9] Geerts, B., Giangrande, S. E., McFarquhar, G. M., et al. (2022). The COMBLE campaign: A study of marine boundary
layer clouds in Arctic cold-air outbreaks. Bulletin of the American Meteorological Society, 103(5), E1371–E1389.
https://doi.org/10.1175/BAMS-D-21-0044.1

[10] Duscha, C., Barrell, C., Renfrew, I. A., et al. (2022). A ship-based characterization of coherent
boundary-layer structures over the lifecycle of a marine cold-air outbreak. Boundary-Layer Meteorology, 183(3),
355–380. https://doi.org/10.1007/s10546-022-00692-y
