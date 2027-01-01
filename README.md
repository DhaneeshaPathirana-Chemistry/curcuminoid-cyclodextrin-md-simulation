# Comparative Inclusion Complexation of Curcumin and Bisdemethoxycurcumin with β-Cyclodextrin and Sulfobutyl Ether β-Cyclodextrin

**Molecular Docking | Molecular Dynamics | Multiple-Trajectory MM-PBSA**

![Status](https://img.shields.io/badge/Research-Ongoing-blue)
![GROMACS](https://img.shields.io/badge/GROMACS-2023.3-blue)
![MD](https://img.shields.io/badge/Revised_MD-300_ns-success)
![MM-PBSA](https://img.shields.io/badge/MM--PBSA-Completed-success)

## Project Overview

This independent computational chemistry project investigates the inclusion complexation of two naturally occurring curcuminoids with native and chemically modified cyclodextrins.

**Guests:** Curcumin (CUR) and Bisdemethoxycurcumin (BDMC)  
**Hosts:** β-Cyclodextrin (β-CD) and Sulfobutyl ether β-cyclodextrin (SBE-β-CD)

| # | Host–guest system | Short name |
|---|---|---|
| 1 | Curcumin + β-CD | `cur_bcd` |
| 2 | Curcumin + SBE-β-CD | `cur_sbe_bcd` |
| 3 | Bisdemethoxycurcumin + β-CD | `bdmc_bcd` |
| 4 | Bisdemethoxycurcumin + SBE-β-CD | `bdmc_sbe_bcd` |

The project uses molecular docking, molecular dynamics (MD) simulations and MM-PBSA calculations to investigate binding orientations, structural stability, host–guest interactions and comparative binding energetics.

> **Latest research milestone:** The revised diketo CUR–β-CD workflow has successfully completed three separate 100 ns MD simulations and a multiple-trajectory MM-PBSA calculation. Structural and sampling-convergence assessments remain pending.

## Contents

- [Research Objectives](#research-objectives)
- [Research Progress](#research-progress)
- [Methodological Revision](#methodological-revision)
- [Computational Workflow](#computational-workflow)
- [Molecular Structure Preparation and Docking](#molecular-structure-preparation-and-docking)
- [Molecular Dynamics Simulations](#molecular-dynamics-simulations)
- [Multiple-Trajectory MM-PBSA](#multiple-trajectory-mm-pbsa)
- [Results](#results)
- [Troubleshooting](#troubleshooting)
- [Repository Structure](#repository-structure)
- [Software and Reproducibility](#software-and-reproducibility)
- [Future Directions](#future-directions)

---

## Research Objectives

1. Identify preferred binding orientations of CUR and BDMC within cyclodextrin cavities.
2. Characterize non-covalent host–guest interactions.
3. Assess structural stability during 100 ns MD simulations.
4. Estimate binding energetics using MM-PBSA.
5. Compare CUR and BDMC inclusion complexation behavior.
6. Investigate the influence of sulfobutyl ether modification on complexation.

## Research Progress

### Original workflow

| System | Docking | MD (100 ns) | Trajectory analysis | MM-PBSA |
|---|---|---|---|---|
| CUR + β-CD | ✅ | ✅ | Previously performed | ⚠️ Conversion failed |
| CUR + SBE-β-CD | ✅ | 🔄 Previously in progress | ⏳ | ⏳ |
| BDMC + β-CD | ✅ | ⏳ | ⏳ | ⏳ |
| BDMC + SBE-β-CD | ✅ | ⏳ | ⏳ | ⏳ |

The original workflow and results are retained. Statuses for the other three systems reflect the previous project documentation, not newly verified calculations.

### Revised workflow — diketo CUR–β-CD

| Stage | Status |
|---|---|
| Experimental β-CD structure extraction | ✅ Completed |
| Guest preparation and molecular docking | ✅ Completed |
| CHARMM-GUI system preparation | ✅ Completed |
| Energy minimization and equilibration | ✅ Completed |
| Complex MD | ✅ 100 ns |
| Free β-CD MD | ✅ 100 ns |
| Free CUR MD | ✅ 100 ns |
| PBC correction and topology compatibility checks | ✅ Completed |
| Multiple-trajectory MM-PBSA | ✅ Completed |
| Structural stability and convergence analysis | ⏳ Pending |
| Extension to remaining systems | ⏳ Planned |

---

## Methodological Revision

The original workflow employed SMILES-derived molecular structures. Although the CUR–β-CD MD workflow was completed, the subsequent MM-PBSA calculation encountered an error during GROMACS-to-AMBER topology conversion in ParmEd:

```text
ParameterError: Not all bond parameters found
```

This prevented completion of the original MM-PBSA calculation and motivated a reassessment of structure preparation and topology compatibility. The error alone does not establish that the SMILES-derived structure caused the failure.

The CUR–β-CD investigation was restarted using an experimental β-CD structure extracted from [PDB 3CGT](https://www.rcsb.org/structure/3CGT).

| Aspect | Original workflow | Revised workflow |
|---|---|---|
| β-CD structure | SMILES-derived | Experimental structure from 3CGT |
| Guest preparation | Original molecular modelling workflow | RDKit, MMFF94 and Meeko |
| Docking | Original four-system investigation | Revised diketo CUR–β-CD docking and sensitivity checks |
| System preparation | CHARMM-GUI | CHARMM-GUI with CHARMM carbohydrate and CGenFF parameters |
| MM-PBSA | Topology conversion failed | Multiple-trajectory calculation completed |
| Topology checks | Original troubleshooting | Atom mapping and parameter consistency checks |

The original research is preserved as a record of methodological development. The revised workflow is documented separately and has not yet been extended to the remaining three systems.

---

## Computational Workflow

```text
Experimental β-CD structure (PDB 3CGT) + diketo CUR
                         ↓
              Molecular structure preparation
                         ↓
              Molecular docking (AutoDock Vina)
                         ↓
              Docked pose selection
                         ↓
              CHARMM-GUI system preparation
                         ↓
              Energy minimization + equilibration
                         ↓
       ┌─────────────────┼─────────────────┐
       ↓                 ↓                 ↓
   CUR–β-CD          Free β-CD          Free CUR
   100 ns MD         100 ns MD          100 ns MD
       ↓                 ↓                 ↓
       └─────────────────┼─────────────────┘
                         ↓
              Trajectory PBC correction
                         ↓
              Topology compatibility checks
                         ↓
              Multiple-trajectory MM-PBSA
                         ↓
              Structural + convergence analysis (pending)
                         ↓
              Four-system comparative analysis (planned)
```

## Molecular Structure Preparation and Docking

| Component | Revised preparation |
|---|---|
| β-CD | Extracted from experimental crystal structure 3CGT; prepared and inspected |
| CUR | Diketo tautomer; RDKit conformational generation and MMFF94 optimization |
| Docking ligand | Meeko preparation |
| Docking engine | AutoDock Vina |

β-CD consists of seven α-D-glucopyranose units linked through α-(1→4) glycosidic bonds.

The revised docking workflow included grid and exhaustiveness sensitivity investigations, followed by pose inspection and selection for MD.

```text
Structure preparation → Docking inputs → Grid definition
        → Sensitivity checks → Pose selection → MD preparation
```

## Molecular Dynamics Simulations

### Force field and system preparation

| Component | Method |
|---|---|
| β-CD | CHARMM carbohydrate force field |
| CUR | CGenFF |
| Water | CHARMM-compatible TIP3P |
| System builder | CHARMM-GUI |
| MD engine | GROMACS 2023.3 |

```text
Solvated system → Energy minimization → NVT → NPT
                → 100 ns production MD → PBC correction
```

| System | Production duration | Status |
|---|---:|---|
| CUR–β-CD complex | 100 ns | ✅ |
| Free β-CD | 100 ns | ✅ |
| Free CUR | 100 ns | ✅ |
| **Combined sampling** | **300 ns** | **Completed** |

The three trajectories represent distinct physical systems, not three replicate simulations of the complex.

---

## Multiple-Trajectory MM-PBSA

The multiple-trajectory approach uses separately simulated configurations of the complex, free host and free guest.

```text
Complex trajectory ──→ Mean complex energy ──┐
Free β-CD trajectory ─→ Mean host energy ─────┼→ MM-PBSA estimate
Free CUR trajectory ──→ Mean guest energy ───┘
```

The estimate is calculated as the mean complex energy minus the mean host and guest energies, using molecular mechanics and continuum-solvation terms.

| Calculation parameter | Value |
|---|---|
| Software | gmx_MMPBSA 1.6.5 |
| Method | Multiple-trajectory MM-PBSA |
| Analysis window | 50–100 ns |
| Sampling interval | 500 ps |
| Snapshots per system | 101 |
| Total evaluated snapshots | 303 |
| Temperature | 298 K |
| PB ionic strength | 0.150 M |
| Atomic radii | mbondi2 |
| Entropy | Not included |
| Reported errors / warnings | 0 / 0 |

## Results

### Molecular docking — revised diketo CUR–β-CD

| System | Selected Vina score (kcal/mol) |
|---|---:|
| Diketo CUR–β-CD | −5.574 |

The docking score was used for pose selection; it is not an experimental binding free energy.

### MM-PBSA — revised diketo CUR–β-CD

| Energy contribution | Mean (kcal/mol) |
|---|---:|
| Van der Waals | −12.67 |
| Electrostatic | −5.67 |
| Polar solvation | +12.88 |
| Nonpolar solvation | −1.66 |
| Total gas-phase energy | −16.11 |
| Total solvation energy | +11.22 |
| **Total MM-PBSA energy** | **−4.89** |

**MM-PBSA estimate: −4.89 ± 3.33 kcal/mol** (mean ± software-reported propagated SEM).

Van der Waals and electrostatic terms contribute favorably, while polar solvation opposes association in the calculated energy balance. The gas-phase total also includes internal and 1–4 energy terms not individually listed above.

> **Interpretation and limitations:** The calculation is completed, but the selected sampling window, structural stability, convergence and time-correlated uncertainty require further assessment. Entropy is excluded, so the estimate is not a complete thermodynamic binding free energy or proof of favorable binding.

---

## Troubleshooting

| Issue | Investigation / outcome |
|---|---|
| Original missing bond parameters | Failure during ParmEd topology conversion; motivated workflow revision; exact root cause not established |
| Revised CUR hydrogen atom-order mismatch | Identified inconsistent ordering between complex-associated and free CUR |
| Topology compatibility | Compared atom types, charges, masses, connectivity, pairs, angles and dihedrals |
| Trajectory compatibility | Reordered free CUR coordinates and prepared matching MM-PBSA topology; preserved original files |
| Technical validation | Successful three-frame test followed by the 101-frame-per-system calculation |

```text
Identify mismatch → Establish atom mapping → Check parameters
        → Reorder analysis inputs → Technical test → Full calculation
```

The original topology conversion failure and the revised atom-ordering issue are distinct computational problems.

## Repository Structure

The existing research files are retained. The following revised directory is proposed; its contents will be added as documentation and files are organized.

```text
curcuminoid-cyclodextrin-md-simulation/
│
├── README.md
├── structures/                  # Original molecular structures
├── notebooks/                   # Original computational notebooks
├── scripts/                     # Original reusable scripts
├── results/                     # Original results and figures
├── docs/                        # Original documentation
│
└── revised_workflow/             # Planned addition
    ├── README.md
    ├── 01_structure_preparation/
    ├── 02_molecular_docking/
    ├── 03_system_preparation/
    ├── 04_md_simulations/
    ├── 05_trajectory_analysis/
    ├── 06_MM_PBSA/
    └── docs/
```

## Software and Reproducibility

| Tool | Application |
|---|---|
| Avogadro2, UCSF ChimeraX | Molecular modelling and inspection |
| AutoDock Tools, PyRx | Original docking preparation |
| RDKit, Meeko | Revised guest and docking preparation |
| AutoDock Vina | Molecular docking |
| CHARMM-GUI, CGenFF | System preparation and parameterization |
| GROMACS 2023.3 | MD and trajectory processing |
| ParmEd, AmberTools | Topology conversion and energy calculations |
| gmx_MMPBSA 1.6.5 | MM-PBSA |
| VMD, Python | Visualization and analysis |
| Google Colab, WSL Ubuntu 24.04, MobaXterm | Computational environments |

Reproducibility documentation includes or will incorporate input structures, docking configurations, MD parameters, notebooks, scripts, atom mappings, MM-PBSA inputs and outputs, and troubleshooting records. Large trajectories may be excluded due to storage limitations.

## Future Directions

- [ ] Revised trajectory analysis: RMSD, RMSF where applicable, radius of gyration, host–guest distances, contacts and hydrogen bonds.
- [ ] Assess cavity association, guest orientation and MM-PBSA convergence.
- [ ] Evaluate force field parameter quality and statistical uncertainty.
- [ ] Consider entropy contributions where appropriate.
- [ ] Extend the revised workflow to the remaining three systems.
- [ ] Complete comparative structural and energetic analysis.
- [ ] Prepare consolidated figures and summary tables.

---

## Author

**P. Dhaneesha Ranmini Pathirana**  
B.Sc. (Honours) in Chemistry  
University of Peradeniya, Sri Lanka

## Project Status

**Ongoing independent computational chemistry research.**

This repository documents both the original computational investigation and the revised experimental structure-based workflow, including completed calculations, methodological challenges and ongoing scientific validation.
