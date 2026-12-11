# Phase 22: Version 21 artifact

Version: v21
Name: Upgrades: Upgrade Tab

## Artifact diff from v20
- Add section tab-upgrades with upgradeList grid and upgradeOwned note.
- Render a card per visible upgrade with name, desc, price, and button.
- Disable the button when cookies < cost.

Before this version the shipped-code shape matched v20 for every section not listed above. Only the lines above change. Apply the diff to the v20 file to rebuild v21.

## Rationale
Upgrades existed as data with no place to buy them, so an Upgrades tab was created. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Create the Upgrades tab with empty cards. Expected benefit: Cards give each upgrade a cost, effect text, and buy button in one place. The risk accepted in this draft was: Cards with no reveal condition confused new players in this draft.

## Changelog entry
v21 Upgrades: Upgrade Tab: Create the Upgrades tab with empty cards.

## Deletion reason
Cards with no conditions confused players. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v21 and restore v20. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v21, in which case delete the saved text and start fresh. Concrete rollback for v21: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Create the Upgrades tab with empty cards.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v20.

## Checks for this version
- The diff above is complete for v21. No section outside the diff changes from v20.
- The rollback above returns to v20 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
