# Phase 80: Version 79 artifact

Version: v79
Name: Prestige: Load Fallback

## Artifact diff from v78
- loadGame parses in try/catch and returns false on error.
- S = Object.assign(defaultState(), parsed), then fix buildings, staff, upgrades, researchDone.
- Boot continues to render even when load returns false.

Before this version the shipped-code shape matched v78 for every section not listed above. Only the lines above change. Apply the diff to the v78 file to rebuild v79.

## Rationale
Corrupt or old saves broke opening, so load merges over defaults inside try/catch. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Merge saved state over defaults and survive corrupt text. Expected benefit: Missing nested fields get safe defaults and corrupt text starts fresh. The risk accepted in this draft was: A broken page persisted in draft when JSON parsed to null fields.

## Changelog entry
v79 Prestige: Load Fallback: Merge saved state over defaults and survive corrupt text.

## Deletion reason
Corrupt text still opened a broken page in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v79 and restore v78. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v79, in which case delete the saved text and start fresh. Concrete rollback for v79: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Merge saved state over defaults and survive corrupt text.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v78.

## Checks for this version
- The diff above is complete for v79. No section outside the diff changes from v78.
- The rollback above returns to v78 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
