# Phase 17: Version 16 artifact

Version: v16
Name: Buildings: Buy Max

## Artifact diff from v15
- Add maxAffordable(cfg, owned, funds) with the log formula and a funds < currentCost guard.
- In buyBuilding, use count = maxAffordable when buyAmount is max.
- If count is 0, return without charging cookies.

Before this version the shipped-code shape matched v15 for every section not listed above. Only the lines above change. Apply the diff to the v15 file to rebuild v16.

## Rationale
x10 still required repeated clicks for large purchases, so Max mode was added. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add Max mode using a logarithmic affordable count. Expected benefit: Max buys the largest affordable count in one click using the logarithmic formula. The risk accepted in this draft was: Max rounds down and can leave small change unspent.

## Changelog entry
v16 Buildings: Buy Max: Add Max mode using a logarithmic affordable count.

## Deletion reason
Max rounded down and left tiny change. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v16 and restore v15. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v16, in which case delete the saved text and start fresh. Concrete rollback for v16: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Max mode using a logarithmic affordable count.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v15.

## Checks for this version
- The diff above is complete for v16. No section outside the diff changes from v15.
- The rollback above returns to v15 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
