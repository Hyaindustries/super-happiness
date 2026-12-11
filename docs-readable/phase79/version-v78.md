# Phase 79: Version 78 artifact

Version: v78
Name: Prestige: Save Format

## Artifact diff from v77
- saveGame sets lastSeen and writes JSON.stringify(S).
- Autosave interval is 10000 ms. Page hide and unload also save.
- Save info shows byte length and time.

Before this version the shipped-code shape matched v77 for every section not listed above. Only the lines above change. Apply the diff to the v77 file to rebuild v78.

## Rationale
Progress vanished on reload, so full state JSON was stored under one key. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Store full state JSON under one localStorage key. Expected benefit: Save key cookieTycoonSaveV1 stores cookies, buildings, upgrades, staff, research, loans, and prestige. The risk accepted in this draft was: Renamed fields broke old saves without default merging.

## Changelog entry
v78 Prestige: Save Format: Store full state JSON under one localStorage key.

## Deletion reason
Old saves broke when fields were renamed. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v78 and restore v77. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v78, in which case delete the saved text and start fresh. Concrete rollback for v78: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Store full state JSON under one localStorage key.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v77.

## Checks for this version
- The diff above is complete for v78. No section outside the diff changes from v77.
- The rollback above returns to v77 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
