# Phase 86: Version 85 artifact

Version: v85
Name: Interface: Toasts

## Artifact diff from v84
- toast(msg, ms) creates a div.toast in toastRoot and removes it on timeout.
- Default duration 4500 ms.
- Toasts do not take focus.

Before this version the shipped-code shape matched v84 for every section not listed above. Only the lines above change. Apply the diff to the v84 file to rebuild v85.

## Rationale
Action results needed short feedback without a modal, so toasts were added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show short result messages in a corner box. Expected benefit: Toasts report purchases, saves, loans, and milestones for 4.5 seconds. The risk accepted in this draft was: Stacked toasts covered controls on mobile in this draft.

## Changelog entry
v85 Interface: Toasts: Show short result messages in a corner box.

## Deletion reason
Toasts stacked over controls on mobile. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v85 and restore v84. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v85, in which case delete the saved text and start fresh. Concrete rollback for v85: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show short result messages in a corner box.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v84.

## Checks for this version
- The diff above is complete for v85. No section outside the diff changes from v84.
- The rollback above returns to v84 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
