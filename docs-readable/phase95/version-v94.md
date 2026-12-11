# Phase 95: Version 94 artifact

Version: v94
Name: Themes and Formats: CSS Cookie

## Artifact diff from v93
- Cookie button is a circle with border and flat brown background.
- Chip spans are absolutely positioned dark circles at fixed percents.
- No img element is used for the cookie.

Before this version the shipped-code shape matched v93 for every section not listed above. Only the lines above change. Apply the diff to the v93 file to rebuild v94.

## Rationale
The cookie needed no image file, so CSS shapes drew the cookie and chips. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Draw the cookie with CSS circles and chips. Expected benefit: A round div button with span chips renders in all browsers with no asset request. The risk accepted in this draft was: CSS shapes cannot match a photo, by design.

## Changelog entry
v94 Themes and Formats: CSS Cookie: Draw the cookie with CSS circles and chips.

## Deletion reason
CSS cookie was kept in the shipped file. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v94 and restore v93. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v94, in which case delete the saved text and start fresh. Concrete rollback for v94: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Draw the cookie with CSS circles and chips.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v93.

## Checks for this version
- The diff above is complete for v94. No section outside the diff changes from v93.
- The rollback above returns to v93 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
