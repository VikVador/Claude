# Primary production and the fate of organic matter

**Last checked: 2026-12-01** · 11 sources

## In short

Phytoplankton fix about 50 Pg C/yr in the ocean, roughly half of the net primary production (NPP) of the planet, with
only 0.2 % of the planet's plant biomass [1]. This biomass turns over in 2–6 days [2], and most of the carbon is
respired back near the surface [6]. About a fifth, ~10 Pg C/yr, is exported below it by sinking particles, migrating
animals and mixing (4–10 Pg C/yr for sinking particles alone, depending on the method): this is the biological carbon
pump [6]. The export decays with depth, and about 1 % of the production reaches 2000 m [5]. Where it is respired, the
exported carbon consumes oxygen and releases nutrients and CO₂: this shapes the oxygen of the thermocline [7] and the
vertical gradient of inorganic carbon [6]. The numbers to remember: ~50 Pg C/yr produced, ~10 Pg C/yr (~20 %) exported,
~1 % below 2000 m.

---

## 1. Theory

**The physiology is in another file.** How light, nutrients and temperature control phytoplankton growth, and what
chlorophyll measures, are explained in [phytoplankton](phytoplankton.md). The nutrients themselves and the Redfield
ratios are in [nutrients](nutrients.md), oxygen and the apparent oxygen utilisation (AOU) in [oxygen](oxygen.md). This
file follows the carbon once it is fixed.

**Gross, net and community production are different budgets.** Gross primary production (GPP) is all the carbon fixed by
photosynthesis. NPP is GPP minus the respiration of the phytoplankton themselves: the carbon available to the first
heterotrophs [1]. Net community production (NCP) subtracts also the respiration of bacteria and animals [7]. Integrated
over a year in the upper ocean, it is the organic carbon that can leave the layer [7]. Seasonal oxygen budgets at
open-ocean time series give an annual NCP of 4 ± 2 mol O₂/m²/yr, or 2.5 ± 1.2 mol C/m²/yr (about 30 g C/m²/yr) [7]. The
open ocean is therefore net autotrophic.

**NPP is fast and the biomass is small.** Ocean NPP averages 140 g C/m²/yr, against 426 g C/m²/yr on land without ice
[1]. Phytoplankton biomass is 0.30–0.75 Pg C, so it turns over every 2–6 days [2]. A rise of NPP therefore stores no
carbon in the plankton itself. It stores carbon only if it changes the flux of organic matter to the interior [1].
Global ocean NPP is 43.5 Pg C/yr with the VGPM model and 46.9–50.2 Pg C/yr with two other satellite models [2]. The
integrated land–ocean estimate is 48.5 Pg C/yr for the ocean, including 1 Pg C/yr from macroalgae [1].

**Most production runs on recycled nutrients.** Dugdale and Goering (1967) called *new production* the part of NPP
supported by nutrients from outside the euphotic layer, mainly nitrate mixed or upwelled from below
([mixing](../physics/mixing.md)); N₂ fixation is another source of new nitrogen [3]. The rest, the *regenerated
production*, uses ammonium and other nutrients recycled in the layer [3]. Eppley and Peterson (1979) defined the
**f-ratio** as new over total production. They argued that at steady state new production equals the organic matter that
can be exported without the system running down [3]. In the food-web model of Frost (1984), the f-ratio is 0.3. At
steady state the export is set by the supply of new nitrogen, which physics controls, and not by the food web [3]:

$$f = \frac{P_{\mathrm{new}}}{P_{\mathrm{new}} + P_{\mathrm{reg}}} \qquad\text{and, at steady state,}\qquad E \approx P_{\mathrm{new}}$$

**The microbial loop recycles carbon in the surface layer.** Phytoplankton release 5–50 % of the carbon they fix as
dissolved organic matter (DOM). Bacteria use 10–50 % of the fixed carbon, and their production is 5–30 % of primary
production [4]. Heterotrophic flagellates graze the bacteria and are eaten by microzooplankton. This "microbial loop"
returns some of this energy to the classical food chain [4], while much of the organic matter is respired back to
inorganic carbon near the surface [6]. Systems of small cells and microbial grazers export little. Blooms of large cells
(diatoms) fed by new nutrients, and large grazers (copepods, salps) that pack food into fast-sinking faecal pellets,
export much more [3].

**Three pumps export carbon below the euphotic layer.** The *gravitational pump* is the sinking of particles:
aggregates, phytoplankton and faecal pellets. The *migrant pump* is the transport by animals that feed at the surface at
night and respire, excrete or die at depth. The *mixing pump* is the transport of suspended and dissolved organic carbon
by mixing, subduction and the overturning circulation [6]. Their global estimates, all built on satellite NPP, are [6]:

