# Phase 102: Version 101 artifact

Version: v101
Name: Final Merge

## Artifact diff from v100
- Ship index.html only as the game. Docs stay under docs/.
- Delete generator scripts after generation.
- Verify syntax, reload persistence, live 200 responses, and zero em dashes.

Before this version the shipped-code shape matched v100 for every section not listed above. Only the lines above change. Apply the diff to the v100 file to rebuild v101.

## Rationale
All kept parts needed one final file, so the merge replaced scattered drafts. In the Final Merge group, each step was judged on its own in this step. The benefit was concrete: Merge the kept parts into one index file and delete version history. Expected benefit: One index.html holds HTML, CSS, and JS with DATA config and localStorage saves. The risk accepted in this draft was: Version history inside the file would bloat the shipped artifact.

## Changelog entry
v101 Final Merge: Merge the kept parts into one index file and delete version history.

## Deletion reason
Kept as the shipped file because it runs on open. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v101 and restore v100. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v101, in which case delete the saved text and start fresh. Concrete rollback for v101: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Merge the kept parts into one index file and delete version history.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v100.

## Checks for this version
- The diff above is complete for v101. No section outside the diff changes from v100.
- The rollback above returns to v100 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
