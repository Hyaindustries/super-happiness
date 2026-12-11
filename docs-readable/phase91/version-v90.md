# Phase 91: Version 90 artifact

Version: v90
Name: Interface: Simple Palette

## Artifact diff from v89
- Set :root --bg #faf7f0, --panel #ffffff, --edge #d8cfc0, --ink #2b2118, --accent #8a5a24.
- Remove gradients and shadows from cards and buttons.
- Active tab and primary buttons use the single accent.

Before this version the shipped-code shape matched v89 for every section not listed above. Only the lines above change. Apply the diff to the v89 file to rebuild v90.

## Rationale
Many colors and gradients looked like bloat, so a simple palette was set. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Use off-white, white panels, and one brown accent. Expected benefit: Off-white background, white panels, ink text, one brown accent form the shipped theme. The risk accepted in this draft was: Flat panels are plainer than the deleted gradient drafts.

## Changelog entry
v90 Interface: Simple Palette: Use off-white, white panels, and one brown accent.

## Deletion reason
Light theme was kept as the shipped style. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v90 and restore v89. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v90, in which case delete the saved text and start fresh. Concrete rollback for v90: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Use off-white, white panels, and one brown accent.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v89.

## Checks for this version
- The diff above is complete for v90. No section outside the diff changes from v89.
- The rollback above returns to v89 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
