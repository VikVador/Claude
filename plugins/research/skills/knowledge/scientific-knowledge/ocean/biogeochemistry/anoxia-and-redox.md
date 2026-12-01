# Anoxia and redox

**Last checked: 2026-12-01** · 12 sources

## In short

When oxygen runs out, microbes keep respiring organic matter with other electron acceptors, used in a fixed order:
nitrate, manganese oxides, iron oxides, sulfate, then methanogenesis [1]. Each step leaves a chemical signature: nitrite
and nitrogen gas, dissolved Mn²⁺ and Fe²⁺, then hydrogen sulfide (H₂S) [1], which is toxic [5]. Low-oxygen waters matter
for two reasons: about half of ocean denitrification, the main sink of fixed nitrogen, happens in oxygen minimum zones
of the water column (Brandes and Devol, 2002, as cited in [2]; other estimates give 20–40 %, § 2), and sulfidic basins
hold large reservoirs of H₂S under a thin oxygenated layer [5]. The number to remember: in the Black Sea, sulfide
appears about 0.5–0.8 σθ units (≈ 50 m) below the depth where oxygen falls under 10 µM. Oxygen and sulfide do not meet,
and a suboxic layer lies between them [2].

---

## 1. Theory

**Other files cover the neighbouring concepts.** [Oxygen](oxygen.md) explains solubility, saturation, AOU and units;
[hypoxia](hypoxia.md) low but non-zero oxygen (2 mg/L, dead zones, deoxygenation); [nutrients](nutrients.md) nitrate
as a nutrient; [isopycnals](../physics/isopycnals.md) density coordinates. This file covers oxygen below a few µM.

**Electron acceptors are used in order of decreasing energy yield.** Organic carbon can be oxidised with oxygen or with
a series of oxidised species of lower reduction potential, each yielding less energy than the previous one. Microbes
generally do not start using the next acceptor until the preferred one has been significantly depleted, so the water or
the pore water is layered into chemical zones [1]. In sediments this zonation spans millimetres to centimetres; in the
Black Sea it is spread over metres of the water column [2].

| Zone (acceptor used)            | Product, i.e. the chemical signature            | Remark                                                |
| ------------------------------- | ----------------------------------------------- | ----------------------------------------------------- |
| Oxic (O₂)                       | nitrate (by nitrification) [2]                  | Black Sea: most organic matter is respired here [3]   |
| Nitrogenous (NO₃⁻, NO₂⁻)        | nitrite peak, N₂ (or NH₄⁺)                      | denitrification and anammox, see below [1, 2]         |
| Manganous (MnO₂)                | dissolved Mn²⁺                                  | a layer of MnO₂ forms where Mn²⁺ meets O₂ or NO₃⁻ [1] |
| Ferruginous (Fe(III) oxides)    | dissolved Fe²⁺                                  | Fe²⁺ accumulates only under fully anoxic conditions [1] |
| Sulfidic (SO₄²⁻)                | H₂S, loss of sulfate                            | H₂S can be reoxidised before it is detected [1]       |
| Methanic (methanogenesis)       | methane                                         | below the sulfidic zone [1]                           |

Sulfate reduction of Redfield organic matter produces sulfide and ammonium in a fixed ratio of 53/16 [3]:

$$(\mathrm{CH_2O})_{106}(\mathrm{NH_3})_{16}(\mathrm{H_3PO_4}) + 53\,\mathrm{SO_4^{2-}} \rightarrow 106\,\mathrm{HCO_3^-} + 53\,\mathrm{H_2S} + 16\,\mathrm{NH_3} + \mathrm{H_3PO_4}$$

**Suboxic, anoxic and euxinic are defined by chemistry, not by one oxygen value.** "Suboxic" was introduced for
sediments where nitrate, manganese and iron are reduced before sulfate reduction starts [1]. In the water column it
names the layer where both oxygen and sulfide are low. There is no formal threshold [2]. Authors use O₂ < 10 µM with
small vertical gradients above the sulfide onset in the Black Sea [3], detection limits of 3 µM O₂ and 30 nM sulfide
(Konovalov et al., 2003, as cited in [4]), or O₂ and H₂S both < 1–2 µM in the Cariaco Basin [6]. The term is also used
for 1–10 µM of oxygen, a range where aerobic respiration still runs, so Canfield and Thamdrup (2009) proposed to name
each zone by its chemical signature instead (as cited in [1]). "Euxinic" (sulfidic) waters hold no oxygen and measurable
H₂S; Baltic maps define them as O₂ = 0 mL/L with H₂S detected [7].

