# Phase 73: Version 72 artifact

Version: v72
Name: Prestige: Prestige Multiplier

## Artifact diff from v71
- Add prestigeMult in computeDerived from S.prestige.
- Multiply grossCps by prestigeMult after reputation scaling.
- Show permanent multiplier in Stats.

Before this version the shipped-code shape matched v71 for every section not listed above. Only the lines above change. Apply the diff to the v71 file to rebuild v72.

## Rationale
Prestige points needed a permanent effect, so each point grants +10 percent production. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Add +10 percent production per prestige point. Expected benefit: Prestige multiplier = 1 + points*0.10 applies to every later run. The risk accepted in this draft was: The multiplier hid inside derived math until Stats displayed it.

## Changelog entry
v72 Prestige: Prestige Multiplier: Add +10 percent production per prestige point.

## Deletion reason
Multiplier hid inside derived math. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v72 and restore v71. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v72, in which case delete the saved text and start fresh. Concrete rollback for v72: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add +10 percent production per prestige point.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v71.

## Checks for this version
- The diff above is complete for v72. No section outside the diff changes from v71.
- The rollback above returns to v71 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
