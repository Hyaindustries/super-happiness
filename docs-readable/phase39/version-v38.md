# Phase 39: Version 38 artifact

Version: v38
Name: Business: Repay Buttons

## Artifact diff from v37
- Repay 10 percent pays min(cookies, loan*0.10).
- Repay all pays min(cookies, loan).
- If payment is 0, show a toast and change nothing.

Before this version the shipped-code shape matched v37 for every section not listed above. Only the lines above change. Apply the diff to the v37 file to rebuild v38.

## Rationale
Loans had no exit except prestige, so partial and full repayment were added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Add repay 10 percent and repay all. Expected benefit: Repay 10 percent and Repay all let players reduce interest deliberately. The risk accepted in this draft was: Draft repay could exceed debt owed before the cap.

## Changelog entry
v38 Business: Repay Buttons: Add repay 10 percent and repay all.

## Deletion reason
Draft repay could exceed debt owed. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v38 and restore v37. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v38, in which case delete the saved text and start fresh. Concrete rollback for v38: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add repay 10 percent and repay all.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v37.

## Checks for this version
- The diff above is complete for v38. No section outside the diff changes from v37.
- The rollback above returns to v37 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
