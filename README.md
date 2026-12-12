# TRAPPIST-1-inspired resonant chain: linear proof companion

Version 2.0.0 accompanies Will Strinz's proposed revision of [Hexagon 2612.00102](https://hexagonmath.org/2612.00102v1). It covers a connected family of relative periodic orbits and reduced linear stability for planet-d mass ratios from 0.000013063 to 0.000013083, with all other model parameters fixed. It also checks a parameter bracket for an inertial orbit closing after 27 relative returns.

This is a result in a specified conservative ADM first post-Newtonian model. It does not establish stability of the observed system or nonlinear stability.

## Replay

Download the [v2 companion ZIP](./TRAPPIST-Mass-Range-v2-Companion.zip), verify it against [SHA256SUMS](./SHA256SUMS), and extract it into an empty folder. Follow START-HERE.md and V2-NUMERICAL-REPLAY.md inside the archive. Run `python -B replay-v2.py` from the extracted top-level folder with normal Python assertions enabled.

The clean Windows replay verified 3,315 manifest entries, 134 supplemental inputs, all eight mass cells and seven joins, and 190 selected derivative bounds. It verifies deductions from archived enclosures, not a fresh integration of the whole family. The archived fresh comparison is one planar panel at one mass; four historical source pins were not regenerated.

The earlier one-parameter-point companion remains available at [v1.0.1](https://github.com/wstrinz/trappist-1-linear-companion/tree/v1.0.1) and [Zenodo v1.0.1](https://doi.org/10.5281/zenodo.24704956). Cite the version-specific record for the companion used.
