---
name: knowledge
description: "Use before analysing a figure or a result, designing an experiment, or writing about a phenomenon of the ocean or the atmosphere (stratification, circulation, oxygen, hypoxia, nutrients, chlorophyll, El Niño, marine heatwaves, the Black Sea...), and before searching for a dataset (CMEMS, ERA5, Argo). Gives short, sourced files of scientific knowledge, the metrics and diagnostics oceanographers use, and a map of the datasets with their links. Not for how to draw a figure (create-figure skill)."
---

```text
     ┌───────┐
     │ ◉   ◉ │       C   L   A   U   D   E
     │   ▿   │
     └─┬───┬─┘       Knowledge: what an oceanographer knows,
     ┌─┴───┴─┐       in short sourced files, and where the data is.
     │ ▓▓▓▓▓ │
     └─┘   └─┘
```

# KNOWLEDGE

A library of short files of scientific knowledge, so that you analyse and criticise results as an oceanographer would,
and find datasets without a long search. Every file is general, sourced, and readable by me as well as by you: read
the files a task needs before working, and cite their sources rather than your memory.

**Contents**

0. In short
1. Index
2. Rules
3. Structure
4. Templates
5. Adding or updating a file

---

## 0. IN SHORT

1. **Before** analysing a figure, designing an experiment or writing about a phenomenon: read the matching files (§ 1).
2. **Concepts are general**: the specifics of a region are in its `regions/` file, the phenomena in `phenomena/`.
3. **Cite** the sources of the files you rely on; never invent a fact, a number or a reference.
4. **Datasets**: look in `datasets/` before searching the web; check the "Last checked" date first.
5. **Every file follows its template** (§ 4): same sections, ideas in paragraphs, at most about 200 lines (250 for
   regions, datasets and metrics).
6. **To add or update a file**: follow § 5 (one file per concept, at least 3 sources read, checked by another agent).

---

## 1. INDEX

Paths are from the skill folder (`<skill folder>/scientific-knowledge/...`). **Read** only the files the task needs.

### Shared

| File                                        | Read when                                                              |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| `scientific-knowledge/evaluation/metrics.md` | choosing, computing or interpreting a score (RMSE, ACC, skill, ...)    |

### Phenomena (ocean and atmosphere coupled)

| File                                                       | Read when                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------- |
| `scientific-knowledge/phenomena/el-nino.md`                 | ENSO, Niño indices, tropical Pacific variability          |
| `scientific-knowledge/phenomena/indian-ocean-dipole.md`     | the Indian Ocean dipole and its index                     |
| `scientific-knowledge/phenomena/north-atlantic-oscillation.md` | the NAO, European and Black Sea winters                |
| `scientific-knowledge/phenomena/amoc.md`                    | the Atlantic overturning circulation                      |
| `scientific-knowledge/phenomena/marine-heatwaves.md`        | extreme warm events, their definition and detection       |
| `scientific-knowledge/phenomena/tropical-instability-waves.md` | TIWs at the cold-tongue front, eddy-resolving tropical models |

### Ocean

| File                                                       | Read when                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------- |
| `scientific-knowledge/ocean/physics/seawater.md`            | temperature, salinity, density, units, TEOS-10            |
| `scientific-knowledge/ocean/physics/stratification.md`      | mixed layer and its criteria, pycnocline, N², barrier layers, trends |
| `scientific-knowledge/ocean/physics/isopycnals.md`          | density coordinates, T–S diagrams, water masses, heave and spice |
| `scientific-knowledge/ocean/physics/circulation.md`         | geostrophy, Ekman, gyres, SSH, eddies, Rossby radius |
| `scientific-knowledge/ocean/physics/mixing.md`              | convection, ventilation, upwelling, vertical mixing and its schemes |
| `scientific-knowledge/ocean/physics/shelves-and-rivers.md`  | shelves, river plumes, coastal processes, tides           |
| `scientific-knowledge/ocean/physics/variability.md`         | seasonal cycle, anomalies, climatologies, trends, EOFs, red noise |
| `scientific-knowledge/ocean/biogeochemistry/primary-production.md` | production, export, remineralisation               |
| `scientific-knowledge/ocean/biogeochemistry/phytoplankton.md` | blooms, light, chlorophyll, satellite colour             |
| `scientific-knowledge/ocean/biogeochemistry/nutrients.md`   | nitrate, phosphate, silicate, limitation, Redfield        |
| `scientific-knowledge/ocean/biogeochemistry/oxygen.md`      | solubility, saturation, gas exchange, AOU, oxycline, units |
| `scientific-knowledge/ocean/biogeochemistry/hypoxia.md`     | low oxygen, thresholds, dead zones, deoxygenation         |
| `scientific-knowledge/ocean/biogeochemistry/anoxia-and-redox.md` | suboxic and sulfidic waters, nitrogen loss           |
| `scientific-knowledge/ocean/evaluation/diagnostics.md`      | which figure shows what: anomalies, Hovmöller, T–S, Taylor |
| `scientific-knowledge/ocean/evaluation/observations.md`     | Argo, QC flags, adjusted variables, sensor drift, satellites, errors |
| `scientific-knowledge/ocean/regions/global-ocean.md`        | basins, water masses, orders of magnitude                 |
| `scientific-knowledge/ocean/regions/black-sea.md`           | anything about the Black Sea                              |

### Atmosphere

