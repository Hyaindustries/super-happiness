# Phase 64: Version 63 artifact

Version: v63
Name: Events: Chocolate Shortage

## Artifact diff from v62
- Add event e1 with two choices and effects cookiesFrac, rep, morale.
- applyEffects floors cookies at 0 after negative fractions.
- Choice sub text states each cost before the click.

Before this version the shipped-code shape matched v62 for every section not listed above. Only the lines above change. Apply the diff to the v62 file to rebuild v63.

## Rationale
The first event needed a clear cost tradeoff, so Chocolate Shortage was written. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer rush fee or cocoa nibs with rep and morale effects. Expected benefit: Rush fee costs 2 percent cookies for +3 reputation. Cocoa nibs gains 5 percent but -6 reputation and -4 morale. The risk accepted in this draft was: Fraction costs ignored a minimum charge in this draft.

## Changelog entry
v63 Events: Chocolate Shortage: Offer rush fee or cocoa nibs with rep and morale effects.

## Deletion reason
Fraction costs ignored a minimum charge. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v63 and restore v62. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v63, in which case delete the saved text and start fresh. Concrete rollback for v63: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer rush fee or cocoa nibs with rep and morale effects.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v62.

## Checks for this version
- The diff above is complete for v63. No section outside the diff changes from v62.
- The rollback above returns to v62 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
