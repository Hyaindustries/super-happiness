# Phase 97: Version 96 artifact

Version: v96
Name: Themes and Formats: Whitespace Sample

## Artifact diff from v95
- Encode each character as 8 symbols, newline per character.
- whitespace-translation.md gives the readable English text.
- Shipped game remains HTML.

Before this version the shipped-code shape matched v95 for every section not listed above. Only the lines above change. Apply the diff to the v95 file to rebuild v96.

## Rationale
A Whitespace format draft tested code without visible symbols. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Encode a short message in space and tab symbols. Expected benefit: Space 0 and tab 1 encoding records text invisibly in whitespace.txt. The risk accepted in this draft was: Whitespace cannot run as a web page in a browser.

## Changelog entry
v96 Themes and Formats: Whitespace Sample: Encode a short message in space and tab symbols.

## Deletion reason
Whitespace code cannot run as a web page. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v96 and restore v95. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v96, in which case delete the saved text and start fresh. Concrete rollback for v96: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Encode a short message in space and tab symbols.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v95.

## Checks for this version
- The diff above is complete for v96. No section outside the diff changes from v95.
- The rollback above returns to v95 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
