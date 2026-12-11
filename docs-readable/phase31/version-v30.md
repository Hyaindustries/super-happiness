# Phase 31: Version 30 artifact

Version: v30
Name: Upgrades: Owned List

## Artifact diff from v29
- Render owned upgrade names joined by commas into upgradeOwned.
- Show None yet when S.upgrades is empty.
- Keep the list as text only. No buttons are added.

Before this version the shipped-code shape matched v29 for every section not listed above. Only the lines above change. Apply the diff to the v29 file to rebuild v30.

## Rationale
Players lost track of bought upgrades, so an owned list was added under the grid. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: List owned upgrades by name in the tab footer. Expected benefit: The owned list confirms permanent gains without reopening each card. The risk accepted in this draft was: A long comma list wraps badly after many upgrades.

## Changelog entry
v30 Upgrades: Owned List: List owned upgrades by name in the tab footer.

## Deletion reason
List grew long and wrapped badly. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v30 and restore v29. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v30, in which case delete the saved text and start fresh. Concrete rollback for v30: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (List owned upgrades by name in the tab footer.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v29.

## Checks for this version
- The diff above is complete for v30. No section outside the diff changes from v29.
- The rollback above returns to v29 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
