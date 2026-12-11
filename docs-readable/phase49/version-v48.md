# Phase 49: Version 48 artifact

Version: v48
Name: Staff: Morale Multiplier

## Artifact diff from v47
- moraleMult = (0.7 + 0.6 * morale/100) * staffMult.
- Apply moraleMult once to buildingCps in grossCps.
- Baker production uses bakerMult only, not moraleMult again.

Before this version the shipped-code shape matched v47 for every section not listed above. Only the lines above change. Apply the diff to the v47 file to rebuild v48.

## Rationale
Morale changed staff output with no stated scale, so a multiplier range was fixed. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Scale staff output by morale from 0.7 to 1.3. Expected benefit: Morale scales output from 0.7 at 0 morale to 1.3 at 100 before staffMult. The risk accepted in this draft was: Draft scaled baker production twice through two paths.

## Changelog entry
v48 Staff: Morale Multiplier: Scale staff output by morale from 0.7 to 1.3.

## Deletion reason
Multiplier also scaled baker production twice in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v48 and restore v47. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v48, in which case delete the saved text and start fresh. Concrete rollback for v48: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Scale staff output by morale from 0.7 to 1.3.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v47.

## Checks for this version
- The diff above is complete for v48. No section outside the diff changes from v47.
- The rollback above returns to v47 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
