# emle-kemp-6nb
Supporting data for "Machine learned potentials with electrostatic embedding accurately capture Kemp eliminase reactivity" 

# EMLE Kemp Elminase 6-Nitrobenzoxazole Paper

Supporting data for [**""Machine learned potentials with electrostatic embedding accurately capture Kemp eliminase reactivity**](https://www.biorxiv.org/content/10.64898/2026.09.14.751485v1.full).

---

## Directory Structure


### `models/`
ML models trained. Includes:
- `emle_kemp_6nb.mat`: EMLE model for the Kemp Elminase with 6-Nitrobenzoxazole systems
- `mace_kemp_6nb.model`: MACE model for the Kemp Elminase with 6-Nitrobenzoxazole systems
Each enzyme directory contains simulation files for each system. Includes:

- `parm7`: AMBER topology file  
- `rst7`: relaxed structure of the initial Umbrella Sampling window
- `in`: example `sander` input file for Umbrella Sampling  
- `RST`: example restraint file with Umbrella Sampling bias

---