| File                                                       | Read when                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------- |
| `scientific-knowledge/atmosphere/physics/boundary-layer.md` | the marine boundary layer: stability, 10 m wind, cold-air outbreaks |
| `scientific-knowledge/atmosphere/physics/air-sea-interaction.md` | heat, freshwater and momentum fluxes, SST biases     |
| `scientific-knowledge/atmosphere/physics/weather-systems.md` | cyclones, fronts, storms, their ocean imprint, forecast skill |
| `scientific-knowledge/atmosphere/physics/radiation.md`      | shortwave, longwave, clouds, PAR                          |
| `scientific-knowledge/atmosphere/regions/black-sea.md`      | winds, storms and climate of the Black Sea region         |

### Datasets

| File                    | Read when                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| `datasets/cmems.md`     | any Copernicus Marine product: models, satellite L3/L4, in situ           |
| `datasets/ecmwf.md`     | ERA5 and IFS forecasts, the forcings of ocean models                       |
| `datasets/other.md`     | Argo GDAC, EMODnet, World Ocean Atlas and other sources                    |

---

## 2. RULES

- **Read before acting**: the files of the phenomenon, the region and the metric a task touches, then work.
- **Cite the file's sources**, not the file, when a fact goes into a report, a slide or a message to me.
- **Never invent**: a fact missing from the files is searched and read before being used, or said to be unknown.
- **Check dates**: a file whose "Last checked" date is more than one year old (six months for `datasets/`) is
  re-checked by an agent before you rely on its numbers.
- **Disagreement**: when a file contradicts a source you read, tell me, and propose a fix through a pull request.

---

## 3. STRUCTURE

```text
knowledge/
├── SKILL.md
├── scientific-knowledge/
│   ├── evaluation/          metrics shared by every medium
│   ├── phenomena/           coupled phenomena (El Niño, NAO, marine heatwaves, ...)
│   └── <medium>/            ocean, atmosphere, later sea ice ...
│       ├── physics/
│       ├── <own folder>/    biogeochemistry for the ocean, chemistry for the atmosphere ...
│       ├── evaluation/      diagnostics and observations of that medium (optional)
│       └── regions/         one file per region: what makes it unique, linked to the general files
└── datasets/                one file per provider, a table per product type, with links
```

- **One concept, one file**: a concept is explained once, in its general file; others link to it.
- **General files stay general**: a region appears only as an example in "Across regions"; its details go in
  `regions/<region>.md`.
- **A new medium** copies this skeleton; what is shared by every medium goes one level up, never twice.
- **Links between files** are relative Markdown links, e.g. `[oxygen](../biogeochemistry/oxygen.md)`.

---

## 4. TEMPLATES

Every file opens the same way, in English, in plain Markdown that reads well on GitHub:

```markdown
# <Title>

**Last checked: YYYY-MM-DD** · <n> sources

## In short

One paragraph of 3 to 5 sentences: what it is, why it matters, the one number to remember.
```

Then, by kind of file:

| Kind                         | Sections after "In short"                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| General (physics, biogeochemistry, evaluation) | 1. Theory · 2. Across regions · 3. How to diagnose it · 4. Pitfalls · 5. Sources |
| Region (`regions/`)          | one section per theme (water and stratification, circulation, mixing, rivers and shelf, oxygen and redox, nutrients and production; or winds, storms, seasons) · Key numbers · Sources |
| Phenomenon (`phenomena/`)    | 1. Mechanism · 2. How it is measured · 3. Impacts and teleconnections · 4. Does a model reproduce it? · 5. Pitfalls · 6. Sources |
| Metrics (`metrics.md`)       | one block per metric: definition (LaTeX), what it shows, how to read it, pitfalls · Sources |
| Datasets (`datasets/`)       | the "Keep this file up to date" box · one table per product type (identifier, content, resolution, period, link) · Good to know · Sources |

### Writing

- **Paragraphs, not lists of fragments**: each paragraph opens with its idea in bold, then explains it in plain
  sentences. Lists only for pitfalls, tables for parallel items.
- **Numbers rather than adjectives**, with their unit and their source number, e.g. "1–2 % of the inventory [2]".
- **An equation only when it says what words cannot**, in LaTeX
  (`$N^2 = -\frac{g}{\rho_0}\frac{\partial \rho}{\partial z}$`). Keep each inline `$...$` on one line: a line break
  inside it can break the rendering on GitHub.
- **"How to diagnose it" is a table**: diagnostic · what it shows · how to read it · example (a link to a figure
  online, with one sentence on what it shows). No image is copied into the repository.
- **At most about 200 lines** per file; a region file, a dataset file or `metrics.md` may reach 250.

### Sources

- **At least 3 sources per file**, at least 2 from different author groups, at least 1 textbook or peer-reviewed
  article.
- **Only sources that were opened and read**; every key number points to one.
- Format, numbered: `[n] Author, A., & Author, B. (Year). Title. Journal, volume(issue), pages. https://doi.org/...`;
  more than 3 authors: the first 3, then "et al."; a web page adds `(accessed YYYY-MM-DD)`.

---

## 5. ADDING OR UPDATING A FILE

1. Pick the folder from § 3 and the template from § 4; add the file to the index (§ 1).
2. Read at least 3 sources (§ 4), write, then have one agent that did not write the file check every fact and link.
3. Check that no other file already explains the concept: link to it instead.
4. Edit only in a clone of [VikVador/claude](https://github.com/VikVador/claude), on a branch, through a pull request;
   bump the version in `plugin.json`.
