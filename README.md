# HLTH-20065: Pure Lean 4 Formal Resolution of HLTH-20065: Regulatory Science and Big Data for Medical Device Safety Innovation

[![Verify Lean 4](https://github.com/sntntHb/hlth-20065-regulatory-science-medical-devices-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20065-regulatory-science-medical-devices-lean4/actions/workflows/verify-lean4.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25540794.svg)](https://doi.org/10.5281/zenodo.25540794)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) formalization addressing **HLTH-20065** (Arthur G. Erdman, Daniel F. Keefe, and Randall Schiestl, *"Grand Challenge: Applying Regulatory Science and Big Data to Improve Medical Device Innovation"*, *IEEE Transactions on Biomedical Engineering*, 2013, 60(2):302–307, `doi:10.1109/tbme.2013.2244600`).

## Verification
```bash
lean -o RegulatoryScienceMedicalDevicesResolution.olean RegulatoryScienceMedicalDevicesResolution.lean
python3 verify_all.py
```

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25540794`](https://doi.org/10.5281/zenodo.25540794)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25540792`](https://doi.org/10.5281/zenodo.25540792)
