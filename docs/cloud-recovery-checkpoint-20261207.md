# Recovery checkpoint — 2026-12-07

Pinned upstream main: `07d855ac82ef3a1edc517ef1f7732bdacb06c93a`. This record is fork-only; it is not an upstream change proposal.

## Published, regression-free recoveries

- #2059 MoveToGroupOrder::clone, RVA 0x00547A77, head 5ced3bcd261b90144a0fb817f7795ce27ca378fc. Full precheck and upstream source/admission/Boat/inline-virtual statuses green. Open, not merged. [Report](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47793477587/job/146541291937).
- #2061 Win32GameEngine::createThingFactory, RVA 0x00041D97, head b1e709a16bb90a83bfdeee7fd64a94bf6a7c1867. Full precheck green; upstream source/admission green, Boat outstanding. Open, not merged. [Report](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47796198561/job/146550434380).

## Existing verified PRs

Current-main prospective merge trees for #963, #1049, #1050 pass G1–G8 and full precheck with exact target gain and zero regressions, covering 1, 15 and 15 TUs respectively. #931 passes 47-unit full precheck; its uncredited COMDAT 0x0048B95F gains MATCH with exact 27-byte body and relocation MATCH in a separate focused judge. No existing PR branch changed. #1049 upstream rejection skipped compilation; #1050 and #931 have stale unavailable comparison statuses and current admission holds. #963 awaits Boat. See #2052 and [current-main retests](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47795575938), [emitted-row diagnostic](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47797501451).

## Candidate experiments — do not repeat without new evidence

[Wave 1](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47793477587), [wave 2](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47793861329), [wave 3](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47794243705), [wave 4](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47795245166), [wave 5](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47796198561): 16 jobs covering 11 distinct new targets. Two published, two further targets match but fail emitted-code rules:
- #2063: ParticleSystemManager::destroyParticleSystemByID (0x001F5B79) MATCH; destructor emission associates incorrectly or ambiguously with the low-confidence constructor-wrapper row 0x001F88A8. Investigate actual cleanup ownership at 0x0004CBC0; do not relabel the constructor as a destructor without proof.
- #2064: DelayedExperienceLevelGrantSystem::reset (0x00420B55) MATCH; unexpected list-clear and allocator emissions. Retail tail-jumps to the existing 39-byte ICF-fold list-clear row at 0x0023DAA5. Request alias/ownership evidence, not gate relaxation.
- Smudge init, inactive grab offset (two variants), grid environment mapper clone (two variants), gate append, geometry local center (two variants), terrain resource and streak module name keys remain unverified. Reports above contain the exact failures.

[Existing partial retests](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47796089347) and [conflict reconstruction](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47796489196): #1438, #1084, #1023, #1132, #1158 remain partial or have helper/order/relocation failures. #1006 exceeds wide cap (668 TUs), recorded in #2051. All four conflicted targets reconstructed in isolated candidates; none fully verified. Findings posted to respective PRs; no speculative source changes pushed.

## Audit and next recovery cycle

