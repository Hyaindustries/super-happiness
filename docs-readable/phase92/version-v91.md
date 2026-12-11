# Phase 92: Version 91 artifact

Version: v91
Name: Themes and Formats: Dark Draft

## Artifact diff from v90
- Record dark values --bg #171310, --panel #241d16, --ink #f0e6d8 in modes doc.
- Do not ship dark as default. Light remains the shipped theme.
- Focus outline remains accent in both value sets.

Before this version the shipped-code shape matched v90 for every section not listed above. Only the lines above change. Apply the diff to the v90 file to rebuild v91.

## Rationale
A dark draft was tested for contrast against the light theme. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Switch panels to dark brown with light text. Expected benefit: Dark brown panels with light ink were recorded as CSS values. The risk accepted in this draft was: Dim text contrast was too low in this draft.

## Changelog entry
v91 Themes and Formats: Dark Draft: Switch panels to dark brown with light text.

## Deletion reason
Dim text contrast was too low. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v91 and restore v90. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v91, in which case delete the saved text and start fresh. Concrete rollback for v91: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Switch panels to dark brown with light text.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v90.

## Checks for this version
- The diff above is complete for v91. No section outside the diff changes from v90.
- The rollback above returns to v90 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
