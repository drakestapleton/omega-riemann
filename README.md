# omega-riemann

**Riemann Hypothesis — Jensen Polynomials & de Bruijn–Newman Collider**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking Riemann Hypothesis criteria via high-shift Jensen polynomials (d=4,5,6) and de Bruijn–Newman constant bounds.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **Riemann Hypothesis — Jensen Polynomials & de Bruijn–Newman Collider** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 2
- **Live Zenodo Publications:** 2
- **Lean 4 Proof Files (`.lean`):** 2
- **Pure Seeded `OM-2` Source Files (`.om`):** 6
- **Tracked Archive Files:** 31

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `riemann_jensen_d4_d5_d6_high_shift_cert` | `paper/riemann_jensen_d4_d5_d6_high_shift_cert.omp` | [10.5281/zenodo.24737816](https://zenodo.org/records/24737816) |
doi=10.5281/zenodo.24737816
url=https://zenodo.org/records/24737816
| `riemann_jensen_debruijn_newman_collider` | `paper/riemann_jensen_debruijn_newman_collider.omp` | [10.5281/zenodo.24736758](https://zenodo.org/records/24736758) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
