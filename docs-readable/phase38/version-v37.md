# Phase 38: Version 37 artifact

Version: v37
Name: Business: Loan 100K and 10M

## Artifact diff from v36
- Add loan100k (+100000) and loan10m (+10000000) buttons with the same interest rate.
- Each borrow adds equal debt and cookies in one handler.
- Save after each borrow and rerender derived values.

Before this version the shipped-code shape matched v36 for every section not listed above. Only the lines above change. Apply the diff to the v36 file to rebuild v37.

## Rationale
Late goals needed larger loans, so 100K and 10M buttons were added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Add large loan buttons for late play. Expected benefit: Large loans fund Factory and Warehouse jumps when idle income stalls. The risk accepted in this draft was: A 10M loan in the first hour breaks early balance.

## Changelog entry
v37 Business: Loan 100K and 10M: Add large loan buttons for late play.

## Deletion reason
Large loans broke the first hour balance. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v37 and restore v36. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v37, in which case delete the saved text and start fresh. Concrete rollback for v37: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add large loan buttons for late play.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v36.

## Checks for this version
- The diff above is complete for v37. No section outside the diff changes from v36.
- The rollback above returns to v36 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
