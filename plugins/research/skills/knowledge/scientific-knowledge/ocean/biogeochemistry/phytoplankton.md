# Phytoplankton and chlorophyll

**Last checked: 2026-12-01** · 11 sources

## In short

Phytoplankton are the microscopic algae and cyanobacteria that photosynthesise in the sunlit upper ocean. Their growth
is limited by light below and by nutrients above, so their biomass forms seasonal blooms and subsurface chlorophyll
maxima [1, 2]. Chlorophyll a (Chl) is the routine proxy for their biomass, from bottles, fluorometers and satellites,
but the amount of Chl per unit of carbon changes with light and species [2]. Chl spans nearly four orders of magnitude
(0.012–72 mg/m³ in one global match-up set) and is close to log-normal, so it is mapped and scored in log10 [5]. The
number to remember: over the cloud-free daily satellite pixels of 2008–2018, global surface Chl has a mean log10 of
−0.85, a geometric mean of 0.14 mg/m³ (valid pixels, not an area-weighted climatology) [9].

---

## 1. Theory

**Production and export are in another file.** Production, the microbial loop and the carbon pumps are in
[primary production](primary-production.md), limitation by element in [nutrients](nutrients.md), and surface light in
[radiation](../../atmosphere/physics/radiation.md). This file covers the organisms, blooms, the chlorophyll maximum and
how Chl is measured.

**Growth needs light from above and nutrients from below.** Phytoplankton need sunlight, CO₂ and nutrients (nitrate,
phosphate, silicate), plus iron in trace amounts. Iron scarcity limits growth over large areas of the ocean [11]. In a
stratified water column the two resources come from opposite ends. Above the nutricline, growth is limited by nutrients.
Below it, growth is limited by light, so biomass tends to peak near the top of the nutricline [2]. Models often write
this limitation with a Michaelis–Menten term for each nutrient and a light function. A common form (written for this
file, not taken from the sources) is $\mu = \mu_{\max}\,f(E)\,\min_i \frac{N_i}{K_i + N_i}$, where $f(E)$ is a light
limitation between 0 and 1 and $K_i$ the half-saturation constant of nutrient $i$.

**Light decays exponentially with depth.** Photosynthetically available radiation (PAR, defined in
[radiation](../../atmosphere/physics/radiation.md)) follows $E(z) = E(0^-)\,e^{-K_d z}$, where $K_d$ is the diffuse
attenuation coefficient [6]. In open-ocean (Case 1) waters, $K_d$ grows with Chl as a power law; at 490 nm, $K_d =
0.0166 + 0.0724\,\mathrm{Chl}^{0.690}$ (m⁻¹, Chl in mg/m³) [3]. The penetration depth $1/K_d(490)$ is therefore about 32
m at 0.1 mg/m³, 11 m at 1 mg/m³ and 3 m at 10 mg/m³ (computed for this file from [3]). The euphotic depth is
conventionally where PAR falls to 1 % of its surface value, and the penetration depth is that depth divided by 4.6 [6].
In very clear water the euphotic depth approaches a limit set by pure-water absorption: 124–130 m were observed in the
South Pacific at a mean Chl of 0.075 mg/m³ [3]. The 1 % rule is only a convention: daily insolation varies by more than
two orders of magnitude with latitude, season and clouds, so the light at which growth balances respiration is not a
fixed fraction of it [2].

**Sverdrup's critical depth links blooms to the mixed layer** ([stratification](../physics/stratification.md)). Sverdrup
(1953) assumed that before a bloom, growth is limited by light. He also assumed that phytoplankton are mixed evenly
through the mixed layer, and that losses (respiration, grazing) are constant with depth. The *critical depth* $D_{cr}$
is the depth at which production integrated from the surface equals the integrated losses [1]. A bloom can start only
when the mixed layer is shallower than $D_{cr}$. With production decaying like light from its surface value $P_0$
(attenuation coefficient $K$) and a loss rate $R$ constant with depth, the definition gives (written for this file from
the definition in [1]):

