# Phase 61: Version 60 artifact

Version: v60
Name: Research: Global Taste Map

## Artifact diff from v59
- Add r8 cost 180 effect allMult 1.5, demandAdd 0.15.
- apply() handles allMult and demandAdd from the same research record.
- Card desc states both effects.

Before this version the shipped-code shape matched v59 for every section not listed above. Only the lines above change. Apply the diff to the v59 file to rebuild v60.

## Rationale
Research lacked a mixed production and demand row, so Global Taste Map combined both. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add x1.5 production and +0.15 demand at 180 RP. Expected benefit: x1.5 production plus +0.15 demand at 180 RP gives a flexible late choice. The risk accepted in this draft was: Two effects in one row need both effects stated in card text.

## Changelog entry
v60 Research: Global Taste Map: Add x1.5 production and +0.15 demand at 180 RP.

## Deletion reason
Row combined two effects in one line. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v60 and restore v59. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v60, in which case delete the saved text and start fresh. Concrete rollback for v60: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add x1.5 production and +0.15 demand at 180 RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v59.

## Checks for this version
- The diff above is complete for v60. No section outside the diff changes from v59.
- The rollback above returns to v59 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
