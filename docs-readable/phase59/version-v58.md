# Phase 59: Version 58 artifact

Version: v58
Name: Research: Viral Marketing AI

## Artifact diff from v57
- Add r6 cost 80 effect demandAdd 0.30, marketerMult 1.5.
- marketerDemand uses marketers * 0.02 * marketerMult, capped 0.60.
- Business note shows total marketer plus upgrade demand.

Before this version the shipped-code shape matched v57 for every section not listed above. Only the lines above change. Apply the diff to the v57 file to rebuild v58.

## Rationale
Marketers had no research amplifier, so Viral Marketing AI strengthened them. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add +0.30 demand and stronger marketers at 80 RP. Expected benefit: +0.30 demand plus marketerMult 1.5 at 80 RP rewards marketer staffing. The risk accepted in this draft was: Marketer strength had no visible numeric value in this draft.

## Changelog entry
v58 Research: Viral Marketing AI: Add +0.30 demand and stronger marketers at 80 RP.

## Deletion reason
Marketer strength had no visible value. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v58 and restore v57. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v58, in which case delete the saved text and start fresh. Concrete rollback for v58: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add +0.30 demand and stronger marketers at 80 RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v57.

## Checks for this version
- The diff above is complete for v58. No section outside the diff changes from v57.
- The rollback above returns to v57 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
