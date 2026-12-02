# Circulation

**Last checked: 2026-12-01** · 10 sources

## In short

Away from the equator and the boundary layers, ocean currents are geostrophic: the horizontal pressure gradient
balances the Coriolis force to about one part in a thousand, for scales above about 50 km and times above a few days
[2]. The wind drives the large-scale upper ocean through the Ekman layer and Ekman pumping, which set up the gyres and
their narrow western boundary currents [1, 2]. Mesoscale eddies, mostly 50–150 km in radius, form almost everywhere and
hold much of the surface kinetic energy [2, 3]. Their natural scale, the first baroclinic Rossby radius of
deformation, falls from more than 200 km near the equator to about 10 km at high latitudes [1, 4], and decides whether
a model grid resolves eddies [6]. The number to remember: a sea-surface slope of 1 m per 100 km goes with a strong
current of about 1 m/s at mid-latitudes [2].

---

## 1. Theory

**This file covers the horizontal circulation.** N² is in [stratification](stratification.md); upwelling and mixing in
[mixing](mixing.md); coastal currents and tides in [shelves and rivers](shelves-and-rivers.md).

**Two balances set the large-scale flow.** With interior scales L ≈ 1000 km, U ≈ 0.1 m/s and f ≈ 10⁻⁴ s⁻¹, the vertical
momentum equation reduces to the hydrostatic balance, correct to one part in 10⁶, and the horizontal ones to the
geostrophic balance, correct to one part in 10³ [2]. Geostrophy holds above roughly 50 km and a few days [2], when the
Rossby number $Ro = U/fL$ is small [1]:

$$f v = \frac{1}{\rho}\frac{\partial p}{\partial x}, \qquad f u = -\frac{1}{\rho}\frac{\partial p}{\partial y}, \qquad \frac{\partial p}{\partial z} = -\rho g$$

It fails within about 2° of the equator and ignores friction and acceleration, so it cannot say how a current evolves
[2].

**Surface currents follow the sea-surface height.** At the surface, the geostrophic velocity is set by the slope of the
sea surface η above the geoid [2]:

$$u_s = -\frac{g}{f}\frac{\partial \eta}{\partial y}, \qquad v_s = \frac{g}{f}\frac{\partial \eta}{\partial x}$$

SSH is thus a streamfunction scaled by g/f: the flow runs along SSH contours, and the transport between two contours
depends only on their height difference [2]. The dynamic topography spans about ±1 m, and slopes of 1–10 µrad go with
currents of 0.1–1 m/s at mid-latitudes [2].

**Thermal wind links vertical shear to density fronts.** Geostrophy and hydrostatics give, with z positive upward [1]:

$$f\frac{\partial v}{\partial z} = -\frac{g}{\rho_0}\frac{\partial \rho}{\partial x}, \qquad f\frac{\partial u}{\partial z} = \frac{g}{\rho_0}\frac{\partial \rho}{\partial y}$$

Facing downstream in a surface-intensified current of the Northern Hemisphere, the light (warm) water is on the right:
the Gulf Stream flows east with warm water to the south [1]. Across it, [isopycnals](isopycnals.md) change depth by more
than 1 km over 100 km [2]. Flow with shear and sloping isopycnals is baroclinic; flow without shear is barotropic [1].
Density alone gives only velocity relative to a reference level. The classical "level of no motion" near 2000 m fails
where currents reach great depth (western boundary currents, the Antarctic Circumpolar Current) and over shelves [1, 2].

**The wind acts through a thin Ekman layer.** The surface current is 45° to the right of the wind in the Northern
Hemisphere, at 1–2.5 % of the wind speed, in a layer 40–300 m deep [2]. With an eddy viscosity of 0.05 m²/s, the
e-folding depth is 63, 31 and 26 m at 10°, 45° and 80° [1]. Only the depth-integrated transport matters for the
circulation; it is perpendicular to the wind stress τ, to the right in the Northern Hemisphere [1, 2]:

$$U_E = \frac{\tau^{y}}{\rho_0 f}, \qquad V_E = -\frac{\tau^{x}}{\rho_0 f}$$

Where the transport diverges, water rises into the layer. The vertical velocity at its base, positive upward, is [1]:

$$w_E = \hat{k}\cdot\nabla\times\left(\frac{\boldsymbol{\tau}}{\rho_0 f}\right)$$

Stewart writes it with a minus sign because his $w_E(0)$ is taken at the surface, not at the base [2]. In the Northern
Hemisphere a positive wind-stress curl ([air–sea interaction](../../atmosphere/physics/air-sea-interaction.md)) gives
upwelling (Ekman suction), a negative curl downwelling (Ekman pumping). Downwelling prevails between about 40° S and 40°
N, upwelling poleward of 40° [1].

