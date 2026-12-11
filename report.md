# Fork Pre-check Report: `FAIL`

- **Branch:** `cod/path-flight-distance-diag`
- **Head SHA:** `f224072e01b7d1e5b75ebfe70b04d3a50f6a2950`
- **Merge base (`upstream/main`):** `3362fc209c69`
- **gate.py exit:** `1` | **precheck.py exit:** `1` | **judge diff exit:** `0`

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
ed by 1 changed source file(s); Boat route: compile
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3638ba ?hasPortalNode@Path@@QAE_NXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3638fd ?updateLastNode@Path@@QAEXPBVCoord3D@@@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363930  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363a78 ?skipNonPortalNodes@Path@@QAEXXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363aa8 ?GetNextPortalID@Path@@QAEHXZ (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363ad7  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363b24 ?SetLastNodePortal@Path@@QAEXH@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363b4b  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363bc7  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363c71 ?approxDistance2D@@YANPBVCoord3D@@0@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363cf3 ?distance2D@@YANPBVCoord3D@@0@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363d20  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363d74  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363dc8 ??0Path@@QAE@XZ (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363df9 ?PeekPastClimbPortal@Path@@QAEPAVCoord3D@@PAV2@@Z (MISNAMED -> MISNAMED)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363ec0 ?computeFlightDistToGoal@Path@@QAEMPBVCoord3D@@AAV2@@Z (MISSING -> PARTIAL)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x363fa4  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3641ae ?computeSegmentCount@Path@@QAEHMM@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3641f2  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36426e  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36429b  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3642df  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364521  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364551  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3649b1  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364a37  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364a60  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364a89 ??1Path@@QAE@XZ (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x364aa2  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x365309  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x365b8a  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x365df0 ?SpliceAndPrepend@Path@@QAEXPAV1@@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x365e98  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3661fc  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3664f4 ?setZone@PathfindCell@@QAEXF@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366500 ?setLayer@PathfindCell@@QAE_NH@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36652d ?setConnectLayer@PathfindCell@@QAE_NH@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36655a  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366561 ?init@PathfindLayer@@QAE_NHH@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36658b ?init@PathfindLayer@@QAE_NPAVPolygonTrigger@@H@Z (PARTIAL -> PARTIAL)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3665bb ?AddArea@PathfindLayer@@QAEXPAX@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3665cb ?DoBoundsOverlap@PathfindLayer@@QAE_NPBUIRegion2D@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366626 ?getCell@PathfindLayer@@QAEPAVPathfindCell@@HH@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36666b ?isInUse@PathfindLayer@@QAE_NXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36667b ?setZone@PathfindLayer@@QAEXH@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3666c6 ??0PathfindLayer@@QAE@XZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3666fd ?xfer@PathfindLayer@@QAEXPAVXfer@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x3667d4 ?releaseCells@PathfindLayer@@QAEXXZ (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x36683d  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366ae3  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366b30 ?isPointInAreas@PathfindLayer@@QAE_NPBVCoord3D@@@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366b77  (MISSING -> MISSING)
  MISMATCH               src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366cea  (MISSING -> MISSING)
  PASS                   src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp 0x366dec ?reset@PathfindLayer@@QAEXXZ (MATCH -> MATCH)
Gained 0; lost credit 0, proof 0, verified 0; new compile errors 0; new source gates 0
  - src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp at 0x363ec0: MISSING to PARTIAL.
REGRESSION: partial-body
Tip: inspect exact byte/asm diffs locally before pushing (e.g. judge.py --diff HEAD src/Code/GameEngine/Source/GameLogic/Pathfinder/pathfinder_path.cpp).
```

## Exact target byte / asm diff
```text
--- retail 0x363ec0 (228 bytes)   +++ compiled ?computeFlightDistToGoal@Path@@QAEMPBVCoord3D@@AAV2@@Z (236 bytes); relocations zeroed in compiled
--- retail
+++ compiled
@@ -7,9 +7,9 @@
     e: jne    0x2c
    10: mov    eax,DWORD PTR [ebp+0xc]
-   13: fld    DWORD PTR ds:0xbbaeac
+   13: fld    DWORD PTR ds:0x0
    19: movss  DWORD PTR [eax],xmm0
    1d: movss  DWORD PTR [eax+0x4],xmm0
    22: movss  DWORD PTR [eax+0x8],xmm0
-   27: jmp    0xe0
+   27: jmp    0xe8
    2c: push   ebx
    2d: mov    ebx,DWORD PTR [eax+0x8]
@@ -23,5 +23,5 @@
    3b: movss  DWORD PTR [ebp-0x8],xmm0
    40: mov    BYTE PTR [ebp-0x1],0x1
-   44: jmp    0xd2
+   44: jmp    0xda
    49: cmp    BYTE PTR [ebp-0x1],0x0
    4d: je     0x58
@@ -33,35 +33,37 @@
    58: mov    ecx,DWORD PTR [ebp+0x8]
    5b: movss  xmm0,DWORD PTR [ebx+0xc]
-   60: subss  xmm0,DWORD PTR [ecx]
-   64: movss  DWORD PTR [ebp-0x18],xmm0
-   69: movss  xmm0,DWORD PTR [ebx+0x10]
-   6e: subss  xmm0,DWORD PTR [ecx+0x4]
-   73: movss  DWORD PTR [ebp-0x14],xmm0
-   78: movss  xmm0,DWORD PTR [ebx+0xc]
-   7d: subss  xmm0,DWORD PTR [eax+0xc]
-   82: movss  DWORD PTR [ebp-0x10],xmm0
-   87: movss  xmm0,DWORD PTR [ebx+0x10]
-   8c: subss  xmm0,DWORD PTR [eax+0x10]
-   91: lea    ecx,[ebp-0x10]
-   94: movss  DWORD PTR [ebp-0xc],xmm0
-   99: call   0xffc9f8ca
-   9e: movss  xmm0,DWORD PTR [ebp-0xc]
-   a3: movss  xmm1,DWORD PTR [ebp-0x10]
-   a8: mulss  xmm0,DWORD PTR [ebp-0x14]
-   ad: mulss  xmm1,DWORD PTR [ebp-0x18]
-   b2: addss  xmm0,xmm1
-   b6: comiss xmm0,DWORD PTR ds:0xbbaeac
-   bd: jb     0xcd
-   bf: addss  xmm0,DWORD PTR [ebp-0x8]
-   c4: movss  DWORD PTR [ebp-0x8],xmm0
-   c9: mov    BYTE PTR [ebp-0x1],0x0
-   cd: mov    eax,ebx
-   cf: mov    ebx,DWORD PTR [ebx+0x8]
-   d2: test   ebx,ebx
-   d4: jne    0x49
-   da: fld    DWORD PTR [ebp-0x8]
-   dd: pop    edi
-   de: pop    esi
-   df: pop    ebx
-   e0: leave
-   e1: ret    0x8
+   60: movss  xmm1,DWORD PTR [ecx]
+   64: movss  xmm2,DWORD PTR [ecx+0x4]
+   69: subss  xmm0,xmm1
+   6d: movss  DWORD PTR [ebp-0x18],xmm0
+   72: movss  xmm0,DWORD PTR [ebx+0x10]
+   77: subss  xmm0,xmm2
+   7b: movss  DWORD PTR [ebp-0x14],xmm0
+   80: movss  xmm0,DWORD PTR [ebx+0xc]
+   85: subss  xmm0,DWORD PTR [eax+0xc]
+   8a: movss  DWORD PTR [ebp-0x10],xmm0
+   8f: movss  xmm0,DWORD PTR [ebx+0x10]
+   94: subss  xmm0,DWORD PTR [eax+0x10]
+   99: lea    ecx,[ebp-0x10]
+   9c: movss  DWORD PTR [ebp-0xc],xmm0
+   a1: call   0xa6
+   a6: movss  xmm0,DWORD PTR [ebp-0xc]
+   ab: movss  xmm1,DWORD PTR [ebp-0x10]
+   b0: mulss  xmm0,DWORD PTR [ebp-0x14]
+   b5: mulss  xmm1,DWORD PTR [ebp-0x18]
+   ba: addss  xmm0,xmm1
+   be: comiss xmm0,DWORD PTR ds:0x0
+   c5: jb     0xd5
+   c7: addss  xmm0,DWORD PTR [ebp-0x8]
+   cc: movss  DWORD PTR [ebp-0x8],xmm0
+   d1: mov    BYTE PTR [ebp-0x1],0x0
+   d5: mov    eax,ebx
+   d7: mov    ebx,DWORD PTR [ebx+0x8]
+   da: test   ebx,ebx
+   dc: jne    0x49
+   e2: fld    DWORD PTR [ebp-0x8]
+   e5: pop    edi
+   e6: pop    esi
+   e7: pop    ebx
+   e8: leave
+   e9: ret    0x8
```
