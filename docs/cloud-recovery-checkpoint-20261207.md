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
