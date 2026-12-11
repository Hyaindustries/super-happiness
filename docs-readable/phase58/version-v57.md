# Phase 58: Version 57 artifact

Version: v57
Name: Research: Quantum Ovens

## Artifact diff from v56
- Add r5 Quantum Ovens cost 120 effect allMult 2.
- allMult multiplies with r1 and r2 for a combined x4.5 from these three.
- Badge counts affordable research rows.

Before this version the shipped-code shape matched v56 for every section not listed above. Only the lines above change. Apply the diff to the v56 file to rebuild v57.

## Rationale
Research needed a large late jump, so Quantum Ovens added x2 production. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add x2 production at 120 RP. Expected benefit: At 120 RP it is a clear late goal that reshapes all later costs. The risk accepted in this draft was: The jump makes earlier rows feel small by comparison.

## Changelog entry
v57 Research: Quantum Ovens: Add x2 production at 120 RP.

## Deletion reason
Late jump made earlier rows feel pointless. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v57 and restore v56. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v57, in which case delete the saved text and start fresh. Concrete rollback for v57: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add x2 production at 120 RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v56.

## Checks for this version
- The diff above is complete for v57. No section outside the diff changes from v56.
- The rollback above returns to v56 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
