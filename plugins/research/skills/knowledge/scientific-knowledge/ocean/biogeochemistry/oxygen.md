# Oxygen

**Last checked: 2026-12-01** · 9 sources

## In short

Dissolved oxygen (O₂) is set by a balance between gas exchange with the atmosphere, photosynthesis, respiration and
transport by the circulation [4]. Its solubility falls as the water warms or gets saltier. Seawater at salinity 35 holds
about 348 µmol/kg at 0 °C, but only 191 µmol/kg at 30 °C (computed for this file from [1, 2]). Below the surface, the
gap between the saturation value and the measured value is called the apparent oxygen utilisation (AOU). It records how
much oxygen was respired since the water left the surface, but correcting it for undersaturated source waters lowers
deep-ocean estimates by about 25 % [5]. The number to remember is about 2 % per °C: the change in solubility with
temperature near 15 °C (computed for this file from [1, 2]).

---

## 1. Theory

**Solubility depends on temperature, salinity and pressure.** The solubility $O_2^*$ is the concentration in equilibrium
with water-saturated air at a total pressure of 1 atm [1, 2]. The standard fit is the one by Garcia and Gordon (1992),
using the data of Benson and Krause (1984) [1]. In this fit, $\ln O_2^*$ is a polynomial in a scaled temperature $T_s =
\ln\left[(298.15 - t)/(273.15 + t)\right]$, plus terms in $S$ and $S^2$ [1]. It is valid from the freezing point to 40
°C and for salinities of 0–42 [1]. Older fits (Weiss 1970) differ from it by up to 0.7 % (2.6 µmol/kg), mostly in cold
and salty water [1]. The values below were computed for this file with the coefficients given in [2].

| Temperature | S = 0 (fresh water)        | S = 35 (open ocean)        |
| ----------- | -------------------------- | -------------------------- |
| 0 °C        | 457 µmol/kg · 14.6 mg/L    | 348 µmol/kg · 11.4 mg/L    |
| 10 °C       | 353 µmol/kg · 11.3 mg/L    | 275 µmol/kg · 9.0 mg/L     |
| 20 °C       | 285 µmol/kg · 9.1 mg/L     | 226 µmol/kg · 7.4 mg/L     |
| 30 °C       | 237 µmol/kg · 7.6 mg/L     | 191 µmol/kg · 6.2 mg/L     |

Near 15 °C and S = 35, solubility drops by about 2.0 % per °C and by 0.7 % per unit of salinity in µmol/kg (0.6 % in
µmol/L) (computed for this file from [1, 2]). Water at S = 35 saturated at 10 °C and warmed to 20 °C without gas
exchange is therefore 122 % saturated. Hydrostatic pressure raises the partial pressure of a dissolved gas by about 14 %
per 1000 dbar, so a deep sample cannot be "saturated" in the same sense as a surface sample [2, 3].

**Saturation compares the water with the air above it.** Saturation can be written with concentrations or with partial
pressures, and both give the same number [2]:

$$\mathrm{sat}_{O_2} = \frac{O_2}{O_2^*} = \frac{pO_2}{pO_{2,\mathrm{air}}}, \qquad pO_{2,\mathrm{air}} = 0.20946\,(p_{\mathrm{air}} - p_{\mathrm{H_2O}})$$

Here 0.20946 is the mole fraction of O₂ in dry air and $p_{\mathrm{H_2O}}$ is the water vapour pressure [2]. Tables give
$O_2^*$ at 1 atm. Where the air pressure is lower, as over the Southern Ocean, water that is "100 % saturated at 1 atm"
is in fact supersaturated relative to the local air [2]. Always state which reference was used [2].

**Air–sea exchange pulls the surface towards saturation.** The flux is written as a transfer velocity times the
departure from equilibrium [9]:

$$F = k\,(O_2 - O_2^*)$$

with $F > 0$ towards the atmosphere. The transfer velocity $k$ grows with wind speed, roughly linearly through the
unbroken surface and much faster once waves break [9]. Its interfacial part scales with the Schmidt number as
$(Sc/660)^{-n}$ [9]. In the open ocean, $k$ for CO₂ rarely exceeds 100 cm/h for winds up to 20 m/s [9]. With an
illustrative 10 cm/h, a 50 m mixed layer relaxes towards saturation with an e-folding time $h/k$ of about 3 weeks
(computed for this file). Equilibration is therefore fast compared with a season, but never perfect: subpolar surface
waters are 3–10 % undersaturated in winter, and more than 20 % near Antarctica [4]. **Bubbles** from breaking waves are
pushed under by hydrostatic and surface-tension pressure. They favour invasion over evasion and leave the water slightly
supersaturated [9]. In a laboratory tank, invasion exceeded evasion by about 5 % for O₂ (Asher et al. 1996, cited in
[9]); bubbles matter most for poorly soluble gases such as O₂, at high winds [9].

