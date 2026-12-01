# Mixing

**Last checked: 2026-12-01** · 13 sources

## In short

Vertical mixing is the turbulent exchange of heat, salt and tracers across density surfaces (diapycnal mixing), and
ventilation is the transfer of surface water into the ocean interior. Together they set how deep the thermocline sits,
how fast the deep ocean returns to the surface, and how oxygen, heat and carbon reach depth [1, 2, 12]. Mixing is driven
by wind, surface cooling and breaking internal waves fed by tides and winds; it is very patchy and varies by orders of
magnitude between places [1]. The number to remember is the diapycnal diffusivity: about 10⁻⁵ m²/s in the open-ocean
thermocline, but 10⁻³ m²/s or more over rough topography [2].

---

## 1. Theory

**Some concepts live in other files.** The mixed layer, N² and the mixed-layer depth (MLD) are in
[stratification](stratification.md), Ekman transport and pumping in [circulation](circulation.md), tidal fronts on
shelves in [shelves and rivers](shelves-and-rivers.md) and water masses in [isopycnals](isopycnals.md).

**Mixing across density surfaces is weak, mixing along them is strong.** Lifting dense water costs energy against
buoyancy, so horizontal eddy diffusivities are 10⁴ to 10⁸ times larger than vertical ones [2]. Isopycnals slope by about
10⁻³ rad, so mixing horizontally along z-levels creates false diapycnal mixing [2]. The weak diapycnal part still shapes
the vertical structure and sets how fast deep water comes back up [2].

**Turbulence is measured as a dissipation rate, then turned into a diffusivity.** Microstructure probes resolve
centimetre scales [2] and give the dissipation rate ε of turbulent kinetic energy [1]. The Osborn relation converts it
into a diapycnal diffusivity with a mixing efficiency Γ, usually 0.2 [1, 3]:

$$\kappa = \frac{\Gamma\,\varepsilon}{N^2}$$

Γ is debated and may be lower in weak stratification [1]. Away from the surface, ice and seafloor, diapycnal mixing
comes mostly from breaking internal gravity waves [1].

**The diffusivity is small in the interior and large near rough topography.** Munk (1966) balanced upwelling against
downward diffusion in a steady thermocline, $w\,\partial_z T = \kappa\,\partial_z^2 T$, so $T \approx T_0\,e^{z/H}$ with
a scale depth $H = \kappa / w$; he found w = 1.2 cm/day and κ = 1.3 × 10⁻⁴ m²/s [2]. Direct measurements in the open
ocean give about 1 × 10⁻⁵ m²/s, some 13 times less; the missing mixing happens near boundaries, and water moves along
isopycnals until it meets one [2]. Global averages roughly match what the overturning requires, but κ varies by orders
of magnitude [1].

| Where                                          | κ [m²/s]                    | Method                              |
| ---------------------------------------------- | --------------------------- | ----------------------------------- |
| Open-ocean thermocline                         | ≈ 1 × 10⁻⁵                  | microstructure, tracers [2]         |
| Tracer release at 310 m, subtropical Atlantic  | (1.2 ± 0.2) × 10⁻⁵          | SF₆ spreading over 5 months [2]     |
| Global average above / below 1000 m            | O(10⁻⁵) / O(10⁻⁴)           | microstructure compilation [1]      |
| Near the bottom over ridges, seamounts, Scotia Sea | 10⁻³ to 10⁻¹            | microstructure, tracers [2]         |

**Winds and tides supply the energy.** Tides dissipate about 3.5 TW, traditionally placed in the bottom boundary layer
of shallow seas; maintaining the abyssal stratification needs of order 2 TW (very uncertain), so part of the tidal
energy must be lost in the deep ocean: 0.9 TW over ridges and seamounts in Egbert's preliminary altimetry estimate,
quoted in [3]. Recent estimates of the power feeding internal waves are about 1 TW for internal tides, 0.2–0.7 TW for
lee waves of currents over topography and 0.3–1 TW for near-inertial waves forced by the wind [1]. Climate-model schemes
assume that a fraction q ≈ 1/3 of the internal tide dissipates locally, decaying over 500 m above the seafloor; 20–80 %
radiates as low modes that can cross thousands of kilometres, and where it breaks changes the modelled circulation [1].

**Wind and waves mix the surface layer.** Wind stirring reaches several tens of metres, at most about 100 m, through
breaking surface and internal waves, inertial oscillations and Langmuir cells; it only averages the heat and salt of the
layer it mixes [7]. Under a constant wind stress, a linearly stratified fluid deepens its mixed layer as [5]

