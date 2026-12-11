# Phase 96: Version 95 artifact

Version: v95
Name: Themes and Formats: Base64 Hero

## Artifact diff from v94
- 101 hero placeholders are recorded in hero-images-101.md.
- Base64 of hero 1 is stored in the doc only.
- Shipped game loads no hero image.

Before this version the shipped-code shape matched v94 for every section not listed above. Only the lines above change. Apply the diff to the v94 file to rebuild v95.

## Rationale
A hero image draft tested a photographic header. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Embed one base64 hero image in the file. Expected benefit: One 1x1 base64 PNG placeholder was embedded to measure weight. The risk accepted in this draft was: The image added bytes with no gameplay value.

## Changelog entry
v95 Themes and Formats: Base64 Hero: Embed one base64 hero image in the file.

## Deletion reason
Image added weight with no gameplay value. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v95 and restore v94. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v95, in which case delete the saved text and start fresh. Concrete rollback for v95: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Embed one base64 hero image in the file.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v94.

## Checks for this version
- The diff above is complete for v95. No section outside the diff changes from v94.
- The rollback above returns to v94 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
