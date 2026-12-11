# Phase 44: Version 43 artifact

Version: v43
Name: Staff: Researcher Role

## Artifact diff from v42
- Add researcher row wage 0.50 perRp 0.10.
- rpPerSec includes researchers*0.10 plus buildings*0.001, times rpMult.
- Show RP balance and rate in the Research header.

Before this version the shipped-code shape matched v42 for every section not listed above. Only the lines above change. Apply the diff to the v42 file to rebuild v43.

## Rationale
Research points had no steady source, so researchers were added. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add researchers at +0.10 RP per second each. Expected benefit: Each researcher adds +0.10 RP per second before rpMult. The risk accepted in this draft was: RP still had no spending UI until the Research tab.

## Changelog entry
v43 Staff: Researcher Role: Add researchers at +0.10 RP per second each.

## Deletion reason
RP had no spending UI yet. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v43 and restore v42. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v43, in which case delete the saved text and start fresh. Concrete rollback for v43: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add researchers at +0.10 RP per second each.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v42.

## Checks for this version
- The diff above is complete for v43. No section outside the diff changes from v42.
- The rollback above returns to v42 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