$$\int_0^{D_{cr}} P_0\,e^{-K z}\,dz = R\,D_{cr} \quad\Longrightarrow\quad \frac{P_0}{K}\left(1 - e^{-K D_{cr}}\right) = R\,D_{cr}$$

Obata et al. (1996) and Siegel et al. (2002) applied this model to satellite data: it explains bloom initiation and
termination in the North Atlantic and North Pacific, but south of about 40° N in the eastern North Atlantic accumulation
is limited by nutrients, not light (both as reviewed in [1]).

**Three later hypotheses relax Sverdrup's assumptions.** Blooms were observed before any stratification, in the Gulf of
Maine and in Norwegian fjords with no apparent stratification above 200 m [1]. *Critical turbulence* (Huisman et al.,
1999; Taylor and Ferrari, 2011): a bloom can start in a deep mixed layer if mixing is weak enough to keep cells in the
lit layer, for example when winter cooling ends, often before the mixed layer shoals [1]. *Eddy-driven stratification*
(Mahadevan et al., 2012): south of Iceland, the first stratification came from mixed-layer eddies slumping, not from
surface warming [1]. *Dilution–recoupling* (Behrenfeld, 2010): deep winter mixing dilutes phytoplankton and grazers, so
encounters fall and net growth starts in winter; when the mixed layer shoals, grazers concentrate, "recouple" with their
prey and end the bloom [1]. A bloom is thus a small, temporary excess of growth over losses, not a burst of fast
division [1].

**The subsurface chlorophyll maximum is near the nutricline.** Stratified waters almost always show a subsurface Chl
maximum (SCM, or deep chlorophyll maximum, DCM), 1 m to tens of metres thick and lasting days or longer [2]. In 126
profiles from the tropical Atlantic, its depth matched the nitracline (r = 0.95); its peak Chl, the integrated Chl and
primary production all fell as it deepened [2]. The SCM sits where light meets the upward nutrient flux and acts as a
nutrient trap; isopycnals moved by circulation and eddies shift it up and down [2].

**A chlorophyll maximum is not always a biomass maximum.** Cells grown in low light hold more Chl per unit carbon
(photoacclimation), so Chl:C is higher in the SCM than at the surface. The contrast is largest in the most oligotrophic
waters, where the SCM is mostly a pigment maximum [2]. Carbon-to-Chl rises with growth irradiance and with nutrient
limitation, and it is higher in cyanobacteria than in eukaryotes [2]. In the eastern Mediterranean, BGC-Argo floats
([observations](../evaluation/observations.md)) put the particle-backscattering (biomass) maximum about 40 m above the
Chl maximum. In the western basin, both maxima coincide with the nitracline: there the SCM is a true biomass maximum
[6].

**Functional groups differ in size, nutrient needs and optical signature.** The common groups are cyanobacteria,
silica-encased diatoms, dinoflagellates, green algae and chalk-coated coccolithophores, whose scales can turn the water
milky white or bright blue [11]. Larger species need more nutrients and depend more on vertical mixing, and some
phytoplankton fix nitrogen and grow where nitrate is low [11]. The sinking rate of diatoms drops when they are
re-supplied with nutrients, which can hold them near the nutricline [2]. The cyanobacterium *Prochlorococcus* is
considered the most abundant autotroph in the world [1]; its low-light ecotype is often found in the SCM, for example in
the eastern Mediterranean [6].

**Ocean-colour satellites retrieve Chl from the colour of the water.** Atmospheric correction turns the radiance at the
top of the atmosphere into remote-sensing reflectance $R_{rs}(\lambda)$ [5]. Empirical band-ratio algorithms (OC3, OC4)
relate Chl to the ratio of blue to green $R_{rs}$ with a polynomial in log10 [5, 8]. OCI uses a band difference below
0.15 mg/m³ and OC4 above 0.2 mg/m³ [5]. Semi-analytical algorithms (GSM) invert a simplified radiative transfer model
instead [5]. The satellite sees only about the first penetration depth, so it misses the SCM [6, 7].

