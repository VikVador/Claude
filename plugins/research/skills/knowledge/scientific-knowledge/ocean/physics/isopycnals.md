# Isopycnals and water masses

**Last checked: 2026-12-01** · 10 sources

## In short

Below the mixed layer, water moves and mixes mostly along surfaces of constant density, the isopycnals. The lateral
diffusivity of mesoscale eddies is 10²–10³ m²/s, while the diapycnal diffusivity in the main thermocline is only about
10⁻⁵ m²/s [1]. Thinking in density coordinates therefore separates two things that a depth view mixes up. The first is
the vertical movement of the isopycnals ("heave"). The second is a real change of the water on them ("spice") [5, 6].
The temperature–salinity (T–S) diagram, with isopycnals drawn on it, is the standard tool to identify water masses and
their mixing [2]. The number to remember is that ratio of 10⁷–10⁸ between mixing along and across isopycnals.

---

## 1. Theory

**The density itself is in other files.** The equation of state, Absolute Salinity and Conservative Temperature are in
[seawater](seawater.md); the pycnocline and N² are in [stratification](stratification.md); convection and ventilation
are in [mixing](mixing.md). This file covers the use of density as a coordinate.

**Water moves along neutral surfaces because crossing them costs energy.** The neutral tangent plane is the plane in
which a parcel can move a small distance without feeling a vertical buoyant restoring force [1]. If eddies stirred water
along a surface tilted by a slope $s$ from that plane, the parcels would sink or rise and mix with their surroundings.
That would add a diapycnal diffusivity $s^2 K$, where $K$ is the lateral diffusivity [1]. The observed dissipation of
turbulence allows only about 10⁻⁵ m²/s of diapycnal diffusivity. With $K \approx 10^3$ m²/s, the mixing direction must
therefore stay within $s < 10^{-4}$ of the neutral plane [1]. Purposely released tracers confirm this small diapycnal
diffusivity [1]. A model that mixes along a surface other than the neutral plane creates the same fictitious diapycnal
mixing, called the "Veronis effect" [1].

**Several density variables exist, and none is perfect.** In situ density mostly measures compression: it goes from
about 1022 kg/m³ at the surface to about 1050 kg/m³ at the bottom, while potential density referred to the surface only
goes from 1022 to 1028 kg/m³ [3]. Potential density is the density a parcel would have if moved to a reference pressure
$p_r$ without exchanging heat or salt [1]. Its anomaly, $\sigma = \rho - 1000$ kg/m³, is written $\sigma_\theta$ (or
$\sigma_0$) for 0 dbar, $\sigma_1$ for 1000 dbar, and so on up to $\sigma_4$ [1, 3]. The older $\sigma_t$ uses the in
situ temperature at zero pressure; it is old-fashioned, now seldom used, and not in the TEOS-10 software [1].

| Variable                    | Reference                       | Best used for                                                |
| --------------------------- | ------------------------------- | ------------------------------------------------------------ |
| $\sigma_\theta = \sigma_0$  | 0 dbar                          | the upper ocean (roughly the top 500 m, see [seawater](seawater.md)), T–S diagrams [3] |
| $\sigma_2$                  | 2000 dbar                       | global model analyses, a compromise between surface and abyss [7] |
| $\sigma_4$                  | 4000 dbar                       | deep and bottom waters [3]                                   |
| $\gamma^n$ (neutral density) | none (Jackett–McDougall software) | following water masses from the surface to the abyss [1, 3] |

**Thermobaricity limits every potential density.** Cold water is more compressible than warm water. Two parcels with the
same $\sigma_0$ but different T and S therefore have different densities at 4000 dbar: the colder one becomes denser
[3]. A $\sigma_0$ section of the Atlantic shows an apparent inversion in the deep water, which disappears with
$\sigma_4$ [3]. To follow a parcel as it changes depth, the reference pressure must change at least every 1000 dbar [3].

**Neutral density is a continuous version of that change of reference.** Neutral density $\gamma^n$ (Jackett and
McDougall, 1997) is the output of their software, as described in [1]. It depends on salinity, temperature, pressure,
latitude and longitude, so it is not a thermodynamic variable [1]. Exactly neutral surfaces do not exist in the ocean,
because of a property called neutral helicity; $\gamma^n$ surfaces minimise the global mismatch with the neutral tangent
planes [1].