**The Sverdrup balance turns pumping into gyres.** Interior relative vorticity is small, so a water column squashed by
Ekman pumping moves to lower planetary vorticity, towards the equator; a stretched column moves poleward [1]. Integrated
over depth, the meridional mass transport $M_y$ (Ekman plus geostrophic) balances the wind-stress curl, with $\beta =
\partial f/\partial y$ [2]:

$$\beta M_y = \hat{k}\cdot\nabla\times\boldsymbol{\tau}$$

Subtropical gyres are therefore anticyclonic, subpolar gyres cyclonic [1]. The balance assumes a uniform depth of no
motion; it is hard to test, but holds in the equatorial Pacific [2].

**The return flow is squeezed against the western boundary.** Stommel (1948) showed that westward intensification
requires f to vary with latitude [1, 2]. Friction at a western wall injects the positive relative vorticity that lets
the water return poleward; at an eastern wall it would have the wrong sign [1]. In Munk's (1950) model, a lateral
viscosity of 5 × 10³ m²/s gives a boundary current about 225 km wide, whose transport is the Sverdrup transport
integrated across the basin: 36 Sv for the Gulf Stream and 39 Sv for the Kuroshio [2]. Downstream, a strong
recirculation makes the Gulf Stream grow from about 30 Sv in the Florida Straits to about 150 Sv near 40° N, far more
than Sverdrup predicts [2]. At 26° N, RAPID measures a Florida Straits mean of 31.7 Sv (monthly standard deviation 2.2
Sv, 2004–2024) [10]; the overturning is in [AMOC](../../phenomena/amoc.md).

**The Rossby radius is the natural horizontal scale.** It sets the size of geostrophic flows, mesoscale eddies and
boundary-trapped waves [1]. The barotropic radius $R_E = \sqrt{gH}/f$ is thousands of kilometres; the first baroclinic
radius is $R_I = N H_s / f$ with $H_s \approx 1000$ m [1]. In practice the first baroclinic gravity-wave speed c is
computed from the climatological stratification and depth, and the radius is c/|f| outside ±5° [4]; $L_{def} =
c/\sqrt{f^2 + 2\beta c}$ stays finite at the equator [8]. The radius falls from about 240 km near the equator to less
than 10 km poleward of about 60°. Its contours are mostly zonal, reach higher latitudes in the west of basins where
stratification is stronger, and dip over ridges [4].

**Mesoscale eddies form almost everywhere.** Baroclinic instability draws on the potential energy of tilted isopycnals,
barotropic instability on horizontal shear [1, 7]. Sixteen years of altimetry contain 35,891 eddies living at least 16
weeks: mean lifetime 32 weeks, propagation 550 km, amplitude 8 cm, radius 90 km, and more than 90 % with radii of 50–150
km [3]. Their radius shrinks only 2.5-fold from the equator (about 200 km) to 60° (about 75 km), while the Rossby radius
shrinks 25-fold, consistent with an upscale energy transfer [3]. Outside 20° S–20° N almost all are nonlinear: their
rotation speed U exceeds their drift speed c, so they trap and carry water; 48 % have U/c > 5 [3]. They drift nearly due
west at about the long baroclinic Rossby-wave speed, cyclones slightly poleward and anticyclones equatorward [3]. In the
Northern Hemisphere, anticyclonic eddies have warm cores and high SSH at their centre; cyclonic eddies are the reverse
[2].

**Eddy kinetic energy measures the eddy field.** $\mathrm{EKE} = \tfrac{1}{2}(u'^2 + v'^2)$, where the prime is the
deviation from a mean that must be stated: a reference period or a running mean, with or without the seasonal cycle
[5, 7]. EKE is high along western boundary currents and other major currents, and in a tropical band [7]. In the
western North Atlantic, drifters show an EKE 8–37 times the kinetic energy of the mean flow [2]. Eddies living 16
weeks or more explain over 40 % of the EKE in eddy-rich regions (up to 70 %) and about 30 % in quiet ones [3]. The
2014 altimetry reprocessing added about 400 cm²/s², or 20 %, in energetic regions [5].

**The submesoscale lies below the eddies.** It spans 100 m to 10 km and hours to days [6], and arises mostly from
baroclinic instability of fronts in the mixed layer, which it restratifies [1, 6]. Resolving it needs grids of about 1
km, where it feeds energy back to larger scales [6]. Gridded altimetry does not see it (§ 3).

