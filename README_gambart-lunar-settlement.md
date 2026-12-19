# Gambart Lunar Settlement: 20-Year Study

A scientific and computational study of the **Gambart Crater Plain** (Mare Insularum, lunar near side) as a candidate region for a hypothetical human settlement that evolves over **20 years**. The project first builds a traceable evidence package from real lunar mission data, then uses it to formulate mathematical problems, apply numerical methods, and simulate settlement systems.

> **Status: planning stage.** The project documents and workflow are defined. Data collection and analysis have not started yet.

## What this project is, and is not

This is an assessment of evidence and a simulation of scenarios. It does **not** claim that a 20-year settlement at this location is proven viable, safe, self-sufficient or guaranteed. The reference point below is a starting point for data extraction, not a confirmed construction site.

## Fixed project decisions

| Item | Decision |
|---|---|
| Study region | Gambart Crater Plain, Mare Insularum, lunar near side (Region 2: the mare plain enclosed by the Gambart crater cluster) |
| Preliminary reference point | Latitude **+1.65° N**, longitude **−14.15° (14.15° W)** |
| Coordinate convention | East-positive longitude (west is negative), unless an archive requires another convention |
| Study horizon | 20 years |
| Milestones | Year 1: Initial Settlement · Year 10: Expansion · Year 20: Mature Settlement |

The point must be verified against the exact study polygon and the local terrain (not on a crater rim or steep slope) before any local suitability claim is made.

## Research questions

1. Does the reference point fall inside the selected Gambart plain, and what evidence shows it?
2. What are the local elevation, slope, roughness and visible terrain hazards?
3. What solar illumination and shadow conditions occur at the point and nearby terrain over time?
4. What do Diviner products say about surface temperature, and what are their limits?
5. What geological or spectral evidence exists for surface materials: local, regional, global or analogue?
6. Are there hydrogen, radar or other water-related indicators, and do they establish accessible water at Gambart?
7. What does CRaTER tell us about radiation, and what extra modelling is needed for crew exposure behind shielding?
8. What engineering data are needed to model water, oxygen, atmosphere, energy, food, waste, thermal control, maintenance and reserves?
9. How strong is the evidence for each conclusion, and what is uncertain or assumed?

## The eight site-assessment factors

1. Terrain / Topography
2. Illumination / Solar Access
3. Thermal Environment
4. Building / Construction Materials
5. Solar-Energy Materials / Resources
6. Dust Environment
7. Water Resources
8. Radiation Environment

Factor names and definitions follow the selected framework (Wang et al., 2026, see References). These factors support an environmental site assessment. They are not a complete 20-year engineering model.

## Data sources

| Source | Intended use |
|---|---|
| **LOLA** | Elevation, DEM, slope and terrain; input to illumination calculations |
| **LROC** | High-resolution imagery, terrain context and hazards |
| **Diviner** | Surface thermal environment |
| **LRO SPICE kernels** | Sun and spacecraft geometry for illumination (geometry inputs, not ready-made maps) |
| **USGS Unified Geologic Map of the Moon** | Regional geological context (1:5,000,000 scale) |
| **LEND** | Neutron and hydrogen-related indicators |
| **Mini-RF** | Radar scattering properties, where coverage exists |
| **CRaTER** | Orbital radiation environment |
| **Others** | LAMP, GRAIL, Chandrayaan-1 M³, Lunar Sample Atlas (analogues), Moon Trek, ODE and NASA PDS for discovery and documentation |
| **Engineering sources** | NASA ECLSS and NASA Technical Reports Server for settlement-system parameters, labelled as analogues, not Gambart measurements |

Official links for each source are listed in the Data Analysis Handbook.

## Workflow

Datasets are processed **one at a time**, in this order: LOLA, LROC, Diviner, SPICE with LOLA terrain, geology, LEND, Mini-RF, CRaTER, then any other supplied data. For each dataset:

1. **Identify** the files and their real formats and processing levels.
2. **Extract metadata**: product ID, version, resolution, coverage, CRS, units, flags, caveats.
3. **Verify coverage** of the exact reference point and the coordinate convention.
4. **Inspect** headers, dimensions, values, fill values and flags.
5. **Assess quality**: missingness, invalid values, gaps, suspicious values.
6. **Clean** into a separate copy with a reproducible script, leaving raw files unchanged.
7. **Explore**: justified statistics, plots and maps with units, source and coverage.
8. **Interpret** what the data can and cannot say at Gambart.
9. **Formulate** a mathematical problem only when a valid one exists.
10. **Apply and validate** numerical methods, recording parameters, convergence, errors and limits.
11. **Checkpoint**: save outputs, update the inventory and data-gap register, then move on.

