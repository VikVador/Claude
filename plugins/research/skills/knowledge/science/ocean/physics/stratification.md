# Stratification

**Last checked: 2026-12-01** · 10 sources

## In short

Stratification is the layering of the ocean: light (warm, fresh) water sits on dense (cold, salty) water. It acts as a
barrier to vertical mixing, and so to the exchange of heat, carbon, oxygen and nutrients with the interior [1]. Its
standard measure is the squared buoyancy frequency N². In the global mean, N² peaks at about 2.2 × 10⁻⁴ s⁻² between 20
and 200 m [1]. Above this pycnocline lies the mixed layer: tens of metres thick or less in summer, more than 1500 m at
a few convection sites in winter [2]. Its depth depends on its definition; the number to remember is the threshold of de
Boyer Montégut et al. (2004), as used in [2, 3, 5]: 0.03 kg/m³ (or 0.2 °C) relative to 10 m. Upper-ocean stratification
has increased by about 1 % per decade since 1960 [1].

---

## 1. Theory

**Related concepts are in other files.** Density and TEOS-10 are in [seawater](seawater.md), the processes that
erode stratification (convection, wind and tidal mixing) in [mixing](mixing.md), and density coordinates in
[isopycnals](isopycnals.md). This file covers the vertical structure, how to measure it, and how it changes.

**N² measures how strongly a column resists overturning.** A parcel displaced vertically in a stable column oscillates
at the buoyancy (Brunt–Väisälä) frequency N, the highest frequency of internal waves [8]. With z positive upward and σn
the locally referenced potential density anomaly [1]:

$$N^2 = -\frac{g}{\rho_0}\frac{\partial \sigma_n}{\partial z}$$

N² > 0 is stable, N² = 0 neutral (a mixed layer), N² < 0 unstable [8]. Typical N is a few cycles per hour [8]. The table
converts the stability E of [8] with N² = gE (computed for this file); the buoyancy period 2π/N is about 7 min at N² =
2.2 × 10⁻⁴ s⁻² and about 5.5 h at 10⁻⁷ s⁻².

| Layer or place                                    | N² [s⁻²]                    | Source |
| ------------------------------------------------- | --------------------------- | ------ |
| Upper 1000 m, generic                             | 5 × 10⁻⁶ to 1 × 10⁻⁴         | [8]    |
| Global-mean pycnocline peak (20–200 m)            | 2.2 × 10⁻⁴                   | [1]    |
| Eastern tropical Pacific thermocline (< 100 m)    | 7 × 10⁻⁴                     | [1]    |
| Amazon plume, near surface, boreal summer         | 8 × 10⁻⁴                     | [1]    |
| Deep trenches (> 7000 m)                          | 1 × 10⁻⁷                     | [8]    |

**The column has distinct layers.** At the top, the mixed layer is nearly homogeneous in density and feels the air–sea
fluxes directly. Below it, the thermocline, halocline and pycnocline are the depths of strongest vertical gradient in
temperature, salinity and density [1]. In the global mean, σ rises from about 24.3 kg/m³ at the surface to about 27.1
kg/m³ at 500 m. Temperature dominates; salinity reinforces it above about 150 m and partly compensates it below [1]. In
mid and high latitudes a seasonal pycnocline forms under the mixed layer in summer and merges, intermittently, with the
permanent pycnocline in winter; in the tropics the seasonal cycle ([variability](variability.md)) is small [1].

**The mixed layer breathes with the seasons.** In autumn and winter, surface heat loss, freshwater fluxes and strong
winds drive convection and turbulence that deepen the mixed layer [2, 4]. In spring and summer, heating and weaker winds
build a shallow, warm mixed layer over a sharp seasonal thermocline [4]. The cycle is asymmetric: slow deepening in
autumn, rapid shallowing in spring [5]. Deepening entrains cold, nutrient-rich thermocline water [1]. The layer is
deepest in late winter; when it shoals in spring it leaves its water below the new surface layer, which is how
subduction forms water masses [1]. A short shoaling after a deep mixing event leaves "fossil" mixed layers under the new
one, mostly in spring [4]. The mixed layer, defined from T and S profiles, is not the layer that is actively mixing at a
given moment [2].

