# Dated Repository Artifacts and Verification

**Repository:** `FDmd233/strengthened-szeged-wiener-conjecture`

**Earliest complete artifact commit identified in this repository:** [`f4dd375f`](https://github.com/FDmd233/strengthened-szeged-wiener-conjecture/commit/f4dd375fbedc5153cc7aa13c8102f1c0f4eb3056)

**Artifact commit timestamp (UTC):** `2026-09-08T17:32:11Z`

**Verification workflow run:** [`34257517977`](https://github.com/FDmd233/strengthened-szeged-wiener-conjecture/actions/runs/34257517977)

The identified commit contains the complete manuscript source, a compiled PDF, the unpacked exact finite certificate, the fixed Graph Atlas input snapshots, and a downloadable certificate archive.

The run started on parent commit `7248d62d` and produced the linked artifact commit from the manuscript and certificate sources. In the same run, NetworkX 3.6.1 regenerated the fixed Atlas snapshots, their SHA256 digests were checked, the C++17 certificate was compiled and executed, and the manuscript was compiled with XeLaTeX. The workflow completed successfully.

The exact certificate reproduced the critical finite outputs, including

```text
F8 97
H9 681
G10 300311 min 20 bad 0
L5=10 pieces 12
L6=8 pieces 209
L7=11 pieces 3258
L8=14 pieces 48865
order8 nonspecial eta<=14 labelled_ext 65 L9_from_low=17
n10 105 min 20 bad 0
n11 160 min 23 bad 0
certificate verification: PASS
```

## Status note

This record documents a dated commit and a successful reproduction of the listed checks. It does not establish when the repository first became publicly accessible, mathematical priority, peer review, or external mathematical endorsement. The manuscript remains a proposed proof of Conjecture 5 of Bonamy, Knor, Lužar, Pinlou and Škrekovski (2017), submitted to MathDB for verification.
