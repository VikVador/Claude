# Seawater

**Last checked: 2026-12-01** · 8 sources

## In short

Seawater is described by three measured quantities, in situ temperature, Practical Salinity and pressure, from which
every other property is computed with an equation of state. Since 2010 the standard is TEOS-10: it replaces potential
temperature θ by Conservative Temperature Θ and Practical Salinity S_P (unitless) by Absolute Salinity S_A (g/kg)
[1, 2]. Getting these variables right matters because a model and an observation that use different variables
disagree before any physics is involved: θ − Θ is typically ±0.1 °C and up to −1.4 °C, and S_A exceeds S_P by about
0.5 % [1, 2]. The density depends nonlinearly on T, S and p, which creates cabbeling and thermobaricity [1, 4].
The number to remember: S_A ≈ (35.16504/35) × S_P g/kg, plus a small regional anomaly [2].

---

## 1. Theory

**Related concepts are in other files.** N² and the mixed layer: [stratification](stratification.md); neutral density
and T–S diagrams: [isopycnals](isopycnals.md); convection: [mixing](mixing.md); Argo and CTD flags:
[observations](../evaluation/observations.md). This file covers the variables, the equation of state and conversions.

**In situ temperature is measured, potential temperature removes the effect of pressure.** A sinking parcel is
compressed and warms without any exchange of heat, by 0.1–0.2 °C/km (adiabatic lapse rate): at 5 °C and S = 35, lowered
from the surface to 4000 m, it warms to 5.45 °C [3]. Potential temperature θ is the temperature a parcel would have if
brought adiabatically, without change of salinity, to a reference pressure, usually 0 dbar [1, 3]. Below the surface θ
is always lower than the in situ temperature t, by about 0.1 °C per 1000 dbar [2, 3].

**Conservative Temperature measures heat content.** Θ is the potential enthalpy divided by a fixed heat capacity,
$\Theta = h^0 / c_p^0$ with $c_p^0 = 3991.86795711963\ \mathrm{J\,kg^{-1}\,K^{-1}}$ [1]. It is about 100 times more
conservative under mixing than θ, and the air–sea heat flux is exactly proportional to the flux of Θ [2]. The two differ
by up to −1.4 °C, but typically by no more than ±0.1 °C [2]; the value of $c_p^0$ makes their mean difference at the sea
surface close to zero [1].

**Practical Salinity is a conductivity ratio, not a mass.** S_P (PSS-78) is defined from the ratio of the conductivity
of the sample at 15 °C and 1 atm to that of a standard KCl solution; S_P = 35 when the ratio is 1 [1]. It is unitless:
writing "psu" is common but technically incorrect, and S_P is defined only for 2 < S_P < 42 [1]. Salinities given with
three decimals come from conductivity (accuracy 0.001); two decimals usually mean titration before 1960 (accuracy about
0.02) [3].

**Absolute Salinity is the mass fraction of dissolved material, in g/kg.** TEOS-10 first defines the Reference Salinity,
the best estimate of S_A for Standard Seawater, then adds a regional anomaly δS_A for the dissolved matter (linked to
silica, nitrate and alkalinity) that conductivity does not see [1, 2, 3]:

$$S_A = S_R + \delta S_A = \frac{35.16504\ \mathrm{g\,kg^{-1}}}{35}\, S_P + \delta S_A$$

S_A/(g/kg) and S_P differ by about 0.5 % [1]. The mean absolute δS_A is 0.0107 g/kg [3]; it reaches 0.027 g/kg in the
northern North Pacific, which is about 0.020 kg/m³ of density [2]. Ignoring it misestimates the thermal wind by more
than 2 % for 58 % of the data below 1000 m [2]. Preformed Salinity S_* removes the biogeochemical part and is the truly
conservative salinity [2]. Databases keep what was measured: S_P, t and sea pressure p; S_A, S_R, S_* and Θ must never
be submitted to them, and are computed when needed with the GSW toolbox [2].

| Variable              | Symbol | Unit | What it is                               | Used by                              |
| --------------------- | ------ | ---- | ---------------------------------------- | ------------------------------------ |
| In situ temperature   | t      | °C   | measured (ITS-90)                        | CTD, Argo, archives [2]              |
| Potential temperature | θ      | °C   | t brought adiabatically to 0 dbar        | EOS-80 and older models [3, 5]       |
| Conservative Temp.    | Θ      | °C   | potential enthalpy / $c_p^0$             | TEOS-10 analyses and models [2, 5]   |
| Practical Salinity    | S_P    | —    | conductivity ratio (PSS-78)              | measured, archived, EOS-80 [1, 3]    |
| Absolute Salinity     | S_A    | g/kg | mass fraction of dissolved material      | TEOS-10 analyses and models [2, 5]   |
| Sea pressure          | p      | dbar | absolute pressure − 101 325 Pa           | instruments, archives [1]            |