**Mixed-layer depth (MLD) is a convention, and the criteria disagree.** Threshold methods find the first depth where T
or density departs from its near-surface value by a fixed amount; gradient methods look for a critical gradient; hybrid
methods fit the profile shape and choose among candidate depths [3]. The 10 m reference avoids the diurnal layer: the
target is the depth over which surface fluxes were mixed in the last day or few days [2, 5].

| Criterion                                         | Typical use                                      | Behaviour                                         |
| ------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------- |
| ΔT = 0.2 °C from 10 m (de Boyer Montégut 2004)    | individual profiles, temperature only [3]       | fails under salinity barrier layers [3]           |
| Δσθ = 0.03 kg/m³ from 10 m (de Boyer Montégut 2004) | individual profiles; OMIP/CMIP protocol [5]     | at 0 °C it equals a 0.6 °C step, too loose in cold water [5] |
| Variable Δσθ equal to a 0.2 °C cooling            | [Argo](../evaluation/observations.md) climatology "threshold" MLD [2] | 0.03 kg/m³ at 8 °C, 0.011 kg/m³ at 0 °C (S_A = 35) [2] |
| ΔT = 0.5 °C, Δσθ = 0.125 kg/m³                    | World Ocean Atlas, averaged profiles [2, 4]      | zonal-maximum MLD > 900 m in much of the Southern Hemisphere [2] |
| ΔT = 0.8 °C (density from a fixed ΔT)             | Kara et al., averaged profiles [3, 4]            | overestimates MLD on individual profiles [3]      |
| Gradient: 0.0005–0.05 kg/m⁴ or 0.025 °C/m          | various [3]                                      | more anomalous MLDs than other methods [3]        |
| Hybrid algorithm (Holte & Talley 2009)            | Argo climatology "algorithm" MLD [2, 3]          | ≈ 10 % shallower than threshold in deep winter mixed layers [2] |

**They differ because profiles are not ideal.** Threshold methods, especially on temperature, tend to overestimate the
MLD [3]. The larger thresholds (0.5–0.8 °C) were chosen for averaged profiles; on individual profiles they overestimate
the MLD, while 0.1 °C underestimates it [3]. Thresholds also overestimate the MLD where deep winter mixed layers blend
into the weakly stratified water below [2]. Against the hybrid algorithm, the variable-threshold maximum winter MLD
(zonal means) is deeper by about 90 ± 10 m in the Labrador Sea, 50 ± 5 m in the Indian and Pacific sectors of the
Southern Ocean, 20 ± 1 m near the Gulf Stream and Kuroshio, and 200 ± 31 m in the Nordic Seas [2]. Both agree well for
MLD < 150 m, where the seasonal thermocline is sharp [2].

**Salinity creates barrier layers and compensated layers.** When the halocline is shallower than the thermocline, the
density-based MLD is shallower than the isothermal layer depth (ILD); the layer between the two is a barrier layer [4].
It is several to tens of metres thick and uniform in temperature, and it keeps tropical SST warm by isolating the mixed
layer from the cold thermocline [1]. In a density-compensated layer, T and S gradients cancel in density: the column is
isopycnal but not mixed, and a density threshold overestimates the MLD [3, 5]. Near freezing, thermal expansion is small
and salinity controls density [4].

**Other indices summarise stratification in one number**: the density difference between the surface and 200 m, N²
averaged over 0–2000 m, N² in the 15 m below the mixed-layer base (seasonal pycnocline), and the potential energy
anomaly φ [1]. φ is the energy per m³ needed to mix the column completely; with ρ̄ the depth-mean density, D = η + H the
total depth and z positive upward [6]:

$$\phi = \frac{1}{D}\int_{-H}^{\eta} g\,z\,(\bar\rho - \rho)\,dz \quad [\mathrm{J\,m^{-3}}]$$