**Spiciness is the second coordinate, along the isopycnals.** On an isopycnal, warm and salty water and cold and fresh
water can have the same density. Spiciness (Munk's term, also called spicity) is a variable whose contours cross those
of density at right angles on the T–S diagram; positive values mean warmer and saltier than the mean water at that
pressure [4]. The TEOS-10 toolbox provides it at three reference pressures (0, 1000 and 2000 dbar) [2]. A temperature
anomaly on an isopycnal is "density compensated": it is always matched by a salinity anomaly of the same sign [6].

**The T–S diagram is where water masses are identified.** Under TEOS-10, water masses are drawn on the Absolute
Salinity–Conservative Temperature ($S_A$–$\Theta$) diagram, with potential-density contours at a chosen reference
pressure [2]. The old Practical Salinity–potential temperature diagram cannot carry exact isopycnals under TEOS-10,
because seawater composition varies in space [2]. The ocean is concentrated in a small part of this diagram: 75 % of its
volume is between 0 and 6 °C and between 34 and 35 in salinity, and 50 % lies between σθ = 27.6 and 27.7 kg/m³ [3].

**Mixing draws straight lines, and makes water denser.** $S_A$ and $\Theta$ are both conserved when two parcels mix, so
the mixture lies on the straight line joining them on the $S_A$–$\Theta$ diagram [1]. Potential temperature is not
exactly conserved: treating it as conservative gives errors of typically 0.1 °C, up to 1.4 °C near the Amazon outflow,
and Conservative Temperature reduces them by about two orders of magnitude [1]. Following from the straight mixing
lines, a sample made of three source waters lies inside the triangle they form, and its position gives their fractions.
Vertical mixing changes the T–S curve only where it is curved [1]. Isopycnals are curved on the T–S diagram, so two
parcels of equal density mix into a denser parcel. This is cabbeling, which drives a flow across neutral surfaces [1].

**A change at a fixed depth is heave plus a change on the isopycnal.** For salinity, Durack and Wijffels write [5]:

$$\delta S\big|_p = \delta S\big|_\gamma + \frac{\partial S}{\partial \gamma}\,\delta\gamma\big|_p$$

The first term is the change on the density surface. The second is the heave: the mean vertical gradient of S with
density, times the change of density at fixed pressure, which comes from the vertical shift of the isopycnals [5]. The
same holds for temperature [6]. Heave can be adiabatic (wind-driven changes, eddies) or diabatic (diapycnal mixing, a
change in water-mass formation); spice comes from changes of air–sea fluxes where isopycnals outcrop and from mixing
along them [5, 6]. Bindoff and McDougall (1994) proposed this frame, with three idealised cases: "pure warming", "pure
freshening" and "pure heave" (no change on isopycnals) [5, 6]. Their frame ignores the lateral migration of the
isopycnals [5].

**Heave dominates many changes seen at fixed depth.** From 1950 to 2008, heave dominated the salinity change on pressure
surfaces above 500 dbar in the strongly warming Atlantic, where isopycnals deepened [5]. Trend errors on density levels
were about half those on pressure levels, because eddy heave adds noise at fixed depth [5]. In a climate model, the
excess heat from perturbed air–sea fluxes entered as heave in the subtropical gyres, but mostly as spice in the Southern
Ocean and the tropical Atlantic [6]. Heave is therefore not "no real change": diabatic heave also carries heat [6].

**Outcrops connect the surface to the interior.** An isopycnal outcrops where it reaches the winter mixed layer. The
T and S set there are subducted and carried along it into the thermocline; ventilation itself is explained in
[mixing](mixing.md). From 1950 to 2000, nearly all winter outcrops moved 50–100 km, mostly poleward, driven by about
0.5 °C of surface warming [5]. A fixed isopycnal then subducts water from a different salinity regime, even without
any change in evaporation or rain [5]. Salinity changes on isopycnals were very small where the water had not been
ventilated since the 1960s (near-zero CFC-11), such as the Pacific and Indian Oceans below 1000 dbar [5].

**The depth of an isopycnal is a drift detector for long simulations.** In models with fixed depth levels, advection
across tilted isopycnals produces numerical diapycnal mixing [7]. In the ¼° NEMO configuration GO5.0, the effective
diffusivity reaches 3 × 10⁻⁴ m²/s between σ2 = 36.0 and 36.9 kg/m³. The explicit diffusivity there is 3 × 10⁻⁵–10⁻⁴
m²/s, and the microstructure estimates of Kunze et al. (2006) and Waterhouse et al. (2014), as cited in [7], give
10⁻⁶–10⁻⁵ m²/s in the interior. Over the last ten years of the run, the lighter deep isopycnals deepened by up to 2 ×
10⁻⁷ m/s (about 6.5 m per year) in the Southern Ocean and the North Atlantic north of 30° N, as dense water was replaced
by lighter water [7]. At that rate an isopycnal moves about 325 m in 50 years (computed for this file). The depth of
chosen isopycnals and the volume in each density class, plotted against time, show whether a layer stays where it
should.

---

## 2. Across regions

**Each ocean basin and each stratified sea has its own density range.** Each subtropical gyre works on its own density
range: the central water of the south Indian Ocean sits on denser surfaces than that of the North and South Pacific [5].
Subantarctic Mode Water lies near γn = 26–27 kg/m³ and Antarctic Intermediate Water near 27–27.5 kg/m³ [5]. A comparison
between basins should therefore follow water masses, not fixed density values; see [global
ocean](../regions/global-ocean.md). In the Black Sea, a permanent pycnocline separates the fresh surface layer from the
salty deep water, and the redox structure sits at fixed densities [9, 10]. In the centre of the eastern gyre in 2003,
[oxygen](../biogeochemistry/oxygen.md) fell below 10 µM at σθ = 15.40 (75 m) and sulfide rose above 10 nM at σθ = 16.20
(130 m) [10]. These two isopycnals bound the suboxic zone [10]. The isopycnals dome in the centre of the basin, so
profiles plotted against density lose most of the scatter they show against depth [10]. The tie to density is not
permanent: the boundaries of the suboxic zone moved on the density scale after 1980 [9]. Near the Bosporus, the
inflowing plume injects water and oxygen at several levels, and its effects spread along isopycnals across the basin
[10]. Details are in [Black Sea](../regions/black-sea.md) and [anoxia and
redox](../biogeochemistry/anoxia-and-redox.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **T–S diagram, model against observations** | Whether the model has the right water masses (cores, extremes, mixing lines) | Plot $S_A$–$\Theta$ with σ contours at a suitable reference [2]. A shift along an isopycnal is a spice bias; a core on the wrong isopycnal is a density bias | [Sun et al. 2021, Fig. 6–8](https://os.copernicus.org/articles/17/131/2021/): T–S cores of water groups on the Antarctic shelves in WOA and in CESM2, which is warmer and fresher [8] |
| **Sections in density coordinates** | Which density variable keeps the column stable and follows water masses | Compare σ0, σ4 and γn on the same section; an apparent deep inversion in σ0 is thermobaric, not real [3] | [Talley, SIO 210, typical distributions](https://talleylab.ucsd.edu/ltalley/sio210/Distributions/index.html): links to sections of σ0, σ4 and γn along 25° W in the Atlantic (A16) and 150° W in the Pacific |
| **Depth of selected isopycnals over time** | Model drift: whether a layer keeps its depth and thickness | Plot $z(\sigma)$ or its rate of change by latitude and density, against a climatology. Deepening deep isopycnals mean dense water is being replaced by light water [7] | [Megann 2018, Fig. 4](https://nora.nerc.ac.uk/id/eprint/518409/7/1-s2.0-S1463500317301762-main.pdf): rate of change of the height of isopycnals in GO5.0, zonal means and maps on three σ2 surfaces |
| **Properties on an isopycnal** | Pathways of water masses and ventilation | Map depth, S, Θ, O₂ or CFC on one γn surface; tongues of property show spreading from the outcrop [3] | [Talley, SIO 210 lecture, slides 30–34](https://talleylab.ucsd.edu/ltalley/sio210/PPSW/lecture_ppsw2.pdf): depth, potential temperature, salinity, oxygen, CFCs, ³He and ¹⁴C on an isoneutral surface of the Pacific |
| **Changes on isopycnals against outcrops** | Whether interior changes come from the surface | Zonal means of trends on isopycnals, with values lighter than the winter outcrop blanked; compare with the change at the outcrop [5] | [Durack and Wijffels 2010, Fig. 9](https://geodynamicsprogram.whoi.edu/wp-content/uploads/sites/14/2018/10/Durack_and_Wijffels_fnl_73725.pdf): 50-year salinity trends on isopycnals, with the changes at the outcrops and those due to their migration |
| **Heave–spice decomposition** | Which part of a change at fixed depth is vertical movement and which is a real water-mass change | Compute the change on isopycnals first, then heave as the remainder, to avoid errors near the mixed layer [6] | [Durack and Wijffels 2010, Fig. 7](https://geodynamicsprogram.whoi.edu/wp-content/uploads/sites/14/2018/10/Durack_and_Wijffels_fnl_73725.pdf): salinity trends on pressure, heave part, and change on density surfaces, per basin. Also [Clément et al. 2022, Fig. 3](https://nora.nerc.ac.uk/id/eprint/532528/): temperature anomalies split into heave and spice in HadCM3 |
| **Biogeochemistry against density** | Whether the redox layers of a stratified basin sit at the right densities | Plot O₂ and H₂S against σθ, not depth; map the depth of a key isopycnal [9, 10] | [Murray et al. 2005, Fig. 1](https://tos.org/oceanography/assets/docs/18-2_murray2.pdf): O₂ and H₂S against σθ in the Black Sea. [Konovalov et al. 2005, Fig. 4](https://tos.org/oceanography/assets/docs/18-2_konovalov.pdf): maps of the depth of σt = 16.20 and of the sulfide onset, 1981–1990 |

---

## 4. Pitfalls

- **σ0 in the deep ocean**: thermobaricity makes σ0 look inverted in the deep Atlantic [3]. Use σ2, σ4 or γn, and never
  judge static stability in the abyss with σ0.
- **γn is not a model variable**: it needs latitude, longitude and the Jackett–McDougall software [1]. Its values are
  not those of any σ; never compare a γn value from a paper with a σ0 value from a model.
- **The reference pressure changes the answer**: in GO5.0, the diagnosed transformation where North Atlantic Deep Water
  flows south at 1500–2000 m depth was 30–40 % larger with σ1 than with σ2, though robust to first order [7]. State the
  reference used.
- **Inconsistent equations of state**: a model run with EOS-80 (θ, practical salinity) and observations in TEOS-10
  ($\Theta$, $S_A$) differ in temperature by typically 0.1 °C, and up to 1.4 °C in places [2]. Convert both to the same
  variables before comparing T–S diagrams; see [seawater](seawater.md).
- **Heave is not "no change"**: diabatic heave carries real heat [6]. And the heave–spice frame of Bindoff and McDougall
  ignores lateral outcrop migration [5].
- **Linearised heave fails near the surface**: computing heave from the mean gradient leaves residuals near the mixed
  layer; compute spice first and heave as the remainder [6]. Blank isopycnals lighter than the winter outcrop [5].
- **Noisy depth-level trends**: eddy heave makes trends at fixed pressure noisier, with errors about twice those on
  density levels [5]. A trend at fixed depth may be a few eddies.
- **Straight lines only in conserved variables**: mixing lines are straight on the $S_A$–$\Theta$ diagram, where both
  variables are conserved [1]; with variables that are not conserved (in situ temperature, and slightly θ) they are not.
- **Fixed densities are not fixed forever**: in the Black Sea the suboxic zone moved on the density scale after 1980
  [9], and near the Bosporus the profiles interleave [10]. Check the period and the location before using a density
  threshold.

---

## 5. Sources

[1] IOC, SCOR, & IAPSO. (2010). The international thermodynamic equation of seawater – 2010: Calculation and use of
thermodynamic properties. Intergovernmental Oceanographic Commission, Manuals and Guides No. 56, UNESCO.
https://www.teos-10.org/pubs/TEOS-10_Manual.pdf

[2] McDougall, T. J., & Barker, P. M. (2011, updated 2020). Getting started with TEOS-10 and the Gibbs Seawater (GSW)
Oceanographic Toolbox, version 3.06.12. SCOR/IAPSO WG127. https://www.teos-10.org/pubs/Getting_Started.pdf

[3] Talley, L. D. (2019). SIO 210: Physical properties of seawater II (lecture slides, Scripps Institution of
Oceanography). https://talleylab.ucsd.edu/ltalley/sio210/PPSW/lecture_ppsw2.pdf (accessed 2026-12-01)

[4] Huang, R. X. (2011). Defining the spicity. Journal of Marine Research, 69(4–6), 545–559.
https://www2.whoi.edu/staff/rhuang/wp-content/uploads/sites/248/2021/03/2011_Spicity.pdf

[5] Durack, P. J., & Wijffels, S. E. (2010). Fifty-year trends in global ocean salinities and their relationship to
broad-scale warming. Journal of Climate, 23(16), 4342–4362. https://doi.org/10.1175/2010JCLI3377.1

[6] Clément, L., McDonagh, E. L., Gregory, J. M., et al. (2022). Mechanisms of ocean heat uptake along and across
isopycnals. Journal of Climate, 35(15), 4885–4904. https://doi.org/10.1175/JCLI-D-21-0793.1

[7] Megann, A. (2018). Estimating the numerical diapycnal mixing in an eddy-permitting ocean model. Ocean Modelling,
121, 19–33. https://doi.org/10.1016/j.ocemod.2017.11.001

[8] Sun, Q., Little, C. M., Barthel, A. M., et al. (2021). A clustering-based approach to ocean model–data comparison
around Antarctica. Ocean Science, 17, 131–145. https://doi.org/10.5194/os-17-131-2021

[9] Konovalov, S. K., Murray, J. W., & Luther, G. W., III. (2005). Basic processes of Black Sea biogeochemistry.
Oceanography, 18(2), 24–35. https://doi.org/10.5670/oceanog.2005.39

[10] Murray, J. W., Fuchsman, C., Kirkpatrick, J., et al. (2005). Species and δ15N signatures of nitrogen
transformations in the suboxic zone of the Black Sea. Oceanography, 18(2), 36–47.
https://doi.org/10.5670/oceanog.2005.40