**The equation of state links density to S, T and p.** Under TEOS-10, density is computed as $\rho(S_A, \Theta, p)$ with
a 75-term polynomial whose rms error, 0.0002 kg/m³, is twenty times smaller than the uncertainty of the laboratory data
(0.004 kg/m³) [2]. The older EOS-80 is a function of (S_P, t, p), accurate to about 0.009 kg/m³ [3]. For dynamics, what
matters is how density changes with T and S. Around a reference state:

$$\rho \approx \rho_0\,[\,1 - \alpha(\Theta - \Theta_0) + \beta(S_A - S_0)\,]$$

The haline coefficient barely varies: in Boussinesq form ρ₀β ≈ 0.77 kg/m³ per g/kg, within about 2 % [4]. The thermal
coefficient ρ₀α varies a lot: about 0.24 kg/m³/K at the surface on average, 0.05 at the polar surface, up to 0.32 in the
warm thermocline, and it can turn negative in fresh water near freezing [4]. A warming of 1 K at S = 35 lowers σ by
about 0.34 kg/m³ at 30 °C but only by 0.06 kg/m³ at 0 °C, while +0.5 in salinity raises it by about 0.4 kg/m³ at all
temperatures [3]. Salinity therefore controls density in cold and fresh waters.

**The nonlinearity creates cabbeling and thermobaricity.** The curves of constant density are curved in the T–S plane,
so mixing two parcels of equal density but different T and S gives a denser mixture: this is cabbeling [3]. The thermal
expansion coefficient also grows with pressure, and cold water is more compressible than warm water: this is
thermobaricity [1, 3, 4]. Mediterranean Water (13.4 °C, 37.8) is denser than Nordic Seas Overflow Water (about 1 °C,
34.9) at its sill, yet the colder overflow becomes denser at depth and reaches the bottom of the North Atlantic [3].
Both effects drive flow across neutral surfaces in proportion to the lateral mixing of heat [1]. They are not small: an
ocean model with a linear equation of state ends up 2 °C colder (global mean 1.98 °C instead of 3.88 °C), while a
four-parameter equation with a T² term (cabbeling) and a T·p term (thermobaricity) gives a reasonably realistic
circulation [4].

**Density and the σ notations.** In situ density ranges from about 1021 kg/m³ at the surface to 1070 kg/m³ at 10 000
dbar, mostly by compression; oceanographers write σ = ρ − 1000 kg/m³ [3].

| Notation        | Definition                                               | Status                                     |
| --------------- | -------------------------------------------------------- | ------------------------------------------ |
| σ_t             | density at in situ t (not θ) and p = 0, minus 1000       | old-fashioned, not in TEOS-10 [1]          |
| σ_θ, σ_Θ, σ_0   | potential density referenced to 0 dbar, minus 1000       | upper ocean, roughly the top 500 m [3]     |
| σ_1, σ_2, σ_3, σ_4 | potential density referenced to 1000, 2000, 3000, 4000 dbar | deep layers; reference within 500 m of the depth studied [3] |
| γⁿ              | neutral density, depends on position                     | see [isopycnals](isopycnals.md) [3]        |

σ_θ and σ_Θ are the same number, since θ and Θ do not change during the adiabatic pressure change [1]. Because of
thermobaricity, the order of two parcels can change with the reference pressure [3]: early isopycnal models using σ_0 as
their coordinate put Antarctic Bottom Water above North Atlantic Deep Water [4].

**Pressure is not depth.** Sea pressure is absolute pressure minus one standard atmosphere, in decibars (1 dbar = 10⁴
Pa) [1, 3]. A change of 1 dbar corresponds to slightly less than 1 m: 1000 dbar is 990 m (1 %), 4000 dbar is 3932 m (1.7
%) and 6000 dbar is 5872 m (2.1 %) [3]. NEMO approximates pressure in dbar by depth in metres in its equation of state
[5]. The exact conversion depends on latitude and, by up to 4 m at 5000 dbar, on density [1].

**Freezing point, maximum density and sound speed in one line each.** Freezing: −1.919 °C for S_A = 35.165 g/kg at the
surface, lowered by about 57 mK per g/kg of salt and 0.75 mK per dbar [1]. Maximum density: about 4 °C for pure water,
below the freezing point when S_A exceeds 23.8 g/kg (24.7 in the older value of [3]) [1]. Sound speed: about 1449 m/s at
0 °C, S = 35, p = 0, plus 4.5 m/s per K, 1.3 m/s per unit of salinity and 16 m/s per 1000 dbar [3].

**Typical ranges.** Values below are climatological means ± one standard deviation, Θ and S_A [4], unless noted.

