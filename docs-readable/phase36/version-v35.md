# Phase 36: Version 35 artifact

Version: v35
Name: Business: Demand Display

## Artifact diff from v34
- Show demand multiplier label from derived demandMult.
- Show base demand and (marketerDemand + build.demandAdd) in priceNote text.
- Keep the finance table as the money view only.

Before this version the shipped-code shape matched v34 for every section not listed above. Only the lines above change. Apply the diff to the v34 file to rebuild v35.

## Rationale
Demand was a hidden multiplier, so the Business tab showed its parts. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Show demand multiplier and marketer plus upgrade bonus. Expected benefit: Base demand, marketer demand, and upgrade demand are visible before price changes. The risk accepted in this draft was: The note duplicated parts of the finance table in this draft.

## Changelog entry
v35 Business: Demand Display: Show demand multiplier and marketer plus upgrade bonus.

## Deletion reason
Business text duplicated the finance table. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v35 and restore v34. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v35, in which case delete the saved text and start fresh. Concrete rollback for v35: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show demand multiplier and marketer plus upgrade bonus.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v34.

## Checks for this version
- The diff above is complete for v35. No section outside the diff changes from v34.
- The rollback above returns to v34 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
