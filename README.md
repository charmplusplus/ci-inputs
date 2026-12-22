# ci-inputs

Fixed input files for the continuous-integration runs of
[charmplusplus/charm](https://github.com/charmplusplus/charm). A workflow
downloads a file by a URL that names a commit of this repository and checks
the file's SHA-256, so a run does not depend on the site the file came from.

Files here do not change. To use a different input, add a new file.

| file | what | source | downloaded | SHA-256 |
|---|---|---|---|---|
| `namd/apoa1.tar.gz` | NAMD ApoA1 benchmark input (92,224 atoms): `apoa1.namd`, `apoa1.pdb`, `apoa1.psf` and two CHARMM22 parameter files | https://www.ks.uiuc.edu/Research/namd/utilities/apoa1.tar.gz | 2026-12-22 | `fe30322cc94d93dff6c4e517d28584c48d0d0a1a7b23e2cd74cdb36d03863b22` |

The ApoA1 input is distributed by the NAMD developers (Theoretical and
Computational Biophysics Group, University of Illinois Urbana-Champaign) at
https://www.ks.uiuc.edu/Research/namd/utilities/ and is copied here unchanged.
