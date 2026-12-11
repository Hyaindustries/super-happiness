# Phase 101: Version 100 artifact

Version: v100
Name: Themes and Formats: Vanilla Final

## Artifact diff from v99
- Remove all framework draft code from the shipped file.
- Keep DATA, derived math, tick, render, and save as plain functions.
- frameworks-12.md records why vanilla was picked first.

Before this version the shipped-code shape matched v99 for every section not listed above. Only the lines above change. Apply the diff to the v99 file to rebuild v100.

## Rationale
Framework drafts conflicted with the one file open rule, so vanilla was restored. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Return to plain HTML, CSS, and JavaScript. Expected benefit: Plain HTML, CSS, and JavaScript runs with no build step and no external files. The risk accepted in this draft was: No component framework benefits are available in this form.

## Changelog entry
v100 Themes and Formats: Vanilla Final: Return to plain HTML, CSS, and JavaScript.

## Deletion reason
Kept because it runs from one file open. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v100 and restore v99. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v100, in which case delete the saved text and start fresh. Concrete rollback for v100: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Return to plain HTML, CSS, and JavaScript.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v99.

## Checks for this version
- The diff above is complete for v100. No section outside the diff changes from v99.
- The rollback above returns to v99 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
