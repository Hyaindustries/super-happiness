# Phase 99: Version 98 artifact

Version: v98
Name: Themes and Formats: Code Golf Core

## Artifact diff from v97
- Record golf core: c=0; setInterval tick adds building CPS; click adds power.
- Keep full readable script in the shipped file.
- Golf text lives in code-golf-and-enterprise.md only.

Before this version the shipped-code shape matched v97 for every section not listed above. Only the lines above change. Apply the diff to the v97 file to rebuild v98.

## Rationale
A golf draft tested the shortest click loop. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Reduce the click loop to a few characters. Expected benefit: A few characters can increment a counter on a timer. The risk accepted in this draft was: Golf form loses saves, tabs, costs, and readability.

## Changelog entry
v98 Themes and Formats: Code Golf Core: Reduce the click loop to a few characters.

## Deletion reason
Golf code broke readability and saves. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v98 and restore v97. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v98, in which case delete the saved text and start fresh. Concrete rollback for v98: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Reduce the click loop to a few characters.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v97.

## Checks for this version
- The diff above is complete for v98. No section outside the diff changes from v97.
- The rollback above returns to v97 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