| Pathway                         | Export [Pg C/yr]                       | Approach (as summarised in [6])                       |
| ------------------------------- | -------------------------------------- | ----------------------------------------------------- |
| Gravitational                   | 4.0 · 5.9 · 6.9 · 7.3 · 9.9             | e-ratio of SST · food web · e-ratio of SST and NPP · inverse model · f-ratio of SST |
| Migrant                         | 0.7 · 1.0 · 1.5                         | food web · inverse model · fish meta-analysis         |
| Mixing                          | 0.26 (mixed-layer pump) · 1.9 · 2.3     | seasonal detrainment · DOC subduction · DOC transport |
| Total                           | 9.1 · 10.2                              | two data-assimilated inverse models                   |

The lowest gravitational estimate, 4.0 Pg C/yr, is that of Henson et al. (2011). The highest, 9.9 Pg C/yr, assumes that
export equals new production (f-ratio) [6]. The **export ratio**, or e-ratio, is export divided by NPP. It is 0.07–0.15
for sinking particles (0.26 if export is equated with new production) and about 0.2 in total [6]. In studies compiled
from JGOFS, migrating zooplankton carried on average 4–34 % of the sinking flux, and up to 70 % [3]. The pump keeps
about 1,300 Pg C of respired carbon in the interior, for 127 years on average in one inverse model [6].

**Sinking flux decays with depth as a power law.** Particles are eaten by filter feeders, degraded by attached bacteria,
dissolved into DOC, broken and re-aggregated as they sink [6]. From sediment traps in the north-east Pacific, Martin et
al. (1987) described the decay of the particulate organic carbon (POC) flux $F$ below 100 m by [5, 6]:

$$F(z) = F_{100}\left(\frac{z}{100\ \mathrm{m}}\right)^{-b}, \qquad b = 0.86 \text{ in the original fit [5]}$$

With $b \approx 0.8$, about 15 % of the exported POC reaches 1000 m and 85 % is respired above it [6]. Across 17 JGOFS
sites, $b$ ranges from 0.59 to 1.28, with a mean of 0.82 ± 0.16 [5]. Below 2000 m the flux hardly changes [5]. A useful
*remineralisation length scale* is the depth where the flux has fallen to $1/e$ of its value at 100 m: $z_e =
100\,e^{1/b}$, about 320 m for $b = 0.86$ (computed for this file). The pattern of transfer efficiency is debated. Some
studies find it high in warm oligotrophic regions, others high in cold waters [6]. Microbial degradation of sinking POC
speeds up 3–4 times per 10 °C, and low oxygen slows it [6].

**Remineralisation consumes oxygen and regenerates nutrients.** The respiration rate at depth is the divergence of the
flux, $R(z) = -\partial F/\partial z = b\,F(z)/z$ (written for this file from the Martin curve), so most oxygen is
consumed in the upper few hundred metres. With the classical Redfield composition, oxidising organic matter with 106 C,
16 N and 1 P to CO₂, nitrate and phosphate takes 138 mol O₂, or 1.30 mol O₂ per mol C [8]; realistic compositions,
seawater estimates and most models use more, as detailed in [oxygen](oxygen.md). Below the winter mixed layer, net
respiration is below 0.1 µmol/kg/d. It is too slow to measure directly, and is inferred from AOU and the age of the
water [7]. Where ventilation is slow or the supply of organic matter is high, oxygen is almost entirely consumed [7].
The low-oxygen consequences are in [hypoxia](hypoxia.md); the regenerated nitrate and phosphate return to the surface by
mixing and upwelling, closing the loop of new production ([nutrients](nutrients.md)).

**Little organic carbon is buried.** About 1 % of the particles leaving the surface reach the deep seabed, where most
are respired [3]. Only 0.02–0.2 Pg C/yr is buried in sediments [6]. On shallow shelves, by contrast, the seabed lies
close to the production. In a model of the Black Sea north-western shelf, 74 % of the summer production is in the
surface mixed layer, but 66 % of the respiration of sinking organic matter, including benthic diagenesis, happens below
it [11]. Organic matter stored in the sediment keeps consuming oxygen for years after nutrient inputs fall, with a time
scale of 9.3 years [11].

---

## 2. Across regions

**Gyres, upwelling systems and shelves differ more in export than in production.** Oligotrophic waters (surface
chlorophyll < 0.1 mg/m³) produce 11.0 Pg C/yr, mesotrophic waters 27.4 and eutrophic waters (> 1 mg/m³) only 9.1 [1].
Only 1.7 % of the ocean (5.0 × 10⁶ km²), essentially estuaries and upwelling regions, exceeds 500 g C/m²/yr [1]. The
export ratio changes more. With the e-ratio of Henson et al. (2011), it is about 3 % in the tropics and subtropics and
approaches 20 % in the Southern Ocean [6]. Export is high where diatoms bloom. In the Arabian Sea it peaks in the late
south-west monsoon, more than a month after production starts [3]. Yet the few direct oxygen budgets show little
latitudinal change in annual NCP, unlike satellite and model estimates [7]. The decay exponent $b$ also differs: 0.74 in
the equatorial Pacific, 0.79 in the Arabian Sea, 0.88 in the Southern Ocean and 1.28 in the North Atlantic bloom [5].

