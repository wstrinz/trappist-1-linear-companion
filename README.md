# TRAPPIST-1-inspired resonant chain: linear proof companion

Computational evidence for Will Strinz's *A certified linearly stable seven-planet resonant chain in a conservative first post-Newtonian model* ([ORCID](https://orcid.org/0009-0007-7682-8284)). For a citable archive of the original release, see [Zenodo v1.0.0](https://doi.org/10.5281/zenodo.24704750). Version 1.0.1 fixes the dependency list without modifying the numerical evidence or the runner.

The result concerns one collision-free relative periodic orbit in a specified conservative ADM 1PN model. Its winding numbers are 24:15:9:6:4:3:2 and the fixed-energy, fixed-angular-momentum reduced return has twelve planar and six vertical elliptic pairs of common Krein sign. It is not a fit to observed TRAPPIST-1, a full-GR or mass-family result, or a claim of nonlinear stability.

## Replay

Download [TRAPPIST-1-Linear-Companion-v1.0.1.zip](./TRAPPIST-1-Linear-Companion-v1.0.1.zip) and check its SHA-256 against [SHA256SUMS](./SHA256SUMS). Extract it into a fresh directory. From there, using an isolated Python 3.10 environment:

    python -m pip install -r requirements.txt
    python replay-linear.py ./replay-runs --verify-only
    python replay-linear.py ./replay-runs

Do not use Python's optimized mode. Once dependencies are installed, replay needs no network access. The first command invoking the runner checks file integrity only; the second verifies the inequalities and reductions from the pinned interval tapes. A successful complete replay reports **PASS combined linear certificate replay**. The exact archive was replayed on Windows in a fresh Python 3.10.6 virtual environment using only the pinned requirements in the archive.

The runner does not freshly regenerate every ODE enclosure. See the README inside the archive for the trust base and independent sample checks. Neither the nonlinear experiments nor unpublished research history are part of this companion.
