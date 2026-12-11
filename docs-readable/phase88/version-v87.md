# Phase 88: Version 87 artifact

Version: v87
Name: Interface: Small Screens

## Artifact diff from v86
- Add @media max-width 820px grid-template-columns 1fr.
- Tabs use flex-wrap wrap.
- Cookie width min(280px, 70vw) in shipped CSS.

Before this version the shipped-code shape matched v86 for every section not listed above. Only the lines above change. Apply the diff to the v86 file to rebuild v87.

## Rationale
Wide layouts overflowed on phones, so stacking breakpoints were added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Stack cards in one column and shrink the cookie. Expected benefit: Bake layout becomes one column under 820px and the cookie uses 70vw. The risk accepted in this draft was: Tabs could still overflow near 320px in draft.

## Changelog entry
v87 Interface: Small Screens: Stack cards in one column and shrink the cookie.

## Deletion reason
Tabs still overflowed at 320 px in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v87 and restore v86. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v87, in which case delete the saved text and start fresh. Concrete rollback for v87: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Stack cards in one column and shrink the cookie.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v86.

## Checks for this version
- The diff above is complete for v87. No section outside the diff changes from v86.
- The rollback above returns to v86 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
