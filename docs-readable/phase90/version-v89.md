# Phase 90: Version 89 artifact

Version: v89
Name: Interface: No Emoji UI

## Artifact diff from v88
- Remove emoji from headings, buttons, and building icons display.
- Hide the icon span in item rows with display none.
- Keep text labels as the meaning carrier.

Before this version the shipped-code shape matched v88 for every section not listed above. Only the lines above change. Apply the diff to the v88 file to rebuild v89.

## Rationale
Emoji in headings competed with labels, so decorative emoji were removed from UI text. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Remove emoji markers from headings and buttons. Expected benefit: Plain labels read faster and keep one simple visual style. The risk accepted in this draft was: Some flavor was lost in this draft.

## Changelog entry
v89 Interface: No Emoji UI: Remove emoji markers from headings and buttons.

## Deletion reason
Plain labels lost some flavor. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v89 and restore v88. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v89, in which case delete the saved text and start fresh. Concrete rollback for v89: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Remove emoji markers from headings and buttons.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v88.

## Checks for this version
- The diff above is complete for v89. No section outside the diff changes from v88.
- The rollback above returns to v88 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
