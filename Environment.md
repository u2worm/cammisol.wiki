# Environment models

Models in the `environment` subproject consists in features defining the shape
of the soil simulated by the Cammisol model, and C/N/P compartments.

//TODO: Describe POM and DAM

The generic structure of the soil is as follows:

![Cammisol grid](/u2worm/cammisol/wiki/images/grid.png)

- Black particles represent `PoreParticles`, that contain the soil solution and
  microorganisms.
- Green particles represent `OrganicParticles`, that contain coarse organic
  matter decomposable but not assimilable by microorganisms.
- Yellow particles represent `MineralParticles`, with which chemical compounds
  contained in the soil solution can be associated (not yet implemented).

# Experiments

- File: [models/cammisol/environment/grid.gaml](https://github.com/u2worm/cammisol/blob/cammisol/Cammisol/models/cammisol/environment/grid.gaml)
- Experiment: `cammisol_environment`

## `cammisol_environment`

This experiment can be used to monitor the shape of the environment, and the
initial repartition of C/N/P among the POM and the DAM.

### _Experiment_ parameters

| Parameter | Description |
|-----------|-------------|
| `Legend`  | Draws the legend of the grid |

### _Grid_ parameters

| Parameter | Description |
|-----------|-------------|
| `Soil size` | Length of the side of the square surface of soil represented by the grid (e.g. `1#m`, `2#cm`). The volume of soil represented by the model is thus equal to `Soil size ^ 3`. |
| `Grid size` | Number of cells on the side of the square grid representing the soil surface. This has **no** influence on the soil surface. For example, if `Soil size` equals `1#cm` and `Grid size` is `10`, then the grid contains `10*10=100` cells, each with a surface of `1#cm2/100 = 0.01#cm2`. |
| `Organic particle rate` | Rate of `OrganicParticles` in the grid. |
| `Mineral particle rate` | Rate of `MineralParticles` in the grid. |
| `Bulk density` | Solid matter weight by volume of dry sol. |

The grid is randomly built so that the probability of each cell to be an
`OrganicParticle` or a `Mineral Particle` is equal to the corresponding rates, and
the probability to be a `Pore particle` is thus `1 - Organic particle rate -
Mineral particle rate`.

### _POM_ parameters

| Parameter | Description | Unit |
|-----------|-------------|------|
| `C concentration in POM` | Initial concentration of C in the particular organic matter. | Weight of C by weight of dry soil. |
| `N concentration in POM` | Initial concentration of N in the particular organic matter. | Weight of N by weight of dry soil. |
| `P concentration in POM` | Initial concentration of P in the particular organic matter. | Weight of P by weight of dry soil. |
| `Rate of labile OM in POM`| Rate of OM that is considered as labile OM to initialise the POM. The rest is considered as recalcitrant OM. ||

Each `PoreParticle` contains an initially empty `DAM`. Each `PoreParticle` also
embeds an initially empty `OrganicParticle`, that might contain necromass and
residual POM. The total quantities of C/N/P in the POM can be easily computed as
`soil volume * bulk density * C/N/P concentration in POM`. Those quantities are
then equally distributed among all `OrganicParticles`, except `OrganicParticles`
embedded in `PoreParticles`. More precisely, a rate of `labile_rate` is added to
each `C/N/P_labile` section of `OrganicParticles`, and the rest is added to
`C/N/P_recalcitrant`.

### _DAM_ parameters

| Parameter | Description | Unit |
|-----------|-------------|------|
| `C concentration in DOM` | Initial concentration of C in the dissolved organic matter. | Weight of C by weight of dry soil. |
| `N concentration in DOM` | Initial concentration of N in the dissolved organic matter. | Weight of N by weight of dry soil. |
| `P concentration in DOM` | Initial concentration of P in the dissolved organic matter. | Weight of P by weight of dry soil. |
| `N concentration in DIM` | Initial concentration of N in the dissolved inorganic matter. | Weight of N by weight of dry soil. |
| `P concentration in DIM` | Initial concentration of P in the dissolved inorganic matter. | Weight of P by weight of dry soil. |

`DOMs` and `DIMs` in each `DAM` are initialised similarly to `OrganicParticles`,
from the provided concentrations.

### Default outputs

#### Grid
![Grid](/u2worm/cammisol/wiki/images/grid.png)

#### C compartments
![C compartments](/u2worm/cammisol/wiki/images/C_compartments.png)

#### N compartments
![N compartments](/u2worm/cammisol/wiki/images/N_compartments.png)

#### P compartments
![P compartments](/u2worm/cammisol/wiki/images/P_compartments.png)