**Case 1 waters suit global algorithms; Case 2 waters do not.** In Case 1 waters, phytoplankton and the material that
covaries with them control the optical properties. In Case 2 waters, suspended sediment and coloured dissolved organic
matter (CDOM) vary independently of phytoplankton [4]. Case 1 waters cover more than 90 % of the world ocean, but
standard Chl algorithms break down in Case 2 waters [4]. Like phytoplankton, CDOM and detritus absorb more towards the
blue between 440 and 550 nm, so a blue-to-green ratio can read them as Chl. In one SeaWiFS scene that also mapped CDOM,
the standard Case 1 algorithm overestimated Chl where a semi-analytical one matched in situ data [4]. Rivers draining
forests and organic soils carry large CDOM loads [4]. Regional products therefore blend two algorithms: in the Black
Sea, a band ratio in clearer water and a neural network in optically complex water [8].

**Chlorophyll is log-normal and is evaluated in log10.** Global log-transformed Chl is nearly normal (Campbell, 1995, as
cited in [5]), and its errors are proportional to concentration. Scores ([metrics](../../evaluation/metrics.md)) are
therefore computed on $\log_{10}$ values and back-transformed into multiplicative factors [5]:

$$\text{bias} = 10^{\frac{1}{n}\sum_i (\log_{10} M_i - \log_{10} O_i)}, \qquad \text{MAE} = 10^{\frac{1}{n}\sum_i |\log_{10} M_i - \log_{10} O_i|}$$

A log10 error of 0.3 is a factor of 2 (≈ 100 %), not 30 % [5]. On 2,161 global SeaWiFS match-ups, OC3 and OCI had a bias
of 1.03 and an MAE of 1.6, i.e. a typical error of 60 % [5]. Common trophic classes are oligotrophic (≤ 0.1 mg/m³),
mesotrophic (0.1–1) and eutrophic (> 1) [5]. Data assimilation also works in log space, for the same reason [9].

---

## 2. Across regions

**Subpolar seas bloom in spring, gyres in winter, and coastal seas follow their rivers.** In the subpolar regions,
blooms start in March–May in the north and September–November in the south, when light returns [7]. Along 30° W in the
North Atlantic, Chl shows a spring bloom, a summer minimum under nutrient limitation, a second bloom in autumn when the
mixed layer deepens, and low winter values under light limitation [9]. In the subtropical gyres, light is ample all
year. Blooms start in autumn–winter, when deeper mixing brings nutrients up. Seasonality is weak: at the Hawaii Ocean
Time-series, the "bloom" lasts about 300 days [7]. A deep SCM dominates the gyres [7]. In the Mediterranean it deepens
from a median of 58 m in the northwest to 95 m in the Levantine Sea; the nitracline lies near 120 m in the eastern basin
and 70 m in the western basin [6]. Coastal and river-influenced seas are Case 2 waters, where both satellites and
models do worse. In the Black Sea, the regional satellite Chl matches in situ data with r² = 0.34 and an RMSD of 0.47
in log10, against 0.86 and 0.27 in the Mediterranean [8]. In the operational model, which assimilates satellite Chl,
the surface Chl bias is below 0.04 mg/m³ in the open sea. It reaches 0.53 mg/m³ off the Danube and 1.02 mg/m³ off
the Dniester and Dnieper, where river nutrient concentrations come from a monthly climatology [10]. A summer
coccolithophore bloom raises the observed reflectance but is not simulated [10]. Details are in
[Black Sea](../regions/black-sea.md).

---

## 3. How to diagnose it