**Semi-enclosed and coastal seas are where satellite estimates are worst.** Ocean-colour NPP models lose skill where the
water is shallower than 250 m, even when fed with in situ chlorophyll [9]. In the open Black Sea, depth-integrated
production measured by ¹⁴C rose from 169 mg C/m²/d (1980–1985) to 330 mg C/m²/d (1986–1992), then fell to 271 mg C/m²/d
after 1992 (May–November means) [10]. The authors conclude that climate played an important role, alongside the collapse
of the pelagic ecosystem around 1990 [10]. Details are in [Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Satellite NPP maps (VGPM and others)** | Where and when phytoplankton fix carbon | VGPM: $NPP = C_{sat} \cdot Z_{eu} \cdot f(PAR) \cdot P^B_{opt}(T)$ [1]. It explains 86 % of measured variance with measured $P^B_{opt}$, 58 % when $P^B_{opt}$ comes from SST [2]. NPP is a model product, not an observation [6] | [Ocean Productivity, Oregon State](https://orca.science.oregonstate.edu/index.php): annual 2003 NPP maps of the standard VGPM, the Eppley-VGPM and the CbPM2, which differ markedly |
| **Spread among NPP products** | The uncertainty of "observed" NPP | Compare several algorithms on the same period. Errors can reach 100 % [6] | [Siegel et al. 2023, Fig. 3](https://ntrs.nasa.gov/api/citations/20220013898/downloads/Siegel_et_al_2023.pdf): global means and maps of the CAFE, VGPM and CbPM products, 2006–2016 |
| **Model NPP against in situ ¹⁴C** | Whether a model gets production right, region by region | RMSD and bias of $\log_{10}$ NPP; a target diagram separates bias and variability [9] | [Saba et al. 2011, Fig. 2](https://bg.copernicus.org/articles/8/489/2011/): skill of 21 ocean-colour models in 10 regions; worst in the Black Sea (RMSD 0.44) and the Mediterranean (0.42) |
| **Export from ²³⁴Th and traps; e-ratio** | How much of the production leaves the surface | ²³⁴Th (half-life 24 days) is removed by sinking particles; its deficit relative to ²³⁸U, times POC/²³⁴Th, gives the POC export [3]. Divide by NPP for the e-ratio | [Ducklow et al. 2001, Fig. 4](https://tos.org/oceanography/assets/docs/14-4_ducklow.pdf): POC export against ¹⁴C production at JGOFS sites, with lines of 2, 10 and 50 % |
| **e-ratio maps** | Where export is efficient | Low in the subtropics, high at high latitudes for SST-based models [6] | [Siegel et al. 2023, Fig. 4](https://ntrs.nasa.gov/api/citations/20220013898/downloads/Siegel_et_al_2023.pdf): six global e-ratio climatologies, from empirical to data-assimilated models |
| **Flux profile and Martin exponent** | How deep the exported carbon is respired | Fit $b$ in log–log space. $b$ depends strongly on the flux taken at 100 m [5] | [Berelson 2001, Fig. 2 and 3](https://tos.org/oceanography/assets/docs/14-4_berelson.pdf): POC flux against depth at 17 JGOFS sites, from production to the seafloor, with the fitted $b$ |
| **Euphotic or mixed-layer O₂ budget (NCP)** | The net carbon available for export over a year | Integrate the seasonal O₂ excess above the winter mixed layer, after removing air–sea exchange and bubbles; convert with the O₂:C ratio [7, 8] | [Emerson and Bushinsky 2014, Fig. 1](https://tos.org/oceanography/assets/docs/27-1_emerson.pdf): one year of surface O₂ supersaturation at Ocean Station Papa from a mooring and an air-calibrated Argo float |
| **Long-term series of in situ production** | Trends due to eutrophication or climate | Separate the seasons and the ¹⁴C methods before computing trends [10] | [Yunev et al. 2002, Fig. 7](https://www.int-res.com/articles/meps2002/230/m230p011.pdf): May–November production in the open Black Sea by two ¹⁴C methods, with three periods |

For a model, close the euphotic-layer budget: NPP minus heterotrophic respiration gives NCP, and over a year NCP should
match export by sinking, migration and mixing. A model that matches satellite NPP can still be wrong on export, and
hence on oxygen and nutrients at depth.

---

## 4. Pitfalls

- **Satellite NPP is not a measurement**: it is a model fed by chlorophyll, light and temperature [6]. Products differ
  in total and in pattern; changing only the temperature function of the VGPM moves where production happens [2].
- **¹⁴C methods disagree**: in the open Black Sea, simulated in situ incubations exceeded in situ ones by about 30 % in
  summer and 60 % in winter–spring [10]. Do not mix methods in a trend.
- **Time scales do not match**: incubations last 24 h, traps days to weeks, and ²³⁴Th has a half-life of 24 days [3].
  Production and export can be uncorrelated, or lag by more than a month [3]. Differences below a factor of two are hard
  to resolve [3].
- **The export depth is arbitrary**: 100 m, 150 m, the euphotic depth or the mixed layer give different numbers. In the
  equatorial Pacific, fluxes at 100 m of 2.5 and 7.3 mmol C/m²/d gave $b$ = 0.53 and 0.97 [5].
- **f-ratio ≠ e-ratio**: equating export with ¹⁵N new production gave 9.9 Pg C/yr; an SST-based e-ratio from ²³⁴Th gave
  4.0 Pg C/yr [6]. State which ratio and which data.
- **Gravitational flux is not the whole pump**: migration and mixing add about 3 of the 10 Pg C/yr in a recent inverse
  model [6]. Traps and ²³⁴Th see only sinking particles.
- **Shallow traps are biased**: water flow over the trap, swimmers and sample preservation [3]. Traps shallower than
  about 1500 m tend to under-collect [5].
- **$b$ is not a constant**: 0.59–1.28 across sites [5]. A model with one global $b$ will misplace the respiration, and
  so the oxygen minimum and the nutrient maximum.
- **Units**: 1 mmol C = 12 mg C; 100 mg C/m²/d = 36.5 g C/m²/yr; 1 Pg = 10¹⁵ g = 1 Gt.

---

## 5. Sources

[1] Field, C. B., Behrenfeld, M. J., Randerson, J. T., et al. (1998). Primary production of the biosphere: Integrating
terrestrial and oceanic components. Science, 281(5374), 237–240. https://doi.org/10.1126/science.281.5374.237

[2] Behrenfeld, M. J., & Falkowski, P. G. (1997). Photosynthetic rates derived from satellite-based chlorophyll
concentration. Limnology and Oceanography, 42(1), 1–20. https://doi.org/10.4319/lo.1997.42.1.0001

[3] Ducklow, H. W., Steinberg, D. K., & Buesseler, K. O. (2001). Upper ocean carbon export and the biological pump.
Oceanography, 14(4), 50–58. https://doi.org/10.5670/oceanog.2001.06

[4] Azam, F., Fenchel, T., Field, J. G., et al. (1983). The ecological role of water-column microbes in the sea. Marine
Ecology Progress Series, 10, 257–263. https://doi.org/10.3354/meps010257

[5] Berelson, W. M. (2001). The flux of particulate organic carbon into the ocean interior: A comparison of four U.S.
JGOFS regional studies. Oceanography, 14(4), 59–67. https://doi.org/10.5670/oceanog.2001.07

[6] Siegel, D. A., DeVries, T., Cetinić, I., et al. (2023). Quantifying the ocean's biological pump and its carbon cycle
impacts on global scales. Annual Review of Marine Science, 15, 329–356.
https://doi.org/10.1146/annurev-marine-040722-115226

[7] Emerson, S. R., & Bushinsky, S. (2014). Oxygen concentrations and biological fluxes in the open ocean.
Oceanography, 27(1), 168–171. https://doi.org/10.5670/oceanog.2014.20

[8] Paulmier, A., Kriest, I., & Oschlies, A. (2009). Stoichiometries of remineralisation and denitrification in global
biogeochemical ocean models. Biogeosciences, 6, 923–935. https://doi.org/10.5194/bg-6-923-2009

[9] Saba, V. S., Friedrichs, M. A. M., Antoine, D., et al. (2011). An evaluation of ocean color model estimates of
marine primary productivity in coastal and pelagic regions across the globe. Biogeosciences, 8, 489–503.
https://doi.org/10.5194/bg-8-489-2011

[10] Yunev, O. A., Vedernikov, V. I., Basturk, O., et al. (2002). Long-term variations of surface chlorophyll a and
primary production in the open Black Sea. Marine Ecology Progress Series, 230, 11–28. https://doi.org/10.3354/meps230011

[11] Capet, A., Beckers, J.-M., & Grégoire, M. (2013). Drivers, mechanisms and long-term variability of seasonal
hypoxia on the Black Sea northwestern shelf – is there any recovery after eutrophication? Biogeosciences, 10, 3943–3962.
https://doi.org/10.5194/bg-10-3943-2013