| Term                           | Usual criterion                                   | Source |
| ------------------------------ | ------------------------------------------------- | ------ |
| Hypoxic                        | < 2 mg/L (62.5 µmol/L), or < 2 mL/L in the Baltic | [hypoxia](hypoxia.md), [7] |
| Suboxic (Black Sea)            | O₂ < 10 µM (historical data: < 20 µM), no sulfide | [3, 5] |
| Euxinic / sulfidic             | O₂ = 0 and H₂S detected                           | [7]    |
| Sulfide onset                  | H₂S > 10 nM (Black Sea), > 1 µM (Cariaco), 5 µM isoline (Black Sea model) | [2, 4, 6] |

**Denitrification and anammox turn fixed nitrogen into N₂.** In heterotrophic denitrification, bacteria use nitrate to
oxidise organic matter once oxygen has fallen to limiting values of 2–10 µM [2]:

$$5\,\mathrm{CH_2O} + 4\,\mathrm{NO_3^-} \rightarrow 2\,\mathrm{N_2} + 5\,\mathrm{HCO_3^-} + \mathrm{H^+} + 2\,\mathrm{H_2O}$$

In anaerobic ammonium oxidation (anammox), bacteria combine nitrite and ammonium: $\mathrm{NO_2^-} + \mathrm{NH_4^+}
\rightarrow \mathrm{N_2} + 2\,\mathrm{H_2O}$. Anammox therefore needs nitrite from nitrate reduction or from
nitrification [2]. About half of ocean denitrification happens in sediments, the rest in oxygen minimum zones of the
water column (Brandes and Devol, 2002, as cited in [2]). In the Black Sea, this nitrogen loss is the only real sink of
nitrogen. It also stops the ammonium rising from the deep water from reaching the euphotic zone [3].

**Manganese and iron shuttle electrons across the suboxic layer.** Dissolved Mn(II) is oxidised in the lower part of the
Black Sea suboxic layer, and the sinking Mn(IV) particles oxidise Fe(II) and sulfide. In a redox model they oxidise
about 25 % of the total upward flux of sulfide, and more than 90 % at the sulfide onset (Konovalov et al., 2003, as
cited in [3]). Phosphate is adsorbed and precipitated with these particles, so it cannot return to the euphotic zone
[3]. In the Cariaco Basin, phosphate is likewise removed near the interface by the oxidation of reduced iron [6].

**Sulfate reduction produces hydrogen sulfide, but sulfide can stay hidden.** Sulfide is oxidised by oxygen, by nitrate,
and by iron or manganese oxides [1, 3]. Sulfate reduction can therefore run without detectable H₂S. In sediments,
reactive iron oxides push the top of the sulfidic zone deeper than the onset of sulfate reduction [1]. Sulfide builds up
permanently in the Black Sea, the world's largest reservoir of H₂S, about 100 m below the surface [5].

**The redoxcline is a boundary layer set by mixing and reaction.** The redox zone is the transition between the layer
where oxygen is the dominant oxidant and the layer where sulfide is the dominant reductant. On an O₂–H₂S plot in density
coordinates it appears as a jump between σt = 15.4 and 16.5 in the Black Sea [4]. Its shape reflects the balance between
diapycnal [mixing](../physics/mixing.md) and reactions involving many intermediate species (NO₂⁻, Mn(III), S₂O₃²⁻, S⁰)
[4]. Vertical fluxes alone cannot close the budget: in a Black Sea model, only 0.1 % of the downward oxygen flux crosses
the suboxic layer, and it oxidises less than 0.5 % of the upward sulfide flux [3]. The sulfide is instead oxidised
inside the anoxic layer by oxygen carried laterally by the Bosporus plume: about two-thirds, from the three-fold upward
decrease of the observed sulfide flux, and 60 % in the model [3]. The upper boundary (oxygen) is set by ventilation and
by the flux of organic matter, the lower boundary (sulfide) by lateral injections. The two move independently: during
eutrophication (1970s–1980s) the upper boundary rose from σt ≈ 15.9 to ≈ 15.3, while the sulfide onset stayed on about
the same isopycnal [3]. Lateral intrusions also ventilate the Cariaco Basin [6].

