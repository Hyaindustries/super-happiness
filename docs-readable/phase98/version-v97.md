# Phase 98: Version 97 artifact

Version: v97
Name: Themes and Formats: Brainfuck Port

## Artifact diff from v96
- Store the program in brainfuck.txt with loop notes.
- State the CSS limit in the same file.
- No Brainfuck code ships in index.html.

Before this version the shipped-code shape matched v96 for every section not listed above. Only the lines above change. Apply the diff to the v96 file to rebuild v97.

## Rationale
A Brainfuck port tested the smallest instruction set. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Write a Brainfuck program that prints COOKIE. Expected benefit: A short Brainfuck program prints COOKIE as a compatibility record. The risk accepted in this draft was: Brainfuck cannot style, save, click, or use localStorage.

## Changelog entry
v97 Themes and Formats: Brainfuck Port: Write a Brainfuck program that prints COOKIE.

## Deletion reason
Brainfuck cannot style, save, or click. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v97 and restore v96. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v97, in which case delete the saved text and start fresh. Concrete rollback for v97: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Write a Brainfuck program that prints COOKIE.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v96.

## Checks for this version
- The diff above is complete for v97. No section outside the diff changes from v96.
- The rollback above returns to v96 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
