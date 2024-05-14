# Environment models

Models in the `environment` subproject consists in features defining the shape
of the soil simulated by the Cammisol model.

The generic structure of the soil is as follows:

![Cammisol grid](/u2worm/cammisol/wiki/images/grid.png)

- Black particles represent `PoreParticles`, that contain the soil solution and
  microorganisms.
- Green particles represent `OrganicParticles`, that contain coarse organic
  matter decomposable but not assimilable by microorganisms.
- Yellow particles represent `MineralParticles`, on which chemical compounds
  contained in the soil solution can adsorb (not yet implemented).
