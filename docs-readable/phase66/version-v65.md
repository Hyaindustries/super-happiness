# Phase 66: Version 65 artifact

Version: v65
Name: Events: Oven Breakdown

## Artifact diff from v64
- Add event e3 with three choices.
- Effects use cookiesFrac and morale only, no delayed state.
- Minimum cookie loss is handled by flooring at 0.

Before this version the shipped-code shape matched v64 for every section not listed above. Only the lines above change. Apply the diff to the v64 file to rebuild v65.

## Rationale
A breakdown event needed three repair styles, so Oven Breakdown was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer proper repair, tape fix, or new part. Expected benefit: Proper repair -3 percent, tape fix morale/rep loss, new part -6 percent and +5 morale. The risk accepted in this draft was: Tape fix had no later consequence in this draft.

## Changelog entry
v65 Events: Oven Breakdown: Offer proper repair, tape fix, or new part.

## Deletion reason
Tape fix had no later consequence. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v65 and restore v64. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v65, in which case delete the saved text and start fresh. Concrete rollback for v65: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer proper repair, tape fix, or new part.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v64.

## Checks for this version
- The diff above is complete for v65. No section outside the diff changes from v64.
- The rollback above returns to v64 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