**AOU measures respiration only if the water left the surface saturated.** AOU is the saturation value at the in-situ
potential temperature and salinity minus the measured O₂ [4, 5]:

$$\mathrm{AOU} = O_2^*(\theta, S) - O_2$$

It grows as a water parcel ages below the surface [4]. It assumes that the preformed oxygen, the O₂ a parcel had when it
was last at the surface, equals $O_2^*$ [5]. But most deep water forms in winter at high latitudes, where the surface is
undersaturated [5]. Cooling, upwelling of old water and sea ice keep it there [5]. AOU therefore overestimates the true
oxygen utilisation (TOU), which models can track with a preformed-O₂ tracer. In six models the maximum AOU−TOU
difference ranged from 23 to 117 mmol/m³ [5]. Corrected along isopycnals (EOU), the observed global-mean oxygen
utilisation drops from 153 to 115.5 mmol/m³, and the deep-ocean estimate (2000–4000 m) by 30–40 mmol/m³, about 25 % [5].

**Production and respiration move O₂ and carbon in a fixed ratio.** Photosynthesis releases O₂ and respiration consumes
it, so O₂ follows the biological pump [4]. The ratio depends on the composition of the organic matter [6]. Respiring
organic matter with 106 mol of C and 1 mol of P, and nitrifying its nitrogen, consumes 138 mol of O₂ for Redfield's
carbohydrate-like composition (O₂:C = 1.30), and 150 mol for a realistic mix of proteins, lipids and carbohydrates
(Anderson 1995, as cited in [6]; O₂:C = 1.42) [6]. Ratios derived from dissolved properties (nitrate, phosphate, carbon,
O₂) give 165–178 mol per mol of P [6]. Three of the four global models compared in [6] use an O₂:C of about 1.4–1.5, the
fourth 1.9 [6]. Of the 150 mol, 32 mol (2 per N) oxidise ammonia to nitrate [6]. Production fuelled by ammonium
therefore releases about 1.1 mol of O₂ per mol of C (computed for this file from [6]). This ratio of O₂ released to CO₂
fixed is the photosynthetic quotient. The nutrient side of this stoichiometry is in [nutrients](nutrients.md), and the
rates in [primary production](primary-production.md).

**The vertical profile has a maximum, an oxycline and a minimum.** Three factors set the O₂ of a subsurface parcel: its
preformed O₂, the oxygen utilisation rate (OUR) and the time since it left the surface [4]. The OUR falls by a factor of
10–50 between 100 and 1000 m [4]. In oligotrophic waters, a **subsurface oxygen maximum** forms at 40–125 m [8]. Oxygen
produced by photosynthesis accumulates under the seasonal thermocline ([stratification](../physics/stratification.md)),
where gas exchange cannot remove it [7]. Near Hawaii it grows steadily for about 300 days after the autumn mixing [7].
Warming of the mixed layer above, or the sinking of isopycnals, can also create it [8]. Below the euphotic zone, O₂
decreases quickly with depth: this layer is the **oxycline**. It is often located by the depth of maximum $-\partial
O_2/\partial z$, or by the depth of a threshold isoline (written for this file). The **oxygen minimum** sits at 400–1200
m, near the base of the permanent thermocline [4]. Above it, water is better ventilated
([mixing](../physics/mixing.md)); below it, the OUR is lower and the preformed O₂ of cold deep water is higher [4]. The
mean O₂ of the ocean is about 178 µmol/kg [4]. Where the minimum drops below hypoxic levels it forms an oxygen minimum
zone, described in [hypoxia](hypoxia.md).

**Units differ by density and by the mass or volume of O₂.** Conversions use exact factors [2]:

| From                 | To µmol/L     | Note                                                                  |
| -------------------- | ------------- | --------------------------------------------------------------------- |
| 1 mL/L (gas at STP)  | 44.6596       | molar volume of O₂, 22.3916 L/mol [2]                                 |
| 1 mg/L               | 31.2512       | molar mass of O₂, 31.9988 g/mol [2]; so 1 mL/L = 1.429 mg/L            |
| 1 µmol/kg            | × ρ (kg/L)    | ρ is the potential density at 0 dbar [2]                              |

1 mmol/m³ equals 1 µmol/L. Values in µmol/L are about 3 % larger than in µmol/kg (2–3 % for densities of 1.02–1.03
kg/L), a difference that is hard to spot [3]. Partial pressure (hPa) is the natural unit at the air–sea interface
and for optodes [3]. The recommended unit for concentrations in seawater is µmol/kg [3].

