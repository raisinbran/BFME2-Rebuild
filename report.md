# Fork Pre-check Report: `FAIL`

- **Branch:** `cod/fork-precheck-auth-main-sync-20261210`
- **Head SHA:** `3a3889f2222fab4e062ebdabfb41f77d4b5133db`
- **Merge base (`upstream/main`):** `e3c67de1e31f`
- **gate.py exit:** `1` | **precheck.py exit:** `1`

## Source rules (`tools/gates/gate.py`)
```text
| Gate | Result |
| --- | --- |
| G1 Paths | Fail |
| G2 Generated annotations | Pass |
| G3 Forbidden constructs | Pass |
| G4 Stand-in types | Pass |
| G5 Comments | Pass |
| G6 One item | Pass |
| G7 One definition | Pass |
| G8 Address names | Pass |

- <code>.github/workflows/fork-precheck.yml:1</code> **G1** <span>This path is maintainer-owned or outside the eligible source and header roots. Keep this pull request in existing C/C++ source and eligible headers. Ask a maintainer for other changes.</span>
```

## VC++ 7.1 byte-match (`tools/local_check/precheck.py --backend host`)
```text
| Gate | Result |
| --- | --- |
| G1 Paths | Fail |
| G2 Generated annotations | Pass |
| G3 Forbidden constructs | Pass |
| G4 Stand-in types | Pass |
| G5 Comments | Pass |
| G6 One item | Pass |
| G7 One definition | Pass |
| G8 Address names | Pass |

- <code>.github/workflows/fork-precheck.yml:1</code> **G1** <span>This path is maintainer-owned or outside the eligible source and header roots. Keep this pull request in existing C/C++ source and eligible headers. Ask a maintainer for other changes.</span>

GATE FAIL: fix the source rules before spending a Boat run.
```