$$h(t) = 1.05\,u_*\,\sqrt{t / N_0}$$

with $u_*$ the friction velocity and $N_0$ the initial buoyancy frequency. Storms also start inertial oscillations,
partly dissipated in the mixed layer and partly radiated down as near-inertial waves [1].

**Convection mixes far deeper than wind.** Cooling or evaporation makes surface water denser than the water below and
the column overturns, to a depth set by the buoyancy loss and the stratification beneath: usually tens to several
hundred metres in late winter, more than 1500 m in only a few places [7, 9]. Open-ocean deep convection has three phases
[6, 7]. In **preconditioning** (≈ 100 km), a cyclonic gyre domes the isopycnals and brings weakly stratified water near
the surface. In **deep convection**, plumes about 1 km wide with vertical velocities up to 10 cm/s mix a patch tens to
hundreds of kilometres across; they overturn rather than carry water down [6, 7]. In **lateral exchange**, baroclinic
eddies spread the mixed water at its neutral level and restratify the site within weeks [6].

**Ventilation carries surface water into the interior,** with its heat, CO₂ and oxygen [12]. Convected water joins the
interior when the site restratifies [7]. In **subduction**, a late-winter mixed layer is capped by spring heating and
carried by the gyre to where winter cooling is milder, so it never reopens to the air [7]. It flows along isopycnals
that outcrop in the subtropical gyre (up to σθ ≈ 26.2 kg/m³ in the North Pacific) and forms the Central Waters and
the salinity maximum of Subtropical Underwater [7]. The thermocline is set by subduction and diapycnal mixing, both
likely at work; subpolar gyres upwell instead [7]. Consequences are in [oxygen](../biogeochemistry/oxygen.md) and
[nutrients](../biogeochemistry/nutrients.md).

**Upwelling lifts cold, nutrient-rich water to the surface.** Along eastern boundaries, equatorward winds push the
surface layer offshore (Ekman transport, see [circulation](circulation.md)) and water rises from below; the main regions
are off Peru, California, Somalia, Morocco and Namibia [8, 13]. The drop of the wind near the coast adds a wind-stress
curl that also upwells, and the two cannot be separated in space [8]. Off the US West Coast (31–47° N, reanalysis
1988–2017), a cross-shore geostrophic flow opposes the Ekman transport and lowers weekly upwelling by about 15 % on
average, depending on latitude [8]. At the equator, the near-surface heat balance is between solar heating and upwelling
of cold water, and vertical mixing sets most of its variations [4].

**Double diffusion mixes even without turbulence.** Heat diffuses 70 times faster than salt [11]. Where warm, salty
water lies over cooler, fresher water (most subtropical Central Waters), salt fingers carry salt down; where cold, fresh
water lies over warm, salty water (subpolar seas, the Arctic), diffusive convection carries heat up and can form
staircases [11]. North-east of Barbados (C-SALT), steps about 20 m thick with 1 °C jumps covered 10⁶ km², with a salt
diffusivity of about 10⁻⁴ m²/s [11].

**Models parameterise mixing with an eddy diffusivity.** Through the 1990s global models often used constant
diffusivities, then separated the surface boundary layer from the interior; tidal mixing adds
$q\,\Gamma\,C(x,y)\,F(z)/(\rho N^2)$ to a background κ, with C the conversion into internal waves [1].

- **KPP** (Large et al. 1994): in a boundary layer of depth h, the flux is $-K(\partial_z x - \gamma_x)$, with a
  prescribed K profile and a non-local term $\gamma_x$ under convection. h is the shallowest depth where a bulk
  Richardson number exceeds 0.3, and can differ a lot from the MLD. Below h, shear instability (gradient Richardson
  number < 0.7), internal waves (10⁻⁵ m²/s for scalars, 10⁻⁴ m²/s for momentum) and double diffusion add up; the
  double-diffusive term was switched off in [4].
- **TKE and GLS** (NEMO): a prognostic equation for the turbulent kinetic energy k gives $K = c\,\sqrt{k}\,l$. The TKE
  scheme, standard in NEMO 3-D runs, diagnoses l from $\sqrt{k}$ and N, bounded by the distance to the surface and
  bottom; GLS schemes (k–ε, k–ω, k–kl) solve a second equation for it [5]. Background values of 1.2 × 10⁻⁵ m²/s
  (diffusivity) and 1.2 × 10⁻⁴ m²/s (viscosity) keep a minimum of mixing. The TKE scheme injects part of the surface
  energy from breaking waves over a depth Hp, in most cases from 0.5 m at the equator to 30 m at mid-latitudes [5].

