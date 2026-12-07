# Fork Pre-check Report: `FAIL`

- **Branch:** `cloud-precheck/pr1120-layout-v2`
- **Head SHA:** `70fcdee9641e9f635574df73697b4234de4c4e05`
- **Merge base (`upstream/main`):** `1a49dc105d31`
- **gate.py exit:** `0` | **precheck.py exit:** `1`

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
Units: 1 affected by 1 changed source file(s); Boat route: compile
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcae28 ?buildFieldParse@W3DSupplyDrawModuleData@@SAXAAVMultiIniFieldParse@@@Z (MATCH -> MATCH)
  MISMATCH               src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcae43 ??0W3DSupplyDraw@@QAE@PAVThing@@PBVModuleData@@@Z (MISSING -> PARTIAL)
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcae7b ?getModuleNameKey@W3DSupplyDraw@@UBE?AW4NameKeyType@@XZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcaec0 ?GetSnapshotName@W3DSupplyDraw@@MBEPBDXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcaedf ?xfer@W3DSupplyDraw@@MAEXPAVXfer@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcaf17 ??0W3DSupplyDrawModuleData@@QAE@XZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp 0xcaf30 ??1W3DSupplyDrawModuleData@@UAE@XZ (MATCH -> MATCH)
Gained 0; lost credit 0, proof 0, verified 0; new compile errors 0; new source gates 0
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp at 0xcaf6e `??_GW3DSupplyDraw@@MAEPAXI@Z`: emitted function MISNAMED (expected row mismatch vs retail).
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?reactToGeometryChange@W3DScriptedModelDraw@@UAEXXZ`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?getLaserDrawInterface@DrawModule@@UAEPAVLaserDrawInterface@@XZ`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?getDebrisDrawInterface@DrawModule@@UBEPBVDebrisDrawInterface@@XZ`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?getRopeDrawInterface@DrawModule@@UAEPAVRopeDrawInterface@@XZ`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?vslot60@DrawModule@@UAE_NXZ`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?vslot47@W3DScriptedModelDraw@@UAE_NPAHPAX@Z`.
  - src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp: unexpected emitted code symbol `?getDebrisDrawInterface@DrawModule@@UAEPAVDebrisDrawInterface@@XZ`.
REGRESSION: emitted-row, partial-body, unexpected-code
Tip: inspect exact byte/asm diffs locally before pushing (e.g. judge.py --diff HEAD src/Code/GameEngineDevice/Source/W3DDevice/GameClient/Drawable/Draw/W3DSupplyDraw.cpp).
```
