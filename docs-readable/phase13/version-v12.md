# Phase 13: Version 12 artifact

Version: v12
Name: Buildings: Nine Buildings

## Artifact diff from v11
- Append van (12000, 47/s), factory (130000, 260/s), warehouse (1400000, 1400/s), marketing (20000000, 7800/s), lab (330000000, 44000/s), franchise (5100000000, 260000/s).
- Keep growth 1.15 to 1.25 per row in DATA.
- Unlock each row at totalBaked >= baseCost * 0.25 or owned > 0.

Before this version the shipped-code shape matched v11 for every section not listed above. Only the lines above change. Apply the diff to the v11 file to rebuild v12.

## Rationale
Three buildings were not enough for a long run, so the draft added the full set. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise. Expected benefit: Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise extend goals to billions of cookies. The risk accepted in this draft was: Late costs up to 5.1B were untested in this draft and felt steep.

## Changelog entry
v12 Buildings: Nine Buildings: Add Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise.

## Deletion reason
Late costs were untested and too steep. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v12 and restore v11. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v12, in which case delete the saved text and start fresh. Concrete rollback for v12: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v11.

## Checks for this version
- The diff above is complete for v12. No section outside the diff changes from v11.
- The rollback above returns to v11 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
