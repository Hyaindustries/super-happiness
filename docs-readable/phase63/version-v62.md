# Phase 63: Version 62 artifact

Version: v62
Name: Events: Event Modal

## Artifact diff from v61
- Set modalOpen true in triggerEvent and false in closeModal.
- Tick skips event countdown while modalOpen.
- Render the modal into modalRoot with choice buttons.

Before this version the shipped-code shape matched v61 for every section not listed above. Only the lines above change. Apply the diff to the v61 file to rebuild v62.

## Rationale
Events fired during other modals, so modal timing was paused and unified. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Pause event timing while a modal choice is open. Expected benefit: One modal at a time keeps choices clear and stops stacked timers. The risk accepted in this draft was: Draft modal trapped keyboard focus.

## Changelog entry
v62 Events: Event Modal: Pause event timing while a modal choice is open.

## Deletion reason
Modal trapped keyboard focus in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v62 and restore v61. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v62, in which case delete the saved text and start fresh. Concrete rollback for v62: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Pause event timing while a modal choice is open.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v61.

## Checks for this version
- The diff above is complete for v62. No section outside the diff changes from v61.
- The rollback above returns to v61 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
