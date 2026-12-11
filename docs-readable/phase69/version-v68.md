# Phase 69: Version 68 artifact

Version: v68
Name: Events: Investor Offer

## Artifact diff from v67
- Add event e6 effects cookiesFrac 0.20/debtFrac 0.15 and morale 4/rep 2.
- applyEffects adds debt max(1, cookies*debtFrac) before the cookie gain path order is fixed.
- Loan interest then applies per second on the new debt.

Before this version the shipped-code shape matched v67 for every section not listed above. Only the lines above change. Apply the diff to the v67 file to rebuild v68.

## Rationale
An investment event linked cookies and debt, so Investor Offer was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer cash now plus debt, or stay independent. Expected benefit: Take +20 percent cookies now and +15 percent of cookies as debt. Decline for morale and reputation. The risk accepted in this draft was: Debt fraction needs a minimum so zero cookies does not create zero debt silently.

## Changelog entry
v68 Events: Investor Offer: Offer cash now plus debt, or stay independent.

## Deletion reason
Debt fraction could exceed current cookies. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v68 and restore v67. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v68, in which case delete the saved text and start fresh. Concrete rollback for v68: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer cash now plus debt, or stay independent.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v67.

## Checks for this version
- The diff above is complete for v68. No section outside the diff changes from v67.
- The rollback above returns to v67 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