**The thermohaline circulation is the slow, buoyancy-driven part.** Surface heat and freshwater fluxes make water sink
in convection cells at most a few kilometres wide; this circulation is weak, slow and mostly geostrophic, and is closed
by mixing powered by wind and tides [1]. Thermal wind should not be confused with it [1].

---

## 2. Across regions

**Open basins have gyres, western boundary currents and eddy hotspots.** In subtropical gyres the interior flow is slow
and equatorward, and the Gulf Stream and Kuroshio carry the return flow [1, 2]. Long-lived eddies explain over 70 % of
the EKE just east of where the Gulf Stream and Kuroshio separate, west of South Africa and in parts of the Antarctic
Circumpolar Current [3]. Gyre interiors are quiet: the mesoscale error variance of gridded altimetry is about 1.4 cm²
there, against 32.5 cm² in very active regions [5]. Coarse models often put the Kuroshio separation at least 300–400 km
too far north [6]. In an eddy-present model, North Atlantic EKE follows too zonal a path, and simulated EKE is 51 %
(Antarctic Circumpolar Current) to 82 % (Kuroshio) of the observed one [7].

**Enclosed basins have a rim current instead.** The Black Sea has a basin-wide cyclonic circulation, driven mainly by
the wind and reinforced by river water entering along the coast [9]. The Rim Current runs at about 0.5 m/s in
simulations, above 1 m/s in places, in agreement with observations, with a sea-level difference of about 0.2 m between
coast and open sea [9]. The slope is 80–160 km wide in the north-west and west, where the current follows it; in the
south and east it is abrupt, as narrow as the Rossby radius of only 20–30 km, and the current is displaced seaward [9].
To permit eddies, the radius should be about twice the grid spacing (§ 3): a 20–30 km radius needs a grid of about
10 km or finer (computed for this file from [8, 9]). Eddies, seasons and deep currents are in
[Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Mean SSH and geostrophic velocity vs altimetry** | Position and strength of gyres, boundary currents and fronts | Compare model mean SSH with the absolute dynamic topography (anomaly plus mean dynamic topography). Use the same stencil for velocities on both; within ±5° products switch to a β-plane method [5] | [Stewart, Fig. 10.5](https://www.colorado.edu/oclab/sites/default/files/attached-files/stewart_textbook.pdf#page=171): mean sea-surface topography from Topex/Poseidon, 1992–1999; surface geostrophic currents run along its contours |
| **EKE map** | Where eddies are and how energetic | ½(u′² + v′²) from geostrophic anomalies, same mean removed and same period in model and data [7]. Report model/observed ratios in eddy-rich regions | [Beech et al. 2022, Fig. 2](https://www.nature.com/articles/s41558-022-01478-3/figures/2): simulated and observed mean EKE, 1993–2020 |
| **SSH wavenumber spectrum** | Effective resolution of model and data | Gridded altimetry misses about 60 % of the along-track energy at 65–200 km [5]. More model energy there is not necessarily wrong: filter first | [Pujol et al. 2016, Fig. 8](https://os.copernicus.org/articles/12/1067/2016/os-12-1067-2016.pdf): spectra of two gridded altimetry versions over the Gulf Stream |
| **Altimetry vs drifter currents** | Quality of satellite geostrophic currents | Gridded altimetry underestimates currents above 0.2 m/s [5]; drifters also carry Ekman and inertial currents [1] | [Pujol et al. 2016, Fig. 12](https://os.copernicus.org/articles/12/1067/2016/os-12-1067-2016.pdf): change, between two altimetry versions, in the variance of altimetry-minus-drifter currents |
| **Transport through a section** | Strength of a current and of the gyre return flow | Integrate the normal velocity; split it into boundary current, Ekman and interior parts; compare mean and standard deviation over the same period [10] | [RAPID 26° N data, Fig. 1](https://rapid.ac.uk/data): monthly Florida Straits, Ekman, mid-ocean and overturning transports, 2004–2024 |
| **Current profiles vs ADCP or current meters** | Vertical shear and absolute velocity | Geostrophic profiles need a reference velocity; a curved jet's core can be 10–25 cm/s faster than geostrophy; altimetric currents are accurate to about 3–5 cm/s [2] | [Stewart, Fig. 10.10](https://www.colorado.edu/oclab/sites/default/files/attached-files/stewart_textbook.pdf#page=183): a geostrophic profile relative to 2000 dbar, and the same adjusted to current meters |
| **Eddy detection and tracking** | Number, radius, amplitude, lifetime, polarity and drift of eddies | Closed SSH contours are less noisy than the Okubo–Weiss parameter, built from second derivatives. Smooth model SSH to the data resolution first [3] | [Chelton et al. 2011, Figs. 12 and 18](https://doi.org/10.1016/j.pocean.2011.01.002): eddy radius against latitude with the Rossby radius, and westward eddy tracks |
| **Rossby radius vs grid spacing** | Whether and where a model resolves eddies | Map the ratio of the first baroclinic radius to the grid spacing; rule of thumb from slides: eddies are permitted above about 2 [8] | [Rossby radius atlas](https://ceoas.oregonstate.edu/rossby_radius): global map of the radius; [Hallberg slides](https://usclivar.org/sites/default/files/meetings/2014/ocb-presentations/Hallberg.pdf): map of the grid needed to resolve it |

---

## 4. Pitfalls

- **The equator**: geostrophy fails within about 2° [2]; altimetry products use a β-plane method within ±5° [5].
- **Ekman currents are not in SSH**: a model's total surface velocity includes Ekman and inertial currents, altimetry
  only the geostrophic part [1, 2]. Compare geostrophic with geostrophic.
- **Anomaly or absolute**: gridded anomalies are relative to a 20-year mean (1993–2012 in DT2014). The mean dynamic
  topography must refer to the same period, and the reference period changes EKE trends [5].
- **Smoothed observations**: gridded altimetry resolves about 1.7° (under 200 km at mid-latitudes) and attenuates eddies
  with e-folding radii below about 40 km [3, 5]. Missing small eddies may be in the data, not the model.
- **The grey zone**: at about 1/4°, the Rossby radius is resolved at low latitudes only, and even 10 km models miss the
  eddies poleward of about 50°. EKE in boundary currents depends strongly on resolution [6].
- **Coarse grids**: at 50–100 km, western boundary currents are too weak and too wide [6]; the CMIP6 mean resolution of
  about 60 km does not resolve eddies in most of the ocean [7].
- **Ocean-only runs**: without the effect of surface currents on wind stress, they can overestimate eddies [6].
- **Internal tides**: the residual M2 internal tide shares mesoscale wavelengths and degrades altimetry locally [5].

---

## 5. Sources

[1] Talley, L. D., Pickard, G. L., Emery, W. J., et al. (2011). Chapter S7: Dynamical processes for descriptive
ocean circulation (online supplement). In Descriptive Physical Oceanography (6th ed.). Academic Press.
https://talleylab.ucsd.edu/ltalley/DPO/supplementary/ch_s7.pdf (accessed 2026-12-01)

[2] Stewart, R. H. (2008). Introduction to Physical Oceanography (open textbook), chapters 9–11. Texas A&M
University. https://www.colorado.edu/oclab/sites/default/files/attached-files/stewart_textbook.pdf
(accessed 2026-12-01)

[3] Chelton, D. B., Schlax, M. G., & Samelson, R. M. (2011). Global observations of nonlinear mesoscale eddies.
Progress in Oceanography, 91(2), 167–216. https://doi.org/10.1016/j.pocean.2011.01.002

[4] Chelton, D. B., deSzoeke, R. A., & Schlax, M. G. Global atlas of the first-baroclinic Rossby radius of deformation
and gravity-wave phase speed (method of Chelton et al., 1998, J. Phys. Oceanogr., 28, 433–460). Oregon State
University. https://ceoas.oregonstate.edu/rossby_radius (accessed 2026-12-01)

[5] Pujol, M.-I., Faugère, Y., Taburet, G., et al. (2016). DUACS DT2014: the new multi-mission altimeter data set
reprocessed over 20 years. Ocean Science, 12, 1067–1090. https://doi.org/10.5194/os-12-1067-2016

[6] Hewitt, H. T., Roberts, M., Mathiot, P., et al. (2020). Resolving and parameterising the ocean mesoscale in Earth
system models. Current Climate Change Reports, 6, 137–152. https://doi.org/10.1007/s40641-020-00164-w

[7] Beech, N., Rackow, T., Semmler, T., et al. (2022). Long-term evolution of ocean eddy activity in a warming world.
Nature Climate Change, 12, 910–917. https://doi.org/10.1038/s41558-022-01478-3

[8] Hallberg, R. (2014). Parameterizing mesoscale eddy effects in large-scale ocean models (slides summarising
Hallberg, 2013, Ocean Modelling, 72, 92–103). https://usclivar.org/sites/default/files/meetings/2014/ocb-presentations/Hallberg.pdf
(accessed 2026-12-01)

[9] Stanev, E. V. (2005). Understanding Black Sea dynamics: Overview of recent numerical modeling. Oceanography,
18(2), 56–75. https://doi.org/10.5670/oceanog.2005.42

[10] RAPID-AMOC. Data: integrated transports and overturning streamfunction at 26° N (v2024-2).
https://rapid.ac.uk/data (accessed 2026-12-01)