**Measurement: Winkler bottles calibrate optodes on floats.** The Winkler titration (1888) is still the reference method
[3, 4]. Its analytical precision is ±0.1 % or better (Culberson et al. 1991, as cited in [1]). Optodes measure the
quenching of a luminescent dye by O₂ [3]. They respond to the partial pressure, not the concentration, so their output
must be corrected for salinity and pressure [2, 3]; uncorrected optodes read about 4.3 % too low per 1000 dbar [3].
Their drift, the in-air reference that corrects it on Biogeochemical-Argo floats, data modes and QC flags are in
[observations](../evaluation/observations.md).

---

## 2. Across regions

**The same profile shape takes very different values from basin to basin.** In subtropical gyres, the subsurface maximum
grows below the seasonal thermocline. Near Hawaii it implies a net community production of about 15 mmol C/m³/yr at the
base of the pycnocline, against 7 mmol C/m³/yr in the South Pacific gyre [7]. In the Mediterranean, a reanalysis puts
the summer maximum at 230–250 mmol/m³ and 30–100 m, shallower and richer in the west [8]. High-latitude formation
regions set the preformed O₂ of the deep ocean: 86 % saturation for dense Southern Ocean water, 96 % in the northern
North Atlantic [5]. AOU is below 100 mmol/m³ in young North Atlantic Deep Water. It reaches 200 mmol/m³ at 200–1000 m in
the tropical Atlantic and more than 280 mmol/m³ at 200–2000 m in the tropical and North Pacific [5]. The North Pacific
tropical gyre hosts the largest oxygen minimum zone of the world [4]. In the Black Sea, the oxygenated layer sits on top
of anoxic water ([Black Sea](../regions/black-sea.md), [anoxia and redox](anoxia-and-redox.md)); basin values are in
[global ocean](../regions/global-ocean.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Percent-saturation map** | Where the surface gains or loses O₂, and the preformed O₂ of new water masses | Values below 100 % in winter at high latitude are normal [4, 5]. Check the reference pressure (1 atm or local) [2] | [Duteil et al. 2013, Fig. 2 and 5](https://bg.copernicus.org/articles/10/7723/2013/bg-10-7723-2013.pdf): O₂ saturation at 50 m where dense water outcrops, and observed saturation maps (annual and winter) |
| **AOU section** | The age and the respiration history of water masses | AOU grows along the path of the water and peaks at intermediate depths [5]. Read it as an upper bound of respiration [5] | [Duteil et al. 2013, Fig. 1](https://bg.copernicus.org/articles/10/7723/2013/bg-10-7723-2013.pdf): AOU along 30° W (Atlantic) and 150° W (Pacific), World Ocean Atlas against six models |
| **AOU against true utilisation** | How much of the AOU comes from undersaturated source water | In a model, subtract a preformed-O₂ tracer (TOU) from AOU; in data, use an isopycnal correction (EOU) [5] | [Duteil et al. 2013, Fig. 3 and 9](https://bg.copernicus.org/articles/10/7723/2013/bg-10-7723-2013.pdf): AOU−TOU in six models, and AOU−EOU of 30–40 mmol/m³ in the deep observed ocean |
| **Depth of an O₂ isoline** | The depth of the oxycline or of the top of the low-O₂ layer | Map the shallowest depth where O₂ crosses a threshold; it shoals over oxygen minimum zones [4] | [Keeling et al. 2010, Fig. 3](https://doi.org/10.1146/annurev.marine.010908.163855): O₂ at the depth of the minimum, and depth of the 60 µmol/L isoline |
| **O₂–σθ diagram** | O₂ changes that are not caused by isopycnals moving up and down | Plot every profile of O₂ against density; at depth the profiles fall on one tight curve, and the float O₂ repeated to ±1.5 µmol/kg over three years [7]. A departure points to production, respiration, a change of water mass (the split of Fig. 1d [7]) or a sensor problem. See [isopycnals](../physics/isopycnals.md) | [Riser and Johnson 2008, Fig. 1c–d](https://www.nature.com/articles/nature06441/figures/1): three years of raw float O₂ against density in the North and South Pacific gyres |
| **Subsurface-maximum map** | Where production accumulates under the thermocline | Map the concentration and depth of the summer maximum; compare with floats for the model error [8] | [Di Biagio et al. 2022, Fig. 4 and 6](https://bg.copernicus.org/articles/19/5553/2022/): model O₂ error against BGC-Argo floats, and maps of the concentration and depth of the summer maximum in the Mediterranean |
| **Sensor drift check** | Whether a float O₂ trend is real or instrumental | Compare deep O₂ with a climatology or a Winkler reference, and the in-air readings with the atmosphere [3] | [Bittig et al. 2018, Fig. 7 and 9](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2017.00429/full): loss of optode sensitivity over time, and drift rates of floats from in-air data |

---

## 4. Pitfalls

- **µmol/L is not µmol/kg**: the difference of about 3 % is larger than the 0.5 % accuracy target for floats [3]. Verify
  the unit with surface saturation or deep values [3].
- **AOU is not respiration**: it includes the undersaturation of the source water; correcting for it lowers the
  deep-ocean estimate by about 25 % [5]. Mixing waters of equal density but different temperatures biases it low, by at
  most a few percent [5].
- **Solubility formula and reference**: Weiss (1970) and Garcia and Gordon (1992) differ by up to 0.7 % in cold, salty
  water [1], and "100 % at 1 atm" is not equilibrium where air pressure is lower [2]. Use one formula and say which
  reference pressure.
- **Supersaturation has several causes**: photosynthesis, radiative warming (also below the mixed layer) and bubbles [5,
  9]. Inert gases such as N₂ and noble gases are measured to separate the physical part [9].
- **Sensor offsets look like biology**: on two Pacific floats, mixed-layer O₂ read 10–16 µmol/kg below saturation, an
  offset of calibration rather than of the ocean [7]. Prefer adjusted (in-air or Winkler-referenced) data [3].
- **Response time smears gradients**: uncorrected optodes underestimated winter mixed-layer O₂ by 5 µmol/kg in the Gulf
  of Alaska [3]. Profiles through a sharp oxycline are smoothed and shifted.
- **Trends near the sensor accuracy**: trends of a few µmol/kg per decade must be detected [4], while a drift of ±0.5
  %/yr adds up to several percent over a multi-year float deployment [3]. Trends and their causes are in
  [hypoxia](hypoxia.md).

---

## 5. Sources

[1] Garcia, H. E., & Gordon, L. I. (1992). Oxygen solubility in seawater: Better fitting equations. Limnology and
Oceanography, 37(6), 1307–1312. https://doi.org/10.4319/lo.1992.37.6.1307

[2] Bittig, H., Körtzinger, A., Johnson, K., Claustre, H., Emerson, S., Fennel, K., Garcia, H., Gilbert, D., Gruber,
N., Kang, D.-J., Naqvi, W., Prakash, S., Riser, S., Thierry, V., Tilbrook, B., Uchida, H., Ulloa, O., & Xing, X.
(2018). SCOR WG 142: Quality control procedures for oxygen and other biogeochemical sensors on floats and gliders.
Recommendations on the conversion between oxygen quantities for Bio-Argo floats and other autonomous sensor platforms.
Ifremer. https://doi.org/10.13155/45915

[3] Bittig, H. C., Körtzinger, A., Neill, C., et al. (2018). Oxygen optode sensors: Principle, characterization,
calibration, and application in the ocean. Frontiers in Marine Science, 4, 429. https://doi.org/10.3389/fmars.2017.00429

[4] Keeling, R. F., Körtzinger, A., & Gruber, N. (2010). Ocean deoxygenation in a warming world. Annual Review of
Marine Science, 2, 199–229. https://doi.org/10.1146/annurev.marine.010908.163855

[5] Duteil, O., Koeve, W., Oschlies, A., et al. (2013). A novel estimate of ocean oxygen utilisation points to a reduced
rate of respiration in the ocean interior. Biogeosciences, 10, 7723–7738. https://doi.org/10.5194/bg-10-7723-2013

[6] Paulmier, A., Kriest, I., & Oschlies, A. (2009). Stoichiometries of remineralisation and denitrification in global
biogeochemical ocean models. Biogeosciences, 6, 923–935. https://doi.org/10.5194/bg-6-923-2009

[7] Riser, S. C., & Johnson, K. S. (2008). Net production of oxygen in the subtropical ocean. Nature, 451, 323–325.
https://doi.org/10.1038/nature06441

[8] Di Biagio, V., Salon, S., Feudale, L., et al. (2022). Subsurface oxygen maximum in oligotrophic marine ecosystems:
Mapping the interaction between physical and biogeochemical processes. Biogeosciences, 19, 5553–5574.
https://doi.org/10.5194/bg-19-5553-2022

[9] Dong, Y., Jähne, B., Woolf, D. K., et al. (2026). The role of bubbles in air–sea gas exchange: A critical review.
Reviews of Geophysics, 64, e2025RG000903. https://doi.org/10.1029/2025RG000903