φ = 0 for a mixed column. It suits shelf seas, where tides can mix the whole column [9]. On the north-west European
shelf a column is called stratified when φ ≥ 50 J/m³ [6]; in Scottish waters the August 20 J/m³ contour marks the tidal
mixing front [9]; see [shelves and rivers](shelves-and-rivers.md). There is no single best index: state and justify the
layer [1].

**Stratification is increasing with warming.** Averaged over three gridded datasets, N² over 0–200 m rose by
6.9 ± 1.5 × 10⁻⁶ s⁻² from 1960 to 2024 (1.1 ± 0.2 % per decade), more in summer than in winter in absolute terms; over
0–2000 m it rose by 0.8 ± 0.1 % per decade [1]. The cause is mainly temperature: the surface warms faster than the
deep ocean [1]. The trend depends on the index: seasonal-pycnocline N² rose by 1.8 ± 0.3 % per decade in gridded data,
but the summer density jump at the mixed-layer base rose by 8.9 ± 2.7 % per decade (1970–2018) in a profile-based
estimate [1, 10]. More stratification does not mean a shallower mixed layer: from 1970 to 2018 the summer mixed layer
deepened by 2.9 ± 0.5 % per decade [10], while CMIP5 and CMIP6 models project it to shoal under strong forcing [5].
CMIP6 projects 0–2000 m increases of 0.7, 1.4 and 2.9 % per decade by 2090–2100, relative to 2010–2020, under
SSP1-2.6, SSP2-4.5 and SSP5-8.5 [1]. Stronger stratification reduces ventilation and the supply of
[oxygen](../biogeochemistry/oxygen.md) and [nutrients](../biogeochemistry/nutrients.md) [1].

---

## 2. Across regions

