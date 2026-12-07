# Fork Pre-check Report: `PASS`

- **Branch:** `cloud-precheck/pr1050-positive-control-v3`
- **Head SHA:** `5811b7f3dc58ef1c1fa9cb169d339e52b704f31c`
- **Merge base (`upstream/main`):** `be918c2705f6`
- **gate.py exit:** `0` | **precheck.py exit:** `0`

## Source rules (`tools/gates/gate.py`)
```text
| Gate | Result |
| --- | --- |
| G1 Paths | Pass |
| G2 Generated annotations | Pass |
| G3 Forbidden constructs | Pass |
| G4 Stand-in types | Pass |
| G5 Comments | Pass |
| G6 One item | Pass |
| G7 One definition | Pass |
| G8 Address names | Pass |
```

## VC++ 7.1 byte-match (`tools/local_check/precheck.py --backend host`)
```text
Gate: pass
Units: 14 affected by 2 changed source file(s); Boat route: wide
  MISMATCH               src/unk/O00137510.cpp 0x137510  (MISSING -> MISSING)
  PASS (gained)          src/unk/O00137510.cpp 0x137520 ?Is_Fog_Allowed@DX8Caps@@QBE_NXZ (MISSING -> MATCH)
  MISMATCH               src/unk/O00137510.cpp 0x137530  (MISSING -> MISSING)
Gained 1; lost credit 0, proof 0, verified 0; new compile errors 0; new source gates 0
PASS: no regression against the base.
```
