# Phase 23: Version 22 artifact

Version: v22
Name: Upgrades: Visibility Rules

## Artifact diff from v21
- Add upgradedVisible(u): hide owned upgrades, then check cond type building or totalBaked.
- Building cond uses buildingOwned(id) >= value. Total cond uses totalBaked >= value.
- Count affordable visible upgrades for the tab badge.

Before this version the shipped-code shape matched v21 for every section not listed above. Only the lines above change. Apply the diff to the v21 file to rebuild v22.

## Rationale
Showing every upgrade at once spoiled goals and cluttered the tab, so reveal rules were added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Reveal upgrades by total baked or building count. Expected benefit: Upgrades appear by total baked or by owning a set number of a building. The risk accepted in this draft was: Some reveal points fired before the player could afford the card.

## Changelog entry
v22 Upgrades: Visibility Rules: Reveal upgrades by total baked or building count.

## Deletion reason
Reveal points fired before players could pay. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v22 and restore v21. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v22, in which case delete the saved text and start fresh. Concrete rollback for v22: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Reveal upgrades by total baked or building count.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v21.

## Checks for this version
- The diff above is complete for v22. No section outside the diff changes from v21.
- The rollback above returns to v21 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