**Tropics, subtropics, subpolar seas and semi-enclosed seas are stratified in different ways.** The tropical pycnocline
is shallow and sharp all year, shallower and stronger in the eastern Pacific (< 100 m) than in the west (100–200 m); the
ITCZ and monsoon regions (western Pacific, Bay of Bengal, Amazon plume) add salinity barrier layers, and the Indian
Ocean mixed layer has a semiannual, monsoon-driven cycle [1, 4]. Upper-ocean N² (0–200 m) is strongest in the tropics,
N² at 200–500 m in the subtropics [1]. Near western boundary currents winter mixed layers reach about 400 m and form
mode waters such as Eighteen Degree Water [2]. Subpolar and polar seas are weakly stratified in winter and
salinity-dominated, with a halocline rather than a thermocline [1]. Winter mixed layers exceed 1500 m in the Labrador
and Nordic Seas and the Gulf of Lion, and reach 600 m north of the Antarctic Circumpolar Current in the Indian and
Pacific sectors [2]. In the subpolar North Pacific a halocline limits winter deepening compared with the Atlantic [4].
On shelves, heating competes with tidal mixing: stratification appears where water is deep or tides are weak [9]; φ
reaches 110–120 J/m³ in summer in the Celtic Sea and about 400 J/m³ in the deep Norwegian Trench [6]. Some semi-enclosed
seas have a permanent halocline. In the Black Sea it separates fresh surface water (rivers) from salty deep water
(Mediterranean inflow) and confines ventilation to about the upper 100 m; N² has two peaks, the seasonal thermocline and
the permanent halocline, with the winter-formed cold intermediate layer between them [7]. Details are in [Black
Sea](../regions/black-sea.md); the Baltic is a similar case, see [hypoxia](../biogeochemistry/hypoxia.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **MLD climatology maps (winter, summer)** | Where and how deep the mixed layer is in each season | Compute the model MLD with the same criterion and 10 m reference as the observations, then map winter (JFM north, JAS south) and summer [5] | [Treguier et al. 2023, Fig. 1](https://gmd.copernicus.org/articles/16/3849/2023/): observed winter and summer MLD from the de Boyer Montégut (2022) profile-based climatology |
| **MLD bias of a model** | Too deep or too shallow mixed layers | Expect the largest winter biases in deep-water formation regions. Compare with more than one observational product, since products disagree most in summer [5] | [Treguier et al. 2023, Fig. 7 and 8](https://gmd.copernicus.org/articles/16/3849/2023/): winter and summer MLD biases of six OMIP models at 1° and eddy-rich resolution |
| **MLD from Argo** | Maximum winter MLD and its month, from individual profiles | Use the per-profile database for time series in a region; check the profile count per bin and the ice-free coverage [2] | [Holte et al. 2017, Fig. 1](https://repository.library.noaa.gov/view/noaa/59691/noaa_59691_DS1.pdf): maps of maximum monthly MLD, threshold minus algorithm, month of maximum and profile count; data at [mixedlayer.ucsd.edu](https://mixedlayer.ucsd.edu) |
| **N² profiles** | Where the stratification sits and whether T or S sets it | Plot T, S, σθ and N² together by region and season; look for the depth and height of the N² peak and for salinity peaks above the thermocline [1, 7] | [Cheng et al. 2025, Fig. 2](https://michaelmann.net/wp-content/uploads/2025/09/ChengEtAlNatureRev2025.pdf): maps of N² (0–200 m, 200–500 m) and T, S, ρ, N² profiles for the global mean and eight regions; [Capet et al. 2016, Fig. 1](https://bg.copernicus.org/articles/13/1287/2016/): Black Sea profiles with the two N peaks |
| **Hovmöller (time–depth) of temperature** | Seasonal build-up and erosion of the thermocline, and convection events | Overlay the MLD; vertical isotherms down to the MLD in winter mean deep mixing [2] | [Holte et al. 2017, Fig. 3c](https://repository.library.noaa.gov/view/noaa/59691/noaa_59691_DS1.pdf): monthly temperature in the Labrador Sea interior, with algorithm and threshold MLDs |
| **Seasonal cycle of MLD** | Timing of deepening and restratification | Compare monthly MLD curves of the model and observations in regions of deep mixing [5] | [Treguier et al. 2023, Fig. 10 and 11](https://gmd.copernicus.org/articles/16/3849/2023/): seasonal MLD cycles of models and observations in deep- and intermediate-water formation regions |
| **ILD versus MLD** | Barrier layers | Plot the temperature-based ILD against the density-based MLD; points with MLD < ILD are barrier layers [4] | [Kara et al. 2003, Fig. 5](https://www7320.nrlssc.navy.mil/pubs/2003/2000JC000736.pdf): ILD against MLD by latitude band and season |
| **Potential energy anomaly** | Strength and duration of shelf stratification | Map φ in summer and count the days with φ ≥ 50 J/m³; split φ into its temperature and salinity parts to find the driver [6] | [Chen and Staneva 2024, Fig. 3 and 4](https://sp.copernicus.org/articles/4-osr8/7/2024/): φ time series 1993–2022 and its trends on the north-west European shelf; [Scottish Marine Assessment](https://marine.gov.scot/sma/assessment/stratification-potential-energy-anomaly): August φ map with the 20 J/m³ front |
| **Stratification trend time series** | Long-term change against model projections | State the layer (0–200 m, 0–2000 m, pycnocline) and the baseline; compare several datasets [1] | [Cheng et al. 2025, Fig. 3](https://michaelmann.net/wp-content/uploads/2025/09/ChengEtAlNatureRev2025.pdf): global N² anomalies 1960–2024 from three products and CMIP6 projections |

---

## 4. Pitfalls

- **Same definition on both sides**: a model MLD and an observed MLD must use the same variable, threshold and reference
  depth. Using the top model level instead of 10 m changes the monthly MLD by 40 m or more when the top level is about 1
  m deep, and by more than 100 m in some spring profiles [5].
- **Averaged profiles give shallower MLDs**: the mean MLD of individual profiles is generally about 25 % deeper than the
  MLD of their averaged profile (de Boyer Montégut 2004, as reported in [5]). Against a profile-based climatology 80 %
  of CMIP5 models have too shallow summer mixed layers in the North Pacific; against a gridded one, only 24 % [5].
- **Monthly means miss events**: computing the MLD from monthly mean T and S underestimates it by 10–20 m in early
  spring compared with daily fields [5]. Store the MLD online at high frequency.
- **Temperature or fixed density thresholds**: a temperature-only MLD misses barrier layers [3, 4]; 0.03 kg/m³ is a 0.6
  °C step at 0 °C [5]. A variable threshold deepens the tropical MLD by about 10 m, shallows it south of 50° S [5].
- **Shallow and ice-covered mixed layers**: a 10 m reference misses layers thinner than 10 m (eastern tropical Pacific,
  Arctic in summer), and Argo barely covers ice-covered seas [2, 5].
- **Very weak stratification**: in the Labrador and Nordic Seas all methods struggle; the threshold MLD can reach 2000 m
  where the algorithm finds much less [2]. Also check the sign convention of z before trusting an N² field.
- **A trend needs its layer**: stratification trends range from about 1 to 9 % per decade depending on the index and
  method [1]. Never quote a percentage without its layer, dataset and period.
- **Warming does not always stratify**: on the north-west European shelf the thermal part of φ decreased from 2003 to
  2022, because winter warming reached the subsurface water; salinity, including the Baltic outflow, drove the trend of
  density stratification [6]. And the summer mixed layer deepened while stratification rose [10].

---

## 5. Sources

[1] Cheng, L., Li, G., Long, S.-M., et al. (2025). Ocean stratification in a warming climate. Nature Reviews Earth &
Environment, 6, 637–655. https://doi.org/10.1038/s43017-025-00715-5

[2] Holte, J., Talley, L. D., Gilson, J., et al. (2017). An Argo mixed layer climatology and database. Geophysical
Research Letters, 44, 5618–5626. https://doi.org/10.1002/2017GL073426

[3] Holte, J., & Talley, L. (2009). A new algorithm for finding mixed layer depths with applications to Argo data and
Subantarctic Mode Water formation. Journal of Atmospheric and Oceanic Technology, 26, 1920–1939.
https://doi.org/10.1175/2009JTECHO543.1

[4] Kara, A. B., Rochford, P. A., & Hurlburt, H. E. (2003). Mixed layer depth variability over the global ocean.
Journal of Geophysical Research, 108(C3), 3079. https://doi.org/10.1029/2000JC000736

[5] Treguier, A. M., de Boyer Montégut, C., Bozec, A., Chassignet, E. P., Fox-Kemper, B., Hogg, A. McC., Iovino, D.,
Kiss, A. E., Le Sommer, J., Li, Y., Lin, P., Lique, C., Liu, H., Serazin, G., Sidorenko, D., Wang, Q., Xu, X., &
Yeager, S. (2023). The mixed-layer depth in the Ocean Model Intercomparison Project (OMIP): impact of resolving
mesoscale eddies. Geoscientific Model Development, 16, 3849–3872. https://doi.org/10.5194/gmd-16-3849-2023

[6] Chen, W., & Staneva, J. (2024). Characteristics and trends of marine heatwaves in the northwest European Shelf and
the impacts on density stratification. State of the Planet, 4-osr8, 7. https://doi.org/10.5194/sp-4-osr8-7-2024

[7] Capet, A., Stanev, E. V., Beckers, J.-M., et al. (2016). Decline of the Black Sea oxygen inventory. Biogeosciences,
13, 1287–1297. https://doi.org/10.5194/bg-13-1287-2016

[8] Stewart, R. H. Introduction to Physical Oceanography, section 8.5: Stability. LibreTexts.
https://geo.libretexts.org/Bookshelves/Oceanography/Introduction_to_Physical_Oceanography_(Stewart)/08%3A_Equations_of_Motion_with_Viscosity/8.5%3A_Stability
(accessed 2026-12-01)

[9] Marine Scotland (2020). Stratification / potential energy anomaly. Scottish Marine Assessment 2020.
https://marine.gov.scot/sma/assessment/stratification-potential-energy-anomaly (accessed 2026-12-01)

[10] Sallée, J.-B., Pellichero, V., Akhoudas, C., et al. (2021). Summertime increases in upper-ocean stratification and
mixed-layer depth. Nature, 591, 592–598. https://doi.org/10.1038/s41586-021-03303-x
