# Phase 32: Version 31 artifact

Version: v31
Name: Business: Price Slider

## Artifact diff from v30
- Add range input priceRange min 0.5 max 5 step 0.25 value 2.
- On input, set S.price and call renderAll(true).
- Persist price in state and restore the slider value on load.

Before this version the shipped-code shape matched v30 for every section not listed above. Only the lines above change. Apply the diff to the v30 file to rebuild v31.

## Rationale
Price was fixed at $2.00, so a slider let players test demand and revenue tradeoffs. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Add a price slider from $0.50 to $5.00. Expected benefit: The slider gives direct control of revenue per cookie and demand. The risk accepted in this draft was: Price changed profit with no demand note in this draft.

## Changelog entry
v31 Business: Price Slider: Add a price slider from $0.50 to $5.00.

## Deletion reason
Price changed money with no demand note. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v31 and restore v30. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v31, in which case delete the saved text and start fresh. Concrete rollback for v31: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add a price slider from $0.50 to $5.00.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v30.

## Checks for this version
- The diff above is complete for v31. No section outside the diff changes from v30.
- The rollback above returns to v30 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
