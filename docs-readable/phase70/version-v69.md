# Phase 70: Version 69 artifact

Version: v69
Name: Events: Cookie of the Week

## Artifact diff from v68
- Add event e7 choices morale 10/cookiesFrac 0.12/rp 15 and morale -5.
- applyEffects handles morale clamp, gainCookies, and RP add.
- No staff count gate is applied in the shipped effects.

Before this version the shipped-code shape matched v68 for every section not listed above. Only the lines above change. Apply the diff to the v68 file to rebuild v69.

## Rationale
Staff needed a positive event, so Cookie of the Week was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer a staff flavor launch with morale and RP. Expected benefit: Launch gives +10 morale, +12 percent cookies, +15 RP. Decline costs -5 morale. The risk accepted in this draft was: Launch paid rewards even with zero staff in this draft.

## Changelog entry
v69 Events: Cookie of the Week: Offer a staff flavor launch with morale and RP.

## Deletion reason
Launch with zero staff still paid rewards. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v69 and restore v68. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v69, in which case delete the saved text and start fresh. Concrete rollback for v69: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer a staff flavor launch with morale and RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v68.

## Checks for this version
- The diff above is complete for v69. No section outside the diff changes from v68.
- The rollback above returns to v68 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