| Water                    | Θ (°C)          | S_A (g/kg)      | Notes                                             |
| ------------------------ | --------------- | --------------- | ------------------------------------------------- |
| Global ocean (volume)    | 3.90 ± 4.46     | 34.89 ± 0.35    | mean depth 2055 m [4]                             |
| Sea surface              | 18.15 ± 9.80    | 34.88 ± 1.28    | T from freezing (about −1.7) to about 30 °C [3]   |
| Polar surface (> 60°)    | 0.03 ± 2.26     | 33.25 ± 2.04    | ρ₀α only 0.05 kg/m³/K [4]                     |
| Baltic Sea               | —               | brackish; S_A − S_R up to 0.087 | halocline at about 60 m [2, 6]         |
| Black Sea (model [7])    | CIL < 8; ≈ 9 below 300–400 m | S ≈ 18 at the shelf front; volume mean of the model 21.16 (‰, not S_A) | halocline 70–150 m, CIL 25–70 m in the MEDAR climatology [7] |

---

## 2. Across regions

**In the open ocean temperature dominates density; in brackish seas salinity does.** Temperature sets most of the
density variations, except where surface waters are freshened by rain, rivers or ice melt: at high latitudes and under
the tropical rain belt [3]. In the Baltic Sea, river water over marine inflow keeps a permanent halocline at about 60 m,
and rivers bring dissolved calcium carbonate, so the salt composition differs from Standard Seawater: TEOS-10 uses S_A −
S_R = 0.087 g/kg × (1 − S_P/35) there [2, 6], and the GSW function `SA_from_SP` switches to this formula when the
position is in the Baltic [2]. Below S_A = 23.8 g/kg the temperature of maximum density is above the freezing point
(2.46 °C and −0.38 °C at 7 g/kg), so the water column cools and freezes as fresh water does [1, 3]; this interplay
controls winter convection in the Baltic [1]. In the Black Sea, a model shows fresher shelf water (S below about 18)
around the basin, and the MEDAR climatology a halocline at 70–150 m above the anoxic deep water and a cold intermediate
layer (< 8 °C) at about 25–70 m [7]. Details are in [Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

**Before comparing a model with observations, convert both to the same variables.** Read the model's namelist and
metadata: NEMO with `ln_teos10` uses Θ and S_A (and needs an initial state in Θ and S_A); with `ln_eos80` it uses θ and
S_P [5]. The CF standard names distinguish `sea_water_conservative_temperature`, `sea_water_potential_temperature`,
`sea_water_absolute_salinity` and `sea_water_practical_salinity`; the generic `sea_water_salinity` does not say which
salinity it is [8]. Observations come as (S_P, t, p): convert them with `SA_from_SP(SP, p, lon, lat)` then
`CT_from_t(SA, t, p)`, and compute densities with `sigma0(SA, CT)` or `rho(SA, CT, p_ref)` [2]. Convert depth and
pressure with `z_from_p` and `p_from_z` [1, 2].

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **θ − Θ map** | Where the choice of temperature variable matters | Compare the difference with the bias you study; it is typically within ±0.1 °C and reaches −1.4 °C [2] | [McDougall & Barker, Fig. A.17.1 (p. 10)](https://www.teos-10.org/pubs/Getting_Started.pdf): contours of θ − Θ, showing where θ is not conserved |
| **δS_A map and section** | Where S_A differs from S_R | The largest values (0.027 g/kg, northern North Pacific) change deep density gradients and the thermal wind [2] | [McDougall & Barker, Fig. 2 (p. 6)](https://www.teos-10.org/pubs/Getting_Started.pdf): δS_A at 2000 dbar and a section along 180° E, largest in the North Pacific |
| **In situ vs potential temperature profile** | The adiabatic warming with depth | t − θ grows with pressure, by about 0.1 °C per 1000 dbar [2, 3] | [Talley et al., Fig. 3.3](https://sam.ucsd.edu/ltalley/sio210/DPO/TALLEY_9780750645522_chapter3.pdf): T and θ, conductivity and salinity in the northeastern North Pacific |
| **T–S diagram with σ contours** | Water masses and the density of each pair (T, S) | Use (S_A, Θ) with σ contours from TEOS-10; under TEOS-10, σ contours cannot be drawn on an (S_P, θ) diagram [2]. Compare σ_0 and σ_4 contours to see thermobaricity [3] | [Talley et al., Fig. 3.5](https://sam.ucsd.edu/ltalley/sio210/DPO/TALLEY_9780750645522_chapter3.pdf): potential density at 0 and 4000 dbar on the θ–S plane, with Mediterranean and Nordic overflow waters |
| **Thermal expansion coefficient** | Where temperature can change density | Low α (cold, polar water) means salinity controls stratification [3, 4] | [Roquet et al. 2015, Fig. 1](https://nora.nerc.ac.uk/id/eprint/513019/1/jpo-d-15-0080%252E1.pdf): surface map and Atlantic section of α, and the potential α along 30° W |
| **Pressure–depth relation** | The error of 1 dbar = 1 m | The gap grows to about 2 % at 6000 dbar [3] | [Talley et al., Fig. 3.2 and Table 3.1](https://sam.ucsd.edu/ltalley/sio210/DPO/TALLEY_9780750645522_chapter3.pdf): depth against pressure at a North Pacific station |
| **Freezing and maximum-density lines** | Whether a brackish sea convects like a lake or like the ocean | Compare the local salinity with the crossing of the two lines [1, 3] | [Talley et al., Fig. 3.1](https://sam.ucsd.edu/ltalley/sio210/DPO/TALLEY_9780750645522_chapter3.pdf): σ_t contours with the freezing point and the temperature of maximum density from S = 0 to 40 |

---

## 4. Pitfalls

- **Mixing θ and Θ, or S_P and S_A**: the 0.5 % between S_P and S_A is 0.165 g/kg at S_P = 35 [2], about 0.13 kg/m³ of
  density with ρ₀β ≈ 0.77 [4]. In situ t from a CTD or Argo differs from a model's θ or Θ by about 0.1 °C per 1000 dbar
  [2]. A "bias" of this size may be a units problem.
- **"psu" and "salinity" without qualifier**: S_P has no unit [1]; a variable called `so` or "salinity" may be S_P or
  S_A. Check the metadata and the model configuration [5, 8].
- **Wrong equation of state**: an EOS-80 function fed with TEOS-10 output (Θ, S_A), or the reverse, gets variables off
  by about 0.5 % in salinity and up to 1.4 °C in temperature [1, 2]. Match the function to the variables [2, 5].
- **σ_t is not σ_θ**: σ_t uses in situ temperature and is not provided by TEOS-10 [1]. Do not compare it with σ_0.
- **σ_0 at depth** can invert the order of deep water masses [3, 4]: use σ_2, σ_4 or γⁿ below about 500 m [3].
- **1 dbar = 1 m**: a 2 % error at 6000 dbar, i.e. more than 100 m [3]. Interpolate Argo data with `z_from_p`.
- **Averaging and nonlinearity**: the equation of state is curved [3], so the density of averaged T and S is not the
  averaged density; compute σ from instantaneous fields when possible.
- **Linear equations of state**: fine for teaching, but a model with one ends up 2 °C colder [4].
- **Brackish waters**: PSS-78 is defined only above S_P = 2 (an extension exists below) [1], and in the Baltic S_A − S_R
  reaches 0.087 g/kg in the freshest water [2, 6].

---

## 5. Sources

[1] IOC, SCOR, & IAPSO. (2010). The international thermodynamic equation of seawater – 2010: Calculation and use of
thermodynamic properties. Intergovernmental Oceanographic Commission, Manuals and Guides No. 56, UNESCO, 196 pp.
https://www.teos-10.org/pubs/TEOS-10_Manual.pdf

[2] McDougall, T. J., & Barker, P. M. (2011, updated 2020 for version 3.06.12). Getting started with TEOS-10 and the
Gibbs Seawater (GSW) Oceanographic Toolbox. SCOR/IAPSO WG127, 28 pp. ISBN 978-0-646-55621-5.
https://www.teos-10.org/pubs/Getting_Started.pdf

[3] Talley, L. D., Pickard, G. L., Emery, W. J., et al. (2011). Descriptive Physical Oceanography: An
Introduction (6th ed.), Chapter 3: Physical properties of seawater, 29–65. Elsevier.
https://sam.ucsd.edu/ltalley/sio210/DPO/TALLEY_9780750645522_chapter3.pdf

[4] Roquet, F., Madec, G., Brodeau, L., et al. (2015). Defining a simplified yet "realistic" equation of
state for seawater. Journal of Physical Oceanography, 45(10), 2564–2579. https://doi.org/10.1175/JPO-D-15-0080.1

[5] Madec, G., Bell, M., Blaker, A., et al. (2024). NEMO ocean engine, version 5.0 (Section 6.8, Equation of state).
Zenodo. https://doi.org/10.5281/zenodo.14515373

[6] Feistel, R., Weinreben, S., Wolf, H., et al. (2010). Density and Absolute Salinity of the Baltic Sea 2006–2009.
Ocean Science, 6, 3–24.
https://doi.org/10.5194/os-6-3-2010

[7] Miladinova, S., Stips, A., Garcia-Gorriz, E., et al. (2017). Black Sea thermohaline properties:
Long-term trends and variations. Journal of Geophysical Research: Oceans, 122(7), 5624–5644.
https://doi.org/10.1002/2016JC012644

[8] CF Conventions. CF Standard Name Table, version 95.
https://cfconventions.org/Data/cf-standard-names/current/src/cf-standard-name-table.xml (accessed 2026-12-01)
