# Fork Pre-check Report: `FAIL`

- **Branch:** `cloud-precheck/pr937-resolved`
- **Head SHA:** `dd5c6e994116bcb89e0814621f6c12e1062e041c`
- **Merge base (`upstream/main`):** `774740dccf0e`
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
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x458279 ?setPositions@BridgeScaffoldBehavior@@UAEXPBVCoord3D@@00@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x45829e ?setMotion@BridgeScaffoldBehavior@@UAEXW4ScaffoldTargetMotion@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x4582cb ?reverseMotion@BridgeScaffoldBehavior@@UAEXXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x4582f3 ?getBridgeScaffoldBehaviorInterfaceFromObject@BridgeScaffoldBehavior@@SAPAVBridgeScaffoldBehaviorInterface@@PAVObject@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x45831c ??0BridgeScaffoldBehavior@@QAE@PAVThing@@PBVModuleData@@@Z (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x4583a9 ?GetSnapshotName@BridgeScaffoldBehavior@@MBEPBDXZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x4583bd ?getModuleNameKey@BridgeScaffoldBehavior@@UBE?AW4NameKeyType@@XZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x458422 ?update@BridgeScaffoldBehavior@@UAE?AW4UpdateSleepTime@@XZ (MATCH -> MATCH)
  PASS                   src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp 0x458638 ?xfer@BridgeScaffoldBehavior@@MAEXPAVXfer@@@Z (MATCH -> MATCH)
Gained 0; lost credit 0, proof 0, verified 0; new compile errors 0; new source gates 0
  - src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp at 0x458402 `??1BridgeScaffoldBehavior@@UAE@XZ`: emitted function UNVERIFIED_RELOCATION (expected row mismatch vs retail).
  - src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp: unexpected emitted code symbol `??_GBridgeScaffoldBehavior@@UAEPAXI@Z`.
  - src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp: unexpected emitted code symbol `??1BehaviorModule@@MAE@XZ`.
  - src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp: unexpected emitted code symbol `??_GBehaviorModule@@MAEPAXI@Z`.
REGRESSION: emitted-row, unexpected-code
Tip: inspect exact byte/asm diffs locally before pushing (e.g. judge.py --diff HEAD src/Code/GameEngine/Source/GameLogic/Object/Behavior/BridgeScaffoldBehavior.cpp).
```
