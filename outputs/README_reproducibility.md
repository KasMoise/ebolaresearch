# Reproducibility guide - Ebola BVD 2026 notebook (v4)

## Environment
- Python: see `env_v4.txt` for the exact `pip freeze` snapshot.
- Random seed: `CFG.SEED = 42` (set in Cell 2, used throughout).
- Platform: recorded in the header of `env_{version_tag}.txt`.

## Data
- Source: `INRB-UMIE/BDBV2026-Data` GitHub release
  (tag recorded in `metadata_v4.json` -> `provenance.release`).
- SHA-256 of every input file: see `hashes_{version_tag}.json`.

## Execution order
Run cells 1 -> 26b in order. The notebook is designed to fail
loudly if any of the following invariants are violated:
- `data_audit_v4.csv` must contain no unreconciled negative diff.
- `leakage_audit_v4.csv` must have `leak_flag == False` everywhere.
- Paired comparisons must report `n_significant = 0` on 6 origins.

## Expected artefacts
See `metadata_v4.json` -> `reproducibility.expected_artefacts`.
Every artefact listed is hashed in `hashes_v4.json`.

## Known limitations (see Cell 26 caveats)
- Six evaluation origins per horizon -> exploratory inference only.
- National vs zonal death offset of +493 (12.68% of zonal total at
  2026-10-11) documented, not corrected.
- The strict hybrid model is NOT evaluable in this window;
  `hybrid_fallback` is the reported operational proxy.
- Alerts use exact binomial CIs, not bootstrap; still exploratory.