| Diagnostic | What it shows | How to read it | Example |
| ---------- | ------------- | -------------- | ------- |
| **Bloom phenology** | Start, peak, end and duration of the growing season | Threshold method: start when Chl exceeds the pre-bloom minimum plus 5 % of the range. The cumulative-sum and rate-of-change methods mark other parts of the curve [7]. Use circular means for dates | [Nicholson et al. 2025, Fig. 1 and 2](https://essd.copernicus.org/articles/17/1959/2025/): one Southern Ocean time series with the three methods, and global maps of initiation, termination and duration, 1998–2022 |
| **Hovmöller (time–latitude)** | Onset and propagation of the bloom along a meridian | Compare the model and satellite panels for the onset date, the northward propagation and the summer persistence [9] | [CMEMS GLO BGC QUID, Fig. 6](https://documentation.marine.copernicus.eu/QUID/CMEMS-GLO-QUID-001-028.pdf): surface Chl at 30° W, 10–70° N, 2009–2018, model against GlobColour; the modelled bloom stops too early |
| **Time–depth section** | Bloom, mixed layer and SCM at one place through the year | Overlay the mixed-layer depth and an isolume (e.g. 0.3 mol photons/m²/d) on the Chl section [6] | [Barbieux et al. 2019, Fig. 10](https://bg.copernicus.org/articles/16/1321/2019/): Chl from BGC-Argo floats in the Gulf of Lion and the Levantine Sea, with the isolume and the mixed layer |
| **Satellite vs model maps in log10** | Where the model is too rich or too poor | Plot both on a log colour scale and map the log10 bias, computed from the same samples [9] | [CMEMS GLO BGC QUID, Fig. 2](https://documentation.marine.copernicus.eu/QUID/CMEMS-GLO-QUID-001-028.pdf): annual mean Chl, model against satellite L4, with maps of the RMSD and the log10 bias |
| **Log10 scatter and multiplicative scores** | Accuracy and systematic error over the full range | Scatter in log10 with the 1:1 line; report bias and MAE back-transformed. Stratify by trophic class [5] | [Seegers et al. 2018, Fig. 2 and 3](https://pmc.ncbi.nlm.nih.gov/articles/PMC5894891/): SeaWiFS Chl against in situ for three algorithms, and the long-tailed log10 residuals |
| **Vertical profiles and DCM depth** | Depth and strength of the SCM, and whether it is biomass or pigment | Compare the depths of the Chl maximum, the backscattering maximum, the nitracline and an isolume [6]. In models, score DCM depth and magnitude separately [9] | [Barbieux et al. 2019, Fig. 5](https://bg.copernicus.org/articles/16/1321/2019/): monthly depths of the Chl maximum, nitracline, isolume and mixed layer in five Mediterranean regions; [CMEMS GLO BGC QUID, Fig. 5](https://documentation.marine.copernicus.eu/QUID/CMEMS-GLO-QUID-001-028.pdf): DCM depth and magnitude, model against BGC-Argo |
| **Regional time series** | Seasonal cycle and bias by sub-region | Average the model and the satellite over the same valid pixels. Skip days with too few valid pixels [10] | [CMEMS BLK BGC QUID, Fig. 7](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf): Black Sea satellite and model Chl in the open-sea and north-western-shelf sub-regions |

---

## 4. Pitfalls

- **Linear metrics on Chl**: an RMSE in mg/m³ is dominated by coastal and bloom pixels. Score in log10, and give the
  factor (10^0.3 ≈ 2) rather than "0.3" [5].
- **r² depends on the range**: the same error gives a higher r² over a wide range than over a narrow one. Report bias
  and MAE as well [5].
- **Chl is not carbon**: a deeper or stronger Chl maximum can be photoacclimation, not more biomass [2, 6]. Compare with
  backscattering or carbon before speaking of biomass.
- **The satellite sees only the top layer**: surface Chl misses the SCM of the gyres and of summer seas [6, 7].
- **Case 2 waters**: global algorithms fail near rivers and on shelves (CDOM, sediments) [4]. Use a regional product,
  and expect larger errors there (Black Sea r² = 0.34) [8].
- **Cloud gaps bias the averages**: L3 data miss cloudy days. Compare the model only where and when the satellite has
  data, and know which gap filling an L4 product used [8, 9, 10].
- **Fluorescence is not chlorophyll**: float fluorometers overestimate Chl by about a factor of 2 (Roesler et al., 2017,
  as cited in [6]). In anoxic water, fluorescence rises with depth and gives false Chl (0.3 mg/m³ at 1000 m in the Black
  Sea) unless corrected [10].
- **Phenology depends on the method**: the threshold, cumulative-sum and rate-of-change methods mark different parts of
  the curve. Their standard deviation is about 8 days on global average, but 30–50 days in transition zones such as the
  subtropical–subpolar boundaries. The grid resolution (4, 9 or 25 km) also changes the dates in coastal regions [7].
- **Bloom onset is not a test of one theory**: critical depth, critical turbulence and dilution–recoupling are still
  debated. A model bloom that starts too early may come from its light limit, its nutrients or its grazers [1, 9].

---

## 5. Sources

[1] Fischer, A. D., Moberg, E. A., Alexander, H., et al. (2014). Sixty years of Sverdrup: A retrospective of progress in
the study of phytoplankton blooms. Oceanography, 27(1), 222–235. https://doi.org/10.5670/oceanog.2014.26

[2] Cullen, J. J. (2015). Subsurface chlorophyll maximum layers: Enduring enigma or mystery solved? Annual Review of
Marine Science, 7, 207–239. https://doi.org/10.1146/annurev-marine-010213-135111

[3] Morel, A., & Maritorena, S. (2001). Bio-optical properties of oceanic waters: A reappraisal. Journal of Geophysical
Research, 106(C4), 7163–7180. https://doi.org/10.1029/2000JC000319

[4] IOCCG (2000). Remote sensing of ocean colour in coastal, and other optically-complex, waters. Sathyendranath, S.
(Ed.), Reports of the International Ocean-Colour Coordinating Group, No. 3, IOCCG, Dartmouth, Canada.
https://ioccg.org/wp-content/uploads/2015/10/ioccg-report-03.pdf

[5] Seegers, B. N., Stumpf, R. P., Schaeffer, B. A., et al. (2018). Performance metrics for the assessment of satellite
data products: An ocean color case study. Optics Express, 26(6), 7404–7422. https://doi.org/10.1364/OE.26.007404

[6] Barbieux, M., Uitz, J., Gentili, B., et al. (2019). Bio-optical characterization of subsurface chlorophyll maxima in
the Mediterranean Sea from a Biogeochemical-Argo float database. Biogeosciences, 16, 1321–1342.
https://doi.org/10.5194/bg-16-1321-2019

[7] Nicholson, S.-A., Ryan-Keogh, T. J., Thomalla, S. J., et al. (2025). Satellite-derived global-ocean phytoplankton
phenology indices. Earth System Science Data, 17, 1959–1975. https://doi.org/10.5194/essd-17-1959-2025

[8] Colella, S., Di Cicco, A., Brando, V. E., et al. (2026). Quality Information Document for the Ocean Colour
Mediterranean and Black Sea observation products (CMEMS-OC-QUID-009-141to144-151to154, issue 5.0). Copernicus Marine
Service. https://documentation.marine.copernicus.eu/QUID/CMEMS-OC-QUID-009-141to144-151to154.pdf (accessed 2026-12-01)

[9] Lamouroux, J., Perruche, C., Mignot, A., et al. (2025). Quality Information Document for the global biogeochemical
analysis and forecast product (CMEMS-GLO-QUID-001-028, issue 1.4). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-GLO-QUID-001-028.pdf (accessed 2026-12-01)

[10] Vandenbulcke, L., Grégoire, M., Peneva, E., et al. (2026). Quality Information Document for the Black Sea
biogeochemical analysis and forecast product (CMEMS-BLK-QUID-007-010, issue 6.1). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf (accessed 2026-12-01)

[11] Lindsey, R., & Scott, M. (2010). What are phytoplankton? NASA Earth Observatory.
https://science.nasa.gov/earth/earth-observatory/what-are-phytoplankton (accessed 2026-12-01)
