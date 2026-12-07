# Fork Pre-check Report: `FAIL`

- **Branch:** `cloud-precheck/pr1050-positive-control`
- **Head SHA:** `5811b7f3dc58ef1c1fa9cb169d339e52b704f31c`
- **Merge base (`upstream/main`):** `be918c2705f6`
- **gate.py exit:** `1` | **precheck.py exit:** `0`

## Source rules (`tools/gates/gate.py`)
```text
header.</span>
- <code>src/unk/O005C47A8.cpp:13</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005C78C9.cpp:12</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005D1F45.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005D50D8.cpp:13</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005D7E98.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005D896F.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005D91D2.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005E187A.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005E39F3.cpp:243</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005E704E.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005E8CF8.cpp:37</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005E92B1.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005EC09B.cpp:12</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005F8388.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O005F8E37.cpp:13</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O00665620.cpp:1</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
- <code>src/unk/O0073F895.cpp:9</code> **G6** <span>480 source files contain real changes beyond Draft include/use updates. The limit is 3. Keep this pull request to one item. Move every Draft includer to the permanent header.</span>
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
