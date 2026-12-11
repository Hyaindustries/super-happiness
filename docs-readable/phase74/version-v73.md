# Phase 74: Version 73 artifact

Version: v73
Name: Prestige: Prestige Persistence

## Artifact diff from v72
- resetGame copies prestige and prestigeTotal into the fresh state.
- doPrestige adds gain to both fields before replacing state.
- Fresh run fields (cookies, buildings, loans) reset to defaults.

Before this version the shipped-code shape matched v72 for every section not listed above. Only the lines above change. Apply the diff to the v72 file to rebuild v73.

## Rationale
Reset erased prestige in draft, so persistence across reset and rebrand was fixed. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Keep points through reset and rebrand. Expected benefit: Points survive both reset actions, so long term progress is never lost by a reset. The risk accepted in this draft was: Prestige total and current points need separate fields.

## Changelog entry
v73 Prestige: Prestige Persistence: Keep points through reset and rebrand.

## Deletion reason
Draft reset erased points by mistake. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v73 and restore v72. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v73, in which case delete the saved text and start fresh. Concrete rollback for v73: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Keep points through reset and rebrand.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v72.

## Checks for this version
- The diff above is complete for v73. No section outside the diff changes from v72.
- The rollback above returns to v72 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
