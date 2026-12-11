# Phase 35: Version 34 artifact

Version: v34
Name: Business: Reputation Meter

## Artifact diff from v33
- Add repMeter div with width = reputation percent.
- Show numeric reputation beside the meter label.
- Update width in renderStatsAndBusiness each render.

Before this version the shipped-code shape matched v33 for every section not listed above. Only the lines above change. Apply the diff to the v33 file to rebuild v34.

## Rationale
Reputation affected output with no visible meter, so a 0 to 100 bar was added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Show reputation as a 0 to 100 meter. Expected benefit: Players can see reputation direction before output changes become obvious. The risk accepted in this draft was: A smooth meter implies precision the slow drift model does not have.

## Changelog entry
v34 Business: Reputation Meter: Show reputation as a 0 to 100 meter.

## Deletion reason
Meter implied more precision than the model had. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v34 and restore v33. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v34, in which case delete the saved text and start fresh. Concrete rollback for v34: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show reputation as a 0 to 100 meter.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v33.

## Checks for this version
- The diff above is complete for v34. No section outside the diff changes from v33.
- The rollback above returns to v33 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
