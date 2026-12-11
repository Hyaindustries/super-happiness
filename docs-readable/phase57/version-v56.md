# Phase 57: Version 56 artifact

Version: v56
Name: Research: Efficient Scheduling

## Artifact diff from v55
- Add r4 cost 40 effect upkeepCut 0.30, moraleFloor 35.
- upkeepCut uses max(upgrade cut, research cut), applied once.
- moraleFloor uses max across sources.

Before this version the shipped-code shape matched v55 for every section not listed above. Only the lines above change. Apply the diff to the v55 file to rebuild v56.

## Rationale
Upkeep and morale floors had no research support, so Efficient Scheduling combined both. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add minus 30 percent upkeep and morale floor 35. Expected benefit: Minus 30 percent upkeep and morale floor 35 at 40 RP help large staff empires. The risk accepted in this draft was: Upkeep cut conflicted with the upgrade cut order in draft.

## Changelog entry
v56 Research: Efficient Scheduling: Add minus 30 percent upkeep and morale floor 35.

## Deletion reason
Upkeep cut conflicted with the upgrade cut. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v56 and restore v55. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v56, in which case delete the saved text and start fresh. Concrete rollback for v56: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add minus 30 percent upkeep and morale floor 35.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v55.

## Checks for this version
- The diff above is complete for v56. No section outside the diff changes from v55.
- The rollback above returns to v55 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