**Mixing errors move the thermocline.** In a 1-D NEMO run at Station Papa, too much TKE penetration (Hp = 30 m) smoothed
the thermocline, made the top 40 m up to 2 °C too cold and the 40–120 m layer 2 °C too warm, and eroded the halocline;
with none, the column was too stratified (up to 1 °C too warm above 20 m, 2 °C too cold at 20–80 m) [5]. In climate
models, more dissipation in the upper ocean gives a broader thermocline and stronger subtropical cells, and changing
only the vertical profile of tidal mixing changes the overturning by about 10 % [1].

---

## 2. Across regions

**Deep convection happens in a few preconditioned sites; elsewhere ventilation stays shallow.** The Labrador Sea is one
of the most extreme sites: its winter heat loss exceeds 300 W/m² on average and 1000 W/m² near the ice edge, convection
reached 2200 m in 1992, and it holds a lens of Labrador Sea Water 500 × 700 km wide and 2 km thick [6]. Argo
([observations](../evaluation/observations.md)) finds its deepest mixed layers, to 1800 m, in the south-west of the
basin [9]. Winter mixed layers also exceed 1500 m in the Nordic Seas and the Gulf of Lion (Mediterranean) [9]; by 1998,
convection in the Greenland Sea had been weak since the early 1980s [6]. In the Black Sea, a fresh surface layer over
salty Mediterranean water (a permanent halocline) limits ventilation to about the upper 100 m; dense winter water does
not sink to the bottom as it does in the Mediterranean, but forms a cold intermediate layer on top of the halocline
[10]. Warmer winters reduce its formation, and the basin's oxygen inventory reached its lowest recorded values [10]; see
[Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Winter MLD deepening against Argo** | Whether a model convects at the right place, depth and month | Compare monthly MLD with the same criterion; deep convection sites have the largest uncertainty (see [stratification](stratification.md)) [9] | [Holte et al. 2017, Fig. 3c](https://repository.library.noaa.gov/view/noaa/59691/noaa_59691_DS1.pdf): monthly temperature in the Labrador Sea interior with the algorithm and threshold MLDs; data at [mixedlayer.ucsd.edu](https://mixedlayer.ucsd.edu) |
| **Dissipation and diffusivity from microstructure** | Where mixing is strong, and whether a model's κ is realistic | Convert ε to κ with Γ = 0.2; compare on a log scale and in the same depth range; expect bottom enhancement over rough topography [1] | [MacKinnon et al. 2017, Fig. 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC6157636/): maps of depth-averaged κ (upper 1000 m from Argo strain, full depth) and of all mixing measurements |
| **Temperature–depth (Hovmöller) at a station** | Mixed-layer deepening and cooling by storms or by autumn mixing | Overlay the MLD; a cold surface and warm subsurface bias in a model means too much mixing, the reverse too little [5] | [Reffray et al. 2015, Fig. 7](https://gmd.copernicus.org/articles/8/69/2015/): a year of temperature at Papa and the bias of each NEMO closure |
| **Sequence of profiles through a convection event** | How deep and when convection mixes the column | Look for profiles becoming vertical from the surface down, then restratifying [6] | [Lab Sea Group 1998, Fig. 19](https://ueaeprints.uea.ac.uk/26902/1/labsea_overview_reprint1998.pdf): profiling-float profiles every 10 days, convection reaching 1200 m by late March 1997 |
| **Upwelling indices** | Strength and timing of coastal upwelling | An Ekman-only index (e.g. the Bakun index) overestimates upwelling; cold coastal SST is its surface signature [8, 13] | [Jacox et al. 2018, Fig. 5 and 8](https://par.nsf.gov/servlets/purl/10092093): Ekman and Ekman + geostrophic transport against modelled vertical transport; CUTI against several Bakun indices, 31–47° N |
| **Tracer ventilation ages (CFC-12, SF₆)** | How long ago interior water left the surface | Compare ages on a density surface; CFC-based ages can be biased low, and a second tracer helps [12] | [Guo et al. 2025, Fig. 1 and 2](https://os.copernicus.org/articles/21/1167/2025/): simulated and observed CFC-12, and the modelled ideal age, on the σ₀ = 25.5 kg/m³ layer |

---

## 4. Pitfalls

- **Diffusivity is not energy**: a fixed κ under a changing N² implies a dissipation no energy source supports; prefer
  schemes written in ε [1]. And Γ = 0.2 is a convention [1].
- **Numerical mixing hides in the advection**: advection errors can add more mixing than the observed diapycnal mixing
  [1]; check it before tuning the vertical scheme.
- **Tuning does not travel**: the TKE depth Hp that works at Papa (10 m) is not optimal everywhere [5].
- **Resolution and time step matter**: k–ω and k–kl change with the time step, and a coarse grid can look better only
  through numerical dilution [5].
- **Forcing errors look like mixing errors**: equatorial runs with and without KPP were closer to each other than to
  observations [4]. Check the surface fluxes first.
- **Tracer ages depend on assumptions**: in an Earth system model of the tropical thermocline (1981–2015), the
  inverse-Gaussian CFC-12 age underestimates the true age (46 years) by up to 50 %, and a single-tracer trend can have
  the wrong sign [12].

---

## 5. Sources

[1] MacKinnon, J. A., Alford, M. H., Ansong, J. K., et al. (2017). Climate Process Team on internal wave–driven
ocean mixing. Bulletin of the American Meteorological Society, 98(11), 2429–2454. https://doi.org/10.1175/BAMS-D-16-0030.1

[2] Stewart, R. H. Introduction to Physical Oceanography, section 8.4: Mixing in the Ocean. LibreTexts.
https://geo.libretexts.org/Bookshelves/Oceanography/Introduction_to_Physical_Oceanography_(Stewart)/08%3A_Equations_of_Motion_with_Viscosity/8.4%3A_Mixing_in_the_Ocean
(accessed 2026-12-01)

[3] Munk, W., & Wunsch, C. (1997). The Moon, of course… Oceanography, 10(3), 132–134.
https://doi.org/10.5670/oceanog.1997.06

[4] Large, W. G., & Gent, P. R. (1999). Validation of vertical mixing in an equatorial ocean model using large eddy
simulations and observations. Journal of Physical Oceanography, 29(3), 449–464.
https://doi.org/10.1175/1520-0485(1999)029<0449:VOVMIA>2.0.CO;2

[5] Reffray, G., Bourdalle-Badie, R., & Calone, C. (2015). Modelling turbulent vertical mixing sensitivity using a
1-D version of NEMO. Geoscientific Model Development, 8, 69–86. https://doi.org/10.5194/gmd-8-69-2015

[6] The Lab Sea Group (Marshall, J., et al.) (1998). The Labrador Sea Deep Convection Experiment. Bulletin of the
American Meteorological Society, 79(10), 2033–2058. https://doi.org/10.1175/1520-0477(1998)079<2033:TLSDCE>2.0.CO;2

[7] Talley, L. D. (2003). SIO 210 Introduction to Physical Oceanography, lectures 18–20: Upper ocean water masses,
formation and mechanisms. https://talleylab.ucsd.edu/ltalley/sio210/Upper_ocean_water_masses/index.html
(accessed 2026-12-01)

[8] Jacox, M. G., Edwards, C. A., Hazen, E. L., et al. (2018). Coastal upwelling revisited: Ekman, Bakun, and
improved upwelling indices for the U.S. West Coast. Journal of Geophysical Research: Oceans, 123, 7332–7350.
https://doi.org/10.1029/2018JC014187

[9] Holte, J., Talley, L. D., Gilson, J., et al. (2017). An Argo mixed layer climatology and database. Geophysical
Research Letters, 44, 5618–5626. https://doi.org/10.1002/2017GL073426

[10] Capet, A., Stanev, E. V., Beckers, J.-M., et al. (2016). Decline of the Black Sea oxygen inventory.
Biogeosciences, 13, 1287–1297. https://doi.org/10.5194/bg-13-1287-2016

[11] Ruddick, B. (1997). Differential fluxes of heat and salt: Implications for circulation and ecosystem modeling.
Oceanography, 10(3), 122–127. https://doi.org/10.5670/oceanog.1997.04

[12] Guo, H., Koeve, W., Oschlies, A., et al. (2025). Dual-tracer constraints on the inverse Gaussian transit time
distribution improve the estimation of water mass ages and their temporal trends in the tropical thermocline.
Ocean Science, 21, 1167–1182. https://doi.org/10.5194/os-21-1167-2025

[13] Stewart, R. H. Introduction to Physical Oceanography, section 9.4: Application of Ekman Theory. LibreTexts.
https://geo.libretexts.org/Bookshelves/Oceanography/Introduction_to_Physical_Oceanography_(Stewart)/09%3A_Response_of_the_Upper_Ocean_to_Winds/9.4%3A_Application_of_Ekman_Theory
(accessed 2026-12-01)