**Models either resolve each species or lump them into "oxygen demand units".** Redox-layer models carry every
species explicitly, e.g. 16 components including nitrite, sulfur, sulfide, Mn and Fe [3], or 24 state variables
[4]. Lighter models follow the diagenesis approach of Soetaert et al. (1996), as cited in [8]. The reduction of
MnO₂, Fe₂O₃ and SO₄²⁻ is lumped into one anoxic mineralisation, limited only by carbon and inhibited by O₂ and
NO₃⁻. Its products are lumped into one state variable, the oxygen demand unit, written ODU = 0.5 H₂S + 2 Mn²⁺ +
4 Fe²⁺ [8]: one ODU is the amount of reduced species that one mole of O₂ reoxidises, i.e. 0.5 mol of H₂S, 2 mol of
Mn²⁺ or 4 mol of Fe²⁺. One mole of carbon mineralised anoxically produces one mole of ODU [8]. ODU is thus counted in
O₂ equivalents: since $\mathrm{H_2S} + 2\,\mathrm{O_2} \rightarrow \mathrm{SO_4^{2-}} + 2\,\mathrm{H^+}$, 1 µmol of
H₂S is 2 µmol of ODU. ODU is oxidised by O₂ and by NO₃⁻ (a loss of fixed nitrogen), and part of it is
removed as metal sulfides, limited by an imposed iron profile [8].

**Oxygen near zero is hard to measure.** In the CARIACO time series, oxygen becomes undetectable by Winkler titration,
the standard method, at 2 µM [6]. Historical Black Sea data are analysed with a 20 µM threshold because older sensors
had higher detection limits; Murray et al. (1989) used 10 µM on high-quality data (as cited in [5]). Argo oxygen
([observations](../evaluation/observations.md)) agrees with ship data within 1 µM in the Black Sea (Stanev et al., 2013,
as cited in [5]), but a systematic error of up to 10 µM cannot be excluded [5]. Bottle sampling misses thin intrusions:
only voltammetric profiling, at about 0.5 m resolution, resolved the oxygen carried by the Bosporus plume [3].

---

## 2. Across regions

**Open-ocean oxygen minimum zones lose nitrogen, enclosed basins accumulate sulfide.** Basins closed by a sill or a
permanent halocline go further than the open ocean, to sulfate reduction. Their density structure is set by salinity in
the Black Sea and by temperature in the Cariaco Basin [6].

| System | Regime | Key features |
| ------ | ------ | ------------ |
| Black Sea ([details](../regions/black-sea.md)) | the world's largest anoxic marine basin [6]: anoxic and sulfidic below 100–150 m, depth ≈ 2200 m [8] | suboxic layer between σθ 15.40 and 16.20; NO₃⁻ and NH₄⁺ vanish together at σθ ≈ 16.0 (anammox) [2]; oxygen penetration depth fell from 140 m (1955) to 90 m (2015) [5] |
| Baltic Sea deep basins | intermittently euxinic, reset by inflows from the North Sea [9] | annual mean euxinic area 14,600 km² (≈ 14 % of the Baltic Proper bottom below the halocline) in 1969–2016, from the monitoring cruises of the Leibniz Institute for Baltic Sea Research Warnemünde (IOW dataset); almost no euxinia in 1994, strong expansion until 2000 in all four long datasets [7]; no euxinia above 140–150 m in the Gotland Basin (Leppäranta and Myrberg, 2009, as cited in [7]) |
| Cariaco Basin (Venezuela) | anoxic for centuries to millennia, sill at ≈ 100 m | oxygen undetectable (2 µM) from 250–310 m in the early years of the time series; suboxic layer < 10 to ≈ 100 m thick, as deep as 370 m, thin since 2004; density set by temperature, unlike the Black Sea [6] |