[Audit](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47794459355) covered all 73 account-owned open PRs at that snapshot. Three overlap hits (#958, #1158, #1208) were not superseded targets. No closures warranted by that evidence. [Current-source scan](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47792548650) found 146 declared candidate rows after screening 161 upstream open PRs; [refined scan](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47794734532) excludes inline and pure-virtual definitions and finds 26 compact instruction candidates after further filtering. These are candidate lists, not confirmed recoveries. Several promising-looking accessors have incompatible offsets in the existing class layouts, and other small functions need unavailable typed callees or object ownership evidence.

Continue selecting unclaimed targets with established typed layout and retail-supported operations, refreshing main and live claims before testing. Use pinned VC++ 7.1 manifest, all source gates, full affected-TU regression precheck, and automated pre-push privacy validation. For an uncredited COMDAT, independently verify the exact expected-row body and relocation verdict; do not mistake zero credited gain for a byte failure. Do not publish on partial verification, change protected ledgers, or bypass caps. Revisit structural issues #2050–#2055, #2063, #2064 when new evidence or maintainer decisions are available. Protected CI retries for already-matching PRs remain a separate requirement.

No Codex usage or upstream protected workflow changes in this pass. No remaining fork verification jobs from this pass outstanding at checkpoint. The full repository is not recovered; additional untested candidates remain.

## Continuation: waves 6–8

Refreshed main: `e15819e51720aa964c489f96ffce472db2f9d9e5`. #2059, #2061 and #963 have since merged. [Discovery](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47875779419) produced 63 compact candidates. [Factory selection](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47876918827) checked 167 open PRs; only one additional factory satisfied the typed evidence screen.

- [#2086](https://github.com/Open-BFME/BFME2-Rebuild/pull/2086): RandomSoundSelectorClientBehavior::friend_newModuleInstance, 0x00252D2A, 56 bytes, head `4c95c79c21b2f89ffc53f6242420c57c89d49acf`. [Compiler report](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47876918827/job/146831281872): G1–G8 PASS, MATCH gained, no regressions; privacy check PASS. Upstream source and Admission passed, Boat not yet reported at checkpoint.
- [Wave 7](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47877639604/job/146833520606): AptMath::ClipStackShutdown, 0x006E0020. G1–G8 PASS; 48-byte compiled body versus 55-byte retail, PARTIAL. Different multiply, global load/store and null-path code generation. No source published. Investigate TU/profile evidence before any new attempt; do not repeat this exact source experiment.
- [Wave 8](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47878221677/job/146835571511): ClearanceTestingSlowDeathBehaviorModuleData::buildFieldParse, 0x00483C1A. Retail table extraction must establish all parser identities, zero user data and exact typed member offsets before compiling; fail closed otherwise. Checkpoint status: completed / failure; see exact job log..
- Protected checks on #931, #1049, #1050 still require upstream Actions authority. #1050 admission run 47861833660 explicitly reports unavailable runners. #1049 run 47791022379 skipped compiler jobs before refusing, and header H1 remains failed. #931 wide comparison 47743703326 is unavailable. Use supported admission retries on current main; refresh authenticated header evidence only after valid Boat results; do not fabricate check statuses, bypass admission, or alter source solely to retrigger infrastructure failures. Existing evidence issue: #2052.

Next: inspect wave 8; if fully verified, recheck claims and main, then publish a ready PR. Continue from unused candidates rather than rerunning the waves above. No protected upstream workflow modified.

## Continuation: waves 9–12

- #2086 passed protected Boat (run 47878087874), source rules and admission, and merged upstream. Exact head `4c95c79c21b2f89ffc53f6242420c57c89d49acf`. No unnecessary rebase or additional source changes.
- The wave 8 field-table evidence identifies the missing callbacks: `GeometryInfo::parseGeometryType` (0x006BFEE0) and the free function `parseGeometryRotationAnchorOffset` (0x006BD360). Neither has a usable declaration in the current canonical headers. Do not repeat the same field-table experiment; declaration and layout evidence must be established first.
- [Wave 9](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47885722537): HordeAIUpdate::bfmePrivateCommand42 (0x0049AC5F), existing typed declaration; conditional delegation to the base when the object's horde interface exists. Pinned base `e15819e5`. Status: in_progress: Install Wine (32-bit) for cl.exe 13.10.3077.
- [Wave 10](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47886471905): data factories and identity methods on `7889b4af`. Checked 182 open PRs; candidates 0 ; selected 0 Excluded: {'header identity unavailable': 22, 'claimed, defined, or tested': 37, 'name key declaration unavailable': 1, 'data factory declaration unavailable': 1, 'snapshot declaration unavailable': 1}. No compiler candidates selected.
- [Wave 11](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47887097653): WinMainTitlePair::write (0x00109D3A), two existing base writer calls with accumulated length; requires an additional member declaration in StringConcat.h, not a layout change. Status: in_progress: Install Wine (32-bit) for cl.exe 13.10.3077.
- [Wave 12](https://github.com/raisinbran/BFME2-Rebuild/actions/runs/47887304015): addressed the filename-only header index by examining actual grouped class declarations. Checked 182 open PRs; candidates 0 ; selected 0 Excluded: {'header identity unavailable': 22, 'claimed, defined, or tested': 37}. Do not repeat the three screened method families without new evidence.
- #931, #1049 and #1050 remain upstream-maintainer issues (#2052). No repeated compiler experiments or further native-agent delegation for these infrastructure failures. #2063 and #2064 have no new maintainer response.

Next: consume the exact compiler verdicts for waves 9 and 11. Recheck live claims and current main before publishing verified candidates only. A runner still installing Wine has not measured a source failure. If the runner fails during setup, distinguish that from the source verdict before retrying. Continue unused evidenced functions rather than reopening completed experiments.