### Numerical methods

Methods are chosen only when they solve a real problem. Candidates include linear systems (Gaussian elimination, LU, Cholesky, Jacobi, Gauss-Seidel, SOR), eigenvalue methods (power, inverse power, QR, Jacobi rotations, Givens), root finding (bisection, fixed point, Newton-Raphson), interpolation (Lagrange, Newton divided differences), numerical integration (rectangle, trapezoidal, Simpson) and ODE solvers (Euler, RK4).

### 20-year settlement model

After the site evidence is understood, a separate systems model tracks resources with stock balances of the form `S(t + Δt) = S(t) + (production + imports + recycling − consumption − losses) × Δt`. It covers water, oxygen and atmosphere, energy, food, waste and recycling, thermal control, maintenance and spare parts, crew health, communications and reserves, at the three milestones. Scenarios include energy shortfall, extended darkness, water shortage, reduced recycling, resupply delay, equipment failure, food shortfall, population change and combined stress, with sensitivity tests on every assumption.

## Repository structure

```
gambart-lunar-settlement/
├── 00_Project_Docs/        # handbook, Colab guide, site-selection papers, references
├── 01_Raw_Data/            # LOLA, LROC, Diviner, SPICE, CRaTER, LEND, Mini_RF, Other_Sources
├── 02_Metadata_Inventory/
├── 03_Cleaned_Data/
├── 04_Notebooks/
├── 05_Analysis_Outputs/
├── 06_Figures_Maps/
├── 07_Factor_Reports/
├── 08_Code/
├── 09_Uncertainty_Validation/
├── 10_Logs/
└── README.md
```

Raw files keep their original names and product identifiers. Large raw datasets should stay in Google Drive (or Git LFS) and out of normal Git history, so add `01_Raw_Data/` to `.gitignore` and keep only the inventory and metadata in the repository.

## Deliverables

| | Deliverable |
|---|---|
| A | Master dataset inventory |
| B | Coordinate and coverage report |
| C | Raw data package with labels, metadata and source URLs |
| D | Cleaned data package with scripts and logs |
| E | Exploratory analysis package |
| F | Eight factor reports |
| G | Data-gap register |
| H | Algorithm opportunity matrix |
| I | Reproducible code with environment information |
| J | Validation and uncertainty report |
| K | Executive summary |

## Getting started

The computational work runs in **Google Colab** with the project folder in Google Drive. The *Colab First-Time Handoff Guide* in `00_Project_Docs/` walks a beginner through setup (mounting Drive, checking the environment, creating the folder structure) and the dataset-by-dataset routine. Start with the standard CPU runtime and install packages only when a dataset needs them.

## Scientific integrity rules

- Every number needs a source, units, resolution or coverage, quality or uncertainty, and an evidence class: direct local measurement, regional or global product, analogue, engineering estimate, model result, assumption, or unknown.
- Missing or unavailable metadata is reported as unknown and never invented.
- No claim of accessible or extractable water ice at Gambart without direct, appropriate evidence. LEND, radar and polar results are not proof.
- Apollo samples are analogues, not Gambart samples. Orbital temperature and CRaTER measurements are not habitat temperature or crew dose.
- No suitability score without justified criteria, normalisation, weights and uncertainty.
- A plot is not a conclusion: say what it shows and what it cannot.

## References

- Wang, S., Li, P., Wang, X., Luo, L., & Shi, X. (2026). Where shall we live on the Moon? Multi-factor site selection and scenario-based planning for permanent lunar habitats. *Acta Astronautica*, 238(A), 804–824. https://doi.org/10.1016/j.actaastro.2025.09.066
- Chen et al. (2025). A comprehensive geological engineering site selection for lunar research station and base on a global scale. *Engineering Geology*. https://doi.org/10.1016/j.enggeo.2025.108225

The first paper supports studying this region. It does not prove that the exact reference point is the best or a safe construction site.

## Team

Developed by **Amoria Naila** and the project team. Add contributors here.

## License

MIT (suggested). Add a `LICENSE` file if you choose this.
