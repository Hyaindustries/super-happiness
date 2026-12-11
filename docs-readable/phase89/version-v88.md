# Phase 89: Version 88 artifact

Version: v88
Name: Interface: Focus Ring

## Artifact diff from v87
- Add :focus-visible outline 2px solid accent, offset 2px.
- Cookie remains a native button for Enter/Space.
- Tabs are native buttons in a tablist.

Before this version the shipped-code shape matched v87 for every section not listed above. Only the lines above change. Apply the diff to the v87 file to rebuild v88.

## Rationale
Keyboard focus was invisible on some controls, so a focus ring rule was added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Add a visible focus outline on every control. Expected benefit: :focus-visible outline makes the active control clear for keyboard play. The risk accepted in this draft was: The outline hid behind the round cookie border at small offset.

## Changelog entry
v88 Interface: Focus Ring: Add a visible focus outline on every control.

## Deletion reason
Outline hid behind the cookie border. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v88 and restore v87. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v88, in which case delete the saved text and start fresh. Concrete rollback for v88: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add a visible focus outline on every control.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v87.

## Checks for this version
- The diff above is complete for v88. No section outside the diff changes from v87.
- The rollback above returns to v87 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
