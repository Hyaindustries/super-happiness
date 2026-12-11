# Phase 37: Version 36 artifact

Version: v36
Name: Business: Loan 1K

## Artifact diff from v35
- Add loan1000 button: S.loan += 1000 and S.cookies += 1000.
- Interest per second = loan * 0.0002 in computeDerived.
- Show debt and interest per second in the Business tab.

Before this version the shipped-code shape matched v35 for every section not listed above. Only the lines above change. Apply the diff to the v35 file to rebuild v36.

## Rationale
Early players needed a fast cookie boost with a stated cost, so a small loan was added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Add borrow 1K cookies with per second interest. Expected benefit: Borrow 1K adds cookies now and interest every second, teaching loan risk at small scale. The risk accepted in this draft was: Interest was only visible inside the Business tab in this draft.

## Changelog entry
v36 Business: Loan 1K: Add borrow 1K cookies with per second interest.

## Deletion reason
Interest hid outside the Business tab. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v36 and restore v35. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v36, in which case delete the saved text and start fresh. Concrete rollback for v36: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add borrow 1K cookies with per second interest.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v35.

## Checks for this version
- The diff above is complete for v36. No section outside the diff changes from v35.
- The rollback above returns to v35 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