**Three open-ocean zones are anoxic, the Bay of Bengal almost.** The eastern tropical North (ETNP) and South Pacific
(ETSP) and the Arabian Sea hold the three permanent anoxic zones of the open ocean. Below an oxycline at 50–100 m,
oxygen stays undetectable by standard sensors down to about 500 m (ETSP) or 1000 m (ETNP, Arabian Sea) [10]; trace
sensors measure less than 10 nM in the cores (Revsbech et al., 2009; Tiano et al., 2014, as cited in [10]). In the
Bay of Bengal, anammox but not denitrification was measured at 10–200 nM of oxygen (Bristow et al., as cited in
[12]). Nitrate is reduced to nitrite, which builds a secondary nitrite maximum (up to about 11 µM in the ETSP [11]),
and fixed nitrogen is lost as N₂ by denitrification and anammox, the latter about 30 % of the loss (as cited in
[12]). With 0.1–0.2 % of the ocean volume, these zones remove 50–77 Tg N/yr, about 30 % of the ocean's fixed-nitrogen
loss (DeVries et al., 2013, as cited in [10]). Other estimates give 20–40 % (Gruber, 2004, as cited in [11]), or
about half of ocean denitrification (Brandes and Devol, 2002, as cited in [2]).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **O₂ and H₂S profiles on density** | Where oxygen disappears and sulfide appears, and the gap between them | Plot against σθ, not depth, to remove the doming of isopycnals. Report the σθ of O₂ = 10 (or 20) µM and of the sulfide onset [2, 5] | [Murray et al. 2005, Fig. 1](https://tos.org/oceanography/assets/docs/18-2_murray2.pdf): O₂ and H₂S versus depth and density in the eastern Black Sea gyre, with the suboxic gap between σθ 15.40 and 16.20 |
| **Nitrogen species on density** | Where nitrate is consumed and nitrogen lost | A nitrate maximum above the suboxic layer, nitrite maxima at its edges, NO₃⁻ and NH₄⁺ vanishing at the same σθ point to anammox [2] | [Murray et al. 2005, Fig. 2](https://tos.org/oceanography/assets/docs/18-2_murray2.pdf): NO₃⁻, NO₂⁻ and NH₄⁺ versus density in the central gyre of the eastern Black Sea |
| **Map of O₂ at mid-depth, N profiles** | Where the open-ocean anoxic zones are, and whether they lose nitrogen | Map O₂ at 300 m and mark O₂ < 3 µM; a secondary nitrite maximum and a negative N* (nitrate deficit relative to phosphate) in the anoxic layer show nitrogen loss [10] | [Zhang et al. 2023, Fig. 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC10359470/): O₂ at 300 m (World Ocean Atlas 2018) with the ETNP, ETSP and Arabian Sea, and their NO₃⁻, NO₂⁻ and N* profiles |
| **Full redox structure** | O₂, NO₃⁻, NH₄⁺, H₂S and excess N₂ together | Check the oxic/suboxic and suboxic/sulfidic boundaries and the N₂ excess maximum within the suboxic layer [3] | [Konovalov et al. 2005, Fig. 2](https://tos.org/oceanography/assets/docs/18-2_konovalov.pdf): typical Black Sea profiles on σt with the two boundaries marked |
| **Boundaries in time** | Whether the upper and lower boundaries move together | Track the σt of fixed O₂ and H₂S concentrations year by year; independent motions mean different controls [3] | [Konovalov et al. 2005, Fig. 3](https://tos.org/oceanography/assets/docs/18-2_konovalov.pdf): oxygen and sulfide isolines on σt, 1960–2005 |
| **Map of the sulfide onset depth** | Whether the anoxic layer follows the pycnocline | Compare with the depth of a reference isopycnal (σt = 16.20); a match means isopycnal redistribution, not local change [3] | [Konovalov et al. 2005, Fig. 4](https://tos.org/oceanography/assets/docs/18-2_konovalov.pdf): decade-mean depth of σt = 16.20 and of the sulfide onset, 1981–1990 |
| **Thickness of the suboxic layer** | How far oxygen and sulfide are apart | Distance between the deepest O₂ and the shallowest H₂S above a threshold; set the thresholds from the detection limits [4, 6] | [Scranton et al. 2014, Fig. 3](https://tos.org/oceanography/assets/docs/27-1_scranton.pdf): deepest O₂ (< 2 µM) and shallowest H₂S (> 1 µM) in the Cariaco Basin over the CARIACO time series |
| **O₂–H₂S plot on density, model** | The redox boundary layer in a model | Plot O₂ and −H₂S against σt; the 5 µM isolines of both bound the suboxic layer [4] | [Stanev et al. 2014, Fig. 3 and 12](https://bg.copernicus.org/articles/11/5707/2014/bg-11-5707-2014.pdf): Argo O₂ with ship H₂S (×−1) on σt, and model sections with 5 µM O₂ and H₂S isolines |
| **Oxygen penetration from floats** | Trend in the depth and density of the oxic layer | Depth and σθ where O₂ < 20 µM; test 10 µM to bound a sensor bias [5] | [Capet et al. 2016, Fig. 5](https://bg.copernicus.org/articles/13/1287/2016/bg-13-1287-2016.pdf): oxygen penetration depth, density and inventory from Black Sea Argo floats |
| **Area of euxinic bottom water** | Extent of sulfidic water over time, across datasets | Compare reanalyses with observation-based maps; euxinic estimates differ more between datasets than hypoxic ones [7] | [Krapf et al. 2022, Fig. 3](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2022.823476/full): July–October hypoxic and euxinic areas of the Baltic from five datasets |

---

## 4. Pitfalls

- **Zero is a detection limit**: a Winkler value of 0 means < 2 µM, not anoxia [6]. Report the method and its limit;
  compare datasets with a common threshold (e.g. 20 µM in the Black Sea) [5].
- **Thresholds differ between authors**: the suboxic boundaries are set at 2, 3, 5, 10 or 20 µM of O₂ and at 10 nM to 20
  µM of H₂S [2, 4, 5, 6]. A "trend" can come from a change of threshold or of sensor.
- **ODU and negative oxygen are not H₂S**: a lumped model gives ODU, i.e. H₂S, Mn²⁺ and Fe²⁺ in O₂ equivalents [8];
  divide by 2 only where sulfide dominates, and say so. Baltic monitoring describes H₂S as negative oxygen [9]: separate
  the two species before averaging or applying a hypoxia threshold.
- **No sulfide does not mean no sulfate reduction**: sulfide can be reoxidised as fast as it forms [1].
- **Depth versus density**: the redox layers dome with the isopycnals [3]; even on σθ, the oxygen penetration still
  varies by 0.35 kg/m³ across the Black Sea [5].
- **1-D models make the suboxic layer too thin**: lateral ventilation by the Bosporus plume [3] and by the circulation
  [4] is needed to reproduce its thickness and seasonality.
- **The halocline sets the redoxcline in a model**: a halocline too deep gives an oxycline too deep and a bias of 25–50
  µmol/L in deep-basin oxygen [8]. Check the physics before tuning the biogeochemistry.

---

## 5. Sources

[1] Tostevin, R., & Poulton, S. W. (2019). Suboxic sediments. In M. Gargaud et al. (Eds.), Encyclopedia of
Astrobiology. Springer. https://doi.org/10.1007/978-3-642-27833-4_5419-1 (accepted version:
https://eprints.whiterose.ac.uk/148564/)

[2] Murray, J. W., Fuchsman, C., Kirkpatrick, J., et al. (2005). Species and δ¹⁵N signatures of nitrogen
transformations in the suboxic zone of the Black Sea. Oceanography, 18(2), 36–47.
https://doi.org/10.5670/oceanog.2005.40

[3] Konovalov, S. K., Murray, J. W., & Luther, G. W., III (2005). Basic processes of Black Sea biogeochemistry.
Oceanography, 18(2), 24–35. https://doi.org/10.5670/oceanog.2005.39

[4] Stanev, E. V., He, Y., Staneva, J., et al. (2014). Mixing in the Black Sea detected from the temporal and spatial
variability of oxygen and sulfide – Argo float observations and numerical modelling. Biogeosciences, 11, 5707–5732.
https://doi.org/10.5194/bg-11-5707-2014

[5] Capet, A., Stanev, E. V., Beckers, J.-M., et al. (2016). Decline of the Black Sea oxygen inventory.
Biogeosciences, 13, 1287–1297. https://doi.org/10.5194/bg-13-1287-2016

[6] Scranton, M. I., Taylor, G. T., Thunell, R., et al. (2014). Interannual and subdecadal variability in the nutrient
geochemistry of the Cariaco Basin. Oceanography, 27(1), 148–159. https://doi.org/10.5670/oceanog.2014.18

[7] Krapf, K., Naumann, M., Dutheil, C., et al. (2022). Investigating hypoxic and euxinic area changes based on various
datasets from the Baltic Sea. Frontiers in Marine Science, 9, 823476. https://doi.org/10.3389/fmars.2022.823476

[8] Grégoire, M., Vandenbulcke, L., Chevalier, S., et al. (2026). The BiogeochemicAl Model for Hypoxic and Benthic
Influenced areas: BAMHBI v1.0. Geoscientific Model Development, 19, 2137–2175. https://doi.org/10.5194/gmd-19-2137-2026

[9] Axe, P. (SMHI) (2004). Hydrography and oxygen in the deep basins. HELCOM Baltic Sea Environment Fact Sheet.
https://helcom.fi/wp-content/uploads/2019/08/BSEF_Hydrography-and-oxygen-in-the-deep-basins_2004.pdf
(accessed 2026-12-01)

[10] Zhang, I. H., Sun, X., Jayakumar, A., et al. (2023). Partitioning of the denitrification pathway and other
nitrite metabolisms within global oxygen deficient zones. ISME Communications, 3, 76.
https://doi.org/10.1038/s43705-023-00284-y

[11] Kalvelage, T., Lavik, G., Lam, P., et al. (2013). Nitrogen cycling driven by organic matter export in the South
Pacific oxygen minimum zone. Nature Geoscience, 6, 228–234. https://doi.org/10.1038/ngeo1739 (author version:
https://hal.science/hal-00998635)

[12] Zakem, E. J., Mahadevan, A., Lauderdale, J. M., et al. (2020). Stable aerobic and anaerobic coexistence in anoxic
marine zones. The ISME Journal, 14, 288–301. https://doi.org/10.1038/s41396-019-0523-8
