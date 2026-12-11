# Phase 24: Version 23 artifact

Version: v23
Name: Upgrades: Click Upgrades

## Artifact diff from v22
- Cards u_click1, u_click2, u_click3 already in DATA from v4 now render in the tab.
- Badge shows how many visible upgrades are affordable.
- Owned upgrades move to the owned list text.

Before this version the shipped-code shape matched v22 for every section not listed above. Only the lines above change. Apply the diff to the v22 file to rebuild v23.

## Rationale
Building upgrades alone ignored active clicking, so click upgrades were grouped in the tab. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add click multipliers up to x6 total. Expected benefit: Click multipliers up to x6 total reward active play beside buildings. The risk accepted in this draft was: Early click upgrades can outpace the first buildings.

## Changelog entry
v23 Upgrades: Click Upgrades: Add click multipliers up to x6 total.

## Deletion reason
Click upgrades outpaced buildings early. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v23 and restore v22. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v23, in which case delete the saved text and start fresh. Concrete rollback for v23: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add click multipliers up to x6 total.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v22.

## Checks for this version
- The diff above is complete for v23. No section outside the diff changes from v22.
- The rollback above returns to v22 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
